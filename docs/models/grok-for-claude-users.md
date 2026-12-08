# Grok for Claude Users

> Source: https://derob98.github.io/ailmanac/docs/models/grok-for-claude-users · AILmanac (CC BY 4.0) · last verified 2026-12-06

Fluent in Claude, need xAI's Grok? The differences that matter — real-time X/web search, an OpenAI-compatible API, and the Grok Build coding agent — plus everything that transfers.

<LevelBadge level="beginner" />

You already think in Claude. Then a teammate swears by **Grok** for questions about what's happening *right now*, a project needs an assistant wired straight into X/Twitter, or someone hands you an OpenAI-shaped codebase and asks you to point it at xAI instead. Good news: almost everything you know transfers — and in one respect (the API) the switch is nearly free. This page maps your Claude mental model onto **xAI's Grok**, flags the handful of things that genuinely work differently, and tells you when Grok tends to be the better reach.

<Callout type="objectives" items={[
  "Translate Claude concepts to their Grok equivalents (the Grok app, the xAI API + console, model variants, Grok Build)",
  "Know which of your Claude prompting habits carry over unchanged (nearly all of them)",
  "Understand Grok's two genuine differentiators: native real-time X/web search and an OpenAI-compatible API",
  "Know when Grok tends to shine — live/current-events work and drop-in OpenAI migrations",
]} />

<VerifyNote lastVerified="2026-12-06" source="https://docs.grok.com/developers/models">
Exact model names, version numbers, context-window sizes, plan tiers, and prices **change constantly** at xAI (Grok has shipped several point releases in 2026 alone). This page teaches the durable mental model and concept-mapping; for any specific name, limit, or price, check xAI's own current docs (linked in Sources) rather than trusting a number here.
</VerifyNote>

## The 60-second concept map

If you only read one section, read this. Here's how the things you know in Claude line up with Grok's world:

| In Claude you call it… | In Grok's world it's… | Same idea? |
| --- | --- | --- |
| Claude.ai (the chat app) | The **Grok app** (grok.com, the X apps, mobile) | Yes — the consumer/assistant surface |
| Model selector (Opus / Sonnet / Haiku) | Grok's model list (a flagship like **Grok 4.7**, earlier 4.x releases, **reasoning** and **non-reasoning** variants, plus dedicated image, video, and voice models) | Yes — same idea, different names |
| Claude Code (agentic coding in the terminal) | **Grok Build** (xAI's coding-agent CLI) | Close — see below |
| The Console / API + the workbench | The **xAI API** (`https://api.x.ai/v1`) + the xAI console | Yes — dev surface to prototype and get a key |
| Tool use / function calling (API) | **Function calling** (OpenAI-compatible shape) | Yes — same loop, and here even the JSON is familiar |
| Web search / citations | **Native real-time X + web search** baked into the model | Close — but noticeably more "live" |

The takeaway: there's almost no *new concept* to learn. It's mostly **renaming and relocating** things you already understand — plus two areas where Grok genuinely leans further than Claude does: **real-time access to X/web data** and a **drop-in OpenAI-compatible API**.

## The API is a drop-in — this is the big one for builders

Here's the difference that changes the most for developers: **the xAI API follows OpenAI's API specification.** The base URL is `https://api.x.ai/v1`, so if you already have code talking to an OpenAI-compatible client, migrating is often just *change the base URL and swap the key.* <VerifyNote lastVerified="2026-12-06" source="https://docs.grok.com/developers/quickstart">xAI documents its API as OpenAI-compatible with base URL `https://api.x.ai/v1`; the exact compatible surface (which parameters and endpoints map cleanly) evolves — verify against xAI's current quickstart.</VerifyNote>

For a Claude user this is worth internalizing, because Claude's Messages API has its *own* shape (its own request/response format, its own `tool_use`/`tool_result` blocks). Coming from Claude, adjust your reflex like this:

<Steps items={[
  {title: "Point at the OpenAI SDK, not the Anthropic one", body: "Grok is reached through OpenAI-style clients. You don't translate to a third dialect — you reuse the OpenAI request shape you (or a library) already know."},
  {title: "Change the base URL + key", body: "Set the base URL to https://api.x.ai/v1 and use an xAI key. Much of your existing OpenAI-compatible plumbing keeps working."},
  {title: "Reuse tool-calling JSON almost verbatim", body: "Because the format is OpenAI-compatible, function-calling definitions transfer far more directly than they do between Claude and OpenAI — a genuine convenience, not a trap."},
  {title: "Still confirm the model ID", body: "The one thing you must set correctly is the model name (e.g. a current grok-4.x id). Model IDs are the fastest-moving detail — check the live models page."},
]} />

<PromptCard title="Drop-in migration (Python, OpenAI SDK)">
{`from openai import OpenAI

client = OpenAI(
    api_key="YOUR_XAI_KEY",          # an xAI key, not an OpenAI key
    base_url="https://api.x.ai/v1",  # the only structural change
)

resp = client.chat.completions.create(
    model="grok-4.7",                # confirm the current id in xAI docs
    messages=[{"role": "user", "content": "Summarize today's top AI headline."}],
)
print(resp.choices[0].message.content)`}
</PromptCard>

<Callout type="warning" items={[
  "Drop-in ≠ identical behavior. The wire format is OpenAI-compatible, but the model is Grok — its personality, refusal boundaries, and real-time knowledge differ. Re-run your evals; don't assume a prompt tuned for Claude (or GPT) performs the same.",
  "Never paste a live API key into a prompt, a repo, or a chat. Use environment variables and secrets management, exactly as you would for an Anthropic key.",
]} />

## Real-time X + web search is the real headline

This is where Grok diverges most from your Claude habits. Grok is built by xAI with **native, real-time access to information from X (Twitter) and the web**, and xAI positions live search as a first-class part of how the model answers. <VerifyNote lastVerified="2026-12-06" source="https://docs.grok.com/developers/tools/overview">xAI documents Web Search and X Search as built-in API tools alongside function calling; the exact retrieval behavior, freshness, and any per-plan limits change — verify on xAI's current product pages.</VerifyNote>

For a Claude user, the mental shift is this: with Claude you reach for a search tool, a retrieval pipeline, or a connector when you need *current* information, and you reason carefully about your knowledge cutoff. With Grok, "what's happening right now on X / on the web" is closer to a built-in default. That makes Grok a natural reach for **live, current-events, and social-pulse** questions — and it changes what you should *distrust*: live results still need the same source-checking discipline you'd apply to any web content.

<Callout type="tip" items={[
  "Lean on Grok for the freshness axis: breaking news, trending discussion, 'what are people saying today.' That's structurally where it's strong.",
  "Keep your Claude instincts for verification: real-time ≠ authoritative. Ask for sources, and treat a viral post as a claim to check, not a fact.",
  "Freshness has a half-life. For durable reference material, a live-search answer can go stale or over-index on the loudest recent take — see the note below.",
]} />

For the deeper idea of *why* recency and truth aren't the same thing, see [Freshness & Half-Life](/docs/frontiers/freshness-half-life) and [Hallucinations](/docs/foundations/hallucinations) — both apply directly to any real-time-search assistant.

## Grok Build is xAI's answer to Claude Code

If you live in **Claude Code**, xAI's **Grok Build** is the closest analog: a coding agent competing in the same lane as Claude Code and OpenAI's Codex CLI. It runs in your terminal as the `grok` command (interactively, or headless with `grok -p` for scripts and CI) and as a desktop app, the **Agents Window**. It spawns subagents with their own context, runs background tasks, and offers Cloud Agents on higher tiers. There is no separate coding model to pick: xAI recommends its flagship Grok 4.7 for code, and Grok Build can also run frontier models from other providers. <VerifyNote lastVerified="2026-12-06" source="https://docs.grok.com/build/overview">xAI documents Grok Build as a terminal UI (the `grok` command, with headless mode) and a desktop Agents Window, sold as part of The X Subscription; plan tiers, included models, and features move quickly — treat specifics as time-sensitive and verify.</VerifyNote>

The concepts transfer almost one-to-one from Claude Code:

| Claude Code idea | Grok Build analog | Notes |
| --- | --- | --- |
| Agentic edits from the terminal | Same — a CLI coding agent | The core loop (read → plan → edit → run) is the shared shape of this whole category |
| Subagents / parallel work | Subagents (child sessions with their own context) | Both split large work across helpers; the orchestration details differ |
| Background and cloud runs | Background tasks, plus Cloud Agents on higher tiers | Hand off a bigger implementation and let it run without you |

The durable point: **the skill of driving an agentic coding CLI is portable.** Writing a clear task, keeping context tight, reviewing diffs, and steering with checkpoints are the same disciplines whether the agent is Claude Code, Codex, or Grok Build. See [What Is Claude Code?](/docs/claude-code/what-is-claude-code) for the mental model, and [Local Coding Agents](/docs/models/local-coding-agents) for the wider field.

## What actually needs adjusting

Most of your Claude know-how transfers. Here's the short list of things that are genuinely different:

- **API dialect (in your favor).** Grok speaks OpenAI-compatible, not Anthropic Messages. If you're coming from Claude's API, you switch to the OpenAI request/response shape — and gain easy reuse of anything already built for OpenAI-compatible endpoints.
- **Real-time by default.** Current-events grounding is more of a built-in with Grok. Adjust when you reach for it — and keep verifying sources.
- **Persona and boundaries.** Grok's voice and content boundaries are tuned differently from Claude's. Don't assume a system prompt calibrated for Claude's style produces the same tone or the same refusals.
- **Volatile specifics.** Model names, variants, context limits, and prices move fast (Grok shipped multiple releases across 2026). Build the habit of confirming at the source — exactly as you should for Claude too.

## When Grok tends to shine

Both are capable general assistants and the gap on any given task is often small and shifting — so treat this as *tendencies*, not laws, and let your own [eval on your own data](/docs/models/choosing-a-model) decide:

- **Live and current-events work.** "What's happening right now," trending topics, and social-pulse questions play to Grok's native real-time X/web search.
- **Drop-in OpenAI migrations.** If you already have OpenAI-compatible code, pointing it at xAI is one of the lowest-friction switches in the field.
- **Terminal-first coding hand-offs.** If you like the Claude Code / Codex workflow, Grok Build is a natural third option to A/B on your own tasks.

The honest answer most of the time: **whichever you (or your team) are already set up in, and whichever wins your eval on the task that matters.** The skill is portable; the setup cost is the real switching cost. For the provider-neutral way to choose, see [Choosing a Model](/docs/models/choosing-a-model) and [What AI Costs Across Providers](/docs/models/what-ai-costs-across-providers).

<Flashcards title="Grok to Claude vocabulary" cards={[
  {front: "The Grok app (grok.com / in X)", back: "xAI's consumer/assistant surface, tightly tied to X. ≈ Claude.ai."},
  {front: "xAI API (api.x.ai/v1)", back: "OpenAI-compatible endpoint. Migrate OpenAI-compatible code by changing the base URL + key. Different shape from Claude's Messages API."},
  {front: "Real-time X + web search", back: "Grok's built-in live grounding in X/web data. The biggest genuine difference from Claude — reach for it on freshness, but still verify sources."},
  {front: "Grok Build", back: "xAI's coding agent: the `grok` terminal UI plus a desktop app, with subagents and background tasks. ≈ Claude Code / OpenAI Codex CLI."},
  {front: "Grok models (e.g. Grok 4.7, reasoning / non-reasoning variants)", back: "Grok's version of the model picker. ≈ Opus/Sonnet/Haiku — pick by capability, speed, and cost."},
  {front: "Function calling", back: "Grok's tool use, in OpenAI-compatible JSON. Same declare→call→execute→return loop as Claude tool use — and here the JSON transfers more directly."},
]} />

<Quiz title="Check yourself" questions={[
  {q: "You have a service already written against an OpenAI-compatible client and want to try Grok. What's the durable, lowest-friction move?", options: ["Rewrite everything into Claude's Messages API format first", "Change the base URL to https://api.x.ai/v1, swap in an xAI key, and set a current Grok model id", "You can't — xAI has a completely proprietary API dialect"], answer: 1, explain: "xAI's API is OpenAI-compatible with base URL https://api.x.ai/v1, so an OpenAI-shaped integration usually migrates by changing the base URL, key, and model id. (Still re-run evals — same wire format, different model.)"},
  {q: "A task is 'summarize what people are saying about today's announcement on X.' Why might Grok be the natural reach — and what discipline still applies?", options: ["Grok is always more accurate than Claude, so no checking is needed", "Grok's native real-time X/web search suits live/current questions, but you should still verify sources and treat viral posts as claims", "Only Claude can access the web, so this is a trick question"], answer: 1, explain: "Real-time X/web grounding is Grok's structural strength for freshness. But live ≠ authoritative — the same source-checking and hallucination discipline from your Claude work still applies."},
  {q: "You love the Claude Code workflow. What's the accurate way to think about Grok Build?", options: ["A totally different paradigm you must relearn from scratch", "The same agentic-coding-CLI category — driving skills transfer, only the orchestration details and model differ", "A GUI-only tool with no terminal workflow"], answer: 1, explain: "Grok Build is xAI's coding agent (a terminal UI with subagents and background tasks, plus a desktop app), squarely in the Claude Code / Codex category. The disciplines of driving it — clear tasks, tight context, diff review — port directly."},
]} />

<Callout type="takeaways" items={[
  "Almost no new concept: the Grok app ≈ Claude.ai, Grok's variants ≈ Opus/Sonnet/Haiku, Grok Build ≈ Claude Code, function calling ≈ tool use.",
  "The API is the standout difference — it's OpenAI-compatible (base URL api.x.ai/v1), so OpenAI-shaped code migrates with a base-URL + key swap, unlike Claude's own Messages API.",
  "Real-time X/web search is more of a built-in with Grok — reach for it on freshness and current events, but keep your Claude source-checking discipline.",
  "Grok Build is a terminal coding agent in the Claude Code / Codex lane; the skill of driving an agentic CLI is portable.",
  "Names, variants, context limits, and prices go stale fast at xAI — verify specifics at xAI's docs, just as you should for Claude.",
]} />

## Sources & further reading

- [Models | xAI Docs](https://docs.grok.com/developers/models) — the canonical, current list of Grok models, context windows, and pricing.
- [Quickstart | xAI Docs](https://docs.grok.com/developers/quickstart) — the OpenAI-compatible base URL and first-call setup.
- [Structured Outputs | xAI Docs](https://docs.grok.com/developers/model-capabilities/text/structured-outputs) — schema-enforced output support.
- [Tools Overview | xAI Docs](https://docs.grok.com/developers/tools/overview) — function calling and native tools (web/X search, code).
- [Grok 4 | xAI](https://spacexsi.com/news/grok-4) — xAI's own framing of the flagship model, native tool use, and real-time search.
- [API: Frontier Models | xAI](https://x.ai/api) — the developer product overview and positioning.

## Next

- The provider-neutral way to pick → [Choosing a Model](/docs/models/choosing-a-model)
- Coming from the other big assistants too? → [ChatGPT for Claude Users](/docs/models/chatgpt-for-claude-users) · [Gemini for Claude Users](/docs/models/gemini-for-claude-users)
- Why real-time ≠ true → [Freshness & Half-Life](/docs/frontiers/freshness-half-life) · [Hallucinations](/docs/foundations/hallucinations)
- Terminal coding across tools → [What Is Claude Code?](/docs/claude-code/what-is-claude-code) · [Local Coding Agents](/docs/models/local-coding-agents)
- Habits that travel everywhere → [Prompting Basics](/docs/prompting/basics) · [Tool Use](/docs/api/tool-use)
