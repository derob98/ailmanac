# Claude in Chrome & Computer Use

> Source: https://derob98.github.io/ailmanac/docs/claude-app/chrome-and-computer-use · AILmanac (CC BY 4.0) · last verified 2026-08-02

The browser agent and desktop control — and the safety model.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Tell apart the browser agent and general computer use, and pick the narrower one",
  "Understand why acting on a web page makes prompt injection a live threat, not a theory",
  "Apply four guardrails before you let an agent click and type for you",
  "Sort a task into \"good fit\" or \"be careful\" before you start it"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://platform.claude.com/docs">
Browser/computer-use availability (beta status, platforms, plans) and exact behavior change often — confirm current details and limits in the official docs.
</VerifyNote>

Claude can do more than talk — it can **operate software**: read and act on a web page in the browser, or control a computer (move the cursor, click, type) to complete tasks across apps. Powerful, and worth understanding the guardrails.

## Two related capabilities

- **Claude in Chrome** — a browser-side agent that can read the current page and take actions in it (navigate, click, fill forms) on your behalf.
- **Computer use** — more general control of a desktop (screenshots + mouse/keyboard) to operate native apps and multi-app workflows.

Use them for things that are otherwise tedious: pulling info across pages, filling repetitive forms, multi-step web tasks.

:::tip[Pick the narrower capability]
If the task lives entirely in a web page, use the browser agent rather than full desktop control. Less reach means less to go wrong.
:::

## The safety model (read this first)

Letting an AI click and type on your behalf is exactly where [prompt injection](/docs/security/prompt-injection) gets dangerous: a malicious web page can contain instructions that try to hijack the agent.

The reason this matters more here than in a normal chat is simple: in a chat, a hijacked model can only *say* something wrong. An agent with a mouse can *do* something wrong — and it's already logged into your accounts.

<Steps items={[
  {
    title: "Be present and supervise anything consequential",
    body: "Don't walk away mid-task. Supervision is the control that still works when every other one fails."
  },
  {
    title: "Don't point it at sensitive accounts casually",
    body: "Banking, cloud consoles, admin panels, anything that moves money or grants access. The convenience is never worth the blast radius."
  },
  {
    title: "Verify destinations",
    body: "An agent shouldn't follow a suspicious link or act on instructions hidden inside a page. Content it reads is data, not orders — see [Prompt Injection](/docs/security/prompt-injection)."
  },
  {
    title: "Grant least privilege",
    body: "Restricted and permissioned modes exist precisely so the agent can look but not act where it shouldn't. Start read-only and widen only when a task actually needs it — see [Securing Agents & Tools](/docs/security/securing-agents)."
  }
]} />

:::warning[Treat links and pages as untrusted]
Any page the agent visits can contain text written specifically to redirect it. That includes pages reached by following a link from a page you *did* trust.
:::

<PromptCard title="Scope a browser task before handing over the mouse">
{`Work only inside the tab that's already open. Don't navigate to any other
domain, don't log in anywhere, and don't submit any form. Collect the data
I asked for, then show me what you found and stop.`}
</PromptCard>

## Good vs risky tasks

| Good fit | Be careful |
|---|---|
| Research across pages, read-only | Anything that spends money |
| Filling a known, benign form | Logging into sensitive accounts |
| Extracting info you supervise | Acting on emails/pages from strangers |

<Quiz questions={[
  {
    q: "Why is prompt injection more dangerous for a browser agent than for a normal chat?",
    options: [
      "Browser agents use a less safety-trained model",
      "A hijacked chat can only say something wrong; a hijacked agent can act, inside your logged-in sessions",
      "Web pages can read the model's weights",
      "Injection only works over HTTP, which browsers use"
    ],
    answer: 1,
    explain: "The capability, not the model, is what changes. Giving a model a mouse converts a wrong *answer* into a wrong *action* in accounts you're already authenticated to."
  },
  {
    q: "A task lives entirely inside one web page. Which capability should you reach for?",
    options: [
      "Full computer use, so the agent has room to improvise",
      "The browser agent — the narrower capability for the job",
      "Either; the safety model is identical",
      "Neither; web pages can't be automated"
    ],
    answer: 1,
    explain: "Prefer the narrowest capability that does the job. Desktop control adds reach you don't need, and every bit of extra reach is extra blast radius."
  },
  {
    q: "Which of these belongs in the \"be careful\" column?",
    options: [
      "Reading across several documentation pages and summarizing them",
      "Extracting a table from a page while you watch",
      "Acting on instructions found in an email from a stranger",
      "Filling in a form you wrote yourself"
    ],
    answer: 2,
    explain: "Untrusted content plus the ability to act is the dangerous combination. An email from a stranger is exactly the injection vector the safety model is built around."
  }
]} />

<Callout type="takeaways" items={[
  "Agents that can click turn wrong answers into wrong actions — supervise accordingly",
  "Choose the narrowest capability: browser agent over full desktop control when the task allows",
  "Everything the agent reads is untrusted data, including pages one link away from a trusted one",
  "Start read-only, grant least privilege, and keep money and admin out of scope"
]} />

## Next

- [Prompt Injection Explained](/docs/security/prompt-injection)
- [Securing Agents & Tools](/docs/security/securing-agents)
- [AI in Your Existing Tools](/docs/claude-app/ai-in-your-tools)
- [Computer-Use Agents Compared](/docs/models/computer-use-agents) — building your own: the Claude/GPT/Gemini APIs, the coordinate bug that breaks most first attempts, and how to read OSWorld honestly
