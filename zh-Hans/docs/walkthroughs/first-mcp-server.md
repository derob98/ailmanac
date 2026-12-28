# 构建并接入你的第一个 MCP 服务器

> Source: https://derob98.github.io/ailmanac/zh-Hans/docs/walkthroughs/first-mcp-server · AILmanac (CC BY 4.0) · last verified 2026-12-07

通过一次有指引的 MCP 构建，把 Claude 连接到你的数据。

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "用大约十行 Python 写出一个带单个工具、能实际运行的 MCP 服务器",
  "用项目级的 .mcp.json 向 Claude Code 声明它",
  "验证工具确实被调用了——没被调用时学会调试",
  "把玩具工具换成真正的能力，同时不扩大攻击面"
]} />

<VerifyNote lastVerified="2026-12-07" source="https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver">
MCP SDK 的 API 和配置会不断演进——请对照官方的 MCP 文档以及 Claude Code 的 MCP 文档进行确认。
</VerifyNote>

让我们构建一个极小的 [MCP](/docs/claude-code/mcp) 服务器并连接它，把一个自定义工具暴露给 Claude。我们会尽量保持精简，让*接线方式*一目了然——之后你再换上自己真正的逻辑。

## 我们要构建什么

一个带有单个工具 `word_count` 的 stdio 服务器，Claude 可以调用它。同样的模式可以扩展到“查询我的数据库”“开一个工单”等等。

```mermaid
flowchart LR
  CC[Claude Code] -- call word_count --> S[Your MCP server]
  S -- result --> CC
```

## 第 1 步 — 服务器

`server.py`（Python；TypeScript 版本见 [MCP 脚手架](/docs/templates/mcp-config)）：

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

这是当前（2.x）的 Python SDK，其中高层服务器类是 `MCPServer`。较早的教程从 `mcp.server.fastmcp` 导入 `FastMCP`：该类在 SDK 2.0 中已改名，在全新执行 `pip install mcp` 的环境里，旧的导入会报 `ModuleNotFoundError: No module named 'mcp.server.fastmcp'`。要么像上面那样改用新的导入，要么固定 `mcp<2` 以继续运行 v1 代码（[迁移指南](https://py.sdk.modelcontextprotocol.io/v2/migration/#fastmcp-renamed-to-mcpserver)）。

docstring 不是装饰——它是模型用来决定是否调用该工具的工具描述。docstring 含糊，工具就没人用。

## 第 2 步 — 声明它

把它添加到仓库根目录的 `.mcp.json` 中：

```json
{ "mcpServers": {
  "text-tools": { "command": "python", "args": ["server.py"] }
} }
```

## 第 3 步 — 连接并测试

<Steps items={[
  {
    title: "在仓库中启动 Claude Code",
    body: "服务器是在项目根目录声明的，所以工作目录很重要——请从 .mcp.json 所在的位置启动。"
  },
  {
    title: "按名称要求使用该工具",
    body: "在第一个请求里就点名服务器，可以消除一切歧义：模型是*选择*不调用它，还是*根本看不到*它。"
  },
  {
    title: "确认调用确实发生了",
    body: "你要看到的是工具调用本身，而不只是一个看似合理的答案。模型自己就能数出四个单词——这证明不了你的接线是通的。"
  },
  {
    title: "如果看不到工具，就二分排查问题",
    body: "先单独运行服务器：它应该能干净地启动并持续运行。如果没问题，故障就在 .mcp.json 里——通常是相对路径写错，或 PATH 上的解释器不对。"
  }
]} />

<PromptCard title="验证提示词">
{`Use the text-tools server to count the words in: "the quick brown fox".`}
</PromptCard>

Claude 应该会调用 `word_count` 并报告 `4`。

## 第 4 步 — 让它真正可用

把 `word_count` 替换成你实际的能力——一次数据库查询、一次内部 API 调用、一次文件操作。加入输入校验，并把错误作为结果返回。

把错误*作为结果*返回而不是抛出异常，模型才能恢复：像 `"no such project: foo"` 这样的消息会让它用修正后的参数重试，而崩溃的服务器只会从会话中消失。

## 安全检查清单

:::warning[服务器 = 代码 + 访问权限]
- **最小权限**——只给它所需的数据/操作（[保护 Agent](/docs/security/securing-agents)）。
- **校验**模型发来的输入。
- 它返回的不可信数据可能携带[提示词注入](/docs/security/prompt-injection)。
- 在连接任何第三方服务器之前，先**审查**它。
:::

<Quiz questions={[
  {
    q: "Claude 回答了“4”，但你始终没看到工具调用。你证明了什么？",
    options: [
      "服务器可用——答案是对的",
      "关于接线什么也没证明；模型不靠任何帮助就能数出四个单词",
      "stdio 传输配置错误",
      "docstring 太长了"
    ],
    answer: 1,
    explain: "正确答案并不是工具被调用的证据。一定要验证调用本身——所以玩具工具应该是你能亲眼看到它发生的东西，而不是模型能猜出来的东西。"
  },
  {
    q: "你的工具已经声明，但 Claude 看不到它。你首先检查什么？",
    options: [
      "重写工具的 docstring",
      "把传输方式从 stdio 换成 HTTP",
      "单独运行服务器——它应该能干净地启动并持续运行",
      "把 .mcp.json 移到你的主目录"
    ],
    answer: 2,
    explain: "二分排查：如果服务器单独运行正常，故障就在 .mcp.json（常见的是相对路径或解释器不对）。如果不正常，那就是服务器的 bug，而不是接线的 bug。"
  },
  {
    q: "为什么要把错误作为工具结果返回，而不是抛出异常？",
    options: [
      "MCP 规范不允许异常",
      "返回的错误能让模型读到它，并用修正后的参数重试",
      "它让服务器更快",
      "这样就不需要输入校验了"
    ],
    answer: 1,
    explain: "模型能读到的结果会变成一个可恢复的步骤。崩溃会把服务器从会话中移除，模型就彻底失去了这项能力——而且通常没法告诉你原因。"
  }
]} />

<Callout type="takeaways" items={[
  "一个工具、stdio 传输、项目级 .mcp.json——这就是最小可用服务器的全部",
  "docstring 是模型判断何时调用你工具的唯一信号；像写 API 契约一样去写它",
  "验证调用本身，而不是答案，否则你交付的接线可能从未真正运行过",
  "作为结果返回的错误可以恢复；异常会悄无声息地让这项能力消失"
]} />

## 下一步

- [Claude Code 中的 MCP 服务器](/docs/claude-code/mcp)
- [MCP 配置与服务器脚手架](/docs/templates/mcp-config)
- [工具使用 / 函数调用](/docs/api/tool-use)
