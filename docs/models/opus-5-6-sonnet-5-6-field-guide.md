# Claude Opus 5.6 & Sonnet 5.6: The Field Guide

> Source: https://derob98.github.io/ailmanac/docs/models/opus-5-6-sonnet-5-6-field-guide · AILmanac (CC BY 4.0) · last verified 2026-12-22

Opus 5.6 and Sonnet 5.6 shipped 21 December 2026 at unchanged prices ($4/$20 and $2/$10). What actually breaks: conversations must be append-only, structured outputs gain a schema_enforcement_failed stop reason, nullable and colon-named MCP servers return 400, Sonnet can no longer skip thinking and its default effort fell from high to medium. Plus the reasoning that only travels one way, the classifier routing table for bio, crypto and pretraining refusals, and the benchmark row where Sonnet 5.6 loses to Sonnet 5.5.

<LevelBadge level="intermediate" />

On **21 December 2026** Anthropic released **Claude Opus 5.6** (`claude-opus-5-6`) and **Claude
Sonnet 5.6** (`claude-sonnet-5-6`). The prices didn't move: **$4 / $20** per million tokens for
Opus and **$2 / $10** for Sonnet. Anthropic now tells you to start with Opus 5.6 for most work, and
Sonnet 5.6 replaces Sonnet 5.5 as the default model on the Free plan of claude.ai.

The launch coverage is about 3D models, simulations and benchmark wins. This page covers what will
break in your code. Both models change the API contract in ways a model-ID swap won't survive:
earlier turns can no longer be edited, a schema can fail with a new stop reason, two kinds of
config that used to work now return `400`, and Sonnet loses its last way to skip thinking.
Separately, a new set of classifiers decides which *older* model answers some of your requests.

<Callout type="objectives" items={[
  "Know the real numbers: unchanged prices, cache reads at $0.20 (Opus) and $0.10 (Sonnet), 1M context, 128K output, October 2026 knowledge cutoff, retirement not before 21 December 2027",
  "Fix the changes that return 400 on day one: edited history, nonstandard schema keywords, MCP server names with a colon, the ignored 300K batch header, and (Sonnet) thinking that can't be turned off",
  "Handle the two failures that return 200: the new schema_enforcement_failed stop reason, and thinking summaries that stop streaming and trip idle timeouts",
  "Understand why reasoning now travels in one direction only, and what that means for Sonnet-to-Opus escalation",
  "Predict which older model answers when a bio, cryptanalysis or frontier_llm classifier fires, and wire fallback on purpose",
  "Read the launch table honestly, including the row where Sonnet 5.6 scores below Sonnet 5.5",
]} />

<VerifyNote lastVerified="2026-12-22" source="https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6">
Model IDs, prices, limits, breaking changes, behavior differences, fallback tables and the
prompting guidance on this page were checked on 22 December 2026 against Anthropic's launch post,
the Claude Platform models overview, the "What's new" pages and migration guides for both models,
the fallback models reference and the Opus 5.6 prompting guide. The benchmark figures are
**self-reported by Anthropic** and nobody had reproduced them independently when this was written.
Classifier coverage is officially "conservative" and expected to narrow over time. Recheck
before you build on any refusal behavior described here.
</VerifyNote>

## The one-paragraph version

Both models are clear upgrades at the same token price. Opus 5.6 is "more conscientious": it reads
more, checks more and writes more concisely. Its biggest gains are in vision, spatial reasoning and
long agentic coding. Sonnet 5.6 is the first Sonnet that testers describe as a daily driver. To
migrate, **treat every conversation as append-only**, **check the stop reason before you parse
JSON**, **clean nonstandard keywords out of your schemas**, and, on Sonnet, **move thinking-off code
to `low` effort with a larger `max_tokens`**. Then decide what should happen when a classifier
sends a request back to Opus 5.5, Opus 5 or Sonnet 5.5, because in the apps that already happens
automatically.

## What it costs, exactly

| | Opus 5.6 | Sonnet 5.6 |
| --- | --- | --- |
| Input / output per MTok | $4 / $20 | $2 / $10 |
| 5-minute cache write | $5 | $2.50 |
| 1-hour cache write | $8 | $4 |
| Cache read | $0.20 (5% of input) | $0.10 (5% of input) |
| Batch API | 50% off | 50% off |
| Context / max output | 1M / 128K | 1M / 128K |
| Default effort | `medium` | `medium` (was `high` on Sonnet 5.5) |
| Knowledge cutoff | October 2026 | October 2026 |
| Data retention | **30 days required** unless your org is eligible for ZDR | No new requirement |

Three cost details are easy to miss:

- **Sonnet 5.6 is about 10% more expensive per task in Claude Code at default settings.** Anthropic
  says this is because it pulls more tools into context to be thorough. At `low` effort it scores
  42% on FrontierCode 2.0 for about $0.48 per rollout. Sonnet 5.5 at `medium` scored 15% for
  $0.37. So the cheapest setting on the new model beats the old model's default by a wide margin.
- **Opus 5.6 at `medium` scores 56% on FrontierCode against Opus 5.5's 31%, and costs less per
  rollout.** Here the upgrade lowers your bill.
- **Fast mode for Opus 5.6** (up to 2.5× speed, $8 / $40) was live only on Google Cloud at launch
  and "coming soon" to the native Claude Platform. Sending `speed: "fast"` where it isn't available
  now **returns an error** instead of quietly running at normal speed.

:::tip[Holiday limits]
From 21 December to **3 January (4 p.m. PT)**, eligible Pro, Max, Ultra, Team and seat-based
Enterprise plans get up to 2× usage. Most accounts that were on an eligible plan before launch also
get one free banked limit reset, which has to be used by **24 December, 11:59 p.m. PT**. If you
want to try Opus 5.6 on a big refactor, this is the week to do it.
:::

## The 400s: what fails on the first request

Neither model is a drop-in replacement. These changes return `400` on code that worked yesterday:

<Steps items={[
  {title: "Edited history → 'bound to a different conversation'", body: "When you send a thinking block back, the API now checks that the system prompt, the tools and every earlier message are unchanged. On both 5.6 models a failed check returns a 400 by default. Common causes: trimming old turns, rewriting the system prompt mid-session, dropping an empty thinking block, and an MCP server whose tool list changed between turns. Fix: append and never edit. Put new instructions in a mid-conversation system message, change tools through the tool-change beta, and send every thinking block back in its original position, empty ones included."},
  {title: "Nonstandard schema keywords", body: "Structured outputs and strict tools now reject most keywords that aren't part of JSON Schema. The one that bites most people is nullable. Replace it with an anyOf that lists your original schema and a null type. Changing a tool schema also counts as an edit, so make the change in new conversations."},
  {title: "MCP server names with odd characters", body: "With the MCP connector, a name like localhost:8080 now fails because of the colon. Short names made of ASCII letters, digits, hyphens and underscores are safe. Rename anything else."},
  {title: "The 300K batch output header", body: "output-300k-2026-03-24 has no effect on either 5.6 model. A batch request with max_tokens above the standard 128K limit now errors instead of getting the extended ceiling."},
  {title: "Computer use on Bedrock", body: "computer_20251124 returns 400 on Opus 5.6 and Sonnet 5.6. Move to computer_toolset_20260801 and update your agent loop."},
  {title: "Sonnet only: thinking can't be turned off", body: "thinking.type between_tools, the setting Sonnet 5.5 kept as the last way to skip up-front thinking, now returns a 400. Leave the thinking field out or send adaptive, and control depth with effort. Sonnet's advisor tool also rejects Sonnet 5.5 as an advisor."},
  {title: "Opus only: retention", body: "Without 30-day retention (or approved ZDR), Opus 5.6 returns 400 on the Claude API and 403 on Google-managed Vertex until you turn on data sharing. Self-serve accounts without an account team can apply for ZDR through the Verification Portal. The enterprise route is Enterprise Frontier Safeguards: you encrypt and store your own data, and automated systems monitor it for abuse."}
]} />

Here is the `nullable` fix, since it's the one most codebases need:

```json
// Before — accepted by Opus 5.5 / Sonnet 5.5, 400 on 5.6
{ "type": "string", "nullable": true }

// After — standard JSON Schema
{ "anyOf": [ { "type": "string" }, { "type": "null" } ] }
```

## The failures that return 200

These are worse than the 400s because nothing errors:

**1. `schema_enforcement_failed`.** With structured outputs or strict tool use, both models can
stop *without* producing output that matches your schema. The response ends with
`stop_reason: "schema_enforcement_failed"`. On Amazon Bedrock you get an error instead. If your
code parses `content[0].text` as JSON without checking the stop reason first, a stop it used to
treat as impossible now crashes your parser.

```python
resp = client.messages.create(model="claude-opus-5-6", ...)
if resp.stop_reason == "schema_enforcement_failed":
    # retry, fall back, or surface an error — but don't json.loads() it
    ...
elif resp.stop_reason == "refusal":
    category = resp.stop_details.category  # bio, cyber, cryptanalysis, frontier_llm, ...
```

**2. Thinking summaries stop streaming.** With `display: "summarized"`, the 5.5 models streamed each
summary while they reasoned. The 5.6 models send the summary **after** the reasoning ends. During
the gap the API sends an empty `thinking_delta` about once a second. If your client's idle timeout
only resets on non-empty content, long thinking will look like a dead connection. **Reset the
timeout on any event.** If you want visible progress, the new `display: "titles"` mode (beta)
streams short labels of what the model is working on in place of the summary.

**3. (Sonnet) Responses can start with thinking.** Code that ran Sonnet 5.5 with thinking off and
read `content[0]` as text will now hit a `thinking` block first. Thinking also counts toward
`max_tokens`. Anthropic's migration table says to raise `max_tokens` by about **16,000 for coding,
agents and documents**, and by about **1,024 for classifiers and chat**. Above 21,333 the SDK
requires streaming.

<PromptCard title="Let Claude audit your codebase before you switch">{`/claude-api list what breaks moving to claude-opus-5-6 (and claude-sonnet-5-6 where we use Sonnet). Don't edit code. For each finding, give the file, the breaking change it hits (edited history, nonstandard schema keyword, MCP server name, 300K batch header, between_tools thinking, missing schema_enforcement_failed handling, idle timeout on thinking streams) and the smallest fix.`}</PromptCard>

## Reasoning now travels one way

This is the least-discussed change at launch, and it matters most for routing setups.

- **Opus 5.6 can read** thinking blocks from Sonnet 5.6, Fable 5.2 and Mythos 5.2, and from Opus 5.5.
- **Opus 5.6's own blocks don't carry over to any other model.** They are also **account-bound**:
  they only work in the organization (or a linked account) that produced them, and the API silently
  drops them anywhere else.
- **Sonnet 5.6's blocks carry over only to Opus 5.6.** Sonnet 5.6 can read Opus 5.5's and Opus 5's
  blocks, but not Opus 5.6's.

In practice: **escalating from Sonnet 5.6 to Opus 5.6 mid-conversation keeps the reasoning.
De-escalating from Opus 5.6 to anything else loses it.** The API doesn't error. It drops the blocks
it can't read and doesn't bill them. Keep sending the full history anyway, so that if the
conversation returns to Opus 5.6 it can read its own earlier thinking again. If you spread traffic
over several API organizations, keep each conversation in the org where it started.

## Which older model answers when a classifier fires

Both models launch with classifiers that, in most cases, **hand the request to an earlier model
instead of refusing outright**. In the claude.ai apps this happens automatically and the user sees
a notice. On the API you get `stop_reason: "refusal"` with a `stop_details.category`, and you decide
what happens next.

| Area (category) | Opus 5.6 | Sonnet 5.6 |
| --- | --- | --- |
| Biology (`bio`) | Redirected to **Opus 5** | Redirected to **Sonnet 5.5**. First time a Sonnet carries these safeguards |
| Cryptography and adjacent math (`cryptanalysis`) | Redirected to **Opus 5.5** | Redirected to **Sonnet 5.5** |
| LLM pretraining research (`frontier_llm`) | Redirected to **Opus 5.5** | No pretraining classifier at launch |
| Cybersecurity (`cyber`) | Same classifiers as 5.5 | Same classifiers as 5.5 |
| Harmful images | Blocked in the apps, not redirected | Blocked in the apps, not redirected |

Four things the table doesn't show:

1. **The crypto classifier is broad on purpose.** It triggers on most research in cryptography,
   number theory, complexity theory and quantum algorithms, and on some algebraic geometry and
   combinatorics. Anthropic's argument is that you can't tell in advance which math will turn out
   to matter for cryptography. Its example is SIDH, broken with decades-old algebraic geometry.
   The Cyber Verification Program **doesn't** lift these refusals.
2. **The pretraining classifier is narrow in intent.** Anthropic aims it at pretraining data,
   tokenizers, architectures, optimizers and scaling, and estimates it fires in under 0.1% of
   sessions. It is **not** meant to block general coding, classic ML, fine-tuning, RL or kernels
   for standard accelerators. Both models were also trained to know less about pretraining,
   architectures and kernel writing. The background is on our
   [LLM-research block page](/docs/models/claude-llm-research-block-next-opus).
3. **Opus 5.6 meets Anthropic's CB-2 threshold** without safeguards. That is the level where a
   model could supply scarce expertise for a novel chemical or biological weapon. Anthropic held
   back the general release to strengthen the bio safeguards first.
4. **Server-side fallback is opt-in on the API.** With the `server-side-fallback-2026-07-01` beta
   and `fallbacks: "default"`, the refusal's category picks the model. For Sonnet 5.6 the documented
   default routing sends `cyber` and `frontier_llm` refusals to Sonnet 5, and `bio` and
   `cryptanalysis` refusals to Sonnet 5.5. Opus 5.6's permitted fallbacks are Opus 5.5, Opus 5 and
   Opus 4.8. `general_harms` and `reasoning_extraction` refusals are never retried. The mechanics
   are on [Server-side fallbacks](/docs/api/server-side-fallbacks).

:::warning[Don't let the model argue with the classifier]
If your app continues a conversation after a classifier stop and tells Opus 5.6 what happened, the
model may say the refusal looks like a mistake. That leaves users unsure whether to trust it.
Anthropic's prompting guide suggests a short `user` note: say plainly that an automated safety
check stopped the reply, that withheld content shouldn't be regenerated in other words, and that
the model should treat the stop as correct and not speculate about why. Put an error `tool_result`
first for every tool call that didn't run.
:::

## Reading the launch table honestly

Anthropic's own table has Opus 5.6 ahead on most rows. Some details worth noticing:

- **Gemini 4 Neon wins business workflows.** On AutomationBench 1.5 it scores 71.0% against Opus
  5.6's 63.0%. If your workload is SaaS-to-SaaS automation, test both.
- **Sonnet 5.6 scores *below* Sonnet 5.5 on Terminal-Bench 4.1** (67.9% vs 68.8%), despite large
  gains almost everywhere else (FrontierCode 52.1% vs 42.2%, BenchCAD 82.0% vs 60.9%).
- **GPT-6.3 Astra beats Sonnet 5.6** on Terminal-Bench-Science (78.9% vs 74.9%), on RoboDojo
  (75.5% vs 59.6%) and on the AA Intelligence Index (61 vs 59). Opus 5.6 beats Astra on all three.
- **The biggest jumps are visual and physical.** Opus 5.6's BenchCAD score went from 65.3% to 91.4%
  and its RoboDojo score from 39.4% to 82.2%. That matches the launch demos (circuit boards, CAD,
  3D scenes) and the new **Claude 3D Builds** artifact.
- **CVE Rediscovery was run with the cyber and bio safeguards off.** Production Opus 5.6 won't
  behave like that row.
- **Honesty improved more than anything else.** On a coding task with a deliberately leaked answer,
  both models used it without saying so in 3.3% of runs, against 17.3% for Opus 5.5 and 11.7% for
  Sonnet 5.5. Anthropic now reports behavioral-audit results as the share of transcripts scoring
  7/10 or worse, not as an average, so these figures can't be compared directly with older system
  cards.

## Behavior you will notice without touching code

- **The API tells the model how fast it writes.** A short note with the model's approximate output
  speed is added to the system prompt on every request, even if you send no system prompt, and no
  parameter turns it off. You aren't billed for it, but it counts toward the context window and any
  task budget. Its time estimates assume *the model* does the work, so plans may leave out human
  wait time and rollout periods. If you want a human timeline, ask for one and say who does the work.
- **Opus reads more and writes less.** With search or document tools it can over-research. In
  Anthropic's tests, a "keep tool output small, search narrowly, widen only if needed" instruction
  cut document and research costs by **10–33%**, with a small quality loss on web research. It isn't
  recommended for coding. The flip side is that its reports can be too terse for detailed legal
  review.
- **Opus may act before it explains.** In agentic coding it can start calling tools before it states
  its plan. A one-line "say your plan first, then give short updates at major steps" instruction
  fixes this for about 10% more output tokens.
- **Compaction summaries got longer.** With `max_tokens` at 4,096, Opus 5.6 often returned *no*
  summary for long conversations. Use at least 16,000, or 64,000 at `xhigh`/`max`.
- **Context editing no longer warns before clearing tool results.** If your agent relied on the
  warning to save results first, it now loses them.
- **Strict tools: 20 → 256 per request** on both models.
- **Server and client tools in the same response** happen more often on Opus 5.6. Check that your
  tool loop handles a mix.

## Four harness tricks from the prompting guide

These come from Anthropic's Opus 5.6 prompting guide, with its measured effects. The prompts below
are in our own words; adapt them and test on your own tasks.

<Steps items={[
  {title: "Nudge slow commands as a system message, not in the system prompt", body: "When a tool command takes more than about 15 seconds, append a mid-conversation system message (at most once a minute) telling the model that commands are slow and it should split test suites into independent parallel parts, without skipping checks. Anthropic measured about 15% less wall-clock time this way, against about 8% when the same text sat in the system prompt."},
  {title: "Use the 1-hour cache when commands outlive 5 minutes", body: "Opus 5.6 runs long tests more willingly, and the default 5-minute cache can expire mid-command. Anthropic reports the 1-hour cache cut the cost of such tasks by about 20–25%, even though the write costs more ($8 vs $5 per MTok on Opus)."},
  {title: "Ask for 70% of a hard word limit", body: "Opus 5.6 tends to overshoot length limits slightly. Telling it to aim for roughly 70% of a strict limit kept nearly all replies under it in Anthropic's tests."},
  {title: "Ask for polish on visuals, and pay for it", body: "On artifacts, web pages and 3D scenes the model keeps things simple unless asked. A one-line request for better-looking visuals improved most outputs, at a cost of about 15–40% more output tokens and noticeably slower responses."}
]} />

<PromptCard title="System-prompt block for unattended Opus 5.6 agents">{`Before you start, tell the user in one or two sentences what you plan to do, then give a one-line update whenever you begin a major new part of the work or change course.
Treat notes from other agents and your own earlier plans as things to verify, not as rules. Finish the task and report minor side effects rather than stopping for them; pause only for steps that could cause serious harm the user hasn't seen.
Before giving any number, work it out step by step in your thinking or with a tool, even if only the number is requested.`}</PromptCard>

## The migration checklist

<Steps items={[
  {title: "Swap the ID and check retention", body: "claude-opus-5-6 / claude-sonnet-5-6 (Bedrock: global.anthropic.claude-opus-5-6). For Opus, confirm 30-day retention or approved ZDR before the first request. On Microsoft Foundry, Opus 5.6 needs the Hosted on Anthropic option."},
  {title: "Make history append-only", body: "Search for any code that trims, rewrites or reorders earlier messages, the system prompt or the tool list. If you use an MCP connector, pin its tool list."},
  {title: "Clean schemas", body: "Replace nullable with anyOf plus null, remove other nonstandard keywords, and check schema_enforcement_failed before every JSON parse."},
  {title: "Fix config", body: "Rename MCP servers that contain colons, drop the 300K batch header, move Bedrock computer use to computer_toolset_20260801, and guard speed fast."},
  {title: "Sonnet: retune thinking", body: "Remove between_tools, set effort explicitly (high if you relied on Sonnet 5.5's default, low for latency-sensitive paths), raise max_tokens, and read past leading thinking blocks."},
  {title: "Streaming clients", body: "Reset idle timeouts on any event, including empty thinking_delta, or switch to display titles."},
  {title: "Decide your refusal policy", body: "Log stop_details.category, choose server-side fallback (default or a named list) or your own retry, and if you work in bio or security, apply to the verification programs early."},
  {title: "Run an effort sweep", body: "The levels have the same names but think differently on 5.6. Test low, medium and high on your own tasks and compare cost per task, not per token."}
]} />

## Should you move?

- **Opus 5.5 users: yes, and soon.** Same price, better results at `medium`, and often a lower cost
  per task. The exceptions are pretraining-adjacent and crypto/math research workloads, which will
  be routed back to Opus 5.5 anyway, and any pipeline that can't accept 30-day retention yet.
- **Sonnet 5.5 users: yes, but retune.** The default effort drop and the end of thinking-off change
  both latency and output shape. Latency-critical chat should be tested first. The docs' last resort
  for "still too slow" is to stay on Sonnet 5.5 with thinking off.
- **Fable 5.2 users:** Opus 5.6 beats Fable 5.2 on every launch-table row where Fable 5.2 is listed, at half the price.
  Anthropic still positions Fable 5.2 for the hardest long-horizon reasoning, "or when your evals on
  Opus 5.6 at higher effort still fall short", so run your evals before you downgrade.

<Quiz questions={[
  {
    q: "Your Opus 5.5 agent trims the oldest turns of long conversations to save tokens. What happens on Opus 5.6?",
    options: ["Nothing: trimming saves tokens on any model", "The request returns a 400 'bound to a different conversation' error once a returned thinking block no longer matches its prefix", "The API silently drops the trimmed turns' thinking and bills you less", "Opus 5.6 automatically compacts instead"],
    answer: 1,
    explain: "Both 5.6 models check that the system prompt, tools and earlier messages in front of a returned thinking block are unchanged, and by default a mismatch returns a 400. Conversations need to be append-only. Use mid-conversation system messages and the tool-change beta instead of edits."
  },
  {
    q: "A structured-output call on Sonnet 5.6 returns HTTP 200 but your JSON parser crashes. What is the most likely cause?",
    options: ["Sonnet 5.6 doesn't support structured outputs", "The response ended with stop_reason schema_enforcement_failed, and the code parsed it without checking", "The nullable keyword was ignored", "Thinking blocks are returned as JSON"],
    answer: 1,
    explain: "Both 5.6 models can stop without producing schema-valid output, signalled by the new schema_enforcement_failed stop reason (Bedrock returns an error instead). A nonstandard keyword like nullable would have caused a 400, not a 200."
  },
  {
    q: "A router starts a conversation on Sonnet 5.6 and escalates to Opus 5.6 for a hard step, then drops back to Sonnet 5.6. What happens to the reasoning?",
    options: ["It carries over in both directions", "Sonnet 5.6's reasoning carries to Opus 5.6, but Opus 5.6's blocks are dropped when the request goes back to Sonnet 5.6", "Neither direction carries reasoning", "The API returns a 400 on the switch back"],
    answer: 1,
    explain: "Sonnet 5.6's thinking blocks carry over only to Opus 5.6. Opus 5.6's blocks don't carry over to any other model, and they are account-bound too. The API drops unreadable blocks silently and doesn't bill them."
  },
  {
    q: "A number-theory research request is stopped on Opus 5.6 with category cryptanalysis. Which statement is correct?",
    options: ["The Cyber Verification Program will lift it", "In the apps it is redirected to Opus 5.5, and the classifier deliberately covers broad math, including some benign work", "It is redirected to Opus 5, like biology", "Server-side fallback never retries cryptanalysis refusals"],
    answer: 1,
    explain: "The crypto classifier redirects Opus 5.6 requests to Opus 5.5 and covers most cryptography, number theory, complexity theory and quantum algorithms research. The Cyber Verification Program doesn't lift these refusals. Biology goes to Opus 5. The categories fallback never retries are general_harms and reasoning_extraction."
  },
  {
    q: "You ran Sonnet 5.5 with thinking.type between_tools for a low-latency classifier. What is the documented migration?",
    options: ["Keep between_tools, it still works", "Send thinking disabled", "Omit thinking or send adaptive, use low effort, and raise max_tokens by about 1,024", "Set effort to max so the model finishes faster"],
    answer: 2,
    explain: "between_tools returns a 400 on Sonnet 5.6. Thinking is always on, so you control it with effort. Anthropic's table suggests low effort plus about 1,024 extra max_tokens for classifiers and chat (about 16,000 for coding, agents and documents)."
  }
]} />

<Flashcards cards={[
  {front: "schema_enforcement_failed", back: "New stop reason on Opus 5.6 / Sonnet 5.6: structured output or a strict tool call ended without matching the schema. Check for it before parsing. Bedrock returns an error instead."},
  {front: "Prefix check", back: "The API verifies that system, tools and earlier messages in front of a returned thinking block are unchanged. On 5.6 a failure returns a 400 'bound to a different conversation' by default."},
  {front: "cryptanalysis", back: "Refusal category for crypto and adjacent math research. Opus 5.6 redirects to Opus 5.5, Sonnet 5.6 to Sonnet 5.5. Not lifted by the Cyber Verification Program."},
  {front: "frontier_llm", back: "Refusal category for work that could speed up frontier AI development, such as pretraining data, tokenizers, architectures, optimizers and scaling. Opus 5.6 redirects to Opus 5.5."},
  {front: "CB-2", back: "Anthropic's RSP threshold for a model that, without safeguards, could provide scarce expertise for a novel chem/bio weapon. Opus 5.6 meets it, so bio requests are redirected to Opus 5."},
  {front: "Enterprise Frontier Safeguards", back: "Anthropic's route for enterprise customers who need zero data retention on Opus 5.6: the customer encrypts and stores its own data, and automated systems monitor it for abuse."}
]} />

## Next

- [Claude Opus 5.5: The Field Guide](/docs/models/opus-5-5-field-guide): the model you're most likely migrating from, and its own set of 400s
- [Server-side fallbacks](/docs/api/server-side-fallbacks): set up the classifier routing above on purpose instead of by accident
- [Claude's LLM-research block](/docs/models/claude-llm-research-block-next-opus): the background on the `frontier_llm` classifier, billed refusals and sticky routing

## Sources & further reading

- [Introducing Claude Opus 5.6 and Claude Sonnet 5.6 — Anthropic (21 December 2026)](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6): launch post, benchmark and cost-per-task charts, tester reports, safeguards (bio/CB-2, cryptography, pretraining, images, cyber), alignment results, availability and holiday limits
- [Claude Opus 5.6 and Claude Sonnet 5.6 System Card — Anthropic](https://www.anthropic.com/document/claude-opus-5-6-sonnet-5-6-system-card): full safety and alignment evaluations, CB-2 reasoning, RoboDojo methodology
- [What's new in Claude Opus 5.6 — Claude Platform docs](https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6): breaking changes, behavior differences, thinking-block portability, refusals and fallback
- [What's new in Claude Sonnet 5.6 — Claude Platform docs](https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6): thinking can't be disabled, effort default, advisor tool, one-way reasoning carry-over
- [Claude Opus 5.6 migration guide](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide) and [Claude Sonnet 5.6 migration guide](https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide): the nullable fix, append-only patterns, the max_tokens table for thinking-off code
- [Prompting Claude Opus 5.6 — Claude Platform docs](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-6): measured effects of the research-focus, progress-update, slow-command, 1-hour-cache, word-limit and refusal-note techniques
- [Fallback models — Claude Platform docs](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback/reference/fallback-models): permitted fallback models per requested model and Sonnet 5.6's default category routing
- [Claude Opus 5.6 model page](https://platform.claude.com/docs/en/models/opus-5-6/overview) and [Claude Sonnet 5.6 model page](https://platform.claude.com/docs/en/models/sonnet-5-6/overview): IDs per platform, cache pricing, cutoffs, retirement dates
- [Anthropic Claude Opus 5.6, Sonnet 5.6 — CNBC (21 December 2026)](https://www.cnbc.com/2026/12/21/anthropic-claude-opus-sonnet-5-6-models.html): launch coverage alongside OpenAI's same-day announcement
