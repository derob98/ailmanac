# Claude Code 문제 해결

> Source: https://derob98.github.io/ailmanac/ko/docs/claude-code/troubleshooting · AILmanac (CC BY 4.0) · last verified 2026-12-21

멈춤, 높은 메모리 사용, 작동하지 않는 검색, 컴팩션 스래싱, 깨진 터미널 글자까지 증상별 해결법.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={["증상 표를 사용해 Claude Code의 어떤 문제든 한 단계로 해결책에 연결하기", "직접 디버깅하기 전에 설정 문제 대부분을 해결해 주는 진단 명령 두 가지 실행하기", "플러그인, MCP 서버, 훅 중 무엇이 진짜 원인인지 분리하기", "대표적인 런타임 장애 네 가지(높은 메모리, 멈춤, 컴팩션 스래싱, 아무것도 못 찾는 검색) 해결하기", "버그를 제보하기 전에 올바른 증거 수집하기"]} />

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
이 페이지의 명령, 플래그, 환경 변수는 Claude Code 공식 문제 해결 문서와 대조해 확인했습니다. 진단 기능은 릴리스마다 바뀝니다. 정확한 플래그에 의존하기 전에 공식 문서에서 확인하세요.
</VerifyNote>

## 핵심 아이디어

Claude Code 문제는 거의 모두 두 종류 중 하나이며, 해결법은 완전히 다릅니다.

- **설정이 잘못됨** — 플러그인, MCP 서버, 훅, 설정 파일, 누락된 바이너리. 해결책은 *구성*입니다.
- **세션에 부하가 걸림** — 컨텍스트 윈도우가 가득 찼거나, 거대한 파일이 메모리를 터뜨렸거나, 터미널이 렌더링하지 못함. 해결책은 *관리*입니다.

어느 쪽인지 추측하다가 오후 한나절을 날리게 됩니다. 아래 표는 추측을 건너뛰게 해 줍니다.

:::tip[다른 종류의 "이상함"인가요?]
이 페이지는 **도구**가 오작동하는 경우(시작되지 않음, 멈춤, 검색이 아무것도 못 찾음)를 다룹니다. **모델**이 오작동하는 경우(사실을 지어냄, 지시를 잊음, 합리적인 요청을 거절함)는 다른 페이지입니다: [Claude는 왜 그렇게 했을까?](/docs/contribute/troubleshooting)
:::

## 여기서 시작: 증상 → 이동할 곳

증상을 찾으세요. 나머지 페이지는 읽지 않아도 됩니다.

| 증상 | 이동할 곳 |
|---|---|
| `command not found`, 설치 실패, `EACCES`, PATH 또는 TLS 오류 | [공식: 설치 및 로그인](https://code.claude.com/docs/en/troubleshoot-install) |
| 로그인 반복, OAuth 오류, `403 Forbidden`, "organization disabled" | [공식: 로그인 및 인증](https://code.claude.com/docs/en/troubleshoot-install#login-and-authentication) |
| 설정이 적용되지 않음, 훅이 실행되지 않음, MCP 서버가 로드되지 않음 | 아래 [구성 분리하기](#구성-분리하기) |
| `API Error: 5xx`, `529 Overloaded`, `429`, 유효성 검사 오류 | [오류와 속도 제한](/docs/api/errors-and-rate-limits) |
| `model not found` / "you may not have access to it" | [현재 모델과 가격](/docs/whats-new/models-and-pricing) |
| VS Code 또는 JetBrains가 Claude를 감지하지 못함 | [IDE 통합](/docs/claude-code/ide-integrations) |
| 높은 CPU 또는 메모리 | 아래 [메모리와 CPU](#메모리와-cpu) |
| 멈춤, 프리징, 응답 없음 | 아래 [멈춤과 프리징](#멈춤과-프리징) |
| `Autocompact is thrashing` | 아래 [컴팩션 스래싱](#컴팩션-스래싱) |
| 검색, `@file`, 에이전트, 스킬이 파일을 찾지 못함 | 아래 [검색이 아무것도 못 찾을 때](#검색이-아무것도-못-찾을-때) |
| IDE 터미널에서 네모, 번짐, 잘못된 글리프 | 아래 [터미널 글자 깨짐](#터미널-글자-깨짐) |

## 가장 먼저 실행할 두 명령

직접 디버깅하기 전에 내장 점검을 실행하세요. 설치, 설정, 확장 기능, 컨텍스트 사용량을 진단하고, 확인 후 적용할 수 있는 수정안을 제안합니다.

<Steps items={[{title: "세션 안에서 점검 실행하기", body: "/doctor(별칭은 /checkup)가 설치, 설정, 확장 기능, 컨텍스트 사용량을 검사한 뒤 적용 가능한 수정을 제안합니다. 이것만으로 대부분의 설정 문제가 해결됩니다."}, {title: "Claude Code가 아예 시작되지 않으면 셸에서 실행하기", body: "claude doctor는 세션 밖에서 같은 점검을 수행하므로, 망가진 설정이 이를 진단할 도구를 막을 수 없습니다."}, {title: "도구나 커넥터 문제로 보이면 MCP를 따로 확인하기", body: "/mcp는 구성된 모든 MCP 서버의 실시간 상태를 보여 줍니다. 서버가 오작동한 것이 아니라 로드에 실패했는지 가장 빨리 확인하는 방법입니다."}]} />

<PromptCard title="망가진 설정 진단하기">{`# inside a session
/doctor

# if the session won't start at all
claude doctor

# check MCP server status
/mcp`}</PromptCard>

## 구성 분리하기

설정이 적용되지 않거나, 훅이 실행되지 않거나, 그냥 뭔가 *이상할* 때 물어야 할 것은 "무엇이 고장났나"가 아니라 **내 커스터마이징 중 어느 것이 고장났나**입니다. 전부 한꺼번에 제거해서 답을 얻습니다.

`--safe-mode`는 모든 커스터마이징을 끈 채로 Claude Code를 시작합니다. 플러그인도, MCP 서버도, 훅도 없습니다.

<PromptCard title="깨끗한 구성으로 테스트하기">{`claude --safe-mode`}</PromptCard>

이렇게 하면 명확한 이분법적 결과를 얻습니다.

```mermaid
flowchart TD
  A[Problem appears in normal mode] --> B{Still there in --safe-mode?}
  B -->|Yes| C[Not your config.<br/>It's Claude Code, the model, or your environment]
  B -->|No| D[One of your customizations causes it.<br/>Re-enable them one at a time]
  D --> E[Plugin? MCP server? Hook?]
```

커스터마이징이 원인임을 알았다면 이분 탐색을 하세요. 문제가 다시 나타날 때까지 그룹 단위로 다시 켭니다. 용의자는 원인일 확률이 높은 순서대로 대략 [MCP 서버](/docs/claude-code/mcp), [훅](/docs/claude-code/hooks), [플러그인](/docs/claude-code/plugins-marketplaces), [설정](/docs/claude-code/settings)입니다.

<Callout type="tip" items={["--safe-mode는 명백한 고장뿐 아니라 원인 모를 느려짐에도 올바른 첫 수입니다. 수다스러운 MCP 서버는 둘 모두의 매우 흔한 원인입니다."]} />

## 메모리와 CPU

Claude Code는 대부분의 환경에서 동작하지만, 큰 코드베이스에서는 상당한 자원을 소모할 수 있습니다. 비용이 적게 드는 순서로 정렬했으니 차례대로 시도하세요.

<Steps items={[{title: "주기적으로 컴팩트하기", body: "/compact를 실행해 컨텍스트를 줄이세요. 부풀어 오른 컨텍스트 윈도우가 무거운 세션의 가장 흔한 원인입니다. /docs/claude-code/context-management를 참고하세요."}, {title: "큰 작업 사이에 재시작하기", body: "관련 없는 작업으로 넘어갈 때는 하나의 프로세스가 오후 내내 상태를 쌓게 두지 말고 Claude Code를 닫았다가 다시 시작하세요."}, {title: "큰 빌드 디렉터리 숨기기", body: "빌드 출력, 캐시, 벤더 의존성을 .gitignore에 추가해 처음부터 검색이나 읽기에 들어오지 않게 하세요."}, {title: "커스터마이징 배제하기", body: "claude --safe-mode로 다시 시작하세요. 사용량이 떨어지면 플러그인, MCP 서버, 훅 중 하나가 원인입니다. 거기서부터 이분 탐색하세요."}, {title: "메모리가 여전히 높으면 증거 확보하기", body: "/heapdump를 실행하면 JavaScript 힙 스냅샷과 메모리 분석이 ~/Desktop(Desktop 폴더가 없는 Linux에서는 홈 디렉터리)에 기록됩니다. 명령 메뉴에는 숨겨져 있으므로 전체 이름을 입력하세요."}]} />

세션의 힙이 2.5GB를 넘으면 Claude Code가 심각한 메모리 사용 경고를 표시합니다. 해결책은 재시작한 뒤 `claude --continue`를 실행하는 것으로, 새 프로세스에서 대화를 이어갑니다. 전체 화면 렌더링이 아닐 때는 `/compact`도 메모리를 해제합니다. 사용량이 2.5GB 아래로 돌아오면 경고가 사라집니다.

`/heapdump` 분석에는 상주 집합 크기(resident set size), JS 힙, 배열 버퍼, 설명되지 않는 네이티브 메모리가 보고됩니다. 이 구분이 유용한 부분으로, 증가가 JavaScript 객체에서 일어나는지 아래쪽 네이티브 코드에서 일어나는지 알려 줍니다. 무엇이 메모리를 붙잡고 있는지 보려면 `.heapsnapshot` 파일을 Chrome DevTools의 **Memory → Load**에서 여세요.

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
`/heapdump`는 `<session-id>.heapsnapshot`과 `<session-id>-diagnostics.json`을 `~/Desktop`에 기록하며, Desktop 폴더가 없는 Linux 시스템에서는 홈 디렉터리로 대체합니다. 메모리 문제를 제보할 때는 `-diagnostics.json` 파일**만** 첨부하세요. `.heapsnapshot`에는 전체 대화와 자격 증명을 포함해 프로세스의 모든 문자열이 들어 있으므로 공개 이슈에 절대 올리지 마세요.
</VerifyNote>

## 멈춤과 프리징

Claude Code가 응답을 멈췄다면:

<Steps items={[{title: "현재 작업 취소하기", body: "Ctrl+C를 누르세요. 세션을 종료하지 않고 실행 중인 것을 중단합니다."}, {title: "그래도 응답이 없으면 터미널 종료하기", body: "터미널을 닫고 다시 시작하세요. 파괴적으로 느껴지지만 그렇지 않습니다."}, {title: "중단한 곳에서 이어가기", body: "같은 디렉터리에서 claude --resume을 실행하세요. 재시작해도 대화는 사라지지 않습니다. 대화 기록은 프로세스보다 오래 남습니다."}]} />

<Callout type="tip" items={["긴 대화를 잃을까 두려워서 사람들은 멈춤을 종료하지 않고 기다립니다. 그러지 마세요. 같은 디렉터리에서 claude --resume을 실행하면 세션이 돌아옵니다."]} />

## 컴팩션 스래싱

이 오류는 무섭게 보이지만 사실은 *보호 장치*입니다.

```
Autocompact is thrashing: the context refilled to the limit...
```

자동 컴팩션이 **성공했는데**, 곧바로 파일이나 도구 출력이 컨텍스트 윈도우 전체를 다시 채우는 일이 여러 번 연속 일어났다는 뜻입니다. Claude Code는 진전이 없는 루프에서 API 호출을 낭비하지 않도록 재시도를 멈춥니다.

원인은 거의 항상 지나치게 큰 하나를 통째로 읽는 것입니다. 상황에 맞는 해결책을 고르세요.

| 상황 | 해결책 |
|---|---|
| 거대한 파일 하나가 문제 | 파일 전체 대신 줄 범위나 함수 하나만 읽도록 Claude에게 요청 |
| 컨텍스트에 더 이상 필요 없는 큰 출력이 있음 | 그것을 버리는 포커스를 붙여 `/compact` |
| 큰 읽기가 정말 필요함 | [서브에이전트](/docs/claude-code/subagents)로 옮겨 별도의 컨텍스트 윈도우를 쓰게 함 |
| 1M 컨텍스트 모델에서 `/autocompact`가 `auto (400k tokens)`로 표시됨 | `/autocompact 1M`을 실행해 자동 컴팩트 윈도우를 넓힌 뒤 프롬프트를 다시 보냄 |
| 이전 대화가 더 이상 중요하지 않음 | `/clear` |

<PromptCard title="불필요한 부분을 버리는 포커스로 컴팩트하기">{`/compact keep only the plan and the diff`}</PromptCard>

서브에이전트 옵션은 사람들이 가장 자주 잊지만 대개 가장 좋은 방법입니다. 서브에이전트는 거대한 파일을 *자기* 컨텍스트에서 읽고 결론만 당신의 컨텍스트로 돌려줍니다. [컨텍스트 관리](/docs/claude-code/context-management)와 [서브에이전트](/docs/claude-code/subagents)를 참고하세요.

## 검색이 아무것도 못 찾을 때

검색 도구, `@file` 멘션, 커스텀 에이전트, 커스텀 스킬이 분명히 존재하는 파일을 찾지 못한다면, 번들된 `ripgrep` 바이너리가 시스템에서 실행되지 않을 가능성이 큽니다. 해결책은 플랫폼 자체의 `ripgrep`을 설치하고 Claude Code가 그것을 쓰도록 알려주는 것입니다.

<Steps items={[{title: "플랫폼용 ripgrep 설치하기", body: "macOS: brew install ripgrep — Ubuntu/Debian: sudo apt install ripgrep — Alpine: apk add ripgrep — Arch: pacman -S ripgrep — Windows: winget install BurntSushi.ripgrep.MSVC"}, {title: "번들 바이너리를 쓰지 않도록 Claude Code에 알리기", body: "환경에 USE_BUILTIN_RIPGREP=0을 설정하세요. 이 단계가 없으면 ripgrep을 설치해도 아무것도 바뀌지 않습니다."}, {title: "확인하기", body: "실패하던 검색이나 @file 멘션을 다시 실행하세요. 그래도 비어 있으면 /doctor를 실행하세요."}]} />

<PromptCard title="macOS에서 검색 고치기">{`brew install ripgrep
export USE_BUILTIN_RIPGREP=0`}</PromptCard>

### WSL 예외

WSL에서 검색 결과가 불완전한 것은 보통 바이너리가 고장났기 때문이 **아닙니다**. Windows/Linux 파일 시스템 경계를 넘어 읽으면 디스크 성능 손실이 생겨 검색이 예상보다 적은 일치 항목을 반환합니다. 검색은 여전히 동작하지만 결과가 모자랄 뿐입니다.

<Callout type="warning" items={["WSL에서는 결과가 불완전한 상태에서도 claude doctor가 검색을 OK로 보고합니다. 점검이 모두 초록이어도 이 문제는 배제되지 않으며, 바로 그 점 때문에 진단이 어렵습니다."]} />

우선순위 순으로 세 가지 탈출구가 있습니다. 프로젝트를 `/mnt/c/`가 아닌 Linux 파일 시스템(`/home/`)으로 옮기기, WSL을 거치지 않고 Windows에서 Claude Code를 네이티브로 실행하기, 또는 검색 범위를 좁혀 스캔하는 파일을 줄이기입니다. "인증 코드 찾아 줘"보다 "auth-service 패키지에서 JWT 검증 로직을 검색해 줘"가 낫습니다.

## 터미널 글자 깨짐

VS Code, Cursor, Devin Desktop의 통합 터미널에서 문자가 네모, 번짐, 잘못된 글리프로 렌더링되는 것은 폰트나 인코딩이 아닌 **GPU 렌더러** 문제입니다.

<PromptCard title="IDE 터미널의 깨진 글리프 고치기">{`/terminal-setup`}</PromptCard>

이 명령은 `terminal.integrated.gpuAcceleration`을 `"off"`로 설정합니다. 에디터 설정에서 직접 설정하고 창을 다시 불러와도 결과는 같습니다.

## 큰 표가 잘림

200행을 넘는 Markdown 표는 처음 200행만 렌더링하고 그 뒤에 `… N more rows not shown` 줄이 붙습니다. 이는 **표시 제한일 뿐**이며, 전체 표는 여전히 대화에 있고 `/copy`는 모든 행을 복사합니다. 터미널에서 읽기엔 너무 큰 표는 Claude에게 파일로 쓰게 하세요.

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
200행 표시 제한은 Claude Code v2.1.208에서 도입되었습니다. 그 전에는 모든 행이 렌더링되었기 때문에, 매우 큰 표가 있는 세션을 재개하면 다시 렌더링하는 동안 멈출 수 있었습니다.
</VerifyNote>

## 좋은 버그 리포트 작성하기

여기 맞는 것이 없다면 제보하세요. 다만 증거를 가져오세요. "느리다"라는 리포트는 아무 데도 닿지 못하고, `/heapdump` 분석과 `--safe-mode` 결과가 있는 리포트는 고쳐집니다.

<Steps items={[{title: "/doctor와 /mcp 실행하기", body: "점검 결과와 실제로 로드된 MCP 서버를 기록하세요. 제보된 버그의 절반은 여기서 답이 나옵니다."}, {title: "--safe-mode가 뭔가를 바꾸는지 기록하기", body: "이 사실 하나가 메인테이너에게 Claude Code를 볼지 당신의 커스터마이징을 볼지 알려 줍니다. 리포트에서 가장 가치 있는 한 줄입니다."}, {title: "자원 문제에는 산출물 첨부하기", body: "메모리 문제에는 /heapdump가 기록한 -diagnostics.json 파일만 첨부하세요. .heapsnapshot은 비공개로 유지하세요. 전체 대화와 메모리에 있는 모든 자격 증명이 들어 있습니다."}, {title: "보내기", body: "Claude Code 안에서 /feedback을 사용해 Anthropic에 직접 제보하거나, 먼저 github.com/anthropics/claude-code에서 알려진 이슈를 확인하세요."}]} />

<Callout type="takeaways" items={["먼저 /doctor(별칭 /checkup)를 실행하세요. 세션이 시작되지 않으면 셸에서 claude doctor로 실행합니다. 설치, 설정, 확장 기능, 컨텍스트 사용량을 진단하고 수정을 적용할 수 있습니다.", "claude --safe-mode는 모든 커스터마이징을 한꺼번에 끕니다. 문제가 그래도 남는지가 수집할 수 있는 가장 유익한 사실입니다.", "높은 메모리: /compact, 작업 사이 재시작, 빌드 디렉터리를 .gitignore에 추가, 그다음 --safe-mode, 그다음 증거용 /heapdump.", "멈춤은 대화 손실이 아닙니다. Ctrl+C, 터미널 재시작, 같은 디렉터리에서 claude --resume.", "오토컴팩트 스래싱은 지나치게 큰 읽기 하나가 윈도우를 다시 채운다는 뜻입니다. 나눠서 읽거나, 포커스를 붙여 /compact 하거나, 읽기를 서브에이전트에 맡기세요.", "검색이 아무것도 못 찾는 것은 대개 번들된 ripgrep이 실행되지 않기 때문입니다. 플랫폼의 ripgrep을 설치하고 USE_BUILTIN_RIPGREP=0도 설정하세요. WSL에서는 대신 파일 시스템 경계 성능 손실이 원인이며, claude doctor는 여전히 검색을 OK로 보고합니다."]} />

<Quiz title="스스로 점검하기" questions={[{q: "훅이 실행되지 않고 설정이 무시되는 것 같습니다. 시도할 수 있는 가장 유익한 한 가지는 무엇인가요?", options: ["Claude Code 재설치", "claude --safe-mode를 실행해 문제가 남는지 확인", "CLAUDE.md 삭제"], answer: 1, explain: "--safe-mode는 모든 커스터마이징을 한꺼번에 끕니다. 문제가 사라지면 플러그인, MCP 서버, 훅 중 하나가 원인이고 이분 탐색을 할 수 있습니다. 남아 있다면 설정이 원인이 아니라는 뜻이며, 이것 역시 똑같이 유용한 정보입니다."}, {q: "Claude Code가 작업 도중 멈췄고 Ctrl+C도 소용없습니다. 터미널을 닫았습니다. 대화는 어떻게 되나요?", options: ["사라진다. 그래서 멈춤은 기다려야 한다", "남는다. 같은 디렉터리에서 claude --resume을 실행한다", "먼저 /compact를 실행했을 때만 저장된다"], answer: 1, explain: "재시작해도 대화는 사라지지 않습니다. 같은 디렉터리에서 claude --resume을 실행해 세션을 다시 이어가세요. 대화 기록을 잃을까 하는 두려움이 바로 사람들이 불필요하게 멈춤을 기다리는 이유입니다."}, {q: "'Autocompact is thrashing: the context refilled to the limit...'가 보입니다. 실제로 무슨 일이 일어난 건가요?", options: ["컴팩션이 실패해 컨텍스트가 손상되었다", "컴팩션은 성공했지만 파일이나 도구 출력이 윈도우를 여러 번 연속으로 즉시 다시 채웠다", "플랜의 토큰이 바닥났다"], answer: 1, explain: "컴팩션은 성공했고, 이후 지나치게 큰 무언가가 컨텍스트를 반복해서 다시 채웠습니다. Claude Code는 진전이 없는 루프에서 API 호출을 낭비하지 않으려고 재시도를 멈춥니다. 큰 읽기를 고치세요: 나눠 읽거나, 포커스를 붙여 /compact 하거나, 서브에이전트로 옮기세요."}, {q: "@file 멘션이 아무것도 못 찾아서 brew로 ripgrep을 설치했지만 검색은 여전히 고장입니다. 무엇을 놓쳤나요?", options: ["컴퓨터를 재부팅해야 한다", "Claude Code가 번들 바이너리 대신 내 바이너리를 쓰도록 USE_BUILTIN_RIPGREP=0도 설정해야 한다", "brew가 잘못된 버전을 설치한다. apt를 쓰라"], answer: 1, explain: "ripgrep만 설치해서는 아무것도 바뀌지 않습니다. 실행되지 않던 번들 바이너리 대신 플랫폼 바이너리를 쓰도록 Claude Code에 알리려면 환경에 USE_BUILTIN_RIPGREP=0을 설정해야 합니다."}, {q: "WSL에서 검색이 예상보다 적은 일치 항목을 반환하는데 claude doctor는 검색을 OK로 보고합니다. 무슨 일인가요?", options: ["doctor가 거짓말한다. ripgrep 바이너리가 고장났다", "Windows/Linux 파일 시스템 경계를 넘어 읽으면 디스크 성능 손실이 생겨, 검색이 동작하면서도 결과가 모자란다", "프로젝트가 너무 커서 인덱싱할 수 없다"], answer: 1, explain: "WSL에서는 파일 시스템을 넘나드는 읽기 성능 손실 때문에 네이티브 파일 시스템보다 검색 결과가 적게 나옵니다. 검색은 여전히 작동하므로 doctor는 OK로 보고하며, 그래서 알아차리기 어렵습니다. 프로젝트를 /home/으로 옮기거나, Windows에서 네이티브로 실행하거나, 더 좁은 검색을 하세요."}]} />

## 다음

- [claude CLI: 결과를 바꾸는 플래그](/docs/claude-code/cli-flags) — `--safe-mode`, `--bare`, `--restricted`의 차이와 각각이 무엇을 분리하는지
- [Claude는 왜 그렇게 했을까?](/docs/contribute/troubleshooting) — 도구가 아닌 *모델*의 동작 문제 해결
- [컨텍스트 관리](/docs/claude-code/context-management) — `/compact`와 `/clear`의 차이, 세션을 가볍게 유지하는 법
- [오류와 속도 제한](/docs/api/errors-and-rate-limits) — API의 `429`, `529`, 재시도 전략
- [MCP 토큰 비용](/docs/claude-code/mcp-token-cost) — 연결된 서버가 조용히 문제일 때
