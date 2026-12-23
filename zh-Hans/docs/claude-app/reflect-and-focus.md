# Reflect 与 Focus

> Source: https://derob98.github.io/ailmanac/zh-Hans/docs/claude-app/reflect-and-focus · AILmanac (CC BY 4.0) · last verified 2026-12-20

Claude 的月度回顾、休息提醒和静默时段——它们呈现什么、如何依赖记忆，以及值得了解的隐私取舍。

<LevelBadge level="beginner" />

<VerifyNote lastVerified="2026-12-20" source="https://support.claude.com/en/articles/15672559-see-your-monthly-recap">
月度回顾已正式推出，但休息提醒和静默时段仍处于测试阶段，设置页面的布局也在调整。具体路径、各套餐的可用性以及回顾呈现的内容都可能变化——请查看设置和帮助中心了解当前行为。
</VerifyNote>

<Callout type="objectives" items={["了解 Claude Reflect 在月度回顾中会呈现什么，又不会呈现什么", "明白为什么它依赖于开启记忆", "在 Settings → Wellbeing 下配置休息提醒和静默时段", "开启之前权衡真实的隐私取舍", "知道如何阅读使用洞察而不被它牵着走"]} />

**2026 年 7 月 9 日**，Claude 以测试版推出了两项低调而个人化的功能：**Reflect**（你使用 Claude 情况的月度回顾）以及**休息提醒和静默时段**。月度回顾于 **2026 年 11 月 24 日**正式推出，同时登陆 iPhone 和 Android 应用。它们体量不大，但值得弄清楚，因为它们建立在你的**记忆**之上，并影响 Claude 会分析你多少使用情况。

## Reflect 向你展示什么

Reflect 位于 **Settings → Wellbeing → Reflect**（选择“View”）；在旧版设置布局中是 **Settings → Reflect**。每月一次，它会呈现：

- **你花时间最多的主题**，
- 你**最活跃的一天和高峰时段**，以及
- **关于你如何与 Claude 协作的观察**。

它适用于 **Free、Pro、Max 和 Ultra** 套餐——不含 Team 和 Enterprise——可在**网页、Claude Desktop 以及 iOS 和 Android 应用**上使用。目前正在逐步推出，因此并非所有账号都已看到。

并非所有行为都会被计入：只在你自己电脑上运行的工作（例如本地 Claude Code 会话）不包括在内，无痕聊天以及使用了健康集成的对话也不包括在内。

<Callout type="warning">
Reflect **要求开启[记忆](/docs/claude-app/memory)。**这是关键依赖：回顾由 Claude 对你对话的留存内容生成。没有记忆，就没有回顾——而为了获得回顾而开启记忆，意味着 Claude 也会在不同聊天之间携带关于你的事实。请先决定记忆方面的取舍；回顾只是它的下游。
</Callout>

## 休息提醒和静默时段

另外，**Settings → Wellbeing**（旧版布局中为 **Settings → Time and focus**）允许你配置**可选的休息提醒**和**静默时段**，以管理自己的工作节奏。它们在 **Free、Pro、Max 和 Ultra 上处于测试阶段**。你可以在网页或 Claude Desktop 中设置，并会同步应用到网页、桌面和移动端。

- **休息提醒**会在你用满所选的每日时长时提示你；你可以停止、延后或关闭它。
- **静默时段**涵盖你选择的日期以及开始和结束时间。在该时段内打开 Claude 会显示一条提醒，说明你已预留了这段时间，你也可以选择“Continue”。

两者都不是硬性锁定，也都独立于你套餐的使用限额。关闭回顾不会清除它们。

<Steps items={[{title: "开启记忆（如果你想用 Reflect）", body: "Reflect 由记忆生成，所以请先开启——或者完全跳过 Reflect，只使用休息提醒和静默时段。"}, {title: "打开 Settings → Wellbeing → Reflect", body: "在网页、Claude Desktop 或移动应用中，打开你的月度回顾（旧版布局为 Settings → Reflect）。"}, {title: "带着批判眼光阅读你的第一份回顾", body: "把主题、高峰时段和“观察”当作一面镜子，而不是计分板。"}, {title: "设置休息提醒和静默时段", body: "在 Settings → Wellbeing 下，添加符合你真正想要的工作方式的休息提醒和静默时段。"}]} />

## 值得点明的取舍

使用洞察类功能很有用，同时在设计上也**以参与度为导向**：一份庆祝你“最活跃一天”的回顾是一面镜子，但也可能是让你再回来的推力。对 Reflect 发布的报道称它是在*悄悄*鼓励更多地使用 AI。这不是回避它的理由——而是有意识地阅读它的理由。

<Callout type="tip">
使用 Reflect 的健康方式：浏览*主题*，留意你的注意力真正去了哪里，忽略连续天数和高峰的呈现方式，让静默时段——而不是回顾——来决定你何时离开。价值在于洞察；游戏化则可有可无。
</Callout>

## 它与其他记忆功能的关系

不要混淆 Claude 称为“与记忆相关”的几种不同功能：

| 功能 | 作用 | 需要开启记忆？ |
|---|---|---|
| [记忆](/docs/claude-app/memory) | 在不同聊天之间携带关于你的事实 | —（它本身就是记忆） |
| **Reflect** | 主题、高峰时间和工作观察的月度回顾 | **是** |
| **休息提醒和静默时段** | 可选提醒，在 Settings → Wellbeing 下设置 | 否 |
| [项目](/docs/claude-app/projects) | 为一组工作划定范围的上下文 | 否 |

<Quiz title="自测一下" questions={[{q: "为什么 Claude Reflect 要求开启记忆？", options: ["记忆让应用更快", "回顾由 Claude 对你对话的留存内容生成", "这是一个随意的限制"], answer: 1, explain: "Reflect 总结主题、高峰时间和工作模式——全都来自记忆。记忆关闭时，就没有可供分析的内容。"}, {q: "哪项功能不依赖于开启记忆？", options: ["Reflect 的月度回顾", "休息提醒和静默时段", "两者都依赖记忆"], answer: 1, explain: "休息提醒和静默时段只是简单的可选提醒；只有 Reflect 的回顾是由记忆生成的。"}, {q: "以冷静的方式阅读 Reflect 回顾应该怎么做？", options: ["把“最活跃的一天”当作要打破的目标", "把主题当作注意力的镜子，忽略连续记录式的呈现", "关闭所有洞察"], answer: 1, explain: "主题分布确实有参考价值；高峰和连续记录的呈现以参与度为导向。取其洞察，略过游戏化。"}]} />

<Callout type="takeaways" items={["Reflect（Settings → Wellbeing → Reflect）提供主题、最活跃日、高峰时段和工作观察的月度回顾——已在 Free、Pro、Max 和 Ultra 的网页、桌面和移动端正式推出。", "它要求开启记忆，因为回顾是根据 Claude 对你的留存内容构建的。", "休息提醒和静默时段（仍为测试版）是独立的，不需要记忆。", "使用回顾在设计上以参与度为导向——把主题当作镜子来读，让静默时段而不是连续记录来主导你的休息。"]} />

## 来源与延伸阅读

- [See your monthly recap — Claude Help Center](https://support.claude.com/en/articles/15672559-see-your-monthly-recap) — 回顾所在位置、套餐可用性及其呈现内容。
- [Set break reminders and quiet hours — Claude Help Center](https://support.claude.com/en/articles/15672868-set-break-reminders-and-quiet-hours) — Wellbeing 设置的分步说明。
- [Monthly recap is now available on mobile — Claude changelog](https://claude.com/changelog/monthly-recap-comes-to-phones) — 2026 年 11 月 24 日的正式推出条目。
- [See a monthly recap of how you use Claude — Claude changelog](https://claude.com/changelog/monthly-recap-and-break-reminders) — 2026 年 7 月 9 日的测试版发布。
- [Anthropic's new Claude feature is quietly selling you on AI — TechCrunch](https://techcrunch.com/2026/07/09/anthropics-new-claude-feature-is-quietly-selling-you-on-ai/) — 点明 Reflect 参与度角度的报道。
- AILmanac 相关页面：[Memory Across Chats](/docs/claude-app/memory)、[Projects](/docs/claude-app/projects) 和 [Privacy](/docs/foundations/privacy)。


## 下一步

- [Artifacts: Live, Runnable Outputs](/docs/claude-app/artifacts)
