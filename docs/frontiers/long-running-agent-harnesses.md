# Harnesses for Long-Running Agents

> Source: https://derob98.github.io/ailmanac/docs/frontiers/long-running-agent-harnesses · AILmanac (CC BY 4.0) · last verified 2026-08-08

When an agent's work outlasts a single context window, the harness — the scaffolding around the model that carries state, verifies progress, and recovers from failure across sessions — matters as much as the model itself.

<LevelBadge level="advanced" />

# Harnesses for Long-Running Agents

<Callout type="objectives" items={[
  "Why the session wall — not the model — is what breaks long-running agents",
  "The two things a harness carries between sessions: artifacts and external memory",
  "The initializer-and-worker split, and why starting and continuing are different jobs",
  "A five-step checklist for designing a harness that survives failure"
]} />

Most guides optimize the model and the prompt. But once an agent's work is too big to finish in one context window — a multi-day refactor, a research project, a migration across hundreds of files — the thing that decides whether it succeeds is rarely the model. It's the **harness**: the scaffolding around the model that carries state forward, checks that progress is real, and recovers when a step goes wrong.

A useful definition: **a harness encodes everything the model can't reliably do on its own.** The model reasons and acts within a turn; the harness makes those turns add up to something across sessions.

<VerifyNote lastVerified="2026-08-08" source="https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents">
Framing and patterns here draw on Anthropic's engineering write-ups, primarily "Effective harnesses for long-running agents" and its companion "Effective context engineering for AI agents." Read those for the canonical, first-party version.
</VerifyNote>

## The session wall

A context window is a hard ceiling. Most non-trivial projects can't be completed inside one. So a long-running agent doesn't run as one giant conversation — it runs as a *sequence* of bounded sessions, each starting roughly fresh.

That creates the central problem: **how does session N+1 know what session N did?** Without an answer, the agent either re-discovers everything (slow, expensive, error-prone) or contradicts its earlier self. The harness's first job is to bridge that gap.

## What the harness carries between sessions

The bridge is built from two things the model doesn't have natively:

- **Artifacts** — durable outputs left in the world: committed code, a written plan, a progress log, updated tests. The next session reads them instead of re-deriving them.
- **External memory** — a deliberately curated store (files, a scratchpad, a task list) holding the *high-signal* state: what's done, what's next, what was decided and why. Before the window fills, the agent summarizes the completed phase into memory and lets the raw turn-by-turn history fall away. This is **compaction** — trading verbose history for a compressed, reloadable summary.

The discipline is the same as [context engineering](/docs/frontiers/context-engineering): not "remember everything," but "carry forward the smallest set of high-signal tokens that lets the next session continue correctly."

## The initializer-and-worker pattern

A pattern Anthropic describes for the Claude Agent SDK splits the job in two:

- An **initializer** runs once, on the first session: it sets up the environment — dependencies, config, a map of the codebase, the plan — so later sessions don't pay that cost repeatedly.
- A **worker** runs every session after: it makes one increment of progress and, crucially, **leaves clear artifacts for the next worker** before it stops.

The insight is that "start the work" and "continue the work" are different jobs with different context needs. Conflating them wastes the window re-initializing every time.

## Verification is part of the harness, not an afterthought

A long-running agent compounds its own errors: a wrong assumption in session 2 becomes the foundation for sessions 3 through 30. The harness has to make progress *checkable* — tests it can run, a build it can break, a linter, an explicit "definition of done" — so the agent catches drift early instead of confidently building on sand.

This is the [capability–reliability gap](/docs/frontiers/the-capability-reliability-gap) in operational form: the model is capable of the step, but only a verification loop makes a *sequence* of steps reliable. Where you let the agent act without that check is exactly where you've placed it on the [trust ladder](/docs/frontiers/the-trust-ladder).

## Designing your own harness

A practical checklist when work will outlast one window:

<Steps items={[
  {title: "Externalize state early", body: "Decide now where progress lives — a `PROGRESS.md`, a task list, commits — not when the context is already full."},
  {title: "Make sessions resumable", body: "Each session should be able to start from artifacts alone. If it needs the previous chat to make sense, the harness is leaking state."},
  {title: "Compact deliberately", body: "Summarize finished phases into memory before the window forces a messy truncation."},
  {title: "Build in a checkpoint", body: "Give the agent a command that answers \"is the work still correct?\" — and have it run before declaring a step done."},
  {title: "Plan for recovery", body: "Assume a session will fail mid-step. The next one should detect the half-done state and continue, not duplicate or corrupt it."}
]} />

The takeaway: for short tasks, optimize the prompt. For work that spans sessions, **optimize the harness** — it's the part that turns a capable model into a dependable one.

<Flashcards cards={[
  {front: "Harness", back: "The scaffolding around the model that encodes everything it can't reliably do on its own: carrying state, verifying progress, recovering from failure across sessions."},
  {front: "Artifacts", back: "Durable outputs left in the world — committed code, a written plan, a progress log, updated tests — that the next session reads instead of re-deriving."},
  {front: "Compaction", back: "Summarizing a completed phase into external memory before the window fills, trading verbose history for a compressed, reloadable summary."},
  {front: "Initializer vs worker", back: "The initializer runs once to set up environment, config, codebase map and plan; the worker runs every later session, makes one increment, and leaves clear artifacts for the next."}
]} />

<Quiz questions={[
  {q: "A new session can only make sense of its task by rereading the previous chat. What does that tell you?", options: ["The model is too small", "The harness is leaking state — sessions should resume from artifacts alone", "Compaction is working as intended", "The initializer ran twice"], answer: 1, explain: "Each session should be able to start from artifacts alone; needing the previous chat means the harness is leaking state."},
  {q: "Why split the job into an initializer and a worker?", options: ["Workers can't call tools", "Starting the work and continuing it have different context needs, so re-initializing every session wastes the window", "The Agent SDK requires two models", "It removes the need for verification"], answer: 1, explain: "The initializer pays setup cost once; each worker makes one increment and leaves artifacts — conflating them wastes the window re-initializing every time."},
  {q: "Why is verification part of the harness rather than an afterthought?", options: ["Errors compound across sessions — a wrong assumption early becomes the foundation for everything after", "Tests make the model faster", "Verification replaces external memory", "Linters reduce token cost"], answer: 0, explain: "A long-running agent compounds its own errors; checkable progress (tests, builds, a definition of done) catches drift early."}
]} />

<Callout type="takeaways" items={[
  "For short tasks optimize the prompt; for work that spans sessions, optimize the harness",
  "Bridge the session wall with artifacts and curated external memory, compacted deliberately",
  "Split one-time setup (initializer) from incremental progress (worker)",
  "Make progress checkable and sessions resumable — then plan for a session failing mid-step"
]} />

## Next

- [Context Engineering](/docs/frontiers/context-engineering) — curating the window the harness reloads
- [The Capability–Reliability Gap](/docs/frontiers/the-capability-reliability-gap) — why verification loops matter
- [The Trust Ladder](/docs/frontiers/the-trust-ladder) — how much autonomy to grant
- [Subagents](/docs/claude-code/subagents) and [Headless & the Agent SDK](/docs/claude-code/headless-and-agent-sdk) — building harnesses with Claude Code
- [Agent Runtimes: Isolates vs Containers](/docs/frontiers/agent-runtimes-isolates-vs-containers) — the compute primitive the harness runs on
