# ue-widget-creator Guide

Use `ue-widget-creator` together with **[Widget Semantic Bridge](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)** to turn **Claude Code, Codex, Gemini CLI, GitHub Copilot, or Trae** into a production-ready Unreal Engine 5 UMG engineer—generating, visually previewing, validating, and non-destructively importing native **Widget Blueprints (`WBP_*`) and UMG animations**.

![Cover](../assets/cover_main.jpg)

## What It Is

This workflow has two lightweight parts working locally inside your Unreal project (no extra cloud account or monthly plugin fee):

- **`WidgetSemanticBridge`** ([Fab Plugin](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)): The Unreal Editor C++ plugin that exports existing WBPs, validates `.widgetdsl`, renders offscreen visual previews, and performs non-destructive imports into `/Game`.
- **`ue-widget-creator`** (Open-Source Agent Skill): The structured workflow instructions that teach your AI agent how to analyze UI requirements or reference screenshots, stay inside the supported widget/animation surface, visually inspect the rendered preview, and self-correct layout issues before importing.

## Why Use a Declarative Widget DSL Instead of Raw MCP Scripts?

- **One-Shot Complex Screens:** Build full inventory grids, mission dashboards, talent trees, settings panels, and HUDs in a single validated file instead of burning tokens across 20–50 fragile API calls.
- **Visual Self-Correction Loop:** Validate `.widgetdsl` and render preview PNGs (`Saved/WidgetDSLPreview/.../*.png`) *before* modifying your project assets so your AI agent catches clipping, overflow, or alignment bugs on its own.
- **Non-Destructive Round-Trip Safety:** Updating an existing Widget Blueprint merges properties incrementally—reusing same-name, same-class widgets while **preserving your existing Event Graph, delegates, untouched properties, and C++ `BindWidget` references**. Complex or unsupported Sequencer tracks are preserved losslessly via `track_ref` (no Base64 blobs).
- **Works Seamlessly with C++, Blueprint, and Scripting:** Because UI hierarchy, widget names (`is_variable "true"`), `parent_class`, `UserObjectListEntry`, and animations are captured in readable `.widgetdsl`, AI agents can immediately generate accurate **C++ `UPROPERTY(meta=(BindWidget))` headers, Blueprint wiring instructions, or Lua/TypeScript/Python UI controllers** against the exact widget tree.
- **Git-Friendly Team Pipelines:** Text-based `.widgetdsl` files make UMG changes diffable in Pull Requests, support localization (`LOCTABLE` / `NSLOCTEXT`), and enable project-wide batch export/import across `/Game`.

## 60-Second Setup

### 1. Install and Enable the Plugin

Get the plugin from Fab: **[Widget Semantic Bridge](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)**

`WidgetSemanticBridge` works in both installation modes:

- Engine plugin (standard Fab `Install to Engine`): `<Engine>/Plugins/.../WidgetSemanticBridge`
- Project plugin: `<Project>/Plugins/WidgetSemanticBridge`

Enable it in Unreal Editor via `Edit -> Plugins -> WidgetSemanticBridge`, then restart if prompted.

### 2. One-Click Agent Skill Install

In Unreal Editor, open **`AIBridge -> Widget Semantic Bridge`** and click **`Download Agent Skill`** to install `ue-widget-creator` directly into your project root (or pick a custom folder via `Browse`):

![](../assets/ue-widget-creator-download-skill.png)

Target folders by AI coding agent:

- **Claude Code:** `.claude/skills/ue-widget-creator/`
- **Codex / Gemini CLI / GitHub Copilot / Trae / OpenCode** (any `AGENTS.md`-compatible tool): `.agents/skills/ue-widget-creator/`

Alternatively, download the ZIP from [GitHub](https://github.com/jokance/ue-ai-semantic-bridges/tree/main) and copy `skills/ue-widget-creator` into the matching skills folder:

![](../assets/download-github-skill.png)

Committing the skill folder to your repository lets your entire team and CI workflows share the exact same rules.

### Expected Directory Layout

```text
.agents/   (or .claude/)
  skills/
    ue-widget-creator/
      agents/
      references/
      scripts/
      .version
      SKILL.md
```

## Supported Scope & Clear Boundaries

**Built for:**

- Creating production-ready UMG layouts from text requirements, wireframes, or design screenshots
- Incrementally editing existing Widget Blueprints (style/theme updates, responsive layout refactors, adding widgets, updating `LOCTABLE` localization keys) without breaking existing Event Graphs
- Authoring and round-tripping UMG animations (including `CubicAuto`/`CubicBreak` tangents, multi-section tracks, reflected property tracks, and `track_ref` preservation)
- Pre-import validation, offscreen preview rendering, Git-diffable UI tracking, and batch sync

**Intentionally scoped out (left safely to your C++, Blueprint, or script code):**

- Generating Blueprint Event Graph node logic directly inside `.widgetdsl` (existing Event Graphs are preserved untouched during import)
- Runtime list-item data population or runtime delegate wiring

## How to Prompt Your AI Agent

Recommended loop (works with **Claude Code, Codex, Gemini CLI, GitHub Copilot, and Trae**):

1. Open your Unreal project root in your AI coding agent.
2. Invoke the `ue-widget-creator` skill and describe your UI (or attach a reference mockup/screenshot).
3. Let the agent generate or edit `.widgetdsl` (including any animations and `is_variable "true"` controls you want to bind in C++ or Blueprint).
4. Let the agent run `validate` and render the preview PNG, visually inspect the preview, and fix any layout issues.
5. Import the verified `.widgetdsl` directly into `/Game/.../WBP_*`.

> **Model tip:** Modern frontier reasoning models with vision support (such as Claude, GPT, or Gemini flagship models) deliver the strongest results—especially when converting UI screenshots or visually reviewing rendered preview PNGs.

### Prompt Examples

**Codex / CLI Agent:**

```shell
cd /path/to/your/project
codex
$ue-widget-creator Create a full-screen sci-fi inventory widget (WBP_InventoryScreen) with a 4x7 item slot grid on the left, an item details panel on the right, and a smooth Intro fade/slide animation. Mark the grid, title, icon, description, and Close button as variables for C++ BindWidget.
```

**Claude Code / GitHub Copilot / Chat-based Agents:**

```text
Use the ue-widget-creator skill. Export /Game/UI/WBP_MainMenu to .widgetdsl first so we keep our existing Event Graph intact, then update the palette to dark charcoal with amber accents, add a Settings button marked is_variable "true", render a preview to verify spacing, and import it back.
```

## Seamless C++ (`BindWidget`) & Blueprint Workflow

Widget Semantic Bridge fits naturally into standard Unreal C++ and Blueprint architectures:

1. Declare `parent_class "/Script/MyGame.UMyInventoryWidget"` (or a Blueprint base class) and mark interactive widgets with `is_variable "true"` in `.widgetdsl`.
2. Import the `.widgetdsl` into `/Game/UI/WBP_InventoryScreen`.
3. In C++, bind directly to those exact widget names with zero manual designer clicking:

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

Whenever you adjust the layout later—either manually in UMG Designer or via AI—re-exporting `.widgetdsl` keeps your AI coding agent 100% synced with every widget name, hierarchy change, and animation track, whether your runtime logic is written in **C++, Blueprint, Lua, TypeScript, or Python**.

## Outputs

- DSL files (including animations): `.ue_dsl/WidgetDSL/.../WBP_*.widgetdsl`
- Rendered preview images: `Saved/WidgetDSLPreview/.../*.png`
- Imported native Widget Blueprints: `/Game/.../WBP_*`

## Editor Panel Guide

Open the main panel via **`AIBridge -> Widget Semantic Bridge`**. You can also right-click any Widget Blueprint in the Content Browser and select **`Export To Widget DSL`**.

![Widget Semantic Bridge Panel](../assets/widget_panel.jpg)

### 1. Project-Wide Batch Export / Batch Import

- **`Export All WBPs`**: Exports all Widget Blueprints under `/Game` to `<Project>/.ue_dsl/WidgetDSL`, mirroring your `/Game` folder structure.
- **`Import New/Changed DSLs`**: Scans `<Project>/.ue_dsl/WidgetDSL` and imports only new files or DSLs whose content has changed since the last export.

*(Tip: Saving a `/Game` Widget Blueprint manually also auto-exports its mapped `.widgetdsl`, keeping your text mirror fresh automatically.)*

### 2. Single-File Import (`Import DSL Into Widget Blueprint`)

- Choose a `.widgetdsl` file under `<Project>/.ue_dsl/WidgetDSL` (auto-maps to `Target WBP` under `/Game`).
- Click **`Validate`** first to verify syntax, widget types, and properties, then click **`Import DSL`**.

### 3. Single-File Export (`Export Widget Blueprint To DSL`)

- Pick any Widget Blueprint under `/Game` and click **`Export DSL`**.
- Ideal after hand-tweaking UI in UMG Designer so you can sync edits back to Git or hand the latest structure to your AI agent.
