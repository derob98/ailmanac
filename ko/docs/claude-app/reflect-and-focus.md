# Reflect와 Focus

> Source: https://derob98.github.io/ailmanac/ko/docs/claude-app/reflect-and-focus · AILmanac (CC BY 4.0) · last verified 2026-12-20

Claude의 월간 리캡, 휴식 알림, 조용한 시간 — 무엇을 보여 주는지, 메모리에 어떻게 의존하는지, 알아 둘 만한 개인정보 보호 트레이드오프.

<LevelBadge level="beginner" />

<VerifyNote lastVerified="2026-12-20" source="https://support.claude.com/en/articles/15672559-see-your-monthly-recap">
월간 리캡은 정식 출시되었지만, 휴식 알림과 조용한 시간은 아직 베타이며 설정 화면의 구성도 바뀌는 중입니다. 정확한 경로, 요금제별 제공 여부, 리캡에 표시되는 내용은 바뀔 수 있으니 현재 동작은 설정과 고객센터에서 확인하세요.
</VerifyNote>

<Callout type="objectives" items={["Claude Reflect가 월간 리캡에서 보여 주는 것과 보여 주지 않는 것을 이해한다", "왜 메모리가 켜져 있어야 하는지 파악한다", "Settings → Wellbeing에서 휴식 알림과 조용한 시간을 설정한다", "켜기 전에 실제 개인정보 보호 트레이드오프를 따져 본다", "사용 인사이트에 휘둘리지 않고 읽는 법을 안다"]} />

**2026년 7월 9일**, Claude는 조용히 개인적인 두 가지 기능을 베타로 추가했습니다. **Reflect**(Claude 사용 방식에 대한 월간 리캡)와 **휴식 알림 및 조용한 시간**입니다. 리캡은 **2026년 11월 24일**에 정식 출시되었으며, 이때 iPhone과 Android 앱에서도 쓸 수 있게 되었습니다. 규모는 작지만 **메모리** 위에 얹혀 있고 Claude가 사용 내역을 얼마나 분석하는지에 영향을 주므로 이해해 둘 만합니다.

## Reflect가 보여 주는 것

Reflect는 **Settings → Wellbeing → Reflect**("View" 선택)에 있고, 이전 설정 레이아웃에서는 **Settings → Reflect**입니다. 한 달에 한 번 다음을 보여 줍니다.

- **시간을 쓴 주제**,
- **가장 활발했던 요일과 피크 시간**,
- Claude와 **일하는 방식에 대한 관찰**.

**Free, Pro, Max, Ultra** 요금제에서 사용할 수 있으며(Team과 Enterprise는 제외), **웹, Claude Desktop, iOS 및 Android 앱**에서 쓸 수 있습니다. 단계적으로 배포되고 있어 아직 모든 계정에 보이는 것은 아닙니다.

모든 활동이 집계되는 것은 아닙니다. 로컬 Claude Code 세션처럼 내 컴퓨터에서만 실행되는 작업은 포함되지 않고, 시크릿 채팅이나 건강 연동을 사용한 대화도 포함되지 않습니다.

<Callout type="warning">
Reflect는 **[메모리](/docs/claude-app/memory)가 활성화되어 있어야 합니다.** 이것이 핵심 의존성입니다. 리캡은 Claude가 대화에 대해 보유한 내용으로 생성됩니다. 메모리가 없으면 리캡도 없고, 리캡을 위해 메모리를 켜면 Claude가 채팅 사이에 나에 관한 사실도 함께 들고 다니게 됩니다. 메모리 트레이드오프를 먼저 결정하세요. 리캡은 그 다음 단계입니다.
</Callout>

## 휴식 알림과 조용한 시간

별도로 **Settings → Wellbeing**(이전 레이아웃에서는 **Settings → Time and focus**)에서 자신의 작업 패턴을 관리하기 위한 **선택형 휴식 알림**과 **조용한 시간**을 설정할 수 있습니다. **Free, Pro, Max, Ultra에서 베타**입니다. 웹이나 Claude Desktop에서 설정하며 웹, 데스크톱, 모바일 전체에 적용됩니다.

- **휴식 알림**은 정해 둔 하루 사용 시간에 도달하면 알려 줍니다. 중지, 다시 알림, 닫기를 할 수 있습니다.
- **조용한 시간**은 선택한 요일과 시작·종료 시각을 다룹니다. 그 시간대에 Claude를 열면 그 시간을 따로 잡아 두었다는 알림이 나타나며, "Continue"를 선택할 수 있습니다.

둘 다 강제 잠금이 아니며, 요금제의 사용량 한도와도 별개입니다. 리캡을 꺼도 이 설정은 지워지지 않습니다.

<Steps items={[{title: "메모리 켜기(Reflect를 쓰려면)", body: "Reflect는 메모리에서 생성되므로 먼저 켜세요. 아니면 Reflect는 건너뛰고 휴식 알림과 조용한 시간만 써도 됩니다."}, {title: "Settings → Wellbeing → Reflect 열기", body: "웹, Claude Desktop, 모바일 앱에서 월간 리캡을 엽니다(이전 레이아웃에서는 Settings → Reflect)."}, {title: "첫 리캡을 비판적으로 읽기", body: "주제, 피크 시간, '관찰'은 성적표가 아니라 거울로 대하세요."}, {title: "휴식 알림과 조용한 시간 설정", body: "Settings → Wellbeing에서 실제로 일하고 싶은 방식에 맞게 휴식 알림과 조용한 시간을 추가하세요."}]} />

## 짚고 넘어갈 트레이드오프

사용 인사이트 기능은 유용하지만, 설계상 **참여를 유도하는 형태**이기도 합니다. "가장 활발했던 요일"을 기려 주는 리캡은 거울이지만 다시 돌아오라는 자극이 될 수도 있습니다. Reflect 출시를 다룬 보도는 이를 AI 사용을 *은근히* 부추기는 것으로 규정했습니다. 피할 이유는 아니고, 의식적으로 읽어야 할 이유입니다.

<Callout type="tip">
Reflect를 건강하게 쓰는 법: *주제*를 훑어 주의가 실제로 어디로 갔는지 알아차리고, 연속 기록과 피크 중심의 표현은 무시하며, 언제 자리를 뜰지는 리캡이 아니라 조용한 시간이 정하게 하세요. 가치는 인사이트에 있고, 게임화는 선택 사항입니다.
</Callout>

## 다른 메모리 관련 기능과의 관계

Claude가 "메모리와 가까운" 것으로 부르는 서로 다른 기능을 혼동하지 마세요.

| 기능 | 하는 일 | 메모리가 켜져 있어야 하나? |
|---|---|---|
| [메모리](/docs/claude-app/memory) | 채팅 사이에 나에 관한 사실을 이어 줌 | —(메모리 그 자체) |
| **Reflect** | 주제, 피크 시간, 작업 관찰의 월간 리캡 | **예** |
| **휴식 알림과 조용한 시간** | Settings → Wellbeing에서 설정하는 선택형 알림 | 아니요 |
| [프로젝트](/docs/claude-app/projects) | 한 묶음의 작업을 위한 범위 한정 컨텍스트 | 아니요 |

<Quiz title="스스로 점검하기" questions={[{q: "Claude Reflect는 왜 메모리가 활성화되어 있어야 하나요?", options: ["메모리가 앱을 더 빠르게 만들어서", "리캡이 Claude가 대화에 대해 보유한 내용으로 생성되어서", "임의로 둔 제한이라서"], answer: 1, explain: "Reflect는 주제, 피크 시간, 작업 패턴을 요약하는데 모두 메모리에서 나옵니다. 메모리가 꺼져 있으면 분석할 것이 없습니다."}, {q: "메모리가 켜져 있는지에 의존하지 않는 기능은?", options: ["Reflect의 월간 리캡", "휴식 알림과 조용한 시간", "둘 다 메모리에 의존한다"], answer: 1, explain: "휴식 알림과 조용한 시간은 단순한 선택형 알림이며, 메모리에서 생성되는 것은 Reflect의 리캡뿐입니다."}, {q: "Reflect 리캡을 차분하게 읽는 방법은?", options: ["'가장 활발했던 요일'을 넘어서야 할 목표로 삼는다", "주제를 내 주의의 거울로 쓰고 연속 기록식 표현은 무시한다", "모든 인사이트를 끈다"], answer: 1, explain: "주제별 내역은 실제로 유익하지만, 피크와 연속 기록 중심의 표현은 참여를 유도하는 형태입니다. 인사이트는 취하고 게임화는 건너뛰세요."}]} />

<Callout type="takeaways" items={["Reflect(Settings → Wellbeing → Reflect)는 주제, 가장 활발했던 요일, 피크 시간, 작업 관찰의 월간 리캡을 제공한다 — Free, Pro, Max, Ultra의 웹, Desktop, 모바일에서 정식 출시.", "리캡은 Claude가 나에 대해 보유한 내용으로 만들어지므로 메모리가 활성화되어야 한다.", "휴식 알림과 조용한 시간(아직 베타)은 별개이며 메모리가 필요 없다.", "사용 리캡은 설계상 참여를 유도한다 — 주제는 거울로 읽고, 휴식은 연속 기록이 아니라 조용한 시간이 정하게 하자."]} />

## 출처 및 더 읽을거리

- [See your monthly recap — Claude Help Center](https://support.claude.com/en/articles/15672559-see-your-monthly-recap) — 리캡의 위치, 요금제별 제공 여부, 표시 내용.
- [Set break reminders and quiet hours — Claude Help Center](https://support.claude.com/en/articles/15672868-set-break-reminders-and-quiet-hours) — Wellbeing 설정 단계별 안내.
- [Monthly recap is now available on mobile — Claude changelog](https://claude.com/changelog/monthly-recap-comes-to-phones) — 2026년 11월 24일 정식 출시 항목.
- [See a monthly recap of how you use Claude — Claude changelog](https://claude.com/changelog/monthly-recap-and-break-reminders) — 2026년 7월 9일 베타 출시.
- [Anthropic's new Claude feature is quietly selling you on AI — TechCrunch](https://techcrunch.com/2026/07/09/anthropics-new-claude-feature-is-quietly-selling-you-on-ai/) — Reflect의 참여 유도 측면을 짚은 보도.
- AILmanac 관련 페이지: [Memory Across Chats](/docs/claude-app/memory), [Projects](/docs/claude-app/projects), [Privacy](/docs/foundations/privacy).


## 다음

- [Artifacts: Live, Runnable Outputs](/docs/claude-app/artifacts)
