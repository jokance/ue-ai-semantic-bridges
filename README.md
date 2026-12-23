# UE AI Semantic Bridges — AI Agent Skills & Production Workflows for Unreal Engine 5

English | [中文](docs/README.cn.md) | [日本語](docs/README.ja.md) | [한국어](docs/README.ko.md)

Turn **Claude Code, Codex, Gemini CLI, GitHub Copilot, and Trae** into production-ready Unreal Engine 5 asset engineers — using deterministic, Git-friendly semantic text DSLs with **zero monthly plugin subscriptions** and **non-destructive round-trip editing**.

## Why Semantic Bridge DSLs Beat Raw MCP / Python Scripts

| Capability | Raw MCP / Ad-Hoc Python Calls | **UE AI Semantic Bridges** |
| :--- | :--- | :--- |
| **Complex Asset Authoring** | 20–50 sequential API calls; high token burn & half-broken assets on failure | **1-shot declarative DSL** validated before touching `/Game` |
| **Visual Self-Correction** | Blind generation — AI cannot verify rendered output | **Offscreen preview PNGs** let the AI inspect & fix layout/look issues automatically |
| **Existing Asset Safety** | Easy to overwrite manual tweaks, bindings, or animations | **Non-destructive incremental merge** preserves Event Graphs, C++ `BindWidget`, and opaque tracks (`track_ref`) |
| **Team Collaboration** | Binary `.uasset` black box — no readable diffs | **Plain-text, Git-diffable DSLs** with batch export/import across `/Game` |
| **AI Lock-In & Cost** | Often tied to proprietary wrappers or heavy multi-turn token spend | **100% local editor plugin** — works with the AI agent you already pay for |

## Available Plugins & Agent Skills

### 1. `ue-widget-creator` — [Widget Semantic Bridge](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)

Generate, preview, validate, and round-trip **native UE5 UMG Widget Blueprints and UI animations** from prompts, sketches, or design references.

- **50+ Native UMG Widgets** including `ListView` / `TileView` / `TreeView`, `RichTextBlock`, `RetainerBox`, `BackgroundBlur`, `SafeZone`, nested `UserWidget`, and `CustomWidget`
- **Non-Destructive Incremental Merge:** Keeps your existing Blueprint Event Graph, delegates, and C++ `UPROPERTY(meta=(BindWidget))` links intact
- **Lossless Native Animations:** Multi-section tracks, `CubicAuto`/`CubicBreak` tangents & weights, reflected tracks, and `track_ref` preservation for unsupported tracks
- **Built for C++, Blueprint & Scripting Workflows:** Full support for `is_variable`, `parent_class`, `design_size`, `UserObjectListEntry`, and `LOCTABLE` localization
- **60-Second Setup:** Enable the plugin in UE5 → click **Download Agent Skill** inside `AIBridge -> Widget Semantic Bridge` → prompt your AI agent

- [Get Widget Semantic Bridge on Fab](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)
- [Showcase Video](https://www.youtube.com/watch?v=OsDRfoziQg8)
- [Full Guide & C++ / Blueprint Quick Start](docs/ue-widget-creator.en.md)

### 2. `ue-material-creator` — Material Semantic Bridge

Generate, preview, validate, and round-trip **native Unreal Engine `Material` graphs and `MaterialInstanceConstant` assets** with AI agents.

- Author and edit `.materialdsl` for full material graphs and material instances within the reflected `MaterialExpression*` support surface
- Validate, normalize, and render material preview images so AI agents can visually evaluate shaders and self-correct before final import
- Single-asset and project-wide batch import/export with clean graph node layout (`graph.result_pos`)

- [Showcase Video](https://youtu.be/yN9iPlmiWok)
- [Full Guide](docs/ue-material-creator.en.md)

## Supported AI Coding Agents

Works out of the box with any `SKILL.md` / `AGENTS.md`-compatible agent (local, no extra cloud account required):

- **Claude Code** (`.claude/skills/`)
- **Codex / Gemini CLI / GitHub Copilot / Trae / OpenCode** (`.agents/skills/`)

## Community & Support

- **Discord (Support, Showcase & Feature Requests):** [Join our Discord](https://discord.gg/gbbPGeVXw9)
- **Bug Reports & Issues:** [GitHub Issues](https://github.com/jokance/ue-ai-semantic-bridges/issues)
