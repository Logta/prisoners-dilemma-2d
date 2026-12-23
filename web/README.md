# フロントエンド（React + TypeScript）

2D Prisoner's Dilemma シミュレーションの Web フロントエンドです。WASM エンジンと連携してリアルタイムな可視化とインタラクティブな操作を提供します。

## 技術スタック

- **React 19**: UI フレームワーク
- **TypeScript**: 型安全性
- **Vite**: 開発環境・ビルドツール
- **Tailwind CSS**: スタイリング
- **Canvas API**: 高速グリッド描画

## プロジェクト構成

```
src/
├── components/           # UI コンポーネント
│   ├── layout/          # レイアウト
│   ├── pages/           # ページ
│   ├── ui/              # 基本UIコンポーネント
│   ├── SimulationGrid.tsx   # Canvas 可視化
│   ├── ControlPanel.tsx     # 操作パネル
│   └── StatisticsPanel.tsx  # 統計表示
├── hooks/               # カスタムフック
│   ├── useWasm.ts       # WASM モジュール管理
│   ├── useSimulationInstance.ts # WASM インスタンスの生成・解放
│   └── useSimulation.ts # シミュレーション状態管理
├── lib/                 # ユーティリティ
│   ├── canvas.ts        # Canvas 描画エンジン
│   └── wasmConversion.ts # WASM オブジェクトの変換
├── types/               # 型定義
│   └── wasm.ts          # WASM インターフェース型
└── assets/pkg/          # WASM ファイル（ビルド時コピー）
```

## 主要コンポーネント

### SimulationGrid
Canvas を使用した高速なグリッド可視化

**機能**
- 100×100 グリッドの描画
- エージェントの戦略別色分け
- 協力率による明度調整
- リアルタイム更新

### ControlPanel
シミュレーション操作用UI

**機能**
- 初期配置/開始/停止/リセット/ステップ実行
- 速度調整スライダー（50ms〜2000ms）
- エージェント数（10〜1000体）
- 戦略複雑度ペナルティ、トーラスフィールドモード
- 状態表示

### StatisticsPanel
統計情報の表示

**機能**
- 現在の世代・エージェント数
- 戦略分布（数・割合・プログレスバー）
- 平均値（協力率・移動性・スコア）

## カスタムフック

### useWasm
WASM モジュールの非同期読み込みと初期化

```typescript
const { wasmModule, loading, error } = useWasm();
```

### useSimulation
シミュレーション状態の管理

```typescript
const {
  isRunning,
  statistics,
  agents,
  loading,
  error,
  start,
  pause,
  reset,
  step,
  initializeSimulation,
  isInitialized,
  setStrategyComplexityPenalty,
  setStrategyComplexityPenaltyRate,
  setTorusField,
} = useSimulation(config);
```

## Canvas 描画

### SimulationCanvas クラス
グリッド描画を担当

- セル単位の描画（更新のたびに全体を描き直す）
- 戦略色 + 協力率ブレンド
- `devicePixelRatio` による高解像度描画には未対応

## 開発

### セットアップ

```bash
# 依存関係インストール
bun install

# WASM のビルドとコピー
mise run copy

# 開発サーバー
bun run dev
```

### その他のコマンド

```bash
# 型チェック
bun run type-check

# リント・フォーマット
bun run biome:check
bun run biome:fix

# プロダクションビルド
bun run build

# プレビュー
bun run preview
```

## 設定

### Vite設定 (vite.config.ts)
- WASM ファイルのアセット取り込み
- CORS ヘッダー設定
- 開発サーバー設定

### Tailwind設定
- カスタムコンポーネントスタイル
- レスポンシブデザイン

## WASM 連携

### 型安全性
TypeScript でWASM インターフェースを定義

```typescript
// types/wasm.ts
export interface WasmSimulation {
  step(): WasmStatistics;
  get_agents(): WasmAgent[];
  // ...
}
```

### エラーハンドリング
WASM エラーを適切にキャッチして表示

```typescript
try {
  const stats = simulation.step();
} catch (error) {
  // 入力の誤りは文字列、異常停止は WebAssembly.RuntimeError で投げられる
  setError(error instanceof Error ? error.message : String(error));
}
```

### メモリ管理
WASM オブジェクトの適切な解放

```typescript
useEffect(() => {
  return () => {
    if (simulation) {
      simulation.free(); // メモリ解放
    }
  };
}, [simulation]);
```

## パフォーマンス

### 最適化されている項目
- **Canvas 描画**: エージェントの状態が変わったときだけ描画
- **自動実行**: `setInterval` で設定した間隔（50ms〜2000ms）ごとに1ステップ進める
- **状態更新**: React の最適化機能活用
- **WASM 呼び出し**: 最小限のデータ転送
- **メモリ**: 適切なクリーンアップ

### パフォーマンス指標
- **1000エージェント**: 最短の間隔（50ms）で自動実行できる
- **メモリ使用量**: 約10-15MB
- **初期読み込み**: 約1-2秒

## トラブルシューティング

### よくある問題

**WASM読み込みエラー**
```bash
# WASMファイルをビルドし直してコピー
mise run copy
```

**型エラー**
```bash
# 型チェック実行
bun run type-check
```

**スタイルの問題**
```bash
# Tailwind設定確認
bunx tailwindcss --init
```

### デバッグ

開発者ツールでのデバッグ情報：
- WASM モジュール読み込み状況
- Canvas 描画パフォーマンス
- React コンポーネントの再レンダリング

## ブラウザ対応

### 対応ブラウザ
- Chrome 88+
- Firefox 79+
- Safari 14+
- Edge 88+

### 必要な機能
- WebAssembly サポート
- Canvas API
- ES2020 サポート