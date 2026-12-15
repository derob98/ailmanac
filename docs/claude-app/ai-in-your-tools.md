# AI in Your Existing Tools (M365 / Workspace / Slack)

> Source: https://derob98.github.io/ailmanac/docs/claude-app/ai-in-your-tools · AILmanac (CC BY 4.0) · last verified 2026-08-02

Where you actually meet Claude inside the tools you already use.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Recognize the four places AI shows up inside tools you already use",
  "Choose between an off-the-shelf integration and connecting your own via MCP",
  "Roll out an integration in the order that keeps risk low: read first, act later",
  "Spot the two failure modes that bite teams: over-broad permissions and prompt injection"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://www.anthropic.com">
Integrations and availability across third-party tools change frequently and vary by plan/region — confirm current options with Anthropic and the tool vendor.
</VerifyNote>

You don't always go *to* an AI — increasingly it shows up **inside the apps you already work in**. Meeting Claude where you are removes the copy-paste tax and fits AI into real workflows.

## Common places AI shows up

- **Productivity suites** — assistants embedded in documents, email, spreadsheets, and slides (Microsoft 365, Google Workspace). Draft, summarize, and transform content without leaving the file.
- **Chat/collaboration** — assistants and bots in tools like Slack for summarizing threads, drafting replies, and answering from your knowledge base.
- **Browsers** — read and act on the current page — see [Claude in Chrome & Computer Use](/docs/claude-app/chrome-and-computer-use).
- **Your own apps** — via [Connectors (MCP)](/docs/claude-app/connectors) and the [API](/docs/api/first-call).

## Two ways to "bring AI to your tools"

1. **Use an existing integration** — install the official app/add-in/bot where it exists. Fastest path.
2. **Connect via MCP** — [Connectors](/docs/claude-app/connectors) let Claude reach external tools/data through the open [Model Context Protocol](/docs/claude-code/mcp), so it can work *with* your systems.

:::tip[Which one first?]
If an official integration exists for the tool, start there — you get it working today. Reach for [MCP](/docs/claude-code/mcp) when the system is yours, niche, or internal, or when you need Claude to combine several systems in one task.
:::

## Make it useful (and safe)

<Steps items={[
  {
    title: "Start with read and summarize",
    body: "Summarizing a thread or a document is low risk and immediately useful. It also tells you whether the integration actually has the access you think it has."
  },
  {
    title: "Grant least privilege, deliberately",
    body: "An integration that can act on your accounts inherits real power. Scope it to what the task needs and no more — see [Securing Agents & Tools](/docs/security/securing-agents)."
  },
  {
    title: "Assume everything it reads is untrusted",
    body: "Emails, shared docs, and web pages can contain text aimed at the assistant rather than at you. That's [prompt injection](/docs/security/prompt-injection), and an integration with write access is exactly the target."
  },
  {
    title: "Check the data terms before work data goes in",
    body: "Different surfaces and plans treat your content differently. Confirm what's retained and what's used for training — see [Privacy](/docs/foundations/privacy)."
  },
  {
    title: "Only then let it take actions",
    body: "Sending, posting, filing, or editing on your behalf is the last step, not the first — and it deserves a narrower permission scope than reading did."
  }
]} />

<PromptCard title="Low-risk first task for a new chat integration">
{`Summarize this thread for someone who just joined: the decision made, who
owns what, and any open question. Quote the message each point came from.
Don't reply to anyone or post anything.`}
</PromptCard>

<Quiz questions={[
  {
    q: "You're rolling out an AI assistant in a team chat tool. What's the right first task?",
    options: [
      "Let it auto-reply to incoming messages to prove the value",
      "Have it summarize threads — read-only and immediately useful",
      "Give it admin scope so you only configure permissions once",
      "Connect every internal system first, then test"
    ],
    answer: 1,
    explain: "Read-and-summarize is low risk, shows value on day one, and reveals what access the integration really has before anything can act on your behalf."
  },
  {
    q: "When should you build an MCP connector instead of installing an official integration?",
    options: [
      "Always — MCP is more secure by definition",
      "When the system is yours, internal, or niche, or you need several systems in one task",
      "Only when the vendor integration costs money",
      "Never, if an official app exists for any tool in your stack"
    ],
    answer: 1,
    explain: "Official integrations are the fast path when they exist. MCP earns its keep for systems nobody ships an add-in for, and for tasks that span several of them."
  },
  {
    q: "Why does an integration with write access make prompt injection worse?",
    options: [
      "Write access disables the model's safety training",
      "Untrusted content it reads can steer actions it's authorized to take",
      "Injection only affects tools with OAuth",
      "It doesn't — injection is a chat-only problem"
    ],
    answer: 1,
    explain: "Injection is the combination of untrusted input and real capability. An assistant that can only read can be misled; one that can send, post, or edit can be *used*."
  }
]} />

<Callout type="takeaways" items={[
  "Four surfaces: productivity suites, team chat, the browser, and your own systems via MCP",
  "Official integration first for speed; MCP when the system is yours or the task spans several",
  "Sequence the rollout read → scope → act; never start with write access",
  "Untrusted content plus write permission is the real risk — scope and verify before you widen it"
]} />

## Next

- [Connectors (MCP) in the Apps](/docs/claude-app/connectors)
- [Claude in Chrome & Computer Use](/docs/claude-app/chrome-and-computer-use)
- [Securing Agents & Tools](/docs/security/securing-agents)
