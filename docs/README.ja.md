# UE AI Semantic Bridges — Unreal Engine 5 向けプロダクション AI Agent ワークフロー

[English](../README.md) | [中文](README.cn.md) | 日本語 | [한국어](README.ko.md)

**Claude Code、Codex、Gemini CLI、GitHub Copilot、Trae** などの既存 AI Agent を、Unreal Engine 5 のプロダクション向けアセットエンジニアへと拡張します。決定論的で Git フレンドリーなセマンティック DSL により、**プラグイン側の月額課金なし**で**非破壊の双方向ラウンドトリップ編集**を実現します。

## なぜ生 MCP / Python スクリプトより宣言的 DSL ブリッジなのか？

| 比較項目 | 生 MCP / 断片的な Python API 呼び出し | **UE AI Semantic Bridges** |
| :--- | :--- | :--- |
| **複雑なアセット構築** | 20–50 回の連続ツール呼び出しでトークン消費が増大し、途中失敗で壊れたアセットが残りやすい | **1 回の宣言的 DSL 生成**で `/Game` 書き出し前に決定論的検証を完了 |
| **視覚的セルフチェック** | 描画結果が見えずブラインド生成になる | **オフスクリーンプレビュー PNG** を AI 自身が確認し、崩れやはみ出しを自動修正 |
| **既存アセットの安全性** | 手動調整、バインド、既存アニメーションを上書き破壊しやすい | **非破壊インクリメンタルマージ**で Event Graph、C++ `BindWidget`、非対応トラック（`track_ref`）を保護 |
| **チーム開発・管理** | バイナリ `.uasset` は差分確認が困難 | **プレーンテキスト DSL** で Git Diff、PR レビュー、`/Game` 一括同期に対応 |
| **AI ロックインとコスト** | 独自ラッパーや多段階対話でトークン負荷が高い | **100% ローカルエディタプラグイン**。既存の AI Agent 契約をそのまま活用 |

## 利用可能なプラグインと Agent Skills

### 1. `ue-widget-creator` — [Widget Semantic Bridge](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)

プロンプト、スケッチ、デザイン画像から **UE5 ネイティブ UMG Widget Blueprint と UI アニメーション**を生成・プレビュー・検証・非破壊インポートします。

- **50 種類以上のネイティブ UMG ウィジェット対応**：レイアウトパネル、基本コントロール、`ListView` / `TileView` / `TreeView`、`RichTextBlock`、`RetainerBox`、`BackgroundBlur`、`SafeZone`、ネストされた `UserWidget`・`CustomWidget`
- **非破壊インクリメンタルマージ**：既存の Blueprint Event Graph、Delegate、C++ `UPROPERTY(meta=(BindWidget))` 参照を安全に保持
- **ロスレスなネイティブアニメーション往復**：マルチセクション、`CubicAuto`/`CubicBreak` タンジェント＆ウェイト、リフレクション対応トラック、未対応トラック向けの `track_ref` 保持
- **C++ / Blueprint / スクリプト全般に対応**：`is_variable`、`parent_class`、`design_size`、`UserObjectListEntry`、`LOCTABLE` ローカライズ対応
- **60 秒セットアップ**：UE5 でプラグインを有効化 → `AIBridge -> Widget Semantic Bridge` から **Download Agent Skill** をワンクリック → AI に UI 要件を指示

- [Fab で Widget Semantic Bridge を入手](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)
- [ショーケース動画](https://www.youtube.com/watch?v=OsDRfoziQg8)
- [完全ガイド（C++ / Blueprint 連携含む）](ue-widget-creator.ja.md)

### 2. `ue-material-creator` — Material Semantic Bridge

AI Agent による **Unreal Engine ネイティブ `Material` グラフと `MaterialInstanceConstant`** の生成・プレビュー・検証・ラウンドトリップ編集を実現します。

- リフレクション検証済みの `MaterialExpression*` サポート面内で `.materialdsl` を生成・編集
- インポート前に検証・正規化・プレビュー画像出力を行い、AI が見た目を確認して自己修正
- 単一アセットおよびプロジェクト全体の一括インポート／エクスポートと明確なノード配置（`graph.result_pos`）に対応

- [ショーケース動画](https://youtu.be/yN9iPlmiWok)
- [完全ガイド](ue-material-creator.ja.md)

## 対応 AI コーディング Agent

`SKILL.md` / `AGENTS.md` 互換のローカル Agent で追加のクラウド契約なしにそのまま動作します：

- **Claude Code**（`.claude/skills/`）
- **Codex / Gemini CLI / GitHub Copilot / Trae / OpenCode**（`.agents/skills/`）

## コミュニティとサポート

- **Discord（サポート・作品共有・機能要望）**：[Discord に参加](https://discord.gg/gbbPGeVXw9)
- **不具合報告**：[GitHub Issues](https://github.com/jokance/ue-ai-semantic-bridges/issues)
