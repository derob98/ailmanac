# effort 튜닝: 5단계, 모델별 기본값, 그리고 캐시의 함정

> Source: https://derob98.github.io/ailmanac/ko/docs/api/effort-tuning · AILmanac (CC BY 4.0) · last verified 2026-12-27

2026년 7월의 effort 파라미터에는 low, medium, high, xhigh, max 다섯 단계가 있으며 최상위가 아니라 output_config 안에 들어갑니다. 사고뿐 아니라 도구 호출에도 영향을 주고, 대화 도중에 바꾸면 프롬프트 캐시가 무효화되며, 모델마다 권장 시작점이 다릅니다. 실전 튜닝 가이드입니다.

<LevelBadge level="intermediate" />

**2026년 7월 22일**, Anthropic은 `effort`를 Claude Managed Agents의 모델 설정에 통합해, Messages API가 조용히 다섯 단계로 늘려 온 제어를 한 바퀴 돌려 마무리했습니다. 2026년 초의 블로그 글에서 `messages.create` 최상위에 `effort="high"`를 복사해 쓰고 있다면, 요청은 유효해 보이지만 Claude가 여러분이 생각하는 필드를 따르지 않을 수 있습니다. 이 파라미터는 이제 `output_config` 안에 있고, API는 모델 카드에 문서화된 단계만 적용합니다.

이 글은 실전 튜닝 가이드입니다. 요청에서 `effort`가 실제로 어디에 들어가는지, 다섯 단계가 정말 무엇을 하는지(사고 깊이만이 아니라 도구 호출 횟수를 바꿉니다), 놀라운 모델별 기본값, 그리고 지출을 조용히 부풀리는 한 가지 함정, 즉 대화 도중에 effort를 바꾸면 프롬프트 캐시가 무효화된다는 점을 다룹니다.

<Callout type="objectives" items={[
  "effort 필드를 올바르게 배치하기 — Messages API에서는 output_config 안에, Managed Agents에서는 model 객체 안에, Claude Code에서는 /effort 또는 CLAUDE_CODE_EFFORT_LEVEL로",
  "모델별 시작 단계 고르기 — high는 대부분의 모델에서 API 기본값이지만 Opus 5.6, Opus 5.5, Sonnet 5.6, Haiku 5.5는 medium이 기본값이며, 권장 시작 effort도 또 다르다 (에이전트형 코딩은 Sonnet 5.5 medium, Sonnet 4.6 medium, Opus 4.7/4.8 xhigh, Fable 5.1 high)",
  "effort가 텍스트, 도구 호출, (활성 시) 사고를 포함한 모든 토큰에 영향을 준다는 점 이해하기 — effort를 낮추면 장황함뿐 아니라 도구 호출 횟수도 줄어든다",
  "캐시의 함정 피하기 — 한 대화 안에서 effort를 바꾸면 프롬프트 캐싱이 무효화되어 청구액이 조용히 두 배가 될 수 있다",
  "Claude Code의 effort 기능 알기 — /effort, ultrathink(한 턴), ultracode(xhigh + 상시 멀티에이전트 허용), 환경 변수 CLAUDE_CODE_EFFORT_LEVEL 덮어쓰기",
]} />

<VerifyNote lastVerified="2026-12-27" source="https://platform.claude.com/docs/en/build-with-claude/effort">
Anthropic 공식 effort 문서를 기준으로 검증했습니다. 모델별 기본값, `xhigh`/`max` 지원 목록, 메시지 단위 effort의 베타 상태와 지원 모델은 릴리스마다 바뀝니다. 프로덕션에서 동작을 고정하기 전에 원문을 다시 확인하세요.
</VerifyNote>

## 다섯 단계 (그리고 "ultracode"의 위치)

2026년 7월 22일 기준 effort 척도에서 API가 받는 값은 **다섯 가지**입니다.

| 단계 | 하는 일 | 언제 쓰나 |
|---|---|---|
| `low` | 가장 효율적. 성능은 다소 줄지만 토큰을 크게 절약. 도구 호출이 적고, 확인은 간결하며, 서두가 없음. | 단순 분류, 대용량 워크로드, 채팅, 지연에 민감한 UX, 범위가 좁은 작업을 맡는 서브에이전트 |
| `medium` | 균형형. high 대비 토큰을 적당히 절약. | 속도·비용·품질의 균형이 필요한 에이전트형 작업, high에서 비용을 의식해 한 단계 내릴 때 |
| `high` | 높은 성능. **파라미터를 생략한 것과 같음 — 단, 기본값이 `medium`인 Opus 5.6, Opus 5.5, Sonnet 5.6, Haiku 5.5를 제외한 모든 모델에서.** | 복잡한 추론, 어려운 코딩, 속도보다 품질이 중요한 에이전트형 작업 |
| `xhigh` | 장기 작업을 위한 확장된 성능. high보다 토큰 사용량이 눈에 띄게 많을 것으로 예상. | 장시간(30분 이상) 에이전트형·코딩 작업, 수백만 토큰 규모의 예산, 여러 파일에 걸친 깊은 리팩터링 |
| `max` | 절대적 최대 성능, 토큰 지출 제약 없음. | 진짜 최전선의 문제에만. 구조화된 출력 작업에서는 과하게 생각할 수 있음. |

`max`도 `xhigh`도 모든 모델에서 쓸 수 있는 것은 아닙니다. 배포하기 전에 모델별로 단계를 확인하세요. `xhigh`는 **Claude 4.7 이후의 모든 모델**(Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Fable 5, Mythos 5, Opus 5.6, Opus 5.5, Opus 5, Opus 4.8, Opus 4.7, Sonnet 5.6, Sonnet 5.5, Sonnet 5, Haiku 5.5)에서 지원됩니다. `max`는 이 모델들에 더해 **Mythos Preview, Opus 4.6, Sonnet 4.6**에서도 지원됩니다. Opus 4.5는 effort를 지원하지만 상위 두 단계는 지원하지 않습니다. Anthropic의 표현으로는 "Not every model that supports `max` supports `xhigh`."

<Callout type="tip" items={[
  "effort를 모델 자체의 기본값으로 설정하면 파라미터를 생략한 것과 정확히 같은 동작이 됩니다 — 대부분의 모델에서는 'high', Opus 5.6, Opus 5.5, Sonnet 5.6, Haiku 5.5에서는 'medium'입니다. 캐시된 대화에서 \"명시하려고\" 설정하지 마세요. 일부 요청에는 필드를 쓰고 다른 요청에는 쓰지 않으면 캐시가 무효화됩니다.",
  "'ultracode'는 여섯 번째 단계가 아닙니다. xhigh에 더해, 대화 도중의 시스템 메시지로 부여되는, Claude Code가 멀티에이전트 워크플로를 시작할 수 있는 상시 허용입니다. API가 받는 값은 다섯 가지입니다.",
]} />

## 대부분의 블로그 글이 틀리는 필드 구조

2026년 초의 effort 파라미터 설명은 최상위 필드를 보여 줍니다.

```python
# WRONG on current models — silently ignored or 400
client.messages.create(
    model="claude-opus-4-8",
    effort="medium",
    ...
)
```

현재 API는 `effort`를 `output_config` 객체 안에 두고, `messages`/`model`과 같은 수준으로 전달합니다.

<PromptCard title="올바른 effort 배치 — Messages API">
{`import anthropic

client = anthropic.Anthropic()

response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=4096,
    output_config={"effort": "medium"},
    messages=[{
        "role": "user",
        "content": "Analyse the trade-offs between microservices and monoliths."
    }],
)

print(response.content[0].text)`}
</PromptCard>

Claude Managed Agents(2026년 7월 22일 변경)에서는 에이전트 생성 시 `effort`를 에이전트의 `model` 객체 안에 넣습니다. 세션이 설정하는 것이 아니라 에이전트 버전이 설정합니다.

<PromptCard title="올바른 effort 배치 — Managed Agents (POST /v1/agents)">
{`# Effort travels with the versioned agent config,
# not the per-run session. Every session pinned to
# this agent version runs at xhigh.

POST https://api.anthropic.com/v1/agents
{
  "name": "code-reviewer",
  "model": {
    "id": "claude-opus-4-8",
    "effort": "xhigh"
  },
  "system_prompt": "You review pull requests for security issues.",
  "tools": [...],
  "mcp_servers": [...]
}`}
</PromptCard>

## effort는 사고 제어가 아니다

이것이 두 번째 큰 오해입니다. effort는 사고가 활성화되어 있든 **아니든** 동작하며, 사고가 아닌 응답 부분에서 Claude가 쓰는 토큰을 바꿉니다.

- **도구 호출.** effort가 낮을수록 호출이 줄어듭니다. Claude는 작업을 한 번의 호출로 묶고, 선택적 탐색을 건너뛰며, 서두 없이 바로 행동합니다.
- **텍스트 길이.** effort가 낮을수록 출력이 간결해집니다. 도구 호출 뒤에 상세한 요약 대신 짧은 확인만 하고, 코드 주석도 줄어듭니다.
- **사고 깊이**(사고가 켜져 있을 때). effort가 낮을수록 쉬운 프롬프트에서는 사고를 아예 건너뛰고, 정말 어려운 프롬프트에서는 여전히 사고하되 덜 합니다.

마지막 항목이 중요합니다. `low` effort에서도 증명 문제에서는 과제가 요구하므로 Claude가 사고합니다. effort는 엄격한 토큰 예산이 아니라 *행동 신호*입니다. 하드 상한을 기대하지 마세요.

`thinking` 파라미터와 `effort` 파라미터는 서로 다른 질문에 답합니다. `thinking`은 Claude가 사고 블록을 생성하느냐를 정합니다. `effort`는 적응형 사고가 켜져 있을 때 Claude가 얼마나 자주, 얼마나 깊이 사고하는지를 포함해 응답 전체에 얼마나 많은 노력이 들어가는지를 정합니다. `effort="adaptive"`를 넘기는 것은 흔한 실수입니다. `adaptive`는 *사고 모드*이지 effort 단계가 아닙니다.

<Callout type="tip">
<strong>Opus 4.5</strong> — effort를 지원하는 유일한 확장 사고 전용 모델 — 에서는 effort <em>와</em> `budget_tokens`를 함께 설정합니다. 작업에 맞는 effort 단계를 고른 다음, 추론 깊이에 맞춰 사고 토큰 예산을 정하세요. effort를 지원하는 다른 모든 모델은 적응형 사고를 쓰며 `budget_tokens`를 받지 않습니다.
</Callout>

## 팀을 놀라게 하는 모델별 시작점

API 기본값은 effort를 지원하는 대부분의 모델에서 `high`입니다 — **하지만 전부는 아닙니다. Opus 5.6, Opus 5.5, Sonnet 5.6, Haiku 5.5는 기본값이 `medium`입니다.** 게다가 Anthropic의 *권장 시작 effort*는 모델마다 다르고, 팀이 과소·과대 지출을 하는 곳이 바로 이 불일치입니다.

<Steps items={[
  {title: "Opus 5.6 — 기본값인 medium에서 시작", body: "Opus 5.6은 다섯 단계를 모두 지원하며 Opus 5.5처럼 medium이 기본값입니다. 다만 같은 단계라도 Opus 5.5와 같은 양의 사고를 만들지는 않으므로, effort를 명시적으로 지정하고 다시 테스트하세요. 적응형 사고가 항상 켜져 있어 effort가 주된 제어 수단입니다. 사고도 max_tokens에 포함됩니다. 에이전트형 코딩에서는 128,000(최대값)으로 설정하고, xhigh나 max의 다른 작업에서는 64,000에서 시작해 스트리밍을 사용하세요."},
  {title: "Sonnet 5.6 — 이제 medium이 기본값", body: "Sonnet 5.6의 기본값은 medium으로, Sonnet 5.5와 effort를 지원하는 이전 모든 Sonnet보다 한 단계 낮으며, 각 단계는 Sonnet 5.5 기준으로 재보정되었습니다. medium에서 시작하세요. low에서는 토큰을 덜 쓰지만 작업 검증도 줄어듭니다. medium으로 부족하면 max보다 먼저 high와 xhigh를 시도하세요. max는 이득 없이 훨씬 많은 토큰을 쓸 수 있습니다. 사고는 끌 수 없습니다. thinking 타입이 'disabled'나 'between_tools'이면 모든 단계에서 400이 반환됩니다. 필드를 생략하고 low에서 시작하세요."},
  {title: "Opus 5.5 — 기본값은 high가 아니라 medium", body: "Opus 5.5는 medium을 기본값으로 쓴 최초의 Opus이므로, effort를 생략한 요청은 Opus 5에서 같은 코드를 돌릴 때보다 한 단계 낮게 실행됩니다. 마이그레이션 후 품질이 떨어졌다면 가장 먼저 이것을 확인하세요. 적응형 사고는 항상 켜져 있고 끌 수 없으므로(thinking: {type: 'disabled'}는 모든 단계에서 400 반환), effort가 추론량과 요청 비용을 정하는 유일한 수단입니다. 설정을 그대로 가져오지 말고 effort를 새로 스윕하세요 — 같은 단계에서 Opus 5보다 턴당 더 많이 사고합니다."},
  {title: "Haiku 5.5 — 이쪽도 기본값은 medium, 그리고 low가 절약 단계", body: "기본값이 medium인 또 하나의 모델이며, effort를 지원하는 최초의 Haiku입니다. 에이전트형 코딩을 포함한 대부분의 작업은 medium에서 시작하세요. 가장 싸고 빠른 low는 채팅, 짧은 도구 작업, 단순한 대용량 요청에 쓰되, 트레이드오프를 알아 두세요. 긴 에이전트 프롬프트에서 low는 검색을 건너뛰거나, 일찍 멈추거나, 확인을 생략할 가능성이 더 높습니다. 지식 업무, 더 긴 에이전트 작업, 엄격한 지시 준수에는 high로 올리세요. 확정하기 전에 xhigh/max를 Sonnet 5.5와 비용·속도로 비교하세요."},
  {title: "Fable 5.1과 Sonnet 5.5 — 기본값은 여전히 high", body: "둘 다 high가 기본값이며 다섯 단계를 모두 지원합니다. Fable 5.1에서는 high에서 시작해, 성능에 가장 민감한 에이전트형·코딩 작업에는 xhigh/max로 올리고, 평가에서 품질이 유지됨을 확인하면 medium/low로 내리세요. Sonnet 5.5의 단계는 Sonnet 5 대비 재보정되었습니다 — 같은 단계가 더 이상 같은 양의 사고를 주지 않으므로 다시 스윕하세요. Sonnet 5.5의 에이전트형 코딩은 명세가 분명한 작업은 medium에서, 더 어려운 작업은 high로 시작하세요. 에이전트형 코딩에서는 max_tokens를 모델의 최대치인 128,000으로 설정하고 스트리밍하세요."},
  {title: "Sonnet 5 — high(기본값)에서 시작", body: "Sonnet 5는 API와 Claude Code 모두에서 기본값이 high이고 권장도 같습니다. xhigh는 가장 어려운 코딩·에이전트형 작업에서만 올리세요. 비용 절감을 위해 medium으로 내릴 수 있습니다 — Sonnet 5 medium은 Sonnet 4.6 high와 비슷합니다. 채팅과 코딩이 아닌, 지연에 민감한 워크로드에는 low를 쓰세요."},
  {title: "Sonnet 4.6 — medium에서 시작, 기본값을 덮어쓰기", body: "Sonnet 4.6은 기본값이 high이지만, Anthropic 자신의 지침은 에이전트형 코딩을 포함한 대부분의 애플리케이션에서 균형 잡힌 기본값으로 medium을 권장합니다. effort='medium'을 명시적으로 설정하세요. 그렇지 않으면 high를 물려받아 원하지 않은 지연 비용을 치르게 됩니다."},
  {title: "Opus 4.7과 4.8 — 코딩은 xhigh, 나머지는 high에서 시작", body: "기본값은 high이지만 코딩과 에이전트형 작업의 권장은 xhigh입니다. 지능에 민감한 워크로드에는 high를 최소선으로 쓰세요. 평가에서 품질이 유지될 때만 medium으로 내리세요. max는 진짜 최전선의 문제를 위해 아껴 두세요 — 대부분의 워크로드에서 max는 작은 품질 향상에 비해 상당한 비용을 더하고, 구조화된 출력 작업에서는 과하게 생각할 수 있습니다."},
  {title: "Opus 4.7은 low/medium을 더 엄격하게 지킨다 — 깊이가 필요하면 프롬프트로 요청", body: "Opus 4.7(과 4.8)은 low/medium에서 Opus 4.6보다 작업 범위를 더 좁게 잡습니다. low에서 복잡한 프롬프트에 얕은 추론이 보이면, 프롬프트로 우회하지 말고 effort를 올리세요. 지연 때문에 low에 머물러야 한다면 'This task involves multistep reasoning. Think carefully before responding.' 같은 목표가 분명한 한 줄을 추가하세요."},
  {title: "Fable 5와 Mythos 5 — high가 주된 제어", body: "Fable 5에서 effort는 지능·지연·비용을 조절하는 주된 레버입니다. high(기본값)에서 시작하고, 성능에 가장 민감한 작업에는 xhigh를 쓰며, 일상적인 작업에는 medium이나 low로 내리세요 — Fable 5의 낮은 단계도 이전 모델의 xhigh를 능가합니다. high/xhigh에서는 사고와 응답 텍스트를 합쳐서 제한하므로 큰 max_tokens를 설정하세요."},
  {title: "xhigh 또는 max의 Opus 4.7/4.8 — max_tokens를 최소 64k로 올리기", body: "두 모델 모두 xhigh/max에서 서브에이전트와 도구 호출 전반에 걸쳐 많이 소비할 수 있습니다. Anthropic은 max_tokens를 64k에서 시작해 조정하라고 권장합니다. 4096으로 두면 유망한 출발 뒤에 stop_reason='max_tokens'로 잘린 응답을 받게 됩니다."},
]} />

## 캐시의 함정 — 청구액을 조용히 두 배로 만드는 것

프롬프트 캐싱은 캐시 읽기를 표준 입력 가격의 일부(대부분의 모델에서 10분의 1, 최신 모델에서는 그보다 낮음 — [Pricing](https://platform.claude.com/docs/en/about-claude/pricing) 참조)로 제공합니다. 같은 대화에서 요청 사이에 **최상위** `output_config.effort`를 바꾸면 모델을 바꿀 때와 똑같이 **캐시가 무효화됩니다**. 최상위 effort는 렌더링된 프롬프트를 형성하므로, 새 값이면 일치하는 캐시된 접두사가 없습니다. 긴 컨텍스트에서는 이후 모든 후속 턴마다 전체 기록을 정가로 다시 읽는 셈입니다.

### 탈출구: 메시지 단위 effort (베타)

최신 모델은 캐시를 잃지 않고 effort를 바꿀 수 있게 해 줍니다. `output_config.effort`에 새 단계를 담은, `content`가 빈 `role: "system"` 메시지를 추가하면, 그 앞의 모든 것이 바이트 단위로 동일하게 유지되므로 캐시된 접두사가 계속 일치합니다.

<PromptCard title="캐시 미스 없이 대화 도중 effort 바꾸기">
{`# Beta header required:
#   anthropic-beta: mid-conversation-output-config-2026-07-01

{
  "model": "claude-fable-5-1",
  "max_tokens": 4096,
  "output_config": {"effort": "high"},
  "messages": [
    {"role": "user", "content": "Plan a migration from SQLite to PostgreSQL."},
    {"role": "assistant", "content": "1. Export... 2. Create schema... 3. Import."},
    {"role": "system", "content": [], "output_config": {"effort": "low"}},
    {"role": "user", "content": "Summarize the plan in one sentence."}
  ]
}`}
</PromptCard>

2026년 12월 27일 기준 지원 현황: Claude API와 Google Cloud에서는 **Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Opus 5.6, Opus 5.5, Opus 5, Sonnet 5.6, Sonnet 5.5, Haiku 5.5**에서 동작합니다. 다른 플랫폼은 저마다 더 작고 서로 다른 일부만 지원합니다(예를 들어 Amazon Bedrock의 Messages API는 **Fable 5.1, Mythos 5.1, Opus 5.5**만 나열합니다). 의존하기 전에 [플랫폼별 표](https://platform.claude.com/docs/en/build-with-claude/effort-per-message#feature-availability)를 확인하세요. 베타 헤더 `mid-conversation-output-config-2026-07-01`이 필요하며, 없으면 메시지 단위 `output_config`는 `400 messages.N.output_config: Extra inputs are not permitted`를 반환합니다. 헤더가 있어도 지원되지 않는 모델(Fable 5 포함)에서는 `400 output_config.effort requires a model that supports per-turn effort; this model does not`가 나옵니다.

사고가 꺼져 있으면 턴 단위 effort 변경을 거부하는 모델이 셋 있습니다. **`thinking: {"type": "between_tools"}`인 Sonnet 5.5**, 그리고 **`thinking: {"type": "disabled"}`인 Opus 5와 Haiku 5.5**는 메시지 단위 단계가 현재 적용 중인 단계와 다르면 400을 반환합니다. 이 경우 effort를 바꾸려면 적응형 사고를 쓰세요.

그 밖의 모든 경우에는 예전 규칙이 여전히 유효합니다 — 단계를 하나 골라 유지하세요.

<Callout type="tip" items={[
  "메시지 단위 effort가 없는 모델에서는 캐시된 대화 '안'이 아니라 워크로드 '사이'에서 effort를 바꾸세요. 대화 시작 때 단계를 정하고 /clear 할 때까지 일정하게 유지하세요.",
  "둘 다 가능하더라도 최상위 변경보다 메시지 단위 effort를 선호하세요. Fable 5.1에서는 최상위 전환이 모델을 덜 안정적으로 이끌기도 합니다. 이전 응답이 옛 단계에서 쓰였고 모델이 그것들과 일관성을 유지하려는 경향이 있기 때문입니다.",
  "Claude Code에서 세션 중 /effort는 모델을 바꾸는 것과 같습니다 — 다음 턴에 큰 캐시 미스가 난다고 예상하세요.",
  "한 턴만 깊이를 올리고 싶다면 /effort xhigh 대신 Claude Code의 'ultrathink'(한 턴짜리 더 깊은 추론)를 쓰세요. 세션 설정을 바꾸지 않아도 됩니다.",
  "세션의 나머지 동안 올려야 한다면 일찍 하세요. 3번째 턴의 전환은 싸지만, 30번째 턴의 전환은 30턴 분량의 컨텍스트를 정가로 다시 읽습니다.",
]} />

따름정리: 캐시된 일부 요청에는 `effort="high"`를 명시하고 다른 요청에는 생략해도 똑같이 캐시가 무효화됩니다. 둘은 *동작으로는* 같지만 *텍스트로는* 다르기 때문입니다. 하나의 규칙(항상 설정 또는 항상 생략)을 정해 유지하세요.

## Claude Code — CLI에서의 사용

Claude Code는 effort를 대화형 명령, 실행 플래그, 환경 변수로 제공합니다 (가장 높은 우선순위가 이기며, 역순으로 적용).

```bash
# In-session (interactive slider, or direct)
/effort
/effort xhigh
/effort auto           # reset to model default

# At launch
claude --effort low

# Environment (overrides everything else)
CLAUDE_CODE_EFFORT_LEVEL=high claude
```

effort 단계는 아니지만 비슷하게 동작해서 알아 둘 만한 명령이 둘 있습니다.

- **`ultrathink`** — 세션 effort를 바꾸지 *않는* 한 턴짜리 더 깊은 추론 추가분입니다. 이후 모든 턴의 캐시를 무효화하지 않고 다음 턴만 더 열심히 생각하게 하고 싶을 때 쓰세요.
- **`ultracode`** — 세션 전체를 `xhigh`로 설정하고 **동시에** Claude Code에 멀티에이전트 워크플로를 시작할 수 있는 상시 허용을 부여합니다(대화 도중의 시스템 메시지로). API에는 `ultracode` 값이 없습니다 — `xhigh`와 오케스트레이션 허용을 합친 CLI 편의 기능입니다.

기억할 지속성 규칙: `low`, `medium`, `high`, `xhigh`는 한 번 설정하면 Claude Code 세션을 넘어 유지됩니다. `max`는 현재 세션에만 적용되므로 다음에 다시 적용해야 합니다.

## 튜닝 실습 — 프롬프트 하나, effort 셋

감각을 맞추기 위해 *같은* 프롬프트를 세 단계로 실행하고 출력의 모양을 비교해 보세요.

<PromptCard title="튜닝 보정용 프롬프트 (low, high, xhigh로 실행)">
{`Task: Review this pull request for security issues.

<pr_diff>
[paste a real diff — 300+ lines, multi-file, at least one auth-touching change]
</pr_diff>

Report: severity-tagged findings + a one-line fix per finding.
Do not restate what the diff does.`}
</PromptCard>

대략 이렇게 기대하세요.

- **low** — 명백한 고위험 문제(SQL 문자열 연결, 헤더의 검증되지 않은 사용자 입력)는 잡습니다. 미묘한 로직 버그는 놓칩니다. 도구가 있으면 1~2회 호출. 출력이 짧고 빠릅니다.
- **high** — 전체 분석. 미묘한 것을 포함해 대부분의 취약점을 잡습니다. 관련 파일을 읽기 위한 여러 번의 표적 도구 호출. 구조화된 결과. 대부분의 팀이 여기서 멈춥니다.
- **xhigh** — 철저함. 새로운 공격 벡터와 심층 방어까지 고려합니다. low/high가 건드리지 않은 인접 파일까지 읽습니다. 도구 호출이 훨씬 많고 토큰 사용량도 눈에 띄게 많습니다.

평가에서 `high`와 `xhigh`가 여러분의 코드베이스에서 같은 결과를 낸다면 `high`로 출시하세요. xhigh의 가치는 작업이 반복적인 도구 호출과 상세한 탐색의 덕을 볼 때 나타나며, 바로 그때 Anthropic이 권장하는 경우입니다.

## Sonnet 5는 보정을 옮겼다 — 단계를 그대로 옮기지 말 것

Sonnet 4.6을 `high`로 쓰다가 Sonnet 5로 마이그레이션했다면, 같은 단계를 유지할 때 Sonnet 5는 Sonnet 4.6이 `max`에서 쓰던 양에 가깝게 소비합니다. Sonnet 5의 effort 척도는 *이동*했습니다. Anthropic 자신의 지침은 **Sonnet 5 medium ≈ Sonnet 4.6 high**입니다. effort를 조정하지 않고 트래픽을 재생했다면 요청당 비용 차이를 확인해 볼 가치가 있습니다. 마이그레이션 전체 이야기는 [Sonnet 5 필드 가이드](/docs/models/sonnet-5-field-guide)를 보세요.

## 굳히기

<Flashcards cards={[
  {front: "Messages API에서 effort 필드는 어디에 들어가나?", back: "messages.create 최상위의 output_config 객체 안 — output_config: {effort: 'medium'}. 최상위 effort 인수가 아닙니다."},
  {front: "effort의 다섯 단계는?", back: "low, medium, high, xhigh, max. high는 대부분의 모델에서 기본값이지만 Opus 5.6, Opus 5.5, Sonnet 5.6, Haiku 5.5는 medium이 기본값입니다."},
  {front: "high가 아니라 medium이 기본 effort인 모델은?", back: "Opus 5.6, Opus 5.5, Sonnet 5.6, Haiku 5.5. Opus 5에서 Opus 5.5나 5.6으로, 또는 Sonnet 5.5에서 Sonnet 5.6으로 옮긴 코드는 effort를 명시하지 않으면 한 단계 낮게 실행됩니다."},
  {front: "effort는 사고 외에 다른 것에도 영향을 주나?", back: "예 — 응답의 모든 토큰에 영향을 줍니다: 텍스트, 도구 호출(effort가 낮을수록 호출 감소), 활성 시 사고."},
  {front: "대화 도중에 effort를 바꾸면 어떻게 되나?", back: "최상위 수준의 변경은 모델을 바꾸는 것처럼 프롬프트 캐싱을 무효화합니다. 메시지 단위 형식, 즉 content가 비어 있고 새 output_config.effort를 담은 role:'system' 메시지를 베타 헤더 mid-conversation-output-config-2026-07-01과 함께 보내면 지원 모델에서 캐시가 유지됩니다. Claude API에서는 Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Opus 5.6, Opus 5.5, Opus 5, Sonnet 5.6, Sonnet 5.5, Haiku 5.5입니다."},
  {front: "'ultracode'는 여섯 번째 effort 단계인가?", back: "아닙니다. Ultracode는 xhigh를 설정하고 멀티에이전트 오케스트레이션에 대한 상시 허용을 함께 부여하는 Claude Code CLI 편의 기능입니다. API는 문서화된 다섯 단계만 받습니다."},
  {front: "코딩 작업에서 Opus 4.7/4.8의 권장 effort는?", back: "xhigh — 그리고 max_tokens를 최소 64k로 올려 모델이 서브에이전트 전반에서 추론하고 도구를 호출할 여유를 주세요."},
  {front: "Sonnet 5의 effort 척도는 Sonnet 4.6과 어떻게 비교되나?", back: "이동했습니다. Sonnet 5 medium은 대략 Sonnet 4.6 high와 같습니다. 마이그레이션에서 effort 단계를 1:1로 옮기지 마세요."},
  {front: "Claude Managed Agents에서 effort는 어디에 들어가나?", back: "에이전트 생성 시(POST /v1/agents) 버전 관리되는 에이전트 설정의 model 객체 안 — 세션 단위가 아닙니다. 2026년 7월 22일 출시."},
]} />

<Quiz title="스스로 점검하기" questions={[
  {q: "Messages API에서 유효한 effort 값이 아닌 것은?", options: ["low", "medium", "adaptive", "xhigh"], answer: 2, explain: "'adaptive'는 사고 모드이지 effort 단계가 아닙니다. 유효한 다섯 값은 low, medium, high, xhigh, max입니다."},
  {q: "캐시된 20턴 대화에서 21번째 턴에 최상위 effort를 high에서 xhigh로 바꿨습니다. 어떻게 되나?", options: ["아무 일도 없다 — effort는 캐시에 영향을 주지 않는 런타임 힌트다", "Claude가 더 많이 사고하므로 다음 요청이 약간 더 비싸다", "다음 요청이 캐시를 무효화하고 앞선 20턴 전체를 입력 정가로 다시 읽는다", "대화 도중에는 effort를 바꿀 수 없으므로 API가 400을 반환한다"], answer: 2, explain: "최상위 effort는 렌더링된 프롬프트를 형성하므로 바꾸면 모델을 바꿀 때처럼 프롬프트 캐싱이 무효화됩니다. 긴 기록에서는 다음 턴의 입력 비용이 10배가 될 수 있습니다. 메시지 단위 형식(mid-conversation-output-config-2026-07-01 베타 뒤의 role:'system' 메시지)은 최신 모델에서 이를 피합니다."},
  {q: "Opus 5.5를 쓰면서 effort 파라미터를 완전히 생략했습니다. 어떤 단계로 실행되나?", options: ["high — 모든 모델의 API 기본값", "medium — Opus 5.5는 medium이 기본값인 모델 중 하나", "low — effort를 생략하면 지출이 최소화된다", "xhigh — Opus 모델은 코딩에서 xhigh가 기본값이다"], answer: 1, explain: "Opus 5.6, Opus 5.5, Sonnet 5.6, Haiku 5.5는 medium이 기본값이고, effort를 지원하는 다른 모든 모델은 high가 기본값입니다. 따라서 Opus 5에서 옮긴 코드는 effort를 명시하지 않으면 예전보다 한 단계 낮게 실행됩니다."},
  {q: "Claude Code에서 세션의 effort 설정은 건드리지 않고 '다음' 턴만 더 열심히 추론하게 하고 싶습니다. 가장 좋은 방법은?", options: ["/effort max를 한 뒤 턴이 끝나면 /effort auto", "그 한 턴에 ultrathink 사용", "--effort xhigh로 Claude Code 재시작", "서브셸에서 CLAUDE_CODE_EFFORT_LEVEL=max 설정"], answer: 1, explain: "ultrathink가 바로 그런 용도입니다. 세션 effort를 바꾸지 않는 한 턴짜리 더 깊은 추론 추가분이므로 이후 턴의 캐시를 무효화하지 않습니다."},
  {q: "Opus 4.8에서 effort='xhigh'일 때, 긴 사고 뒤에 응답이 계속 stop_reason='max_tokens'로 잘립니다. 가장 가능성 높은 해결책은?", options: ["effort를 high로 낮춘다", "max_tokens를 64k 이상으로 올린다", "사고를 끈다", "Opus 4.7로 바꾼다"], answer: 1, explain: "max_tokens는 사고와 응답 텍스트를 합쳐서 제한합니다. xhigh에서 Anthropic은 max_tokens를 64k에서 시작하라고 권장합니다. '답변만'을 기준으로 잡은 한도는 내부 추론이 무거운 응답을 잘라 버립니다."},
  {q: "Claude Managed Agents 에이전트를 만들 때(2026년 7월 업데이트) effort는 어디에 들어가나?", options: ["POST /v1/sessions의 각 세션에", "POST /v1/agents의 최상위 필드로", "POST /v1/agents의 model 객체 안에", "대화 도중의 시스템 메시지에"], answer: 2, explain: "2026년 7월 22일 업데이트로 에이전트 생성 시 model 객체 안에 'effort'를 넘길 수 있게 되었습니다. 세션은 고정된 에이전트 버전의 effort를 상속하며, 실행마다 설정하지 않습니다."},
  {q: "Sonnet 5의 'medium'이 'high'의 Sonnet 4.6과 가장 비슷하게 동작하게 만드는 변화는?", options: ["Sonnet 5가 더 작은 컨텍스트 윈도우를 쓴다", "두 모델 사이에서 effort 척도가 이동했다", "Sonnet 5가 medium에서 도구 사용을 끈다", "Sonnet 5에서 medium의 이름이 바뀌었다"], answer: 1, explain: "Anthropic 자신의 지침: Sonnet 5 medium ≈ Sonnet 4.6 high. 마이그레이션에서 effort 단계를 1:1로 옮기지 마세요."}
]} />

## 출처 및 더 읽을거리

- [Anthropic — Effort (build-with-claude/effort)](https://platform.claude.com/docs/en/build-with-claude/effort) — 다섯 단계, `output_config.effort`, 모델별 권장 사항에 대한 공식 레퍼런스
- [Anthropic — Thinking (build-with-claude/thinking)](https://platform.claude.com/docs/en/build-with-claude/thinking) — effort가 적응형 사고와 어떻게 상호작용하는지, 어떤 제어를 언제 쓸지
- [Anthropic Platform 릴리스 노트 — 2026년 7월 22일 항목](https://platform.claude.com/docs/en/release-notes/overview) — Managed Agents의 `effort` 출시와 같은 날 나온 webhook·세션 시딩 변경
- [Prompting Claude Sonnet 5 — effort와 사고 깊이 보정](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-sonnet-5) — Sonnet 5의 effort 척도 이동과 xhigh를 쓸 시점
- [Anthropic — Task budgets](https://platform.claude.com/docs/en/build-with-claude/task-budgets) — 전체 에이전트 루프에 대한 권고성 토큰 예산, 긴 실행에서 effort를 보완
- [AILmanac — Extended Thinking & Effort](/docs/api/thinking-and-effort) — 이 글이 전제하는 입문 개요
- [AILmanac — Claude Sonnet 5: 필드 가이드](/docs/models/sonnet-5-field-guide) — 마이그레이션과 재보정 이야기
- [AILmanac — Prompt caching](/docs/api/prompt-caching) — 대화 도중 effort 변경을 그토록 비싸게 만드는 캐시 경제학


## 다음

- [코드 침식: 장기 코딩에서 더 높은 effort가 실제로 가져다주는 것](/docs/frontiers/code-erosion-slopcodebench) — 가정이 아니라 측정한 결과입니다. 통과한 체크포인트당 비용에서 medium 캠페인이 모두 xhigh 캠페인을 이겼고, xhigh의 Opus 5.5는 더 깔끔하지만 통과한 테스트는 더 적은 코드를 작성했습니다
- [어드바이저 도구: Sonnet이 일하고 Fable이 생각한다](/docs/api/advisor-tool)
