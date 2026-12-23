# 从 ChatGPT 迁移到 Claude

> Source: https://derob98.github.io/ailmanac/zh-Hans/docs/models/claude-for-chatgpt-users · AILmanac (CC BY 4.0) · last verified 2026-12-23

不必从头开始，从 ChatGPT 迁移到 Claude：哪些内容会带过去（记忆、指令、Projects、Custom GPTs、聊天记录），哪些需要手动重建，官方的记忆导入流程，以及一小时迁移计划。

<LevelBadge level="beginner" />

你已经用了一年或更久的 ChatGPT。它了解你的工作、你的语气，以及你反复回到的那些项目。换用别的工具，感觉会把这些全丢掉。其实大部分不会丢。**一部分**通过官方导入迁移，一部分大约十分钟就能重建，还有一项（完整的聊天记录）完全无法迁移。弄清哪个是哪个，就是整个迁移。

<Callout type="objectives" items={[
  "了解哪些 ChatGPT 资产会自动迁移、哪些需要重建、哪些会留在原地",
  "运行 Claude 的官方记忆导入流程，并检查它实际保留了什么",
  "把你的自定义指令、Projects 和 Custom GPTs 转换成 Claude 中的对应功能",
  "在取消任何订阅之前，先备份你完整的 ChatGPT 历史记录",
]} />

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
Anthropic 帮助中心列出：网页版和 Claude Desktop 上的 Free、Pro、Max、Ultra、Team 和 Enterprise 套餐都支持记忆导入，但仍在使用旧版记忆功能的 Enterprise 组织除外。Anthropic 将导入标为**实验性**功能：Claude "may not always successfully incorporate imported memories"（可能无法总是成功纳入导入的记忆）。菜单名称在更新后的设置布局（**Settings → Your Claude**）和旧布局（**Settings → Memory**）之间有所不同。套餐和菜单会变，所以在依赖之前请查看链接的页面。
</VerifyNote>

## 迁移地图

ChatGPT 的每项资产都属于三类之一：

| 你在 ChatGPT 中拥有的 | 在 Claude 中的去处 | 迁移方式 |
| --- | --- | --- |
| **记忆**（ChatGPT 了解到的关于你的信息） | Claude 的[记忆](/docs/claude-app/memory) | **官方导入**：在 ChatGPT 中运行导出提示词，再粘贴到 Claude |
| **自定义指令** | Settings → Your Claude 中的 **Instructions**（[自定义指令](/docs/claude-app/custom-instructions)） | **复制粘贴**：约 2 分钟 |
| **Projects**（文件 + 指令） | Claude 的 [Projects](/docs/claude-app/projects)（知识库 + 项目指令） | **重建**：重新上传文件，粘贴指令 |
| **Custom GPTs** | Claude 的 **Project**（用于带参考文件的角色）或 **Skill**（用于可重复的流程） | **重建**：粘贴该 GPT 的指令，重新上传它的知识文件 |
| **GPT Actions**（调用外部 API） | [连接器](/docs/claude-app/connectors)（MCP） | **重建**：为同一服务找到或配置一个连接器 |
| **Canvas** | [Artifacts](/docs/claude-app/artifacts) | 无需迁移：是同一个思路 |
| **完整聊天记录** | 不导入 | **留在原地**：导出作为备份并保存 |

所以导入只覆盖第一行，也只有这一行。其余都要你自己来，而且大多是复制粘贴。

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

## 第 0 步：动任何东西之前，先备份 ChatGPT

先做这一步，哪怕你觉得自己永远不会再看。旧聊天是任何导入都带不走的唯一资产，删除账号后就再也找不回来。

<Steps items={[
  {title: "申请导出", body: "网页版：个人资料菜单 → Settings → Data controls → 在 Export data 下选择 Export，然后选择 Confirm export。iOS 和 Android 应用的 Data controls 中也有同样的选项。"},
  {title: "等待邮件（可能要几天）", body: "OpenAI 表示导出最多可能需要 7 天才能送达，下载链接在收到后 24 小时失效。一收到就下载，并保持登录同一个账号。"},
  {title: "检查 ZIP 能否打开", body: "你的对话以 JSON 形式存放在 ZIP 中，较大的导出会把它们拆成几个带编号的文件。如果 ZIP 无法解压，OpenAI 建议改为通过其 Privacy Portal 申请数据。"},
  {title: "保密存放", body: "导出文件包含你在 ChatGPT 中输入过的一切。请像保管密码文件一样保管它，不要放在共享文件夹里。"},
]} />

<VerifyNote lastVerified="2026-12-23" source="https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data">
OpenAI 帮助中心：自助导出适用于 ChatGPT Free、Go、Plus、Pro 以及符合条件的 Edu 工作区，但**不适用于** ChatGPT Business、Enterprise 或 ChatGPT for Healthcare 工作区，这些情况下需要向工作区所有者申请。导出无法恢复你已经删除的聊天。
</VerifyNote>

:::tip[你的历史记录在 Claude 里仍然有用，但要有选择地用]
Claude 里没有"导入我所有聊天"的按钮。但少数旧对话可能很有价值：你敲定定价的那个长对话，或者记录编辑规则的那个。把它们复制到一个文本文件里，再添加到相关 Claude Project 的知识库。不要上传整个导出。一大堆旧聊天会给 Claude 带来大量噪音，信号却很少。
:::

## 第 1 步：导入你的记忆（5 分钟）

Claude 为此内置了一个流程。你不需要自己写导出提示词：Claude 会提供一个，它让另一个助手把存储的所有关于你的内容列在一个代码块里。

<Steps items={[
  {title: "在 Claude 中打开导入流程", body: "Settings → Your Claude（旧布局中是 Settings → Memory）→ Import。它会显示 Anthropic 推荐的导出提示词和一个文本框。"},
  {title: "在 ChatGPT 中运行该提示词", body: "把它粘贴到一个新的 ChatGPT 聊天中。复制前先读一遍输出：这是你删除敏感或过时内容（比如旧工作或家庭住址）的机会。"},
  {title: "把结果粘贴回 Claude", body: "粘贴到文本框中并选择 Add to memory。Claude 会提取关键信息，并把它们保存为单独的记忆条目，你可以在记忆面板中查看。"},
  {title: "检查它实际保留了什么", body: "选择 See what Claude learned about you，或在新聊天中问：\"I updated my memory. What did you learn about me?\" 把回答和你粘贴的内容对照。"},
]} />

检查时可以预期：

- **工作细节会保留，个人琐事可能不会。** Anthropic 表示 Claude 的记忆专注于与工作相关的话题，所以 Claude 可能丢掉与工作无关的个人细节。这是设计如此，不是 bug。
- **缺了重要的东西？** 手动添加：在 Settings → Your Claude 中，选择 Claude 记忆旁的 Open，使用"Tell Claude what to change"文本框，或者直接在聊天中告诉 Claude。
- **导入也可能漏掉内容。** 该功能被标为实验性。如果 ChatGPT 里的某个纠正很重要（"财务摘要中绝不要对数字四舍五入"），不要指望记忆会带过来。把它放进你的指令（第 2 步），这样它在每次聊天中都生效。

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
同一篇帮助文章也涵盖了反方向。你可以让 Claude 逐字写出它对你的记忆，或者在网页版和 Claude Desktop 上，从 Settings → Your Claude → Export memory 下载由 Markdown 文件组成的 .zip。在 Team 和 Enterprise 套餐中，只有当组织允许成员导出自己的数据时，这个选项才会出现。所以你不会被锁住：迁移可以双向进行。
</VerifyNote>

## 第 2 步：迁移你的自定义指令（2 分钟）

ChatGPT 的自定义指令对应 Claude 账号级的 **Instructions**：Settings → Your Claude → Instructions（旧布局中叫"Instructions for Claude"）。Anthropic 表示，你放在那里的内容适用于你与 Claude 的所有对话。

不要盲目粘贴。为 ChatGPT 写的指令里，常常包含针对 ChatGPT 习性的变通办法，你可能已经不需要了，而每多一条不必要的规则，其他规则就更难被遵循。先让 Claude 帮你整理一遍：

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

`<chatgpt_instructions>` 标签没有任何魔法。它们只是清楚标出你粘贴的文字从哪里开始、到哪里结束，这个习惯在 Claude 上效果很好（[XML 标签](/docs/prompting/xml-tags)）。

## 第 3 步：重建 Projects 和 Custom GPTs（每个 10 分钟）

### ChatGPT 的 Project → Claude 的 Project

两者几乎是同一回事：一个有自己文件、指令和聊天的工作区。创建一个 Claude Project，把同样的文件上传到它的知识库，并把该 Project 的指令粘贴到 **Set project instructions**。有一个差异需要知道：Anthropic 指出，在 Claude Project 中，上下文**不会在聊天之间共享**，除非它在项目知识库里，因此一个聊天得出的、下一个聊天需要的内容，应该放进知识文件。

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/9517075-what-are-projects">
Projects 在所有套餐中都可用，包括 Free，在 Free 中最多可创建五个。重新设计的版本（一个对话把工作拆分到并行的云端线程）正在 Pro、Max 和 Ultra 上以测试版逐步推出，Team 和 Enterprise 的所有者控制是否开启。本页的步骤描述的是经典 Projects。两个版本请参阅 [Projects](/docs/claude-app/projects)。
</VerifyNote>

### Custom GPT → Project 或 Skill

一个 Custom GPT 打包了三样东西：指令、知识文件，有时还有 Actions。在 Claude 中，它们根据该 GPT *的用途*来拆分：

- **带参考资料的角色**（"了解我们风格指南的品牌语气编辑"）→ **Project**。该 GPT 的指令变成项目指令，它的知识文件变成项目知识库。
- **可重复的流程**（"把会议记录整理成我们的标准摘要格式"）→ **Skill**。Anthropic 把 skill 描述为由指令、脚本和资源组成的文件夹，Claude 在任务相关时加载它们。你不用为它单独开聊天：Claude 会自动调用。参见 [Skills 与插件](/docs/power-user/skills-and-plugins)。
- **调用外部 API 的 Actions** → [连接器](/docs/claude-app/connectors)。没有自动转换。如果同一服务有连接器，就用它。否则这是开发者的任务（[MCP](/docs/api/mcp)）。

如果 GPT 是你自己创建的，它的指令在 GPT 编辑器的 Configure 标签页中。取消订阅之前先把它们复制出来。（OpenAI 本来就在用插件取代并停用 Custom GPTs，参见[面向 Claude 用户的 ChatGPT](/docs/models/chatgpt-for-claude-users)。）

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

## 第 4 步：会改变的习惯

你的提示词技能大部分都能迁移：清晰的上下文、示例和明确的输出格式，在每个模型上都有效。[迁移指南](/docs/models/porting-prompts-across-models)涵盖了细节。第一周有几件事会感觉不同：

- **按任务选模型，而不是按名字。** Claude 的应用有自己的模型选择器，而且产品线会变化。请查看[我该用哪个 Claude？](/docs/start-here/which-claude)和[模型与定价](/docs/whats-new/models-and-pricing)，而不是把"我在 ChatGPT 里用的那个模型"对应到某个 Claude 名称。
- **把整份文档交给它。** 如果你以前为 ChatGPT 把长文件切块，先试试把整份粘贴或上传。如何组织见[长上下文](/docs/prompting/long-context)。
- **要求生成 artifact。** 在你原本会打开 Canvas 的地方，让 Claude 生成文档、页面或小应用，它会作为可以反复迭代的 [artifact](/docs/claude-app/artifacts) 打开。
- **用量限制的运作方式不同。** Claude 套餐以自己的方式计量用量，所以 ChatGPT 的重度使用习惯可能在不同的节点触及限制。参见[套餐与计费](/docs/claude-app/plans-and-billing)。

## 你的一小时迁移清单

<Steps items={[
  {title: "第 0 分钟：申请 ChatGPT 数据导出", body: "它可能要几天才到，所以先启动它，然后继续做别的。"},
  {title: "第 5 分钟：导入记忆", body: "Settings → Your Claude → Import，在 ChatGPT 中运行提示词，检查并打码，粘贴回来，然后问 Claude 它了解到了什么。"},
  {title: "第 15 分钟：迁移自定义指令", body: "用上面的提示词整理，然后粘贴到 Instructions 中。"},
  {title: "第 20 分钟：重建你最常用的两三个 Projects 或 GPT", body: "不是全部。重建上周打开过的那些。其余的可以等到你真正想念它们时再说。"},
  {title: "第 1 周：两个并行使用", body: "保留 ChatGPT 一周。每当 Claude 在 ChatGPT 做对的地方出错，就找出缺少的指令、文件或记忆并补上。"},
  {title: "导出送达时：24 小时内下载", body: "检查能否打开并私密保存。只有这之后，才在 ChatGPT 一侧取消或删除任何东西。"},
]} />

<Quiz questions={[
  {q: "Claude 的官方导入流程会带过来 ChatGPT 的哪项资产？", options: ["你完整的聊天记录", "你的记忆：助手了解到的关于你的信息", "你的 Custom GPTs", "你的 Projects 及其文件"], answer: 1, explain: "内置导入只覆盖记忆。指令、Projects 和 Custom GPTs 通过复制粘贴来重建，聊天记录则留在你的 ChatGPT 数据导出里。"},
  {q: "你导入了记忆，但 Claude 没有提到你修复老式自行车的爱好。最可能的原因是什么？", options: ["导入失败，必须重来", "Claude 的记忆专注于与工作相关的话题，所以可能不会保留无关的个人细节", "免费套餐无法导入记忆", "记忆要 30 天后才会更新"], answer: 1, explain: "Anthropic 表示 Claude 的记忆设计上专注于工作话题，可能不会保留与工作无关的导入个人细节。如果重要，就手动添加。"},
  {q: "一个 Custom GPT 会把会议记录整理成你团队的标准摘要格式。它在 Claude 中最合适的对应是什么？", options: ["一条记忆条目", "Skill，因为这是可重复的流程", "一种样式", "一个连接器"], answer: 1, explain: "可重复的分步流程适合用 Skill，Claude 会在任务需要时加载它。带参考文件的角色更适合用 Project。"},
]} />

<Callout type="takeaways" items={[
  "先启动 ChatGPT 数据导出。它是你聊天记录唯一的副本，可能要几天才到，而且链接 24 小时后失效。",
  "记忆通过官方导入迁移。粘贴前先检查并打码导出内容，然后问 Claude 它了解到了什么。",
  "自定义指令、Projects 和 Custom GPTs 通过复制粘贴加一个整理提示词来迁移。只重建你真正在用的那些。",
  "任何必须始终生效的内容，应放进 Instructions 或项目指令，而不是实验性的导入记忆。",
]} />

## 来源

- [Import and export your memory from Claude — Claude Help Center](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude)：套餐、导入步骤、专注工作的限制说明，以及记忆导出。
- [Use Claude's personalization features — Claude Help Center](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features)：账号级 Instructions、项目指令与 skills 的区别。
- [What are projects? — Claude Help Center](https://support.claude.com/en/articles/9517075-what-are-projects)：各套餐中的 Projects、项目知识库和测试版重新设计。
- [What are skills? — Claude Help Center](https://support.claude.com/en/articles/12512176-what-are-skills)：skill 是什么以及 Claude 如何加载它。
- [Exporting your ChatGPT history and data — OpenAI Help Center](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data)：导出步骤、7 天和 24 小时的时间点，以及哪些套餐可以导出。

## 下一步

- **让迁移站稳脚跟** → [自定义指令](/docs/claude-app/custom-instructions) · [Projects](/docs/claude-app/projects) · [跨聊天记忆](/docs/claude-app/memory)
- **把你的提示词也带过来** → [跨模型迁移提示词](/docs/models/porting-prompts-across-models)
- **还在两个都用？** → [面向 Claude 用户的 ChatGPT](/docs/models/chatgpt-for-claude-users)，同一张地图从另一个方向来读
