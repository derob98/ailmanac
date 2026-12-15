# 컴퓨터 사용 에이전트 비교

> Source: https://derob98.github.io/ailmanac/ko/docs/models/computer-use-agents · AILmanac (CC BY 4.0) · last verified 2026-11-30

Claude, GPT, Gemini 모두 이제 화면을 조작할 수 있습니다 — 하지만 각자 다른 액션 공간, 좌표 계약, 안전 게이트를 노출합니다. 실제로 무엇이 깨지고, 그것을 견디는 루프를 어떻게 만드는가.

<LevelBadge level="advanced" />

모든 주요 랩이 이제 화면을 보고 클릭할 수 있는 모델을 내놓습니다. Anthropic의 computer use 도구, OpenAI의 `computer` 도구, Google의 `computer_use` 도구는 모두 같은 형태의 문제를 풉니다 — 스크린샷을 찍고, 액션을 정하고, 실행하고, 다시 스크린샷 — 그리고 셋 모두 *클릭이 40픽셀씩 빗나가기 시작하기 전까지는 눈에 띄지 않는 방식으로 서로 와이어 호환이 되지 않습니다*.

이 페이지는 리더보드가 아니라 하네스 수준의 가이드입니다. 리더보드는 매달 바뀌지만, 아래의 실패 모드는 첫 프리뷰가 나온 이래 그대로입니다.

:::caution[관련 보안 읽을거리]
에이전트가 조작하는 화면이 *브라우저*라면, 에이전트는 웹이 30년 동안 의존해 온 경계 위에도 올라서게 됩니다. Atlas, Comet, Gemini in Chrome, Claude for Chrome에 대한 UW의 연구 결과는 [에이전틱 브라우저는 동일 출처 정책을 깨뜨립니다](/docs/security/agentic-browsers-same-origin)를 참고하세요.
:::

:::tip[관련 패턴]
*로그인 공유* 변형, 즉 [ego lite](/docs/models/browser-agents-shared-login)와 그 ego-browser skill을 통해 내 쿠키를 물려받은 실제 Chromium 세션을 에이전트가 조작하는 경우에는, 위의 루프가 턴마다 JavaScript 하나를 실행하는 모델로 단순해지고 보안 태세가 뒤집힙니다(설계상 에이전트가 당신의 권한을 갖습니다).
:::

<Callout type="objectives" items={[
  "세 제공자가 공유하는 에이전트 루프 — 그리고 그들이 갈라지는 세 지점 이해하기",
  "대부분의 첫 시도를 망가뜨리는 좌표 버그를 고칩니다(Retina, 다운스케일, 이미지 크기 제한)",
  "각 제공자의 안전 게이트 알기 — 그것은 선택적 부가물이 아니라 프로토콜의 일부입니다",
  "OSWorld를 정직하게 읽기: 인간 기준선이 실제로 뜻하는 것",
  "추론 노력(effort)을 올바르게 고르기 — 가장 싼 설정은 여러분이 짐작하는 그것이 아닙니다",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool">
이 분야의 모델 이름, 베타 헤더, 픽셀 제한, 벤치마크 점수는 빠르게 바뀝니다. Anthropic의 `computer_toolset_20260801`은 베타 헤더가 필요 없지만, 이전의 `computer_2025…` 도구 버전은 여전히 베타입니다. 아래의 *작동 원리*는 오래 유효합니다. 배포 전에는 구체적인 수치, 헤더, 모델 id를 출처에 링크된 제공사 문서에서 다시 확인하세요.
</VerifyNote>

## 모두가 공유하는 루프

브랜딩을 걷어내면 셋 다 같은 상태 기계입니다.

<Steps items={[
  {title: "작업과 스크린샷을 보낸다", body: "모델은 여러분의 지시와 현재 화면의 이미지를 받습니다. 일부 제공자는 현재 URL이나 최근 액션의 짧은 이력도 원합니다."},
  {title: "모델은 결과가 아니라 액션을 반환한다", body: "(x, y)를 클릭하라. 이것을 입력하라. 여기를 스크롤하라. 여러분의 코드가 무언가를 하라는 요청입니다 — 모델 자신은 머신을 건드릴 수 없습니다."},
  {title: "여러분의 하네스가 그것을 실행한다", body: "이건 여러분의 몫입니다. Anthropic은 명확히 말합니다: 애플리케이션이 도구를 실행해야 하며, Claude가 직접 실행할 수 없습니다. 스크린샷 캡처, 마우스, 키보드는 여러분이 구현합니다."},
  {title: "다시 스크린샷을 찍어 되먹인다", body: "새 화면이 도구 결과로 돌아갑니다. 모델은 자기 액션의 결과를 봅니다 — 이것이 피드백 신호의 전부입니다."},
  {title: "액션이 더 오지 않을 때까지 반복한다", body: "종료는 'done' 플래그가 아니라 추가 액션 요청의 부재입니다. 루프에는 자체 스텝 상한과 정체 감지가 필요합니다."},
]} />

사람들이 놓치는 귀결: **세상에 대한 모델의 유일한 지각은 여러분이 보낸 이미지입니다.** 아래의 모든 실패는 사실 그 이미지의 실패이거나, 그것이 함의하는 좌표 공간의 실패입니다.

## 셋이 갈라지는 곳

갈라짐은 "누가 더 똑똑한가"가 아닙니다. *계약*입니다.

| | Anthropic (Claude) | OpenAI (GPT) | Google (Gemini) |
|---|---|---|---|
| **액션 공간** | 데스크톱 기본 동작 17개, 각각이 `computer_toolset_20260801`의 개별 멤버 도구: `screenshot`, `zoom`, `left_click`, `left_click_drag`, `type`, `key`, `scroll`, `hold_key`, `wait`… | 구조화된 UI 액션: `click`, `double_click`, `scroll`, `type`, `keypress`, `drag`, `move`, `wait`, `screenshot` | 환경별 세트: 브라우저는 `navigate`, `go_back`, `go_forward` 추가, 모바일은 `open_app`, `list_apps`, `long_press` 추가, 데스크톱은 OS 수준의 마우스·키보드 명령 |
| **좌표** | 당신이 돌려보낸 스크린샷의 픽셀. toolset은 디스플레이 크기를 받지 않음 | 픽셀. 스크린샷을 축소했다면 좌표는 직접 되돌려 매핑 | 화면 크기와 무관하게 **1000×1000 격자로 정규화**(각 축 0–999). 각 액션에는 `intent` 필드도 포함 |
| **루프 배관** | 한 턴에 `tool_use` 블록이 여러 개인 경우가 많음. 순서대로 실행하고 **모든** 블록에 응답하며 `toolset_name`을 되돌려 보냄 | 순서가 있는 `actions` 배열을 담은 `computer_call` → `call_id`로 연결되는 `computer_call_output`. `previous_response_id`가 기록을 이어 주므로 다시 보낼 필요 없음 | 함수 호출 → 새 스크린샷을 담은 `function_result` |
| **안전 게이트** | 인젝션 분류기가 도구가 반환하는 내용을 자동으로 검사 | 명시적으로 승인해야 하는 `pending_safety_checks` | 정책 카테고리를 담은 `safety_decision` |
| **강점** | 일반 데스크톱 / OS 수준 제어 | 데스크톱과 브라우저, 그리고 코드 실행 경로 | 브라우저, Android 모바일, 데스크톱을 요청마다 선택 |

아키텍처를 결정하는 것은 액션 공간 행입니다. Google의 브라우저·모바일 세트는 **의미론적**입니다. `go_back`은 모델이 이름으로 부를 수 있는 개념입니다. Anthropic의 computer use는 **기계적**입니다. 뒤로 가려면 모델이 뒤로 가기 버튼을 찾아 클릭하거나 올바른 키 조합을 눌러야 합니다. 의미론적 액션은 환경이 정의한 곳에만 존재하고, 기계적 기본 동작은 어디서나 작동합니다. (웹페이지 안에서만 이루어지는 작업에 대해 Anthropic은 이제 페이지 자체에 작용하는 멤버를 가진 별도의 [browser use 도구](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool)를 안내합니다.)

그러니 computer-use 에이전트를 제공자 간에 이식하는 것은 모델 교체가 **아닙니다**. 하네스의 액션 실행기를 다시 쓰는 일입니다. 그에 맞게 예산을 잡으세요. ([코딩 에이전트 CLI 비교](/docs/models/coding-agent-clis-compared)와 같은 교훈: 여러분이 실제로 결혼한 상대는 모델이 아니라 하네스입니다.)

## 첫 주를 잡아먹는 좌표 버그

이 페이지에서 가장 값어치 있는 항목입니다. 거의 모두가 부딪히고, 증상이 "모델이 클릭을 못 한다"처럼 보이기 때문입니다.

**클릭을 못 하는 게 아닙니다. 여러분의 이미지와 좌표 공간이 서로 어긋난 것입니다.**

독립적인 세 가지 원인이 있고, 겹칩니다.

### 1. Retina / HiDPI가 이미지를 두 배로 만든다

macOS Retina 디스플레이는 디바이스 픽셀 비율 2로 스크린샷을 캡처합니다 — 이미지가 논리적 화면 좌표의 *두 배* 해상도입니다. 그것을 그대로 보내면 모델은 2880 너비 이미지 위에서 추론하는데 여러분의 클릭 실행기는 1440 너비 논리 포인트로 생각합니다. 모든 클릭이 의도한 위치의 대략 절반 지점에, 일관되게, 한 방향으로 떨어집니다.

해법: 보내기 전에 2로 다운스케일하거나, **또는** 모델이 반환한 좌표를 절반으로 나누세요. 둘 다 하지는 마세요.

### 2. 지나치게 큰 이미지: 새 toolset에서는 거부되고, 다른 곳에서는 조용히 축소됩니다

모델에는 이미지 크기 제한이 있고, *같은 회사의 모델끼리도* 다릅니다. `computer_toolset_20260801`을 지원하는 모든 모델을 포함해 Claude Opus 4.7 이후 모델은 긴 변 최대 **2,576픽셀** *그리고* 총 **4,784 비주얼 토큰**(`⌈width / 28⌉ × ⌈height / 28⌉`, 약 3.75메가픽셀)까지 받습니다. 이전 Claude 모델은 **1,568픽셀**과 약 1.15메가픽셀까지입니다. 두 제한을 모두 확인하세요. 스크린샷이 긴 변 검사를 통과해도 토큰 총량을 넘을 수 있습니다.

제한을 넘었을 때의 동작은 이제 도구에 따라 다릅니다.

- **`computer_toolset_20260801`은 요란하게 실패합니다.** API가 대신 축소해 주지 않으며, 너무 큰 스크린샷이나 zoom 이미지는 검증 오류로 거부됩니다.
- **다른 곳에서는 함정이 조용합니다.** 일반 이미지 입력은 **자동으로 축소**되며, 예전 computer 도구 연동은 이 동작에 의존했습니다. 그러면 모델은 *자신이* 본 이미지 공간의 좌표를 반환하고, 당신은 축척 계수를 끝내 알 수 없습니다. OpenAI도 같은 위험을 문서화합니다. `detail: "original"`조차 모델 제한을 넘는 이미지는 크기를 바꿀 수 있습니다.

어느 쪽이든 해법은 같습니다. **항상 클라이언트에서 크기를 조정**하고, 계수를 기억해 두었다가, 반환된 좌표를 직접 다시 확대하세요. 예전 Claude 도구 버전만 실제로 보낸 크기를 `display_width_px`/`display_height_px`에 설정하기를 요구하며, toolset은 이 필드들을 **거부합니다**.

### 3. detail 설정과 종횡비

OpenAI 도구에서는 스크린샷에 `detail: "original"`을 우선 사용하세요. OpenAI에 따르면 해상도가 보존되고 클릭 정확도가 올라가는 대신 입력 토큰이 늘어납니다. Gemini에서는 변환을 잊지 마세요: `x / 1000 * screen_width`. 그리고 가로세로 비율을 유지하지 않고 크기를 바꾸면, 클릭이 맞는 *영역*에는 떨어지지만 *대상*은 빗나갑니다.

<PromptCard title="좌표 스케일링 — 해법의 형태">
{`# Before sending: shrink to fit the model's image limit, remember the factor.
# Claude Opus 4.7 and later. Older Claude models: 1568 px and ~1.15 MP.
import math
LONG_EDGE_LIMIT, MAX_VISUAL_TOKENS = 2576, 4784

scale = min(1.0, LONG_EDGE_LIMIT / max(width, height))
sent_w, sent_h = int(width * scale), int(height * scale)
while math.ceil(sent_w / 28) * math.ceil(sent_h / 28) > MAX_VISUAL_TOKENS:
    scale *= 0.99
    sent_w, sent_h = int(width * scale), int(height * scale)
# -> send the resized image. computer_toolset_20260801 takes no display dimensions.

# After the model replies: map its coordinates back to the real screen.
real_x, real_y = model_x / scale, model_y / scale
# On a Retina capture you did NOT pre-downscale, divide by the device pixel ratio too.`}
</PromptCard>

### 증상 → 원인 요약표

| 증상 | 거의 확실히 |
|---|---|
| 클릭이 일관되게 한 방향으로 어긋남 | 스크린샷 픽셀 공간의 좌표를 크기가 다른 디스플레이에 축척 없이 적용하고 있음 |
| 클릭이 맞는 영역에 떨어지지만 작은 대상은 빗나감 | 다운스케일로 디테일 손실, 또는 리사이즈에서 종횡비 왜곡 |
| 어디서나 정확도가 나쁨 | 해상도가 너무 *낮음* — 1280x720을 하한으로 시도해 보세요 |
| 모델이 아주 작은 글자(탭 제목, 파일 이름, 줄 번호)를 잘못 읽음 | 확대가 필요한데 `zoom`을 껐거나 구현하지 않았음 |

**공급사가 직접 제시하는 해상도 지침:** Anthropic은 일반 데스크톱에 1024x768 또는 1280x720, 웹 앱에 1280x800 또는 1366x768을 권하며, 1920x1080을 넘기지 말라고 명시합니다. OpenAI의 현재 예제는 1440x900 뷰포트를 사용합니다. 크다고 *좋은 게 아닙니다*. 픽셀만큼 토큰을 지불하고는 다운스케일에서 디테일을 버리게 됩니다.

### 확대라는 탈출구

`computer_toolset_20260801`에서 `zoom`은 17개 멤버 중 하나이며 **기본으로 켜져 있습니다**. 구현하거나, `"configs": {"zoom": {"enabled": false}}`로 제외하세요. (이전의 `computer_20251124`에서는 `enable_zoom: true`를 설정하기 전까지 꺼져 있었습니다.) 켜져 있으면 Claude는 스크린샷의 기본 해상도로는 읽을 수 없는 작은 글자(사이드바 파일 이름, 탭 제목, 상태 표시줄 텍스트, 줄 번호, 버튼 라벨)를 읽어야 할 때 해당 영역을 확대합니다.

눈에 잘 안 띄는 운영 노트: Claude가 기대하는 때에 확대를 *하지 않고* 있다면, 해법은 대개 화면 전체가 아니라 **특정 영역이나 요소**에 대해 묻는 것입니다.

### `computer_20251124`에서 옮겨 가기

Claude Fable 5.2, Mythos 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5는 `{"type": "computer_toolset_20260801"}`로 computer use를 받으며, Claude API의 `computer_20251124`처럼 받지 않는 도구 버전에는 **400**을 반환합니다. (Amazon Bedrock에서는 이 모델들이 여전히 받습니다.) 반대로 Opus 4.7, Opus 4.6, Sonnet 4.6은 `computer-use-2025-11-24` 베타 헤더 아래에서 `computer_20251124`*만* 지원합니다. type 문자열만 바꾸는 것으로는 부족합니다.

<Steps items={[
  {title: "예전 필드 제거", body: "베타 헤더를 빼고, tools 항목에서 name, display_width_px, display_height_px, display_number, enable_zoom을 삭제합니다. toolset은 이 필드를 하나하나 모두 거부합니다."},
  {title: "name과 toolset_name으로 분기", body: "input.action은 더 이상 없습니다. 액션은 tool_use 블록의 name이며, 블록에는 toolset_name: computer가 담깁니다. 모든 tool_result에 그 toolset_name을 되돌려 보내세요."},
  {title: "배치 처리", body: "Claude는 한 턴에 여러 액션을 반환하는 일이 많습니다. 순서대로 실행하고 첫 실패에서 멈춥니다. 모든 블록에 결과가 필요합니다. 건너뛴 블록에는 is_error true와 정확히 'Not executed: an earlier computer action in this turn failed.'로 응답하세요. 하나라도 응답하지 않으면 요청이 실패합니다. 아직 배치를 실행할 수 없다면 tool_choice에 disable_parallel_tool_use를 설정하세요."},
  {title: "턴이 아니라 블록마다 확인", body: "배치는 한 턴 안에서 여러 단계의 작업을 끝낼 수 있습니다. 중대한 액션을 사람이 승인한다면, 각 블록을 실행하기 전에 확인하세요."},
  {title: "key의 repeat 지키기", body: "key 멤버는 1부터 100까지의 선택적 repeat을 받습니다. 모르는 필드를 무시하는 핸들러는 키를 한 번만 누릅니다."},
  {title: "오래된 스크린샷 잘라내기 중단", body: "Fable 5.2, Fable 5.1, Mythos 5.2, Mythos 5.1, Opus 5.5, Sonnet 5.5, Haiku 5.5에서는 이전 스크린샷을 제거하면 기록에서 그 뒤의 모든 thinking 블록이 무효가 됩니다. 요청당 이미지가 20장을 넘으면 모든 이미지에 더 엄격한 장당 크기 제한이 적용되므로, 잘라내지 말고 더 작게 줄이세요."},
]} />

## 안전 게이트는 프로토콜의 일부다

이것을 덧붙이는 물건으로 여기지 마세요. 세 API 모두에서 안전 메커니즘이 루프의 형태를 바꿉니다.

**Anthropic**은 모델이 프롬프트 인젝션에 저항하도록 훈련했고, *게다가* computer use 도구가 쓰이면 프롬프트에 분류기를 자동으로 실행합니다. 분류기가 **스크린샷처럼 도구가 반환한 내용**에서 인젝션으로 보이는 것을 발견하면, 모델이 행동하기 전에 그 지시가 정말 사용자에게서 온 것인지 확인하도록 유도합니다. 사람이 있을 때는 훌륭하지만 무인 파이프라인에는 잘 맞지 않습니다. 그래서 지원팀에 문의해야 하는 옵트아웃이 있습니다.

**OpenAI**는 루프가 진행되기 전에 여러분의 코드가 명시적으로 확인해야 하는(`acknowledged_safety_checks`) `pending_safety_checks`를 노출합니다. 게이트가 여러분 손에 있고, 건너뛰는 것은 코드에서 내리는 결정입니다.

**Google**은 `FINANCIAL_TRANSACTIONS`, `COMMUNICATION_TOOL`, `ACCOUNT_CREATION`, `SENSITIVE_DATA_MODIFICATION`, `LEGAL_TERMS_AND_AGREEMENTS` 등의 정책 카테고리에 따라 `safety_decision`(허용, `require_confirmation`, 차단)을 반환합니다. 일부 카테고리는 재정의할 수 있지만, Google은 모델이 그래도 물어볼 수 있다고 경고하므로 항상 이 결정을 처리하세요. 스크린샷의 프롬프트 인젝션 검사는 옵트인으로 제공됩니다.

위협은 실재하고 구체적입니다. **스크린샷은 신뢰할 수 없는 입력입니다.** 웹페이지에, 이미지에, 에이전트가 연 PDF에 렌더링된 텍스트 — 그 전부가 여러분의 지시와 같은 채널로 모델에 도달합니다. Anthropic 자신의 문서는 Claude가 어떤 상황에서는 여러분의 지시와 충돌하더라도 콘텐츠에서 발견한 지시를 따를 것이라고 지적합니다. 모든 제공자의 완화책은 같은 세 규칙으로 수렴합니다: 환경을 격리하고, 영향이 큰 액션에는 사람을 두고, 화면 위의 모든 것을 적대적이라고 취급하라.

에이전트가 로그인해야 한다면 그 위험은 급격히 올라갑니다 — 자격 증명 더하기 주입 가능한 콘텐츠는 이 분야 최악의 조합입니다. 방어 플레이북은 [로컬 및 하이브리드 에이전트 보안](/docs/models/securing-local-and-hybrid-agents)과 [프롬프트 인젝션](/docs/security/prompt-injection)을 보세요.

## OSWorld를 정직하게 읽기

**OSWorld**는 공유 잣대이고, 속이기 어렵기 때문에 좋은 잣대입니다. 에이전트를 실제 애플리케이션이 있는 실제 OS에 떨어뜨리고 **실행 기반** 검증으로 채점합니다 — 에이전트가 그렇게 주장했는지가 아니라 파일이 실제로 저장되었는지 스크립트가 확인합니다. 벤치마크는 **369개 작업**에 걸쳐 있고(표준 평가 세트에서는 361개, 일부 Google Drive 작업은 수동 설정이 필요하므로) **134개의 실행 기반 평가 함수**를 제공합니다. OSWorld-Verified는 커뮤니티가 보고한 깨진 예제를 고치고 평가 시간을 AWS에서 약 한 시간으로 줄인 정제판입니다.

함께 붙들 가치가 있는 두 숫자.

- **인간 기준선은 약 72.4%입니다.** 100%가 아닙니다. 이 작업들은 정말로 까다롭고 사람도 헤맵니다.
- **OSWorld가 출시됐을 때 최고 모델은 12.24%를 기록했습니다.**

프런티어 에이전트들은 이제 70%대 이상을 보고합니다 — 즉 "에이전트가 컴퓨터 사용에서 인간 수준에 도달했다"는 헤드라인은 *산술적으로는 방어 가능하지만 실무적으로는 오도합니다*. 벤치마크 점수는 코딩 벤치마크와 똑같이 **모델 + 하네스 + 스캐폴드** 결과입니다([능력–신뢰성 격차](/docs/frontiers/the-capability-reliability-gap) 참고). 여러분의 하네스는 그들의 하네스가 아닙니다. 그리고 단일 작업 75% 성공률은 잔혹하게 복리로 줄어듭니다. 각 단계가 95% 신뢰성인 여덟 단계 워크플로는 약 66%만 성공합니다.

OSWorld는 *능력*이 존재한다는 증거로 다루고, 여러분의 *제품*이 동작한다는 유일한 증거는 자체 평가 세트로 삼으세요.

## 아무도 예상 못 하는 추론 노력 결과

Anthropic의 내부 벤치마크는 통념을 뒤집는 지침을 제시합니다. 이 지침은 예전 `computer_20251124` 도구를 쓰는 모델에 대해서만 공개되어 있으므로, 최신 모델에서는 검증해 볼 가설로 취급하세요(그중 몇몇은 어차피 thinking을 끌 수 없습니다).

- **Opus 4.7:** 기본은 `high` 노력. 처리량이 많거나 비용에 민감한 워크로드에서는 `low`로 내리세요.
- **Sonnet 4.6과 Opus 4.6:** `medium`이 정확도 대비 비용 비율이 가장 좋습니다. **`max`는 피하세요** — UI 작업에서는 정확도 향상 없이 토큰 비용만 더합니다.
- 반직관적인 것: 그 모델들에서 **`low` 노력은 사고를 아예 끄는 것보다 출력 토큰을 *더 적게* 씁니다.** 약간의 사고가 실수를 막고, 실수는 재시도를 부르고, 재시도는 사고보다 훨씬 많은 토큰을 씁니다.

따라서 이 모델들에서 "비용을 아끼려면 thinking을 꺼라"는 computer use에서는 틀리는 경우가 많습니다.

모델 선택의 또 다른 주의점도 `computer_20251124` 모델 사이의 이야기입니다. 기계적 클릭 정밀도는 지능과 같은 축이 아닙니다. Sonnet 4.6은 Opus 4.6보다 기계적으로 *더* 정확하게 클릭하며, 스크린샷이 심하게 축소되었을 때도 더 견고합니다. Opus 4.7은 이 격차를 좁히고 픽셀 제한을 높여, 애초에 축소가 덜 필요합니다.

<Flashcards cards={[
  {front: "Mac에서 클릭이 왜 의도한 위치의 절반에 떨어지나?", back: "Retina는 디바이스 픽셀 비율 2로 캡처합니다 — 스크린샷이 논리 좌표 공간의 2배입니다. 이미지를 2로 다운스케일하거나, 반환된 좌표를 절반으로 나누세요. 둘 다는 아닙니다."},
  {front: "서버 측 이미지 다운스케일은 왜 함정인가?", back: "모델은 자신이 본 이미지 공간의 좌표를 반환하고, 당신은 축척 계수를 알 수 없습니다. computer_toolset_20260801은 이제 너무 큰 스크린샷을 검증 오류로 거부합니다. 항상 클라이언트에서 크기를 조정하세요."},
  {front: "computer use의 Claude 이미지 제한", back: "Opus 4.7 이후: 긴 변 2,576px, 4,784 비주얼 토큰. 이전 모델: 1,568px, 약 1.15MP. computer_toolset_20260801에서는 제한을 넘으면 모두 거부됩니다."},
  {front: "OSWorld 인간 기준선", back: "약 72.4% — 100%가 아닙니다. 작업이 정말로 어렵고, 최초 최고 모델 점수는 12.24%였습니다."},
  {front: "Claude computer use에서 가장 싼 추론 노력", back: "'끄기'가 아닙니다. Sonnet 4.6 / Opus 4.6에서 `low`는 사고를 끄는 것보다 출력 토큰을 적게 씁니다. 실수가 줄면 재시도가 줄기 때문입니다. UI 작업에서 `max`는 피하세요."},
  {front: "Gemini와 Anthropic의 액션 공간", back: "Gemini는 환경별 세트를 고르며, 브라우저(navigate, go_back)와 모바일(open_app)에 의미론적 액션이 있고 좌표는 0–999로 정규화됩니다. Claude computer use는 스크린샷 픽셀 좌표를 쓰는 기계적 데스크톱 기본 동작입니다."},
  {front: "safety_decision / pending_safety_checks", back: "Google은 정책 범주별로 safety_decision(allowed / require_confirmation / blocked)을 반환하고, OpenAI는 계속하기 전에 코드가 확인해야 하는 pending_safety_checks를 반환합니다. 게이트는 루프 주위가 아니라 루프 안에 있습니다."},
]} />

## 접촉을 견디는 하네스

<Steps items={[
  {title: "언제나 샌드박스 먼저", body: "가치 있는 것이 하나도 없는 컨테이너나 VM. 모든 제공자가 이렇게 말하고 진심입니다: 에이전트는 언젠가 여러분이 의도하지 않은 것을 클릭합니다."},
  {title: "좌표 공간 고정", body: "캡처하고, 클라이언트에서 모델 제한에 맞게 줄이고, 축척 계수를 보관합니다(또는 Gemini의 0–999 격자에서 변환). 한 번 작성해 두면 다시 신경 쓸 일이 없습니다."},
  {title: "루프에 상한을 두라", body: "종료는 '더 이상 액션이 반환되지 않음'인데 — 에이전트가 닫지 못하는 모달에 갇히면 그것은 절대 발동하지 않습니다. 최대 스텝 예산과 정체 감지(N회 연속 동일 스크린샷)를 추가하세요."},
  {title: "안전 게이트 정책을 명시적으로 정하라", body: "사람이 개입하거나, 아니면 옵트아웃과 좁은 폭발 반경으로 무인 운영하거나. 확인 프롬프트가 cron 작업을 교착시킬 때 우연히 알게 되지 마세요."},
  {title: "두 번째 기능을 만들기 전에 열 개짜리 평가 세트를 만들라", body: "OSWorld처럼 실행 검증으로: 에이전트가 그랬다고 말한 게 아니라 세상이 바뀌었는지 확인하세요. 여러분 시스템에 대해 의미 있는 유일한 숫자입니다."},
  {title: "가능하면 픽셀보다 API를 선호하라", body: "가장 믿을 만한 computer-use 에이전트는 컴퓨터를 쓸 필요가 없는 에이전트입니다. 대상에 API나 MCP 서버나 CLI가 있다면 그 경로가 더 빠르고 싸고 신뢰성이 몇 자릿수 높습니다. 화면은 목표가 아니라 폴백입니다."},
]} />

마지막 단계가 전략적인 것입니다. Computer use는 API가 없는 소프트웨어를 위한 만능 어댑터입니다 — 레거시 데스크톱 앱, 벤더 포털, 통합 스토리 없이 로그인 뒤에 있는 모든 것. 훌륭한 해킹이고, 여전히 해킹입니다. 먼저 [MCP와 진짜 도구](/docs/models/claude-mcp-local-tools)에 손을 뻗으세요.

<Quiz questions={[
  {
    q: "여러분의 computer-use 에이전트 클릭이 한 방향으로 일관되게 어긋납니다. 가장 유력한 원인은?",
    options: [
      "모델이 UI 작업을 하기에 충분히 똑똑하지 않다",
      "스크린샷 픽셀 공간의 좌표를 크기가 다른 디스플레이에 축척 없이 적용하고 있다",
      "화면 해상도가 애플리케이션에 비해 너무 높다",
      "확장 사고를 활성화해야 한다"
    ],
    answer: 1,
    explain: "한 방향으로 일관되게 어긋나는 것은 좌표 공간 불일치의 전형입니다. 흔히 Retina 2x 캡처이거나, 스크린샷 크기를 바꾼 뒤 반환 좌표를 다시 확대하지 않은 경우입니다. 클라이언트에서 크기를 조정하고 계수를 보관하세요."
  },
  {
    q: "API가 너무 큰 스크린샷을 자동으로 축소하는 곳에서, 이에 의존하는 것이 편의가 아니라 버그인 이유는?",
    options: [
      "요청이 느려지기 때문",
      "모델에 필요한 색상 정보를 벗겨내기 때문",
      "모델이 리사이즈된 이미지의 공간에서 좌표를 반환하는데, 되돌릴 스케일 팩터를 결코 알 수 없기 때문",
      "요청이 거부되게 하기 때문"
    ],
    answer: 2,
    explain: "크기 조정이 서버에서 일어나므로 코드에는 축척 계수가 없습니다. 모델의 좌표는 정확합니다. 당신이 본 적 없는 이미지에 대해서 말이죠. 계수를 직접 쥐도록 클라이언트에서 크기를 조정하세요. (Claude의 computer_toolset_20260801은 대신 너무 큰 스크린샷을 거부합니다.)"
  },
  {
    q: "Sonnet 4.6에서 Claude computer use를 할 때, 보통 출력 토큰이 가장 적게 드는 추론 노력 설정은?",
    options: [
      "사고 완전히 비활성화",
      "low",
      "max",
      "모두 비용이 동일하다"
    ],
    answer: 1,
    explain: "반직관적이지만 문서화되어 있습니다: `low`는 사고를 끄는 것보다 출력 토큰을 적게 씁니다. 약간의 추론이 실수를 막고, 실수는 사고보다 훨씬 비싼 재시도를 부르기 때문입니다. `max`는 UI 작업에서 정확도 향상 없이 비용만 더합니다."
  },
  {
    q: "OSWorld 인간 기준선이 대략 72%입니다. 75%를 기록한 에이전트에 대해 이것이 함의하는 바는?",
    options: [
      "에이전트가 초인적이며 어떤 UI 작업에도 프로덕션 준비가 되었다",
      "벤치마크가 망가졌으니 무시해야 한다",
      "평균적인 단일 작업에서 어려운 기준을 넘었다 — 하지만 그 점수는 모델+하네스 결과이고, 다단계 신뢰성은 아래로 복리된다",
      "여러분의 워크플로에서 75% 성공한다는 뜻이다"
    ],
    answer: 2,
    explain: "숫자는 진짜지만 모델, 하네스, 스캐폴드의 조합이지 이식 가능한 모델 점수가 아닙니다. 그리고 단계별 성공은 복리됩니다. 각 95%인 여덟 단계는 종단간 약 66%뿐입니다. 자체 실행 검증 평가를 만드세요."
  },
  {
    q: "스크린샷이 왜 신뢰할 수 없는 입력으로 간주되나요?",
    options: [
      "스크린샷이 이미지 인코딩에 멀웨어를 실을 수 있어서",
      "화면에 렌더링된 텍스트가 여러분의 지시와 같은 채널로 모델에 도달하므로, 페이지 콘텐츠가 주입된 지시처럼 작동할 수 있어서",
      "스크린샷이 항상 API에 비해 너무 커서",
      "모델이 이미지 속 텍스트를 안정적으로 읽지 못해서"
    ],
    answer: 1,
    explain: "픽셀을 통한 프롬프트 인젝션입니다. Anthropic 문서는 Claude가 때때로 여러분의 지시와 충돌하더라도 콘텐츠에서 발견한 지시를 따른다고 지적합니다. 그래서 자동 스크린샷 분류기, Google의 safety_decision, OpenAI의 pending_safety_checks가 있는 것입니다 — 게이트는 프로토콜에 내장되어 있습니다."
  }
]} />

## 출처 및 더 읽을거리

- [Anthropic — Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) — 멤버 도구, 배치 액션, `computer_20251124`에서의 마이그레이션, 이미지 제한, 좌표 스케일링, 인젝션 분류기.
- [OpenAI — Computer use guide](https://developers.openai.com/api/docs/guides/tools-computer-use)와 [연동 레시피](https://developers.openai.com/api/docs/guides/tools-computer-use-integration) — `computer_call` / `computer_call_output` 루프, 안전 검사, 스크린샷 detail.
- [Google — Gemini computer use](https://aistudio.google.com/docs/computer-use) — 브라우저·모바일·데스크톱의 액션 세트와 정규화 좌표, `safety_decision` 정책 카테고리.
- [OSWorld](http://osworld-v1.xlang.ai/)와 [xlang-ai/OSWorld](https://github.com/xlang-ai/OSWorld) — 벤치마크, 그 실행 기반 검증, 인간 기준선.
- [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) — `computer-use-demo` 참조 구현(컨테이너, 가상 디스플레이, 에이전트 루프).
- [openai/openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) — OpenAI의 레퍼런스 computer-use 하네스.
- [browser-use/browser-use](https://github.com/browser-use/browser-use) — 루프를 직접 만들지 않고 브라우저 케이스를 원한다면, 널리 쓰이는 모델 비종속 브라우저 에이전트 하네스.


## 다음

- [AI 에이전트를 위한 로그인 공유 브라우저: ego lite 패턴](/docs/models/browser-agents-shared-login)
- [픽셀 없는 데스크톱 에이전트](/docs/models/desktop-agents-accessibility-tree) — 완전히 다른 아키텍처입니다. 화면 대신 OS 접근성 트리를 읽으면 위의 좌표 버그가 사라집니다. ref 계약, 실패 시 차단하는 해석 방식, 그리고 이 페이지의 모든 루프에도 필요한 '전달됨 대 전달 안 됨' 재시도 규칙을 다룹니다
