# ue-widget-creator ガイド

`ue-widget-creator` を **[Widget Semantic Bridge](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)** と組み合わせることで、**Claude Code、Codex、Gemini CLI、GitHub Copilot、Trae** をプロダクション品質の Unreal Engine 5 UMG エンジニアとして活用できます。テキスト要件やデザイン画像からネイティブ **Widget Blueprint（`WBP_*`）および UMG アニメーション**を生成し、オフスクリーンプレビューで視覚検証したうえで非破壊インポートできます。

![カバー](../assets/cover_main.jpg)

## これは何か

このワークフローは Unreal プロジェクト内でローカル完結する 2 つの軽量コンポーネントで構成されます（追加のクラウド契約やプラグイン月額料金は不要です）：

- **`WidgetSemanticBridge`**（[Fab プラグイン](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)）：既存 WBP のエクスポート、`.widgetdsl` の検証、オフスクリーンプレビュー描画、および `/Game` への非破壊インポートを実行する C++ エディタプラグイン。
- **`ue-widget-creator`**（オープンソース Agent Skill）：UI 要件やデザイン参考画像の分析、サポート済みウィジェット／アニメーション範囲内での DSL 生成、プレビュー画像の視覚チェックとレイアウト自動修正を AI Agent に指示するワークフロー定義。

## なぜ生 MCP / スクリプトではなく宣言的 Widget DSL なのか？

- **複雑な画面を 1 回の生成で構築**：インベントリ、ミッションダッシュボード、タレントツリー、設定画面、HUD などを、20–50 回の脆い API 呼び出しではなく 1 つの検証済みファイルとして生成します。
- **プレビュー画像による視覚的セルフチェック**：プロジェクトアセットを書き換える前に `.widgetdsl` の検証とプレビュー PNG 出力（`Saved/WidgetDSLPreview/.../*.png`）を行い、文字切れ・はみ出し・余白崩れを AI が自動検知して修正します。
- **非破壊ラウンドトリップ（既存 Blueprint を保護）**：既存 Widget Blueprint への再インポートはインクリメンタルマージ方式です。同名・同クラスのウィジェットを再利用し、**既存の Event Graph、Delegate、未宣言プロパティ、C++ `BindWidget` 参照を保持**します。未対応・複雑な Sequencer トラックも Base64 を使わず `track_ref` でロスレス保持します。
- **C++ / Blueprint / スクリプトすべてとシームレスに連携**：ウィジェット階層、変数公開（`is_variable "true"`）、親クラス（`parent_class`）、`UserObjectListEntry`、アニメーションが読みやすいテキストで揃うため、**C++ `UPROPERTY(meta=(BindWidget))`、Blueprint の配線、Lua / TypeScript / Python ロジック**のいずれとも高い精度で連携できます。
- **Git フレンドリーなチームパイプライン**：プレーンテキストの `.widgetdsl` により Pull Request での差分レビュー、`LOCTABLE` / `NSLOCTEXT` ローカライズ管理、`/Game` 全体の一括同期が可能です。

## 60 秒セットアップ

### 1. プラグインのインストールと有効化

Fab ページ：**[Widget Semantic Bridge](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)**

次の 2 つのインストール方式に対応しています：

- エンジンプラグイン（Fab 標準の `Install to Engine`）：`<Engine>/Plugins/.../WidgetSemanticBridge`
- プロジェクトプラグイン：`<Project>/Plugins/WidgetSemanticBridge`

Unreal Editor の `Edit -> Plugins` から `WidgetSemanticBridge` を有効化し、必要に応じてエディタを再起動してください。

### 2. ワンクリックで Agent Skill を配置

Unreal Editor で **`AIBridge -> Widget Semantic Bridge`** を開き、**`Download Agent Skill`** をクリックして `ue-widget-creator` をプロジェクトルートへインストールします（`Browse` で任意フォルダも指定可能）：

![](../assets/ue-widget-creator-download-skill.png)

使用する AI Agent に合わせた配置先：

- **Claude Code**：`.claude/skills/ue-widget-creator/`
- **Codex / Gemini CLI / GitHub Copilot / Trae / OpenCode**（`AGENTS.md` 互換ツール全般）：`.agents/skills/ue-widget-creator/`

[GitHub](https://github.com/jokance/ue-ai-semantic-bridges/tree/main) から ZIP を直接ダウンロードし、`skills/ue-widget-creator` を該当フォルダへコピーしても導入できます：

![](../assets/download-github-skill.png)

スキルフォルダをリポジトリにコミットしておくと、チーム全員と自動化環境で同じルールを共有できます。

### ディレクトリ構成

```text
.agents/   (または .claude/)
  skills/
    ue-widget-creator/
      agents/
      references/
      scripts/
      .version
      SKILL.md
```

## 適用範囲と明確な境界

**適している用途：**

- テキスト要件、ワイヤーフレーム、デザイン画像からのプロダクション向け UMG レイアウト生成
- **既存の Event Graph やバインドを壊さずに**行う既存 Widget Blueprint のインクリメンタル改修（テーマ変更、レイアウト刷新、ウィジェット追加、`LOCTABLE` 一括更新）
- UMG アニメーションの生成およびロスレス往復（`CubicAuto`/`CubicBreak` タンジェント＆ウェイト、マルチセクション、リフレクショントラック、`track_ref` 保持）
- インポート前検証、オフスクリーンプレビュー生成、Git Diff 管理、プロジェクト一括同期

**対象外（C++ / Blueprint / スクリプト側へ安全に委譲）：**

- `.widgetdsl` 内での Blueprint Event Graph ロジック生成（既存の Event Graph はインポート時に無傷で保持されます）
- ランタイムのリストデータ供給や動的 Delegate 接続

## AI Agent への指示方法

推奨ループ（**Claude Code、Codex、Gemini CLI、GitHub Copilot、Trae** 対応）：

1. Unreal プロジェクトルートを Agent の作業ディレクトリとして開く。
2. `ue-widget-creator` skill の使用を明示し、UI 要件または参考デザイン画像を渡す。
3. `.widgetdsl`（アニメーションや C++/Blueprint 用の `is_variable "true"` を含む）を生成・編集させる。
4. `validate` とプレビュー PNG 生成を実行させ、視覚的にチェックしてレイアウトを自動調整させる。
5. 検証済み `.widgetdsl` を `/Game/.../WBP_*` へインポートする。

> **モデルのヒント**：推論能力と画像認識（Vision）を備えた最新の主力モデル（Claude、GPT、Gemini の各フラッグシップモデルなど）を使うと、デザイン画像からの再現やプレビュー画像の自動検収で最も高い精度が得られます。

### プロンプト例

**Codex / CLI 系 Agent：**

```shell
cd /path/to/your/project
codex
$ue-widget-creator Create a full-screen sci-fi inventory widget (WBP_InventoryScreen) with a 4x7 item slot grid on the left, an item details panel on the right, and a smooth Intro fade/slide animation. Mark the grid, title, icon, description, and Close button as variables for C++ BindWidget.
```

**Claude Code / GitHub Copilot / チャット系 Agent：**

```text
ue-widget-creator skill を使ってください。既存の Event Graph を保持するため、まず /Game/UI/WBP_MainMenu を .widgetdsl にエクスポートし、配色をダークチャコール＋アンバーに変更したうえで is_variable "true" の Settings ボタンを追加し、プレビュー確認後にインクリメンタルインポートしてください。
```

## C++（`BindWidget`）および Blueprint とのシームレスな連携

`Widget Semantic Bridge` は標準的な Unreal C++ / Blueprint 設計にそのまま組み込めます：

1. `.widgetdsl` で `parent_class "/Script/MyGame.UMyInventoryWidget"`（または Blueprint 親クラス）を指定し、制御対象ウィジェットに `is_variable "true"` を付けます。
2. `/Game/UI/WBP_InventoryScreen` へインポートします。
3. C++ 側で同じ変数名をそのまま `BindWidget` / `BindWidgetAnim` でバインドできます：

```cpp
UCLASS()
class UMyInventoryWidget : public UUserWidget
{
    GENERATED_BODY()

protected:
    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UUniformGridPanel> ItemGrid;

    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UTextBlock> TxtItemTitle;

    UPROPERTY(meta = (BindWidget))
    TObjectPtr<UButton> BtnClose;

    UPROPERTY(Transient, meta = (BindWidgetAnim))
    TObjectPtr<UWidgetAnimation> Intro;
};
```

UMG Designer で手動調整したあとも `.widgetdsl` を再エクスポートすれば、**C++、Blueprint、Lua、TypeScript、Python** のいずれで UI ロジックを書いていても AI と最新の階層構造を常に一致させられます。

## 主な出力ファイル

- DSL ファイル（アニメーション含む）：`.ue_dsl/WidgetDSL/.../WBP_*.widgetdsl`
- オフスクリーンプレビュー画像：`Saved/WidgetDSLPreview/.../*.png`
- インポート済み Widget Blueprint：`/Game/.../WBP_*`

## エディタパネルガイド

メインパネルは **`AIBridge -> Widget Semantic Bridge`** から開きます。Content Browser で Widget Blueprint を右クリックし、**`Export To Widget DSL`** から単体エクスポートも可能です。

![Widget Semantic Bridge パネル](../assets/widget_panel.jpg)

### 1. プロジェクト一括エクスポート／インポート

- **`Export All WBPs`**：`/Game` 配下の Widget Blueprint をディレクトリ構成を維持したまま `<Project>/.ue_dsl/WidgetDSL` へ一括エクスポートします。
- **`Import New/Changed DSLs`**：新規または内容変更のある `.widgetdsl` のみを検出して対応する `/Game` パスへ一括インポートします。

*（ヒント：エディタ上で `/Game` 配下の Widget Blueprint を手動保存すると、対応する `.widgetdsl` も自動で最新化されます。）*

### 2. 単一ファイルインポート（`Import DSL Into Widget Blueprint`）

- `<Project>/.ue_dsl/WidgetDSL` 配下のファイルを選ぶと `Target WBP` が自動マッピングされます。
- 先に **`Validate`** で事前検証し、問題なければ **`Import DSL`** を実行してください。

### 3. 単一ファイルエクスポート（`Export Widget Blueprint To DSL`）

- `/Game` 配下の対象 Widget Blueprint を選び、**`Export DSL`** をクリックします。
- UMG Designer で手動調整した内容を Git や AI ワークフローへ同期したいときに最適です。
