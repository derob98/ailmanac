# Claude Fable 5.2: 마이그레이션 필드 가이드

> Source: https://derob98.github.io/ailmanac/ko/docs/models/fable-5-2-field-guide · AILmanac (CC BY 4.0) · last verified 2026-11-10

Anthropic은 2026년 11월 9일 Claude Fable 5.2와 Mythos 5.2를 출시했습니다. 대체하는 모델보다 가격이 낮아진(8달러/40달러, 20% 인하) 최초의 Claude 플래그십 포인트 릴리스입니다. 호환성을 깨는 변경 네 가지, 이제 모든 계정에 적용되는 프리픽스 검사, 더는 통하지 않는 프롬프트 문장, 그리고 보도에서 놓친 두 행이 있는 공식 벤치마크 표를 다룹니다.

<LevelBadge level="intermediate" />

**2026년 11월 9일** Anthropic은 **Claude Fable 5.2**(`claude-fable-5-2`)와 인증이 필요한 쌍둥이 모델 **Claude Mythos 5.2**(`claude-mythos-5-2`)를 출시했습니다. 이번 릴리스는 이전의 모든 Claude 플래그십과 구조적으로 다른 점이 하나 있습니다. **대체하는 모델보다 저렴하다**는 것입니다. Fable 5.1은 입력 100만 토큰당 10달러, 출력 100만 토큰당 50달러였고, Fable 5.2는 **8달러와 40달러**로 20% 인하됐으며 출력 생성 속도도 최대 30% 빨라졌습니다.

이쪽은 쉬운 절반입니다. 어려운 절반은 이번 릴리스에서 가장 파급이 큰 변경이 새 기능이 **아니라**는 점이고, 그것이 동작하던 통합을 가장 쉽게 무너뜨린다는 점입니다. Fable 5.1에서는 2026년 8월 31일 이후 생성된 계정에서만 오류가 났던 thinking 블록 프리픽스 검사가 **이제 모든 계정에 적용됩니다**. 대화 기록을 수정하는 코드는 오래된 계정에서 두 달 동안 문제없이 돌았을 것입니다. 모델 ID를 바꾸는 순간 400이 반환됩니다.

이 페이지는 마이그레이션 필드 가이드입니다. 무엇이 깨지는지, 가격 인하가 무엇을 주고 무엇을 주지 않는지, 어떤 프롬프트 문장을 지워야 하는지, Anthropic의 출시 벤치마크를 어떻게 정직하게 읽을지를 다룹니다.

<Callout type="objectives" items={[
  "모든 계정으로 확대된 프리픽스 검사부터 시작해, 호환성을 깨는 변경 네 가지를 자신의 코드에 대입해 본다",
  "20% 가격 인하가 바꾸는 것과 바꾸지 않는 것, 그리고 패스트 모드가 정가의 2배를 낼 가치가 있는 때를 안다",
  "'숙고하지 말고 바로 답하라' 등, 조용히 작동을 멈춘 프롬프트 문장을 삭제한다",
  "중복 코드를 병합하는 빈도를 대략 5배로 높이는 소유권 문장을 쓰되, 그 비용도 안다",
  "Fable 5.2가 이기지 못하는 두 행을 포함해 Anthropic 자체 벤치마크 표를 읽는다",
  "Fable 5.2, Opus 5.5, Fable 5.1 유지 중에서 결정한 뒤 순서대로 마이그레이션을 실행한다",
]} />

<VerifyNote lastVerified="2026-11-10" source="https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2">
모델 ID, 사양, 호환성을 깨는 변경 네 가지, 가격, 패스트 모드 요금, effort 가이드, 거부 카테고리, 폴백 대상, 보존 정책, 제공 범위는 Anthropic 공식 문서인 ["What's new in Claude Fable 5.2"](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2), [마이그레이션 가이드](https://platform.claude.com/docs/en/models/fable-5-2/migration-guide), [모델 개요](https://platform.claude.com/docs/en/models/overview), [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)에서 가져왔으며 모두 2026년 11월 10일에 읽었습니다. 벤치마크 수치와 "동일한 기반 모델"이라는 진술은 [출시 발표](https://www.anthropic.com/claude-fable-and-mythos-5-2)에 실린 Anthropic 자체 내용입니다. 퍼센트로 인용한 행동 관찰은 공개된 Anthropic 내부 테스트 결과이며 독립적인 측정이 아닙니다. 베타 헤더는 형태가 바뀔 수 있으니 배포 전에 다시 확인하세요. 최신 모델 표는 [현재 모델 및 가격](/docs/whats-new/models-and-pricing)을 참고하세요.
</VerifyNote>

## 한 단락 요약

Fable 5.2는 [Fable 5.1](/docs/models/fable-5-1-field-guide)의 후속 모델로, Opus 위의 같은 Mythos급 티어, 같은 100만 토큰 컨텍스트, 같은 128K 최대 출력, 같은 토크나이저(Opus 4.7에서 도입된 것), 같은 상시 켜진 적응형 thinking, 같은 인밴드 `stop_reason: "refusal"` 동작, ZDR 없이 30일 보존이 필요하다는 점까지 같습니다. Anthropic의 권고도 그대로입니다. **현재 Opus부터 시작**하세요. 즉 Opus 5.5이며, Fable 5.2는 "더 높은 effort의 Claude Opus 모델로 한 평가가 여전히 요구 사항을 충족하지 못할 때" 꺼내 듭니다. 새로운 점은 20% 가격 인하, 최대 30% 빨라진 출력, 토큰 속도 2.5배에 가격 2배인 선택형 패스트 모드, 호환성을 깨는 변경 네 가지, 그리고 기존 시스템 프롬프트의 여러 줄을 쓸모없게 하거나 오히려 비싸게 만드는 프롬프팅 변화입니다.

## 호환성을 깨는 변경 네 가지

각각은 조용한 성능 저하가 아니라 400입니다. 이 순서대로 처리하세요. 첫 번째는 아무 잘못도 하지 않은 사람이 걸리는 항목입니다.

### 1. 프리픽스 검사가 이제 모든 계정에 적용됩니다

두 번 읽어야 하는 변경입니다. Fable 5.2의 모든 thinking 블록은 그 앞에 있던 모든 것의 상태, 즉 `system` 프롬프트, `tools` 배열, 이전의 각 메시지를 기록합니다. 이들 중 무엇이든 바뀐 뒤에 thinking 블록을 되돌려 보내면 API가 요청을 거부합니다.

```text
The block is bound to a different conversation
```

**Fable 5.1**에서는 이 400이 **2026년 8월 31일 이후** 생성된 계정에서만 발생했습니다. **Fable 5.2에서는 계정 연식과 관계없이 모든 계정**에서 발생합니다. (Mythos 5.1은 Claude API에서 이미 이렇게 동작했으므로 Mythos에서 오신다면 이 부분은 변경이 아닙니다.)

결과는 구체적이고 고약합니다. 이전 턴에 리마인더를 주입하거나, 오래된 메시지를 잘라내거나, 세션 중에 시스템 프롬프트를 바꾸거나, 무엇이든 순서를 바꾸는 식으로 기록을 다시 쓰는 하니스는 그 날짜 이전에 만든 계정에서 오류 없이 돌아왔을 것입니다. 모델 ID를 바꾸는 순간 실패하기 시작하고, 그 실패는 자신의 코드에 잠복해 있던 버그가 아니라 새 모델의 퇴행처럼 보입니다.

:::danger[Fable 5.1에서 오류가 한 번도 없었더라도 테스트하세요]
"지금은 된다"는 증거가 아닙니다. 코드가 `messages` 배열을 직접 만든다면, Fable 5.1에서 이 오류가 없었다는 것은 계정이 2026년 8월 31일 이전에 만들어졌다는 뜻일 수 있습니다. 교체한 뒤가 아니라 교체하기 전에 테스트하세요.
:::

다음 조건을 **모두** 만족하면 변경 없이도 안전합니다. 대화 내내 `system`과 `tools`가 동일하고, 코드가 `messages`에 *추가만* 하며, 각 어시스턴트 턴을 API가 반환한 그대로(모든 블록을 원래 순서대로) 돌려보내는 경우입니다. Claude Code, claude.ai, Claude Managed Agents, Claude Agent SDK가 요청을 만든다면 그것도 안전합니다. 이 경우 모델 ID 교체가 마이그레이션의 전부입니다.

수정 부분을 고치기 전에 출시해야 할 때의 임시방편은 `thinking-binding-controls-2026-08-01` 베타 헤더를 보내고 `thinking.block_binding.prefix_mismatch_behavior`를 `"drop_block"`으로 설정하는 것입니다. 그러면 요청이 성공하고, 버려진 블록이 최상위 `input_transformations` 배열에 나열됩니다. 설정이 아니라 임시방편으로 취급하세요. Anthropic의 자체 테스트에서 이전 thinking이 매 턴 버려지면 모델이 **처음부터 다시 생각했고 출력 토큰을 더 썼습니다**. 의존하기 전에 자신의 작업으로 측정하세요.

지속 가능한 해결책은 추가 전용 도구 상자입니다. 지시 변경에는 [대화 중간 시스템 메시지](/docs/api/mid-conversation-system-messages), 턴별 리마인더에는 턴 범위 시스템 메시지, 기록을 줄이는 데는 컴팩션 또는 컨텍스트 편집(구체적으로는 요약 뒤에 이전 턴을 **전혀** 남기지 않는 컴팩션)을 쓰세요.

### 2. Fable 5.2의 thinking 블록은 일방통행입니다

Fable 5.2와 Mythos 5.2는 서로의 thinking 블록을 읽고, Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1, Mythos 5.1, Opus 5, Fable 5, Mythos 5 및 이전 Opus/Sonnet/Haiku 모델의 블록도 읽습니다. **다른 어떤 모델도 이들의 블록을 읽지 못합니다.**

따라서 대화를 Fable 5.2로 *옮기면* 추론이 보존됩니다. Fable 5.2에서 *내보내면* 거기서 실행된 모든 턴의 추론이 사라집니다. Opus 5.5, Fable 5.1, 그리고 Fable 5.2 자신의 폴백 대상인 Opus 4.8과 Opus 5도 마찬가지입니다. 라우터, 비용 절감용 다운그레이드, 서버 측 거부 폴백을 운용한다면 이는 이론이 아니라 실제 동작 변화입니다.

실패는 조용합니다. API가 모델이 보기 전에 읽을 수 없는 블록을 버리고, 요청은 성공하며, 버려진 블록은 과금되지 않습니다. `thinking-binding-controls-2026-08-01` 헤더를 보내고 `input_transformations`를 읽어야만 알 수 있습니다.

모델 바인딩 위에 두 번째 바인딩이 있습니다. **Fable 5.2 thinking 블록은 그것을 만든 계정, 또는 그와 연결된 계정에서만 동작합니다.** 다른 계정의 요청은 블록이 조용히 버려진 채 성공하며, 베타 헤더를 쓰면 `reason: "organization_binding_mismatch"`로 보고됩니다. 환경 간에 대화 기록을 옮길 때 중요합니다.

### 3. Bedrock 밖에서는 `computer_20251124`가 사라졌습니다

Fable 5.1은 컴퓨터 사용을 두 방식으로 받았습니다. `computer_toolset_20260801` 툴셋, 그리고 `computer-use-2025-11-24` 베타 헤더 뒤의 이전 `computer_20251124` 도구입니다. Fable 5.2와 Mythos 5.2는 **툴셋만** 지원합니다. `computer_20251124`를 선언하면 **Amazon Bedrock을 제외한** 모든 플랫폼에서 400 `invalid_request_error`가 반환되며, Bedrock에서는 이전 도구가 예전처럼 동작합니다.

여러 플랫폼을 운용한다면 Bedrock 예외를 기억해 둘 만합니다. 같은 요청 본문이 Bedrock에서는 유효하고 Claude API에서는 유효하지 않을 수 있습니다.

### 4. Fable 5.2 실행기에는 Fable 5.2 또는 Mythos 5.2 어드바이저가 필요합니다

베타 [어드바이저 도구](/docs/api/tool-use)에서 어드바이저는 최소한 실행기만큼 유능해야 합니다. Fable 5.2 또는 Mythos 5.2 실행기는 어드바이저로 `claude-fable-5-2` 또는 `claude-mythos-5-2`**만** 받습니다. Fable 5.1과 Mythos 5.1을 포함한 다른 값은 400을 반환합니다.

여기에는 한 번 물리고 한 시간을 헤매게 하는 순서의 함정이 있습니다. 어드바이저의 `model`을 바꾸는 것은 **`tools`를 수정하는 것**이므로 변경 #1에 걸립니다. 그러니 어드바이저 변경은 기존 대화 도중이 아니라 **새 대화**에서 하세요. 현재 실행기를 유지한 채 어드바이저만 올리고 싶다면 `claude-fable-5-2`로 설정하세요. 모든 실행기 모델이 이를 받습니다.

코드가 조언을 그대로 넘기지 않고 텍스트를 읽는다면 한 가지 더 있습니다. Fable 5.2 어드바이저는 조언을 **암호화해서** 반환합니다.

<Callout type="info" items={[
  "5.2에서 새로운 것은 아니지만 여전히 가장 흔한 400인 두 규칙: 적응형 thinking은 항상 켜져 있고(budget_tokens가 있는 thinking.type 'enabled'도 'disabled'도 400 반환), 강제 tool_choice('any' 또는 이름이 지정된 도구)도 400을 반환합니다. Fable 5.1, Mythos 5.1, Opus 5.5에서 오신다면 이미 둘 다 처리하고 있습니다. Opus 5 이전에서 오신다면 둘 다 호환성을 깨는 변경입니다.",
]} />

## 마이그레이션 순서

Anthropic은 명시적인 순서를 공개합니다. 따르세요. 여러 단계가 서로 영향을 주기 때문에 순서를 어기면 다시 테스트해야 합니다.

<Steps items={[
  {title: "모델 ID 교체", body: "model을 claude-fable-5-2(또는 claude-mythos-5-2)로 설정합니다. Claude Code, claude.ai, Managed Agents, Agent SDK가 요청을 만든다면 끝입니다. 여기서 멈추세요. Claude Code에는 코드베이스용 /claude-api migrate 단축 명령이 있습니다."},
  {title: "effort를 명시적으로 high로 설정한 뒤 스윕", body: "high가 API 기본값입니다. 나중에 기본값이 바뀌어도 영향받지 않도록 그래도 명시적으로 설정하고, medium과 xhigh에서도 평가를 돌리세요. Fable 5.1이나 Opus 5.5에서 맞춘 레벨을 그대로 가져오지 마세요. 레벨은 모델별로 재보정되므로 같은 단어가 다른 양의 thinking을 뜻합니다."},
  {title: "코드가 기록을 수정하는지 테스트", body: "코드가 messages 배열을 직접 만든다면, Fable 5.1에서 계정에 오류가 한 번도 없었더라도 프리픽스 검사 테스트를 실행하세요. 프로덕션이 멀쩡해 보여서 사람들이 건너뛰는 단계입니다."},
  {title: "모든 모델 전환 감사", body: "라우터, 폴백, 비용 절감용 다운그레이드가 대화를 모델 사이에서 옮기는 모든 지점을 찾으세요. Mythos 5.2를 제외한 모든 모델이 Fable 5.2의 thinking 블록을 버립니다. Opus 5.5와 Fable 5.1도 포함입니다."},
  {title: "컴퓨터 사용을 툴셋으로 이전", body: "이전 도구가 아직 동작하는 Bedrock을 제외한 모든 곳에서 computer_20251124를 computer_toolset_20260801로 교체합니다."},
  {title: "새 대화에서 어드바이저 업데이트", body: "어드바이저 도구의 model을 claude-fable-5-2 또는 claude-mythos-5-2로 설정합니다. tools를 수정하는 것이므로 세션 도중에 바꾸지 말고 새 대화를 시작하세요."},
  {title: "평가를 믿기 전에 프롬프트부터 읽기", body: "시스템 프롬프트, 스킬, 에이전트 파일, 메모리 파일, 하니스 텍스트를 열어 다음 절의 문장을 삭제하거나 다시 테스트하세요. 여러 문장이 이제 아무 이득 없이 토큰을 쓰고, 하나는 아마 원하지 않을 방향으로 동작을 바꿉니다."},
  {title: "가장 긴 에이전트 작업을 돌리며 다섯 가지 구체적 행동 관찰", body: "모델이 일찍 멈추는지, 필요 없는 승인을 요청하는지, 조용해지는지, 작업에 필요한 것보다 더 많이 위임하는지, 구조를 바꾸길 원한 곳에서 기존 코드에 덧붙이는지 봅니다. 한 번에 하나씩 수정을 적용하고 그 토큰 비용을 측정하세요."},
]} />

## 이제 지워야 할 프롬프트 문장

건너뛰기 쉽지만 건너뛰면 안 되는 절입니다. Anthropic은 이전 모델용으로 쓰인 여러 지시가 Fable 5.2에서는 작동을 멈췄거나 이제 돈이 든다고 문서화합니다.

**"숙고하지 말고 바로 답하라"는 더는 통하지 않습니다.** Fable 5.1은 보통 이런 문장을 따랐습니다. Anthropic의 테스트에서 이 문장은 **`medium` 이상의 effort에서 Fable 5.2가 생각하는 것을 막지 못했고**, `high` 이상에서는 인사에 대한 답을 포함해 거의 모든 응답 전에 생각합니다. 해결책은 더 나은 문장이 아니라 **그 턴들에 더 낮은 effort 레벨**을 쓰는 것입니다. 문장을 지우고 다이얼을 바꾸세요.

**프롬프트에 적어 둔 토큰 예산은 비용이 됩니다.** 일부 하니스는 작업이 쓸 수 있는 토큰 수와 남은 수를 프롬프트로 모델에 알려 줍니다. `high`와 `xhigh`의 코딩 작업에 대한 Anthropic 테스트에서 **큰 예산을 제거하면 동일한 성능에 비용이 낮아졌습니다.** (이는 *프롬프트 안의 텍스트*에 관한 것이며, 테스트가 다루지 않은 API의 베타 task-budgets 기능과는 다릅니다.)

**상시 위임 지시.** 서브에이전트에 일을 넘기라는 문장은 시스템 프롬프트, 스킬, 에이전트 파일에 쌓입니다. Fable 5.2는 프롬프트가 권하는 하니스에서 쉽게 위임하며, Anthropic은 서브에이전트가 세션 비용의 큰 몫을 차지할 수 있다고 지적합니다. 마이그레이션 전에 그 파일들을 읽고 하니스가 서브에이전트를 기본적으로 어떤 모델에서 돌리는지 확인하세요.

**엄격한 문체 제한은 문장을 뚝뚝 끊어 놓습니다.** Fable 5.2는 문체 규칙을 꼼꼼히 따르므로 "한 문장에 지시 하나, 20단어 이하" 같은 규칙은 이제 해가 될 만큼 문자 그대로 지켜집니다.

**Opus 5.5 가이드의 "그 답은 완료된 것으로 취급하라" 문장.** 이 두 문장은 `high` effort의 후속 질문에서 Fable 5.2의 thinking을 실제로 줄입니다. 그리고 Anthropic의 테스트에서는 모델이 **이전 답변의 실수를 지적할 가능성도 훨씬 낮췄습니다.** 대부분의 애플리케이션에서 나쁜 거래입니다. 모델이 자기 작업을 계속 재검토하길 원하는 곳에서는 넣지 마세요.

**누적된 주의 문구.** 5.2가 지시를 얼마나 꼼꼼히 따르는지와 관련된 미묘한 항목입니다. 신중한 규칙은 컨텍스트가 이어지는 곳, 즉 메모리 파일, 노트, 지시 파일, 에이전트 간 메시지에 쌓이며, 일부는 모델이 직접 썼습니다. Anthropic의 수치: 이전 세션의 노트 열두 개(그중 하나는 절대 재시도하지 말라고 함)가 있을 때, 모델은 도구가 바쁠 때 약 **열 번 중 네 번** 재시도했고, 노트가 없을 때는 거의 매번 재시도했습니다. 리뷰어 에이전트의 "첫 오류에서 멈춰라"가 컨텍스트에 있는 것만으로 Fable 5.2의 재시도를 약 3분의 1의 시도에서 멈추기에 충분했는데, 같은 설정에서 **Fable 5.1과 Opus 5.5는 둘 다 재시도했습니다**.

실제로 통하는 해결책은 직관에 반합니다. 예외를 허용하는 별도의 문장을 더하는 대신 **예외를 규칙 자체에 써 넣으세요.** 책임자가 승인한 단계인데도 단순한 "절대 금지" 규칙이 있으면 모델은 약 **열 번 중 한 번** 그 단계를 수행했고, 승인된 단계에는 허가가 있다는 별도 문장은 거의 달라지지 않았으며, 먼저 허가를 받으라고 규칙 자체를 고쳐 쓰면 약 **열 번 중 아홉 번**으로 올랐습니다.

## 토큰값을 하는 프롬프트 추가 두 가지

### 작업 전체를 끝내기

Fable 5.2는 가끔 일이 끝나기 전에 턴을 마칩니다. 남은 일의 목록으로 끝맺거나, 계속할지 묻거나, 타임아웃 같은 평범한 장애물에서 멈춥니다. `low`와 `medium` effort에서 더 자주 일어납니다. Anthropic은 이를 위한 시스템 프롬프트 텍스트를 공개하며, `medium` effort에서 에이전트형 코딩 제품의 세션을 재생해 측정한 효과는 다음과 같습니다. **할 수 있는 일이 남은 채 끝나는 세션이 약 절반으로 줄었고**, 대신 출력 토큰이 약 **30% 늘었습니다**.

<PromptCard title="작업 전체를 끝내기 — 시스템 프롬프트 추가분">
{`# Finishing work
Please avoid stopping while you still owe work the user asked for. Be persistent and do not stop unless needed.

While status notes are welcome, as is clarifying with the user on open decisions, carry on with work that does not depend on the user's answer without unnecessary stops.

If you notice yourself inviting the user to redirect you or offering to wait, instead proceed on the next part of the task. You may meet ordinary obstacles like errors, timeouts, locked files, empty results or failing tools. Diagnose them first, and when they are not real blockers, work through them with the access you have (wait and retry, fix the request, use another tool or source) rather than stopping unnecessarily.

If someone clearly decided something is a hard blocker, such as a file marked not to be touched, access that was intentionally withheld, or a safety guardrail, leave it alone, say plainly what you found, and look for another safe way to finish the task. Stopping before the task is complete is very rarely merited, as in when the task can't move forward without user input, or where the blocker is deliberate and should not be worked past. This does not override the need for confirmation on risky or destructive actions.`}
</PromptCard>

적용할 때 남겨 둘 만한 구조적 아이디어는 **두 종류의 장애물을 구분한다**는 점입니다. 오류, 타임아웃, 바쁜 도구 같은 평범한 실패는 진단하고 돌파합니다. 건드리지 말라고 표시된 파일, 의도적으로 막아 둔 접근, 안전 가드레일 같은 의도된 차단은 그대로 두고 보고합니다. Anthropic은 이 텍스트가 허락을 구하는 마무리의 대부분을 없앴지만, 남은 일을 나열한 뒤 멈추는 마무리는 **없애지 못했다**고도 밝힙니다.

설계 시 고려할 결과 하나: 모델이 이제 덜 묻기 때문에 **위험하거나 되돌릴 수 없는 작업에는 자체 확인 단계를 유지하세요.** 프롬프트는 관문을 대체하지 못합니다.

### 코드의 소유자를 말해 주기

이번 릴리스 전체에서 측정된 가장 인상적인 효과이며 문장 하나입니다. Fable 5.2는 프롬프트가 코드 소유자에 관해 말하는 내용에 민감하게 반응합니다. 프롬프트가 소유권에 대해 아무 말도 하지 않거나 코드베이스를 남의 것으로 설명하면, 모델은 **중복이 생기더라도 기존 구조에 덧붙이는** 경향이 있었고 **주변 문제를 고치지 않고 보고만** 했습니다.

<PromptCard title="코드 소유권 — 한 문장, 측정된 효과">
{`This codebase is yours: what it's for and how it's built are your call, and you'll keep building on it.`}
</PromptCard>

작은 코딩 작업에 대한 Anthropic의 수치: 이 문장이 있으면 모델이 중복 코드를 병합한 비율이 약 **절반**, 없으면 **10분의 1 미만**이었습니다. 이 효과는 문장이 긴 시스템 프롬프트 안에 있어도 유지됐습니다.

이제 청구서입니다. 공짜 이득이 아니라 거래이기 때문입니다. 이 문장이 있으면 모델은 출력 토큰을 약 **1.5배** 썼고, 아무도 요청하지 않은 변경(상당수가 새 테스트와 문서)을 여럿 했으며, 버그 수정을 제외하고도 **여섯에서 열 번 중 한 번은 기존 기능의 동작을 바꿨고**, effort가 높을수록 더 자주 그랬습니다. 마무리 요약은 큰 변경은 언급했지만 작은 변경은 자주 빠뜨렸습니다.

:::warning[요약이 아니라 diff를 검토하세요]
마지막 발견이 운영상 핵심입니다. 모델 자체의 요약은 자신이 한 일의 완전한 변경 내역이 아닙니다. 또한 프롬프트의 다른 곳에 있는 범위 제한이 이 문장을 **무효로 만들지 않는다**는 점에 유의하세요. 같은 프롬프트 앞부분에 "지나가다 하는 리팩터링, 이름 변경, 정리 금지"가 있어도 모델은 약 3분의 1의 시도에서 중복 코드를 병합했습니다. 사용자가 코드를 소유하고 최소한의 변경을 원하는 곳에서는 이 문장을 아예 빼세요.
:::

## Effort: high에서 시작하고 각 레벨의 용도를 알기

Fable 5.2는 다섯 가지 effort 레벨을 모두 지원하며 Claude API에서 기본값은 **`high`**입니다. Anthropic의 설명은 **성능 향상의 대부분이 이미 `high`에 있고**, 그 위에서는 향상이 고르지 않고 작업에 따라 다르다는 것입니다.

| 레벨 | Anthropic이 권장하는 용도 |
|---|---|
| `low` | 빠른 주고받기, 명확히 정의된 작업, 대량 작업, 빠른 서브에이전트. 여기서의 점수는 **더 높은 effort의 Fable 5.1에 가까웠습니다**. |
| `medium` | 대화형 코딩, 채팅, 일상적인 지식 업무. |
| `high` | 어려운 코딩, 리서치, 에이전트 작업, 장시간 무인 실행. 기본값. 한 턴이 `medium`보다 눈에 띄게 오래 걸립니다. |
| `xhigh` | 가장 어렵고 오래 걸리는 코딩과 에이전트 작업, *향상을 측정한 경우에 한해서*. 내부 코딩 점수를 소폭 올렸고 토큰을 훨씬 많이 썼습니다. |
| `max` | 한계 측정, 또는 시간과 토큰이 중요하지 않은 과학적 발견·수학 같은 개방형 문제. |

레벨을 고를 때 기억할 세 가지 동작이 있습니다. 모델은 **낮은 effort에서 일찍 멈출 가능성이 더 높으므로**, `low`/`medium`의 에이전트 작업에는 위의 "작업 전체를 끝내기" 텍스트를 함께 쓰세요. `high` 이상에서는 **거의 모든 응답 전에 생각하므로**, thinking을 프롬프트로 없애려 하지 말고 쉬운 턴을 낮은 레벨로 보내세요. 그리고 **effort는 응답 길이를 거의 바꾸지 않습니다.** 그것은 다이얼이 아니라 프롬프팅의 일입니다.

한 워크플로에서 레벨을 섞을 수 있습니다. `medium`에서 계획하고, 긴 무인 구간에서 effort를 올리는 식입니다. 프롬프트 캐시를 초기화하지 *않고* 대화 도중 레벨을 바꾸려면 메시지별 effort(베타, `mid-conversation-output-config-2026-07-01`)를 쓰세요. 최상위 `effort`를 새로 설정하면 캐시가 처음부터 다시 시작됩니다. 더 깊은 설명: [Effort 튜닝](/docs/api/effort-tuning), [Thinking과 Effort](/docs/api/thinking-and-effort).

## 가격 인하가 실제로 주는 것

| | Fable 5.1 | Fable 5.2 | Fable 5.2 패스트 모드 |
|---|---|---|---|
| 기본 입력 | $10 / MTok | **$8 / MTok** | $16 / MTok |
| 출력 | $50 / MTok | **$40 / MTok** | $80 / MTok |
| 캐시 읽기 | $0.25 / MTok | **$0.20 / MTok** | — |
| 5분 캐시 쓰기 | — | $10 / MTok | — |
| 1시간 캐시 쓰기 | — | $16 / MTok | — |
| 배치 | — | 입력 $4 / 출력 $20 | — |

이 표에서 가져갈 것은 세 가지입니다. **캐시 읽기 배수는 바뀌지 않았습니다.** 여전히 기본 입력의 0.025배로 Fable 5.1이 도입한 것과 같은 비율이므로, 눈에 띄는 절감은 새로운 캐싱 이야기가 아니라 전반적인 20% 인하입니다. **배치는 평소처럼 50% 할인**이라 배치로 쓴 Fable 5.2 입력이 배치가 아닌 Opus 5.5와 같은 가격이 됩니다. 그리고 **패스트 모드는 표준 요금의 정확히 2배**로 토큰 생성 속도 "최대 2.5배"를 제공하므로, 처리량 면에서는 손익분기 또는 약간 유리한 정도인 지연 시간 구매입니다. 사람이 기다릴 때 가치가 있으며 기본값으로 쓸 것은 아닙니다.

Fable 5.2의 패스트 모드는 Claude API, 두 Google Cloud 경로, Microsoft Foundry에서 제공됩니다(Foundry에서는 Anthropic 호스팅 배포에 대해 **별도 모델 ID**인 `claude-fable-5-2-fast`입니다). Anthropic은 Claude Code에서도 제공한다고 명시합니다.

:::tip[더 저렴해진 플래그십도 여전히 저렴한 선택지는 아닙니다]
Opus 5.5는 $4 / $20으로 Fable 5.2의 절반이며, 2026년 12월 21일 Anthropic이 권장하는 출발점으로 이를 대체한 Opus 5.6도 같은 정가입니다([Opus 5.6 & Sonnet 5.6 필드 가이드](/docs/models/opus-5-6-sonnet-5-6-field-guide)). 가격 인하는 격차를 좁히지만 권고를 바꾸지는 않습니다. 더 높은 effort의 Opus로 한 평가가 부족할 때 Fable 5.2를 꺼내 들고, 최신 수치는 [현재 모델 및 가격](/docs/whats-new/models-and-pricing)을 보세요.
:::

## 출시 벤치마크를 정직하게 읽기

Anthropic은 출시 때 비교 표를 공개했습니다. 공개된 그대로 싣고, 그 안에서 눈여겨볼 세 가지를 짚습니다.

| 벤치마크 | Fable 5.2 | Fable 5.1 | Opus 5.5 | GPT-6 Astra | Gemini 4 Carbon |
|---|---|---|---|---|---|
| FrontierCode 2.0 (에이전트형 코딩) | 49.1% *(xhigh)* | 41.1% *(medium)* | 45.5% | 42.8% | — |
| FrontierSWE v2 (에이전트형 코딩) | 69.9% | 56.3% | 62.3% | 65.5% | 61.2% |
| AutomationBench (업무 워크플로) | 51.4% | 31.4% | 42.5% | 41.4% | **53.9%** |
| Terminal-Bench-Science 0.1 | 74.6% | 52.6% | 58.7% | 68.1% | 64.8% |
| WANDR (에이전트형 검색, 완화) | 82.1% | 68.7% | 72.3% | — | — |
| OSWorld 2.1 (컴퓨터 사용, 부분) | 89.3% | 83.5% | 87.2% | 79.5% | 81.5% |
| RoboDojo Sim (로보틱스) | 64.9% | 27.6% | 39.4% | 29.8% | — |
| AA-Briefcase v1.1 (루브릭) | 66.1% | 61.5% | 61.2% | 52.0% | 61.8% |
| AA-Briefcase v1.1 (Elo) | 1785 | 1669 | **1800** | 1569 | 1611 |
| Remote Labor Index | 41.3% *(high)* | 17.9% | 21.3% | 20.8% | — |
| Humanity's Last Exam (도구 사용) | 74.2% | 65.6% | 67.7% | 57.2% | — |
| Chartography (시각 차트, 도구 없음) | 73.4% | 44.8% | 64.4% | 71.0% | 72.5% |

**첫째: 대표 코딩 행은 서로 다른 effort 레벨을 비교합니다.** FrontierCode 2.0에서 Fable 5.2의 49.1%는 `xhigh`이고 Fable 5.1의 41.1%는 `medium`입니다. Anthropic은 자체 각주에 이를 표시했지만 대부분의 보도는 표시를 빼 버렸습니다. 조작된 수치는 아닙니다. 다만 같은 설정에서 8포인트가 오른 것처럼 읽히는 것과는 다릅니다. FrontierSWE v2 행(69.9% 대 56.3%)에는 이런 단서가 없으며 더 깔끔한 코딩 비교입니다.

**둘째: Fable 5.2가 전부 이기는 것은 아닙니다.** Gemini 4 Carbon이 AutomationBench에서 앞서고(53.9% 대 51.4%), 아무도 인용하지 않은 행으로 **Opus 5.5가 AA-Briefcase Elo에서 1800 대 1785로 앞섭니다.** 같은 벤치마크의 루브릭 점수에서는 Fable 5.2가 66.1% 대 61.2%로 이기는데도 말입니다. 루브릭 점수와 일대일 Elo는 다른 것을 측정하며 여기서는 서로 엇갈립니다. 워크로드가 장기 코딩이 아니라 지식 업무라면 이 불일치가 표에서 의사결정에 가장 중요한 줄이며, 출시 글만 믿고 업그레이드하기보다 직접 평가를 돌려야 한다는 근거가 됩니다.

**셋째: 가장 큰 도약은 가장 좁은 영역에 있습니다.** RoboDojo Sim은 두 배 넘게 올랐고(27.6% → 64.9%) Remote Labor Index도 두 배 넘게 올랐습니다(17.9% → 41.3%). 인상적이지만 여러분의 애플리케이션에 대해 가장 알려 주는 것이 적은 행이기도 합니다. 일반적인 교훈과 여섯 가지 질문 체크리스트는 [속지 않고 AI 벤치마크 읽는 법](/docs/models/reading-ai-benchmarks)에 있습니다.

Mythos 쪽에서는 Anthropic의 표가 보호 장치가 작동하는 바로 그 영역에서 Mythos를 Fable 5.2보다 약간 높게 평가합니다. CyScenarioBench **76.3%**, CVE Rediscovery **89.6%**, 24시간 de novo 바인더 설계 **85.1%**, Terminal-Bench-Science 0.1 **75.3%**입니다.

## Fable 5.2 대 Mythos 5.2

Anthropic 자신의 진술이 가장 명확한 틀이며, 풀어 쓰기보다 인용할 가치가 있습니다. "Claude Fable과 Claude Mythos는 동일한 기반 모델입니다. Fable에는 오용을 막기 위한 강력한 사이버보안 및 생물학 보호 장치가 있어 모든 사용자에게 제공할 수 있습니다."

따라서 Mythos 5.2는 더 큰 모델이 아닙니다. 사이버 및 생물학 보호 장치가 없는 같은 가중치이며, **Cyber Verification Program** 같은 프로그램을 통해 인증된 조직만 쓸 수 있습니다. Anthropic은 또 Fable 5.2의 보호 장치가 "Fable 5.1만큼 견고하면서도 불필요한 차단은 더 적다"고 밝힙니다. 따라서 무해한 보안 또는 생명과학 작업이 5.1에서 분류기에 걸렸다면, 접근 권한 신청을 고려하기 전에 오탐률이 더 낮아졌을 것입니다.

실무적으로는 둘이 서로의 thinking 블록을 읽으므로 둘 사이에서 대화를 옮겨도 추론이 그대로 유지됩니다. 거부가 정당한 작업을 막고 있다면 해법은 프롬프트 우회가 아니라 인증 프로그램입니다.

## 거부와 폴백

Fable 5.2는 인밴드로 거절합니다. **HTTP 200**과 `stop_reason: "refusal"`, 카테고리를 알려 주는 `stop_details` 객체가 옵니다. 카테고리는 다섯 가지입니다.

- `cyber` — 악성코드나 익스플로잇 개발을 가능하게 할 수 있음
- `bio` — 위험한 실험실 방법 등 생물학적 해악을 가능하게 할 수 있음
- `frontier_llm` — 경쟁 AI 모델 개발을 도울 수 있음
- `reasoning_extraction` — 모델에게 내부 추론을 응답 텍스트에 그대로 재현하라고 요구함
- `general_harms` — 그 밖의 사용 정책 영역

운영상의 메모 두 가지입니다. Fable 5.2에 허용되는 서버 측 폴백 대상은 **Opus 4.8과 Opus 5**이며, 변경 #2에 따라 둘 다 Fable 5.2의 thinking 블록을 읽지 못하므로 폴백하면 대화의 추론이 사라집니다. 그리고 **`reasoning_extraction`에는 권장 폴백이 없어** 그 거부는 그대로 유지됩니다. 해결책은 응답 텍스트에 추론을 요구하지 않고 `display: "summarized"`로 thinking 블록에서 읽는 것입니다.

## 해소하지 않고 보고하는 출처 모순 하나

2026년 11월 10일 기준으로 Anthropic의 공식 페이지 두 곳이 Fable 5.1의 상태를 다르게 설명합니다. [모델 개요](https://platform.claude.com/docs/en/models/overview)는 `claude-fable-5-1`을 **"Legacy models (still available)"** 아래에 나열합니다. [모델 지원 중단](https://platform.claude.com/docs/en/about-claude/model-deprecations) 상태 표는 **Active**로 나열하며, 지원 중단 공지는 없고 종료 시점은 2027년 9월 1일 이전은 아니라고 합니다.

둘은 충돌이 아니라 조정 가능하며 그 구분은 유용합니다. Anthropic 자체의 수명 주기 용어에서 **Legacy**는 "더 이상 업데이트를 받지 않으며 향후 지원 중단될 수 있음"을 뜻하고, 종료일이 지정되는 **Deprecated**의 한 단계 앞입니다. 개요의 분류는 편집상의 신호이고 상태 표는 계약상의 신호입니다. Anthropic은 공개 출시된 모델을 종료하기 전에 최소 **60일 전에 통지**하겠다고 약속하며, 그 기간은 통지가 나간 시점부터 시작됩니다.

어느 쪽이든 미적거릴 이유는 없습니다. Fable 5.1은 이제 후속 모델보다 **비쌉니다**. 전체 수명 주기 추적은 [지원 중단 및 마이그레이션 워치](/docs/whats-new/deprecations)를 보세요.

## 흔한 실수

- **"Fable 5.1에서 된다"를 기록 처리가 올바르다는 증거로 보는 것.** 계정이 2026년 8월 31일 이전이라는 것만 증명할 수도 있습니다. 이번 마이그레이션에서 가장 가능성이 높은 함정입니다.
- **`"drop_block"`을 임시방편이 아니라 해결책으로 쓰는 것.** 400을 청구서로 바꿉니다. 버려진 thinking은 모델이 다시 생각한다는 뜻입니다.
- **effort 레벨을 그대로 가져오는 것.** 같은 단어도 모델이 다르면 다른 양의 thinking을 뜻합니다. 다시 스윕하세요.
- **프롬프트에 "바로 답하라" 문장을 남겨 두는 것.** `medium` 이상에서는 더 이상 작동하지 않으면서도 토큰을 씁니다. 대신 effort를 낮추세요.
- **사용자가 소유한 코드베이스에 코드 소유권 문장을 추가하는 것.** 중복 병합이 대략 5배가 되고 출력 토큰이 약 1.5배 늘며, 여섯에서 열 번 중 한 번은 기존 기능의 동작이 바뀝니다. 일부 저장소에는 맞지만 대부분의 고객 작업에는 틀립니다.
- **대화 도중 어드바이저의 `model`을 바꾸는 것.** `tools`를 수정하므로 프리픽스 검사에 걸립니다. 새 대화에서만 하세요.
- **모델의 마무리 요약을 완전한 diff로 읽는 것.** Anthropic의 자체 테스트에 따르면 작은 변경은 요약에서 빠집니다.
- **출시 표만 보고 업그레이드하는 것.** 두 행이 Fable 5.2에 불리하며, 그중 하나는 절반도 안 되는 가격의 Opus 5.5에 대한 것입니다.

## 스스로 점검하기

<Quiz questions={[
  {
    q: "에이전트가 두 달 동안 Fable 5.1에서 오류 없이 돌았고, 요청마다 이전 사용자 턴에 상태 리마인더를 주입합니다. ID를 claude-fable-5-2로 바꿨더니 400이 나기 시작했습니다. 무슨 일이 일어난 걸까요?",
    options: [
      "Fable 5.2가 사용자 턴 수정 지원을 완전히 없앴고 우회 방법도 없다",
      "Fable 5.1에서는 2026년 8월 31일 이후 생성된 계정에서만 오류가 났던 thinking 블록 프리픽스 검사가 Fable 5.2에서는 모든 계정에 적용된다",
      "모델 ID가 잘못됐다. 날짜 접미사가 필요하다",
      "리마인더는 이제 도구 결과로 보내야 한다"
    ],
    answer: 1,
    explain: "변경 #1이며 가장 가능성 높은 마이그레이션 실패입니다. thinking 블록 앞의 무엇이든 수정하면 블록이 무효가 됩니다. Fable 5.1에서는 그 400이 최신 계정에서만 발생했기 때문에 오래된 계정은 잠복한 버그를 깔끔하게 돌렸습니다. 지속 가능한 해결책은 추가 전용 기록(턴별 리마인더에는 턴 범위 시스템 메시지)이고, 임시방편은 prefix_mismatch_behavior: \"drop_block\"이지만 모델이 다시 생각하느라 출력 토큰이 듭니다."
  },
  {
    q: "같은 대화에서 어려운 턴은 Fable 5.2로, 저렴한 턴은 Opus 5.5로 보내는 라우터를 운용합니다. 추론은 어떻게 될까요?",
    options: [
      "아무 일도 없다. Opus 5.5는 Fable 5.1보다 새로우니 Fable 5.2의 블록을 읽는다",
      "베타 헤더를 활성화하기 전까지 요청이 400으로 실패한다",
      "Opus 5.5가 모델이 보기 전에 Fable 5.2의 thinking 블록을 버린다. 요청은 성공하고, 버린 것은 과금되지 않으며, thinking-binding-controls-2026-08-01을 보내 input_transformations를 읽지 않으면 조용하다",
      "블록이 텍스트 블록으로 변환되어 입력으로 과금된다"
    ],
    answer: 2,
    explain: "보존은 일방통행입니다. Fable 5.2는 이전 모델의 블록을 읽지만, Fable 5.2의 블록은 Fable 5.2와 Mythos 5.2만 읽습니다. Opus 5.5와 Fable 5.1은 둘 다 이를 버리며, Fable 5.2 자신의 폴백 대상인 Opus 4.8과 Opus 5도 마찬가지여서 거부 폴백에서도 추론을 잃습니다."
  },
  {
    q: "Anthropic의 출시 표에서 지식 업무를 Opus 5.5에서 Fable 5.2로 옮기는 것에 불리한 행은 어느 것일까요?",
    options: [
      "FrontierSWE v2. Opus 5.5의 점수가 더 높다",
      "AA-Briefcase v1.1 Elo. 같은 벤치마크의 루브릭 점수는 Fable 5.2가 이기지만, Elo에서는 Opus 5.5가 1800, Fable 5.2가 1785이다",
      "Humanity's Last Exam. Fable 5.2가 GPT-6 Astra에 진다",
      "RoboDojo Sim. 향상 폭이 가장 작다"
    ],
    answer: 1,
    explain: "같은 벤치마크의 루브릭 점수와 일대일 Elo가 엇갈리며, Elo는 절반도 안 되는 가격의 Opus 5.5에 유리합니다. Gemini 4 Carbon도 AutomationBench에서 Fable 5.2를 앞섭니다(53.9% 대 51.4%). 별도로, 대표 행인 FrontierCode 2.0은 xhigh의 Fable 5.2와 medium의 Fable 5.1을 비교합니다. Anthropic은 이를 표시했지만 대부분의 보도에서는 빠졌습니다."
  },
  {
    q: "고객 코드베이스의 시스템 프롬프트에 '지나가다 하는 리팩터링, 이름 변경, 정리 금지'라고 적혀 있습니다. 동료가 구조를 개선하려고 코드 소유권 문장을 추가합니다. 어떤 결과를 예상해야 할까요?",
    options: [
      "아무 일도 없다. 앞의 범위 제한이 소유권 문장을 무효로 한다",
      "두 지시가 충돌하므로 400이 난다",
      "모델은 여전히 약 3분의 1의 시도에서 중복 코드를 병합하고, 출력 토큰을 약 1.5배 쓰며, 여섯에서 열 번 중 한 번은 기존 기능의 동작을 바꿀 수 있다",
      "소유권 문장은 프롬프트의 첫 줄일 때만 적용된다"
    ],
    answer: 2,
    explain: "Anthropic이 정확히 이 조합을 테스트했습니다. 범위 제한은 소유권 문장을 무효로 만들지 않습니다. 사용자가 코드를 소유하고 최소한의 변경을 원하는 고객 작업에서는 문장을 가두려 하지 말고 빼세요. 그리고 작은 변경이 빠지는 모델의 마무리 요약이 아니라 diff를 검토하세요."
  }
]} />

## 기억해 둘 용어

<Flashcards cards={[
  {front: "프리픽스 검사", back: "thinking 블록 앞의 무엇이든(system, tools, 이전 메시지) 모델이 블록을 만든 뒤 바뀌었는지 확인하는 API 테스트. Fable 5.2에서는 위반 시 모든 계정에서 400 'The block is bound to a different conversation'이 반환되고, Fable 5.1에서는 2026년 8월 31일 이후 생성된 계정에서만 반환됩니다."},
  {front: "prefix_mismatch_behavior: \"drop_block\"", back: "유효하지 않은 thinking 블록을 버리고 오류 대신 성공하게 하는 베타 설정(thinking-binding-controls-2026-08-01)으로, 버려진 블록을 최상위 input_transformations 배열에 보고합니다. 임시방편입니다. 버려진 thinking은 모델이 다시 생각한다는 뜻이라 출력 토큰이 늘어납니다."},
  {front: "computer_toolset_20260801", back: "Fable 5.2가 요구하는 컴퓨터 사용 툴셋. 이전 computer_20251124 도구는 Amazon Bedrock을 제외한 모든 플랫폼에서 400을 반환하며, Bedrock에서는 여전히 동작합니다."},
  {front: "어드바이저 짝짓기 규칙", back: "Fable 5.2 또는 Mythos 5.2 실행기는 어드바이저로 claude-fable-5-2 또는 claude-mythos-5-2만 받습니다. 어드바이저의 model을 바꾸면 tools가 수정되므로 새 대화에서 하세요. 모든 실행기가 Fable 5.2 어드바이저를 받습니다."},
  {front: "패스트 모드", back: "Fable 5.2 / Mythos 5.2의 선택 모드: 정확히 요금표의 2배($16 입력 / $80 출력)로 초당 출력 토큰 최대 2.5배. Microsoft Foundry에서는 별도 모델 ID인 claude-fable-5-2-fast입니다."},
  {front: "Fable 대 Mythos", back: "Anthropic: '동일한 기반 모델'. Fable은 모두에게 제공할 수 있게 해 주는 사이버·생물학 보호 장치를 갖추었고, Mythos는 그것이 없는 빌드로 Cyber Verification Program 등으로 인증된 조직용입니다. 서로의 thinking 블록을 읽습니다."},
  {front: "reasoning_extraction", back: "권장 서버 측 폴백이 없어 거부가 그대로 유지되는 유일한 Fable 5.2 거부 카테고리. 모델에게 내부 추론을 응답 텍스트에 재현하라고 요구하면 발생하며, 대신 display: \"summarized\"로 thinking 블록을 읽으세요."},
  {front: "Legacy 대 Deprecated", back: "Anthropic의 수명 주기 용어에서 Legacy = 더 이상 업데이트를 받지 않으며 나중에 지원 중단될 수 있음. Deprecated = 권장하지 않으며 종료일이 지정됨. Fable 5.1은 현재 모델 개요에서는 Legacy, 상태 표에서는 Active로 나열됩니다."},
]} />

## 핵심 정리

<Callout type="takeaways" items={[
  "모든 계정으로 확대된 프리픽스 검사는 기능이 아니라 가장 큰 위험입니다. 대화 기록을 수정하는 코드는 Fable 5.1에서 오래된 계정으로는 문제없이 돌았고 교체 후에는 400을 반환합니다. 오류를 본 적이 없어도 테스트하세요.",
  "이번은 이전 모델보다 저렴한 최초의 Claude 플래그십 포인트 릴리스입니다. $10/$50 대신 $8/$40이며 캐시 읽기 배수는 0.025배로 그대로입니다. Fable 5.1에 머물 가격상의 이유는 없습니다.",
  "여전히 저렴한 선택지는 아닙니다. 2026년 12월 21일부터 Anthropic이 권장하는 출발점인 Opus 5.6(Opus 5.5 대체)은 절반 가격입니다. 더 높은 effort의 Opus로 한 평가가 부족할 때 Fable 5.2를 꺼내 드세요.",
  "추가하기 전에 지우세요. '숙고하지 말고 바로 답하라'는 medium 이상의 effort에서 더는 통하지 않고, 프롬프트에 쓴 토큰 예산은 동일 성능에 비용만 올렸으며, Opus 5.5의 '그 답은 완료된 것으로 취급하라' 문장은 모델이 자신의 이전 실수를 지적할 가능성을 크게 낮춥니다.",
  "코드 소유권 문장은 이번 릴리스에서 가장 효과가 큰 한 줄이자 진짜 거래입니다. 중복 병합이 10분의 1 미만에서 약 절반으로 늘지만 출력 토큰은 약 1.5배, 요청하지 않은 동작 변경은 여섯에서 열 번 중 한 번입니다. 자신의 저장소에는 맞고 대부분의 고객 작업에는 틀립니다.",
  "출시 표는 각주와 함께 읽으세요. 대표 행인 FrontierCode 2.0은 xhigh와 medium을 비교하고, Gemini 4 Carbon이 AutomationBench를 이기며, Opus 5.5가 절반도 안 되는 가격으로 AA-Briefcase Elo를 이깁니다.",
]} />

## 다음 읽을거리

- [Claude Fable 5.1: 무엇이 바뀌었고 어떻게 마이그레이션하나](/docs/models/fable-5-1-field-guide) — 이번 릴리스가 대체하는 릴리스이자 상시 켜진 thinking과 강제 `tool_choice` 규칙의 출처
- [Claude Opus 5.6 & Sonnet 5.6: 필드 가이드](/docs/models/opus-5-6-sonnet-5-6-field-guide) — Opus 5.6은 Anthropic이 이제 가장 먼저 쓰라고 권하는 모델이며, 절반 가격입니다
- [Claude Opus 5.5: 필드 가이드](/docs/models/opus-5-5-field-guide) — 이전 Opus이자 Fable 5.2 출시 표의 비교 열
- [속지 않고 AI 벤치마크 읽는 법](/docs/models/reading-ai-benchmarks) — 이 페이지가 출시 표를 읽는 방식의 바탕이 되는 체크리스트
