# 지원 중단 및 마이그레이션 워치

> Source: https://derob98.github.io/ailmanac/ko/docs/whats-new/deprecations · AILmanac (CC BY 4.0) · last verified 2026-11-30

종료된 모델, 이름이 바뀐 플래그, 호환성을 깨는 변경 사항과 마이그레이션 노트.

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/about-claude/model-deprecations">
지원 중단 일정과 마이그레이션 세부 사항은 Anthropic에서 제공하며 바뀔 수 있습니다. 마이그레이션하기 전에 항상 공식 문서에서 날짜와 대체 모델을 확인하세요.
</VerifyNote>

모델은 종료되고, 파라미터는 이름이 바뀌며, 동작은 달라집니다. 이 페이지는 업그레이드가 예상치 못한 문제를 일으키지 않도록 **호환성을 깨는 변경 사항**을 추적합니다. API 위에서 개발한다면 가끔 훑어보세요.

## 왜 중요한가

고정해 둔 모델 ID는 언젠가 **지원 중단(deprecated)**되고 그다음 **제거**됩니다. ID를 하드코딩한 코드는 깨집니다. 약간의 관리만 해도 새벽 2시의 불상사를 막을 수 있습니다.

## 생존 규칙

- **모델 ID는 설정에서 읽어 오세요.** 코드베이스 곳곳에 리터럴을 흩뿌리지 않으면 마이그레이션은 한 줄 수정이 됩니다.
- **공지를 확인하세요.** 지원 중단 날짜와 권장 대체 모델을 파악합니다.
- 모델을 바꿀 때는 **[평가](/docs/foundations/evals)를 다시 실행하세요.** "더 새롭고 더 좋은" 모델이라도 동작이 달라질 수 있습니다.
- **제거된 뒤가 아니라 기한 전에 테스트하세요.**

## 흔한 변경 유형

| 변경 | 예시 | 할 일 |
|---|---|---|
| 모델 종료 | 오래된 모델 ID가 더 이상 작동하지 않음 | 권장 후속 모델로 이동하고 재평가 |
| 파라미터 대체 | 추론/예산 조절 값이 `effort`로 대체됨 | 호출 업데이트. [Thinking과 Effort](/docs/api/thinking-and-effort) 참고 |
| 기본값 변경 | 새로운 기본 모델/동작 | 의도적으로 고정하고 프롬프트가 여전히 작동하는지 확인 |
| 엔드포인트/SDK 업데이트 | 새로운 SDK 메이저 버전 | 마이그레이션 가이드를 읽고 의도적으로 업그레이드 |

## 현재 주시할 사항

공식 일정은 [공식 모델 지원 중단 페이지](https://platform.claude.com/docs/en/about-claude/model-deprecations)에 있습니다. 마이그레이션하기 전에 그곳에서 날짜를 확인하세요. Anthropic은 공개 출시된 모델을 종료하기 최소 60일 전에 공지합니다.

### 지원 중단된 모델

공개 출시된 Claude 모델 두 개에 종료 날짜가 잡혀 있습니다(2026년 11월 30일 확인).

| 모델 ID | 지원 중단 | 종료 | Anthropic 권장 대체 모델 |
|---|---|---|---|
| `claude-sonnet-4-5-20250929` | 2026년 9월 30일 | **2026년 11월 30일** | `claude-sonnet-5-5` |
| `claude-opus-4-5-20251101` | 2026년 11월 23일 | **2027년 1월 22일** | `claude-opus-5-5` |

놓치기 쉬운 두 가지가 있습니다.

- **짧은 이름도 함께 사라집니다.** Anthropic의 공지에 따르면 각 종료에는 같은 모델의 날짜 없는 ID도 포함되므로, `claude-sonnet-4-5`와 `claude-opus-4-5`로 우회할 수 없습니다.
- **Sonnet 4.5의 날짜는 2026년 11월 30일 당일입니다.** 그날 이 페이지를 확인했을 때 상태 표에는 아직 *Deprecated*로 적혀 있었습니다. 레이블이 바뀌기를 기다리지 말고, 남아 있는 고정 ID는 이미 깨진 것으로 취급하세요. 이 날짜는 Anthropic이 운영하는 플랫폼에 적용되며, [파트너가 운영하는 플랫폼은 자체 일정을 정합니다](https://platform.claude.com/docs/en/about-claude/model-deprecations#overview).

두 이동 모두 단순한 ID 교체가 아닙니다. 대체 모델은 4.5 모델이 받아들이던 여러 가지를 거부합니다. 공식 가이드 [Opus 4.5 → Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide#migrating-from-claude-opus-45)와 [Sonnet 4.5 → Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#migrating-from-sonnet-45)를 따르세요.

초대 전용인 `claude-mythos-preview`도 지원 중단되었습니다(2026년 6월 9일 지원 중단, 종료 날짜는 추후 발표). 현재의 검증 필수 모델로 옮기세요. 2026년 11월 9일부터는 `claude-mythos-5-2`입니다. (`claude-mythos-5`와 `claude-mythos-5-1`은 둘 다 아직 Active이지만, 각각의 마이그레이션 가이드가 체인의 더 위쪽을 가리키므로 두 번 마이그레이션하는 것은 헛수고입니다.)

### 새로 대체된 모델: Fable 5.1과 Mythos 5.1

**2026년 11월 9일에 `claude-fable-5-2`와 `claude-mythos-5-2`가 출시**되었고, 두 공식 페이지는 이전 모델을 서로 다르게 설명합니다. [모델 개요](https://platform.claude.com/docs/en/models/overview)는 `claude-fable-5-1`을 **"Legacy models (still available)"**에 나열합니다. 반면 [상태 표](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status)에는 여전히 **Active**이며, 지원 중단 공지는 없고 종료 하한은 2027년 9월 1일 이후입니다. 두 해석 모두 Anthropic 자체의 용어와 일치합니다. *Legacy*는 "더 이상 업데이트를 받지 않으며 앞으로 지원 중단될 수 있음"을 뜻하고, *Deprecated*의 한 단계 앞입니다. 다만 두 페이지가 같은 말을 하지는 않으므로, 날짜가 중요할 때는 상태 표를 인용하세요.

이례적으로 기다려야 할 비용상의 이유가 없습니다. **Fable 5.2는 Fable 5.1보다 저렴합니다**(8/40달러 대 10/50달러). Claude 플래그십 포인트 릴리스에서 이런 경우는 처음입니다. 단순한 ID 교체도 아닙니다. Fable 5.1에서는 2026년 8월 31일 이후 생성된 계정에서만 오류가 나던 thinking 블록 접두사 검사가 이제 **모든 계정에서 400**을 반환합니다. 대화 기록을 편집하는 하네스는 오늘은 문제없이 돌아가다가 교체 직후 실패할 수 있습니다. 네 가지 호환성 변경과 마이그레이션 순서는 [Claude Fable 5.2: 마이그레이션 필드 가이드](/docs/models/fable-5-2-field-guide)를 참고하세요.

`claude-haiku-4-5-20251001`은 다음으로 지켜볼 ID이며, 종료 가능 최초 날짜를 **넘기고도** 여전히 **Active**로 남아 있는 유일한 모델입니다. 그 하한은 **2026년 10월 15일**이었고 이미 지났습니다. Haiku 4.5는 모델 개요에서도 **레거시 모델**로 분류되며, 직접 후속 모델은 `claude-haiku-5-5`(2026년 10월 7일 출시)입니다. 2026년 11월 30일 기준 공식 상태 표는 여전히 **Active**이고 지원 중단 공지는 없으므로 두 해석은 충돌하지 않습니다. Anthropic 수명주기 용어에서 "legacy"는 *더 이상 업데이트를 받지 않으며 앞으로 지원 중단될 수 있음*을 뜻하고, "deprecated"의 한 단계 앞입니다. "not sooner than" 날짜가 지났다는 것은 계획을 세우라는 신호이지 장애가 아닙니다. Anthropic은 최소 60일 전 공지를 약속하며, 그 기간은 하한 날짜가 지났을 때가 아니라 공지가 나간 시점부터 시작됩니다. 두 4.5 모델이 실제 사례입니다. Sonnet 4.5의 하한은 2026년 9월 29일이었고 공지는 9월 30일에 나갔으며 종료는 두 달 뒤였습니다. Opus 4.5의 공지는 하한인 11월 24일 *하루 전*인 11월 23일에 나갔고, 종료는 공지 60일 뒤입니다. 이 ID를 고정해 쓴다면 이제는 지켜보기보다 마이그레이션 일정을 잡을 때이며, 단순한 ID 교체도 아닙니다. 400을 반환하는 다섯 가지 변경과 200을 반환하는 여섯 가지 변경은 [Claude Haiku 5.5: 100K 가격 절벽](/docs/models/haiku-5-5-the-100k-price-cliff)을 참고하세요. 마이그레이션 전에 [공식 모델 상태 표](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status)와 대조해 확인하세요.

### 최근 종료된 모델

- `claude-opus-4-1-20250805`(Opus 4.1)는 **2026년 8월 5일에 종료**되었습니다. `claude-opus-4-8`(또는 곧바로 `claude-opus-5`)로 옮기세요.
- `claude-opus-4-20250514`(Opus 4)와 `claude-sonnet-4-20250514`(Sonnet 4)는 **2026년 6월 15일에 종료**되었습니다. Anthropic이 안내하는 대체 모델은 이제 각각 `claude-opus-4-8`과 `claude-sonnet-5-5`입니다. 공식 페이지의 대체 모델 열은 새 모델이 나올 때마다 갱신되므로, 몇 달 전에 적어 둔 대체 모델을 믿지 말고 다시 읽으세요.

종료된 ID로 호출하면 이제 API 오류가 반환됩니다. 코드가 여전히 이 ID 중 하나를 고정하고 있다면 가장 먼저 고쳐야 합니다.

### 파라미터 지원 중단

샘플링 파라미터 `temperature`, `top_p`, `top_k`는 사라지는 중이며, **어떤 API 버전을 보내느냐에 따라 이제 두 가지 규칙이 있습니다.**

- **`anthropic-version: 2023-06-01`인 경우**(2026년 10월 21일 이전에 출시된 모든 SDK 메이저 버전이 보내는 값): **Claude 4.7 세대 이후 모델**(Opus 4.7, Opus 4.8, Opus 5, Opus 5.5, Sonnet 5, Sonnet 5.5, Haiku 5.5, Fable 5, Fable 5.1, Fable 5.2, Mythos 5, Mythos 5.1, Mythos 5.2) **및 Claude Mythos Preview**에서는 이 중 하나를 **기본값이 아닌** 값으로 설정하면 **400 오류**가 반환됩니다. 기본값은 허용되며, 더 오래된 모델은 여전히 기본값이 아닌 값을 받아들입니다. 이름이 아니라 버전 번호를 보세요. **Haiku 5.5는** 기본값이 아닌 샘플링 값을 거부하지만, 더 오래된 **Haiku 4.5는 여전히 받아들이고**, Opus 4.6과 Sonnet 4.6도 마찬가지입니다.
- **`anthropic-version: 2026-10-21`인 경우**: 세 파라미터는 **제거**되었습니다. 하나라도 보내면 파라미터의 기본값이더라도 **모든 모델에서 400**이 반환됩니다. 최신 SDK 메이저 버전과 `ant` CLI는 요청 타입과 플래그에서 이들을 삭제했습니다.

어느 쪽이든 해결책은 같습니다. 셋 모두 생략하고, 대신 [프롬프팅](/docs/prompting/prompting-claude)과 [Thinking과 Effort](/docs/api/thinking-and-effort)로 동작을 조정하세요. 대체 수단이 없는 유일한 경우는, 아직 이를 따르는 오래된 모델에서 *의도적으로 낮춘* temperature입니다. Anthropic이 문서화한 선택지는 파라미터 전송을 중단하거나 해당 요청을 `2023-06-01`에 그대로 두는 것입니다. 어떤 버전을 쓰고 있는지, 그에 따라 달라지는 다른 점이 무엇인지에 대한 전체 설명은 [API Version 2026-10-21](/docs/api/api-version-2026-10-21)을 참고하세요.

모델 ID는 항상 [현재 모델 및 가격](/docs/whats-new/models-and-pricing) 표와 대조해 확인하세요. 더 오래된 ID를 쓰고 있다면 마이그레이션을 계획하세요.

## 다음으로

- [오류, 속도 제한, 안정성](/docs/api/errors-and-rate-limits)
- [현재 모델 및 가격](/docs/whats-new/models-and-pricing)
- [AI 품질 평가(Evals)](/docs/foundations/evals)
