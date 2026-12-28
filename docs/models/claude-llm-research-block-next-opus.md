# Claude's LLM-research block: what changes with the next Opus

> Source: https://derob98.github.io/ailmanac/docs/models/claude-llm-research-block-next-opus · AILmanac (CC BY 4.0) · last verified 2026-12-21

On December 18, 2026 Anthropic said its next Opus will block LLM pretraining work (data, tokenizers, architectures, optimizers, scaling) for every user at every model size, and that public models since Fable 5.2 are trained to stay near Opus 5.5 on AI R&D. What is blocked and what is only slowed, why some refusals are billed, how one refusal can move an hour of your conversation to another model, how this differs from the 'no competing models' clause every provider already has, and a routing plan for ML teams.

<LevelBadge level="intermediate" />

On **December 18, 2026** Anthropic published [*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research), a post by co-founder and Responsible Scaling Officer Sam McCandlish. Starting with its **next Opus model**, Claude will refuse to help with the first stage of building a large language model. Two days later the post had [817 points on Hacker News](https://news.ycombinator.com/item?id=50960304). The day's top story, at 1,420 points, was a [Claude Ultra subscriber cancelling](https://verne.sh/goodbye-anthropic/) because of it. Mistral's CEO [replied](https://twitter.com/arthurmensch/status/2134902728568774739) with a link to the Chinchilla scaling paper, which he co-authored.

Most of the coverage stops at the headline. This page covers what you need to plan around it: the exact boundary, the half of the policy that is already live in the weights, the API behaviour that will hit your bill and your logs, and where LLM-research work can still go.

<Callout type="objectives" items={[
  "Sort your own work into blocked, slowed in training, or untouched, using the five areas Anthropic named",
  "Explain why a block is visible but a training change never is, and which one already affects Fable 5.2",
  "Spot the three API behaviours that catch teams out: billed refusals, sticky routing and lost thinking",
  "Tell a contract clause ('don't build competing models') apart from a capability block, across Anthropic, OpenAI and Google",
  "Build a routing plan that keeps an ML team productive without trying to get around the safeguard"
]} />

<VerifyNote lastVerified="2026-12-21" source="https://www.anthropic.com/news/expanding-safeguards-ai-research">
The block is announced for a model that has not shipped yet. Its exact category name, fallback targets and false-positive rate are not public. The API facts below describe current models, from Anthropic's refusals-and-fallback docs as read on December 21, 2026. Check both again when the next Opus launches.
</VerifyNote>

## Part 1: Two mechanisms, one goal

The announcement contains two separate measures. They are easy to mix up, and they behave in opposite ways.

| | **Blocks** | **Training changes** |
|---|---|---|
| Starts with | The next Opus model | Already live since Claude Fable 5.2 (November 2026) |
| How it works | A classifier flags the request | Built into the weights: the model knows less in these areas |
| Visible to you? | Yes. Anthropic says every block is shown | No. There is no per-request signal |
| Can a fallback help? | Yes, an earlier Claude can continue the work | No. Nothing triggers, so nothing falls back |
| Covers | LLM pretraining data, tokenizers, model architectures, optimizers, scaling | Pretraining methods, AI architectures and **kernels** |

Anthropic gives one goal for both: keep released models from getting much better than **Claude Opus 5.5** at LLM research and development. Opus 5.5 is now the stated ceiling for public models in this one area, even though they keep improving everywhere else.

The key asymmetry is in the last two rows. A block is annoying, but you can see it and route around it. A training change can't be seen at all. If Fable 5.2 seems weaker on a tokenizer or kernel task than its other benchmarks suggest, that is the expected result, not a bug, and switching prompts will not fix it.

:::note[Why kernels moved from one column to the other]
Opus 5.5's system card used accelerator kernel work as its example of a *blocked* frontier-LLM capability (see [Does Claude sabotage ML research?](/docs/models/does-claude-sabotage-ml-research)). The new post says most kernel work **won't be blocked** on the next Opus. It is slowed through training instead, so that nearby legitimate work such as GPU code for games keeps working. Kernel work becomes less likely to be refused and more likely to just be mediocre.
:::

## Part 2: Where the line falls

From the post, in our own words:

- **Blocked on the next Opus.** Work on LLM pretraining data, tokenizers, model architectures, optimizers and scaling, **at every model size**. A 100M-parameter toy model is not exempt.
- **Not blocked yet.** Most reinforcement-learning work and most kernel work. Anthropic says it expects to add blocks on future models, *possibly including RL*.
- **Not targeted.** Coding in general, and machine learning on models that are not LLMs: the post names financial models, recommendation systems and fraud-prevention tools.
- **Caught anyway.** Anthropic says the blocks "won't be perfect" and will flag some legitimate research, especially work close to LLM training, and sometimes unrelated work. **No false-positive rate is published.**

Three details go against what people tend to assume:

1. **It applies to everyone by default.** Anthropic gives two reasons: it often can't tell who is sending a request, and a published compute multiplier spreads worldwide within hours.
2. **No verification route is documented.** Cyber and bio refusals each have a verification program, and the refusal-categories docs link both. Neither the post nor the docs name one for LLM research. Treat any claim that an "allowlist" exists as unconfirmed until Anthropic documents it.
3. **Anthropic's own research models are exempt.** The post says so directly and explains why: when an internal model finds a multiplier, Anthropic can guard it, test what it builds and slow down. A released model's discoveries can't be recalled. You can find that reasoning convincing or not. Either way, the asymmetry is intentional, not an accident.

<Flashcards cards={[
  {front: "Compute multiplier (CM)", back: "An algorithmic improvement that reaches the same capability with fewer chips. A medium one might halve the compute needed. They compound: three halvings divide compute by eight."},
  {front: "Block (next Opus)", back: "A classifier-triggered refusal on LLM pretraining work. Shown to the user; work can continue on an earlier Claude, automatically in Anthropic's apps and by opt-in on the API."},
  {front: "Training change (since Fable 5.2)", back: "Built into the weights so the model improves more slowly at pretraining methods, architectures and kernels. Never triggered, never visible, never falls back."},
  {front: "The Opus 5.5 ceiling", back: "Anthropic's stated target: released models should not advance substantially beyond Claude Opus 5.5 at LLM R&D."},
  {front: "frontier_llm", back: "The existing API refusal category for requests that could help develop competing AI models. Billed even before any output. Whether the next Opus's block uses this value has not been confirmed."},
  {front: "14-day waiting period", back: "Anthropic says it is testing a wait before using its own new frontier models for capabilities research. It supports laws with 60–90 day waits for every developer."}
]} />

## Part 3: Why Anthropic says it's doing this

The argument rests on one idea. Chips can be controlled because only a few factories make them. **Compute multipliers are ideas.** They come out of cheap experiments, travel through papers, leaks, shared code and people changing jobs, and can't be taken back once shared.

The numbers in the post are worth knowing because they explain how strict the policy is:

- A medium multiplier might **halve** the chips needed to reach a given capability, and multipliers **compound**: three halvings means **one eighth** of the compute.
- A multiplier that once took human researchers **more than a year** might now take a frontier model **hours** to find, according to Anthropic.
- US labs are "rarely more than six to 12 months ahead" of the best Chinese models, and Anthropic says that lead depends on chips *and* algorithms.

The post names three risks: models without safeguards spreading, a self-improvement loop running faster than humans can oversee it, and the gap with China closing. Whether these justify the cost is the real debate. What the post does **not** include is independent evidence that the blocks work. The supporting numbers (Fable 5.2 at least as honest as a version without the changes, and within noise on hallucination, general coding and traditional ML) all come from Anthropic's internal evaluations.

The post also contains an admission: the June safeguard on Fable 5 weakened answers **without telling users**, and McCandlish now calls that "the wrong choice". That history is why "every block will be visible" is the commitment to hold Anthropic to.

## Part 4: A contract clause is not a capability block

"Claude won't help you build a competing model" is not new. Every major provider already prohibits it by contract:

| Provider | What the terms say (paraphrased) | Enforced by |
|---|---|---|
| Anthropic | Commercial Terms D.4: don't use the services to build a competing product, including training competing AI models | Contract, plus the `frontier_llm` refusal category on current models |
| OpenAI | Terms of Use: don't use Output to develop models that compete with OpenAI | Contract |
| Google | Gemini API terms: don't use the services to develop models that compete with them | Contract |

The December 18 policy goes past all three in two ways. First, it is about **the topic, not the competitor**: it blocks pretraining research whoever does it and whatever they plan to do with it, and that includes an academic training a small model. Second, it has a **capability side**: the training changes mean the model is less able to help, and that has nothing to do with what you're allowed to do.

We found no comparable published policy from another major lab for its released models as of December 21, 2026 (our search, not a claim from a source). That is why the reaction split along those lines. Open-weight vendors present themselves as the place to do this work (Mensch's reply ended with *#lechat #DeClaude*), and Anthropic's post ends by asking every frontier developer to disclose how its released models speed up AI research.

## Part 5: The API behaviours that will catch you out

You can already see these behaviours on today's models with `frontier_llm` refusals. Fable 5.2 and Sonnet 5.5 both return that category. Expect the next Opus to work the same way, with the caveat that the category name for the new block isn't confirmed.

**1. This refusal is billed, even with zero output.** Anthropic's [refusals pricing page](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/pricing) splits categories. A refusal before any output is free for `cyber`, `cryptanalysis` and `general_harms`, but **billed** for `bio`, `frontier_llm` and `reasoning_extraction`. An ML team that runs a long context into a block pays for the input, and then pays again for the retry on the fallback model.

**2. One refusal can redirect the next hour.** With [server-side fallback](/docs/api/server-side-fallbacks), after a refusal "later requests in that conversation can go straight to the fallback model" for **about an hour** (Anthropic calls this sticky routing). Claude Code behaves similarly: after a flagged turn the session stays on the fallback model until you run `/model`. One borderline question early in a long agent run can leave every later step on an older model.

**3. The fallback can't read the thinking.** No permitted fallback model can read the declining model's thinking blocks. The API drops them silently, with no error. The fallback answers without the reasoning chain that led up to it.

A few smaller points:

- **Haiku 5.5 has no server-side fallback** and no fallback credit. A refusal there stays a refusal.
- **Sonnet 5.5's default routing** sends `frontier_llm` refusals to Sonnet 5. The docs state this explicitly.
- **Refusals don't count as errors.** Anthropic's own advice is to log refusals and fallback-served answers separately and alert on the gap. Otherwise a dashboard full of 200s can hide a pipeline that's quietly running on last year's model.

<PromptCard title="Log which model actually answered (any SDK, any language)">{`For every Messages API response, record:
- response.model          (the model that answered, not the one you asked for)
- response.stop_reason    ("refusal" means blocked)
- response.stop_details?.category
- any content block with type == "fallback"  -> from.model, to.model, trigger.category

Alert when: share of answers served by a fallback model > X% in an hour,
or any stop_reason == "refusal" with category "frontier_llm" on a job tagged ML.`}</PromptCard>

## Part 6: A routing plan for ML teams

The aim is to stay productive and stay visible to yourself. It is **not** to get around the safeguard. Rewording a blocked request until it passes is against the spirit of the policy and probably the terms, and it's fragile anyway: the training change still applies.

<Steps items={[
  {title: "Sort your work by Anthropic's five areas", body: "List which of your tasks involve pretraining data, tokenizers, architectures, optimizers or scaling. Those will be blocked on the next Opus. RL and kernels are not blocked yet but are slowed in training. Everything else (product code, data pipelines for non-LLM models, evals harness plumbing) should be unaffected."},
  {title: "Decide what a block should do in each pipeline", body: "Interactive use: let the visible fallback run and accept the older model. Unattended runs: be explicit. Either opt into server-side fallback with the server-side-fallback-2026-07-01 beta and fallbacks set to \"default\", or fail loudly. In Claude Code, switchModelsOnFlag set to false asks first, but makes non-interactive runs end on a refusal."},
  {title: "Start a fresh conversation after a block", body: "Because of sticky routing (about an hour on the API) and Claude Code's session-level switch, keep LLM-research questions out of the long agent sessions where you want the newest model for everything else."},
  {title: "Give the LLM-research slice an explicit home", body: "Choose one on purpose: an earlier Claude (Opus 5.5 is the level Anthropic says it targets), or an open-weight model you run yourself, where no provider classifier sits in the loop. See Running models yourself in the Models section."},
  {title: "Budget and measure", body: "frontier_llm refusals are billed before output, so a blocked long-context request costs real money. Track refusals and fallback-served answers as their own metrics, and re-check the boundary when the next Opus ships."}
]} />

:::tip[Before you assume you're affected]
Most people who use Claude for ML-adjacent work are writing training *infrastructure*: data loaders, eval harnesses, dashboards, deployment. The post targets the research that produces compute multipliers, not ordinary engineering around models. Expect false positives at the edges, but don't move your whole stack because of a headline.
:::

<Quiz questions={[
  {
    q: "Your team finds Claude Fable 5.2 noticeably weaker on a custom attention-kernel task than its coding scores suggest, and there was no refusal. What's the most likely explanation?",
    options: [
      "A hidden classifier is silently degrading the answer",
      "The training changes since Fable 5.2 limit what the model knows about kernels; nothing triggers, so nothing is shown",
      "The request was routed to Opus 4.8 by server-side fallback",
      "Kernel work is blocked on Fable 5.2 and the refusal was lost"
    ],
    answer: 1,
    explain: "Training changes are part of the weights and are never triggered by a request, so there's no refusal and no fallback. Anthropic says they cover pretraining methods, architectures and kernels. A fallback would show up as a fallback block and a different response.model."
  },
  {
    q: "On the next Opus, which task does Anthropic say is NOT targeted?",
    options: [
      "Designing a tokenizer for a 100M-parameter research model",
      "Tuning an optimizer schedule for LLM pretraining",
      "Building a fraud-detection model for a bank",
      "Fitting scaling laws for a family of small LLMs"
    ],
    answer: 2,
    explain: "The block covers LLM pretraining data, tokenizers, architectures, optimizers and scaling at every model size, so the toy model isn't exempt. ML on non-LLM systems such as fraud prevention is explicitly not targeted."
  },
  {
    q: "A 400K-token request to a current model gets a frontier_llm refusal before any output. What are you billed?",
    options: [
      "Nothing: refusals before output are always free",
      "The input tokens: frontier_llm is one of the categories billed even before output",
      "Only a flat refusal fee",
      "Only the output tokens, which are zero"
    ],
    answer: 1,
    explain: "Per Anthropic's pricing page, refusals before output are free for cyber, cryptanalysis and general_harms, but billed for bio, frontier_llm and reasoning_extraction. A retry on a fallback model is charged on top."
  },
  {
    q: "What makes the December 18 policy different from the 'no competing models' clause in OpenAI's and Google's terms?",
    options: [
      "Nothing: it just puts the same clause into Anthropic's terms",
      "It targets a research topic for every user regardless of intent, and it also lowers what the model can do through training",
      "It applies only to Chinese labs",
      "It only affects users on the free plan"
    ],
    answer: 1,
    explain: "The contract clauses restrict what you may do with the service. The new policy blocks pretraining research for all users by default, whoever they are, and pairs that with weight-level training changes that make the model less capable in the area."
  },
  {
    q: "After one blocked question early in a long API conversation with server-side fallback on, what should you expect?",
    options: [
      "Only that single turn is answered by the fallback model",
      "Later requests in that conversation can go straight to the fallback model for about an hour",
      "The conversation is closed and must be restarted",
      "The original model re-reads the fallback's thinking on the next turn"
    ],
    answer: 1,
    explain: "Anthropic documents sticky routing of about an hour after a fallback. Separately, fallback models can't read the declining model's thinking, which is dropped without an error. Keep research questions out of long sessions where you want the newest model."
  }
]} />

## Sources & further reading

- Anthropic, Sam McCandlish: [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) (December 18, 2026), the primary source for scope, rationale, training changes, internal exemption and the waiting period
- Claude docs: [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback) · [Refusal categories](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/categories) · [Fallback models](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models) · [Server-side fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/server-side-fallback) · [Refusals and fallback pricing](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/pricing) (all read December 21, 2026)
- Anthropic: [Commercial Terms of Service](https://www.anthropic.com/legal/commercial-terms), section D.4 · OpenAI: [Terms of Use](https://openai.com/policies/row-terms-of-use/) · Google: [Gemini API Additional Terms](https://ai.google.dev/gemini-api/terms)
- Hacker News: [discussion of the announcement](https://news.ycombinator.com/item?id=50960304) (817 points) · [Goodbye, Anthropic](https://verne.sh/goodbye-anthropic/), the subscriber reaction that topped the front page on December 21
- Arthur Mensch: [reply on X](https://twitter.com/arthurmensch/status/2134902728568774739), linking Hoffmann et al., [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) (Chinchilla)
- Ground Truth: [Anthropic says its next Opus will block some AI-pretraining research](https://groundtruth.day/news/anthropic-public-model-ai-research-safeguards-2026-12-20.html), a useful secondary read on what the post does and doesn't prove

## Next

- [Does Claude sabotage ML research? What the evidence shows](/docs/models/does-claude-sabotage-ml-research): the June hidden safeguard, the Opus 5.5 narrow blocks, and how to count which model answered in Claude Code transcripts
- [Server-Side Fallbacks & Fallback Credit](/docs/api/server-side-fallbacks): the request and response mechanics of the opt-in fallback
- [Run models locally with Ollama](/docs/models/run-models-locally-ollama): the open-weight route for work you'd rather keep off any provider's classifier
