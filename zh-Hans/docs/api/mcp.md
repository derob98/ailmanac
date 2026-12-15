# MCP 与连接工具

> Source: https://derob98.github.io/ailmanac/zh-Hans/docs/api/mcp · AILmanac (CC BY 4.0) · last verified 2026-11-30

直接通过 Messages API 调用远程 MCP 服务器：请求结构、允许列表与拒绝列表、延迟加载，以及生产环境中会咬人的限制。

<LevelBadge level="advanced" />

**Model Context Protocol（MCP）** 是将 AI 连接到外部工具和数据的开放标准。在 API 上你完全不必运行 MCP 客户端：**MCP 连接器**让你在请求中指明一个远程服务器，Claude 就会在常规的智能体循环里调用它的工具。两个请求字段取代了整个集成层。

<Callout type="objectives" items={[
  "什么时候 MCP 连接器胜过手工定义工具，什么时候不是",
  "确切的请求结构：mcp_servers 负责连接，mcp_toolset 负责策略",
  "允许列表、拒绝列表与逐工具配置，以及三层配置如何合并",
  "你必须处理的响应块：mcp_tool_use 与 mcp_tool_result",
  "真实的限制：仅 HTTPS、仅工具、平台缺口，以及不在 ZDR 覆盖范围内",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/mcp-connector">
连接器处于测试阶段，其请求头仍在变动：`mcp-client-2025-11-20` 在所有提供连接器的平台上都可用，较新的 `mcp-client-2026-09-15` 在其中两个平台上增加了工具列表固定功能，而 `mcp-client-2025-04-04` 已**弃用**。字段名、平台可用性和测试状态都会变化——发布前请对照官方页面和 [modelcontextprotocol.io](https://modelcontextprotocol.io) 确认。
</VerifyNote>

:::info[底层协议刚刚改变]
MCP 本身刚刚发布了自推出以来最大的一次修订——**无状态的 [2026-07-28 规范](/docs/api/mcp-2026-07-28-stateless)**——以及首个官方扩展 **[MCP Apps](/docs/api/mcp-apps-interactive-uis)**，它让服务器可以提供一个沙箱化的 HTML 界面，供客户端在工具调用中渲染。本页中连接器的请求结构没有变化；变化的是你所连接的*服务器*。
:::

## MCP 与手工定义工具

| | [工具使用](/docs/api/tool-use)（自定义） | MCP 连接器 |
|---|---|---|
| 你定义什么 | 每个工具的 schema，并由你执行 | 到一个*发布*工具的服务器的连接 |
| 谁运行工具 | 你的代码，在你的循环里 | Anthropic 一侧调用远程服务器 |
| 最适合 | 应用里少量定制函数 | 复用现有集成（GitHub、数据库、浏览器、SaaS） |
| 认证 | 你的代码 | 你为每个服务器提供的 OAuth bearer 令牌 |

两者可以并存。应用专属的工具直接定义，现成的能力通过 MCP 引入。

```mermaid
flowchart LR
  A[Your request] --> B["mcp_servers<br/>where + auth"]
  A --> C["tools: mcp_toolset<br/>which tools, how"]
  B --> D[Claude calls the server]
  C --> D
  D --> E["mcp_tool_use +<br/>mcp_tool_result blocks"]
```

## 请求结构

由两部分组成，并且是有意分开的：**`mcp_servers`** 说明*服务器在哪里、如何认证*；`tools` 数组中的 **`mcp_toolset`** 条目说明*你愿意暴露它的哪些工具、以何种方式*。

<Steps items={[
  {title: "发送测试版请求头", body: "anthropic-beta: mcp-client-2025-11-20 —— 没有它，mcp_servers 字段不会被接受。在 SDK 中，它是 beta.messages.create 调用里的 betas 列表。"},
  {title: "在 mcp_servers 中声明服务器", body: "给它 type url、一个 https 的 url 和唯一的 name。如果服务器要求 OAuth，则添加 authorization_token —— OAuth 流程由你自己执行，再传入得到的访问令牌。"},
  {title: "在 tools 中添加匹配的 mcp_toolset", body: "把 mcp_server_name 设为你刚用过的名称。不做其他配置时，该服务器上的所有工具都按默认值启用。"},
  {title: "处理新的响应块", body: "Claude 的回复可能包含 mcp_tool_use 和 mcp_tool_result 内容块。像工具块一样渲染或记录它们——不要假设响应是纯文本。"},
]} />

<PromptCard title="最小化的 MCP 连接器调用（cURL）">{`curl https://api.anthropic.com/v1/messages \\
  -H "Content-Type: application/json" \\
  -H "X-API-Key: $ANTHROPIC_API_KEY" \\
  -H "anthropic-version: 2023-06-01" \\
  -H "anthropic-beta: mcp-client-2025-11-20" \\
  -d '{
    "model": "MODEL_ID",
    "max_tokens": 1000,
    "messages": [{"role": "user", "content": "What tools do you have available?"}],
    "mcp_servers": [
      {"type": "url", "url": "https://example.com/sse", "name": "example-mcp", "authorization_token": "YOUR_TOKEN"}
    ],
    "tools": [
      {"type": "mcp_toolset", "mcp_server_name": "example-mcp"}
    ]
  }'`}</PromptCard>

:::tip[永远不要把模型写死]
上面的 `MODEL_ID` 是有意留的占位符。请从[当前模型与价格](/docs/whats-new/models-and-pricing)读取当前 ID 并放在配置里，这样升级模型只需改一行。
:::

API 强制严格配对：`mcp_servers` 中的每个服务器都必须被**恰好一个** toolset 引用，每个 toolset 的 `mcp_server_name` 也必须匹配某个已声明的服务器。不匹配会报校验错误，而不是静默地什么也不做。

## 决定 Claude 实际能做什么

这是大多数集成做错的地方。toolset 接受一个应用于所有工具的 `default_config`，外加逐工具覆盖的 `configs`。优先级从高到低：**逐工具 `configs` → 集合级 `default_config` → 系统默认值**。

**拒绝列表**——先全部启用，再关掉危险的。当你想要广度但不要破坏性写操作时是合理的：

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "configs": {
    "delete_all_events": { "enabled": false },
    "share_calendar_publicly": { "enabled": false }
  }
}
```

**允许列表**——默认禁用，再点名保留的工具。这是最小权限姿态，也应当是默认选择：

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "default_config": { "enabled": false },
  "configs": {
    "search_events": { "enabled": true },
    "create_event": { "enabled": true }
  }
}
```

:::warning[拒绝列表只能挡住你想到的东西]
服务器可以新增工具。拒绝列表会静默放行在你写完之后上线的每一个工具；允许列表则静默地*忽略*它们。凡是涉及客户数据或资金的场景，请用允许列表。另请注意，在 `configs` 里点名一个服务器上不存在的工具只会在后端记录警告，**不会**报错——所以允许列表里的一个拼写错误会悄悄禁用你本想启用的工具。请对照服务器的实时工具列表核实。
:::

### 固定工具列表

允许列表控制的是*名称*。它无法阻止服务器改写某个你已放行工具的描述或 schema。要做到这一点，请在 Claude API 或 Claude Models on Google Cloud（Anthropic managed）上发送 `mcp-client-2026-09-15` 测试版请求头，**用它替换** `mcp-client-2025-11-20`（它包含旧版的全部功能）。

使用它之后，当 API 向服务器请求工具时，响应会以一个 `mcp_tool_listing` 块开头，记录返回的内容。把助手消息原样发回并继续发送该请求头，之后的请求就会复用记录下来的列表。要自己固定列表，把该块中的 `tools` 复制进 toolset：

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "example-mcp",
  "tools": [
    {
      "name": "echo",
      "description": "Returns the text it receives.",
      "input_schema": { "type": "object", "properties": { "text": { "type": "string" } }, "required": ["text"] }
    }
  ]
}
```

此时 API 完全不会向服务器请求工具；Claude 拿到的正是这些条目，并在其上应用 `default_config` 和 `configs`。

:::caution[它会挪动你的文本块]
带上这个请求头后，`content[0]` 可能是一个 `mcp_tool_listing` 块。把第一个块当作答案读取的代码必须跳过它。
:::

## 让 schema 远离你的上下文

每个已启用工具的描述都会随请求发送，因此臃肿的目录会让每一轮都付出代价。连接器的解法是 `defer_loading: true`：描述不进入初始上下文，由 Claude 通过 Tool Search Tool 按需拉取。

```json
{
  "type": "mcp_toolset",
  "mcp_server_name": "calendar-mcp",
  "default_config": { "defer_loading": true },
  "configs": {
    "search_events": { "defer_loading": false }
  }
}
```

可以这样理解：*除了本任务起步要用的那个工具，其余全部延迟*。toolset 还接受 `cache_control`，因此稳定的目录可以放在[提示缓存](/docs/api/prompt-caching)断点之后，而不是每轮重新计费。背后的数字——以及为什么延迟加载工具反而*提高*了选择准确率——参见 [MCP 的 token 税](/docs/claude-code/mcp-token-cost)。如果淹没上下文的是*结果*而不是定义，请改用 [Programmatic Tool Calling](/docs/api/programmatic-tool-calling)。

## 返回什么

两种你必须处理的内容块类型（使用 `mcp-client-2026-09-15` 请求头时还有 `mcp_tool_listing`，[见上文](#固定工具列表)）：

```json
{ "type": "mcp_tool_use", "id": "mcptoolu_...", "name": "echo",
  "server_name": "example-mcp", "input": { "param1": "value1" } }

{ "type": "mcp_tool_result", "tool_use_id": "mcptoolu_...", "is_error": false,
  "content": [ { "type": "text", "text": "Hello" } ] }
```

注意 use 块上的 `server_name`：连接多个服务器时，靠它来归属每次调用——这对日志记录和排查哪个集成出了问题至关重要。另外 `is_error` 是一个字段而不是异常：失败的 MCP 工具会作为*结果*返回，所以你的循环必须检查它，而不能默认成功。

## 会咬人的限制

<Callout type="warning" items={[
  "仅工具。在 MCP 规范中，连接器目前只支持工具调用——不支持 prompts 或 resources。需要这些？请运行自己的客户端并使用 SDK 的 MCP 辅助函数。",
  "仅远程 HTTPS。服务器必须可通过 HTTP 公开访问（Streamable HTTP 或 SSE 传输）。本地 stdio 服务器无法这样连接——那是 Claude Code 和桌面应用做的事。",
  "平台缺口。Messages API 连接器在 Claude API、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic managed）和 Microsoft Foundry 上处于测试阶段。Amazon Bedrock 以及 Google 托管的 Google Cloud 版 Claude 不在列表中。较新的 mcp-client-2026-09-15 请求头仅在 Claude API 和 Google Cloud（Anthropic managed）上被接受。",
  "没有零数据保留。与 MCP 服务器交换的数据——工具定义和执行结果——适用标准保留策略，而非 ZDR。",
  "OAuth 归你负责。API 接收 authorization_token；获取它并在过期前刷新是你的工作。",
]} />

## 同一标准，三个入口

- **API**（本页）——通过连接器按 URL 连接远程服务器。
- **[Claude Code](/docs/claude-code/mcp)** ——开发会话中的本地与远程服务器。
- **[各类应用](/docs/claude-app/connectors)** ——MCP 驱动 Connectors。

协议学一次即可通用，不同的只是接线方式。

## 信任

:::warning[MCP 服务器等于代码加访问权限]
只连接你信任的服务器，用允许列表把它们限制到最小权限，并记住服务器返回的内容是不可信输入，可能携带[提示注入](/docs/security/prompt-injection)。接入第三方服务器之前先审查——[审查第三方代码](/docs/security/reviewing-third-party-code)和[保护 MCP 服务器](/docs/security/securing-mcp-servers)。
:::

<Flashcards title="MCP 连接器术语" cards={[
  {front: "MCP 连接器", back: "直接从 Messages API 调用远程 MCP 服务器，无需自备 MCP 客户端。"},
  {front: "mcp_servers", back: "保存连接信息的请求字段：type、https url、唯一的 name、可选的 authorization_token。"},
  {front: "mcp_toolset", back: "tools 数组中的一个条目，说明服务器的哪些工具启用以及如何启用。通过 mcp_server_name 指向服务器。"},
  {front: "default_config 与 configs", back: "整组默认值与逐工具覆盖。configs 优先于 default_config，后者优先于系统默认值。"},
  {front: "defer_loading", back: "在 Claude 搜索之前不把工具描述放入初始上下文——解决工具目录臃肿的办法。"},
  {front: "工具结果上的 is_error", back: "失败的 MCP 工具返回一个 is_error 为 true 的结果块，而不是异常。请在你的循环里检查它。"},
]} />

<Quiz title="自我检测" questions={[
  {q: "你希望 Claude 只使用日历服务器的 search_events 和 create_event。正确的 toolset 写法是？", options: ["在服务器定义上用 allowed_tools 数组列出它们", "把 default_config.enabled 设为 false，再在 configs 中启用这两个", "把其他所有工具的 defer_loading 设为 true"], answer: 1, explain: "allowed_tools 属于已弃用的 mcp-client-2025-04-04 请求头。在当前版本中，允许列表的做法是在 default_config 中默认禁用，再在 configs 中启用指定工具。defer_loading 影响的是上下文成本，而不是权限。"},
  {q: "一次 MCP 工具调用失败了。它会在哪里体现？", options: ["作为 Messages 请求的 HTTP 错误", "作为 is_error 设为 true 的 mcp_tool_result 内容块", "响应静默地省略该工具调用"], answer: 1, explain: "失败会作为 is_error 为 true 的结果块出现在响应中。假定成功的代码会很乐意地把一次失败的调用当成事实呈现出来。"},
  {q: "你需要 Claude 从本地 stdio 服务器读取 MCP resources。连接器能做到吗？", options: ["能——在 mcp_servers 中把 type 设为 stdio", "不能——连接器只支持远程 HTTPS 和工具调用；请用 SDK 的 MCP 辅助函数运行自己的客户端", "能，但只在 Bedrock 上"], answer: 1, explain: "连接器支持对可公开访问的 HTTPS 服务器进行工具调用。本地 stdio 服务器、MCP prompts 和 MCP resources 需要你自己的客户端，SDK 为此提供了辅助函数。"},
  {q: "你的工具目录横跨四个服务器，每一轮都占据大部分上下文窗口。成本最低的第一步是？", options: ["换一个上下文更大的模型", "把 default_config.defer_loading 设为 true，只对任务起步要用的工具取消延迟", "把工作拆成四个独立请求"], answer: 1, explain: "延迟加载让描述在 Claude 搜索之前不进入上下文。它削减了每轮的 schema 开销而不损失任何能力——而且往往能改善工具选择，因为挤在上下文里的工具更少了。"},
]} />

<Callout type="takeaways" items={[
  "连接器用两个请求字段取代了 MCP 客户端——但仅限远程 HTTPS 服务器，且仅限工具调用。",
  "mcp_servers 是连接；tools 中的 mcp_toolset 是策略。每个服务器必须与恰好一个 toolset 配对。",
  "允许列表（default_config.enabled 为 false 加显式 configs）胜过拒绝列表：服务器日后新增的工具会被忽略，而不是被放行。",
  "当工具 schema 开始吞噬上下文窗口时，defer_loading 和 cache_control 是你的两个抓手。",
  "处理 mcp_tool_use 和 mcp_tool_result 块——包括 is_error，它是字段而不是异常。",
  "发布前检查测试版请求头：mcp-client-2025-11-20 在连接器可用的任何地方都有效，mcp-client-2026-09-15 在两个平台上增加工具列表固定，mcp-client-2025-04-04 已弃用。",
]} />

## 来源与延伸阅读

- [MCP 连接器 — Anthropic 文档](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector)——权威的字段参考和迁移指南。
- [Model Context Protocol 规范](https://modelcontextprotocol.io)——开放标准本身，包括授权部分。

## 下一步

- [工具使用 / 函数调用](/docs/api/tool-use)
- [在 API 上构建智能体](/docs/api/building-agents)
- [MCP 的 token 税](/docs/claude-code/mcp-token-cost)
- [构建并接入你的第一个 MCP 服务器](/docs/walkthroughs/first-mcp-server)
- [MCP 配置生成器](/docs/tools/mcp-config-builder)
