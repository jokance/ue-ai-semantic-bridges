# ue-widget-creator 使用指南

配合 **[Widget Semantic Bridge](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)** 插件使用 `ue-widget-creator` skill，让 **Claude Code、Codex、Gemini CLI、GitHub Copilot、Trae** 等主流 AI Agent 成为生产级 Unreal Engine 5 UMG 界面工程师——完成静态界面与控件动画的生成、离屏预览自检、校验及无损导入。

![封面](../assets/cover_main.jpg)

## 这是什么

这套本地化工作流由两部分组成（无需任何额外云端账号或插件端月费订阅）：

- **`WidgetSemanticBridge`**（[Fab 编辑器插件](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)）：负责把现有 WBP 导出为文本、校验 `.widgetdsl`、离屏渲染预览图，并将结果无损导入 `/Game`。
- **`ue-widget-creator`**（开源 Agent Skill）：指导 AI Agent 分析 UI 需求或参考截图、严格在受支持的控件与动画范围内生成 `.widgetdsl`，并在导入前查看渲染预览图自行修正排版问题。

## 为什么选择声明式 Widget DSL，而不是原始 MCP / 脚本？

- **复杂界面一次成型**：用一份经过预检的 `.widgetdsl` 一次性生成完整背包、天赋树、任务面板、设置页与 HUD，避免 MCP 20–50 轮零散 API 调用带来的高额 Token 消耗与半残资产。
- **渲染预览图视觉自检闭环**：导入项目前先做离线校验并输出预览图（`Saved/WidgetDSLPreview/.../*.png`），AI 看图就能自动发现文字裁切、元素溢出与间距错位并自我修复。
- **无损增量回环（保护现有蓝图）**：更新已有 Widget Blueprint 时采用增量属性合并——同名同类型控件自动复用，**完整保留已有蓝图 Event Graph、Delegate、未声明属性与 C++ `BindWidget` 引用**；复杂或非语义 Sequencer 轨道通过 `track_ref` 无损保留（无 Base64 脏块）。
- **无缝衔接 C++ / 蓝图 / 脚本工作流**：由于界面层级、控件变量名（`is_variable "true"`）、父类（`parent_class`）、列表项接口（`UserObjectListEntry`）与动画均以清晰文本表达，AI 可直接基于最新结构编写准确的 **C++ `UPROPERTY(meta=(BindWidget))` 代码、蓝图接线方案，或 Lua / TypeScript / Python 界面逻辑**。
- **天然支持 Git 协作与本地化**：纯文本 `.widgetdsl` 可直接在 PR 中做 Diff 审查，原生支持 `LOCTABLE` / `NSLOCTEXT` 本地化文本，并支持全项目批量导出与增量导入。

## 60 秒快速上手

### 1. 安装并启用插件

插件地址：**[Widget Semantic Bridge (Fab)](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)**

同时支持两种安装方式：

- 引擎插件（Fab 默认 `Install to Engine`）：`<Engine>/Plugins/.../WidgetSemanticBridge`
- 项目插件：`<Project>/Plugins/WidgetSemanticBridge`

在 Unreal Editor 中打开 `Edit -> Plugins`，搜索并启用 `WidgetSemanticBridge`，按提示重启编辑器。

### 2. 一键下载 Agent Skill

在 Unreal Editor 中打开 **`AIBridge -> Widget Semantic Bridge`**，点击 **`Download Agent Skill`** 即可将 `ue-widget-creator` 下载到项目根目录（也可通过 `Browse` 指定目录）：

![](../assets/ue-widget-creator-download-skill.png)

按你使用的 AI Agent 工具选择对应目录：

- **Claude Code**：`.claude/skills/ue-widget-creator/`
- **Codex / Gemini CLI / GitHub Copilot / Trae / OpenCode**（及其他兼容 `AGENTS.md` 的 Agent 工具）：`.agents/skills/ue-widget-creator/`

也可以直接从 [GitHub](https://github.com/jokance/ue-ai-semantic-bridges/tree/main) 下载 ZIP 包，解压后把 `skills/ue-widget-creator` 复制到对应的 `skills` 目录下：

![](../assets/download-github-skill.png)

建议将该目录提交至项目仓库，方便团队成员和自动化环境共享同一份工作流规范。

### 典型目录结构

```text
.agents/   (或 .claude/)
  skills/
    ue-widget-creator/
      agents/
      references/
      scripts/
      .version
      SKILL.md
```

## 适用范围与清晰边界

**最适合用于：**

- 根据文字需求、线框草图或美术设计图快速生成生产级 UMG 界面
- 在**不破坏已有 Event Graph 与绑定**的前提下，对现有 Widget Blueprint 做增量改版（统一换肤、重构响应式布局、新增控件、批量更新 `LOCTABLE` 本地化键）
- 生成与无损回环 UMG 动画（支持 `CubicAuto`/`CubicBreak` 切线与权重、多 Section 轨道、反射属性轨道与 `track_ref` 保留）
- 导入前离线校验、离屏渲染预览、Git Diff 审查与全项目批量同步

**明确边界（安全留给你的 C++ / 蓝图 / 脚本逻辑）：**

- 不在 `.widgetdsl` 中生成蓝图 Event Graph 节点逻辑（导入时会自动完整保留现有 Event Graph）
- 不负责运行时动态列表数据填充或运行时委托绑定

## 如何向 AI Agent 下达需求

推荐工作流（兼容 **Claude Code、Codex、Gemini CLI、GitHub Copilot、Trae**）：

1. 将 Unreal 项目根目录作为 AI Agent 的工作目录。
2. 明确调用 `ue-widget-creator` skill，并用文字描述界面或直接附上参考设计图。
3. 让 Agent 生成或修改 `.widgetdsl`（按需加入动画以及要暴露给 C++/蓝图的 `is_variable "true"` 控件）。
4. 让 Agent 先执行 `validate` 并生成预览图 PNG，视觉自查排版后自动修复细节问题。
5. 将校验通过的 `.widgetdsl` 导入为 `/Game/.../WBP_*`。

> **模型建议**：支持推理与多模态视觉的主流旗舰模型（如 Claude、GPT、Gemini 最新主力模型）均可获得理想效果——尤其是在“看设计图还原 UMG”以及“看渲染预览图自动修排版”的场景下体验最佳。

### 提示词示例

**Codex / 命令行 Agent：**

```shell
cd /path/to/your/project
codex
$ue-widget-creator Create a full-screen sci-fi inventory widget (WBP_InventoryScreen) with a 4x7 item slot grid on the left, an item details panel on the right, and a smooth Intro fade/slide animation. Mark the grid, title, icon, description, and Close button as variables for C++ BindWidget.
```

**Claude Code / GitHub Copilot / 对话式 Agent：**

```text
使用 ue-widget-creator skill。先从 /Game/UI/WBP_MainMenu 导出最新 .widgetdsl 以确保保留现有 Event Graph，再把整体配色调整为深炭灰 + 琥珀金点缀，新增一个标记 is_variable "true" 的设置按钮，渲染预览图确认间距无误后再增量导回。
```

## 与 C++（`BindWidget`）和蓝图无缝协同

`Widget Semantic Bridge` 完全贴合标准 Unreal C++ 与蓝图开发范式：

1. 在 `.widgetdsl` 顶部声明 `parent_class "/Script/MyGame.UMyInventoryWidget"`（或你的蓝图基类），并对需要逻辑控制的控件声明 `is_variable "true"`。
2. 将 `.widgetdsl` 导入 `/Game/UI/WBP_InventoryScreen`。
3. 在 C++ 中直接按同名绑定控件和动画，彻底省去反复切回 Designer 勾选变量与改名的繁琐步骤：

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

后续无论是美术/策划在 UMG Designer 中手动微调，还是用 AI 批量改版，只需重新导出 `.widgetdsl`，AI 就能立刻对齐最新控件树与变量名，无论你的业务代码使用 **C++、蓝图，还是 Lua / TypeScript / Python** 都能顺畅衔接。

## 输出结果

- DSL 文件（含动画）：`.ue_dsl/WidgetDSL/.../WBP_*.widgetdsl`
- 离屏渲染预览图：`Saved/WidgetDSLPreview/.../*.png`
- 导入后的原生 Widget Blueprint：`/Game/.../WBP_*`

## 编辑器面板使用说明

主入口：**`AIBridge -> Widget Semantic Bridge`**。在 Content Browser 中右键任意 Widget Blueprint，也可直接选择 **`Export To Widget DSL`** 单文件导出。

![Widget Semantic Bridge 面板](../assets/widget_panel.jpg)

### 1. 全项目批量导出 / 批量导入

- **`Export All WBPs`**：把 `/Game` 下的 Widget Blueprint 批量导出到 `<Project>/.ue_dsl/WidgetDSL`，并原样保留子目录结构。
- **`Import New/Changed DSLs`**：扫描 `<Project>/.ue_dsl/WidgetDSL`，只导入“新增文件”或“比当前蓝图更新且内容确有变更”的 DSL。

*（提示：在编辑器中手动保存 `/Game` 下的 Widget Blueprint 时，插件也会自动同步导出对应的 `.widgetdsl`，保持文本镜像始终最新。）*

### 2. 单文件导入（`Import DSL Into Widget Blueprint`）

- 在 `<Project>/.ue_dsl/WidgetDSL` 下选中目标文件，面板会自动映射 `/Game` 下的 `Target WBP`。
- 建议先点击 **`Validate`** 做完整性预检，确认无误后点击 **`Import DSL`**。

### 3. 单文件导出（`Export Widget Blueprint To DSL`）

- 选择 `/Game` 下的目标 Widget Blueprint，点击 **`Export DSL`** 即可同步导出。
- 非常适合在 UMG Designer 中手动精调界面后，把改动回写进 Git 或交给 AI 继续迭代。
