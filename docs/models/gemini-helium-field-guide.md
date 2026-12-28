# Gemini Helium for Claude Users: Same Price as Hydrogen, Fewer Tokens, Five Migration Traps (Dec 2026)

> Source: https://derob98.github.io/ailmanac/docs/models/gemini-helium-field-guide · AILmanac (CC BY 4.0) · last verified 2026-12-22

Google shipped Gemini Helium on December 18, 2026 as the successor to Gemini 4 Hydrogen, at Hydrogen's exact rate card ($1.50 / $7.50 per 1M tokens). The saving is in the token count: Google says it matches Hydrogen's top score with over 40% fewer output tokens. What the launch coverage skips: the model ID has no version and no dated snapshot, explicit caching is gone, PDFs now arrive as page images only, cache writes start billing on January 12, 2027, and the headline coding benchmark is 9.1%.

<LevelBadge level="intermediate" />

Google released **Gemini Helium** on **December 18, 2026**, about five weeks after the model it replaces, **Gemini 4 Hydrogen**. It costs exactly what Hydrogen costs, it is the new default for the Gemini agent, and it went generally available on both the free and paid API tiers the same day.

Coverage summed it up as "faster and cheaper." Only the first half is about the price list. The rate card did not move. What moved is how many tokens the model spends: Google says Helium **matches Hydrogen's top intelligence score using over 40% fewer output tokens** at its default setting. That's the same story Anthropic told with [Sonnet 5.5](/docs/models/sonnet-5-5-field-guide): an unchanged rate card, with the saving coming from token count. You only collect it if your own workload behaves the way Google's did.

This lesson is for a Claude user deciding whether to route work to Helium, or porting a Hydrogen integration to it. It covers the numbers that matter, the five changes that will break or quietly degrade an existing integration, the caching price change arriving three weeks after launch, and how to read a benchmark table that compares Helium with nothing except its predecessor.

<Callout type="objectives" items={[
  "Know what shipped: model ID gemini-helium, $1.50 / $7.50 per 1M tokens, a 1M window shared by input, thinking and output, default thinking level high",
  "Explain why 'same price, 40% fewer output tokens' is a per-task claim you have to measure, not a discount you receive",
  "Migrate a Hydrogen or Claude call without hitting the five traps: explicit caching, PDF text, video sampling, sampling parameters, thought blocks",
  "Plan for the January 12, 2027 Gemini 4 caching change (writes at 1.25x input, reads at 0.05x, 5-minute TTL)",
  "Read Google's launch table correctly: every row is Helium vs Hydrogen, and the coding row's absolute score is 9.1%"
]} />

<VerifyNote lastVerified="2026-12-22" source="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">
Launch date, the "over 40% fewer output tokens" and "up to two times faster" claims, the 20–30% live-coding cost estimate and every benchmark figure come from Google's launch post. The model ID, limits, modalities and feature list come from the [Gemini Helium model page](https://aistudio.google.com/docs/models/gemini-helium). Pricing and the January 12, 2027 caching change come from the [Gemini API pricing page](https://aistudio.google.com/docs/pricing). Thinking levels and the migration notes come from [What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium) and the [thinking guide](https://aistudio.google.com/docs/thinking). The Hydrogen succession and the December deprecations come from the [Gemini API changelog](https://aistudio.google.com/docs/changelog). **Not published, as of this check:** a knowledge cutoff for Helium, a long-context price tier, and any retirement date for Hydrogen. Third-party coverage disagrees on whether free users get Helium directly or only through auto model selection. Google's post says free users reach it in the Gemini app through auto selection, so that is the version we use.
</VerifyNote>

## The one-sentence version

Helium is Hydrogen's replacement at Hydrogen's price, and it's worth trying where Gemini already fits your stack. It changes your bill only if it really spends fewer tokens on *your* tasks, and it changes your integration in five places whether you planned for that or not.

## Model card at a glance

| | Gemini Helium |
|---|---|
| Model ID | `gemini-helium` (listed as "Stable", with no dated or preview variant) |
| Replaces | `gemini-4-hydrogen` (succeeded, not shut down; no retirement date published) |
| Context window | 1,048,576 tokens, **shared** by input, thinking and output |
| Max output | 65,536 per request by default, up to the full 1M window |
| Input | Text, image, video, audio, documents (PDF, Office, OpenDocument) |
| Output | Text only (no image generation, no audio generation, no Live API) |
| Thinking | `thinking_level`: `minimal`, `low`, `medium`, `high` (default), `xhigh` |
| Tools | Function calling, structured outputs, code execution, computer use, Google Search and Maps grounding, URL context, file search, tool retrieval (preview) |
| Caching | **Implicit only.** Explicit caching is not supported |
| Price, standard | $1.50 input / $7.50 output per 1M tokens (output includes thinking); cache reads $0.075 |
| Price, Batch or Flex | $0.75 / $3.75; Priority $2.70 / $13.50 |
| Free tier | Yes. Free-tier data is used to improve Google's products |

Two rows deserve a second look before you go further.

**The model ID has no version in it.** Earlier generations used IDs like `gemini-3.8-flash` or `gemini-4-hydrogen`. Helium is just `gemini-helium`, and the model page lists no dated snapshot you could pin. Google says Helium belongs to the Gemini 4 family in its developer docs, but the name no longer says so. If you need behavior that stays fixed for an audit trail or an eval baseline, read [Is the model nerfed?](/docs/models/is-the-model-nerfed) for why pinning matters. Then decide whether an unpinnable ID is acceptable for that workload.

**Output includes thinking.** `max_output_tokens` counts thinking tokens, and a response that hits the cap comes back incomplete. At the default `high` level, a hard-coded small cap from an older integration is the fastest way to get truncated answers. Google's own migration note says to raise it, up to 65,536.

## "Same price, fewer tokens" — what you actually save

Google makes three cost claims, and each one is measured under different conditions:

- **Over 40% fewer output tokens** than Hydrogen, at the *default* thinking level, while matching Hydrogen's *top* intelligence score.
- **Up to two times faster** coding turns, measured at `xhigh`.
- **20% to 30% lower** estimated live-coding costs, measured at `medium`.

Those come from three different settings, so you can't stack them. The 40% figure also covers output tokens only, and input is often most of an agent's bill. Here's a worked example for one agent turn with 30,000 input tokens and 4,000 output tokens on Hydrogen:

| | Input cost | Output cost | Total |
|---|---|---|---|
| Hydrogen (4,000 output) | 30,000 × $1.50/M = $0.045 | 4,000 × $7.50/M = $0.030 | **$0.075** |
| Helium, if output drops 40% (2,400) | $0.045 | 2,400 × $7.50/M = $0.018 | **$0.063** |

A 40% cut in output tokens becomes a **16% cut in the bill** for this input-heavy turn. For an output-heavy job, like long-form generation or a big refactor, the saving gets closer to the headline number. For retrieval-heavy agents it shrinks further. Measure your own ratio before you put the headline number into a budget.

The same arithmetic gives the comparison with Claude's workhorse. [Sonnet 5.5](/docs/models/sonnet-5-5-field-guide) lists at $2 / $10, so on that same turn with the same token counts it would cost $0.10. Helium's rate card is 25% lower on both input and output. But "the same token counts" is the assumption that never holds across vendors: tokenizers differ and so does output length. That's why the [cross-provider cost guide](/docs/models/what-ai-costs-across-providers) prices per *task*, not per token. Current Claude prices are always on [Models & pricing](/docs/whats-new/models-and-pricing).

## Migrating from Hydrogen (or from Claude)

Google's migration notes list behavior changes that a working Hydrogen integration will run into. Two of them raise errors. Two return a 200 while the result quietly changes, and those two are the dangerous ones.

<Steps items={[
  {title: "Remove explicit caching", body: "Helium supports implicit caching only. Calls that use cachedContents, caches.create or a cached_content field have to drop them. If your cost model assumed explicit cache hits on a long shared prefix, re-measure: implicit caching decides on its own what gets reused."},
  {title: "Decide what your PDFs should send", body: "By default Helium sends only the rendered page images of a PDF (page_image). The extracted text layer is no longer included. Your request still succeeds, but extraction quality on text-dense documents can change. To get the old behavior, set content_layers to [\"page_image\", \"page_text\"]."},
  {title: "Pin video sampling if you depend on it", body: "If you leave out processing, Helium now uses \"auto\" (agentic video understanding). If your pipeline assumes fixed 1 FPS frame sampling, for cost predictability or reproducible evals, set \"processing\": \"static\"."},
  {title: "Strip sampling parameters", body: "Google's migration notes say to remove temperature, top_p and top_k. An out-of-range temperature or top_p returns a 400, and so does top_k on the Interactions API. A Claude port that carries temperature=0.2 over by habit is the usual culprit."},
  {title: "Return thought blocks unchanged", body: "In stateless mode, send thought blocks back exactly as you received them. This matches the rule Claude users already know for thinking blocks."},
  {title: "Raise max_output_tokens and re-run your evals", body: "Thinking counts against the output cap, and the window is shared, so an old 8K cap can truncate a high-thinking answer. Raise it, then re-run your eval set at default, low and minimal to find the cheapest level that still passes."}
]} />

<PromptCard title="Minimal Helium call with an explicit thinking level (REST)">
{`curl "https://generativelanguage.googleapis.com/v1beta/models/gemini-helium:generateContent" \\
  -H "x-goog-api-key: $GEMINI_API_KEY" \\
  -H "Content-Type: application/json" \\
  -d '{
    "contents": [{"role": "user", "parts": [{"text": "Summarize the attached changelog in five bullets."}]}],
    "generationConfig": {
      "thinkingConfig": {"thinkingLevel": "low"},
      "maxOutputTokens": 65536
    }
  }'`}
</PromptCard>

The `thinking_level` name follows the snake_case form in Google's thinking guide. The REST body above uses the camelCase JSON form. Check the [thinking guide](https://aistudio.google.com/docs/thinking) for the exact field your SDK version expects.

The new `minimal` level is the one real addition to the thinking dial. Hydrogen offered `low` through `xhigh`, both models default to `high`, and Helium adds `minimal` at the bottom. For extraction, classification and routing, where reasoning adds cost and little accuracy, `minimal` is the first setting to test. The [reasoning models comparison](/docs/models/reasoning-models-compared) explains why the lowest level that passes your evals is usually the right one.

## The caching change three weeks after launch

The pricing page carries a notice that applies to every Gemini 4 model, Helium included: **starting January 12, 2027, cache writes cost 1.25x the base input rate, cache reads bill at 0.05x, and the default TTL is 5 minutes.**

Since Helium supports implicit caching only, you don't decide what gets written. Before that date, run one experiment: send a real day's traffic and compare cached-token counts with your bill. A prefix reused once inside five minutes is the break-even trap described in [Prompt caching across providers](/docs/models/prompt-caching-across-providers): with a write premium, caching something you read only once costs *more* than not caching it.

<Callout type="warning" items={[
  "The 1.25x write premium matches what Anthropic charges for 5-minute cache writes, so a Claude cost model you already trust ports over with two changes: plug in the 0.05x read rate, and remember that on Helium you cannot choose the breakpoints.",
  "Bookmark the pricing page and re-check it after January 12, 2027. This guide reports the notice as published, not a bill we have seen."
]} />

## Reading the launch table

Every row in Google's table compares Helium with **Hydrogen and nothing else**. There is no Claude column, no GPT column, and no row from another vendor's harness. That's not a trick. It's what a successor launch looks like. But it means the table can tell you "upgrade from Hydrogen" and nothing about "switch from Claude."

| Benchmark (Google's figures) | Helium | Hydrogen |
|---|---|---|
| Artificial Analysis Intelligence Index v5.1 (xhigh) | 55 | 50 |
| HLE-Diamond (xhigh) | 64.7% | 58.8% |
| Agents' Last Exam | 74.3% | 67.3% |
| GraphWalks, 256K–1M tokens | 86.8% | 58.5% |
| SWE-sweep, mini-SWE harness | **9.1%** | 5.3% |
| SWE-sweep, Antigravity CLI harness | 18.9% | 13.5% |
| Gray Swan indirect prompt injection (attack success, lower is better) | 1.3% | 3.7% |

Three things stand out.

**The coding row is low in absolute terms.** SWE-sweep improved by about 70% relative, from 5.3% to 9.1%, which is a real gain on a very hard benchmark. Still, nine percent is the number to remember, not the percentage change. The same model doubles its score in Google's own CLI harness, and that's exactly the harness effect [How to read an AI benchmark](/docs/models/reading-ai-benchmarks) warns about: the scaffold moves the score as much as the model does.

**Long-context retrieval is the biggest gain.** GraphWalks across 256K–1M tokens went from 58.5% to 86.8%. If you route Gemini for whole-repository or long-document work, this is the row that justifies testing first. Pair it with [Long context](/docs/prompting/long-context) for how to structure those prompts.

**The index number is version-specific.** Google quotes Intelligence Index **v5.1**. Scores from other index versions, including the figures on several of our older model pages, are not on the same scale. Before you compare Helium's 55 with any other model, make sure both numbers come from the same index version.

The prompt-injection row is good news for anyone giving the model tools that read untrusted content: 1.3% attack success, down from 3.7%. It's still not zero, and nothing in [Prompt injection defense](/docs/security/prompt-injection) changes because of it.

## Two December deprecations to check on the same day

The same changelog that announced Helium also records quiet model redirects. If you call older Gemini IDs, check these before you blame Helium for anything:

- **December 15, 2026:** `gemini-4-argon` is deprecated, and requests now route to `gemini-4-carbon`. If you followed our [Argon field guide](/docs/models/gemini-4-argon-field-guide), the model answering those calls has changed.
- **December 1, 2026:** `gemini-2.5-pro` routes to `gemini-3.8-flash`, and `gemini-2.5-flash` routes to `gemini-3.5-flash-lite`.

A redirect keeps your code running and changes the model underneath it. That's the strongest argument for logging which model served each request and re-running your evals after every provider changelog entry. [Is the model nerfed?](/docs/models/is-the-model-nerfed) has the protocol.

## When to reach for Helium, and when to stay on Claude

<Callout type="tip" items={[
  "Try Helium for: high-volume Gemini work you already run on Hydrogen (same price, likely fewer tokens), long-document retrieval across hundreds of thousands of tokens, and multimodal inputs that include audio or video, which Claude does not accept.",
  "Stay on Claude for: workloads where you need a pinned, dated model snapshot, prompts that depend on explicit cache breakpoints, and agentic coding, where Helium's own launch table tops out at 9.1% on its headline coding benchmark.",
  "Route, don't switch: model-routing patterns let you send long-document or audio jobs to Helium and keep the rest on Claude, behind one interface."
]} />

For the routing layer itself, see [Model routing patterns](/docs/models/model-routing-patterns) and [AI gateways](/docs/models/ai-gateways-litellm-openrouter-portkey).

## Quick check

<Quiz questions={[
  {
    q: "Helium costs the same per token as Hydrogen and Google says it uses over 40% fewer output tokens. For an agent turn with 30,000 input and 4,000 output tokens, roughly how much cheaper is it?",
    options: [
      "40% cheaper",
      "About 16% cheaper, because the cut applies only to output and input dominates this turn",
      "Not cheaper at all",
      "About 60% cheaper, because thinking tokens are free"
    ],
    answer: 1,
    explain: "Input stays $0.045. Output drops from $0.030 to $0.018, so the total goes from $0.075 to $0.063, about 16%. Thinking tokens are billed as output, not free."
  },
  {
    q: "Your Hydrogen pipeline extracts tables from PDFs. After switching the model ID to gemini-helium, requests still succeed but accuracy drops on text-dense pages. What is the most likely cause?",
    options: [
      "Helium does not accept PDFs",
      "Helium sends only rendered page images by default; add page_text to content_layers",
      "The free tier truncates PDFs",
      "Explicit caching was removed"
    ],
    answer: 1,
    explain: "By default only page_image is sent. Setting content_layers to [\"page_image\", \"page_text\"] restores the extracted text layer. It's a silent change: no error, only a different input."
  },
  {
    q: "Why can't Google's launch table tell you whether to move a workload from Claude to Helium?",
    options: [
      "It uses private benchmarks",
      "Every row compares Helium only with Hydrogen, so there is no cross-vendor column, and some rows change with the harness",
      "It only reports cost",
      "The numbers are rounded"
    ],
    answer: 1,
    explain: "A successor launch compares against its predecessor. SWE-sweep moves from 9.1% to 18.9% just by changing the harness, so even within Google's table the scaffold matters as much as the model."
  }
]} />

<Flashcards cards={[
  { front: "Gemini Helium: date, ID, replaces", back: "December 18, 2026. gemini-helium, Stable, with no dated snapshot. Succeeds gemini-4-hydrogen, which has no retirement date published." },
  { front: "Helium pricing", back: "$1.50 input / $7.50 output per 1M tokens (output includes thinking), cache reads $0.075. Batch and Flex half price. Priority $2.70 / $13.50. Identical to Hydrogen." },
  { front: "Thinking levels", back: "minimal, low, medium, high (default), xhigh. minimal is new compared with Hydrogen. max_output_tokens includes thinking." },
  { front: "The two silent migration changes", back: "PDFs default to page images only (add page_text to content_layers). Video processing defaults to auto (set static for fixed 1 FPS)." },
  { front: "January 12, 2027", back: "Gemini 4 caching change: writes at 1.25x base input, reads at 0.05x, default 5-minute TTL. Helium has implicit caching only." },
  { front: "December redirects", back: "gemini-4-argon routes to gemini-4-carbon (Dec 15). gemini-2.5-pro routes to gemini-3.8-flash and gemini-2.5-flash to gemini-3.5-flash-lite (Dec 1)." }
]} />

<Callout type="takeaways" items={[
  "Helium keeps Hydrogen's $1.50 / $7.50 rate card. The saving comes from fewer output tokens, and on input-heavy agent turns 40% fewer output tokens is closer to a 16% smaller bill.",
  "The ID has no version or dated snapshot. Decide whether that's acceptable before you build an eval baseline on it.",
  "Five migration items: remove explicit caching, choose PDF content_layers, pin video processing, strip sampling parameters, return thought blocks unchanged. Then raise max_output_tokens.",
  "From January 12, 2027, Gemini 4 cache writes cost 1.25x input. Measure your implicit cache hit rate before then.",
  "The launch table is Helium vs Hydrogen only. Long-context retrieval (GraphWalks 86.8%) is the standout. Coding (SWE-sweep 9.1%) is not a reason to leave Claude."
]} />

## Sources & further reading

- [Google: Gemini Helium, fast AI for high-volume workloads (official blog, December 18, 2026)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/): launch claims, availability, benchmark table
- [Google AI Studio: Gemini Helium model page](https://aistudio.google.com/docs/models/gemini-helium): model ID, limits, modalities, features
- [Google AI Studio: What's new in Gemini Helium](https://aistudio.google.com/docs/whats-new-gemini-helium): thinking levels and migration notes
- [Google AI Studio: Gemini API pricing](https://aistudio.google.com/docs/pricing): rate card, Batch/Flex/Priority, the January 12, 2027 caching notice
- [Google AI Studio: Gemini API changelog](https://aistudio.google.com/docs/changelog): Hydrogen succession, December deprecations and redirects

## Next

- [Gemini for Claude users](/docs/models/gemini-for-claude-users): the broader orientation if Gemini is new to you
- [Gemini 3.8 Flash for Claude users](/docs/models/gemini-3-8-flash): the previous workhorse and the thinking-level habits that still apply
- [What AI costs across providers](/docs/models/what-ai-costs-across-providers): turn per-token rate cards into per-task budgets
