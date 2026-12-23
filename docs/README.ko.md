# UE AI Semantic Bridges — Unreal Engine 5 프로덕션 AI Agent 워크플로 스위트

[English](../README.md) | [中文](README.cn.md) | [日本語](README.ja.md) | 한국어

이미 사용 중인 **Claude Code, Codex, Gemini CLI, GitHub Copilot, Trae**를 프로덕션급 Unreal Engine 5 애셋 엔지니어로 확장합니다. 결정론적이고 Git 친화적인 시맨틱 텍스트 DSL을 통해 **별도 플러그인 월 구독료 없이** **비파괴 양방향 라운드트립 편집**을 제공합니다.

## 왜 단순 MCP / Python 스크립트보다 선언적 DSL 브리지인가?

| 비교 항목 | 단순 MCP / 개별 Python API 호출 | **UE AI Semantic Bridges** |
| :--- | :--- | :--- |
| **복잡한 애셋 생성** | 20–50회 연속 도구 호출로 토큰 소모가 크고, 중간 오류 시 깨진 애셋 잔존 | **단일 선언적 DSL**로 `/Game` 반영 전 결정론적 사전 검증 완료 |
| **시각적 자가 검증** | 실제 렌더링 결과를 보지 못한 블라인드 생성 | **오프스크린 미리보기 PNG**를 AI가 직접 확인해 레이아웃/클리핑 자동 수정 |
| **기존 애셋 보호** | 수동 조정, 바인딩, 애니메이션이 덮어써질 위험 | **비파괴 증분 병합**으로 Event Graph, C++ `BindWidget`, 미지원 트랙(`track_ref`) 보존 |
| **팀 협업 및 버전 관리** | 바이너리 `.uasset`은 diff 리뷰 불가 | **텍스트 DSL**로 Git Diff, PR 리뷰 및 `/Game` 일괄 동기화 지원 |
| **AI 종속성 및 비용** | 다회성 호출 토큰 부담 또는 별도 래퍼 의존 | **100% 로컬 에디터 플러그인** — 기존 AI Agent 그대로 사용 |

## 제공 플러그인 및 Agent Skills

### 1. `ue-widget-creator` — [Widget Semantic Bridge](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)

프롬프트, 스케치, 디자인 시안으로 **네이티브 UE5 UMG Widget Blueprint와 UI 애니메이션**을 생성·미리보기·검증·비파괴 가져오기 합니다.

- **50종 이상의 네이티브 UMG 위젯 지원**: 레이아웃 패널, 기본 컨트롤, `ListView` / `TileView` / `TreeView`, `RichTextBlock`, `RetainerBox`, `BackgroundBlur`, `SafeZone`, 중첩 `UserWidget` 및 `CustomWidget`
- **비파괴 증분 병합**: 기존 Blueprint Event Graph, Delegate, C++ `UPROPERTY(meta=(BindWidget))` 참조를 안전하게 유지
- **무손실 네이티브 애니메이션 라운드트립**: 멀티 섹션 트랙, `CubicAuto`/`CubicBreak` 탄젠트 및 가중치, 리플렉션 트랙, 미지원 트랙용 `track_ref` 보존
- **C++ / Blueprint / 스크립트 환경 전면 지원**: `is_variable`, `parent_class`, `design_size`, `UserObjectListEntry`, `LOCTABLE` 로컬라이제이션 지원
- **60초 빠른 시작**: UE5에서 플러그인 활성화 → `AIBridge -> Widget Semantic Bridge`에서 **Download Agent Skill** 원클릭 → AI Agent에 UI 요청

- [Fab에서 Widget Semantic Bridge 받기](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)
- [쇼케이스 영상](https://www.youtube.com/watch?v=OsDRfoziQg8)
- [전체 가이드 (C++ / Blueprint 연동 포함)](ue-widget-creator.ko.md)

### 2. `ue-material-creator` — Material Semantic Bridge

AI Agent로 **네이티브 Unreal Engine `Material` 그래프 및 `MaterialInstanceConstant`**를 생성·미리보기·검증·라운드트립 편집합니다.

- 리플렉션으로 검증된 `MaterialExpression*` 지원 범위 내에서 `.materialdsl` 작성 및 수정
- 가져오기 전 검증·정규화 및 머티리얼 미리보기 이미지 렌더링으로 AI 자가 평가 및 수정 지원
- 단일 애셋 및 프로젝트 전체 일괄 가져오기/내보내기와 깔끔한 그래프 배치(`graph.result_pos`) 지원

- [쇼케이스 영상](https://youtu.be/yN9iPlmiWok)
- [전체 가이드](ue-material-creator.ko.md)

## 지원 AI 코딩 Agent

`SKILL.md` / `AGENTS.md` 호환 로컬 Agent에서 별도 클라우드 계정 없이 즉시 동작합니다:

- **Claude Code** (`.claude/skills/`)
- **Codex / Gemini CLI / GitHub Copilot / Trae / OpenCode** (`.agents/skills/`)

## 커뮤니티 및 지원

- **Discord (지원, 쇼케이스, 기능 제안)**: [Discord 참여하기](https://discord.gg/gbbPGeVXw9)
- **버그 리포트**: [GitHub Issues](https://github.com/jokance/ue-ai-semantic-bridges/issues)
