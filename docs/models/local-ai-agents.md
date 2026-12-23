# Building Local AI Agents

> Source: https://derob98.github.io/ailmanac/docs/models/local-ai-agents · AILmanac (CC BY 4.0) · last verified 2026-12-22

Autonomous agents that run entirely on your machine with a local open-weight model — private, offline, free to run. The architecture, the trade-offs, and how to start.

<LevelBadge level="advanced" />

A **local AI agent** is an autonomous loop that runs entirely on your own hardware: an open-weight model (served by [Ollama](/docs/models/run-models-locally-ollama) or LM Studio) decides what to do, calls **tools** you give it, reads the results, and keeps going until the task is done — with **nothing leaving your machine**. No cloud API, no per-call bill, no internet required. The catch: a model small enough to run on a laptop is weaker at hard reasoning and long-horizon planning than a frontier model, and *you* own its reliability and safety. This page covers the honest case for local agents, the minimal architecture, what actually runs locally, and a realistic path to your first one.

<Callout type="objectives" items={[
  "Know WHY you'd build an agent that runs locally — and the honest trade-offs vs a cloud-API agent",
  "Understand the minimal architecture: local model + tool-calling loop + tools + a guardrail/stop condition",
  "Pick a local model that can actually do tool use / agentic work",
  "Know which agent frameworks run locally by pointing at a local endpoint (LangGraph, CrewAI, OpenAI Agents SDK)",
  "Follow a 'start simple' path from a one-shot tool call to a guarded loop",
  "Sandbox and budget-cap the agent so an autonomous loop can't do real damage",
]} />

## Why build a *local* agent (and when not to)

An ordinary [tool-use agent](/docs/api/tool-use) calls a cloud model. A *local* agent swaps that cloud call for a model running on your own machine. You give up some capability and inherit some operational burden; in exchange you get four things that are hard to get any other way:

- **Privacy** — prompts, tool inputs, and tool outputs never leave the machine. This is the whole reason teams in regulated, sensitive, or air-gapped settings build local agents: the data physically can't go to a third party.
- **Offline** — no internet, no API dependency, no provider outage. The agent is files on your disk; it runs on a plane or behind a firewall.
- **No per-call cost** — an agent loop can fire dozens of model calls per task. Locally those calls are "free" (you pay in electricity and hardware, not tokens), so you can let it iterate without watching a meter.
- **Full control** — pin an exact model version, customize behavior, and run without rate limits or terms-of-service surprises.

The honest trade-offs — be clear-eyed about these before you commit:

- **Capability gap.** The hardest part of an agent is the *reasoning*: planning multi-step work, recovering from a failed tool call, knowing when to stop. A model you can run on a laptop (roughly 1B–14B parameters) is markedly weaker here than a frontier model. Simple, well-scoped loops work well locally; long-horizon, open-ended tasks are where local agents most often go off the rails.
- **You own reliability and safety.** No provider is filtering, monitoring, or guard-railing for you. If the agent loops forever, calls the wrong tool, or takes a destructive action, that's on your design. (See the warning below — this is the part people underestimate.)
- **Hardware limits.** Bigger, smarter models need more RAM/VRAM than most machines have. You're usually choosing *the largest capable model your hardware can run*, not the best model that exists.

A durable rule of thumb: **start local, escalate when the task demands it.** Use a local agent for private/offline/cheap-at-scale work and well-scoped loops; reach for a frontier-API agent when the task genuinely needs the extra reasoning. The architecture below is identical either way — only the endpoint changes — so you can prototype locally and swap models later.

## The minimal architecture

Strip an agent down to its core and there are four parts. Everything else is convenience on top of these.

```
        ┌─────────────────────────────────────────────┐
        │                                             │
        │   1. LOCAL MODEL  ──►  decides next action  │
        │      (Ollama / LM Studio, tool-capable)     │
        │                  │                          │
        │                  ▼                          │
        │   2. TOOL-CALLING LOOP                       │
        │      parse the model's tool request,         │
        │      run it, feed the result back            │
        │                  │                          │
        │                  ▼                          │
        │   3. TOOLS  ──►  search / read file /        │
        │      run code / call an API (your code)      │
        │                  │                          │
        │                  ▼                          │
        │   4. GUARDRAIL / STOP CONDITION              │
        │      max steps, budget, approval gate,       │
        │      "done" check ──► exit the loop          │
        │                                             │
        └─────────────────────────────────────────────┘
```

1. **A local model that supports tool calling.** The model must be able to emit a structured request to call a tool (a.k.a. *function calling*), not just chat. Ollama exposes this through its API and through an **OpenAI-compatible endpoint** at `http://localhost:11434/v1`, so any framework that speaks the OpenAI format can drive a local model. <VerifyNote lastVerified="2026-06-28" source="https://ollama.com/blog/tool-support">Ollama supports tool calling and lists tool-capable models under its Tools category; the OpenAI-compatible endpoint (`/v1`) also supports tools. Which exact models support tools changes as new releases land — check the current Tools list at <a href="https://ollama.com/search?c=tools">ollama.com/search?c=tools</a>.</VerifyNote>
2. **The tool-calling loop.** The heart of the agent: send the conversation to the model, see if it asked to call a tool, run that tool, append the result, and repeat. When the model answers without requesting a tool, the loop ends.
3. **Tools.** Plain functions you expose to the model — search the web, read a file, run a shell command, query a database, hit an API. Each tool has a name, a description, and a typed input schema so the model knows when and how to use it.
4. **A guardrail / stop condition.** Non-negotiable for autonomy. At minimum a **max-step cap** so the loop can't run forever, plus — for anything that writes, deletes, spends, or sends — an **approval gate** or a sandbox. Without this you don't have an agent, you have an infinite loop with file access.

The loop in step 2 is genuinely small. Here it is in Python pseudocode against a local Ollama endpoint:

<PromptCard title="A minimal local agent loop (Python pseudocode, points at local Ollama)">{`from openai import OpenAI

# Point the OpenAI client at your LOCAL Ollama endpoint — nothing leaves the machine
client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

tools = [{
    "type": "function",
    "function": {
        "name": "read_file",
        "description": "Read a UTF-8 text file and return its contents",
        "parameters": {
            "type": "object",
            "properties": {"path": {"type": "string"}},
            "required": ["path"],
        },
    },
}]

def run_tool(name, args):
    if name == "read_file":
        # GUARDRAIL: only allow reads inside a sandboxed directory
        return safe_read(args["path"])
    raise ValueError(f"unknown tool: {name}")

messages = [{"role": "user", "content": "Summarize ./notes/today.md"}]

for step in range(8):                       # GUARDRAIL: hard step cap
    resp = client.chat.completions.create(
        model="llama3.1", messages=messages, tools=tools,
    )
    msg = resp.choices[0].message
    messages.append(msg)

    if not msg.tool_calls:                  # STOP: model answered, we're done
        print(msg.content)
        break

    for call in msg.tool_calls:
        result = run_tool(call.function.name, json.loads(call.function.arguments))
        messages.append({
            "role": "tool", "tool_call_id": call.id, "content": str(result),
        })
else:
    print("Stopped: hit the step cap without finishing.")`}</PromptCard>

That is the whole pattern. Frameworks add memory, retries, multi-agent orchestration, tracing, and structured state on top — but every one of them is a more robust version of this loop.

## Which local models suit agentic / tool-use work

Not every open-weight model can drive an agent. The bar is **reliable tool calling**: the model has to emit well-formed tool requests consistently, pick the right tool, and not hallucinate arguments. Two filters when choosing:

- **It must be a tool-capable model.** Ollama tags these — browse the [Tools category](https://ollama.com/search?c=tools) for the current list rather than assuming. Models commonly cited for solid local tool use include the Qwen and Llama instruction-tuned families; the exact best pick moves quarter to quarter.
- **It must fit your hardware with room for context.** Agent loops accumulate long message histories (every tool result is appended), so you need both the weights *and* a generous context window in memory. A smaller model that comfortably fits and runs fast often beats a larger one that swaps to disk and stalls mid-loop.

<VerifyNote lastVerified="2026-12-22" source="https://ollama.com/search?c=tools">
Specific model names and their tool-calling reliability change fast as new open-weight releases land. Treat any named model (Llama, Qwen, Mistral, etc.) as perishable — verify against Ollama's current Tools category and a quick eval of your own before committing. For a fuller look at the open-model landscape see <a href="/docs/models/deepseek-qwen-open-models">DeepSeek &amp; Qwen open models</a>.
</VerifyNote>

The decisive move is not reading benchmarks — it's running a small [eval](/docs/power-user/evals) of *your* task against two or three candidate models. A model that tops a leaderboard can still be unreliable at the specific tools your agent needs. Measure on your own loop.

## Frameworks that run locally

You can hand-roll the loop above, and for a first agent that's a great way to learn. For anything real, a framework gives you retries, memory, multi-agent coordination, and tracing. The key fact: the popular agent frameworks are **model-agnostic** — they don't care whether the model is in the cloud or on `localhost`, as long as you point them at the right endpoint.

- **[LangGraph](https://github.com/langchain-ai/langgraph)** — a low-level orchestration framework for stateful agents (durable execution, persistence, human-in-the-loop). Model-agnostic; wire it to a local model via the LangChain Ollama integration with no workarounds. Good when you need explicit control over the agent's state graph.
- **[CrewAI](https://docs.crewai.com/en/learn/llm-connections)** — a higher-level framework for orchestrating one or more role-based agents ("crews"). Model-agnostic via LiteLLM; point an agent at a local model with `LLM(model="ollama/llama3.1", base_url="http://localhost:11434")`. Good when you want to compose multiple cooperating agents quickly.
- **[OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)** — a lightweight multi-agent framework. Despite the name it's **provider-agnostic**: via its [LiteLLM integration](https://openai.github.io/openai-agents-python/models/#third-party-adapters) you can point it at a local Ollama model instead of an OpenAI one. Good when you want OpenAI's agent ergonomics on a local backend.

<VerifyNote lastVerified="2026-12-22" source="https://openai.github.io/openai-agents-python/models/#third-party-adapters">
All three frameworks ran local open-weight models at the verification date — LangGraph and CrewAI natively, the OpenAI Agents SDK via its LiteLLM adapter. Adapter status, install extras, and exact config (model-name prefixes, base URLs) change between releases. Confirm against each project's current docs before building. For a broader comparison of these and other frameworks see <a href="/docs/models/open-source-agent-frameworks">Open-source agent frameworks</a>.
</VerifyNote>

Pick one framework and learn it well rather than sampling all three. The concepts (agents, tools, loops, state) transfer; the APIs are details.

## Build your first local agent

A realistic path goes from "no loop at all" to "guarded autonomous loop" in deliberate steps. Don't skip to step 4 — most of the failures people hit with local agents come from giving a weak model too much rope too early.

<Steps items={[
  {title: "Get a tool-capable model running locally", body: "Install Ollama (see Run models locally), then pull a model tagged for tools, e.g. ollama pull llama3.1. Confirm it serves on http://localhost:11434 and that ollama list shows it. No agent yet — just a model you can call."},
  {title: "Make ONE tool call work (no loop)", body: "Send a single request with one tool defined (e.g. a get_time or read_file function) and check the model actually returns a well-formed tool call with valid arguments. If a model can't reliably do one clean tool call, it won't survive a loop — switch models now, not later."},
  {title: "Wrap it in a bounded loop", body: "Add the run-execute-feed-back loop from the PromptCard above, with a hard max-step cap (start at 6–8). Give it a small, well-scoped task with read-only tools. Watch every step print so you can see the model's reasoning and catch it looping or misusing a tool."},
  {title: "Add guardrails before any write/destructive tool", body: "Only now introduce tools that change state (write a file, run a command, call an API that costs money). Gate each behind an approval prompt or run them in a sandbox/container, and add a budget or wall-clock cap. Test the failure modes deliberately: feed it a task it can't finish and confirm it stops cleanly."},
  {title: "Graduate to a framework (optional)", body: "Once the hand-rolled loop works, port it to LangGraph, CrewAI, or the OpenAI Agents SDK pointed at your local endpoint. You get retries, memory, and multi-agent orchestration for free — and the model stays exactly where it is, on your machine."},
]} />

<Callout type="warning" items={["A local agent with tools can still take real actions — sandbox it, require approval for destructive steps, and cap its loops/budget."]} />

## Check yourself

<Quiz title="Check yourself" questions={[
  {
    q: "What is the single most important reason teams build agents that run locally rather than against a cloud API?",
    options: [
      "Local models are smarter at long-horizon reasoning than frontier models",
      "Privacy/control — prompts, tool inputs, and outputs never leave the machine",
      "Local agents don't need a stop condition or guardrails",
      "Frameworks like LangGraph only run locally"
    ],
    answer: 1,
    explain: "Privacy is the defining advantage: data physically can't reach a third party. Local models are generally weaker at hard reasoning, still need guardrails, and the frameworks are model-agnostic (they run cloud or local)."
  },
  {
    q: "Which four parts make up the minimal local-agent architecture?",
    options: [
      "A GPU, a database, a web server, and a frontend",
      "A local tool-capable model, a tool-calling loop, tools, and a guardrail/stop condition",
      "A cloud API key, a vector store, a prompt template, and a cron job",
      "Three cooperating agents and a supervisor"
    ],
    answer: 1,
    explain: "Stripped down, an agent is: a model that can request tools, a loop that runs those requests and feeds results back, the tools themselves, and a guardrail (step/budget cap, approval gate) that bounds the loop."
  },
  {
    q: "What does it mean that LangGraph, CrewAI, and the OpenAI Agents SDK are 'model-agnostic' for local use?",
    options: [
      "They include their own built-in local model",
      "They can be pointed at a local endpoint (e.g. Ollama's OpenAI-compatible /v1) instead of a cloud model",
      "They only work with OpenAI models",
      "They require rewriting your agent for each model"
    ],
    answer: 1,
    explain: "Model-agnostic means the framework doesn't care where the model lives — you point it at a local endpoint. The OpenAI Agents SDK reaches local models via its LiteLLM adapter; LangGraph and CrewAI do it natively."
  },
  {
    q: "You're building your first local agent. What should you do BEFORE adding any tool that writes files or runs commands?",
    options: [
      "Remove the step cap so it can finish complex tasks",
      "Confirm one clean read-only tool call works, run a bounded loop, then gate destructive tools behind approval/sandbox + a budget cap",
      "Switch to the largest model available regardless of hardware",
      "Give it internet access and let it iterate freely"
    ],
    answer: 1,
    explain: "Build up: prove one tool call, then a bounded read-only loop, and only then introduce state-changing tools — behind approval gates or a sandbox, with step and budget caps. Removing limits or going wide early is exactly how local agents cause real damage."
  }
]} />

<Flashcards cards={[
  { front: "What is a 'local AI agent'?", back: "An autonomous loop running entirely on your own hardware: an open-weight model (via Ollama/LM Studio) decides actions, calls tools, reads results, and repeats until done — with no data leaving the machine and no per-call cost." },
  { front: "The four parts of the minimal agent architecture", back: "1) A local tool-capable model, 2) a tool-calling loop (run request → feed result back), 3) tools (your functions), 4) a guardrail/stop condition (step cap, budget, approval gate)." },
  { front: "What lets any OpenAI-format framework drive a local model?", back: "Ollama exposes an OpenAI-compatible endpoint at http://localhost:11434/v1 that supports tool calling, so frameworks point their OpenAI client there instead of at the cloud." },
  { front: "Biggest honest trade-off of local agents", back: "The capability gap in reasoning/long-horizon planning: a laptop-sized model (~1B–14B) is markedly weaker than a frontier model, and you own all reliability and safety yourself." },
  { front: "How to pick a local model for agentic work", back: "Require reliable tool calling (use Ollama's Tools category), make sure it fits your hardware with room for a growing context, then run a small eval of YOUR task across 2–3 candidates rather than trusting leaderboards." },
  { front: "Three frameworks that run agents on a local model", back: "LangGraph and CrewAI (model-agnostic, native Ollama support) and the OpenAI Agents SDK (provider-agnostic via its LiteLLM adapter) — all can point at a local endpoint." }
]} />

<Callout type="takeaways" items={[
  "A local agent is the standard tool-use loop with the cloud model swapped for an open-weight model on your machine — private, offline, and free to iterate.",
  "Minimal architecture = local tool-capable model + tool-calling loop + tools + a guardrail/stop condition. The loop itself is tiny.",
  "Ollama's OpenAI-compatible endpoint (/v1) supports tool calling, so any OpenAI-format framework can drive a local model.",
  "LangGraph, CrewAI, and the OpenAI Agents SDK are model-agnostic — point them at a local endpoint instead of the cloud.",
  "Pick a tool-capable model that fits your hardware, then decide with a small eval of your own task — not a leaderboard.",
  "Be honest about the capability gap and own the safety: cap loops and budget, sandbox tools, and require approval for anything destructive.",
  "Start simple: one clean tool call → bounded read-only loop → guarded destructive tools → (optionally) a framework."
]} />

## Sources & further reading

- [Ollama — Tool support (blog)](https://ollama.com/blog/tool-support)
- [Ollama — Tool calling documentation](https://docs.ollama.com/capabilities/tool-calling)
- [Ollama — Tool-capable models (Tools category)](https://ollama.com/search?c=tools)
- [Ollama library](https://ollama.com/library)
- [LangGraph (GitHub — langchain-ai/langgraph)](https://github.com/langchain-ai/langgraph)
- [LangGraph overview — LangChain docs](https://docs.langchain.com/oss/python/langgraph/overview)
- [CrewAI — Connect to any LLM (incl. Ollama)](https://docs.crewai.com/en/learn/llm-connections)
- [OpenAI Agents SDK — documentation](https://openai.github.io/openai-agents-python/)
- [OpenAI Agents SDK — LiteLLM integration (non-OpenAI / local models)](https://openai.github.io/openai-agents-python/models/#third-party-adapters)


## Next

- [Claude + Local Models: Hybrid Patterns](/docs/models/claude-plus-local-models)
