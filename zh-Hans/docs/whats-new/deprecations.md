# 弃用与迁移观察

> Source: https://derob98.github.io/ailmanac/zh-Hans/docs/whats-new/deprecations · AILmanac (CC BY 4.0) · last verified 2026-11-30

已退役的模型、已重命名的标志位，以及带迁移说明的破坏性变更。

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/about-claude/model-deprecations">
弃用时间表和迁移细节来自 Anthropic，并且会变化——迁移之前，请务必在官方文档中确认日期和替代模型。
</VerifyNote>

模型会退役，参数会改名，行为会变化。本页跟踪**破坏性变更**，让升级不再让你措手不及。如果你基于 API 开发，请定期浏览。

## 为什么重要

固定的模型 ID 终将被**弃用（deprecated）**，然后被**移除**。硬编码它的代码会失效。做一点日常维护，就能避免凌晨两点的意外。

## 生存法则

- **从配置中读取模型 ID**，不要把字面量散落在代码库各处——这样迁移只需改一行。
- **关注公告**，了解弃用日期和推荐的替代模型。
- 切换模型时，**重新运行你的[评估](/docs/foundations/evals)**——即使是“更新、更好”的模型，行为也可能发生变化。
- **在截止日期之前测试**，而不是移除之后。

## 常见的变更类型

| 变更 | 示例 | 该怎么做 |
|---|---|---|
| 模型退役 | 旧的模型 ID 停止工作 | 迁移到推荐的后继模型；重新评估 |
| 参数被取代 | 推理/预算旋钮被 `effort` 取代 | 更新调用；参见 [Thinking 与 Effort](/docs/api/thinking-and-effort) |
| 默认值变化 | 新的默认模型/行为 | 有意识地固定；确认提示词仍然有效 |
| 端点/SDK 更新 | 新的 SDK 主版本 | 阅读迁移指南；有计划地升级 |

## 当前观察清单

权威时间表在[官方模型弃用页面](https://platform.claude.com/docs/en/about-claude/model-deprecations)——迁移前请在那里确认日期。Anthropic 在退役公开发布的模型之前，至少提前 60 天通知。

### 已弃用的模型

两个公开发布的 Claude 模型已排定退役日期（2026 年 11 月 30 日核实）：

| 模型 ID | 弃用日期 | 退役日期 | Anthropic 推荐的替代模型 |
|---|---|---|---|
| `claude-sonnet-4-5-20250929` | 2026 年 9 月 30 日 | **2026 年 11 月 30 日** | `claude-sonnet-5-5` |
| `claude-opus-4-5-20251101` | 2026 年 11 月 23 日 | **2027 年 1 月 22 日** | `claude-opus-5-5` |

两个容易忽略的细节：

- **短名称也会一并下线。** Anthropic 的通知说明，每次退役都包含同一模型不带日期的 ID，因此 `claude-sonnet-4-5` 和 `claude-opus-4-5` 不是规避办法。
- **Sonnet 4.5 的日期就是 2026 年 11 月 30 日当天。** 当天核对本页时，状态表仍显示 *Deprecated*。请把任何仍然固定的 ID 视为已失效，不要等标签更新。这些日期适用于 Anthropic 运营的平台；[由合作伙伴运营的平台自行设定](https://platform.claude.com/docs/en/about-claude/model-deprecations#overview)。

这两次迁移都不是单纯的 ID 替换：替代模型会拒绝 4.5 模型曾经接受的若干内容。请遵循官方指南：[Opus 4.5 → Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide#migrating-from-claude-opus-45) 和 [Sonnet 4.5 → Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#migrating-from-sonnet-45)。

同样已弃用的还有仅限受邀使用的 `claude-mythos-preview`（2026 年 6 月 9 日弃用，退役日期待公布）——请迁移到当前需要验证的模型，自 2026 年 11 月 9 日起为 `claude-mythos-5-2`。（`claude-mythos-5` 和 `claude-mythos-5-1` 目前仍为 Active，但各自的迁移指南都指向链条上更靠后的模型，所以迁移两次是白费功夫。）

### 新近被取代：Fable 5.1 与 Mythos 5.1

**2026 年 11 月 9 日，`claude-fable-5-2` 和 `claude-mythos-5-2` 发布**，两个官方页面现在对其前代模型的描述并不一致。[模型概览](https://platform.claude.com/docs/en/models/overview)把 `claude-fable-5-1` 列在 **“Legacy models (still available)”** 下；[状态表](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status)仍将其列为 **Active**，没有宣布弃用，退役下限不早于 2027 年 9 月 1 日。两种说法都符合 Anthropic 自己的术语——*Legacy* 的意思是“不再接收更新，未来可能被弃用”，比 *Deprecated* 低一级——但两个页面说法不同，所以当日期重要时，请引用状态表。

不同寻常的是，等待也没有成本上的理由：**Fable 5.2 比 Fable 5.1 更便宜**（8/40 美元对 10/50 美元），这是 Claude 旗舰模型小版本发布中的首次。它也不是单纯的 ID 替换：在 Fable 5.1 下，thinking 块前缀检查只会在 2026 年 8 月 31 日及之后创建的账户上报错，现在则对**所有账户返回 400**，因此编辑对话历史的框架今天可能运行正常，替换后立刻失败。四项破坏性变更和迁移顺序请参见[Claude Fable 5.2：迁移实战指南](/docs/models/fable-5-2-field-guide)。

`claude-haiku-4-5-20251001` 是下一个需要关注的 ID，也是唯一一个在最早可能退役日期**之后**仍为 **Active** 的模型：该下限是 **2026 年 10 月 15 日**，已经过去。Haiku 4.5 同样列在模型概览的**旧版（legacy）模型**中，直接后继是 `claude-haiku-5-5`（2026 年 10 月 7 日发布）。截至 2026 年 11 月 30 日，官方状态表仍将其列为 **Active**，没有宣布弃用，因此两种说法并不冲突：在 Anthropic 的生命周期术语中，“legacy”表示*不再接收更新，未来可能被弃用*，比“deprecated”低一级。“不早于”的日期到来是该着手规划的信号，而不是服务中断——Anthropic 承诺至少提前 60 天通知，这个计时从通知发出开始，而不是从下限日期过去开始。两个 4.5 模型就是实例：Sonnet 4.5 的下限是 2026 年 9 月 29 日，通知于 9 月 30 日发出，两个月后退役；Opus 4.5 的通知于 11 月 23 日发出，比其 11 月 24 日的下限早*一天*，退役在通知后 60 天。如果你固定了这个 ID，现在就该安排迁移，而不是继续观望——它也不是单纯的 ID 替换：返回 400 的五项变更和返回 200 的六项变更，请参见 [Claude Haiku 5.5：10 万价格断崖](/docs/models/haiku-5-5-the-100k-price-cliff)。迁移之前，请对照[官方模型状态表](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status)确认。

### 近期已退役

- `claude-opus-4-1-20250805`（Opus 4.1）已于 **2026 年 8 月 5 日退役**——请迁移到 `claude-opus-4-8`（或直接迁移到 `claude-opus-5`）。
- `claude-opus-4-20250514`（Opus 4）和 `claude-sonnet-4-20250514`（Sonnet 4）已于 **2026 年 6 月 15 日退役**——Anthropic 列出的替代模型现在分别是 `claude-opus-4-8` 和 `claude-sonnet-5-5`。官方页面的替代模型一列会随新模型发布而更新，请重新阅读，而不要相信几个月前记下的替代模型。

调用任何已退役的 ID 现在都会返回 API 错误。如果你的代码仍固定其中之一，这就是最先要修的问题。

### 参数弃用

采样参数 `temperature`、`top_p` 和 `top_k` 正在被淘汰，**根据你发送的 API 版本，现在有两套不同的规则。**

- **在 `anthropic-version: 2023-06-01` 下**（2026 年 10 月 21 日之前发布的每个 SDK 主版本都会发送它）：在 **Claude 4.7 世代及之后的模型**上——Opus 4.7、Opus 4.8、Opus 5、Opus 5.5、Sonnet 5、Sonnet 5.5、Haiku 5.5、Fable 5、Fable 5.1、Fable 5.2、Mythos 5、Mythos 5.1、Mythos 5.2——**以及 Claude Mythos Preview** 上，把其中任何一个设为**非默认**值都会返回 **400 错误**。默认值会被接受，较旧的模型仍然接受非默认值。请看版本号而不是名称：**Haiku 5.5 会拒绝**非默认采样值，而较旧的 **Haiku 4.5 仍然接受**，Opus 4.6 和 Sonnet 4.6 也是如此。
- **在 `anthropic-version: 2026-10-21` 下**：这三个参数已被**移除**。发送其中任何一个，**在所有模型上都会返回 400，即使取参数的默认值也一样**。最新的 SDK 主版本和 `ant` CLI 已从请求类型和标志位中删除了它们。

无论哪种情况，解决办法都一样：三个都不要传，改用[提示词工程](/docs/prompting/prompting-claude)和 [Thinking 与 Effort](/docs/api/thinking-and-effort)来调节行为。唯一没有替代方案的情形，是在仍然遵守它的较旧模型上*有意调低*温度——Anthropic 文档给出的选项是停止发送该参数，或让这类请求继续使用 `2023-06-01`。关于你当前使用的版本以及随之而来的其他变化，完整说明见 [API 版本 2026-10-21](/docs/api/api-version-2026-10-21)。

请始终对照 [当前模型与定价](/docs/whats-new/models-and-pricing) 表确认你的模型 ID；如果你使用的是较旧的 ID，请规划迁移。

## 下一步

- [错误、速率限制与可靠性](/docs/api/errors-and-rate-limits)
- [当前模型与定价](/docs/whats-new/models-and-pricing)
- [评估 AI 质量（Evals）](/docs/foundations/evals)
