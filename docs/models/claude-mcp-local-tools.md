# Connect Claude to Local Tools & Agents with MCP

> Source: https://derob98.github.io/ailmanac/docs/models/claude-mcp-local-tools · AILmanac (CC BY 4.0) · last verified 2026-12-08

The Model Context Protocol lets Claude orchestrate tools, data and agents running privately on your own machine — the Claude-as-brain, local-capabilities synergy. Add or build a local MCP server.

<LevelBadge level="intermediate" />

You want Claude to be the **brain** and your machine to supply the **hands** — read your files, query your database, run your script, even call a local model or a local agent, all without your data leaving the laptop. That synergy already has a standard: the **Model Context Protocol (MCP)**. In one breath: MCP is an open standard that lets an AI client call external tools and data through small programs called **MCP servers** — and those servers can run privately, locally, on your own machine. This page shows what MCP is, how the local architecture fits together, how to **add** a local server to Claude, and how to **build** a tiny one of your own.

<Callout type="objectives" items={[
  "Explain MCP in one sentence — an open standard so an AI client can call external tools and data via MCP servers",
  "See the local architecture: an MCP client (Claude Code / Claude Desktop) talking to a local MCP server over stdio",
  "Understand why this IS the Claude-as-brain + local-capabilities synergy you want",
  "Add a local MCP server to Claude with one command",
  "Build a tiny MCP server that exposes one tool",
  "Know the trust boundary — MCP servers act with YOUR privileges, so install only what you trust",
]} />

## What MCP is (in one breath)

**MCP is an open standard for connecting AI applications to external systems.** An AI client (like Claude) speaks one protocol; any **MCP server** that speaks it can plug in and offer the client new abilities. The official analogy is a **USB-C port for AI**: instead of a bespoke integration per tool, you build to one connector and it works everywhere.

Anthropic introduced and open-sourced MCP, and from day one it shipped with **local MCP server support** so Claude could connect to internal systems and datasets running on your own machine.

<VerifyNote lastVerified="2026-12-08" source="https://modelcontextprotocol.io/">
Adoption numbers, the spec revision date, governance (MCP's stewardship), and the exact roster of clients that support MCP change frequently. Treat any specific figure as perishable and confirm at <a href="https://modelcontextprotocol.io/">modelcontextprotocol.io</a> and Anthropic's announcement. The durable facts — MCP is an open standard, client ↔ server, servers can run locally, broadly adopted across clients — are stable.
</VerifyNote>

An MCP server can expose three kinds of things to the client:

- **Tools** — actions the model can call (read a file, run a query, hit an API). This is the same shape as the model's native [tool use](/docs/api/tool-use): a named capability with typed inputs.
- **Resources** — data the client can read (files, records, documents).
- **Prompts** — reusable, parameterized prompt templates the server offers.

For this page the headline is **tools**: a local MCP server is how you hand Claude a new, private capability.

## Why this is the synergy you want

The thing people mean by "Claude as the brain, my computer as the body" is exactly the MCP client/server split:

- **Claude is the orchestrator.** It reads your goal, decides which tool to call, calls it, reads the result, and decides the next step.
- **Local MCP servers are the capabilities.** Each one is a small program *you* run on *your* machine: a filesystem server, a database server, a wrapper around a local script, even a server that calls a [local model](/docs/models/local-ai-agents) or hands work to a local agent.

Because the server runs locally and Claude talks to it over your own machine's standard input/output, **your data and actions stay on your hardware** — the model orchestrates, but the file reads, the SQL, the script execution happen locally. That is the privacy-preserving version of agentic work: brain in the cloud (or local too), hands strictly on your box.

And because MCP is **one open standard adopted across many clients**, a server you build is not locked to a single app. The same local server you wire into [Claude Code](/docs/claude-code/what-is-claude-code) can be used by other MCP-speaking clients — build once, reuse everywhere.

## The local architecture

The smallest useful picture has two parts and one channel:

- **MCP client (host).** The AI app — for example [Claude Code](/docs/claude-code/what-is-claude-code) or Claude Desktop. It holds the model and decides which tools to call.
- **MCP server.** A separate process that advertises tools/resources/prompts and executes them when asked.
- **Transport.** For local servers the client launches the server as a subprocess and they talk over **stdio** (standard input/output) using JSON-RPC messages. No network, no port — just a local pipe between two processes on your machine. (Remote servers exist too, over HTTP; this page is about the local, stdio case.)

```
┌─────────────────────────┐         stdio (JSON-RPC)        ┌──────────────────────────┐
│  MCP CLIENT / HOST       │ ──── launches as subprocess ──▶ │  LOCAL MCP SERVER         │
│  Claude Code / Desktop   │ ◀── tools/resources/prompts ─── │  filesystem · db · script │
│  (the model = the brain) │                                 │  · local model / agent    │
└─────────────────────────┘                                  └──────────────────────────┘
                                                              runs on YOUR machine, YOUR data
```

The model never touches your disk directly — it asks the local server, and the server (running with your permissions) does the work and returns a result.

## Add a local MCP server to Claude

The fastest path is Claude Code's `claude mcp add` command, which registers a server the client will launch over stdio. The general shape is a name, then the command that starts the server.

<Steps items={[
  {title: "Pick a server you trust", body: "Start with an official reference server (e.g. the filesystem server) so the behavior is known. The MCP steering group maintains a small set of reference MCP servers you can run locally — filesystem, git, memory, fetch, time, and a few more."},
  {title: "Register it with the client", body: "Use `claude mcp add <name> -- <command...>`. The part after `--` is exactly the command Claude Code will run to launch the server as a local subprocess; it talks to it over stdio."},
  {title: "Confirm it loaded", body: "Run `claude mcp list` to see registered servers, then start a session and ask Claude what tools it now has. The server's tools should appear as callable capabilities."},
  {title: "Use it in a task", body: "Give Claude a goal that needs the new capability (\"read the files under ./notes and summarize them\"). Claude calls the server's tools; the work happens locally."},
]} />

A minimal `claude mcp add` for a local filesystem server (everything after `--` is the launch command):

<PromptCard title="Add a local filesystem MCP server to Claude Code">{`claude mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/dir`}</PromptCard>

If you prefer editing config directly, a stdio server is declared by the command that launches it. The shape looks like this:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/allowed/dir"]
    }
  }
}
```

<VerifyNote lastVerified="2026-12-08" source="https://modelcontextprotocol.io/">
The exact `claude mcp` subcommands, configuration scopes, config-file location, and the precise package names of reference servers evolve. Confirm the current syntax in the <a href="/docs/claude-code/mcp">Claude Code MCP guide</a> and the reference-servers repo before relying on a specific flag or package name.
</VerifyNote>

## Build a tiny MCP server

A server is just a program that uses an MCP SDK, declares a tool, and serves it over stdio. Here is the whole idea in TypeScript with the v2 SDK (`@modelcontextprotocol/server`) — one tool that adds two numbers (swap the body for "run my script", "query my DB", "call my local model"):

```bash
npm install @modelcontextprotocol/server zod
```

```ts
import { McpServer } from "@modelcontextprotocol/server";
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import { z } from "zod";

// serveStdio may build more than one instance, so return a fresh server each call.
function createServer() {
  const server = new McpServer({ name: "my-local-tools", version: "0.1.0" });

  // Declare ONE tool. Inputs are typed; the body runs locally with your privileges.
  server.registerTool(
    "add",
    {
      description: "Add two numbers",
      inputSchema: z.object({ a: z.number(), b: z.number() }),
    },
    async ({ a, b }) => ({
      content: [{ type: "text", text: String(a + b) }],
    }),
  );

  return server;
}

// Talk to the client over stdio — this is what makes it a LOCAL server.
serveStdio(createServer);
```

`serveStdio` negotiates the protocol revision with each client, so the server answers both current (2026-07-28) clients and older ones. The v1 pattern `server.connect(new StdioServerTransport())` still compiles, but a server wired that way only serves 2025-era clients. Compile to JavaScript first (`npx tsc`), then point Claude at the built file.

Register it with Claude exactly like any other stdio server — point the launch command at your file:

<PromptCard title="Add your own local server to Claude Code">{`claude mcp add my-local-tools -- node /abs/path/to/server.js`}</PromptCard>

That's the full loop: Claude (brain) sees a new tool, calls it when relevant, and your code (hands) runs locally and returns the result. Because it speaks the same open protocol, this server also works in other MCP clients without changes.

<Callout type="warning" items={["MCP servers run with your privileges and can take real actions — only install servers you trust, and watch for prompt-injection via tool results."]} />

## Check yourself

<Quiz title="Check yourself" questions={[{q: "In one sentence, what is MCP?", options: ["A new Claude model", "An open standard that lets an AI client call external tools and data via MCP servers", "A cloud-only database for prompts"], answer: 1, explain: "MCP is an open standard so an AI application (the client) can connect to external systems through MCP servers that expose tools, resources, and prompts."}, {q: "For a LOCAL MCP server, how does the client usually talk to it?", options: ["Over a public HTTPS endpoint", "By launching it as a subprocess and exchanging JSON-RPC over stdio", "By uploading your files to Anthropic"], answer: 1, explain: "A local server is launched by the client as a subprocess; they communicate over stdio (standard input/output) — no network, the data stays on your machine."}, {q: "Why does building one MCP server pay off across tools?", options: ["Because each client needs its own custom protocol", "Because MCP is one open standard adopted by many clients, so a server you build works across them", "Because servers only run inside Claude Desktop"], answer: 1, explain: "MCP is broadly adopted across clients. Build a server once to the open standard and multiple MCP-speaking clients can use it."}, {q: "What's the main reason to vet a server before installing it?", options: ["It might be slow", "MCP servers run with your privileges and can take real actions, plus tool results can carry prompt-injection", "Servers cost money per call"], answer: 1, explain: "A local MCP server executes with your permissions and can act on your machine; untrusted servers — or malicious content returned as a tool result — are a real risk."}]} />

<Flashcards cards={[{front: "MCP, in one breath?", back: "An open standard so an AI client (Claude) can call external tools and data through MCP servers."}, {front: "What runs where in the local setup?", back: "The model/brain is the MCP client; the capability is a local MCP server — a small program on YOUR machine that the client launches and talks to over stdio."}, {front: "What can a server expose?", back: "Tools (callable actions), resources (readable data), and prompts (reusable templates). Tools are the headline for giving Claude a new local capability."}, {front: "Why is this the 'Claude-as-brain + local-hands' synergy?", back: "Claude orchestrates; the local server does the file reads / SQL / script / local-model calls on your hardware, so your data and actions stay on your machine."}, {front: "Add a local server to Claude Code?", back: "claude mcp add <name> -- <command to launch the server> — the command after -- is run as a local subprocess and spoken to over stdio."}, {front: "Build one — the three pieces?", back: "Use an MCP SDK, registerTool(...) with a typed input schema, then connect a StdioServerTransport. The tool body is your local code."}, {front: "Build once, reuse where?", back: "Across any MCP-speaking client — MCP is broadly adopted, so a server isn't locked to one app."}, {front: "The trust rule?", back: "Servers run with your privileges and can take real actions; only install ones you trust and beware prompt-injection arriving via tool results."}]} />

<Callout type="takeaways" items={["MCP is an open standard so an AI client can call external tools and data via MCP servers — Anthropic introduced it with local server support from the start.", "The local architecture is simple: an MCP client (Claude Code / Desktop) launches a local MCP server as a subprocess and talks to it over stdio — your data stays on your machine.", "This is the Claude-as-brain + local-capabilities synergy: Claude orchestrates; local servers (filesystem, DB, a script, even a local model or agent) supply the hands.", "Add a server with one command (claude mcp add ... -- <launch command>); build one with an MCP SDK by registering a tool and connecting a stdio transport.", "MCP is broadly adopted, so a local server you build works across many clients — build once, reuse everywhere.", "Servers act with your privileges: install only what you trust and treat tool results as a possible prompt-injection vector."]} />

## Next

- Use MCP from the terminal day to day → [Claude Code: MCP](/docs/claude-code/mcp)
- What the orchestrator is → [What is Claude Code](/docs/claude-code/what-is-claude-code)
- The tool-calling shape MCP tools follow → [Tool use](/docs/api/tool-use)
- Run the local model or agent a server can wrap → [Local AI agents](/docs/models/local-ai-agents)

## Sources & further reading

- [Model Context Protocol — official site](https://modelcontextprotocol.io/)
- [MCP architecture & concepts](https://modelcontextprotocol.io/docs/learn/architecture)
- [Build an MCP server (official guide)](https://modelcontextprotocol.io/docs/develop/build-server)
- [Introducing the Model Context Protocol — Anthropic](https://www.anthropic.com/news/model-context-protocol)
- [Reference MCP servers (filesystem, git, fetch, …)](https://github.com/modelcontextprotocol/servers)
- [Model Context Protocol — Wikipedia (overview & adoption)](https://en.wikipedia.org/wiki/Model_Context_Protocol)
