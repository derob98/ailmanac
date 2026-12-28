# Deprecation & Migration Watch

> Source: https://derob98.github.io/ailmanac/docs/whats-new/deprecations · AILmanac (CC BY 4.0) · last verified 2026-11-30

Retired models, renamed flags, and breaking changes with migration notes.

<LevelBadge level="intermediate" />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/about-claude/model-deprecations">
Deprecation schedules and migration details come from Anthropic and change — always confirm dates and replacements in the official docs before migrating.
</VerifyNote>

Models get retired, parameters get renamed, behaviors shift. This page tracks **breaking changes** so upgrades don't surprise you. If you build on the API, skim it periodically.

## Why this matters

A pinned model ID will eventually be **deprecated** and then **removed**. Code that hard-codes it breaks. A little hygiene prevents 2am surprises.

## Survival rules

- **Read model IDs from config**, never scatter literals across the codebase — then migrating is a one-line change.
- **Watch announcements** for deprecation dates and recommended replacements.
- **Re-run your [evals](/docs/foundations/evals)** when you switch models — behavior can shift even on a "newer, better" model.
- **Test before the deadline**, not after removal.

## Common kinds of change

| Change | Example | What to do |
|---|---|---|
| Model retired | An older model ID stops working | Move to the recommended successor; re-eval |
| Parameter superseded | A reasoning/budget knob replaced by `effort` | Update calls; see [Thinking & Effort](/docs/api/thinking-and-effort) |
| Default shift | A new default model/behavior | Pin intentionally; verify your prompts still work |
| Endpoint/SDK update | New SDK major version | Read the migration guide; bump deliberately |

## Current watch

The authoritative schedule lives on the [official model deprecations page](https://platform.claude.com/docs/en/about-claude/model-deprecations) — confirm dates there before you migrate. Anthropic gives at least 60 days' notice before retiring a publicly released model.

### Deprecated models

Two publicly released Claude models have retirement dates on the calendar (checked November 30, 2026):

| Model ID | Deprecated | Retires | Anthropic's recommended replacement |
|---|---|---|---|
| `claude-sonnet-4-5-20250929` | September 30, 2026 | **November 30, 2026** | `claude-sonnet-5-5` |
| `claude-opus-4-5-20251101` | November 23, 2026 | **January 22, 2027** | `claude-opus-5-5` |

Two details that are easy to miss:

- **The short names go too.** Anthropic's notices say each retirement includes the same model's ID without a date, so `claude-sonnet-4-5` and `claude-opus-4-5` are not a way around it.
- **Sonnet 4.5's date is November 30, 2026 itself.** When this page was checked that day, the status table still read *Deprecated*. Treat any remaining pin as broken rather than waiting for the label to change. These dates cover the platforms Anthropic operates; [partner-operated platforms set their own](https://platform.claude.com/docs/en/about-claude/model-deprecations#overview).

Neither move is a pure ID swap: the replacements reject several things the 4.5 models accepted. Follow the official guides for [Opus 4.5 → Opus 5.5](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide#migrating-from-claude-opus-45) and [Sonnet 4.5 → Sonnet 5.5](https://platform.claude.com/docs/en/models/sonnet-5-5/migration-guide#migrating-from-sonnet-45).

Also deprecated: the invitation-only `claude-mythos-preview` (deprecated June 9, 2026, retirement date to be announced) — move to the current verification-gated model, which since November 9, 2026 is `claude-mythos-5-2`. (`claude-mythos-5` and `claude-mythos-5-1` are both still Active, but each has its own migration guide pointing further up the chain, so migrating twice is wasted work.)

### Newly superseded: Fable 5.1 and Mythos 5.1

**On November 9, 2026, `claude-fable-5-2` and `claude-mythos-5-2` shipped**, and the two official pages now describe their predecessors differently. The [models overview](https://platform.claude.com/docs/en/models/overview) lists `claude-fable-5-1` under **"Legacy models (still available)"**; the [status table](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status) still lists it **Active**, with no deprecation announced and a retirement floor no sooner than September 1, 2027. Both readings are consistent with Anthropic's own vocabulary — *Legacy* means "no longer receiving updates and might be deprecated in the future," one rung before *Deprecated* — but the pages do not say the same thing, so cite the status table when a date matters.

Unusually, there is no cost argument for waiting: **Fable 5.2 is cheaper than Fable 5.1** ($8/$40 against $10/$50), the first Claude flagship point release where that is true. It is also not a pure ID swap — the thinking-block prefix check that only errored on accounts created on or after August 31, 2026 under Fable 5.1 now returns a **400 on every account**, so a harness that edits conversation history can be running clean today and fail immediately after the swap. See [Claude Fable 5.2: The Migration Field Guide](/docs/models/fable-5-2-field-guide) for all four breaking changes and the migration order.

`claude-haiku-4-5-20251001` is the next ID to watch, and it is the only model still listed **Active** **past** its earliest-possible retirement date: that floor was **October 15, 2026**, and it has passed. Haiku 4.5 is also listed among the **legacy models** on the models overview, with a direct successor in `claude-haiku-5-5` (released October 7, 2026). As of November 30, 2026 the official status table still lists it as **Active** with no deprecation announced, so the two readings are not in conflict: "legacy" in Anthropic's own lifecycle vocabulary means *no longer receiving updates and may be deprecated in the future*, which is one rung before "deprecated." A "not sooner than" date landing is a signal to plan, not an outage — Anthropic commits to at least 60 days' notice, and that clock starts when the notice goes out, not when the floor date passes. The two 4.5 models are the worked examples: Sonnet 4.5's floor was September 29, 2026, its notice went out on September 30, and retirement followed two months later; Opus 4.5's notice went out on November 23, one day *before* its November 24 floor, with retirement 60 days after the notice. If you pin this ID, the migration is now worth scheduling rather than watching — and it is not a pure ID swap: see [Claude Haiku 5.5: The 100K Price Cliff](/docs/models/haiku-5-5-the-100k-price-cliff) for the five changes that return 400 and the six that return 200. Confirm against the [official model status table](https://platform.claude.com/docs/en/about-claude/model-deprecations#model-status) before you migrate.

### Recently retired

- `claude-opus-4-1-20250805` (Opus 4.1) was **retired August 5, 2026** — move to `claude-opus-4-8` (or straight to `claude-opus-5`).
- `claude-opus-4-20250514` (Opus 4) and `claude-sonnet-4-20250514` (Sonnet 4) were **retired June 15, 2026** — Anthropic's listed replacements are now `claude-opus-4-8` and `claude-sonnet-5-5` respectively. The replacement column on the official page is kept current as new models ship, so re-read it rather than trusting a replacement you noted down months ago.

Calls to any retired ID now return an API error. If your code still pins one of these, that's the first thing to fix.

### Parameter deprecations

The sampling knobs `temperature`, `top_p`, and `top_k` are on their way out, and **there are now two different rules depending on which API version you send.**

- **Under `anthropic-version: 2023-06-01`** (what every SDK major released before 21 October 2026 sends): on **Claude 4.7-generation models and later** — Opus 4.7, Opus 4.8, Opus 5, Opus 5.5, Sonnet 5, Sonnet 5.5, Haiku 5.5, Fable 5, Fable 5.1, Fable 5.2, Mythos 5, Mythos 5.1, Mythos 5.2 — **and on Claude Mythos Preview**, setting any of them to a **non-default** value returns a **400 error**. Default values are accepted, and older models still accept non-default values. Mind the version numbers rather than the names: **Haiku 5.5 rejects** non-default sampling values, while the older **Haiku 4.5 still accepts** them, as do Opus 4.6 and Sonnet 4.6.
- **Under `anthropic-version: 2026-10-21`**: the three parameters are **removed**. Sending one returns a **400 on every model, even at the parameter's default value**. The newest SDK majors and the `ant` CLI have dropped them from their request types and flags.

Either way, the fix is the same: omit all three and steer behavior with [prompting](/docs/prompting/prompting-claude) and [Thinking & Effort](/docs/api/thinking-and-effort) instead. The one case with no replacement is a *deliberately lowered* temperature on an older model that still honors it — Anthropic's documented options there are to stop sending the parameter or to keep that request on `2023-06-01`. Full breakdown of which version you're on and what else changes with it: [API Version 2026-10-21](/docs/api/api-version-2026-10-21).

Always confirm your model IDs against the [Current Models & Pricing](/docs/whats-new/models-and-pricing) table; if you're on an older ID, plan a migration.

## Next

- [Errors, Rate Limits & Reliability](/docs/api/errors-and-rate-limits)
- [Current Models & Pricing](/docs/whats-new/models-and-pricing)
- [Evaluating AI Quality (Evals)](/docs/foundations/evals)
