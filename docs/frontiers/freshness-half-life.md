# The Freshness Half-Life

> Source: https://derob98.github.io/ailmanac/docs/frontiers/freshness-half-life · AILmanac (CC BY 4.0) · last verified 2026-08-21

Every AI fact decays at a different rate. A lens for deciding what to memorize, what to re-check, and what to never trust your memory on.

<LevelBadge level="all" />

<Callout type="objectives" items={[
  "Explain why AI facts rot at different speeds and what a 'freshness half-life' is",
  "Pick the right move for any fact: cache it, re-check it, or link instead of memorizing",
  "Sort facts into the four tiers (volatile, fast, slow, durable) and spot 'tier confusion'",
  "Steal the system AILmanac runs on for your own notes and docs"
]} />

# The Freshness Half-Life

Here's a lens AILmanac is built around, and the single most useful idea we can hand you about working with AI:

> **Not all facts about AI rot at the same speed. So you shouldn't treat them the same way.**

The price of a model, the name of the "best" model, how transformers work — these are all "facts," but one of them changes weekly, one changes monthly, and one hasn't really changed in years. If you store all three in your head with equal confidence, you'll be confidently wrong about two of them within a month.

A model we find useful: give every fact a **freshness half-life** — a rough sense of how long until it's 50% likely to be stale — and then decide how to handle it *based on that half-life*, not based on how important it feels.

## The core move: match the handling to the half-life

There are only three things you can do with any fact:

- **Cache it** — keep it in your head and act on it without re-checking.
- **Re-check it** — assume it may have drifted; verify against a source before you rely on it.
- **Link, don't memorize** — never store the value at all; store a pointer to where the live value lives.

The mistake almost everyone makes is caching things that should be linked. They memorize a price, repeat it in a meeting six months later, and are wrong. The freshness half-life tells you which move to make.

## The tiers

A model we find useful is to sort AI facts into four decay tiers. The boundaries are fuzzy on purpose — the point is the *gradient*, not exact cutoffs.

| Tier | Half-life | Examples | What to do |
| --- | --- | --- | --- |
| **Volatile** | Hours–days | Exact prices, rate limits, queue/capacity status, live UI labels and button names, "is the API up right now" | **Link, don't memorize.** Never quote from memory. Always pull the live value from the official source at the moment you need it. |
| **Fast** | Weeks | Which model is "best" or "default" for a task, recommended settings, which features are in preview | **Re-check before relying.** Fine to hold a working assumption; verify before you bet anything on it. |
| **Slow** | Months | Which features exist at all, tool and product names, broad capability tiers ("can it see images?") | **Cache, but stamp it.** Keep it in your head, but attach a mental "as of roughly when" and re-verify when the stakes are high. |
| **Durable** | Years | How transformers predict tokens, why context windows matter, prompting principles, the [Trust Ladder](/docs/frontiers/the-trust-ladder), this very framework | **Cache freely.** These are the foundations worth actually learning. Investing here compounds. |

<Flashcards cards={[
  {front: "Volatile (hours to days)", back: "Exact prices, rate limits, capacity status, live UI labels. Link, don't memorize: pull the live value from the official source when you need it."},
  {front: "Fast (weeks)", back: "Which model is best or default for a task, recommended settings, which features are in preview. Re-check before relying on it."},
  {front: "Slow (months)", back: "Which features exist, tool and product names, broad capability tiers. Cache it, but stamp it with a rough 'as of' date."},
  {front: "Durable (years)", back: "How transformers predict tokens, why context windows matter, prompting principles. Cache freely: learning these compounds."},
  {front: "Tier confusion", back: "Treating a volatile fact as if it were durable, such as quoting a per-token price from memory. Fix: handle it a tier lower and link the source."}
]} />

### How to read the tiers

The trap is **tier confusion** — treating a volatile fact as if it were durable. "Claude costs $X per million tokens" *feels* like a solid fact, so people cache it. But its half-life is days, not years. The fix isn't to memorize harder; it's to **move it down a tier** in how you handle it: link to the source instead of quoting a number.

The opposite mistake is rarer but real: re-Googling durable things ("how does an LLM work?") every time instead of just learning them once. If a fact's half-life is measured in years, stop re-checking it and internalize it.

A quick test when you catch yourself stating an AI fact: **"What's the half-life of what I just said?"** If the honest answer is "days," you should be pointing at a source, not your memory.

## Why this matters more for AI than almost anything else

Most fields have a comfortable mix of durable and volatile facts. AI is unusual: a large share of the "facts" people repeat are in the **Volatile** and **Fast** tiers — model names, prices, limits, which thing is best this week. The volatile-to-durable ratio is high. That's exactly why so much AI advice ages badly, and why a freshness-first habit pays off more here than in slower-moving fields.

It also explains a counterintuitive rule: **the more confident a tip sounds about a specific number, the more suspicious you should be of it.** Specificity and freshness are often in tension. "Use the cheapest capable model" is durable advice. "Use model X at $Y" is a screenshot of a moment.

## How AILmanac itself runs on this idea

This isn't just theory we're handing you — it's the operating system of the whole site.

- **Volatile facts are never hardcoded into prose.** Prices, limits, and current model names live in one place — `data/models.json`, our single source of truth — and on the [Models & Pricing](/docs/whats-new/models-and-pricing) page, which we keep verified. Everywhere else, we link to those rather than repeat a number that would rot.
- **Every volatile page carries a `<VerifyNote>` stamp** recording when a human last checked it against the official source, like this:

<VerifyNote lastVerified="2026-08-21" source="https://platform.claude.com/docs" />

- **The [Freshness Dashboard](/docs/whats-new/freshness) scores every page** against its last-verified date and your current clock, so the site can't quietly go stale without showing it. That dashboard is the Freshness Half-Life made literal: it surfaces which pages have likely decayed past their half-life and need a human to re-verify.
- **When in doubt, we point at [the official docs](https://platform.claude.com/docs)** instead of copying a value. A link to a maintained source has a much longer half-life than a number pasted into a paragraph.

If you build your own notes, prompts, or internal docs on top of Claude, steal this directly: keep your volatile facts in one stamped, linkable place, and write everything else to outlast them.

<Quiz title="Check yourself" questions={[
  {q: "A colleague quotes a Claude per-token price from memory in a meeting. Which mistake is this?", options: ["Re-checking a durable fact too often", "Tier confusion: caching a volatile fact that should be linked to its live source", "None: prices are slow-tier facts"], answer: 1, explain: "Exact prices are in the Volatile tier (hours to days). The fix is to link the official source instead of quoting a number."},
  {q: "Which tier does 'why context windows matter' belong to, and what should you do with it?", options: ["Volatile: never memorize it", "Fast: re-check it weekly", "Durable: cache it freely, it's worth actually learning"], answer: 2, explain: "Foundational ideas like how transformers predict tokens and why context windows matter have a half-life of years."},
  {q: "According to this page, how should you read a tip that is very confident about a specific number?", options: ["As more trustworthy, because it's precise", "With more suspicion: specificity and freshness are often in tension", "As durable advice"], answer: 1, explain: "'Use the cheapest capable model' is durable. 'Use model X at $Y' is a screenshot of a moment."}
]} />

<Callout type="takeaways" items={[
  "Give every AI fact a freshness half-life and handle it by that, not by how important it feels.",
  "Three moves: cache durable facts, re-check fast ones, and link (never memorize) volatile ones.",
  "Ask 'what's the half-life of what I just said?' If it's days, point at a source.",
  "Keep volatile facts in one stamped, linkable place, and write everything else to outlast them."
]} />

## Related

- [Freshness Dashboard](/docs/whats-new/freshness)
- [Models & Pricing](/docs/whats-new/models-and-pricing)
- [The Trust Ladder](/docs/frontiers/the-trust-ladder)


## Next

- [The Trust Ladder](/docs/frontiers/the-trust-ladder)
