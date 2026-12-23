# WASM シミュレーションエンジン

Rust で実装された2D Prisoner's Dilemma のシミュレーションエンジンです。WebAssembly としてコンパイルし、ブラウザで高速実行を実現します。

## アーキテクチャ

Clean Architecture の3層構造で実装：

### Domain Layer (`src/domain/`)
- **agent/**: エージェントエンティティ、戦略、移動ロジック
- **game/**: 囚人のジレンマの利得行列と対戦処理
- **grid/**: グリッドの管理とエージェント配置

### Application Layer (`src/application/`)
- **simulation/**: シミュレーション実行とターン管理
- **evolution/**: 遺伝的アルゴリズムによる世代交代

### Infrastructure Layer (`src/infrastructure/`)
- **wasm_bindings/**: JavaScript との型安全なインターフェース

## 主要機能

### エージェント
- **戦略**: AllCooperate, AllDefect, TitForTat, Pavlov
- **移動性**: 0.0〜1.0 の移動確率
- **履歴管理**: 直近10回の対戦結果（協力率・成績用）と、相手ごとの前回の対戦（TitForTat・Pavlov用）を別々に記録
- **適応的移動**: 戦績に応じて移動確率が変動

### シミュレーション
- **グリッドサイズ**: 作成時に幅と高さを指定（Webアプリは100×100）
- **ターン制**: 各ターンで隣接エージェントと対戦・移動
- **世代交代**: 100ターンごとに遺伝的アルゴリズム実行

### 進化メカニズム
- **選択**: ルーレット選択（スコア比例確率）
- **交叉**: 戦略は片親継承、移動性は両親の平均
- **突然変異**: 5%の確率で発生。50%で別の対戦戦略に変更、移動性は±0.2の範囲で変化、30%で別の移動戦略に変更

## API

### WasmSimulation
メインのシミュレーション制御クラス。各メソッドの詳細は [WASM API ドキュメント](../doc/WASM_API_DOCUMENTATION.md) を参照。

```javascript
// 作成（グリッド幅, グリッド高さ, エージェント数）
const simulation = new WasmSimulation(100, 100, 1000);

// 1ステップ実行
const stats = simulation.step();

// エージェント一覧取得
const agents = simulation.get_agents();

// 統計情報取得
const latest = simulation.get_statistics();

// グリッドサイズ・世代・世代内のターン数
simulation.get_grid_width();
simulation.get_grid_height();
simulation.get_generation();
simulation.get_turn();

// 戦略複雑度ペナルティ（既定は無効、率は0.15）
simulation.set_strategy_complexity_penalty(true);
simulation.set_strategy_complexity_penalty_rate(0.3);

// トーラスフィールドモード（既定は無効）
simulation.set_torus_field(true);

// リセット（上の設定は残る）
simulation.reset(1000);

// メモリ解放
simulation.free();
```

### WasmAgent
エージェント情報

```typescript
interface WasmAgent {
  id: string;           // UUID
  x: number;            // X座標
  y: number;            // Y座標  
  strategy: number;     // 戦略タイプ (0-3)
  movement_strategy: number; // 移動戦略 (0-5: Explorer, Settler, Adaptive, Opportunist, Social, Antisocial)
  mobility: number;     // 移動性 (0.0-1.0)
  score: number;        // 累積スコア
  cooperation_rate: number; // 協力率 (0.0-1.0)
}
```

### WasmStatistics
統計情報

```typescript
interface WasmStatistics {
  generation: number;              // 現在の世代
  total_agents: number;           // 総エージェント数
  all_cooperate_count: number;    // 常協力戦略の個体数
  all_defect_count: number;       // 常裏切戦略の個体数  
  tit_for_tat_count: number;      // しっぺ返し戦略の個体数
  pavlov_count: number;           // パブロフ戦略の個体数
  explorer_count: number;          // 探検者の個体数
  settler_count: number;           // 定住者の個体数
  adaptive_count: number;          // 適応者の個体数
  opportunist_count: number;       // 機会主義者の個体数
  social_count: number;            // 社交的の個体数
  antisocial_count: number;        // 非社交的の個体数
  average_cooperation_rate: number; // 平均協力率
  average_mobility: number;       // 平均移動性
  average_score: number;          // 平均スコア
}
```

### モジュール関数
`set_panic_hook`, `greet`, `movement_strategy_name`, `movement_strategy_to_string`, `movement_strategy_random`, `movement_strategy_variant_count`

## ビルド

### 前提条件
- Rust（edition 2024 に対応した版。リポジトリで使う版は `.mise.toml` を参照）
- wasm-pack

### コマンド

```bash
# WASM ビルド
wasm-pack build --target web --out-dir pkg

# 開発ビルド（デバッグ情報付き）
wasm-pack build --target web --out-dir pkg --dev

# リリースビルド（最適化）
wasm-pack build --target web --out-dir pkg --release
```

### 出力ファイル
- `pkg/prisoners_dilemma_2d.js`: JavaScript バインディング
- `pkg/prisoners_dilemma_2d_bg.wasm`: WASM バイナリ
- `pkg/prisoners_dilemma_2d.d.ts`: TypeScript 型定義

## テスト

```bash
# 単体テスト
cargo test

# リント
cargo clippy

# フォーマット
cargo fmt
```

## パフォーマンス

- **1000エージェント**: 1ステップ約1-2ms（リリースビルド）
- **メモリ使用量**: 約2-3MB
- **並列処理**: なし（対戦・移動とも1スレッドで順に処理）
- **最適化**: wasm-opt による追加最適化

## エラーハンドリング

WASM 境界でのエラーは JsValue（文字列）として伝播されます。`Error` オブジェクトではないため `error.message` は使えません：

```rust
// Rust側でのエラー
Err("Too many agents for grid size".to_string())

// JavaScript側での受け取り
try {
  simulation.reset(20000); // 過多なエージェント数
} catch (error) {
  console.error(error); // "Too many agents for grid size"
}
```

## 制限事項

- 最大エージェント数はグリッドのマス数（100×100なら10,000）
- 戦略タイプは4種類固定
- シングルスレッド実行（Web Workers 未対応）