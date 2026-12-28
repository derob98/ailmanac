# ChatGPT에서 Claude로 갈아타기

> Source: https://derob98.github.io/ailmanac/ko/docs/models/claude-for-chatgpt-users · AILmanac (CC BY 4.0) · last verified 2026-12-23

처음부터 다시 시작하지 않고 ChatGPT에서 Claude로 옮기는 방법: 넘어가는 것(메모리, 지침, Projects, Custom GPTs, 채팅 기록), 직접 다시 만들어야 하는 것, 공식 메모리 가져오기 흐름, 1시간 이전 계획.

<LevelBadge level="beginner" />

ChatGPT를 1년 넘게 써 왔다면, 그것은 당신의 직무와 말투, 계속 돌아오는 프로젝트를 알고 있습니다. 갈아타면 그 모든 것을 잃을 것 같지만, 대부분은 잃지 않습니다. **일부**는 공식 가져오기로 넘어가고, 일부는 10분 정도면 다시 만들 수 있으며, 한 가지(전체 채팅 기록)는 전혀 넘어가지 않습니다. 무엇이 어느 쪽인지 아는 것이 이전의 전부입니다.

<Callout type="objectives" items={[
  "ChatGPT 자산 중 자동으로 넘어가는 것, 다시 만드는 것, 남겨 두는 것을 구분한다",
  "Claude의 공식 메모리 가져오기를 실행하고 실제로 무엇이 유지됐는지 확인한다",
  "맞춤 지침, Projects, Custom GPTs를 Claude의 대응 기능으로 바꾼다",
  "무엇이든 해지하기 전에 ChatGPT 전체 기록을 백업한다",
]} />

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
Anthropic 고객센터에 따르면 메모리 가져오기는 웹과 Claude Desktop의 Free, Pro, Max, Ultra, Team, Enterprise 요금제에서 지원되며, 기존 메모리 방식을 아직 쓰는 Enterprise 조직은 제외됩니다. Anthropic은 이 가져오기를 **실험적**이라고 표시하며, Claude는 "may not always successfully incorporate imported memories"(가져온 메모리를 항상 성공적으로 반영하지는 못할 수 있음)라고 합니다. 메뉴 이름은 새 설정 레이아웃(**Settings → Your Claude**)과 이전 레이아웃(**Settings → Memory**)에서 다릅니다. 요금제와 메뉴는 바뀌므로 의존하기 전에 링크된 페이지를 확인하세요.
</VerifyNote>

## 이전 지도

ChatGPT의 모든 자산은 세 가지 중 하나에 속합니다.

| ChatGPT에 있는 것 | Claude에서의 위치 | 옮기는 방법 |
| --- | --- | --- |
| **메모리**(ChatGPT가 당신에 대해 배운 것) | Claude의 [메모리](/docs/claude-app/memory) | **공식 가져오기**: ChatGPT에서 내보내기 프롬프트 실행, Claude에 붙여넣기 |
| **맞춤 지침** | Settings → Your Claude의 **Instructions**([맞춤 지침](/docs/claude-app/custom-instructions)) | **복사·붙여넣기**: 약 2분 |
| **Projects**(파일 + 지침) | Claude [Projects](/docs/claude-app/projects)(지식 + 프로젝트 지침) | **다시 만들기**: 파일을 다시 업로드하고 지침을 붙여넣기 |
| **Custom GPTs** | Claude **Project**(참고 파일이 있는 페르소나용) 또는 **Skill**(반복 가능한 절차용) | **다시 만들기**: GPT의 지침을 붙여넣고 지식 파일을 다시 업로드 |
| **GPT Actions**(외부 API 호출) | [커넥터](/docs/claude-app/connectors)(MCP) | **다시 만들기**: 같은 서비스용 커넥터를 찾거나 설정 |
| **Canvas** | [Artifacts](/docs/claude-app/artifacts) | 옮길 것 없음: 같은 개념 |
| **전체 채팅 기록** | 가져오지 않음 | **남겨 둠**: 백업으로 내보내 보관 |

따라서 가져오기는 첫 번째 행만 다룹니다. 나머지는 모두 직접 해야 하지만, 대부분 복사·붙여넣기입니다.

```mermaid
flowchart LR
  A[ChatGPT] --> B[Memory]
  A --> C[Custom instructions]
  A --> D[Projects and Custom GPTs]
  A --> E[Chat history]
  B -->|official import| F[Claude memory]
  C -->|copy-paste| G[Instructions in Settings]
  D -->|rebuild| H[Claude Projects or Skills]
  E -->|data export| I[Local backup only]
```

## 0단계: 무엇이든 건드리기 전에 ChatGPT를 백업하세요

볼 일이 없을 것 같아도 먼저 하세요. 예전 채팅은 어떤 가져오기로도 넘어가지 않는 유일한 자산이며, 계정을 삭제하면 되찾을 수 없습니다.

<Steps items={[
  {title: "내보내기 요청", body: "웹에서: 프로필 메뉴 → Settings → Data controls → Export data 아래에서 Export를 선택한 뒤 Confirm export를 선택합니다. iOS와 Android 앱도 Data controls에 같은 옵션이 있습니다."},
  {title: "이메일 기다리기(며칠 걸릴 수 있음)", body: "OpenAI에 따르면 내보내기는 도착까지 최대 7일이 걸릴 수 있고, 다운로드 링크는 받은 지 24시간 후에 만료됩니다. 도착하는 즉시 같은 계정에 로그인한 상태로 다운로드하세요."},
  {title: "ZIP이 열리는지 확인", body: "대화는 ZIP 안에 JSON으로 저장되며, 큰 내보내기는 여러 개의 번호가 매겨진 파일로 나뉩니다. ZIP이 풀리지 않으면 OpenAI는 Privacy Portal을 통해 데이터를 요청하라고 안내합니다."},
  {title: "비공개로 보관", body: "내보내기에는 ChatGPT에 입력한 모든 것이 들어 있습니다. 공유 폴더가 아니라 비밀번호 파일처럼 보관하세요."},
]} />

<VerifyNote lastVerified="2026-12-23" source="https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data">
OpenAI 고객센터: 셀프서비스 내보내기는 ChatGPT Free, Go, Plus, Pro와 해당되는 Edu 워크스페이스에서 가능하지만, ChatGPT Business, Enterprise, ChatGPT for Healthcare 워크스페이스에서는 **불가능**하며 워크스페이스 소유자에게 요청해야 합니다. 내보내기로는 이미 삭제한 채팅을 복원할 수 없습니다.
</VerifyNote>

:::tip[기록은 Claude에서도 쓸모가 있습니다. 다만 선별해서]
Claude에는 "내 채팅 전부 가져오기" 버튼이 없습니다. 하지만 예전 대화 몇 개는 큰 가치가 있습니다. 가격을 정리한 긴 스레드나 편집 규칙이 담긴 스레드 같은 것들입니다. 그것들을 텍스트 파일로 복사해 해당 Claude Project의 지식에 추가하세요. 내보내기 전체를 올리지는 마세요. 오래된 채팅 더미는 Claude에게 잡음만 많고 신호는 거의 주지 않습니다.
:::

## 1단계: 메모리 가져오기(5분)

Claude에는 이를 위한 내장 흐름이 있습니다. 내보내기 프롬프트를 직접 쓸 필요가 없습니다. Claude가 제공하는 프롬프트는 다른 어시스턴트에게 당신에 대해 저장한 모든 것을 하나의 코드 블록으로 나열하라고 요청합니다.

<Steps items={[
  {title: "Claude에서 가져오기 흐름 열기", body: "Settings → Your Claude(이전 레이아웃에서는 Settings → Memory) → Import. Anthropic이 권장하는 내보내기 프롬프트와 텍스트 상자가 표시됩니다."},
  {title: "그 프롬프트를 ChatGPT에서 실행", body: "새 ChatGPT 채팅에 붙여넣습니다. 복사하기 전에 출력을 읽어 보세요. 예전 직장이나 집 주소처럼 민감하거나 오래된 내용을 지울 기회입니다."},
  {title: "결과를 Claude에 붙여넣기", body: "텍스트 상자에 붙여넣고 Add to memory를 선택합니다. Claude가 핵심 정보를 추출해 메모리 패널에서 검토할 수 있는 개별 메모리 항목으로 저장합니다."},
  {title: "실제로 무엇이 유지됐는지 확인", body: "See what Claude learned about you를 선택하거나 새 채팅에서 \"I updated my memory. What did you learn about me?\"라고 물어보세요. 답변을 붙여넣은 내용과 비교합니다."},
]} />

확인에서 기대할 수 있는 것:

- **업무 관련 세부 정보는 남고, 개인적인 잡다한 정보는 안 남을 수 있습니다.** Anthropic에 따르면 Claude의 메모리는 업무 관련 주제에 초점을 맞추므로, 업무와 무관한 개인 정보는 버릴 수 있습니다. 설계된 동작이며 버그가 아닙니다.
- **중요한 것이 빠졌나요?** 직접 추가하세요. Settings → Your Claude에서 Claude의 메모리 옆의 Open을 선택하고 "Tell Claude what to change" 상자를 사용하거나, 채팅에서 Claude에게 그냥 부탁하면 됩니다.
- **가져오기가 놓치는 것도 있습니다.** 이 기능은 실험적으로 표시되어 있습니다. ChatGPT에서 했던 중요한 교정(예: "재무 요약에서는 숫자를 절대 반올림하지 말 것")은 메모리가 옮겨 주리라 믿지 마세요. 모든 채팅에 적용되는 지침(2단계)에 넣으세요.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
같은 도움말 문서는 반대 방향도 다룹니다. Claude에게 자신에 대한 메모리를 그대로 적어 달라고 요청하거나, 웹과 Claude Desktop에서 Settings → Your Claude → Export memory에서 Markdown 파일의 .zip으로 다운로드할 수 있습니다. Team과 Enterprise 요금제에서는 조직이 구성원의 자기 데이터 내보내기를 허용할 때만 이 옵션이 나타납니다. 즉 묶여 있지 않습니다. 이전은 양방향으로 가능합니다.
</VerifyNote>

## 2단계: 맞춤 지침 옮기기(2분)

ChatGPT의 맞춤 지침은 Claude의 계정 전체 **Instructions**에 대응합니다. Settings → Your Claude → Instructions(이전 레이아웃에서는 "Instructions for Claude")입니다. Anthropic에 따르면 여기에 넣은 내용은 Claude와의 모든 대화에 적용됩니다.

무작정 붙여넣지 마세요. ChatGPT용으로 쓴 지침에는 더는 필요 없을 수 있는 ChatGPT 특유의 버릇에 대한 우회책이 자주 들어 있고, 불필요한 규칙 하나하나가 다른 규칙을 따르기 어렵게 만듭니다. 먼저 Claude에게 정리를 맡기세요.

<PromptCard title="Clean up ChatGPT custom instructions for Claude">{`Below are the custom instructions I used in ChatGPT. I'm moving them into
Claude's account-wide Instructions.

1. Keep everything about who I am, what I work on, and how I want answers
   formatted.
2. Flag any rule that looks like a workaround for one specific assistant's
   quirks, and ask me whether I still want it.
3. Merge duplicates and resolve contradictions (ask me if unsure).
4. Return the final version as plain text, under 200 words.

<chatgpt_instructions>
[paste your ChatGPT custom instructions here]
</chatgpt_instructions>`}</PromptCard>

`<chatgpt_instructions>` 태그에는 마법이 없습니다. 붙여넣은 텍스트가 어디서 시작하고 끝나는지 분명히 표시할 뿐이며, Claude에서 잘 통하는 습관입니다([XML 태그](/docs/prompting/xml-tags)).

## 3단계: Projects와 Custom GPTs 다시 만들기(각 10분)

### ChatGPT Project → Claude Project

이 둘은 거의 같습니다. 자체 파일, 지침, 채팅을 가진 작업 공간입니다. Claude Project를 만들고, 같은 파일을 그 지식에 업로드하고, Project의 지침을 **Set project instructions**에 붙여넣으세요. 알아 둘 차이가 하나 있습니다. Anthropic은 Claude Project에서 컨텍스트가 프로젝트 지식에 있지 않는 한 **채팅 간에 공유되지 않는다**고 밝힙니다. 따라서 한 채팅이 알아낸 것 중 다음 채팅에 필요한 것은 지식 파일에 넣어야 합니다.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/9517075-what-are-projects">
Projects는 Free를 포함한 모든 요금제에서 쓸 수 있으며, Free에서는 최대 5개를 만들 수 있습니다. 재설계된 버전(하나의 대화가 작업을 병렬 클라우드 스레드로 나누는 방식)은 Pro, Max, Ultra에서 베타로 순차 제공되고 있으며, Team과 Enterprise에서는 소유자가 켜기 여부를 관리합니다. 이 페이지의 단계는 기존 Projects를 설명합니다. 두 버전 모두는 [Projects](/docs/claude-app/projects)를 참고하세요.
</VerifyNote>

### Custom GPT → Project 또는 Skill

Custom GPT는 지침, 지식 파일, 때로는 Actions의 세 가지를 묶은 것입니다. Claude에서는 그 GPT가 *무엇을 위한 것이었는지*에 따라 나뉩니다.

- **참고 자료가 있는 페르소나**("우리 스타일 가이드를 아는 브랜드 보이스 편집자") → **Project**. GPT의 지침은 프로젝트 지침이 되고, 지식 파일은 프로젝트 지식이 됩니다.
- **반복 가능한 절차**("회의 메모를 우리 표준 요약 형식으로 바꾸기") → **Skill**. Anthropic은 스킬을 작업과 관련될 때 Claude가 불러오는 지침, 스크립트, 리소스의 폴더라고 설명합니다. 스킬을 위해 특별한 채팅을 열 필요가 없으며, Claude가 자동으로 사용합니다. [Skills와 플러그인](/docs/power-user/skills-and-plugins)을 참고하세요.
- **외부 API를 호출하는 Actions** → [커넥터](/docs/claude-app/connectors). 자동 변환은 없습니다. 같은 서비스용 커넥터가 있으면 사용하세요. 없으면 개발자의 작업입니다([MCP](/docs/api/mcp)).

GPT를 직접 만들었다면 지침은 GPT 편집기의 Configure 탭에 있습니다. 구독을 해지하기 전에 복사해 두세요. (OpenAI는 어차피 Custom GPTs를 플러그인으로 대체하며 종료하는 중입니다. [Claude 사용자를 위한 ChatGPT](/docs/models/chatgpt-for-claude-users) 참고.)

<PromptCard title="Convert a Custom GPT's instructions into Claude project instructions">{`Here are the instructions from a Custom GPT I built in ChatGPT. Rewrite them
as Claude project instructions:

- Keep the role, the audience, the output format and every hard rule.
- Remove references to GPT-specific features (Actions, the GPT store,
  "conversation starters").
- If the instructions assume files I uploaded, list which files I should
  add to the project knowledge.
- If this is really a repeatable step-by-step procedure rather than a
  persona, tell me it would work better as a Skill, and why.

<gpt_instructions>
[paste the GPT's instructions here]
</gpt_instructions>`}</PromptCard>

## 4단계: 달라지는 습관

프롬프트 실력은 대부분 그대로 통합니다. 명확한 컨텍스트, 예시, 명시한 출력 형식은 어떤 모델에서나 통합니다. 자세한 내용은 [이식 가이드](/docs/models/porting-prompts-across-models)에 있습니다. 첫 주에는 몇 가지가 다르게 느껴질 것입니다.

- **이름이 아니라 작업으로 모델을 고르세요.** Claude 앱에는 자체 모델 선택기가 있고 라인업은 바뀝니다. "ChatGPT에서 쓰던 모델"을 Claude 이름에 대응시키지 말고, [어떤 Claude를 써야 할까?](/docs/start-here/which-claude)와 [모델과 가격](/docs/whats-new/models-and-pricing)을 확인하세요.
- **문서 전체를 주세요.** ChatGPT용으로 긴 파일을 잘라서 넣었다면, 먼저 전체를 붙여넣거나 업로드해 보세요. 구조화 방법은 [긴 컨텍스트](/docs/prompting/long-context)를 참고하세요.
- **아티팩트를 요청하세요.** Canvas를 열었을 상황에서는 Claude에게 문서, 페이지, 작은 앱을 요청하면 반복해서 다듬을 수 있는 [아티팩트](/docs/claude-app/artifacts)로 열립니다.
- **사용량 한도는 다르게 작동합니다.** Claude 요금제는 사용량을 자체 방식으로 계산하므로, ChatGPT를 많이 쓰던 루틴이 다른 지점에서 한도에 닿을 수 있습니다. [요금제와 결제](/docs/claude-app/plans-and-billing)를 참고하세요.

## 1시간 이전 체크리스트

<Steps items={[
  {title: "0분: ChatGPT 데이터 내보내기 요청", body: "도착까지 며칠 걸릴 수 있으니 가장 먼저 시작하고 계속 작업하세요."},
  {title: "5분: 메모리 가져오기", body: "Settings → Your Claude → Import에서 ChatGPT에 프롬프트를 실행하고, 검토 후 민감한 부분을 가린 뒤 붙여넣고, Claude에게 무엇을 배웠는지 물어보세요."},
  {title: "15분: 맞춤 지침 옮기기", body: "위의 프롬프트로 정리해서 Instructions에 붙여넣으세요."},
  {title: "20분: 가장 많이 쓰는 Projects나 GPT 두세 개 다시 만들기", body: "전부는 아닙니다. 지난주에 연 것들을 다시 만드세요. 나머지는 정말 아쉬울 때까지 기다려도 됩니다."},
  {title: "1주차: 둘을 나란히 사용", body: "ChatGPT를 일주일 유지하세요. ChatGPT는 맞혔는데 Claude가 틀릴 때마다 빠진 지침, 파일, 메모리를 찾아 추가하세요."},
  {title: "내보내기가 도착하면: 24시간 안에 다운로드", body: "열리는지 확인하고 비공개로 보관하세요. 그런 다음에야 ChatGPT 쪽에서 해지하거나 삭제하세요."},
]} />

<Quiz questions={[
  {q: "Claude의 공식 가져오기 흐름이 ChatGPT에서 가져오는 자산은 무엇인가요?", options: ["전체 채팅 기록", "메모리: 어시스턴트가 당신에 대해 배운 것", "Custom GPTs", "Projects와 그 파일"], answer: 1, explain: "내장 가져오기는 메모리만 다룹니다. 지침, Projects, Custom GPTs는 복사·붙여넣기로 다시 만들고, 채팅 기록은 ChatGPT 데이터 내보내기에 남습니다."},
  {q: "메모리를 가져왔는데 Claude가 빈티지 자전거 복원이라는 취미를 언급하지 않습니다. 가능성이 높은 이유는 무엇인가요?", options: ["가져오기가 실패해서 다시 해야 한다", "Claude의 메모리는 업무 관련 주제에 초점을 맞추므로 관련 없는 개인 정보는 유지하지 않을 수 있다", "무료 요금제는 메모리를 가져올 수 없다", "메모리는 30일 후에야 업데이트된다"], answer: 1, explain: "Anthropic에 따르면 Claude의 메모리는 업무 주제에 초점을 맞추도록 설계되어 있어, 업무와 무관한 가져온 개인 정보는 유지하지 않을 수 있습니다. 중요하다면 직접 추가하세요."},
  {q: "한 Custom GPT가 회의 메모를 팀의 표준 요약 형식으로 바꿉니다. Claude에서 가장 알맞은 대응물은 무엇인가요?", options: ["메모리 항목", "Skill, 반복 가능한 절차이기 때문", "스타일", "커넥터"], answer: 1, explain: "반복 가능한 단계별 절차는 Skill에 맞으며, Claude는 작업이 필요로 할 때 이를 불러옵니다. 참고 파일이 있는 페르소나는 Project가 더 잘 맞습니다."},
]} />

<Callout type="takeaways" items={[
  "ChatGPT 데이터 내보내기부터 시작하세요. 채팅 기록의 유일한 사본이고, 도착까지 며칠이 걸릴 수 있으며, 링크는 24시간 후 만료됩니다.",
  "메모리는 공식 가져오기로 옮겨집니다. 붙여넣기 전에 내보낸 내용을 검토하고 민감한 부분을 가린 뒤, Claude에게 무엇을 배웠는지 물어보세요.",
  "맞춤 지침, Projects, Custom GPTs는 복사·붙여넣기와 정리용 프롬프트로 옮깁니다. 실제로 쓰는 것만 다시 만드세요.",
  "항상 적용되어야 하는 내용은 실험적인 가져온 메모리가 아니라 Instructions나 프로젝트 지침에 넣으세요.",
]} />

## 출처

- [Import and export your memory from Claude — Claude Help Center](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude): 요금제, 가져오기 단계, 업무 중심이라는 단서, 메모리 내보내기.
- [Use Claude's personalization features — Claude Help Center](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features): 계정 전체 Instructions와 프로젝트 지침, 스킬의 차이.
- [What are projects? — Claude Help Center](https://support.claude.com/en/articles/9517075-what-are-projects): 모든 요금제의 Projects, 프로젝트 지식, 베타 재설계.
- [What are skills? — Claude Help Center](https://support.claude.com/en/articles/12512176-what-are-skills): 스킬이 무엇이며 Claude가 어떻게 불러오는지.
- [Exporting your ChatGPT history and data — OpenAI Help Center](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data): 내보내기 단계, 7일과 24시간의 시점, 내보내기가 가능한 요금제.

## 다음

- **이전을 정착시키기** → [맞춤 지침](/docs/claude-app/custom-instructions) · [Projects](/docs/claude-app/projects) · [채팅 간 메모리](/docs/claude-app/memory)
- **프롬프트도 함께 가져가기** → [모델 간 프롬프트 이식](/docs/models/porting-prompts-across-models)
- **아직 둘 다 쓰나요?** → [Claude 사용자를 위한 ChatGPT](/docs/models/chatgpt-for-claude-users), 같은 지도를 반대 방향에서 읽은 글
