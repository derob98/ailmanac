# Claude Opus 5: The Field Guide

> Source: https://derob98.github.io/ailmanac/docs/models/opus-5-field-guide · AILmanac (CC BY 4.0) · last verified 2026-07-25

Opus 5 shipped 24 July 2026 as Anthropic's fourth model in two months — same $5/$25 pricing as Opus 4.8 but more than double the Frontier-Bench score, 3× ARC-AGI-3 vs the next-best model, and a new xhigh/max effort tier. The benchmarks that matter, the two 400-errors that break naive migrations, and when Opus 5 replaces Fable 5 in your stack.

<LevelBadge level="intermediate" />

On **24 July 2026** Anthropic released **Claude Opus 5** (`claude-opus-5`) — the fourth model in two months, after Sonnet 5 (30 June) and Fable 5 / Mythos 5 (9 June). The headline is boring on purpose: **same $5 in / $25 out per MTok pricing as Opus 4.8**, same 1M context, same 128k output cap. The interesting part is what those unchanged numbers now buy you: **44.4% on Frontier-Bench v0.1 vs Opus 4.8's 18.7%** (more than double), **96.0% on SWE-bench Verified**, and **30.16% on ARC-AGI-3 — roughly three times GPT-5.6 Sol's 7.78% and twenty times Opus 4.8's 1.52%**. Opus 5 is now the **default model for Claude Max** and the strongest available on Claude Pro.

This page is the practical field guide: what the numbers actually mean for your stack, the two API contract changes that will 400-error a naive migration, when Opus 5 legitimately replaces Fable 5 (and when it doesn't), and the new `xhigh` / `max` effort tier.

<Callout type="objectives" items={[
  "Know what Opus 5 is: 1M context, 128k output, $5 in / $25 out per MTok — same shape as Opus 4.8, materially better numbers",
  "Understand the two API constraints that break naive migrations: thinking-disabled restrictions at high effort, and thinking-on-by-default eating your max_tokens budget",
  "Read the benchmarks the way agent-team leads read them — Frontier-Bench, ARC-AGI-3, SWE-bench Pro, OSWorld 2.0 — and know which are meaningful for your workload",
  "Do the honest pricing math: when Opus 5 at max effort beats Fable 5 on cost-per-solved-task, and when it doesn't",
  "Pick the right effort tier — the new xhigh and max tiers earn their keep on Frontier-Bench and ARC-AGI-3, waste tokens elsewhere",
  "Plan the Opus 4.1 → Opus 5 deprecation before the 5 August 2026 retirement date",
]} />

<VerifyNote lastVerified="2026-07-25" source="https://www.anthropic.com/news/claude-opus-5">
Release date, model ID, pricing, context/output caps, effort tiers, and benchmark numbers verified against Anthropic's launch post, the Claude Platform models overview, and the Opus 4.8 → Opus 5 migration guide on 25 July 2026. Introductory pricing does **not** apply to Opus 5 — standard $5 in / $25 out per MTok from launch. Fast mode is a separate model surface at $10 / $50 per MTok, ~2.5× wall-clock speed. Batch API is 50% off ($2.50 / $12.50). Prompt-cache hits at $0.50/MTok, 5-min writes at $6.25. Opus 4.1 (`claude-opus-4-1-20250805`) retires **5 August 2026** — migrate before that date. Cross-check the [Current Models & Pricing](/docs/whats-new/models-and-pricing) table before pinning a model.
</VerifyNote>

## The one-paragraph version

Opus 5 is a **pricing-neutral capability bump**, not a repricing. Same $5 / $25 per MTok as Opus 4.8, same 1M-token context, same 128k max output on the synchronous Messages API, same reliable knowledge cutoff shifted to **May 2026**. What changed is what those tokens do: on Frontier-Bench v0.1 (Anthropic's own hardest coding-agent eval) Opus 5 scores **44.4% at `xhigh` effort** vs Opus 4.8's 18.7% — more than double at the same list price. On ARC-AGI-3, novel-problem solving jumps from 1.52% to 30.16%. Two contract changes will break naive migrations: adaptive thinking is on by default and shares your `max_tokens` budget with the response, and `thinking: {"type": "disabled"}` now returns **400** at the new `xhigh` or `max` effort tiers. Opus 5 is the new default on Claude Max, the strongest model available on Claude Pro, and available via the Claude API, Bedrock (`anthropic.claude-opus-5`), Google Cloud (`claude-opus-5`), Microsoft Foundry, and Claude Platform on AWS.

## What actually changed vs Opus 4.8

Opus 4.8 shipped in April 2026 as the first Opus with a 1M context window and adaptive thinking on by default. Opus 5 keeps every one of those defaults, so on the wire the request/response shape is nearly identical. Four things moved:

- **The numbers.** Frontier-Bench v0.1 went from 18.7% to 44.4% (xhigh) / 43.3% (max). SWE-bench Multimodal from 38.4% to 59.4%. OSWorld 2.0 from 55.7% to 70.57%. Zapier AutomationBench from 17.0% to 26.0%. ARC-AGI-3 from 1.52% to 30.16% at high effort.
- **A new `max` effort tier** slots above `xhigh`, and `thinking: {"type": "disabled"}` no longer works at `xhigh` or `max` (400 error). The intent is that at those tiers you're explicitly paying for reasoning, so silently disabling it is now a bug rather than a preference.
- **Self-verification is now default behavior**, not a prompted habit. Anthropic's migration guide explicitly warns you to **remove manual "check your work" instructions** — otherwise you get double-verification and burned tokens. This is the most common surprise in the first day of running Opus 5 code that used to run on Opus 4.8.
- **Prompt caching no longer invalidates on mid-conversation tool changes** (beta). If your agent loop swaps its tool list per step, the cache prefix now survives; on Opus 4.8 you paid a fresh write every time.

## The two 400-errors that will break migration

<Steps items={[
  {title: "thinking: disabled at xhigh or max returns 400", body: "Opus 4.8 let you disable thinking at any effort level. Opus 5 only allows thinking: {\"type\": \"disabled\"} at high effort or below. Pairing it with xhigh or max is a hard error. If you have a wrapper that always disables thinking (some teams do this to keep responses terse), either drop effort to high or delete the thinking field and let adaptive thinking run."},
  {title: "Adaptive thinking eats your max_tokens budget", body: "Same trap as the Sonnet 5 migration. max_tokens is a hard cap on total output — thinking blocks plus response text. If you sized max_tokens for 'just the answer' on Opus 4.8 with thinking disabled, and you don't disable it on Opus 5, you'll see truncated answers with stop_reason: 'max_tokens'. Raise max_tokens, drop effort to medium, or explicitly disable thinking at high or below."},
  {title: "Manual extended thinking is still 400", body: "Inherited from Opus 4.7 — thinking: {type: 'enabled', budget_tokens: N} returns 400. Use effort instead. If you were computing a per-request budget, replace that logic with an effort selector; the adaptive controller now decides how long to think based on task difficulty."},
  {title: "Self-verification is default — remove your prompted verification", body: "Not a 400, but a silent cost regression. Opus 5 iterates and self-checks unprompted. Any 'now verify your answer step by step' scaffolding you added on 4.6 or 4.8 will trigger a second verification pass and roughly double thinking tokens on hard prompts. Delete those instructions and re-run your eval."}
]} />

<PromptCard title="Minimal safe migration — Opus 4.8 to Opus 5">
{`# Before (Opus 4.8) — worked
response = client.messages.create(
    model="claude-opus-4-8",
    max_tokens=4096,
    extra_body={"effort": "max"},
    thinking={"type": "disabled"},           # allowed on 4.8 at any effort
    system="After answering, verify your work step by step.",
    messages=[...],
)

# After (Opus 5) — three edits
response = client.messages.create(
    model="claude-opus-5",
    max_tokens=16384,                        # thinking now shares this budget
    extra_body={"effort": "max"},
    # thinking={"type": "disabled"}          # 400 at xhigh/max — remove it
    system="Answer the question.",           # drop the verify instruction — Opus 5 self-verifies
    messages=[...],
)`}
</PromptCard>

## The benchmarks that actually matter

Anthropic published a lot of numbers on launch day. Three are load-bearing for real workloads, one is a marketing trophy, and two are worth reading carefully because they show where Opus 5 is *not* the top choice.

- **Frontier-Bench v0.1 — 44.4% (xhigh) vs Opus 4.8's 18.7%.** This is Anthropic's hardest agentic-coding eval — long-horizon tasks that require the model to run tools, iterate, and self-correct. The 2.4× jump at the same price is the single strongest reason to migrate.
- **SWE-bench Verified — 96.0%.** Near-ceiling. If you were using Opus 4.8 or Fable 5 for SWE-bench-style bug fixes, Opus 5 is a straight upgrade. But SWE-bench Verified is now a saturated benchmark — small differences don't discriminate models the way they used to.
- **OSWorld 2.0 — 70.57% vs Opus 4.8's 55.7%.** Computer-use benchmark. If you're running Claude for Chrome, Claude Cowork's browser mode, or anything else that clicks around a real UI, this is the number to watch.
- **ARC-AGI-3 — 30.16% (high effort) vs GPT-5.6 Sol's 7.78% and Opus 4.8's 1.52%.** The marketing trophy. ARC-AGI-3 tests novel-problem solving that resists memorization, and Opus 5 is roughly 3× the next best model. Meaningful signal if your workload has real novelty; less meaningful if it's variants of things the internet has already solved.
- **SWE-bench Pro — 79.2% vs Fable 5's 80.0%.** Fable 5 still edges Opus 5 by 0.8pp on the harder SWE-bench Pro. Not enough to justify Fable 5's 2× price for most teams, but if you're in the top decile of code complexity and every point matters, note this.
- **Cybersecurity exploitation — Opus 5 sits behind Mythos 5.** Anthropic explicitly says Opus 5 is *not* the top cyber model. If you're doing defensive-cyber work and your organization is verified through Anthropic's verification programs, Mythos is still the pick.

## When Opus 5 replaces Fable 5 (and when it doesn't)

The interesting question this launch forces: **when do you actually need Fable 5's $10 / $50 pricing?** Anthropic's own claim is that Opus 5 hits within 0.5% of Fable 5's peak on CursorBench 3.2 at half the cost, and matches Fable 5's OSWorld 2.0 result at "just over one-third of the cost." That's the strong version of the argument. The honest version:

- **Pick Opus 5** for agentic coding, computer use, business automation, life-sciences reasoning, and anything where cost-per-solved-task matters more than the last 1-3pp of quality. This is >90% of production workloads.
- **Pick Fable 5** when the workload is (a) long-running agents where the *marginal* run genuinely benefits from the last percent (Anthropic frames Fable 5 as "next-generation intelligence for long-running agents"), (b) SWE-bench Pro-style hard code tasks where you've measured a real gap, or (c) any workload where you're already inside the accuracy-vs-cost curve where 2× cost buys real quality.
- **Pick Mythos** for defensive-cyber work, if your organization is verified. Since 6 October 2026 the way in is an application to the [Cyber Verification Program](https://support.claude.com/en/articles/14604842) — the successor to the invite-only [Project Glasswing](https://anthropic.com/glasswing) — and what its tiers grant is Mythos 5.1.

<PromptCard title="Honest cost-per-solved-task math">
{`# Fable 5 on a hard agentic task
#   ~500k input tokens, ~50k output tokens
#   500 * $10/M + 50 * $50/M = $5.00 + $2.50 = $7.50 per run
#   Fable 5 solve rate: ~46% (Frontier-Bench v0.1, xhigh)
#   Cost per solved task: $7.50 / 0.46 = ~$16.30

# Opus 5 on the same task
#   Same token budget
#   500 * $5/M + 50 * $25/M = $2.50 + $1.25 = $3.75 per run
#   Opus 5 solve rate: ~44.4% (Frontier-Bench v0.1, xhigh)
#   Cost per solved task: $3.75 / 0.444 = ~$8.45

# Opus 5 wins on cost-per-solved-task by ~48% at near-parity quality.
# Break-even: Fable 5 would need to be 2x cheaper per successful run,
# i.e. Opus 5 would have to drop below ~23% solve rate for Fable 5 to win.`}
</PromptCard>

## The new max effort tier — when it earns its keep

Opus 5 introduces `max` as an explicit tier above `xhigh`. Adaptive thinking now spans `low → medium → high → xhigh → max`, and `high` is the default on the Claude API and Claude Code. Two observations from the launch benchmarks:

- On Frontier-Bench v0.1, `xhigh` actually scores 44.4% vs `max` at 43.3% — max is *not* strictly better. It burns more tokens per attempt but the extra reasoning doesn't always convert on this eval.
- On tasks that reward long deliberation — ARC-AGI-3, novel research problems, hard mathematical reasoning (IMO 2026 gold-medal level, 42/42) — the higher tiers do earn their keep.

The practical rule: **default to `high`, move to `xhigh` when your eval shows measurable gains, only use `max` for workloads where you've verified reasoning depth matters more than throughput.** Don't set `max` and hope; measure.

## Life sciences, safety, and cyber posture

Three numbers worth pinning:

- **Life sciences.** Opus 5 is +10.2 percentage points over Opus 4.8 on organic chemistry and +7.7pp on protein prediction. If you're building agents for structural biology, bioinformatics, or synthesis planning, this is a real jump — not a within-noise improvement.
- **Prompt injection resistance.** On the Gray Swan benchmark, attacker success drops from Opus 4.8's 5.5% to **2.0%**. In Claude Cowork browser environments, auto-mode safeguards bring browser prompt-injection success to **0%** in Anthropic's measurements. Meaningful for anyone shipping Claude-for-Chrome-style agents.
- **Cyber classifiers.** Opus 5's cyber safeguards intervene **~85% less often than they do for Fable 5** — because Opus 5 is deliberately not the top cyber model, the intervention rate is dialed back. If you were seeing spurious safety refusals on legitimate security-research prompts on Fable 5, Opus 5 will feel noticeably less trigger-happy.

## Deprecation timeline you need to plan around

- **Opus 4.1 (`claude-opus-4-1-20250805`)** **retired on 5 August 2026**, eleven days after Opus 5's launch. Any surface still pinned to it is already failing on the Claude API.
- **Opus 4.5 was deprecated on 23 November 2026 and retires 22 January 2027**; Anthropic's recommended replacement is `claude-opus-5-5`. **Opus 4.6 / 4.7 / 4.8** are still Active, as is Opus 5 itself (not sooner than 24 July 2027). See [Deprecation & Migration Watch](/docs/whats-new/deprecations).
- **Opus 5's model ID is a pinned snapshot**, not an evergreen pointer. Starting with the 4.6 generation, the dateless-ID format still means "fixed snapshot." A future `claude-opus-5-1` would be a new ID, not a silent upgrade of `claude-opus-5`.

## Try it — one command

<PromptCard title="Run Opus 5 with the recommended defaults">
{`# Python — Claude SDK
from anthropic import Anthropic
client = Anthropic()

response = client.messages.create(
    model="claude-opus-5",
    max_tokens=8192,                    # room for adaptive thinking + response
    extra_body={"effort": "high"},      # default; move to xhigh only if evals justify
    system="You are a senior engineer. Answer directly and iterate until the task is complete.",
    messages=[{"role": "user", "content": "..."}],
)

# Claude Code
claude --model claude-opus-5

# For fast mode (2.5x speed, 2x cost)
# model="claude-opus-5-fast"  # separate model ID, $10/$50 per MTok`}
</PromptCard>

## Cheat sheet

<Flashcards cards={[
  {front: "Opus 5 API pricing", back: "$5 per MTok input, $25 per MTok output — identical to Opus 4.8. Batch API is 50% off ($2.50 / $12.50). Prompt-cache hits at $0.50/MTok."},
  {front: "Opus 5 vs Opus 4.8 on Frontier-Bench v0.1", back: "44.4% at xhigh (Opus 5) vs 18.7% (Opus 4.8). More than doubled at the same price."},
  {front: "Opus 5 vs Fable 5 on cost-per-solved-task", back: "Opus 5 solves at near-parity for ~half the token cost. Break-even would require Opus 5 solve rate to drop below ~23% for Fable 5 to win on cost."},
  {front: "The new effort tier", back: "max — sits above xhigh. On Frontier-Bench v0.1, xhigh (44.4%) actually beats max (43.3%). Only use max where reasoning depth is verified to matter."},
  {front: "The self-verification trap", back: "Opus 5 self-verifies by default. Prompted 'verify your answer step by step' instructions from Opus 4.6/4.8 now trigger double verification and roughly double thinking tokens on hard prompts. Delete them."},
  {front: "The two 400-errors on migration", back: "(1) thinking: disabled at xhigh or max. (2) Manual thinking budget_tokens still 400 (inherited from 4.7). Adaptive thinking on by default also eats your max_tokens — raise the cap."},
  {front: "ARC-AGI-3 result", back: "30.16% at high effort — ~3x GPT-5.6 Sol's 7.78% and ~20x Opus 4.8's 1.52%. Marketing trophy, but real signal on genuinely novel tasks."},
  {front: "Opus 4.1 retirement", back: "5 August 2026 — migrate any production surface pinned to claude-opus-4-1-20250805 before then."},
]} />

## Check your understanding

<Quiz questions={[
  {
    q: "You migrate a wrapper that pinned `model=\"claude-opus-4-8\"`, `effort: \"max\"`, and `thinking: {\"type\": \"disabled\"}` to Opus 5. What happens?",
    options: [
      "Runs fine — same behavior, better numbers.",
      "Returns a 400 error because thinking cannot be disabled at max effort on Opus 5.",
      "Silently ignores the disabled flag and runs with adaptive thinking.",
      "Downgrades to xhigh effort automatically."
    ],
    answer: 1,
    explain: "Opus 5 only allows thinking: {\"type\": \"disabled\"} at high effort or below. Pairing it with xhigh or max returns a hard 400. Drop effort to high, or remove the thinking field and let adaptive thinking run."
  },
  {
    q: "Your Opus 4.8 prompt ends with 'Now verify your answer step by step.' You swap to Opus 5 and see roughly double the thinking-token cost on hard prompts. Why?",
    options: [
      "Opus 5 has a bug in its verification path.",
      "Opus 5's tokenizer is different, so verification instructions cost more.",
      "Opus 5 self-verifies by default; the prompted instruction triggers a second verification pass.",
      "Adaptive thinking is disabled on Opus 5."
    ],
    answer: 2,
    explain: "Anthropic's migration guide explicitly warns to remove prompted verification. Opus 5 iterates and self-checks unprompted, so the old scaffolding causes double verification. Delete the instruction and re-run your eval."
  },
  {
    q: "For a production agentic-coding workload where solve rate matters and cost is a real constraint, which model does Opus 5's launch data most strongly support?",
    options: [
      "Fable 5 — it wins on SWE-bench Pro by 0.8pp, so quality dominates.",
      "Opus 5 — near-parity quality on Frontier-Bench and CursorBench at half Fable 5's list price.",
      "Sonnet 5 — the cheapest option is always the right default.",
      "Mythos 5 — highest-tier model available."
    ],
    answer: 1,
    explain: "Opus 5 hits within 0.5% of Fable 5's CursorBench 3.2 peak at half the cost. On Frontier-Bench, cost-per-solved-task math shows Opus 5 winning by ~48% at near-parity quality. Fable 5 only wins when the last 1-3pp of quality is worth 2x the token bill."
  },
  {
    q: "You set `effort: \"max\"` on every request expecting strictly better quality than `xhigh`. Anthropic's launch data suggests what?",
    options: [
      "max is always strictly better than xhigh — worth the extra tokens.",
      "max is worse than xhigh on all benchmarks — never use it.",
      "max helps on some tasks (novel reasoning, hard math) but on Frontier-Bench v0.1, xhigh actually scores higher (44.4% vs 43.3%).",
      "max only works for computer-use tasks."
    ],
    answer: 2,
    explain: "max is not strictly better. On Frontier-Bench v0.1, xhigh beats max. Higher tiers earn their keep on ARC-AGI-3, IMO-level math, and novel-problem tasks — measure before defaulting to max."
  },
  {
    q: "Which of these is the deprecation date you must plan around after Opus 5's launch?",
    options: [
      "Opus 4.5 retires 5 August 2026.",
      "Opus 4.1 (claude-opus-4-1-20250805) retires 5 August 2026.",
      "Opus 4.8 retires 31 December 2026.",
      "There are no active deprecations tied to the Opus 5 launch."
    ],
    answer: 1,
    explain: "Opus 4.1 retires 5 August 2026 — eleven days after Opus 5's launch. Any production surface still pinned to claude-opus-4-1-20250805 must migrate before that date."
  }
]} />

## Where to go next

- [Claude Sonnet 5: The Field Guide](/docs/models/sonnet-5-field-guide) — the balanced tier and Claude Code's default; migrating from Sonnet 4.6 has its own 400-traps
- [Fable 5 & Mythos 5: The Flagship Field Guide](/docs/models/fable-5-mythos-5-flagship) — when the top tier actually earns 2x the cost
- [Choosing a Model in 2026](/docs/models/choosing-a-model) — the decision tree across the whole Anthropic lineup
- [Adaptive Thinking & Effort Tuning](/docs/api/thinking-and-effort) — how effort maps to real token spend
- [Prompt Caching Economics](/docs/frontiers/prompt-caching-economics) — the cache-hit math that turns Opus 5's headline price into your actual bill
- [Current Models & Pricing](/docs/whats-new/models-and-pricing) — the always-current table; check before pinning

## Sources & further reading

- [Introducing Claude Opus 5 — Anthropic (24 July 2026)](https://www.anthropic.com/news/claude-opus-5) — the launch post, benchmark tables, and safety notes
- [Claude Platform docs — Models overview](https://platform.claude.com/docs/en/models/overview) — pricing tables, snapshot IDs, Bedrock/GCP identifiers, effort defaults
- [Migration guide — Opus 4.8 to Opus 5](https://platform.claude.com/docs/en/about-claude/models/migration-guide) — the official list of contract changes and the self-verification warning
- [MarkTechPost — Opus 5 launch coverage (24 July 2026)](https://www.marktechpost.com/2026/07/24/meet-the-new-claude-opus-5-frontier-class-agentic-coding-and-computer-use-at-unchanged-opus-pricing/) — benchmark-by-benchmark breakdown including SWE-bench, ARC-AGI-3, and Chartography numbers
- [Interesting Engineering — Opus 5 coding coverage](https://interestingengineering.com/culture/anthropic-claude-opus-5-coding-performance) — cost-per-task framing
- [TheNextWeb — Opus 5 launch analysis](https://thenextweb.com/news/anthropic-claude-opus-5-launch-frontier-bench-coding) — release cadence and Fable 5 comparison
- [BigGo Finance — Opus 5 pricing analysis](https://finance.biggo.com/news/f43fc4c1-53fd-4f49-9e0e-4246307a0391) — fast mode economics and prompt-cache changes
- [Model deprecations — Anthropic](https://platform.claude.com/docs/en/about-claude/model-deprecations) — the Opus 4.1 retirement date and the broader lifecycle policy


## Next

- [Claude Opus 5.5: The Field Guide](/docs/models/opus-5-5-field-guide) — the successor, released 22 September 2026: $4/$20, cache reads on a 5% tier, and four more breaking changes on top of the ones above
- [Claude Sonnet 5: The Field Guide](/docs/models/sonnet-5-field-guide)
