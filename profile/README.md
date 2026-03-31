# Quantum Circuit Cutting

大規模量子回路を小さなサブ回路に分割し、限られたqubit数のデバイスで実行・結果を再構築するためのツールキットです。

## 🚀 はじめに

**[quantum-circuit-cutting](https://github.com/QuantumCircuitCutting/quantum-circuit-cutting)** が統合ラッパーです。まずこちらをご覧ください。

## 📦 パッケージ構成

| リポジトリ | 説明 |
|-----------|------|
| **[quantum-circuit-cutting](https://github.com/QuantumCircuitCutting/quantum-circuit-cutting)** | 📌 統合ラッパー（エントリーポイント） |
| [qcc-tutorials](https://github.com/QuantumCircuitCutting/qcc-tutorials) | チュートリアル・quickstart |
| [qcc-preprocess](https://github.com/QuantumCircuitCutting/qcc-preprocess) | 回路前処理 |
| [qcc-circuit-cutter](https://github.com/QuantumCircuitCutting/qcc-circuit-cutter) | 回路分割・結果再構築 |
| [qcc-cut-locator](https://github.com/QuantumCircuitCutting/qcc-cut-locator) | カット位置の自動探索 |
| [qcc-device-recommender](https://github.com/QuantumCircuitCutting/qcc-device-recommender) | デバイス推薦 |
| [qcc-circuit-transformer](https://github.com/QuantumCircuitCutting/qcc-circuit-transformer) | Transformerモデルによる回路変換・最適化 |
| [qcc-treewidth-gate-cut](https://github.com/QuantumCircuitCutting/qcc-treewidth-gate-cut) | Treewidthベースのゲートカット最適化 |
| [qcc-annealing-transpiler](https://github.com/QuantumCircuitCutting/qcc-annealing-transpiler) | AnnealingベースのSWAP最適化 |
| [qcc-classical](https://github.com/QuantumCircuitCutting/qcc-classical) | 古典シミュレータによる分割・再構築 |
