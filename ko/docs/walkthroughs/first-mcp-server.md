# 첫 번째 MCP 서버 만들고 연결하기

> Source: https://derob98.github.io/ailmanac/ko/docs/walkthroughs/first-mcp-server · AILmanac (CC BY 4.0) · last verified 2026-12-07

안내에 따라 MCP를 구축하여 Claude를 여러분의 데이터에 연결하세요.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "약 열 줄의 Python으로 도구 하나를 가진 동작하는 MCP 서버 작성하기",
  "프로젝트 수준의 .mcp.json으로 Claude Code에 선언하기",
  "도구가 실제로 호출되는지 확인하고, 호출되지 않으면 디버깅하기",
  "공격 표면을 넓히지 않고 장난감 도구를 실제 기능으로 교체하기"
]} />

<VerifyNote lastVerified="2026-12-07" source="https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver">
MCP SDK API와 설정은 계속 변합니다 — 공식 MCP 문서와 Claude Code MCP 문서를 기준으로 확인하세요.
</VerifyNote>

작은 [MCP](/docs/claude-code/mcp) 서버를 만들어 연결함으로써 커스텀 도구를 Claude에 노출해 봅시다. *연결 방식*이 명확히 드러나도록 최소한으로 유지한 다음, 여러분의 실제 로직으로 교체하면 됩니다.

## 우리가 만들 것

Claude가 호출할 수 있는 도구 하나, `word_count`를 가진 stdio 서버입니다. 동일한 패턴이 ‘내 DB에 쿼리하기’, ‘티켓 열기’ 등으로 확장됩니다.

```mermaid
flowchart LR
  CC[Claude Code] -- call word_count --> S[Your MCP server]
  S -- result --> CC
```

## 1단계 — 서버

`server.py` (Python; TypeScript 버전은 [MCP 스캐폴드](/docs/templates/mcp-config)에 있습니다):

```python
from mcp.server import MCPServer

mcp = MCPServer("text-tools")

@mcp.tool()
def word_count(text: str) -> int:
    """Count the words in a piece of text."""
    return len(text.split())

if __name__ == "__main__":
    mcp.run()  # stdio transport
```

이것은 현재(2.x) Python SDK이며, 고수준 서버 클래스는 `MCPServer`입니다. 예전 튜토리얼은 `mcp.server.fastmcp`에서 `FastMCP`를 가져오는데, 이 클래스는 SDK 2.0에서 이름이 바뀌었기 때문에 새로 `pip install mcp`를 하면 예전 import는 `ModuleNotFoundError: No module named 'mcp.server.fastmcp'` 오류로 실패합니다. 위처럼 import를 바꾸거나, v1 코드를 계속 실행하려면 `mcp<2`로 버전을 고정하세요([마이그레이션 가이드](https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver)).

docstring은 장식이 아닙니다 — 모델이 도구를 호출할지 결정할 때 읽는 도구 설명입니다. docstring이 모호하면 도구는 쓰이지 않습니다.

## 2단계 — 선언하기

저장소 루트의 `.mcp.json`에 추가하세요:

```json
{ "mcpServers": {
  "text-tools": { "command": "python", "args": ["server.py"] }
} }
```

## 3단계 — 연결 및 테스트

<Steps items={[
  {
    title: "저장소에서 Claude Code 시작하기",
    body: "서버는 프로젝트 루트에 선언되어 있으므로 작업 디렉터리가 중요합니다 — .mcp.json이 있는 곳에서 실행하세요."
  },
  {
    title: "도구를 이름으로 요청하기",
    body: "첫 요청에서 서버 이름을 말하면, 모델이 호출하지 않기로 *선택한* 것인지 아예 *볼 수 없었던* 것인지의 모호함이 사라집니다."
  },
  {
    title: "호출이 실제로 일어났는지 확인하기",
    body: "그럴듯한 답이 아니라 도구 호출 자체를 봐야 합니다. 모델은 단어 네 개쯤은 스스로 셀 수 있으므로, 답만으로는 연결이 증명되지 않습니다."
  },
  {
    title: "도구가 보이지 않으면 문제를 반으로 나누기",
    body: "먼저 서버를 단독으로 실행하세요. 깔끔하게 시작되어 계속 실행되어야 합니다. 그렇다면 문제는 .mcp.json에 있습니다 — 보통 잘못된 상대 경로이거나 PATH상의 잘못된 인터프리터입니다."
  }
]} />

<PromptCard title="검증 프롬프트">
{`Use the text-tools server to count the words in: "the quick brown fox".`}
</PromptCard>

Claude가 `word_count`를 호출하고 `4`를 보고해야 합니다.

## 4단계 — 실전용으로 만들기

`word_count`를 실제 기능으로 교체하세요 — DB 쿼리, 내부 API 호출, 파일 작업 등. 입력 검증을 추가하고 오류는 결과로 반환하세요.

예외를 던지지 않고 오류를 *결과로* 반환해야 모델이 복구할 수 있습니다. `"no such project: foo"` 같은 메시지는 인자를 고친 재시도로 이어지지만, 죽어 버린 서버는 세션에서 그냥 사라집니다.

## 보안 체크리스트

:::warning[서버는 코드 + 접근 권한입니다]
- **최소 권한** — 꼭 필요한 데이터/작업만 ([에이전트 보안하기](/docs/security/securing-agents)).
- 모델이 보내는 **입력을 검증하세요**.
- 서버가 반환하는 신뢰할 수 없는 데이터는 [프롬프트 인젝션](/docs/security/prompt-injection)을 포함할 수 있습니다.
- 서드파티 서버를 연결하기 전에 반드시 **검토하세요**.
:::

<Quiz questions={[
  {
    q: "Claude가 ‘4’라고 답했지만 도구 호출은 보이지 않았습니다. 무엇이 증명된 걸까요?",
    options: [
      "서버가 동작한다 — 답이 맞다",
      "연결에 대해서는 아무것도 없다. 모델은 도움 없이도 단어 네 개를 셀 수 있다",
      "stdio 전송이 잘못 설정되었다",
      "docstring이 너무 길다"
    ],
    answer: 1,
    explain: "정답은 도구가 호출되었다는 증거가 아닙니다. 항상 호출 자체를 확인하세요. 그래서 장난감 도구는 모델이 추측할 수 있는 것이 아니라 실행되는 것을 눈으로 볼 수 있는 것이어야 합니다."
  },
  {
    q: "도구를 선언했는데 Claude가 보지 못합니다. 무엇을 먼저 확인해야 할까요?",
    options: [
      "도구의 docstring 다시 쓰기",
      "전송 방식을 stdio에서 HTTP로 바꾸기",
      "서버를 단독으로 실행하기 — 깔끔하게 시작되어 계속 실행되어야 한다",
      ".mcp.json을 홈 디렉터리로 옮기기"
    ],
    answer: 2,
    explain: "문제를 반으로 나누세요. 서버가 단독으로 잘 돌아가면 원인은 .mcp.json에 있습니다(흔히 상대 경로나 잘못된 인터프리터). 그렇지 않다면 연결 문제가 아니라 서버 버그입니다."
  },
  {
    q: "예외를 던지지 않고 오류를 도구 결과로 반환하는 이유는 무엇일까요?",
    options: [
      "MCP 명세가 예외를 허용하지 않는다",
      "반환된 오류는 모델이 읽고 인자를 고쳐 다시 시도할 수 있게 한다",
      "서버가 더 빨라진다",
      "입력 검증이 필요 없어진다"
    ],
    answer: 1,
    explain: "모델이 읽을 수 있는 결과는 복구 가능한 단계가 됩니다. 크래시는 서버를 세션에서 제거하므로 모델은 그 기능 전체를 잃고, 대개 이유도 알려 주지 못합니다."
  }
]} />

<Callout type="takeaways" items={[
  "도구 하나, stdio 전송, 프로젝트 수준의 .mcp.json — 이것이 최소 실행 가능 서버의 전부입니다",
  "docstring은 모델이 도구를 언제 호출할지 판단하는 유일한 신호입니다. API 계약처럼 작성하세요",
  "답이 아니라 호출을 확인하세요. 그렇지 않으면 한 번도 실행된 적 없는 연결을 배포하게 됩니다",
  "결과로 반환한 오류는 복구할 수 있지만, 예외는 기능을 조용히 없애 버립니다"
]} />

## 다음 단계

- [Claude Code의 MCP 서버](/docs/claude-code/mcp)
- [MCP 설정 & 서버 스캐폴드](/docs/templates/mcp-config)
- [도구 사용 / 함수 호출](/docs/api/tool-use)
