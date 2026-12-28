# Claude Code 故障排查

> Source: https://derob98.github.io/ailmanac/zh-Hans/docs/claude-code/troubleshooting · AILmanac (CC BY 4.0) · last verified 2026-12-21

从症状到修复：卡死、内存过高、搜索失效、压缩抖动和终端乱码。

<LevelBadge level="intermediate" />

<Callout type="objectives" items={["借助症状表，一步把任何 Claude Code 问题引到对应的修复方法", "在动手调试之前，先运行能解决大多数配置问题的两条诊断命令", "分清真正的原因是插件、MCP 服务器还是钩子", "修复四种典型的运行时故障：内存过高、卡死、压缩抖动，以及搜索什么都找不到", "在提交 bug 报告之前收集正确的证据"]} />

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
本页的命令、标志和环境变量均已对照 Claude Code 官方故障排查文档核实。诊断功能会随版本变化——依赖某个确切标志之前，请先到官方文档确认。
</VerifyNote>

## 核心思路

几乎所有 Claude Code 问题都属于两类之一，而且修复方式完全不同：

- **你的配置有问题** —— 某个插件、MCP 服务器、钩子、设置文件，或缺失的二进制文件。修复靠*配置*。
- **会话负担过重** —— 上下文窗口已满、某个巨大文件撑爆了内存、终端无法渲染。修复靠*整理*。

猜自己属于哪一类，往往会白白耗掉一个下午。下面的表格让你不用猜。

:::tip[另一种"奇怪"？]
本页讲的是**工具**出问题——无法启动、卡死、搜索什么都找不到。如果出问题的是**模型**——编造了事实、忘了指令、拒绝了合理的请求——那是另一页：[Claude 为什么会这样做？](/docs/contribute/troubleshooting)
:::

## 从这里开始：症状 → 去哪里

找到你的症状，不用读页面的其余部分。

| 症状 | 前往 |
|---|---|
| `command not found`、安装失败、`EACCES`、PATH 或 TLS 错误 | [官方：安装与登录](https://code.claude.com/docs/en/troubleshoot-install) |
| 登录循环、OAuth 错误、`403 Forbidden`、"organization disabled" | [官方：登录与身份验证](https://code.claude.com/docs/en/troubleshoot-install#login-and-authentication) |
| 设置不生效、钩子不触发、MCP 服务器不加载 | 下方的[隔离你的配置](#隔离你的配置) |
| `API Error: 5xx`、`529 Overloaded`、`429`、验证错误 | [错误与速率限制](/docs/api/errors-and-rate-limits) |
| `model not found` / "you may not have access to it" | [当前模型与定价](/docs/whats-new/models-and-pricing) |
| VS Code 或 JetBrains 检测不到 Claude | [IDE 集成](/docs/claude-code/ide-integrations) |
| CPU 或内存占用高 | 下方的[内存与 CPU](#内存与-cpu) |
| 卡死、冻结、无响应 | 下方的[卡死与冻结](#卡死与冻结) |
| `Autocompact is thrashing` | 下方的[压缩抖动](#压缩抖动) |
| 搜索、`@file`、代理或技能找不到文件 | 下方的[搜索什么都找不到](#搜索什么都找不到) |
| IDE 终端中出现方块、拖影或错误字形 | 下方的[终端文字乱码](#终端文字乱码) |

## 最先运行的两条命令

在动手调试之前，先运行内置检查。它会诊断你的安装、设置、扩展和上下文使用情况，并在你确认后应用它能做的修复。

<Steps items={[{title: "在会话内运行检查", body: "/doctor（别名 /checkup）会检查你的安装、设置、扩展和上下文使用情况，然后提出可应用的修复。仅此一步就能解决大多数配置问题。"}, {title: "如果 Claude Code 根本无法启动，就从 shell 运行", body: "claude doctor 在会话之外执行同样的检查，因此损坏的配置不会阻止用来诊断它的工具。"}, {title: "如果问题像是工具或连接器引起的，单独检查 MCP", body: "/mcp 会显示每个已配置 MCP 服务器的实时状态——这是判断服务器是加载失败而不是行为异常的最快方式。"}]} />

<PromptCard title="诊断损坏的配置">{`# inside a session
/doctor

# if the session won't start at all
claude doctor

# check MCP server status
/mcp`}</PromptCard>

## 隔离你的配置

如果设置不生效、钩子不触发，或者只是感觉*不对劲*，问题从来不是"什么坏了"，而是**你的哪个自定义项坏了**。回答它的办法是一次性移除全部自定义项。

`--safe-mode` 在禁用所有自定义项的情况下启动 Claude Code：没有插件、没有 MCP 服务器、没有钩子。

<PromptCard title="用干净的配置测试">{`claude --safe-mode`}</PromptCard>

这会给你一个清晰的二元结果：

```mermaid
flowchart TD
  A[Problem appears in normal mode] --> B{Still there in --safe-mode?}
  B -->|Yes| C[Not your config.<br/>It's Claude Code, the model, or your environment]
  B -->|No| D[One of your customizations causes it.<br/>Re-enable them one at a time]
  D --> E[Plugin? MCP server? Hook?]
```

一旦确定是自定义项的问题，就用二分法：分组重新启用，直到问题再次出现。按成为元凶的大致频率，嫌疑对象依次是 [MCP 服务器](/docs/claude-code/mcp)、[钩子](/docs/claude-code/hooks)、[插件](/docs/claude-code/plugins-marketplaces)和[设置](/docs/claude-code/settings)。

<Callout type="tip" items={["--safe-mode 不仅适用于彻底损坏，对于莫名其妙的变慢也是正确的第一步。话痨型的 MCP 服务器是这两种问题都很常见的原因。"]} />

## 内存与 CPU

Claude Code 能在大多数环境中运行，但在大型代码库上可能消耗相当多的资源。请按顺序处理——它们是按成本从低到高排列的。

<Steps items={[{title: "定期压缩", body: "运行 /compact 来缩小上下文。臃肿的上下文窗口是会话变重的最常见原因。参见 /docs/claude-code/context-management。"}, {title: "在大任务之间重启", body: "切换到无关工作时，关闭并重启 Claude Code，而不是让一个进程累积一下午的状态。"}, {title: "隐藏大型构建目录", body: "把构建产物、缓存和第三方依赖加入 .gitignore，让它们从一开始就不会进入搜索或读取。"}, {title: "排除你的自定义项", body: "用 claude --safe-mode 重启。如果占用下降，源头就是某个插件、MCP 服务器或钩子——由此开始二分排查。"}, {title: "如果内存仍然很高，就收集证据", body: "运行 /heapdump，把 JavaScript 堆快照和内存明细写入 ~/Desktop（在没有 Desktop 文件夹的 Linux 上写入主目录）。它在命令菜单中是隐藏的，所以请输入完整名称。"}]} />

如果会话的堆超过 2.5GB，Claude Code 会显示严重的内存使用警告。修复办法是重启并运行 `claude --continue`，它会在新进程中恢复对话；在非全屏渲染下，`/compact` 同样能释放内存。当用量降回 2.5GB 以下，警告就会消失。

`/heapdump` 的明细会报告常驻内存大小、JS 堆、数组缓冲区和未归类的原生内存。这种划分才是有用的部分：它告诉你增长发生在 JavaScript 对象里，还是更底层的原生代码里。要查看是什么让内存一直被占用，请在 Chrome DevTools 的 **Memory → Load** 中打开 `.heapsnapshot` 文件。

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
`/heapdump` 会把 `<session-id>.heapsnapshot` 和 `<session-id>-diagnostics.json` 写入 `~/Desktop`，在没有 Desktop 文件夹的 Linux 系统上回退到主目录。报告内存问题时，**只**附上 `-diagnostics.json` 文件：`.heapsnapshot` 包含进程中的每一个字符串，包括你的完整对话和凭据，所以绝不要把它发到公开的 issue 里。
</VerifyNote>

## 卡死与冻结

如果 Claude Code 不再响应：

<Steps items={[{title: "取消当前操作", body: "按 Ctrl+C。它会中止正在运行的内容，但不会终止会话。"}, {title: "如果仍然无响应，就关掉终端", body: "关闭终端并重新启动。这听起来很粗暴，其实不然。"}, {title: "从中断处继续", body: "在同一个目录下运行 claude --resume。重启不会丢失你的对话——对话记录在进程结束后依然保留。"}]} />

<Callout type="tip" items={["担心丢失长对话，是人们宁愿干等卡死而不去关闭的原因。别这样——在同一个目录运行 claude --resume 就能把会话找回来。"]} />

## 压缩抖动

这个错误看起来吓人，其实是一种*保护*：

```
Autocompact is thrashing: the context refilled to the limit...
```

它的意思是自动压缩**成功了**——然后某个文件或工具输出立刻又把整个上下文窗口填满，连续好几次。Claude Code 会停止重试，而不是在毫无进展的循环里白白消耗 API 调用。

原因几乎总是某个过大的东西被整个读入。请选择与你的情况相符的修复：

| 情况 | 修复 |
|---|---|
| 问题出在一个巨大的文件上 | 让 Claude 只读取某个行范围或某个函数，而不是整个文件 |
| 上下文里有一段不再需要的大输出 | 用能丢弃它的聚焦方向运行 `/compact` |
| 这次大读取确实有必要 | 把它交给[子代理](/docs/claude-code/subagents)，让它占用单独的上下文窗口 |
| 在 1M 上下文的模型上，`/autocompact` 显示 `auto (400k tokens)` | 运行 `/autocompact 1M` 来扩大自动压缩窗口，然后重新发送你的提示词 |
| 之前的对话已经不重要了 | `/clear` |

<PromptCard title="用丢弃冗余内容的聚焦方向压缩">{`/compact keep only the plan and the diff`}</PromptCard>

子代理这个选项是人们最容易忘记的，也往往是最好的：子代理在*它自己的*上下文中读取巨大的文件，只把结论返回给你的上下文。参见[上下文管理](/docs/claude-code/context-management)和[子代理](/docs/claude-code/subagents)。

## 搜索什么都找不到

如果搜索工具、`@file` 提及、自定义代理或自定义技能找不到你确定存在的文件，多半是内置的 `ripgrep` 二进制文件无法在你的系统上运行。修复办法是安装你所在平台自己的 `ripgrep`，并告诉 Claude Code 使用它。

<Steps items={[{title: "为你的平台安装 ripgrep", body: "macOS: brew install ripgrep — Ubuntu/Debian: sudo apt install ripgrep — Alpine: apk add ripgrep — Arch: pacman -S ripgrep — Windows: winget install BurntSushi.ripgrep.MSVC"}, {title: "告诉 Claude Code 不要再使用内置二进制文件", body: "在环境中设置 USE_BUILTIN_RIPGREP=0。没有这一步，安装 ripgrep 不会有任何改变。"}, {title: "验证", body: "重新运行之前失败的搜索或 @file 提及。如果仍然为空，运行 /doctor。"}]} />

<PromptCard title="在 macOS 上修复搜索">{`brew install ripgrep
export USE_BUILTIN_RIPGREP=0`}</PromptCard>

### WSL 的例外情况

在 WSL 上，搜索结果不完整通常**不是**二进制文件坏了。跨越 Windows/Linux 文件系统边界读取会带来磁盘性能损耗，因此搜索返回的匹配项比预期少。搜索仍然在工作——只是产出不足。

<Callout type="warning" items={["在 WSL 上，即使结果不完整，claude doctor 也会报告搜索正常。检查全绿并不能排除这种情况——这恰恰是它难以诊断的原因。"]} />

有三条出路，按推荐程度排序：把项目移到 Linux 文件系统（`/home/`）而不是 `/mnt/c/`；直接在 Windows 上原生运行 Claude Code，而不是通过 WSL；或者缩小搜索范围，让扫描的文件更少——"在 auth-service 包中搜索 JWT 验证逻辑"比"找出认证代码"更有效。

## 终端文字乱码

在 VS Code、Cursor 或 Devin Desktop 的集成终端里，字符显示为方块、拖影或错误字形，这是 **GPU 渲染器**的问题，而不是字体或编码问题。

<PromptCard title="修复 IDE 终端中的乱码字形">{`/terminal-setup`}</PromptCard>

它会把 `terminal.integrated.gpuAcceleration` 设为 `"off"`。你也可以在编辑器设置里手动设置并重新加载窗口——效果相同。

## 大表格被截断

超过 200 行的 Markdown 表格会显示前 200 行，后面跟一行 `… N more rows not shown`。这**只是显示上限**——完整的表格仍然在对话中，`/copy` 会复制每一行。对于大到无法在终端里阅读的表格，请让 Claude 把它写入文件。

<VerifyNote lastVerified="2026-12-21" source="https://code.claude.com/docs/en/troubleshooting">
200 行的显示上限在 Claude Code v2.1.208 中引入。在此之前，每一行都会被渲染，因此恢复包含超大表格的会话时，重新渲染可能会卡住。
</VerifyNote>

## 提交一份好的 bug 报告

如果这里没有符合的情况，就去报告——但要带上证据。只写"很慢"的报告毫无用处；附有 `/heapdump` 明细和 `--safe-mode` 结果的报告才会被修复。

<Steps items={[{title: "运行 /doctor 和 /mcp", body: "记录检查结果，以及实际加载了哪些 MCP 服务器。报告的 bug 有一半在这里就能得到答案。"}, {title: "记录 --safe-mode 是否改变了什么", body: "这一条事实能告诉维护者该去查 Claude Code 还是你的自定义项。它是你报告里最有价值的一行。"}, {title: "为资源问题附上产物", body: "对于内存问题，只附上 /heapdump 写出的 -diagnostics.json 文件。请把 .heapsnapshot 保密：它包含你的完整对话以及内存中的所有凭据。"}, {title: "提交", body: "在 Claude Code 中使用 /feedback 直接向 Anthropic 报告，或先到 github.com/anthropics/claude-code 查看是否已有已知问题。"}]} />

<Callout type="takeaways" items={["先运行 /doctor（别名 /checkup）——如果会话无法启动，就从 shell 运行 claude doctor。它会诊断安装、设置、扩展和上下文使用情况，并能应用修复。", "claude --safe-mode 一次性禁用所有自定义项。问题在其中是否依然存在，是你能收集到的信息量最大的一条事实。", "内存过高：/compact、在任务之间重启、把构建目录加入 .gitignore，然后 --safe-mode，最后用 /heapdump 收集证据。", "卡死并不意味着对话丢失——Ctrl+C，然后重启终端，再在同一目录运行 claude --resume。", "自动压缩抖动意味着某次过大的读取把窗口重新填满。分块读取、带聚焦方向 /compact，或把读取委托给子代理。", "搜索找不到东西通常说明内置的 ripgrep 无法运行：安装你所在平台的 ripgrep，并且设置 USE_BUILTIN_RIPGREP=0。在 WSL 上则是文件系统边界的性能损耗——而且 claude doctor 仍会报告搜索正常。"]} />

<Quiz title="自我检测" questions={[{q: "钩子不触发，设置似乎被忽略了。最能提供信息的尝试是什么？", options: ["重新安装 Claude Code", "运行 claude --safe-mode，看看问题是否依然存在", "删除你的 CLAUDE.md"], answer: 1, explain: "--safe-mode 一次性禁用所有自定义项。如果问题消失，就是你的某个插件、MCP 服务器或钩子造成的，可以用二分法排查。如果问题依然存在，说明原因不在你的配置——知道这一点同样有用。"}, {q: "Claude Code 在任务中途卡死，Ctrl+C 也没用。你关闭了终端。你的对话会怎样？", options: ["丢失——这就是为什么应该干等卡死过去", "保留——在同一个目录运行 claude --resume", "只有事先运行过 /compact 才会保存"], answer: 1, explain: "重启不会丢失你的对话。在同一个目录运行 claude --resume 即可接着会话继续。担心丢失对话记录，正是人们不必要地干等卡死的原因。"}, {q: "你看到 'Autocompact is thrashing: the context refilled to the limit...'。实际发生了什么？", options: ["压缩失败，上下文已损坏", "压缩成功了，但某个文件或工具输出立刻又连续多次把窗口填满", "你的套餐用完了 token"], answer: 1, explain: "压缩成功了——随后某个过大的东西反复填满上下文。Claude Code 会停止重试，以免在没有进展的循环里白白消耗 API 调用。修复过大的读取：分块读取、带聚焦方向 /compact，或把它交给子代理。"}, {q: "因为 @file 提及什么都找不到，你用 brew 安装了 ripgrep，但搜索仍然坏着。你漏掉了什么？", options: ["需要重启机器", "还必须设置 USE_BUILTIN_RIPGREP=0，让 Claude Code 使用你的二进制文件而不是内置的", "brew 装的版本不对——改用 apt"], answer: 1, explain: "单单安装 ripgrep 不会有任何改变。你必须在环境中设置 USE_BUILTIN_RIPGREP=0，告诉 Claude Code 使用你平台的二进制文件，而不是无法运行的内置文件。"}, {q: "在 WSL 上，搜索返回的匹配项比预期少，但 claude doctor 报告搜索正常。这是怎么回事？", options: ["doctor 在撒谎——ripgrep 二进制文件坏了", "跨 Windows/Linux 文件系统边界读取带来磁盘性能损耗，因此搜索虽然在运行却产出不足", "你的项目太大，无法建立索引"], answer: 1, explain: "在 WSL 上，跨文件系统的读取损耗使搜索返回的结果少于原生文件系统。它仍然在工作，所以 doctor 报告搜索正常——这正是它难以察觉的原因。把项目移到 /home/、在 Windows 上原生运行，或者提交更窄的搜索。"}]} />

## 下一步

- [claude CLI：会改变结果的标志](/docs/claude-code/cli-flags) —— `--safe-mode`、`--bare` 和 `--restricted` 有何不同，各自隔离什么
- [Claude 为什么会这样做？](/docs/contribute/troubleshooting) —— 排查*模型*的行为，而不是工具
- [上下文管理](/docs/claude-code/context-management) —— `/compact` 与 `/clear` 的区别，以及如何保持会话精简
- [错误与速率限制](/docs/api/errors-and-rate-limits) —— API 上的 `429`、`529` 和重试策略
- [MCP 的 token 成本](/docs/claude-code/mcp-token-cost) —— 当某个已连接的服务器悄悄成为问题时
