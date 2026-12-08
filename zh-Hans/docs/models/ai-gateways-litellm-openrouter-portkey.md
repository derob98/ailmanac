# AI 网关：LiteLLM、OpenRouter、Portkey、Vercel

> Source: https://derob98.github.io/ailmanac/zh-Hans/docs/models/ai-gateways-litellm-openrouter-portkey · AILmanac (CC BY 4.0) · last verified 2026-07-27

生产级 AI 网关是应用与各种模型（Claude、GPT、Gemini、Llama）之间缺失的那台路由器。比较 LiteLLM、OpenRouter、Portkey 和 Vercel AI Gateway，然后让 Claude Code 走你自己的代理。

<LevelBadge level="intermediate" />

一旦你的产品要对接不止一个模型，直接调用 SDK 的做法就开始出现裂缝。每家提供商都有自己的密钥、自己的速率限制、自己的故障时间表和自己的账单。**AI 网关**是位于你的代码与所有模型（Claude、GPT、Gemini、Llama、Kimi、DeepSeek、本地 Ollama）之间的一小块基础设施，把“N 个脆弱的集成”变成“一个由你掌控的端点”。本页比较 2026 年真正被部署到生产环境的四个网关——**LiteLLM、OpenRouter、Portkey 和 Vercel AI Gateway**——并演示杀手级工作流：把 **Claude Code** 指向你自己的网关，让一个代理为整个团队处理路由、预算、日志和故障回退。

<Callout type="objectives" items={[
  "理解什么是 AI 网关，以及它解决的五个问题（多提供商、一个 API；故障回退；虚拟密钥；支出上限；可观测性）",
  "从延迟、价格、能否自托管以及各自强项等方面比较 LiteLLM、OpenRouter、Portkey 和 Vercel AI Gateway",
  "用 ANTHROPIC_BASE_URL 和虚拟密钥让 Claude Code 走你自己的 LiteLLM 代理，使团队共享限额和日志",
  "配置 OpenRouter 回退，让 Claude 故障时静默切换到 GPT 或 Gemini，而不是让用户看到 5xx",
  "理解 2026 年 3 月的 LiteLLM 供应链事件，以及如何在生产环境安全地锁定版本",
]} />

## 问题：每家提供商一个直连 SDK 无法扩展

第一次接入 Claude 只需改两行：`pip install anthropic`，设置 `ANTHROPIC_API_KEY`，完事。第二次——比如你想在 Anthropic 限流时回退到 GPT-5.4——抽象就破裂了。现在你有两套请求格式不同的 SDK、两个控制台、两张账单、两套 API 密钥轮换节奏和两套重试逻辑。再为 Gemini 加第三套、为本地 Ollama 加第四套，每个产品决策（“把这个团队限制在每月 500 美元”“记录每条提示词以供审查”“允许客户自带密钥”）都会变成 N 份实现，而不是一份。

AI 网关把这些管道工作集中到一处。具体来说，生产级网关为你提供：

- **所有提供商统一的请求格式。** 多数网关使用 OpenAI Chat Completions API（或 Anthropic Messages，或两者兼有），并在底层翻译给真正的提供商。
- **回退与路由。** 先试 Claude；遇到 429 或 5xx 就改用 GPT 或 Gemini 重试，调用方毫无察觉。延迟上限和内容审核拒绝同理。
- **虚拟密钥。** 按用户或服务发放密钥，映射到一部分模型，带独立预算和速率限制——失控脚本无法掏空整个账户。
- **支出上限与日志。** 每个请求都被打标签、计价并存储。无需动 Anthropic 或 OpenAI 即可吊销密钥，也能向合规部门证明什么内容发到了哪里。
- **缓存。** 提示缓存（精确匹配）和语义缓存（近似匹配）让重复流量变成免费命中。

并非每个团队都需要全部五项。但只要其中两项进入你的路线图，运行一个网关就比为每家提供商重新发明它们更便宜。

---

## 真正用于生产的四个网关

没有唯一的“赢家”——四个领先者占据设计空间的不同角落（自托管与托管、开源与专有、极简与控制面板）。

| 网关 | 部署方式 | 定价模式 | 最擅长 | 不适合 |
|---|---|---|---|---|
| **LiteLLM** | 自托管（Docker）或 SDK | 免费（开源）；SSO/审计需 Enterprise 版 | 带虚拟密钥和预算的团队代理，无按 token 加价，一份配置对接 100+ 提供商 | 没有 DevOps 来运维 Postgres + Redis 的团队 |
| **OpenRouter** | 仅托管 | 提供商价格 + 约 5.5% 的充值手续费，无按请求加价 | 零运维、一个密钥访问 300+ 模型；非常适合让用户自选模型的产品 | 需要自托管或数据驻留的合规型组织 |
| **Portkey** | 开源网关（npx）或托管云 | 开源版免费；云版按用量分级 | 亚毫秒级网关延迟、语义缓存、护栏、金丝雀测试——“控制面板”路线 | 只想要最简单密钥聚合器的团队 |
| **Vercel AI Gateway** | 仅托管 | 提供商价格，无 token 加价；随 Vercel 套餐免费 | 已在 Vercel 上、希望统一 AI SDK v5/v6 + Anthropic Messages + OpenAI Responses API 的开发者 | 非 Vercel 基础设施或物理隔离部署 |

首先要定的关键维度：**自托管还是托管**。如果数据不能离开你的 VPC（受监管行业、欧盟数据驻留、企业隐私审查），你需要可自托管的网关——LiteLLM 或 Portkey 开源版。如果宁愿花钱请别人运维，OpenRouter 或 Vercel AI Gateway 一键即可。

第二个维度：**你到底需要多少控制面**。如果你是一个人的产品，只想并排试用 Kimi K3、Claude 和 Grok 而不注册三次，OpenRouter 就足够了。如果你是 20 人的组织，财务要按团队看月度支出、安全要带轮换的虚拟密钥、平台组要 Grafana 指标，那就基于 LiteLLM 或 Portkey 来建。

<VerifyNote lastVerified="2026-07-27" source="https://docs.litellm.ai/docs/simple_proxy">
网关的功能和价格变化很快。核实日期当天测得的两个例子：OpenRouter 对**购买额度收取 5.5% 的平台费**（不是按请求收费）；Portkey 开源网关宣称**开销低于 1ms**，而托管版 OpenRouter 通常增加 **100–150ms**。做决定前请对照各厂商当前的定价页和状态页。上面的分类（自托管与托管、极简与控制面板）是稳定的，其背后的具体数字并不稳定。
</VerifyNote>

---

## 杀手级工作流：让 Claude Code 指向你自己的 LiteLLM 代理

Claude Code 最少为人知的秘密是它会遵循 `ANTHROPIC_BASE_URL` 和 `ANTHROPIC_AUTH_TOKEN`。把它们设为你的网关，Claude Code 就不再直接访问 `api.anthropic.com`——而是访问*你的*代理，由代理用*你*掌控的认证转发给 Anthropic（或任何地方）。对团队来说，这一下改变三件事：

- **每位开发者一个虚拟密钥。** 在代理界面中发放和吊销。`.env` 文件里不再有共享的根凭证。
- **按开发者的预算和日志。** 代理给每个请求打标签，“昨天那 300 美元是谁花的”只是一次数据库查询，而不是一场事故。
- **模型别名。** 可以在代理上固定 `claude-sonnet-4-6`，模型弃用时只需改一行配置，而不是全仓库 grep。

三步启动一个最小代理：

<Steps items={[
  {title: "安装带 proxy 附加项的 LiteLLM", body: "在全新的 venv 中或通过 uv：uv tool install 'litellm[proxy]'。这会同时装上网关服务器（FastAPI + 管理界面）和客户端 SDK。"},
  {title: "编写 config.yaml，列出要开放的 Claude 模型", body: "左侧的模型 ID 是调用方看到的别名（随你取）；右侧的 litellm_params.model 是真实的提供商路由。把 ANTHROPIC_API_KEY 放在环境变量里，不要写进文件。"},
  {title: "启动代理并让 Claude Code 指向它", body: "运行 litellm --config config.yaml（默认端口 4000）。然后把 ANTHROPIC_BASE_URL 设为代理 URL，把 ANTHROPIC_AUTH_TOKEN 设为虚拟密钥。Claude Code 会在不知情的情况下把每次调用都经由代理。"},
]} />

让这一切生效的配置文件：

<PromptCard title="config.yaml — LiteLLM 背后的 Claude Sonnet/Opus/Haiku">
{`model_list:
  - model_name: claude-opus-4-7
    litellm_params:
      model: anthropic/claude-opus-4-7
      api_key: os.environ/ANTHROPIC_API_KEY
  - model_name: claude-sonnet-4-6
    litellm_params:
      model: anthropic/claude-sonnet-4-6
      api_key: os.environ/ANTHROPIC_API_KEY
  - model_name: claude-haiku-4-5-20251001
    litellm_params:
      model: anthropic/claude-haiku-4-5-20251001
      api_key: os.environ/ANTHROPIC_API_KEY

litellm_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
  # Optional: enable exact-match prompt caching
  cache: true
  cache_params:
    type: redis
    host: os.environ/REDIS_HOST`}
</PromptCard>

然后，在任一开发者的 shell 中：

<PromptCard title="让 Claude Code 指向代理（每位开发者的 .env）">
{`export ANTHROPIC_BASE_URL="https://llm.internal.example.com"
export ANTHROPIC_AUTH_TOKEN="sk-team-alice-9f4c..."   # a VIRTUAL key issued by the proxy

# now every Claude Code call goes through YOUR gateway
claude --model claude-sonnet-4-6`}
</PromptCard>

不那么显而易见的收益是**虚拟密钥**。主密钥仅供管理员使用，绝不下发到笔记本。每位开发者拿到的虚拟密钥*只映射到你允许的模型*，有*自己的月度预算*，并可*在几秒内吊销*而无需轮换底层的 Anthropic 密钥。笔记本丢了，你只需删掉 Postgres 里的一行——而不是切断整个团队的访问。

> **注意：** 同样的环境变量也适用于 Anthropic 的 Bedrock 和 Vertex 集成，但实验性 beta 功能存在边界情况。对于 Bedrock 部署，LiteLLM 文档建议在 `~/.claude/settings.json` 中设置 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`，以避免请求头兼容性问题。

---

## 杀手级工作流 #2：用 OpenRouter 静默回退

如果不想托管任何东西，OpenRouter 的回退数组是实现“Claude 返回 429 时静默换个模型重试”的最短路径。你发送一个有序列表，OpenRouter 自上而下遍历，返回第一个作答的模型。

<PromptCard title="一次请求完成 Claude → GPT → Gemini 回退（OpenRouter）">
{`import openai

client = openai.OpenAI(
    api_key="YOUR_OPENROUTER_KEY",
    base_url="https://openrouter.ai/api/v1",
)

response = client.chat.completions.create(
    model="anthropic/claude-sonnet-5.5",
    extra_body={
        # Ordered fallback. If the first model 429s, is down, or is
        # rejected by moderation, OpenRouter tries the next one.
        "models": [
            "anthropic/claude-sonnet-5.5",
            "openai/gpt-5.4",
            "google/gemini-2.5-pro",
        ],
    },
    messages=[{"role": "user", "content": "Explain B-trees in one paragraph."}],
)

# 'model' in the response tells you which one actually answered.
print(response.model, "->", response.choices[0].message.content)`}
</PromptCard>

初次尝试时人们常忽略三点：

- **按实际作答的模型计费**，而不是你请求的那个。如果 Claude 失败、GPT-5.4 作答，该请求按 OpenRouter 的 GPT-5.4 价格收费。
- **触发回退的不只是 5xx。** 限流、提供商宕机、上下文长度校验错误和内容审核拒绝都会切到下一个模型。最后一项是最锋利的边缘——某提供商的“审核”拒绝可能静默路由到更宽松的提供商，这未必是你想要的。要像审查 ACL 一样仔细审查回退列表。
- **不能混用 `models` 与 `fallbacks`。** Anthropic 格式的 Messages 端点使用另一种 `fallbacks` 数组。同一请求中同时发送两个键会返回 400。选定你的客户端使用的格式并坚持用它。

---

## 2026 年 3 月 LiteLLM 供应链事件：实际该怎么做

**2026 年 3 月 24 日** 10:39 UTC，攻击者在 PyPI 上发布了两个恶意 LiteLLM 版本——**v1.82.7 和 v1.82.8**。此前他们通过入侵在 LiteLLM CI/CD 流水线中运行的安全扫描器 **Trivy**，窃取了维护者的 PyPI 凭证。PyPI 于 13:38 UTC（约三小时后）隔离了这些包。暴露窗口内发生了数万次下载。载荷是带持久化机制的信息窃取器（一个 `litellm_init.pth` 文件，每次调用 Python 时运行、收集凭证并安装 systemd 后门）。归因指向被追踪为 **TeamPCP** 的组织，该组织同样入侵了 Trivy 和 Checkmarx KICS。

只要你在任何环境中运行 LiteLLM，就执行一次以下步骤，并写进平台手册：

<Steps items={[
  {title: "锁定到已知安全的版本", body: "v1.82.6 及更早版本是干净的。v1.83.0 及之后版本（经 LiteLLM 重建的 CI/CD v2 流水线发布）是干净的。介于两者之间的都应卸载，并视该环境已被污染。官方 Docker 镜像（ghcr.io/berriai/litellm）未被入侵——事件仅限 PyPI。"},
  {title: "检查持久化文件", body: "在 site-packages 中搜索 litellm_init.pth。如果存在，视该机器已失陷：轮换环境变量或磁盘上出现过的所有凭证（Anthropic、OpenAI、云、数据库、SSH、K8s 令牌），并对 systemd 后门做取证扫描。"},
  {title: "用 cosign 验证 Docker 镜像签名", body: "自 v1.83.0-nightly 起，LiteLLM 为镜像签名。上线前用 cosign 验证，可在容器层拦住此类事件重演。"},
  {title: "生产环境优先使用容器镜像而非 pip install", body: "Docker 镜像躲过了攻击，PyPI wheel 没有。这是一个持久的信号：对持有 API 密钥的联网服务，运行锁定版本的容器比在共享主机上用 pip 安装的 venv 更安全。"},
  {title: "增加出站流量告警", body: "恶意软件回连 models.litellm[.]cloud 和 checkmarx[.]zone——两者都不合法。生产 LLM 代理上的出站白名单能尽早发现这类攻击。"},
]} />

更广泛的教训不是“别用 LiteLLM”，而是“假定 AI 技术栈中的每个依赖，包括安全扫描器，都可能成为投递载体”。锁定版本、签名镜像，并把网关放在只能访问模型提供商的网段中。

<VerifyNote lastVerified="2026-07-27" source="https://docs.litellm.ai/blog/security-update-march-2026">
安全版本指引已于上述日期对照 LiteLLM 官方事件公告和 PyPI 事件报告核实。在生产环境安装或升级 LiteLLM 之前，请在厂商安全页面重新核对当前安全版本及后续 CVE。
</VerifyNote>

---

## 按你的情况选择网关

<Steps items={[
  {title: "有几家提供商？基础设施谁来运维？", body: "一两家提供商、小团队 → 跳过网关，直连 SDK 就好。三家及以上，或团队里“密钥在谁手上”很重要 → 上网关。有 DevOps 和隐私要求，就自托管 LiteLLM 或 Portkey 开源版。宁愿花钱请人运维，就选 OpenRouter（仅托管）或 Vercel AI Gateway（如果你本来就部署在那里，非常合适）。"},
  {title: "需要虚拟密钥、预算和按团队统计支出吗？", body: "需要 → LiteLLM（原生、成熟）或 Portkey（原生，外加语义缓存）。不需要 → OpenRouter 或 Vercel AI Gateway 更轻量。"},
  {title: "需要在一次请求内跨提供商路由吗？", body: "OpenRouter 的 models[] 和 Vercel AI Gateway 的 provider-options 回退是最短路径。LiteLLM 也能通过配置中的 fallbacks: 实现，但写起来更像规则引擎，而不是一行数组。"},
  {title: "主要使用方是 Claude Code 吗？", body: "那 LiteLLM 遥遥领先——它是唯一为 ANTHROPIC_BASE_URL + 虚拟密钥模式提供一流文档的网关，十人 Claude Code 团队挂在一个代理后面即可直接工作。"},
  {title: "受监管或物理隔离？", body: "只能自托管：LiteLLM 代理容器，或通过 npx @portkey-ai/gateway 运行 Portkey 开源版。把代理的出站流量限制在获准访问的提供商。"},
]} />

生产中常见的组合：

- **独立开发者 / 原型：** 直接用 OpenRouter。一个密钥，300+ 模型，搞定。
- **以 Claude 为主的小团队：** LiteLLM 代理接 Anthropic + 一家回退提供商，每位工程师一个虚拟密钥，Redis 提示缓存。
- **Vercel 原生产品：** Vercel AI Gateway 配合 AI SDK；为冷门模型把 OpenRouter 加为 `provider-options` 回退。
- **受监管 / 欧盟：** 在 VPC 内自托管 LiteLLM 或 Portkey 开源版，前面加 Presidio 做 PII 脱敏（脱敏模式见 [Claude + 本地模型](/docs/models/claude-plus-local-models)）。
- **重复流量很大的 AI 产品：** Portkey（据 Portkey 自己的案例研究，语义缓存在聊天类负载上通常带来 30–50% 的成本下降——相信这类标题数字之前先用自己的流量验证）。

---

## 网关解决不了什么

网关是中间件——改变的是你*如何*访问模型，而不是*哪个*模型合适。两件事仍需实打实的工作：

- **提示词可移植性。** Claude、GPT 和 Gemini 对同一提示词的回答不同，系统提示词的惯例也各异。网关不会为回退提供商改写你的提示词——那是[跨模型移植提示词](/docs/models/porting-prompts-across-models)和[跨 AI 翻译](/docs/prompting/cross-ai-translation)要解决的。
- **评测。** 网关让两个模型在同一请求上做 A/B 很容易，但无法告诉你哪个在**你的**任务上真正更好。更换默认模型前先做真正的评测（见 [Evals](/docs/power-user/evals)）。

常见错误是装了网关就认为“多模型”完成了。网关是传输层；可移植性和评测是产品层。

---

<Quiz title="自测一下" questions={[
  {q: "当你使用两家以上提供商时，在应用和模型提供商之间放置 AI 网关的首要原因是什么？", options: ["前沿模型经网关比直连更便宜", "网关让虚拟密钥、预算、回退和统一日志成为一份实现，而不是每家提供商各一份", "网关让 token 生成速度提升超过 20%"], answer: 1, explain: "网关把横切关注点（认证/虚拟密钥、预算、回退、日志、缓存）集中到一处，免得每个 SDK 重复实现。它通常不改变单 token 成本（OpenRouter 收少量充值手续费；其他多数没有 token 加价），也不会加速模型推理本身。"},
  {q: "你用 ANTHROPIC_BASE_URL 让 Claude Code 指向 LiteLLM 代理。ANTHROPIC_AUTH_TOKEN 应该是什么？", options: ["原样转发的 Anthropic 根 API 密钥", "代理的主密钥（管理员凭证）", "代理发放的虚拟密钥，限定于允许的模型并带独立预算"], answer: 2, explain: "你需要每位开发者一个虚拟密钥，这样可以按用户吊销、设预算和记日志，而不动共享的 Anthropic 凭证。主密钥仅供管理员，绝不应下发到笔记本；真正的 Anthropic 密钥放在代理上，而不是开发者机器上。"},
  {q: "OpenRouter 的回退数组在第一个模型失败时切到下一个。下列哪种情况会触发它？", options: ["仅网络 5xx 错误", "5xx 错误、限流、宕机、上下文长度错误以及内容审核拒绝", "仅限流（429）"], answer: 1, explain: "OpenRouter 把审核拒绝也视为回退触发条件，这常令人意外。更严格的提供商可能静默切到更宽松的提供商。要像审查 ACL 一样仔细审查回退列表。"},
  {q: "你需要在生产环境安装 LiteLLM。2026 年 3 月事件之后哪些版本是安全的？", options: ["任何版本，PyPI 已全部清理", "v1.82.6 及更早版本，或 v1.83.0 及之后版本（v1.82.7 和 v1.82.8 已被入侵）", "仅 v2.0.0 之后的版本"], answer: 1, explain: "只有 v1.82.7 和 v1.82.8 是恶意版本（在 2026 年 3 月 24 日约 3 小时的窗口内上传，随后被 PyPI 隔离）。v1.82.6 及更早版本干净；v1.83.0+ 由 LiteLLM 重建的 CI/CD v2 流水线发布，同样干净。官方 Docker 镜像从未受影响。"},
  {q: "你是部署在 Vercel 上的独立开发者，想用一个下午试 Claude、GPT 和 Gemini。最合适的是？", options: ["带 Postgres 和 Redis 的自托管 LiteLLM", "Vercel AI Gateway 或 OpenRouter——托管、一个密钥、零基础设施", "用 LangChain 自己写聚合器"], answer: 1, explain: "对没有运维负担的独立开发者，托管网关就够了。如果本来就部署在 Vercel，Vercel AI Gateway 是原生选择；OpenRouter 是通用选项（一个密钥 300+ 模型）。在你需要虚拟密钥和按团队预算之前，自托管 LiteLLM 属于过度设计。"},
]} />

<Flashcards title="AI 网关速览" cards={[
  {front: "AI 网关（定义）", back: "应用与模型提供商之间的中间件。一种请求格式，背后 N 家提供商，外加虚拟密钥、预算、回退、日志和缓存。"},
  {front: "LiteLLM", back: "自托管开源代理（或 SDK）。免费，100+ 提供商，原生虚拟密钥和预算，经 ANTHROPIC_BASE_URL 提供一流的 Claude Code 集成。生产环境需要 Postgres + Redis。"},
  {front: "OpenRouter", back: "仅托管的聚合器，一个密钥用 300+ 模型，约 5.5% 充值手续费，通过 models[] 数组提供一流回退。最适合让用户选模型的零运维产品。"},
  {front: "Portkey", back: "开源网关（npx）或托管云。开销低于 1ms、语义缓存、护栏、金丝雀。“控制面板”路线。"},
  {front: "Vercel AI Gateway", back: "仅托管，无 token 加价，统一 Anthropic Messages + OpenAI Responses + OpenAI Chat Completions。原生适配 Vercel 部署。"},
  {front: "虚拟密钥", back: "网关发放的密钥，限定可用模型，按用户设预算，可独立于底层提供商密钥吊销。绝不要把主密钥或根 API 密钥发到笔记本上。"},
  {front: "OpenRouter models[] 回退", back: "extra_body 中的有序数组；OpenRouter 逐个尝试并返回第一个作答的模型。在 5xx、限流、宕机、上下文错误以及审核拒绝时触发。按实际作答的模型付费。"},
  {front: "LiteLLM v1.82.7/1.82.8（2026 年 3 月）", back: "供应链攻击（TeamPCP）导致的被入侵 PyPI 版本。安全版本：v1.82.6 及更早，或 v1.83.0+。Docker 镜像 ghcr.io/berriai/litellm 未受影响。搜索 litellm_init.pth 以发现持久化文件。"},
  {front: "网关解决不了的问题", back: "提示词可移植性（Claude / GPT / Gemini 偏好不同的表述）和评测（网关能做 A/B，但无法判断哪个模型更适合你的任务）。"},
]} />

<Callout type="takeaways" items={[
  "AI 网关是应用与各种模型之间缺失的路由器——它的意义在于让虚拟密钥、预算、回退、日志和缓存成为一份实现，而不是每家提供商各一份",
  "先按两个维度选型：自托管与托管（LiteLLM/Portkey 开源版对 OpenRouter/Vercel），极简与控制面板（OpenRouter/Vercel 对 LiteLLM/Portkey）",
  "Claude Code 杀手级工作流：把 ANTHROPIC_BASE_URL 指向自己的 LiteLLM 代理并按开发者发放虚拟密钥——团队获得共享限额、日志和一键吊销，且不碰 Anthropic 根密钥",
  "OpenRouter 的 models[] 数组是实现 Claude → GPT → Gemini 静默回退的最短路径，但注意审核拒绝也会触发回退——像审查 ACL 一样审查列表",
  "经历 2026 年 3 月的 LiteLLM 供应链攻击后，锁定 v1.82.6 或更早版本，或 v1.83.0+；优先用签名的 Docker 镜像而非 pip；对代理做出站白名单",
  "网关是传输层，不是产品——无论现在能访问多少模型，提示词可移植性和评测仍需实打实的工作",
]} />

## 来源与延伸阅读

- [LiteLLM — GitHub（BerriAI/litellm）](https://github.com/BerriAI/litellm) — 源代码仓库与当前发布说明
- [LiteLLM Proxy — 官方文档](https://docs.litellm.ai/docs/simple_proxy) — 安装、config.yaml、虚拟密钥、预算
- [通过 LiteLLM 使用 Claude Code — 官方快速入门](https://docs.litellm.ai/docs/tutorials/claude_responses_api) — ANTHROPIC_BASE_URL 配置、验证用 curl、安全说明
- [LiteLLM 的 Anthropic 提供商文档](https://docs.litellm.ai/docs/providers/anthropic) — 支持的 Claude 模型与选项
- [Security Update: Suspected Supply Chain Incident (March 2026) — LiteLLM 博客](https://docs.litellm.ai/blog/security-update-march-2026) — 官方事件公告、安全版本指引、补救措施
- [Incident Report: LiteLLM/Telnyx supply-chain attacks — PyPI 博客](https://blog.pypi.org/posts/2026-04-02-incident-report-litellm-telnyx-supply-chain-attack/) — PyPI 的时间线与缓解措施
- [LiteLLM compromised on PyPI — Datadog Security Labs](https://securitylabs.datadoghq.com/articles/litellm-compromised-pypi-teampcp-supply-chain-campaign/) — 恶意软件分析（litellm_init.pth、出站域名）
- [OpenRouter — 模型回退文档](https://openrouter.ai/docs/guides/routing/model-fallbacks) — models[] 数组、触发条件、计费规则
- [OpenRouter — 提供商偏好](https://openrouter.ai/docs/features/provider-routing) — 高级路由控制
- [Portkey AI Gateway — 官方文档](https://portkey.ai/docs/product/ai-gateway) — 语义缓存、护栏、金丝雀
- [Portkey Gateway — GitHub（开源）](https://github.com/Portkey-AI/gateway) — 可自托管的开源网关
- [Vercel AI Gateway — 官方文档](https://vercel.com/docs/ai-gateway) — 模型、提供商、BYOK、可观测性
- [Vercel AI Gateway — Anthropic Messages API 兼容性](https://vercel.com/docs/ai-gateway/sdks-and-apis/anthropic-messages-api) — 经 Vercel AI Gateway 使用 Anthropic SDK

本站相关内容：[.pth 后门：LiteLLM 1.107.0](/docs/security/pth-backdoor-litellm-supply-chain) — **2026 年 10 月**的第二次入侵、两次事件背后的 `.pth` 机制，以及为什么在网关上记录响应体会形成凭证仓库 · [模型路由模式](/docs/models/model-routing-patterns) — 关于网关所执行*模式*的编辑指南 · [Claude + 本地模型：混合模式](/docs/models/claude-plus-local-models) · [跨模型移植提示词](/docs/models/porting-prompts-across-models) · [跨 AI 翻译](/docs/prompting/cross-ai-translation) · [Evals](/docs/power-user/evals) · [各提供商的 AI 成本](/docs/models/what-ai-costs-across-providers) · [灰色市场 AI 代理（“Poison Claude”）](/docs/security/gray-market-ai-proxies) — 同样的路由机制，被武器化


## 下一步

- [本地编程智能体（以及如何与 Claude 搭配）](/docs/models/local-coding-agents)
- [.pth 后门：LiteLLM 1.107.0 与在你 import 之前运行的代码](/docs/security/pth-backdoor-litellm-supply-chain) — 在生产环境运行网关之前，读一读 2026 年两次发生的事以及哪些控制措施真正顶住了
