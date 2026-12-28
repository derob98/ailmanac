# Claude Fable 5.2：迁移实战指南

> Source: https://derob98.github.io/ailmanac/zh-Hans/docs/models/fable-5-2-field-guide · AILmanac (CC BY 4.0) · last verified 2026-11-10

Anthropic 于 2026 年 11 月 9 日发布了 Claude Fable 5.2 和 Mythos 5.2——这是第一个比所取代的模型更便宜的 Claude 旗舰小版本（$8/$40，降价 20%）。四项破坏性变更、现在对所有账户生效的前缀检查、不再起作用的提示词写法，以及一张官方基准表，其中有两行被媒体报道漏掉了。

<LevelBadge level="intermediate" />

**2026 年 11 月 9 日**，Anthropic 发布了 **Claude Fable 5.2**（`claude-fable-5-2`）及其需要验证才能使用的孪生模型 **Claude Mythos 5.2**（`claude-mythos-5-2`）。有一点让这次发布在结构上不同于以往所有 Claude 旗舰：**它比所取代的模型更便宜。** Fable 5.1 每百万输入 token 收费 $10、每百万输出 token 收费 $50；Fable 5.2 收费 **$8 和 $40**——降价 20%——同时输出生成速度最高提升 30%。

这是容易的一半。难的一半是：这次发布中影响最大的变更**不是**新功能，而且它最可能让正常运行的集成挂掉：thinking 块的前缀检查，在 Fable 5.1 上只对 2026 年 8 月 31 日及之后创建的账户报错，**现在对每个账户都生效**。编辑对话历史的代码，在老账户上已经平稳运行了两个月。换了模型 ID 之后，它会返回 400。

本页是迁移实战指南：哪些会出问题、降价能带来什么又不能带来什么、哪些提示词行需要删掉，以及如何诚实地解读 Anthropic 的发布基准。

<Callout type="objectives" items={[
  "用你自己的代码逐项检查四项破坏性变更，从刚刚扩展到所有账户的前缀检查开始",
  "弄清 20% 降价改变了什么、没有改变什么——以及快速模式在什么情况下值得付 2 倍价格",
  "删掉悄悄失效的提示词行，包括“直接回答，不要深思”",
  "使用能让模型合并重复代码的频率提高约五倍的“归属”句子——并了解它的代价",
  "阅读 Anthropic 自己的基准表，包括 Fable 5.2 并未获胜的两行",
  "在 Fable 5.2、Opus 5.5 和留在 Fable 5.1 之间做出决定，然后按顺序执行迁移",
]} />

<VerifyNote lastVerified="2026-11-10" source="https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2">
模型 ID、规格、四项破坏性变更、定价、快速模式费率、effort 指南、拒绝类别、回退目标、保留状态和可用性均来自 Anthropic 官方文档：["What's new in Claude Fable 5.2"](https://platform.claude.com/docs/en/models/fable-5-2/whats-new-fable-5-2)、[迁移指南](https://platform.claude.com/docs/en/models/fable-5-2/migration-guide)、[模型概览](https://platform.claude.com/docs/en/models/overview)和 [Prompting Claude Fable 5.2](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2)，均于 2026 年 11 月 10 日阅读。基准数字和“同一个底层模型”的说法是 Anthropic 在[发布公告](https://www.anthropic.com/claude-fable-and-mythos-5-2)中自己给出的。以百分比引用的行为发现是 Anthropic 已发布的内部测试结果，不是独立测量。Beta 请求头的形式可能变化——上线前请重新核对。实时模型表见[当前模型与定价](/docs/whats-new/models-and-pricing)。
</VerifyNote>

## 一段话版本

Fable 5.2 是 [Fable 5.1](/docs/models/fable-5-1-field-guide) 的继任者，仍是 Opus 之上的 Mythos 级别，上下文同为 100 万 token，最大输出同为 128K，分词器相同（Opus 4.7 引入的那个），自适应 thinking 同样始终开启，同样是带内的 `stop_reason: "refusal"` 行为，同样要求 30 天保留且不提供 ZDR。Anthropic 的建议不变：**先从当前的 Opus 开始**——Opus 5.5——只有在“你用更高 effort 的 Claude Opus 模型做的评估仍达不到要求”时才选用 Fable 5.2。新增的是：降价 20%、输出最高快 30%、可选的快速模式（token 速率 2.5 倍、价格 2 倍）、四项破坏性变更，以及一组提示词方面的变化——这些变化让你现有系统提示词里的若干行要么没用，要么白白花钱。

## 四项破坏性变更

每一项都是 400，而不是悄悄变差。请按这个顺序处理——第一项会坑到什么都没做错的人。

### 1. 前缀检查现在对每个账户生效

这是需要读两遍的变更。Fable 5.2 的每个 thinking 块都会记录它之前所有内容的状态：`system` 提示词、`tools` 数组，以及之前的每条消息。只要其中任何一项发生变化后你再把 thinking 块发回去，API 就会拒绝请求：

```text
The block is bound to a different conversation
```

在 **Fable 5.1** 上，这个 400 只在 **2026 年 8 月 31 日及之后**创建的账户上触发。在 **Fable 5.2 上，无论账户多老，每个账户都会触发。**（Mythos 5.1 在 Claude API 上本来就是这样，所以如果你从 Mythos 迁移，这一部分对你不是变化。）

后果具体而讨厌：重写历史的框架——在较早的轮次里注入提醒、裁剪旧消息、会话中途更换系统提示词、对任何内容重新排序——在那个日期之前创建的账户上一直没报错。一换模型 ID 就开始失败，而且这种失败看起来像是新模型的退化，而不是你自己代码里的潜在缺陷。

:::danger[即使 Fable 5.1 从没对你报过错，也要测试]
“今天能跑”不是证据。如果你的代码自己构造 `messages` 数组，在 Fable 5.1 上没出现这个错误，可能只意味着你的账户早于 2026 年 8 月 31 日。切换之前就做测试，而不是之后。
:::

只要**同时**满足以下条件，你无需任何改动就是安全的：整个对话中 `system` 和 `tools` 保持不变；你的代码只对 `messages` 做*追加*；每个助手轮次都原样发回 API 返回的内容，每个块的顺序都保持原样。如果由 Claude Code、claude.ai、Claude Managed Agents 或 Claude Agent SDK 来构造你的请求，你同样安全——此时迁移就只是换一个模型 ID。

如果你需要在修好编辑逻辑之前先上线，权宜之计是发送 `thinking-binding-controls-2026-08-01` beta 请求头，并把 `thinking.block_binding.prefix_mismatch_behavior` 设为 `"drop_block"`。这样请求会成功，每个被丢弃的块会列在顶层 `input_transformations` 数组中。请把它当作权宜之计而不是常规设置：Anthropic 自己的测试发现，当每一轮都丢弃之前的 thinking 时，模型会**从头重新思考，并使用更多输出 token**。依赖它之前，先在你自己的任务上测量。

持久的修复方案是只追加的工具集：用[对话中途的系统消息](/docs/api/mid-conversation-system-messages)来改变指令，用限定在单轮的系统消息做每轮提醒，用压缩或上下文编辑来缩短历史——具体来说，是摘要之后**不**保留任何更早轮次的压缩。

### 2. Fable 5.2 的 thinking 块是单向门

Fable 5.2 和 Mythos 5.2 能读彼此的 thinking 块，也能读 Opus 5.5、Sonnet 5.5、Haiku 5.5、Fable 5.1、Mythos 5.1、Opus 5、Fable 5、Mythos 5 以及更早的 Opus/Sonnet/Haiku 模型的块。**没有其他模型能读它们的块。**

所以把对话迁*入* Fable 5.2 会保留其推理；把它迁*出*则会丢失在那里运行的每一轮的推理——包括 Opus 5.5、Fable 5.1，以及 Fable 5.2 自己的两个回退目标 Opus 4.8 和 Opus 5。如果你运行路由器、降本降级或服务端拒绝回退，这是实实在在的行为变化，而不是理论上的。

失败方式是静默的：API 在模型看到之前丢弃无法读取的块，请求成功，被丢弃的块不计费。只有发送 `thinking-binding-controls-2026-08-01` 请求头并读取 `input_transformations` 才能看到。

在模型绑定之外还有第二重绑定：**Fable 5.2 的 thinking 块只在产生它们的账户中有效**，或在与之关联的账户中有效。另一个账户的请求会成功，块被静默丢弃，带上 beta 请求头时会报告为 `reason: "organization_binding_mismatch"`。如果你在不同环境之间搬运对话记录，这一点很重要。

### 3. 在 Bedrock 之外，`computer_20251124` 已被移除

Fable 5.1 以两种方式接受计算机使用：`computer_toolset_20260801` 工具集，以及在 `computer-use-2025-11-24` beta 请求头之后的旧工具 `computer_20251124`。Fable 5.2 和 Mythos 5.2 **只支持工具集**。在除 **Amazon Bedrock** 之外的所有平台上声明 `computer_20251124` 都会返回 400 `invalid_request_error`，而在 Bedrock 上旧工具仍照常工作。

如果你跨平台运行，这个 Bedrock 例外值得记住：同一个请求体可能在 Bedrock 上有效，而在 Claude API 上无效。

### 4. Fable 5.2 执行者需要 Fable 5.2 或 Mythos 5.2 顾问

使用 beta 版的[顾问工具](/docs/api/tool-use)时，顾问的能力必须至少与执行者相当。Fable 5.2 或 Mythos 5.2 执行者**只**接受 `claude-fable-5-2` 或 `claude-mythos-5-2` 作为顾问——任何其他值，包括 Fable 5.1 和 Mythos 5.1，都会返回 400。

这里有个顺序陷阱，会咬你一次并让你困惑一小时。更改顾问的 `model` **就是对 `tools` 的编辑**，因此会触发破坏性变更 #1。所以请在**新对话**中更改顾问，而不是在已有对话进行到一半时改。如果你只想升级顾问而保留当前执行者，就设为 `claude-fable-5-2`：所有执行者模型都接受它。

如果你的代码要读取建议文本而不只是原样传递，还有一个细节：Fable 5.2 顾问返回的建议是**加密的**。

<Callout type="info" items={[
  "有两条规则在 5.2 中并不新，但仍是最常见的 400：自适应 thinking 始终开启（thinking.type 为带 budget_tokens 的 'enabled' 或 'disabled' 都会返回 400），而强制 tool_choice（'any' 或指定工具）也会返回 400。如果你从 Fable 5.1、Mythos 5.1 或 Opus 5.5 迁移，这两条你已经处理过。如果你从 Opus 5 或更早的版本迁移，这两条对你都是破坏性变更。",
]} />

## 按顺序迁移

Anthropic 公布了明确的顺序。请照着做——其中几步相互影响，乱序执行意味着重新测试。

<Steps items={[
  {title: "替换模型 ID", body: "把 model 设为 claude-fable-5-2（或 claude-mythos-5-2）。如果由 Claude Code、claude.ai、Managed Agents 或 Agent SDK 构造你的请求，就完成了——到此为止。Claude Code 为代码库提供了 /claude-api migrate 快捷命令。"},
  {title: "显式把 effort 设为 high，然后扫描", body: "high 是 API 默认值。仍然要显式设置，这样将来默认值变化也不会影响你，然后在 medium 和 xhigh 上也跑一遍评估。不要沿用你在 Fable 5.1 或 Opus 5.5 上调好的档位——档位按模型重新校准，同一个词意味着不同程度的思考。"},
  {title: "测试你的代码是否编辑历史", body: "如果你的代码自己构造 messages 数组，即使 Fable 5.1 从未对你的账户返回过该错误，也要运行前缀检查测试。这是人们会跳过的一步，因为生产环境看起来一切正常。"},
  {title: "审计每一次模型切换", body: "找出路由器、回退或降本降级在模型之间转移对话的每个位置。除 Mythos 5.2 之外的每个模型都会丢弃 Fable 5.2 的 thinking 块——包括 Opus 5.5 和 Fable 5.1。"},
  {title: "把计算机使用迁移到工具集", body: "除 Bedrock 外，在所有地方把 computer_20251124 替换为 computer_toolset_20260801；Bedrock 上旧工具仍可用。"},
  {title: "在新对话中更新顾问", body: "把顾问工具的 model 设为 claude-fable-5-2 或 claude-mythos-5-2。由于这会编辑 tools，请新开对话，而不是在会话中途更改。"},
  {title: "在相信评估之前先读你的提示词", body: "打开你的系统提示词、skills、agent 文件、记忆文件和框架文本，删除或重新测试下一节中的那些行。其中几行现在白白消耗 token，还有一行会让行为朝你多半不想要的方向变化。"},
  {title: "运行你最长的 agent 任务，留意五种具体行为", body: "模型过早停下、索要不必要的批准、变得沉默、委派超出任务所需，或在你想重构的地方往现有代码上叠加。一次只应用一个修复，并衡量其 token 成本。"},
]} />

## 现在应该删掉的提示词行

这一节常被跳过，不该跳。Anthropic 记录了几条为早期模型编写的指令，在 Fable 5.2 上要么失效，要么现在会让你多花钱。

**“直接回答，不要深思”不再起作用。** Fable 5.1 通常会遵守这样的话。在 Anthropic 的测试中，它**无法阻止 Fable 5.2 在 `medium` 及以上 effort 时思考**——而在 `high` 及以上，模型几乎每次回复前都会思考，包括对一声问候的回复。解决办法不是更好的措辞，而是**为这些轮次使用更低的 effort 档位**。删掉那一行，转动旋钮。

**写进提示词里的 token 预算正在让你花钱。** 有些框架会在提示词中告诉模型任务可以使用多少 token、还剩多少。在 Anthropic 对 `high` 和 `xhigh` 编码任务的测试中，**去掉较大的预算在性能相当的前提下降低了成本**。（这里说的是*你提示词中的文字*，而不是 API 的 beta 任务预算功能，测试并未涉及后者。）

**常驻的委派指令。** 把工作推给子 agent 的行会在系统提示词、skills 和 agent 文件中不断积累。在提示词鼓励委派的框架里，Fable 5.2 很乐于委派，而 Anthropic 指出子 agent 可能占一次会话成本的很大一部分。迁移前先读这些文件，并检查你的框架默认让子 agent 跑在哪个模型上。

**严格的文风限制会让文字生硬。** Fable 5.2 紧跟文风规则，所以像“每句一条指令，不超过 20 个词”这样的规则现在会被执行得足够字面，以至于有损文字质量。

**Opus 5.5 指南里的“把这个答案视为已完成”那几行。** 这两句话确实会减少 Fable 5.2 在 `high` effort 下对后续问题的思考——而在 Anthropic 的测试中，它们也让模型**远不愿意指出自己先前回答中的错误。** 在大多数应用里这是个糟糕的交易。凡是希望模型继续复查自己工作的地方，就别用。

**不断累积的谨慎规则。** 这一点很微妙，与 5.2 多么紧密地遵循指令有关。只要上下文会延续——记忆文件、笔记、指令文件、agent 之间的消息——谨慎的规则就会堆积，有些还是模型自己写的。Anthropic 的数字：在有十几条来自早先会话的笔记（其中一条说永不重试）时，模型在工具繁忙后重试的比例约为**十次中的四次，而没有这些笔记时几乎每次都重试**。上下文中一个审阅 agent 的“遇到第一个错误就停止”，就足以让 Fable 5.2 在约三分之一的尝试中不再重试，而在同样的设置下 **Fable 5.1 和 Opus 5.5 都会重试**。

真正管用的办法违反直觉：**把例外写进规则本身**，而不是另加一行来授予例外。在一条光秃秃的“绝不”规则下，即使负责人已经批准了该步骤，模型采取这一步的比例也只有约**十次中的一次**；另加一行说明已批准的步骤可以放行，几乎没有改变；把规则本身改写成先取得放行，则提高到约**十次中的九次**。

## 值回 token 的两处提示词补充

### 完成整个任务

Fable 5.2 有时会在工作完成之前就结束一轮——以一份剩余事项清单、一个继续下去的提议收尾，或在超时这类普通障碍前停下。在 `low` 和 `medium` effort 下更常发生。Anthropic 为此公布了系统提示词文本，并给出了它在某款 agent 编码产品的回放会话中（`medium` effort）的实测效果：**以仍有可做的工作而结束的会话减少了约一半**，代价是输出 token 增加约 **30%**。

<PromptCard title="完成整个任务——系统提示词补充">
{`# Finishing work
Please avoid stopping while you still owe work the user asked for. Be persistent and do not stop unless needed.

While status notes are welcome, as is clarifying with the user on open decisions, carry on with work that does not depend on the user's answer without unnecessary stops.

If you notice yourself inviting the user to redirect you or offering to wait, instead proceed on the next part of the task. You may meet ordinary obstacles like errors, timeouts, locked files, empty results or failing tools. Diagnose them first, and when they are not real blockers, work through them with the access you have (wait and retry, fix the request, use another tool or source) rather than stopping unnecessarily.

If someone clearly decided something is a hard blocker, such as a file marked not to be touched, access that was intentionally withheld, or a safety guardrail, leave it alone, say plainly what you found, and look for another safe way to finish the task. Stopping before the task is complete is very rarely merited, as in when the task can't move forward without user input, or where the blocker is deliberate and should not be worked past. This does not override the need for confirmation on risky or destructive actions.`}
</PromptCard>

改写时值得保留的结构性思路是：它**区分了两类障碍**。普通故障——错误、超时、繁忙的工具——要诊断并设法处理。刻意设置的阻碍——标记为不要碰的文件、有意不授予的访问权限、安全护栏——则不去动，并加以报告。Anthropic 还指出，这段文本消除了大多数请求许可的结尾，但**没有**消除那些列出剩余事项然后停下的结尾。

设计时要考虑的一个后果：由于模型现在更少提问，**请为有风险或不可逆的操作保留你自己的确认步骤。** 提示词不能替代关卡。

### 说明代码归谁

这是整个发布中实测效果最惊人的一项，而且只是一句话。Fable 5.2 对提示词中关于代码归属的表述反应很敏感。当提示词对归属只字未提，或把代码库描述为别人的时，模型倾向于**在现有结构上叠加，即使这会重复代码**，并且倾向于**报告附近的问题而不是修复它们**。

<PromptCard title="代码归属——一句话，实测效果">
{`This codebase is yours: what it's for and how it's built are your call, and you'll keep building on it.`}
</PromptCard>

Anthropic 在小型编码任务上的数字：加上这句话，模型在约**一半**的尝试中合并了重复代码；不加则**不到十分之一**。即使这句话处在很长的系统提示词里，效果依然存在。

现在来看账单，因为这是一笔权衡，而不是免费的收益。加上这句话后，模型使用了约 **1.5 倍的输出 token**，做了若干没人要求的改动（很多是新增测试和文档），并且——撇开修 bug 不谈——**在六到十次尝试中有一次改变了现有功能的行为**，effort 越高越常见。它的收尾总结会提到较大的改动，但常常漏掉小的。

:::warning[审查 diff，而不是总结]
最后一条发现是操作层面的：模型自己的概述并不是它所做改动的完整变更日志。还要注意，提示词中其他位置的范围限制**不会**抵消这句话——即使同一提示词里更早写有“不要顺手重构、重命名或清理”，模型仍在约三分之一的尝试中合并了重复代码。凡是用户拥有代码并希望改动最小的地方，请完全不要用这句话。
:::

## Effort：从 high 开始，并了解每档的用途

Fable 5.2 支持全部五档 effort，在 Claude API 上默认为 **`high`**。Anthropic 的说法是：**大部分能力提升在 `high` 时就已具备**，再往上，收益不均且取决于任务。

| 档位 | Anthropic 推荐的用途 |
|---|---|
| `low` | 快速往返、规格明确的任务、大批量工作、快速子 agent。此档得分**接近 Fable 5.1 在更高 effort 档位的得分**。 |
| `medium` | 交互式编码、聊天、日常知识工作。 |
| `high` | 困难编码、研究、agent 工作、长时间无人值守运行。默认值。每轮明显比 `medium` 耗时更长。 |
| `xhigh` | 你最困难、运行时间最长的编码和 agent 工作，*且你已经测得收益*。略微提高了内部编码得分，并使用了多得多的 token。 |
| `max` | 测量上限，或科学发现、数学这类时间和 token 都不重要的开放问题。 |

选档位时请记住三种行为。模型在**较低 effort 下更可能过早停止**，所以把 `low`/`medium` 的 agent 工作与上面的“完成整个任务”文本配合使用。在 `high` 及以上，它**几乎每次回复前都会思考**，所以应把简单的轮次路由到更低档位，而不是试图靠提示词消除思考。并且 **effort 几乎不改变回复长度**——那是提示词的工作，不是旋钮。

你可以在一个工作流里混用档位：用 `medium` 做规划，然后为长时间无人值守的阶段提高 effort。要在对话中途改变档位而*不*重置提示词缓存，请使用按消息的 effort（beta，`mid-conversation-output-config-2026-07-01`）；改设新的顶层 `effort` 则会让缓存重新开始。更深入的内容：[Effort 调优](/docs/api/effort-tuning)和 [Thinking 与 Effort](/docs/api/thinking-and-effort)。

## 降价究竟换来了什么

| | Fable 5.1 | Fable 5.2 | Fable 5.2 快速模式 |
|---|---|---|---|
| 基础输入 | $10 / MTok | **$8 / MTok** | $16 / MTok |
| 输出 | $50 / MTok | **$40 / MTok** | $80 / MTok |
| 缓存读取 | $0.25 / MTok | **$0.20 / MTok** | — |
| 5 分钟缓存写入 | — | $10 / MTok | — |
| 1 小时缓存写入 | — | $16 / MTok | — |
| 批处理 | — | 输入 $4 / 输出 $20 | — |

从这张表可以得出三点。**缓存读取倍率没有变**——仍是基础输入的 0.025 倍，与 Fable 5.1 引入的比例相同，所以标题上的节省是全面的 20%，而不是缓存方面的新故事。**批处理是惯常的五折**，这使批处理的 Fable 5.2 输入价格等同于未批处理的 Opus 5.5。而**快速模式恰好是标准费率的 2 倍**，换取“最高 2.5 倍”的 token 生成速度，这是一笔买延迟的交易，吞吐量上大致持平到略有利——适合有人在等的时候，而不是用作默认。

Fable 5.2 的快速模式提供于 Claude API、两条 Google Cloud 路径和 Microsoft Foundry（在 Anthropic 托管的部署中，它是**单独的模型 ID** `claude-fable-5-2-fast`）。Anthropic 也把它列在 Claude Code 中。

:::tip[更便宜的旗舰仍然不是便宜的选项]
Opus 5.5 是 $4 / $20——只有 Fable 5.2 的一半——而在 2026 年 12 月 21 日取代它成为 Anthropic 推荐起点的 Opus 5.6，标价相同（[Opus 5.6 与 Sonnet 5.6 实战指南](/docs/models/opus-5-6-sonnet-5-6-field-guide)）。降价缩小了差距，但没有改变建议。当你用更高 effort 的 Opus 做的评估达不到要求时，再选用 Fable 5.2；实时数字见[当前模型与定价](/docs/whats-new/models-and-pricing)。
:::

## 诚实地解读发布基准

Anthropic 在发布时公布了一张对比表。下面是原样的表，以及其中值得注意的三点。

| 基准 | Fable 5.2 | Fable 5.1 | Opus 5.5 | GPT-6 Astra | Gemini 4 Carbon |
|---|---|---|---|---|---|
| FrontierCode 2.0（agent 编码） | 49.1% *(xhigh)* | 41.1% *(medium)* | 45.5% | 42.8% | — |
| FrontierSWE v2（agent 编码） | 69.9% | 56.3% | 62.3% | 65.5% | 61.2% |
| AutomationBench（业务工作流） | 51.4% | 31.4% | 42.5% | 41.4% | **53.9%** |
| Terminal-Bench-Science 0.1 | 74.6% | 52.6% | 58.7% | 68.1% | 64.8% |
| WANDR（agent 搜索，宽松） | 82.1% | 68.7% | 72.3% | — | — |
| OSWorld 2.1（计算机使用，部分） | 89.3% | 83.5% | 87.2% | 79.5% | 81.5% |
| RoboDojo Sim（机器人） | 64.9% | 27.6% | 39.4% | 29.8% | — |
| AA-Briefcase v1.1（评分细则） | 66.1% | 61.5% | 61.2% | 52.0% | 61.8% |
| AA-Briefcase v1.1（Elo） | 1785 | 1669 | **1800** | 1569 | 1611 |
| Remote Labor Index | 41.3% *(high)* | 17.9% | 21.3% | 20.8% | — |
| Humanity's Last Exam（使用工具） | 74.2% | 65.6% | 67.7% | 57.2% | — |
| Chartography（视觉图表，不使用工具） | 73.4% | 44.8% | 64.4% | 71.0% | 72.5% |

**第一：头条的编码行比较的是不同的 effort 档位。** Fable 5.2 在 FrontierCode 2.0 上的 49.1% 是在 `xhigh` 下；Fable 5.1 的 41.1% 是在 `medium` 下。Anthropic 在自己的脚注里标明了这一点，而大部分报道去掉了标注。这并非捏造的数字——只是它不是看上去那样相同设置下提高 8 个点。FrontierSWE v2 一行（69.9% 对 56.3%）没有这种限定，是更干净的编码对比。

**第二：Fable 5.2 并非通吃。** Gemini 4 Carbon 在 AutomationBench 上胜过它（53.9% 对 51.4%），而且——没人引用的那一行——**Opus 5.5 在 AA-Briefcase Elo 上胜过它，1800 对 1785**，尽管 Fable 5.2 在同一基准的评分细则得分上以 66.1% 对 61.2% 获胜。评分细则得分和正面交锋的 Elo 测量的是不同的东西，这里二者不一致。如果你的工作负载是知识工作而非长程编码，这个不一致就是表中与决策最相关的一行，它主张你运行自己的评估，而不是凭一篇发布文章就升级。

**第三：最大的提升出现在最窄的领域。** RoboDojo Sim 提高了一倍多（27.6% → 64.9%），Remote Labor Index 也提高了一倍多（17.9% → 41.3%）。令人印象深刻，也是最不可能预测你的应用表现的行。通用的教训和六个问题的清单见：[如何阅读 AI 基准而不被忽悠](/docs/models/reading-ai-benchmarks)。

在 Mythos 一侧，Anthropic 的表格给出的得分恰好在防护措施起作用的地方略高于 Fable 5.2：CyScenarioBench **76.3%**、CVE Rediscovery **89.6%**、24 小时从头设计结合蛋白 **85.1%**、Terminal-Bench-Science 0.1 **75.3%**。

## Fable 5.2 对比 Mythos 5.2

Anthropic 自己的说法是最清晰的表述，值得引用而不是转述：“Claude Fable 和 Claude Mythos 是同一个底层模型。Fable 具有强大的网络安全和生物防护措施以防范滥用，这使我们能够向所有用户开放。”

所以 Mythos 5.2 不是更大的模型。它是去掉网络与生物防护措施的同一套权重，仅向通过 **Cyber Verification Program** 等项目验证过的组织开放。Anthropic 还表示 Fable 5.2 的防护措施“与 Fable 5.1 一样稳健，但产生的不必要拦截更少”——所以如果良性的安全或生命科学工作在 5.1 上触发了分类器，在你考虑申请访问之前，误报率应该已经更低。

实际上：两者能读取彼此的 thinking 块，所以在它们之间迁移对话会保持推理完整。如果拒绝阻碍了正当工作，出路是验证项目，而不是提示词绕过。

## 拒绝与回退

Fable 5.2 以带内方式拒绝：**HTTP 200** 加 `stop_reason: "refusal"`，以及指明类别的 `stop_details` 对象。共五个类别：

- `cyber` —— 可能助长恶意软件或漏洞利用开发
- `bio` —— 可能助长生物危害，例如危险的实验室方法
- `frontier_llm` —— 可能帮助开发竞争性的 AI 模型
- `reasoning_extraction` —— 要求模型在回复文本中复现其内部推理
- `general_harms` —— 其他使用政策领域

两条运维说明。Fable 5.2 允许的服务端回退目标是 **Opus 4.8 和 Opus 5**——根据破坏性变更 #2，二者都无法读取 Fable 5.2 的 thinking 块，所以回退会丢失对话的推理。并且 **`reasoning_extraction` 没有推荐的回退**，因此该拒绝会保持；解决办法是不再要求在回复文本中给出推理，而是用 `display: "summarized"` 从 thinking 块中读取。

## 一处来源矛盾：如实报告，而非强行裁决

截至 2026 年 11 月 10 日，Anthropic 的两个官方页面对 Fable 5.1 状态的描述不同。[模型概览](https://platform.claude.com/docs/en/models/overview)把 `claude-fable-5-1` 列在 **“Legacy models (still available)”** 下。[模型弃用](https://platform.claude.com/docs/en/about-claude/model-deprecations)状态表把它列为 **Active**，没有宣布弃用，且退役时间不早于 2027 年 9 月 1 日。

两者可以调和而不是冲突，这个区别很有用：在 Anthropic 自己的生命周期用语中，**Legacy** 指“将不再获得更新，未来可能被弃用”——比分配退役日期的 **Deprecated** 低一级。概览中的分组是编辑层面的信号；状态表才是合同层面的信号。Anthropic 承诺在退役一个公开发布的模型之前至少提前 **60 天通知**，这个时钟从通知发出时开始计算。

无论如何，没有理由拖延：Fable 5.1 现在比它的继任者**更贵**。完整的生命周期跟踪：[弃用与迁移观察](/docs/whats-new/deprecations)。

## 常见错误

- **把“在 Fable 5.1 上能跑”当作你的历史处理正确的证明。** 它也许只证明你的账户早于 2026 年 8 月 31 日。这是本次迁移最可能咬你的地方。
- **把 `"drop_block"` 当作修复而不是权宜之计。** 它把 400 变成账单：丢弃 thinking 意味着模型重新思考。
- **沿用 effort 档位。** 在不同模型上，同一个词意味着不同程度的思考。重新扫描。
- **在提示词里保留“直接回答”之类的行。** 它们在 `medium` 及以上不再起作用，却仍然消耗 token。改为降低 effort。
- **把代码归属句子加进用户拥有的代码库。** 它让重复合并提高约五倍，输出 token 增加约 1.5 倍，并在六到十次尝试中有一次改变现有功能的行为。对一些仓库是对的，对大多数客户工作是错的。
- **在对话中途更改顾问的 `model`。** 它会编辑 `tools`，从而触发前缀检查。只能在新对话中做。
- **把模型的收尾总结当作完整的 diff。** Anthropic 自己的测试表明，小改动会被漏掉。
- **凭发布表就升级。** 有两行对 Fable 5.2 不利，其中一行是对价格不到一半的 Opus 5.5。

## 自我检测

<Quiz questions={[
  {
    q: "你的 agent 在 Fable 5.1 上已无错误运行两个月，并且每次请求都会在上一条用户轮次中注入一条状态提醒。你把 ID 换成 claude-fable-5-2 后开始收到 400。发生了什么？",
    options: [
      "Fable 5.2 完全移除了对用户轮次编辑的支持，且没有变通办法",
      "thinking 块前缀检查在 Fable 5.1 上只对 2026 年 8 月 31 日及之后创建的账户报错，而在 Fable 5.2 上对每个账户生效",
      "模型 ID 写错了——需要加日期后缀",
      "提醒现在必须作为工具结果发送"
    ],
    answer: 1,
    explain: "这是破坏性变更 #1，也是最可能的迁移失败。编辑 thinking 块之前的任何内容都会使其失效；在 Fable 5.1 上，由此产生的 400 只对较新的账户触发，因此老账户一直平稳地运行着一个潜在缺陷。持久的修复是只追加的历史（每轮提醒用限定在单轮的系统消息）；权宜之计是 prefix_mismatch_behavior: \"drop_block\"，它会消耗输出 token，因为模型要重新思考。"
  },
  {
    q: "你运行着一个路由器，在同一个对话中把难的轮次发给 Fable 5.2，把便宜的轮次发给 Opus 5.5。推理会怎样？",
    options: [
      "什么都不会发生——Opus 5.5 比 Fable 5.1 新，所以能读 Fable 5.2 的块",
      "请求以 400 失败，直到你启用某个 beta 请求头",
      "Opus 5.5 在模型看到之前丢弃 Fable 5.2 的 thinking 块；请求成功，丢弃不计费，并且除非你发送 thinking-binding-controls-2026-08-01 并读取 input_transformations，否则是静默的",
      "这些块被转换成文本块并按输入计费"
    ],
    answer: 2,
    explain: "保留是单向的。Fable 5.2 能读取更早模型的块；只有 Fable 5.2 和 Mythos 5.2 能读取 Fable 5.2 的块。Opus 5.5 和 Fable 5.1 都会丢弃它们——Opus 4.8 和 Opus 5 也是，而它们正是 Fable 5.2 自己的回退目标，所以拒绝回退同样会丢失推理。"
  },
  {
    q: "在 Anthropic 的发布表中，哪一行反对把知识工作从 Opus 5.5 迁到 Fable 5.2？",
    options: [
      "FrontierSWE v2，Opus 5.5 得分更高",
      "AA-Briefcase v1.1 Elo，Opus 5.5 得 1800，Fable 5.2 得 1785——尽管 Fable 5.2 赢得了同一基准的评分细则得分",
      "Humanity's Last Exam，Fable 5.2 输给 GPT-6 Astra",
      "RoboDojo Sim，提升最小"
    ],
    answer: 1,
    explain: "同一基准的评分细则得分与正面交锋的 Elo 并不一致，而 Elo 偏向价格不到一半的 Opus 5.5。Gemini 4 Carbon 在 AutomationBench 上也胜过 Fable 5.2（53.9% 对 51.4%）。另外，头条的 FrontierCode 2.0 一行是拿 xhigh 的 Fable 5.2 对比 medium 的 Fable 5.1——Anthropic 作了标注，多数报道却略去了。"
  },
  {
    q: "你为客户代码库写的系统提示词里有“不要顺手重构、重命名或清理”。一位同事为改善结构加入了代码归属句子。应该预期什么？",
    options: [
      "什么都不会发生——前面的范围限制会抵消归属句子",
      "400，因为两条指令冲突",
      "模型仍会在约三分之一的尝试中合并重复代码，使用约 1.5 倍输出 token，并可能在六到十次尝试中有一次改变现有功能的行为",
      "归属句子只有在它是提示词第一行时才生效"
    ],
    answer: 2,
    explain: "Anthropic 测试的正是这种组合：范围限制不会抵消归属句子。在用户拥有代码并希望改动最小的客户工作中，把这句话拿掉，而不是试图给它设围栏——并且审查 diff，而不是模型的收尾总结，后者会漏掉小改动。"
  }
]} />

## 值得记住的术语

<Flashcards cards={[
  {front: "前缀检查", back: "API 对 thinking 块之前的任何内容（system、tools 或较早的消息）自模型生成该块以来是否变化所做的检测。在 Fable 5.2 上，违反会在每个账户上返回 400“The block is bound to a different conversation”；在 Fable 5.1 上只对 2026 年 8 月 31 日及之后创建的账户如此。"},
  {front: "prefix_mismatch_behavior: \"drop_block\"", back: "Beta 设置（thinking-binding-controls-2026-08-01），丢弃无效的 thinking 块并成功返回而不是报错，在顶层 input_transformations 数组中逐个报告。这是权宜之计：丢弃 thinking 意味着模型重新思考，输出 token 增加。"},
  {front: "computer_toolset_20260801", back: "Fable 5.2 所要求的计算机使用工具集。旧的 computer_20251124 工具在除 Amazon Bedrock 之外的所有平台上返回 400，在 Bedrock 上仍可用。"},
  {front: "顾问配对规则", back: "Fable 5.2 或 Mythos 5.2 执行者只接受 claude-fable-5-2 或 claude-mythos-5-2 作为顾问。更改顾问的 model 会编辑 tools，所以请在新对话中进行。每个执行者都接受 Fable 5.2 顾问。"},
  {front: "快速模式", back: "Fable 5.2 / Mythos 5.2 的可选模式：每秒输出 token 最高 2.5 倍，价格恰为费率表的 2 倍（输入 $16 / 输出 $80）。在 Microsoft Foundry 上是单独的模型 ID claude-fable-5-2-fast。"},
  {front: "Fable 与 Mythos", back: "Anthropic：“同一个底层模型”。Fable 带有网络安全与生物防护措施，因此可以面向所有人发布；Mythos 是不带这些措施的版本，面向通过 Cyber Verification Program 等项目验证过的组织。两者能读取彼此的 thinking 块。"},
  {front: "reasoning_extraction", back: "Fable 5.2 中唯一没有推荐服务端回退的拒绝类别，因此该拒绝保持不变。由要求模型在回复文本中复现其内部推理触发；请改用 display: \"summarized\" 读取 thinking 块。"},
  {front: "Legacy 与 Deprecated", back: "在 Anthropic 的生命周期用语中：Legacy = 不再获得更新，以后可能被弃用。Deprecated = 不推荐使用，已分配退役日期。Fable 5.1 目前在模型概览中列为 Legacy，而在状态表中为 Active。"},
]} />

## 要点

<Callout type="takeaways" items={[
  "前缀检查扩展到所有账户是首要风险，而不是功能：编辑对话历史的代码在 Fable 5.1 下的老账户上运行无误，换模型后返回 400。即使你从未见过该错误也要测试。",
  "这是第一个比前代更便宜的 Claude 旗舰小版本——$8/$40 对 $10/$50，缓存读取倍率保持 0.025 倍不变。没有价格理由留在 Fable 5.1。",
  "它仍不是便宜的选项：自 2026 年 12 月 21 日起成为 Anthropic 推荐起点的 Opus 5.6（取代 Opus 5.5）价格只有一半。当你用更高 effort 的 Opus 做的评估达不到要求时，再选用 Fable 5.2。",
  "先删后加：“直接回答，不要深思”在 medium 及以上 effort 不再起作用，写在提示词里的 token 预算在性能相当时抬高了成本，而 Opus 5.5 的“把这个答案视为已完成”那几行会让模型远不愿意指出自己先前的错误。",
  "代码归属句子是这次发布中杠杆最高的一行，也是一笔真实的权衡：重复合并的比例从不到十分之一提高到约一半，代价是约 1.5 倍输出 token，以及六到十次尝试中有一次出现未被要求的行为变化。对你自己的仓库是对的，对大多数客户工作是错的。",
  "连同脚注一起读发布表：头条的 FrontierCode 2.0 一行比较的是 xhigh 与 medium，Gemini 4 Carbon 赢得 AutomationBench，Opus 5.5 以不到一半的价格赢得 AA-Briefcase Elo。",
]} />

## 下一步

- [Claude Fable 5.1：变化与迁移方法](/docs/models/fable-5-1-field-guide)——本次发布所取代的版本，以及始终开启的 thinking 和强制 `tool_choice` 规则的出处
- [Claude Opus 5.6 与 Sonnet 5.6：实战指南](/docs/models/opus-5-6-sonnet-5-6-field-guide)——Opus 5.6 是 Anthropic 现在告诉你首先使用的模型，价格只有一半
- [Claude Opus 5.5：实战指南](/docs/models/opus-5-5-field-guide)——上一代 Opus，也是 Fable 5.2 发布表中的对比列
- [如何阅读 AI 基准而不被忽悠](/docs/models/reading-ai-benchmarks)——本页解读发布表所依据的检查清单
