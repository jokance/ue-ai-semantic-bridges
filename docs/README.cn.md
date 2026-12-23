# UE AI Semantic Bridges — Unreal Engine 5 生产级 AI Agent 工作流套件

[English](../README.md) | 中文 | [日本語](README.ja.md) | [한국어](README.ko.md)

把你已有的 **Claude Code、Codex、Gemini CLI、GitHub Copilot、Trae** 变成生产级 Unreal Engine 5 资产工程师——基于确定性、Git 友好的语义文本 DSL，**零插件月费订阅**，支持**无损双向回环编辑**。

## 为什么选择声明式语义桥接，而不是原始 MCP / Python 脚本？

| 核心维度 | 原始 MCP / 零散 Python API 调用 | **UE AI Semantic Bridges** |
| :--- | :--- | :--- |
| **复杂资产生成** | 需要 20–50 轮连续工具调用，Token 消耗高，中途报错容易留下残缺资产 | **一次生成完整声明式 DSL**，导入 `/Game` 前完成确定性预检 |
| **视觉自检闭环** | 盲生成，AI 看不到实际渲染效果 | **离屏渲染预览图 PNG**，AI 看图自动发现溢出/对齐问题并自行修复 |
| **已有资产安全** | 容易冲掉手调属性、逻辑绑定或复杂动画 | **无损增量合并**，完整保留 Event Graph、C++ `BindWidget` 与复杂原生轨道（`track_ref`） |
| **团队协作管理** | 二进制 `.uasset` 黑盒，无法做可读 Diff | **纯文本缩进 DSL**，天然支持 Git Diff、PR 审查与全项目批量同步 |
| **AI 锁死与成本** | 常需额外云端账号或反复多轮对话费 Token | **100% 本地编辑器插件**，直接复用你已有的主流 AI Agent |

## 可用插件与 Agent Skills

### 1. `ue-widget-creator` — [Widget Semantic Bridge](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)

根据文字需求、草图或设计稿，让 AI Agent 生成、预览、校验并无损导入**原生 UE5 UMG Widget Blueprint 与控件动画**。

- **50+ 原生 UMG 控件覆盖**：涵盖常用布局与交互控件、`ListView` / `TileView` / `TreeView`、`RichTextBlock`、`RetainerBox`、`BackgroundBlur`、`SafeZone`、嵌套 `UserWidget` 与 `CustomWidget`
- **无损增量合并**：同名同类型控件自动复用，完整保留已有蓝图 Event Graph、Delegate 与 C++ `UPROPERTY(meta=(BindWidget))` 绑定
- **原生 UMG 动画无损回环**：支持多 Section 轨道、`CubicAuto`/`CubicBreak` 切线与权重、反射属性轨道，以及通过 `track_ref` 无损保留非语义原生轨道
- **全面适配 C++ / 蓝图 / 脚本团队**：原生支持 `is_variable`、`parent_class`、`design_size`、`UserObjectListEntry` 与 `LOCTABLE` 多语言本地化
- **60 秒上手**：在 UE5 启用插件 → 打开 `AIBridge -> Widget Semantic Bridge` 一键点击 **Download Agent Skill** → 向 AI 下达界面需求

- [前往 Fab 获取 Widget Semantic Bridge](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)
- [演示视频](https://www.youtube.com/watch?v=OsDRfoziQg8)
- [完整使用指南（含 C++ / 蓝图快速接入）](ue-widget-creator.cn.md)

### 2. `ue-material-creator` — Material Semantic Bridge

让 AI Agent 生成、预览、校验并回环编辑**原生 Unreal Engine `Material` 材质图与 `MaterialInstanceConstant` 材质实例**。

- 在反射校验的 `MaterialExpression*` 支持面内编写和修改 `.materialdsl`
- 导入前自动校验、规范化并输出材质预览图，让 AI 能够视觉自评并迭代修复后再写入最终资产
- 支持单资产与全项目批量导入/导出，并保持清晰的节点图布局（`graph.result_pos`）

- [演示视频](https://youtu.be/yN9iPlmiWok)
- [完整使用指南](ue-material-creator.cn.md)

## 支持的 AI 编程 Agent

开箱兼容所有支持 `SKILL.md` / `AGENTS.md` 的本地 Agent 工具，无需任何额外云端订阅：

- **Claude Code**（`.claude/skills/`）
- **Codex / Gemini CLI / GitHub Copilot / Trae / OpenCode**（`.agents/skills/`）

## 社区与支持

- **Discord（技术支持、作品展示与需求反馈）**：[加入 Discord](https://discord.gg/gbbPGeVXw9)
- **问题反馈**：[GitHub Issues](https://github.com/jokance/ue-ai-semantic-bridges/issues)
