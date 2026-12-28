# Gemini 4 Argon: The Field Guide for Claude Users (Sep 30, 2026)

> Source: https://derob98.github.io/ailmanac/docs/models/gemini-4-argon-field-guide · AILmanac (CC BY 4.0) · last verified 2026-12-22

Google's Gemini 4 generation opens with Argon and one headline number: a 1M-token OUTPUT limit, up from 64K. Context stayed at 1M. What the coverage gets wrong: the independent Artificial Analysis index puts Argon at 53 — five points BEHIND Claude Opus 5.5's 58 — and its cheaper $1.99-per-task cost comes from the rate card, not efficiency, since it burns 62K output tokens per task against GPT-6 Astra's 27K. Plus: a 15% hallucination rate (lowest measured), and why you almost certainly cannot call it yet.

<LevelBadge level="intermediate" />

Google opened the **Gemini 4** generation on **September 30, 2026** with a single model, **Argon**, and a number nobody else has: a **1 million token output limit, up from the previous 64K**. Not the context window — that stayed at 1M. The *output* ceiling went up 16x.

It landed at the top of Hacker News and stayed there. It also landed in a strange place commercially: Google's own post says Argon "leads or ties for the highest score in more categories than GPT-6 Astra or Claude Opus 5.5," while the independent Artificial Analysis Intelligence Index published the same week puts Argon at **53 against Claude Opus 5.5's 58**. Both statements are accurate. They measure different things, and the gap between them is the most useful thing on this page.

This lesson is for a Claude user deciding whether Argon changes anything about their routing. It covers what the 1M output limit actually buys, how to read two contradictory benchmark stories, the per-task economics that the "40% cheaper" headlines invert, and why your access request will probably be declined.

<Callout type="objectives" items={[
  "Separate the 1M output limit from the 1M context window — they are different ceilings and only one of them moved",
  "Reconcile Google's '13 of 18 categories' claim with the independent index that places Argon 5 points below Claude Opus 5.5",
  "Price a task properly: why 62K output tokens against Astra's 27K means Argon's advantage is its rate card, not its efficiency",
  "Read the 15% hallucination rate for what it is — an abstention behaviour, not a knowledge win",
  "Understand what the Fairwind Program gates, what it requires of your org, and why Argon is effectively uncallable for most readers"
]} />

<VerifyNote lastVerified="2026-10-01" source="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/">
Launch date, the "1M tokens, up from the previous 64K" output figure, introductory and standard pricing, the internal use-case numbers (quantum 40%, 300+ TiB, Fuchsia Zircon 800K lines, libgav1 32K lines / 2.7x) and the Wiz partnership come from Google's launch post. Fairwind eligibility and the access terms come from the [Fairwind Program page](https://deepmind.google/fairwind-program/); the cyber-specific benchmarks from [DeepMind's Gemini cyber page](https://deepmind.google/models/gemini/cyber/). The Intelligence Index scores, 62K-vs-27K output tokens per task, AA-Omniscience hallucination rates and per-task costs are Artificial Analysis' figures as reported by The Decoder and Trending Topics. The 18-benchmark comparison table is Google's own evaluation report as reproduced by VentureBeat.

**Two discrepancies, both unresolved and both load-bearing.** (1) Artificial Analysis' index is quoted as **53** by The Decoder and as **52.6** by Trending Topics, and Opus 5.5 as **58** and **57.6** respectively — the same numbers rounded or not. We use the unrounded pair where precision matters. (2) Google's framing and the independent index disagree on whether Argon leads the frontier; we present both rather than pick. **No API model ID has been published** — Google's docs do not yet list an Argon identifier, so anyone showing you one is guessing. Pricing is introductory and explicitly scheduled to double; re-check before you budget.
</VerifyNote>

<VerifyNote lastVerified="2026-12-22" source="https://aistudio.google.com/docs/changelog">
**Deprecated December 15, 2026.** Google's changelog records `gemini-4-argon` as deprecated, with requests now routed to `gemini-4-carbon`. Calls to the Argon ID keep working but are served by a different model, so the numbers on this page describe Argon, not what answers those calls today. For the redirect and the current Gemini workhorse, see [Gemini Helium for Claude users](/docs/models/gemini-helium-field-guide).
</VerifyNote>

## The one-sentence version

Gemini 4 Argon is Google's new frontier model, **1M-token input context** and a **1M-token output limit** (up from 64K), priced at an introductory **$2 in / $10 out per 1M tokens** with cached input at **95% off**, rising to **$4 / $20** after the introductory period. It is not generally available: it is rolling out to vetted cyber defenders through the **Fairwind Program**, then to paid API customers and Google AI Ultra subscribers. On Google's own 18-benchmark set it leads or ties in 13 categories; on the independent Artificial Analysis Intelligence Index it scores 53, tying GPT-6 Astra and [Claude Fable 5.1](/docs/models/fable-5-1-field-guide) and sitting five points below [Claude Opus 5.5](/docs/models/opus-5-5-field-guide).

## The number that is not what it looks like

Almost every summary of this launch says "1 million tokens" and leaves the reader to assume a context window. The context window did not change. Gemini has been at 1M input tokens since the 3.x line — [Gemini 3.8 Flash](/docs/models/gemini-3-8-flash) has the same 1M window and a 64K output cap.

What moved is the **output** ceiling, from **64K to 1M**. These are separate limits and they fail in separate ways:

| Limit | What it governs | Gemini 3.8 Flash | Gemini 4 Argon |
| --- | --- | --- | --- |
| Input context | How much you can *send* — files, transcripts, repo | 1M | 1M |
| Max output | How much the model can *emit in one response*, including reasoning tokens | 64K | 1M |

The practical consequence is about **where a long task breaks**. With a 64K output cap, a genuinely long-horizon job — refactor this subsystem, draft this filing, triage this codebase — has to be chunked by you, and every chunk boundary is a place where the model loses its own working state. Google's pitch is that Argon can hold a single uninterrupted chain of reasoning and execution across the whole job instead.

Three things to keep in mind before you treat that as free:

- **Reasoning tokens come out of the same budget.** On Gemini, thinking tokens are output tokens. A 1M output allowance is not 1M tokens of deliverable; it is 1M tokens of thinking *plus* deliverable.
- **Output is the expensive side.** At introductory pricing, output costs **5x** input ($10 vs $2). A response that actually used the full million output tokens would cost **$10 on its own**, and $20 once standard pricing lands.
- **Nothing obliges the model to use it.** A raised ceiling changes what is *possible*, not what is *typical*. Argon averages 62K output tokens per Intelligence Index task — around 6% of its ceiling.

## Two benchmark stories, both true

This is the part worth slowing down for, because the same pattern will repeat at every launch for the rest of the year.

**Story one — Google's evaluation report.** Across 18 disclosed benchmarks, Argon leads or ties in 13 (12 outright leads, 1 tie):

| Benchmark | Argon | GPT-6 Astra | Claude Opus 5.5 |
| --- | --- | --- | --- |
| Harvey Legal Agent | **19.6%** | 5.4% | 3.8% |
| GraphWalks | **84.2%** | 71.8% | 66.8% |
| Vals Finance Agent v2 | **65.4%** | 53.5% | 58.6% |
| AutomationBench | **51.3%** | 41.4% | 42.5% |
| LVBench (long video) | **91.7%** | 87.5% | 83.7% |
| DeepSWE v1.1 | **77.9%** | 74.1% | 74.2% |
| CWE-bench v1 | **68%** | 68% (tie) | 67% |
| Gray Swan IPI (attack success — lower is better) | **0.7%** | 8.5% | 1.0% |
| FrontierSWE v2 | 55.0% | **65.5%** | — |
| Terminal-Bench Science 0.1 | 57.6% | **68.1%** | — |
| Terminal-bench 4.0 | 57.4% | — | **66.4%** |
| PostTrainBench | 45.3% | — | **49.3%** |

**Story two — Artificial Analysis' Intelligence Index**, an independent aggregate run the same week:

| Model | Intelligence Index |
| --- | --- |
| Claude Opus 5.5 | **58** (57.6) |
| Claude Sonnet 5.5 | 56 |
| Gemini 4 Argon (High) | 53 (52.6) |
| GPT-6 Astra (max) | 53 |
| Claude Fable 5.1 | 53 |
| GPT-6.1 Sol (max) | 52 |

Argon ranks **#8 of 224 models** on that index — excellent, and five points behind Anthropic's flagship.

Neither source is lying. They diverge for reasons you can name:

1. **Benchmark selection is a choice.** Google picked 18 benchmarks that include three domain-agent evals (legal, finance, automation) where Argon's margins are enormous. An aggregate index weights a different basket. Change the basket, change the winner.
2. **The losses cluster.** Argon's four clear losses — FrontierSWE v2, Terminal-Bench Science, Terminal-bench 4.0, PostTrainBench — are all **interactive, multi-turn, tool-driven agent work**. Its wins cluster in single-shot domain reasoning and long-context retrieval. That is a shape, not noise, and it maps cleanly onto routing decisions.
3. **Absolute numbers matter more than ratios.** Harvey Legal Agent is the launch's most quoted row: 19.6% against 5.4%, a 3.6x lead. It is also a score of **19.6%** — Argon fails roughly four out of five tasks on that benchmark. "Best available" and "good enough to deploy unsupervised" are different claims.
4. **Vendor benchmarks are not production behaviour.** Trending Topics cites Bloomberg reporting that, per Google employees, the model performs worse in practical coding use than its scores suggest. Treat that as a single unverified report — but it is the kind of gap the [is the model nerfed?](/docs/models/is-the-model-nerfed) protocol exists to measure.

<Callout type="tip" items={["When a launch post says 'leads or ties in N of M categories,' the load-bearing question is who chose M. Go find an aggregate index you did not have to be invited into, and compare the two baskets before you re-route anything."]} />

## The economics are the opposite of the headline

Several outlets led with Argon being around 40% cheaper than GPT-6 Astra. The rate card supports that. Per-task cost tells a more interesting story, because Argon is a heavy token spender.

Artificial Analysis measured average output per Intelligence Index task:

- **Gemini 4 Argon: ~62,000 output tokens**
- **GPT-6 Astra: ~27,000 output tokens**

Argon emits roughly **2.3x more tokens to reach the same index score**. Its cheaper bill is a pricing artefact, not an efficiency win. The measured cost per task:

| Model | Cost per Intelligence Index task | Index score |
| --- | --- | --- |
| GPT-6.1 Sol (max) | **$0.74** | 52 |
| Gemini 4 Argon (intro pricing) | $1.99 | 53 |
| GPT-6 Astra (max) | $3.26 | 53 |
| Gemini 4 Argon (standard pricing) | $3.98 | 53 |
| Claude Opus 5.5 (max) | $5.98 | **58** |

Read that table twice. Three separate conclusions fall out of it:

- **Argon's advantage over Astra is scheduled to expire.** At $2/$10 it costs $1.99 per task against Astra's $3.26 — a 39% saving. When pricing doubles to $4/$20, it costs **$3.98**, which is *more* than Astra. The entire cost argument lives inside the introductory window, and Google has not said how long that window is.
- **[GPT-6.1 Sol](/docs/models/gpt-6-1-sol-devday-2026) is the actual value pick on this table.** One index point below Argon at **37% of Argon's intro cost** and 19% of Opus 5.5's. If your work is not in Argon's strong domains, the cheap tier is where the ratio lives — the same lesson as every other month.
- **Opus 5.5 costs 3x Argon's intro price for 5 more points.** Whether that is worth it is entirely workload-dependent, which is the honest answer and also the reason [choosing a model](/docs/models/choosing-a-model) is a framework rather than a leaderboard.

<PromptCard title="Measure tokens-per-task yourself before trusting any per-task cost claim">
{`For the same 20 representative tasks from my own workload, I want to compare two models on cost, not on benchmark score.

For each model, log per task:
  - input tokens, output tokens (split reasoning vs final answer if the API reports it)
  - wall-clock latency
  - a 0-5 quality score I assign blind, without knowing which model produced it

Then compute, per model:
  - mean output tokens per task
  - mean cost per task at CURRENT list price
  - mean cost per task at the post-introductory price, if one is announced
  - cost per quality point

Flag any model whose cost advantage disappears at post-introductory pricing.
Do not quote vendor benchmark scores back to me — I only want my own 20 tasks.`}
</PromptCard>

## The 15% hallucination rate, read correctly

On **AA-Omniscience**, the component of the index that measures whether a model asserts false things, Argon posts a **15% hallucination rate** against **51% for GPT-6 Astra** and **54% for GPT-6.1 Sol**. That is not an incremental improvement; it is a different regime, and it is the most under-reported number in the launch.

The mechanism matters. Artificial Analysis' characterisation is that Argon is far more likely to **admit it does not know** than to produce a confident wrong answer. So the win is in **calibration and abstention**, not in knowing more. Practical consequences:

- **For retrieval, research and compliance work this is the headline feature**, well ahead of any coding number. A model that says "not in the provided documents" is worth more than one that scores two points higher and invents a citation.
- **It will read as less helpful in casual use.** A model tuned to abstain refuses to guess, and users experience refusal-to-guess as hedging. Expect "it keeps saying it doesn't know" complaints from exactly the same capability that makes it trustworthy.
- **It does not transfer to your prompts automatically.** Abstention is a trained disposition interacting with your instructions. Tell a well-calibrated model "always give a definitive answer" and you have spent the advantage.

## You probably cannot call it

This is where most readers' interest ends in practice. Argon is not a public endpoint. It is gated behind the **Fairwind Program**, the same mechanism Google introduced for [Gemini 3.8 Flash Cyber](/docs/models/gemini-3-8-flash) — but this time it gates the *flagship*, not a cyber-specific SKU.

Fairwind prioritises governments and national cyber authorities, critical-infrastructure operators (healthcare, telecoms, energy, finance) and core technology platforms, and vets applicants for "a proven track record of ethical operations and research." Accepted organisations must agree to:

<Steps items={[
  {title: "User-level authentication with phishing-resistant MFA", body: "Not an org-level API key. Each human using Argon must be individually authenticated behind phishing-resistant MFA, plus applicable access controls. That rules out the usual pattern of one service credential shared by a team or embedded in a deployment."},
  {title: "Restrict access to specific internal teams", body: "Only internal cybersecurity, incident response or penetration testing teams may be granted access. Not the platform team, not the product org, not a general-purpose internal assistant."},
  {title: "Track employee access and use", body: "The org must maintain records of who accessed Argon and what for. Plan for an audit trail as a deliverable, not an afterthought."},
  {title: "No sharing, redistribution or resale", body: "You cannot wrap Argon in a product and sell access, or pass it to a subsidiary or client. This is why no gateway or proxy legitimately offers it — see our note on gray-market AI proxies."},
  {title: "Stay inside the dual-use boundary", body: "Authorized threat simulation, reverse engineering and malware analysis for defensive and academic research only. Malware creation and offensive use are prohibited."},
  {title: "Then wait for the general rollout", body: "Google says paid API customers and Google AI Ultra subscribers come first after Fairwind, then developers, enterprises and consumers 'as soon as possible.' No date has been given."}
]} />

For trusted defenders, Fairwind can pair Argon with **CodeMender**, Google's code-security agent that automates vulnerability fixes, and grants a build of Argon **without the cyber guardrails** that the eventual public model will carry. The cyber case is strong on its own numbers: real-world vulnerability discovery at **85.8%** (against 71.0% for Gemini 3.8 Flash Cyber), the Wiz penetration-test benchmark at **70.9%** (from 58.2%), **CWE-bench v1 at 68%**, and the best measured prompt-injection resistance of any frontier model — **0.7% attack success at k=15** on Gray Swan's indirect prompt-injection suite, against 1.0% for Claude Opus 5.5 and Fable, and 8.5% for GPT-6 Astra.

That last number deserves its own sentence. An 8.5% success rate means roughly one in twelve indirect injection attempts lands; 0.7% means about one in 143. If you build agents that read untrusted web content, that is a twelve-fold difference in exposure — and it is measured at k=15, meaning fifteen attempts per target, not one. Worth reading alongside [prompt injection](/docs/security/prompt-injection) and [coding agents under attack](/docs/security/coding-agents-under-attack).

<Callout type="warning" items={["Because Fairwind forbids sharing, redistribution and resale, any gateway, proxy or 'unlocked Argon' reseller claiming to offer it is either misrepresenting a different model or violating the program terms. Treat an Argon endpoint you did not get from Google as untrustworthy by default."]} />

## What Google says it did with it internally

The launch post's internal case studies are more informative than its benchmark table, because they describe long-horizon work with verifiable outcomes:

- **Quantum algorithm optimisation** — beat the published baseline for spacetime resource cost by **40%**.
- **Fleet memory profiling** — found optimisations freeing **over 300 TiB**, with an estimated **500 TiB to 1 PiB** total once applied.
- **C/C++ to Rust migration** — including **800K+ lines** of the Fuchsia Zircon kernel.
- **libgav1 video decoder** — replaced **32K lines of hand-written SIMD**, producing code **2.7x faster than the Rust port** while emitting bit-identical output.

The libgav1 result is the most instructive one on the list. "Bit-identical output" is the detail that makes it credible: there was a mechanical oracle for correctness, so the model's work could be verified rather than reviewed. That is the shape of task where a 1M output budget genuinely pays — large, mechanical, and checkable by a machine. It is also the shape of task most teams do not have, which is worth being honest about before extrapolating from these numbers to your own backlog.

## Should you change your routing?

Short answer for most readers: no, because you cannot call it. When it opens up, here is the honest split based on where the benchmarks cluster.

| Work | Where it should go | Why |
| --- | --- | --- |
| Interactive coding agents, terminal work, computer use | **Claude** (Opus 5.5 / Sonnet 5.5) | Argon's four clear losses are all in this family — Terminal-bench 4.0 57.4 vs 66.4, FrontierSWE v2 55.0 vs Astra's 65.5 |
| Legal and financial document reasoning | **Argon**, with review | Harvey 19.6% vs 3.8–5.4%, Vals Finance 65.4% — but 19.6% absolute means supervision, not automation |
| Long-video and long-context retrieval | **Argon** | LVBench 91.7%, GraphWalks 84.2% |
| Research where a wrong citation is worse than no answer | **Argon** | 15% hallucination rate against 51–54% |
| Defensive security, autonomous patching | **Argon via Fairwind**, if you qualify | 85.8% vuln discovery, CWE-bench 68%, lowest injection susceptibility |
| High-volume everyday work | **GPT-6.1 Sol or a Flash/Sonnet tier** | $0.74 per task for one index point less than Argon |
| Anything you are budgeting past the intro window | **Re-price it first** | $2/$10 becomes $4/$20; cost per task goes $1.99 to $3.98 |

<Quiz questions={[
  {
    q: "Gemini 4 Argon's headline '1 million tokens' refers to which limit?",
    options: [
      "The input context window, which doubled from 500K",
      "The maximum output tokens in a single response, up from 64K — the context window stayed at 1M",
      "The combined input plus output budget per request",
      "The daily token quota for Fairwind participants"
    ],
    answer: 1,
    explain: "Google's post is specific: '1M tokens, up from the previous 64K tokens' describes the OUTPUT limit. The 1M input context window is unchanged from the Gemini 3.x line. Because reasoning tokens are billed as output on Gemini, that 1M allowance covers thinking plus deliverable, and at $10/1M output a response using the whole budget costs $10 by itself."
  },
  {
    q: "Google says Argon 'leads or ties in more categories' than GPT-6 Astra or Claude Opus 5.5, yet Artificial Analysis scores it 53 against Opus 5.5's 58. What is the best explanation?",
    options: [
      "One of the two sources published incorrect data",
      "Artificial Analysis tested a quantised or throttled version of the model",
      "They measure different benchmark baskets — Google chose 18 benchmarks including domain-agent evals where Argon's margins are largest, while the index weights a different mix",
      "The index was run before Argon's final weights shipped"
    ],
    answer: 2,
    explain: "Both are accurate about what they measured. Google's set includes legal, finance and automation agent benchmarks where Argon wins by huge margins; the aggregate index weights a different basket. Argon's four clear losses all cluster in interactive, multi-turn agent work. Whenever a launch post says 'leads or ties in N of M,' ask who chose M."
  },
  {
    q: "Argon costs $1.99 per Intelligence Index task against GPT-6 Astra's $3.26. Why is it wrong to call Argon the more efficient model?",
    options: [
      "Because Astra is faster, so it costs less in engineering time",
      "Because Argon emits ~62K output tokens per task against Astra's ~27K — the saving comes from the rate card, and it reverses to $3.98 once introductory pricing doubles",
      "Because the index does not include input token costs",
      "Because efficiency can only be measured on coding benchmarks"
    ],
    answer: 1,
    explain: "Argon spends roughly 2.3x the tokens to reach the same index score. Its cheaper bill is entirely a pricing artefact. Google has stated pricing rises from $2/$10 to $4/$20 after the introductory period, which takes cost per task from $1.99 to $3.98 — above Astra's $3.26. Any budget built on the intro number has an undated expiry."
  },
  {
    q: "Argon's 15% hallucination rate on AA-Omniscience, against 51% for GPT-6 Astra, is primarily the result of what?",
    options: [
      "A substantially larger training corpus with more factual coverage",
      "Mandatory web grounding on every request",
      "Better calibration and a willingness to abstain — it admits it does not know rather than guessing confidently",
      "A post-hoc fact-checking pass that filters the output"
    ],
    answer: 2,
    explain: "Artificial Analysis characterises Argon as far more likely to admit it does not know. The win is abstention and calibration, not more knowledge. Two consequences: it is the single best reason to route research and compliance work to it, and it will feel like hedging to casual users. It also does not survive a prompt instructing the model to always give a definitive answer."
  },
  {
    q: "Your company wants Argon access through the Fairwind Program for its internal developer platform. What is the blocking problem?",
    options: [
      "Fairwind requires a minimum annual spend commitment",
      "Access may only be granted to internal cybersecurity, incident response or penetration testing teams, and requires per-user phishing-resistant MFA rather than a shared service credential",
      "Fairwind is limited to organisations headquartered in the United States",
      "A developer platform would exceed the 1M output token limit"
    ],
    answer: 1,
    explain: "Fairwind restricts access to internal cybersecurity, IR or pentest teams, mandates user-level authentication with phishing-resistant MFA, requires tracking employee access and use, and forbids sharing, redistribution or resale. A general-purpose internal developer platform fits none of those conditions. Paid API customers and Google AI Ultra subscribers are the next tier after Fairwind, with no announced date."
  }
]} />

<Flashcards cards={[
  { front: "Gemini 4 Argon — the two 1M numbers", back: "Input context 1M (unchanged from Gemini 3.x). Max output 1M, up from 64K — this is the one that moved. Reasoning tokens count as output on Gemini, so the budget covers thinking plus deliverable." },
  { front: "Argon pricing", back: "Introductory $2 in / $10 out per 1M tokens, cached input at 95% off ($0.10). Standard $4 / $20 with cached at $0.20. Duration of the intro window not announced. Output is 5x input — budget the output side." },
  { front: "Artificial Analysis Intelligence Index", back: "Opus 5.5 58 (57.6) · Sonnet 5.5 56 · Argon 53 (52.6) · GPT-6 Astra 53 · Fable 5.1 53 · GPT-6.1 Sol 52. Argon ranks #8 of 224 — strong, and 5 points behind Anthropic's flagship." },
  { front: "Argon tokens and cost per task", back: "~62K output tokens per index task vs GPT-6 Astra's ~27K (2.3x). Cost per task: Sol $0.74 · Argon intro $1.99 · Astra $3.26 · Argon standard $3.98 · Opus 5.5 $5.98. The cost advantage is the rate card, and it expires." },
  { front: "Where Argon loses", back: "FrontierSWE v2 55.0 (Astra 65.5) · Terminal-Bench Science 0.1 57.6 (Astra 68.1) · Terminal-bench 4.0 57.4 (Opus 5.5 66.4) · PostTrainBench 45.3 (Opus 5.5 49.3). All interactive, multi-turn, tool-driven agent work — keep that on Claude." },
  { front: "Where Argon wins", back: "Harvey Legal Agent 19.6% (vs 5.4% / 3.8%) · GraphWalks 84.2% · Vals Finance Agent v2 65.4% · LVBench 91.7% · AutomationBench 51.3% · DeepSWE v1.1 77.9%. Note Harvey's absolute score: it still fails ~4 of 5 tasks." },
  { front: "AA-Omniscience hallucination rate", back: "Argon 15% vs GPT-6 Astra 51% and GPT-6.1 Sol 54% — lowest measured. Mechanism is abstention and calibration, not more knowledge. Best reason to route research and compliance work to it; will read as hedging in casual use." },
  { front: "Gray Swan IPI (indirect prompt injection)", back: "Attack success at k=15: Argon 0.7% · Claude Opus 5.5 and Fable 1.0% · GPT-6 Astra 8.5%. Lower is better. ~1 in 143 attempts lands against ~1 in 12 for Astra — a 12x exposure difference for agents reading untrusted content." },
  { front: "Fairwind Program terms", back: "Per-user auth with phishing-resistant MFA; access only for internal cybersecurity / IR / pentest teams; must track employee access; no sharing, redistribution or resale; defensive and academic dual-use only. Priority to governments, critical infrastructure, core tech platforms." },
  { front: "Argon cyber numbers", back: "Real-world vulnerability discovery 85.8% (Gemini 3.8 Flash Cyber: 71.0%) · Wiz pentest benchmark 70.9% (from 58.2%) · CWE-bench v1 68%. Fairwind can pair it with CodeMender and grants a build without cyber guardrails." },
  { front: "Argon API model ID", back: "None published as of 2026-10-01. Google's developer docs do not list an Argon identifier yet. Anyone quoting you a model string is guessing — do not hard-code one." },
  { front: "The benchmark-literacy rule", back: "When a launch post says 'leads or ties in N of M categories,' the load-bearing question is who chose M. Find an aggregate index you did not have to be invited into, compare the baskets, and check absolute scores — not just ratios." }
]} />

<Callout type="takeaways" items={[
  "The 1M is the OUTPUT limit (up from 64K), not the context window, which stayed at 1M. Reasoning tokens spend that budget, and output costs 5x input.",
  "Google's '13 of 18 categories' and Artificial Analysis' 53-vs-58 are both true about different baskets. Argon's losses cluster in interactive multi-turn agent work; its wins cluster in single-shot domain reasoning and long-context retrieval.",
  "Argon burns ~62K output tokens per task against Astra's ~27K. The cheaper bill is the rate card, not efficiency — and at standard pricing cost per task goes $1.99 to $3.98, above Astra's $3.26.",
  "The 15% hallucination rate against 51–54% is the most under-reported number here, and it comes from abstention. It is the strongest argument for routing research and compliance work to Argon, and the first thing a 'always answer definitively' instruction destroys.",
  "You almost certainly cannot call it: Fairwind gates it to internal cyber/IR/pentest teams with per-user phishing-resistant MFA and no redistribution. No API model ID has been published. Any third-party 'Argon' endpoint is suspect."
]} />

## Sources & further reading

- [Google — Gemini 4 Argon: our next era of frontier intelligence (official launch post, September 30, 2026)](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/) — the 1M output figure, pricing, benchmark claims, internal use cases
- [Google DeepMind — Fairwind Program](https://deepmind.google/fairwind-program/) — eligibility, the access terms participants must accept, CodeMender pairing, application form
- [Google DeepMind — Gemini 4 Argon with cybersecurity defense capabilities](https://deepmind.google/models/gemini/cyber/) — vulnerability discovery, Wiz pentest benchmark, CWE-bench, Gray Swan IPI
- [Google DeepMind — Proactive cyber defense for governments and enterprises](https://deepmind.google/blog/proactive-cyber-defense-for-governments-and-enterprises/) — the rationale for gating a flagship behind a defender program
- [VentureBeat — Google unveils Gemini 4 Argon, retaking benchmark lead over OpenAI and Anthropic, but in limited release](https://venturebeat.com/technology/google-unveils-gemini-4-argon-retaking-benchmark-lead-over-openai-and-anthropic-but-in-limited-release) — the full 18-benchmark table and the post-introductory pricing
- [The Decoder — Google Gemini 4 Argon closes the gap with OpenAI and Anthropic but doesn't take a clear lead](https://the-decoder.com/google-gemini-4-argon-closes-the-gap-with-openai-and-anthropic-but-doesnt-take-a-clear-lead/) — Intelligence Index scores, 62K-vs-27K tokens per task, hallucination rates, cost per task
- [Trending Topics — Google Gemini 4 matches GPT-6 Astra but trails Anthropic's Opus 5.5](https://www.trendingtopics.eu/gemini-4-artificial-analysis-en/) — the unrounded 52.6 / 57.6 index pair, standard-pricing cost per task, and the Bloomberg report on internal concerns
- [Artificial Analysis — Gemini 4 Argon (high)](https://artificialanalysis.ai/models/gemini-4-argon) — the independent index entry, #8 of 224, 1M context, $2/$10
- [Hacker News — Gemini 4 Argon discussion](https://news.ycombinator.com/item?id=46096847) — 1,600+ points of practitioner reaction on launch day

## Next

- [Claude Opus 5.5: the field guide](/docs/models/opus-5-5-field-guide) — the model Argon is five index points behind, and the one keeping interactive agent work
- [GPT-6 Astra: the field guide for Claude users](/docs/models/openai-astra-preview) — the model Argon ties at 53, at 2.6x the output price
- [Is the model nerfed? How to actually tell](/docs/models/is-the-model-nerfed) — the protocol for checking whether launch-day benchmarks survive contact with your own workload
