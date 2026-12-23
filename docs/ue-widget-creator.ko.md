# ue-widget-creator 가이드

`ue-widget-creator`를 **[Widget Semantic Bridge](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)** 플러그인과 함께 사용하면 **Claude Code, Codex, Gemini CLI, GitHub Copilot, Trae**를 프로덕션급 Unreal Engine 5 UMG 엔지니어로 활용할 수 있습니다. 텍스트 요구사항이나 디자인 시안에서 네이티브 **Widget Blueprint(`WBP_*`)와 UMG 애니메이션**을 생성하고, 오프스크린 미리보기로 시각 검증한 뒤 비파괴 방식으로 프로젝트에 가져옵니다.

![커버](../assets/cover_main.jpg)

## 이것은 무엇인가

이 워크플로는 Unreal 프로젝트 내부에서 로컬로 동작하는 두 가지 경량 구성요소로 이루어집니다(별도 클라우드 계정이나 플러그인 월 구독료 없음):

- **`WidgetSemanticBridge`** ([Fab 플러그인](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)): 기존 WBP 내보내기, `.widgetdsl` 검증, 오프스크린 미리보기 렌더링, `/Game` 비파괴 가져오기를 수행하는 C++ 에디터 플러그인.
- **`ue-widget-creator`** (오픈소스 Agent Skill): UI 요구사항 또는 참고 스크린샷 분석, 지원 위젯/애니메이션 범위 내 DSL 작성, 미리보기 이미지 자가 검수 및 레이아웃 수정을 AI Agent에게 안내하는 워크플로 정의.

## 왜 단순 MCP / 스크립트 대신 선언적 Widget DSL인가?

- **복잡한 화면을 한 번에 생성**: 인벤토리 그리드, 미션 대시보드, 특성 트리, 설정 창, HUD 등을 20–50회의 불안정한 API 호출 대신 검증된 단일 파일로 생성합니다.
- **미리보기 이미지 기반 시각 자가 수정 루프**: 애셋을 수정하기 전에 `.widgetdsl`을 검증하고 미리보기 PNG(`Saved/WidgetDSLPreview/.../*.png`)를 렌더링하므로 AI가 텍스트 잘림, 오버플로, 정렬 오류를 스스로 찾아 고칩니다.
- **비파괴 라운드트립 안전성(기존 블루프린트 보호)**: 기존 Widget Blueprint를 업데이트할 때 증분 병합을 사용합니다. 동일 이름·클래스 위젯을 재사용하면서 **기존 Event Graph, Delegate, 선언되지 않은 프로퍼티, C++ `BindWidget` 참조를 그대로 보존**하며, 미지원/복잡한 Sequencer 트랙도 Base64 없이 `track_ref`로 무손실 유지합니다.
- **C++ / Blueprint / 스크립트 워크플로 완벽 호환**: 위젯 계층, 변수(`is_variable "true"`), 부모 클래스(`parent_class`), `UserObjectListEntry`, 애니메이션이 명확한 텍스트로 정리되므로 **C++ `UPROPERTY(meta=(BindWidget))`, Blueprint 연결, Lua / TypeScript / Python UI 컨트롤러** 모두와 정확하게 맞물립니다.
- **Git 친화적인 팀 파이프라인**: 텍스트 기반 `.widgetdsl`로 Pull Request Diff 리뷰, `LOCTABLE` / `NSLOCTEXT` 다국어 관리, `/Game` 전체 일괄 동기화가 가능합니다.

## 60초 빠른 시작

### 1. 플러그인 설치 및 활성화

Fab 링크: **[Widget Semantic Bridge](https://www.fab.com/listings/92270793-0b09-406a-81b9-d6f9f307044f)**

두 가지 설치 방식을 모두 지원합니다:

- 엔진 플러그인(Fab 기본 `Install to Engine`): `<Engine>/Plugins/.../WidgetSemanticBridge`
- 프로젝트 플러그인: `<Project>/Plugins/WidgetSemanticBridge`

Unreal Editor에서 `Edit -> Plugins`로 이동해 `WidgetSemanticBridge`를 활성화하고 필요 시 에디터를 재시작합니다.

### 2. 원클릭 Agent Skill 설치

Unreal Editor에서 **`AIBridge -> Widget Semantic Bridge`**를 열고 **`Download Agent Skill`**을 클릭해 `ue-widget-creator`를 프로젝트 루트에 설치합니다(`Browse`로 원하는 경로 지정 가능):

![](../assets/ue-widget-creator-download-skill.png)

사용 중인 AI Agent 도구별 설치 경로:

- **Claude Code**: `.claude/skills/ue-widget-creator/`
- **Codex / Gemini CLI / GitHub Copilot / Trae / OpenCode** (`AGENTS.md` 호환 도구 전반): `.agents/skills/ue-widget-creator/`

[GitHub](https://github.com/jokance/ue-ai-semantic-bridges/tree/main)에서 ZIP을 내려받아 `skills/ue-widget-creator` 폴더를 해당 경로에 복사할 수도 있습니다:

![](../assets/download-github-skill.png)

스킬 폴더를 저장소에 커밋해 두면 팀원 및 자동화 환경이 동일한 워크플로 규칙을 공유할 수 있습니다.

### 디렉터리 구조

```text
.agents/   (또는 .claude/)
  skills/
    ue-widget-creator/
      agents/
      references/
      scripts/
      .version
      SKILL.md
```

## 지원 범위 및 명확한 경계

**최적의 활용 사례:**

- 텍스트 설명, 와이어프레임, 디자인 스크린샷으로 프로덕션급 UMG 레이아웃 생성
- **기존 Event Graph 및 바인딩을 깨뜨리지 않고** 기존 Widget Blueprint 증분 수정(테마 교체, 반응형 레이아웃 개선, 위젯 추가, `LOCTABLE` 로컬라이제이션 일괄 갱신)
- UMG 애니메이션 제작 및 무손실 라운드트립(`CubicAuto`/`CubicBreak` 탄젠트·가중치, 멀티 섹션 트랙, 리플렉션 트랙, `track_ref` 보존)
- 가져오기 전 검증, 오프스크린 미리보기, Git Diff 추적, 프로젝트 일괄 동기화

**의도적 제외 범위(C++ / Blueprint / 스크립트 코드에 안전하게 위임):**

- `.widgetdsl` 내부에서 Blueprint Event Graph 노드 로직 직접 생성(기존 Event Graph는 가져오기 시 손상 없이 보존됩니다)
- 런타임 리스트 데이터 바인딩 및 동적 Delegate 연결

## AI Agent 프롬프트 활용법

권장 루프(**Claude Code, Codex, Gemini CLI, GitHub Copilot, Trae** 지원):

1. Unreal 프로젝트 루트를 AI Agent 작업 디렉터리로 엽니다.
2. `ue-widget-creator` skill 사용을 명시하고 UI 요구사항이나 참고 디자인 이미지를 전달합니다.
3. Agent가 `.widgetdsl`(애니메이션 및 C++/Blueprint 바인딩용 `is_variable "true"` 포함)을 생성/수정하도록 합니다.
4. `validate`와 미리보기 PNG 렌더링을 실행해 AI가 레이아웃 문제를 직접 확인하고 수정하도록 합니다.
5. 검증된 `.widgetdsl`을 `/Game/.../WBP_*`로 가져옵니다.

> **모델 팁**: 추론 및 비전(이미지 인식)을 지원하는 최신 주력 모델(Claude, GPT, Gemini 플래그십 모델 등)을 사용하면 디자인 시안 변환과 렌더링 미리보기 자가 수정에서 가장 뛰어난 품질을 얻을 수 있습니다.

### 프롬프트 예시

**Codex / CLI Agent:**

```shell
cd /path/to/your/project
codex
$ue-widget-creator Create a full-screen sci-fi inventory widget (WBP_InventoryScreen) with a 4x7 item slot grid on the left, an item details panel on the right, and a smooth Intro fade/slide animation. Mark the grid, title, icon, description, and Close button as variables for C++ BindWidget.
```

**Claude Code / GitHub Copilot / 대화형 Agent:**

```text
ue-widget-creator skill을 사용해 주세요. 기존 Event Graph를 보존하기 위해 먼저 /Game/UI/WBP_MainMenu를 .widgetdsl로 내보낸 뒤, 다크 차콜 + 앰버 테마로 색상을 업데이트하고 is_variable "true"인 Settings 버튼을 추가해 주세요. 미리보기로 간격을 확인한 다음 증분 가져오기 해주세요.
```

## C++ (`BindWidget`) 및 Blueprint 완벽 연동

`Widget Semantic Bridge`는 표준 Unreal C++ 및 Blueprint 아키텍처와 자연스럽게 통합됩니다:

1. `.widgetdsl`에 `parent_class "/Script/MyGame.UMyInventoryWidget"`(또는 Blueprint 부모 클래스)를 선언하고 제어할 위젯에 `is_variable "true"`를 표시합니다.
2. `/Game/UI/WBP_InventoryScreen`으로 가져옵니다.
3. C++에서 디자이너 수작업 없이 동일한 이름으로 즉시 바인딩합니다:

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

UMG Designer에서 수동으로 수정한 뒤에도 `.widgetdsl`을 다시 내보내면 **C++, Blueprint, Lua, TypeScript, Python** 어떤 언어로 UI 로직을 작성하든 AI가 최신 계층 구조와 항상 동기화됩니다.

## 출력 파일

- DSL 파일(애니메이션 포함): `.ue_dsl/WidgetDSL/.../WBP_*.widgetdsl`
- 오프스크린 미리보기 이미지: `Saved/WidgetDSLPreview/.../*.png`
- 가져온 네이티브 Widget Blueprint: `/Game/.../WBP_*`

## 에디터 패널 가이드

메인 패널은 **`AIBridge -> Widget Semantic Bridge`**에서 엽니다. Content Browser에서 Widget Blueprint를 우클릭해 **`Export To Widget DSL`**로 단일 내보내기도 가능합니다.

![Widget Semantic Bridge 패널](../assets/widget_panel.jpg)

### 1. 프로젝트 전체 일괄 내보내기 / 가져오기

- **`Export All WBPs`**: `/Game` 아래 모든 Widget Blueprint를 폴더 구조를 유지한 채 `<Project>/.ue_dsl/WidgetDSL`로 일괄 내보냅니다.
- **`Import New/Changed DSLs`**: 신규 파일 또는 이전보다 내용이 변경된 `.widgetdsl`만 감지해 대응하는 `/Game` 경로로 일괄 가져옵니다.

*(팁: 에디터에서 `/Game` 아래 Widget Blueprint를 수동 저장하면 매핑된 `.widgetdsl`도 자동으로 최신화됩니다.)*

### 2. 단일 파일 가져오기 (`Import DSL Into Widget Blueprint`)

- `<Project>/.ue_dsl/WidgetDSL` 아래 파일을 선택하면 `Target WBP`가 자동 매핑됩니다.
- 먼저 **`Validate`**로 구문과 속성을 검증한 뒤 **`Import DSL`**을 클릭하세요.

### 3. 단일 파일 내보내기 (`Export Widget Blueprint To DSL`)

- `/Game` 아래 대상 Widget Blueprint를 선택하고 **`Export DSL`**을 클릭합니다.
- UMG Designer에서 수동 편집한 결과를 Git이나 AI 워크플로로 동기화할 때 유용합니다.
