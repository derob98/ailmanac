# 计算机操作代理横向对比

> Source: https://derob98.github.io/ailmanac/zh-Hans/docs/models/computer-use-agents · AILmanac (CC BY 4.0) · last verified 2026-11-30

Claude、GPT 和 Gemini 现在都能操控屏幕，但各自的动作空间、坐标约定和安全关卡并不相同。到底什么会出问题，以及如何构建一个经得住考验的循环。

<LevelBadge level="advanced" />

各大实验室如今都推出了能看屏幕并在上面点击的模型。Anthropic 的 computer use 工具、OpenAI 的 `computer` 工具和 Google 的 `computer_use` 工具解决的是同一类问题——截图、决定动作、执行、再截图——但三者*在接口层面互不兼容，而且这种不兼容并不明显，直到你的点击开始偏移 40 像素才会发现*。

本页是 harness 层面的指南，不是排行榜。排行榜每月都在变；下面这些故障模式从第一个预览版发布起就没变过。

:::caution[相关安全阅读]
当代理操控的屏幕是*浏览器*时，代理还会处在 Web 依赖了 30 年的一道边界之上——参见[代理式浏览器打破了同源策略](/docs/security/agentic-browsers-same-origin)，了解 UW 关于 Atlas、Comet、Gemini in Chrome 和 Claude for Chrome 的研究发现。
:::

:::tip[相关模式]
对于*共享登录*这一变体——代理通过 [ego lite](/docs/models/browser-agents-shared-login) 及其 ego-browser skill 操控一个继承了你 cookie 的真实 Chromium 会话——上述循环会简化为“每轮一段 JavaScript”的模型，安全态势也随之反转（按设计，代理拥有你的权限）。
:::

<Callout type="objectives" items={[
  "理解三家提供商共用的代理循环——以及它们分道扬镳的三个地方",
  "修复让大多数初次尝试失败的坐标错误（Retina、降采样和图像尺寸限制）",
  "了解每家提供商的安全关卡，因为它是协议的一部分，而非可选附件",
  "诚实地解读 OSWorld：人类基线到底意味着什么",
  "正确选择推理强度——最省钱的设置并不是你猜的那个",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool">
这一领域的模型名称、beta 请求头、像素限制和基准分数变化很快。Anthropic 的 `computer_toolset_20260801` 不需要 beta 请求头，而更早的 `computer_2025…` 工具版本仍处于 beta。下面讲的*机制*是持久的；在上线之前，请对照“来源”中链接的提供商文档，重新核实任何具体的数字、请求头或模型 id。
</VerifyNote>

## 三家共用的循环

剥掉品牌外衣，三者是同一台状态机：

<Steps items={[
  {title: "发送任务和一张截图", body: "模型拿到你的指令和当前屏幕的图像。有些提供商还需要当前 URL 或最近动作的简短历史。"},
  {title: "模型返回的是动作，而不是结果", body: "点击 (x, y)。输入这段文字。在这里滚动。这是请求你的代码去做某件事——模型自己碰不到机器。"},
  {title: "由你的 harness 执行", body: "这部分归你负责。Anthropic 说得很直白：工具必须由你的应用来运行，Claude 无法直接运行。截图、鼠标、键盘都由你实现。"},
  {title: "再次截图并回传", body: "新屏幕作为工具结果返回。模型看到自己动作的后果——这就是全部的反馈信号。"},
  {title: "重复直到不再返回动作", body: "终止的标志是没有进一步的动作请求，而不是某个“完成”标记。你的循环需要自己设步数上限和停滞检测。"},
]} />

人们常忽略的推论是：**模型对世界的唯一感知就是你发给它的图像。** 下面的每一种故障，实质上都是这张图像、或它所隐含的坐标空间出了问题。

## 三者分歧在哪里

分歧不在于“谁更聪明”，而在于*契约*。

| | Anthropic (Claude) | OpenAI (GPT) | Google (Gemini) |
|---|---|---|---|
| **动作空间** | 17 个桌面原语，每个都是 `computer_toolset_20260801` 的独立成员工具：`screenshot`、`zoom`、`left_click`、`left_click_drag`、`type`、`key`、`scroll`、`hold_key`、`wait`… | 结构化 UI 动作：`click`、`double_click`、`scroll`、`type`、`keypress`、`drag`、`move`、`wait`、`screenshot` | 每种环境一套：浏览器增加 `navigate`、`go_back`、`go_forward`；移动端增加 `open_app`、`list_apps`、`long_press`；桌面端是操作系统级的鼠标键盘命令 |
| **坐标** | 你回传的截图的像素。toolset 不接收显示尺寸 | 像素；如果你缩小了截图，需要自己把坐标映射回去 | **归一化到 1000×1000 网格**（每个轴 0–999），与屏幕尺寸无关。每个动作还带有 `intent` 字段 |
| **循环管道** | 常常每轮有多个 `tool_use` 块；按顺序执行，**每一个**都要回应，并回传 `toolset_name` | `computer_call` 带一个有序的 `actions` 数组 → 以 `call_id` 为键的 `computer_call_output`；`previous_response_id` 携带历史，无需重发 | 函数调用 → 附带新截图的 `function_result` |
| **安全关卡** | 注入分类器自动扫描工具返回的内容 | 必须显式确认的 `pending_safety_checks` | 带策略类别的 `safety_decision` |
| **最擅长** | 通用桌面 / 操作系统级控制 | 桌面和浏览器，另有代码执行路径 | 浏览器、Android 移动端和桌面，按请求选择 |

决定架构的是“动作空间”这一行。Google 的浏览器和移动端动作集是**语义化**的——`go_back` 是模型可以直接说出的概念。Anthropic 的计算机操作是**机械式**的——后退意味着模型必须找到并点击后退按钮，或按下正确的组合键。语义动作只存在于环境定义了它们的地方；机械原语则到处可用。（对于只在网页内进行的工作，Anthropic 现在推荐单独的 [browser use 工具](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool)，其成员工具直接作用于页面本身。）

因此：把计算机操作代理从一家提供商移植到另一家，**不是**换个模型那么简单，而是要重写 harness 的动作执行器。请据此做预算。（与[编码代理 CLI 对比](/docs/models/coding-agent-clis-compared)是同一个教训：你真正绑定的是 harness，而不是模型。）

## 吞掉你第一周的坐标错误

这是本页价值最高的一点，因为几乎人人都会踩到，而症状看起来像是“模型点不准”。

**它并不是点不准。是你的图像和坐标空间对不上。**

三个相互独立、可以叠加的原因：

### 1. Retina / HiDPI 让图像尺寸翻倍

macOS 的 Retina 屏幕以 2 的设备像素比截图——图像分辨率是屏幕逻辑坐标的*两倍*。原样发送，模型会在一张 2880 宽的图上推理，而你的点击执行器按 1440 宽的逻辑点思考。每次点击都会稳定地、朝同一方向落在预期位置大约一半处。

解决办法：发送前缩小一半，**或者**把模型返回的坐标减半。二选一，不要都做。

### 2. 超大图像：新 toolset 直接拒绝，其他情况静默缩小

模型有图像尺寸限制——而且*同一实验室的不同模型之间*也不一样。Claude Opus 4.7 及之后的模型（包括所有支持 `computer_toolset_20260801` 的模型）接受长边最多 **2,576 像素***且*总计 **4,784 个视觉 token**（`⌈width / 28⌉ × ⌈height / 28⌉`，约 375 万像素）。更早的 Claude 模型接受 **1,568 像素**和大约 115 万像素。两个限制都要检查：一张截图可能通过长边测试，却仍超出 token 总量。

超过限制后会发生什么，现在取决于工具：

- **`computer_toolset_20260801` 会明确报错。** API 不替你缩小；过大的截图或 zoom 图像会以校验错误被拒绝。
- **其他情况下，陷阱是无声的。** 普通图像输入会**替你缩小**，旧版 computer 工具集成正是依赖这一点。随后模型返回的坐标位于*它*看到的图像空间中，而你从未得知缩放系数。OpenAI 也记录了同样的风险：即使是 `detail: "original"`，也可能缩放超出模型限制的图像。

无论哪种情况，解决办法都一样：**始终在客户端缩放**，记住系数，再自己把返回的坐标放大回去。只有旧版 Claude 工具还要求把 `display_width_px`/`display_height_px` 设为你实际发送的尺寸——toolset 会**拒绝**这些字段。

### 3. detail 设置与宽高比

在 OpenAI 的工具上，截图优先使用 `detail: "original"`：OpenAI 表示它能保留分辨率并提高点击精度，代价是更多输入 token。在 Gemini 上，记得换算：`x / 1000 * screen_width`。另外，如果缩放时没有保持宽高比，点击会落在正确的*区域*，却错过*目标*。

<PromptCard title="坐标缩放——修复方案的大致形态">
{`# Before sending: shrink to fit the model's image limit, remember the factor.
# Claude Opus 4.7 and later. Older Claude models: 1568 px and ~1.15 MP.
import math
LONG_EDGE_LIMIT, MAX_VISUAL_TOKENS = 2576, 4784

scale = min(1.0, LONG_EDGE_LIMIT / max(width, height))
sent_w, sent_h = int(width * scale), int(height * scale)
while math.ceil(sent_w / 28) * math.ceil(sent_h / 28) > MAX_VISUAL_TOKENS:
    scale *= 0.99
    sent_w, sent_h = int(width * scale), int(height * scale)
# -> send the resized image. computer_toolset_20260801 takes no display dimensions.

# After the model replies: map its coordinates back to the real screen.
real_x, real_y = model_x / scale, model_y / scale
# On a Retina capture you did NOT pre-downscale, divide by the device pixel ratio too.`}
</PromptCard>

### 症状 → 原因速查表

| 症状 | 几乎可以肯定是 |
|---|---|
| 点击总是朝同一方向偏移 | 截图像素空间中的坐标未经缩放就用到了另一尺寸的显示器上 |
| 点击落在正确区域但错过小目标 | 降采样丢失了细节，或缩放时宽高比失真 |
| 到处都不准 | 分辨率*太低*——至少试试 1280x720 |
| 模型读错细小文字（标签页标题、文件名、行号） | 它需要缩放查看，而你禁用了或没有实现 `zoom` |

**厂商自己给出的分辨率建议：** Anthropic 建议通用桌面用 1024x768 或 1280x720，Web 应用用 1280x800 或 1366x768，并明确表示避免超过 1920x1080。OpenAI 当前的示例使用 1440x900 的视口。更大*并不*更好——你为像素付了 token，随后又在降采样中把细节丢掉。

### zoom 这条逃生通道

在 `computer_toolset_20260801` 中，`zoom` 是 17 个成员之一，并且**默认开启**：要么实现它，要么用 `"configs": {"zoom": {"enabled": false}}` 将其撤下。（在旧版 `computer_20251124` 中，它在你设置 `enable_zoom: true` 之前是关闭的。）开启后，当 Claude 需要读取在截图基础分辨率下看不清的小字时，会放大某个区域：侧边栏文件名、标签页标题、状态栏文字、行号、按钮标签。

一条不那么显而易见的实操提示：如果 Claude 在你期待时*没有*缩放，通常的解决办法是针对**某个具体区域或元素**提问，而不是问整个屏幕。

### 从 `computer_20251124` 迁移

Claude Fable 5.2、Mythos 5.2、Opus 5.5、Sonnet 5.5 和 Haiku 5.5 通过 `{"type": "computer_toolset_20260801"}` 使用计算机操作功能，对它们不接受的工具版本返回 **400**，例如 Claude API 上的 `computer_20251124`。（在 Amazon Bedrock 上这些模型仍然接受它。）反过来，Opus 4.7、Opus 4.6 和 Sonnet 4.6 *只*支持 `computer_20251124`，且需要 `computer-use-2025-11-24` beta 请求头。只改 type 字符串是不够的：

<Steps items={[
  {title: "去掉旧字段", body: "删除 beta 请求头，并从 tools 条目中删除 name、display_width_px、display_height_px、display_number 和 enable_zoom。toolset 会拒绝其中的每一个字段。"},
  {title: "按 name 加 toolset_name 分发", body: "不再有 input.action。动作就是 tool_use 块的 name，该块带有 toolset_name: computer。在每个 tool_result 上回传这个 toolset_name。"},
  {title: "处理批量动作", body: "Claude 经常在一轮中返回多个动作。按顺序执行，遇到第一个失败就停止。每个块都需要结果：对被跳过的块用 is_error true 回应，内容必须原样为 'Not executed: an earlier computer action in this turn failed.' 漏掉任何一个都会导致请求失败。如果暂时无法执行批量动作，请在 tool_choice 中设置 disable_parallel_tool_use。"},
  {title: "在每个块之前确认，而不是每一轮", body: "一个批次可能在单轮内完成一个多步操作。如果由人工审批有后果的动作，请在每个块执行前检查。"},
  {title: "遵守 key 的 repeat", body: "key 成员接受可选的 repeat，范围 1 到 100。忽略未知字段的处理器只会按一次键。"},
  {title: "停止裁剪旧截图", body: "在 Fable 5.2、Fable 5.1、Mythos 5.2、Mythos 5.1、Opus 5.5、Sonnet 5.5 和 Haiku 5.5 上，删除较早的截图会使历史中其后的所有 thinking 块失效。单次请求超过 20 张图像时，所有图像都适用更严格的单图尺寸限制，因此应缩得更小，而不是裁剪历史。"},
]} />

## 安全关卡是协议的一部分

不要把它当成外挂件。在这三套 API 中，安全机制都会改变你的循环形态。

**Anthropic** 训练模型抵御提示注入，*并且*在使用计算机操作工具时自动对你的提示运行分类器。当分类器在**工具返回的内容（例如截图）**中发现疑似注入时，会引导模型在行动前核实该指令是否真的来自用户。有人在场时这很好，但不适合无人值守的流水线——因此提供了退出选项，需联系支持团队开通。

**OpenAI** 给出 `pending_safety_checks`，你的代码必须显式确认（`acknowledged_safety_checks`）后循环才能继续。关卡握在你手里，跳过它是你在代码里做出的决定。

**Google** 返回 `safety_decision`——允许、`require_confirmation` 或阻止——依据的策略类别包括 `FINANCIAL_TRANSACTIONS`、`COMMUNICATION_TOOL`、`ACCOUNT_CREATION`、`SENSITIVE_DATA_MODIFICATION` 和 `LEGAL_TERMS_AND_AGREEMENTS`。部分类别可以覆盖，但 Google 提醒模型仍可能询问，所以务必始终处理该决定。截图的提示注入筛查可选择开启。

威胁真实而具体：**截图是不可信输入。** 网页上、图片里、代理打开的 PDF 中呈现的文字——全都通过与你的指令相同的通道到达模型。Anthropic 自己的文档指出，在某些情况下，即使内容中的指令与你的指令冲突，Claude 也会照做。各家提供商的缓解措施都收敛到同样三条规则：隔离环境、高影响动作保留人工介入、把屏幕上的一切视为敌对内容。

如果代理需要登录，风险会急剧上升——凭据加上可注入内容是这一领域最糟糕的组合。防御手册参见[保护本地与混合代理](/docs/models/securing-local-and-hybrid-agents)和[提示注入](/docs/security/prompt-injection)。

## 诚实地解读 OSWorld

**OSWorld** 是大家共用的标尺，而且是把好尺子，因为很难作弊：它把代理放进装有真实应用的真实操作系统，用**基于执行结果**的验证来评分——脚本检查文件是否真的保存了，而不是代理是否声称保存了。该基准包含 **369 个任务**（标准评测集为 361 个，因为少数 Google Drive 任务需要手动配置），附带 **134 个基于执行的评估函数**。OSWorld-Verified 是清理后的修订版，修复了社区报告的损坏样例，并在 AWS 上把评测时间缩短到约一小时。

有两个数字值得放在一起看：

- **人类基线约为 72.4%。** 不是 100%。这些任务确实繁琐，人类也会搞砸。
- **OSWorld 发布时，最好的模型只得了 12.24%。**

如今前沿代理报告的分数已达 70 多乃至更高——这意味着“代理在计算机操作上达到了人类水平”这一标题*在算术上站得住，在实践上有误导性*。基准分数是**模型 + harness + 脚手架**的共同结果，和编码基准一模一样（见[能力与可靠性的差距](/docs/frontiers/the-capability-reliability-gap)）。你的 harness 不是他们的 harness。而且单任务 75% 的成功率会残酷地复合：一个八步流程，每步可靠度 95%，整体成功率约为 66%。

把 OSWorld 当作*能力*存在的证据，把你自己的评测集当作你的*产品*可用的唯一证据。

## 没人料到的推理强度结论

Anthropic 的内部基准给出的建议与常见直觉相反。它只针对使用旧版 `computer_20251124` 工具的模型发布，因此在更新的模型上应把它当作待验证的假设（其中好几个本来就无法关闭思考）：

- **Opus 4.7：** 默认使用 `high` 强度；高吞吐或对成本敏感的负载降到 `low`。
- **Sonnet 4.6 和 Opus 4.6：** `medium` 的精度成本比最佳。**避免使用 `max`**——在 UI 任务上它只增加 token 成本，不提升精度。
- 反直觉的一点：在这些模型上，**`low` 强度消耗的输出 token 比完全关闭思考*更少*。** 少量思考能避免错误，错误会让你重试——而重试花的 token 远多于思考本身。

所以在这些模型上，对计算机操作来说，“关掉思考省钱”往往是错的。

模型选择上还有一个细节，同样限于 `computer_20251124` 的模型：机械点击精度与智能并不是同一个维度。Sonnet 4.6 在点击上的机械精度*高于* Opus 4.6，在截图被大幅缩小时也更稳健。Opus 4.7 缩小了这一差距并提高了像素上限，因此从一开始就不需要缩得那么狠。

<Flashcards cards={[
  {front: "为什么在 Mac 上点击会落在预期位置的一半处？", back: "Retina 以设备像素比 2 截图——截图是逻辑坐标空间的 2 倍。把图像缩小一半，或把返回的坐标减半。二选一。"},
  {front: "为什么服务端图像缩小是个陷阱？", back: "模型返回的坐标位于它所看到的图像空间中，而你从未得知缩放系数。computer_toolset_20260801 现在改为用校验错误拒绝过大的截图。始终在客户端缩放。"},
  {front: "Claude 计算机操作的图像限制", back: "Opus 4.7 及之后：长边 2,576 px、4,784 个视觉 token。更早的模型：1,568 px、约 1.15 MP。使用 computer_toolset_20260801 时，任何超限图像都会被拒绝。"},
  {front: "OSWorld 人类基线", back: "约 72.4%——不是 100%。任务确实很难，最初最好的模型分数是 12.24%。"},
  {front: "Claude 计算机操作最省钱的推理强度", back: "不是“关闭”。在 Sonnet 4.6 / Opus 4.6 上，`low` 的输出 token 比关闭思考更少，因为错误越少，重试越少。UI 任务避免使用 `max`。"},
  {front: "Gemini 与 Anthropic 的动作空间对比", back: "Gemini 按环境选择动作集，浏览器（navigate、go_back）和移动端（open_app）有语义动作，坐标归一化为 0–999。Claude 计算机操作是以截图像素为坐标的机械式桌面原语。"},
  {front: "safety_decision / pending_safety_checks", back: "Google 按策略类别返回 safety_decision（允许 / require_confirmation / 阻止）；OpenAI 返回 pending_safety_checks，你的代码必须确认后才能继续。关卡在循环之内，而不是在其外围。"},
]} />

## 经得住实战的 harness

<Steps items={[
  {title: "永远先上沙箱", body: "一个里面没有任何值钱东西的容器或虚拟机。每家提供商都这么说，而且都是认真的：代理迟早会点到你没打算让它点的东西。"},
  {title: "固定坐标空间", body: "截图，在客户端缩放到模型的限制以内，保留缩放系数（或从 Gemini 的 0–999 网格换算）。写一次，之后再也不用操心。"},
  {title: "给循环设上限", body: "终止条件是“不再返回动作”——如果代理卡在一个关不掉的模态框里，这个条件永远不会触发。加上最大步数预算和停滞检测器（连续 N 次截图完全相同）。"},
  {title: "明确决定安全关卡策略", body: "要么人在回路中，要么无人值守、启用退出选项并缩小影响范围。别等到某个确认提示卡死了你的 cron 任务才意外发现。"},
  {title: "做第二个功能之前先建好十个任务的评测集", body: "像 OSWorld 那样用执行结果验证：检查世界是否改变，而不是代理是否声称改变了。关于你的系统，只有这个数字有意义。"},
  {title: "能用 API 就别用像素", body: "最可靠的计算机操作代理，是那个不必操作计算机的代理。如果目标系统有 API、MCP 服务器或 CLI，那条路更快、更便宜，可靠性高出几个数量级。屏幕是备选方案，不是目标。"},
]} />

最后这一步是战略性的。计算机操作是没有 API 的软件的万能适配器——遗留桌面应用、供应商门户、任何藏在登录后面又无法集成的东西。它是个了不起的权宜之计，但终究是权宜之计。请先考虑 [MCP 和真正的工具](/docs/models/claude-mcp-local-tools)。

<Quiz questions={[
  {
    q: "你的计算机操作代理点击总是朝同一方向偏移。最可能的原因是什么？",
    options: [
      "模型智能不足以应对 UI 任务",
      "截图像素空间中的坐标未经缩放就应用到了另一尺寸的显示器上",
      "屏幕分辨率对该应用来说过高",
      "需要开启扩展思考"
    ],
    answer: 1,
    explain: "稳定的单向偏移是坐标空间不匹配的典型特征——经典情形是 Retina 2x 截图，或你缩放了截图却没有把返回的坐标放大回去。在客户端缩放并保留系数。"
  },
  {
    q: "当某个 API 会自动缩小超大截图时，为什么依赖它是个 bug 而不是便利？",
    options: [
      "它让请求变慢",
      "它会丢掉模型需要的颜色信息",
      "模型返回缩小后图像空间中的坐标，而你永远不知道用来映射回去的缩放系数",
      "它会导致请求被拒绝"
    ],
    answer: 2,
    explain: "缩放发生在服务端，所以你的代码没有缩放系数。模型的坐标是正确的——只是针对一张你从未见过的图像。在客户端缩放，让系数掌握在你手里。（Claude 的 computer_toolset_20260801 则是拒绝超大截图。）"
  },
  {
    q: "在 Sonnet 4.6 上做 Claude 计算机操作时，哪种推理强度设置通常消耗的输出 token 最少？",
    options: [
      "完全关闭思考",
      "low",
      "max",
      "成本完全相同"
    ],
    answer: 1,
    explain: "反直觉但有文档依据：`low` 的输出 token 比关闭思考更少，因为少量推理可以避免错误，而错误引发的重试代价远高于思考本身。`max` 在 UI 任务上只加成本不加精度。"
  },
  {
    q: "OSWorld 的人类基线约为 72%。这对一个得分 75% 的代理意味着什么？",
    options: [
      "该代理超越人类，任何 UI 任务都可直接投产",
      "该基准已损坏，应当忽略",
      "它在单任务平均表现上越过了一道很高的门槛——但分数是模型加 harness 的结果，多步可靠性会向下复合",
      "意味着该代理在你的工作流上有 75% 的成功率"
    ],
    answer: 2,
    explain: "数字是真的，但它是模型、harness 和脚手架的组合结果，而非可移植的模型分数。而且逐步成功率会复合：八步每步 95%，端到端只有约 66%。请建立你自己的、基于执行验证的评测。"
  },
  {
    q: "为什么截图被视为不可信输入？",
    options: [
      "截图可能在图像编码中携带恶意软件",
      "屏幕上呈现的文字与你的指令走同一条通道到达模型，因此页面内容可能充当注入指令",
      "截图对 API 来说总是太大",
      "模型无法可靠地读取图像中的文字"
    ],
    answer: 1,
    explain: "这就是通过像素进行的提示注入。Anthropic 的文档指出，Claude 有时会遵循内容中发现的指令，即使它们与你的指令冲突。因此才有自动截图分类器、Google 的 safety_decision 和 OpenAI 的 pending_safety_checks——关卡内置在协议中。"
  }
]} />

## 来源与延伸阅读

- [Anthropic — Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) —— 成员工具、批量动作、从 `computer_20251124` 迁移、图像限制、坐标缩放、注入分类器。
- [OpenAI — Computer use guide](https://developers.openai.com/api/docs/guides/tools-computer-use) 与[集成示例](https://developers.openai.com/api/docs/guides/tools-computer-use-integration) —— `computer_call` / `computer_call_output` 循环、安全检查、截图 detail 设置。
- [Google — Gemini computer use](https://aistudio.google.com/docs/computer-use) —— 浏览器、移动端和桌面端的动作集与归一化坐标；`safety_decision` 策略类别。
- [OSWorld](http://osworld-v1.xlang.ai/) 与 [xlang-ai/OSWorld](https://github.com/xlang-ai/OSWorld) —— 基准本身、基于执行的验证方式和人类基线。
- [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) —— `computer-use-demo` 参考实现（容器、虚拟显示器、代理循环）。
- [openai/openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) —— OpenAI 的计算机操作参考 harness。
- [browser-use/browser-use](https://github.com/browser-use/browser-use) —— 一个广泛使用、不绑定模型的浏览器代理 harness，适合只需浏览器场景又不想自己写循环的情况。


## 下一步

- [面向 AI 代理的共享登录浏览器：ego lite 模式](/docs/models/browser-agents-shared-login)
- [不靠像素的桌面代理](/docs/models/desktop-agents-accessibility-tree) —— 完全不同的另一种架构：读取操作系统的无障碍树而不是屏幕，上述坐标错误就不复存在。内容涵盖 ref 契约、失败即关闭的解析方式，以及本页每个循环同样需要的“已送达与未送达”重试规则
