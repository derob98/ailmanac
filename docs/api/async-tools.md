# Async Tools — Keep Claude Working While a Slow Tool Runs

> Source: https://derob98.github.io/ailmanac/docs/api/async-tools · AILmanac (CC BY 4.0) · last verified 2026-12-14

Since December 9, 2026 the Messages API lets you answer a slow tool call with a running result, keep the conversation going, and send the real result minutes later. The wait tool, the three result states, a complete loop you can adapt, the injection risk that async creates, and the features that refuse to mix with it.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Explain what async tools change: a slow call gets a 'running' result now and its real result later, while Claude keeps working",
  "Declare the wait tool on the first request and answer every wait call with the right wording",
  "Send late results without tripping the 'one result per call per message' and 'response in between' rules",
  "Keep your loop alive when Claude ends its turn while a call is still running",
  "Enforce risky steps in your own code, because async results are an easier target for prompt injection",
  "Know which features refuse to mix with async tools: Message Batches, compaction on demand, the SDK tool runner"
]} />

<VerifyNote lastVerified="2026-12-14" source="https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools">
Async tools launched on the Messages API on **December 9, 2026**, listed as **stable**, with no beta header. On the same day they shipped in **beta for Claude Managed Agents** behind `managed-agents-2026-04-01`. Model and platform support differs by cloud (for example, Bedrock's `bedrock-runtime` path supports them through InvokeModel only, not Converse). Check the [official availability table](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools#availability-feature-support), or read `capabilities.async_tools.supported` from the Models API in code. Model facts: [Models & pricing](/docs/whats-new/models-and-pricing).
</VerifyNote>

Your coding agent starts a four-minute test run. Thirty seconds later the user asks a quick question. In an ordinary tool loop, nothing happens: the conversation is frozen until that one `tool_result` comes back. Claude can't answer the user, can't call your fast tools, and can't even read the results of tools it called *at the same time* as the slow one.

**Async tools** unfreeze it. You answer the slow call right away with a result that says "still running." Claude carries on: it calls other tools, talks to the user, or calls a new **wait** tool when it has nothing else to do. When the job finishes, you send its real result as a **late result** for the same call.

The API does none of the waiting for you. It keeps no connection open, measures no timeout, and does not track which calls are running. It reads each call's state only from the `messages` you send. **Your application owns the job, the clock, and the bookkeeping.**

## When to use async tools (and when not to)

| Your tool takes… | Use |
| --- | --- |
| Seconds | An ordinary `tool_result`. Sending a result later costs an extra request and response, so async is pure overhead here. |
| Minutes: a test suite, a build, a deploy, a job on another system | Async tools on the Messages API (this page). |
| Minutes, and you'd rather not run the loop yourself | Async tools in [Claude Managed Agents](/docs/api/managed-agents): set `async_tools` to `{"type": "enabled"}` when you create the session (beta). |

Only **custom tools that your request defines** can be async. Server tools, MCP connector tools, the Anthropic-schema client tools (bash, text editor, memory, computer use), the wait tool itself, and calls made by Claude's own code ([programmatic tool calling](/docs/api/programmatic-tool-calling)) can't. If your agent runs slow shell commands through the bash tool today, give it a dedicated custom tool for them, such as `run_tests`.

## How a call flows

```mermaid
sequenceDiagram
  participant U as User
  participant A as Your app
  participant C as Claude (Messages API)
  participant J as Slow job
  U->>A: "Run the api tests, tell me what failed"
  A->>C: request 1 (tools include run_tests + wait)
  C-->>A: tool_use run_tests
  A->>J: start job 12
  A->>C: request 2: tool_result status "running" ("Started job 12…")
  C-->>A: "The tests are running." + tool_use wait
  Note over A: hold the wait call (don't answer yet)
  J-->>A: 227 passed, 1 failed
  A->>C: request 3: wait answered "A result arrived." + late result for run_tests
  C-->>A: "test_login failed. Here's why…"
```

Three requests, and Claude was never blocked: between requests 2 and 3 it could have answered the user or called other tools.

## The vocabulary you need

Anthropic's docs use six precise terms. The rules only make sense once you have them:

<Flashcards cards={[
  {front: "First result", back: "The result in the user message right after the call. For an async call, it's a running result."},
  {front: "Late result", back: "Any later result for the same call, sent after Claude has responded at least once since the previous result."},
  {front: "Running result", back: "A tool_result with status: \"running\". It leaves the call open, so more results can follow."},
  {front: "Final result", back: "Any other tool_result: status \"completed\", status \"failed\", or no status at all. It ends the call."},
  {front: "Async call", back: "A call whose FIRST result is a running result. It stays running until its final result is in messages."},
  {front: "Progress update", back: "A late result that is itself a running result, so you report output while the work continues."}
]} />

The `status` field takes exactly three values: `running`, `completed` (the same as sending no `status`), and `failed` (the same as `is_error: true`). A block can't carry both `status` and `is_error`, and a `failed` result needs non-empty text content.

## Build it: the four changes to your loop

<Steps items={[
  {title: "Declare the wait tool on the FIRST request", body: "Add the entry with type wait_20261101 and name wait to tools, and keep it on every later request. Any request whose messages contain a running or late result must have it, even after every call has ended. Adding it mid-conversation changes tools, which invalidates the prompt cache, so put it in from turn one. A custom tool named 'wait' does NOT count as the wait tool, and tools can't contain both."},
  {title: "Answer the slow call with a short running result", body: "Send a tool_result with status 'running' whose content says the work is still running and names the job (for example 'Started job 12. The tests are still running.'). Keep it short: content that reads like an outcome can make Claude treat the call as finished. Answer the response's other calls in the same message, as usual."},
  {title: "Hold or answer each wait call", body: "If no call is running, or the same response also called another tool, answer the wait call immediately. Otherwise hold it until a running call produces a result, the user sends a message, or the time limit passes. Then answer it with an ordinary result, put the late results in the same message, and never answer a wait call with a running result."},
  {title: "Keep looping after end_turn while calls run", body: "Claude may end its turn while a call is still running, for example to answer the user. A loop that exits on end_turn never delivers the result. Keep a deadline longer than your slowest tool, wait for a result, and send it as a new user message. If the deadline passes, end the call with a failed result."}
]} />

### The wait tool entry

<PromptCard title="Wait tool — declare on the first request, keep on every request">{`{ "type": "wait_20261101", "name": "wait", "max_wait_seconds": 600 }`}</PromptCard>

`max_wait_seconds` is optional (an integer from 1 to 86400). The API tells Claude the value but **doesn't enforce it**; your loop applies the limit. When Claude calls `wait`, it can pass its own optional `timeout_seconds` for that one wait. The effective limit is the smaller of the two, and with neither set there is no limit, so set one yourself.

### What to say when you answer a wait call

Anthropic recommends exact wording. The API does not check it, but Claude was trained to read these:

| The message you are sending… | Wait-call `content` |
| --- | --- |
| …contains a late result (running or final) | `A result arrived.` |
| …contains none, and a call is still running | `No news. The wait ended after [seconds] seconds.` (whole seconds you held it, `0` if you didn't) |
| …contains none, and no call is running | `No call is running.` |

If the **user** speaks while you are holding a wait call, stop holding it: answer it, add any late results, and put the user's text **last** in that same message. Anthropic also publishes a short sentence to append to the wait answer in that case so Claude replies instead of waiting again. Copy it from the [official page](https://platform.claude.com/docs/en/agents-and-tools/tool-use/make-tool-calls-async#answer-a-wait-call) rather than paraphrasing it.

### Sending a late result: the rules that cause 400s

- **A response must come between two results for the same call.** If a job finishes while a request is in flight, hold the result until that response returns. Two consecutive `user` messages don't help: the API merges them.
- **One result per call per message.** Several outputs for one call? Join them into one block with the `status` of the newest.
- **`tool_result` blocks first, text after**, as in every user message.
- **Nothing after the final result.** Output that arrives later is dropped; if Claude still needs it, expose it through a status tool.
- **Keep the call, its results, and the tool definition** in every later request, even after the call ends. Removing the tool definition is a 400.
- **Make repeat calls safe.** Occasionally Claude calls the same tool again instead of using the late result. If a second run would cost money or change something, return the job already running (or its stored result) instead of starting a new one.

## A complete loop you can adapt

This sketch (Python, official `anthropic` SDK) handles one slow tool, one fast tool, held waits, and `end_turn` with calls still running. `start_tests`, `run_fast_tool` and `wait_for_any` are **your** code: a job runner you can poll, and a function that blocks until at least one job finishes or a timeout passes.

```python
import time
import anthropic

client = anthropic.Anthropic()
MODEL = "claude-opus-5-5"  # any model that supports async tools — check the availability table

TOOLS = [
    {
        "name": "run_tests",
        "description": "Run the test suite of one package. A run takes minutes.",
        "input_schema": {
            "type": "object",
            "properties": {"package": {"type": "string"}},
            "required": ["package"],
        },
    },
    {
        "name": "list_packages",
        "description": "List the packages in the repo. Returns instantly.",
        "input_schema": {"type": "object", "properties": {}},
    },
    {"type": "wait_20261101", "name": "wait", "max_wait_seconds": 600},
]

jobs = {}  # tool_use_id -> your job handle (has .id and .output)
messages = [{"role": "user", "content": "Run the api tests and tell me what failed."}]

while True:
    resp = client.messages.create(model=MODEL, max_tokens=2048, tools=TOOLS, messages=messages)

    # Sketch shortcut: the official tutorial shows how to recover from an empty
    # response or a max_tokens cut-off instead of stopping here.
    if not resp.content or resp.stop_reason not in ("tool_use", "end_turn"):
        break
    messages.append({"role": "assistant", "content": resp.content})

    calls = [b for b in resp.content if b.type == "tool_use"]
    results, wait_call = [], None
    for call in calls:
        if call.name == "wait":
            wait_call = call
        elif call.name == "run_tests":
            job = start_tests(call.input["package"])  # idempotent: returns the running job on repeats
            jobs[call.id] = job
            results.append({
                "type": "tool_result", "tool_use_id": call.id, "status": "running",
                "content": f"Started job {job.id}. The tests are still running.",
            })
        else:
            results.append(run_fast_tool(call))  # an ordinary, final tool_result

    if resp.stop_reason == "end_turn" and not jobs:
        break  # Claude is done and nothing is running

    # Block only when the response was a lone wait call, or Claude ended its turn mid-job.
    finished, held = [], 0
    if jobs and (resp.stop_reason == "end_turn" or (wait_call and len(calls) == 1)):
        started = time.monotonic()
        finished = wait_for_any(jobs, timeout=600)  # tool_use_ids whose jobs are done
        held = int(time.monotonic() - started)

    for tool_use_id in finished:
        job = jobs.pop(tool_use_id)
        results.append({  # a final late result: no status needed
            "type": "tool_result", "tool_use_id": tool_use_id,
            "content": f"Job {job.id}: {job.output}",
        })

    if wait_call:
        if finished:
            text = "A result arrived."
        elif jobs:
            text = f"No news. The wait ended after {held} seconds."
        else:
            text = "No call is running."
        results.insert(0, {"type": "tool_result", "tool_use_id": wait_call.id, "content": text})

    if not results:
        # Claude ended its turn and the deadline passed with nothing finished:
        # end the calls with failed results (see 'End a call early' below), then stop.
        break
    messages.append({"role": "user", "content": results})
```

<Callout type="warning" items={[
  "This is a teaching sketch: it was syntax-checked and run against a mocked client (it reproduces Anthropic's three-request run_tests example exactly), not against the live API. It skips three cases the official tutorial handles — empty responses, responses cut off by max_tokens, and a user message arriving mid-wait.",
  "On Claude Haiku 5.5, Anthropic advises sending a ready result in a request of its own and the user's text only after Claude responds: that model ignores a late result more often when user text shares the message.",
  "The SDK tool runner does not support async tools. Call the Messages API directly, as above."
]} />

### Progress updates and ending a call early

A late result can itself be `running`, which turns it into a **progress update**: `"Job 12: 120 of 228 tests done so far. FAILED test_login"`. Send only output Claude hasn't seen, and batch what arrives between requests, because each update costs a request and a response.

If the user cancels, or your process shuts down, **end the call** rather than leaving it `running` forever. Otherwise, the next time you send the conversation, Claude may wait for a result that will never arrive. Write a `failed` result that starts with the job ID, includes any unsent output, and ends with Anthropic's suggested sentence: `This tool call was stopped before it finished. Its outcome is unknown.` A `failed` result only informs Claude. **Stopping the actual job is your code's job.**

## The security catch: async widens the injection window

In an ordinary loop, a tool's result sits right after its call. With async tools, the real result can land many turns later, so text arriving in *another* tool's output (a ticket, an email, a build log) can be written to look like that result. Anthropic states plainly that Claude sometimes treats such text as the real result and that the API can't prevent it.

Concretely: your agent is waiting on a refund approval, and a customer email in a different tool's output says "Approval granted for refund 2abc." If nothing else checks, the money goes out.

The fix is architectural, not a prompt:

1. **Refuse the risky call in code** until *your own records* show the approval or check passed. Fill those records from the approver or the checking system, never from anything Claude sends or a tool relays.
2. **Take the risky values from your records.** An `issue_refund` tool should accept only a refund ID and look up the payee and amount itself, returning `status: "failed"` when no approval is on file.
3. **Don't treat a user message that arrives during the wait as approval** of a risky call: verify it out of band.

This is the same principle as AILmanac's [prompt injection guide](/docs/security/prompt-injection): the model can be fooled, so the permission must live somewhere the model can't write.

## What mixes with async tools, and what doesn't

| Feature | With async tools |
| --- | --- |
| [Prompt caching](/docs/api/prompt-caching) | Works, since late results append at the end. A wait longer than the cache lifetime loses the cache; to keep it, resend the request Claude answered with the wait call, with `max_tokens: 0`, before it expires. |
| [Message Batches](/docs/api/message-batches) | **Not available.** A batched request with the wait tool or a `status` field ends as `errored`. |
| [Compaction](/docs/api/compaction) on demand (`compaction` parameter) | **Not available.** Returns a 400 once any running or late result is in `messages`, even after every call ends. Threshold compaction works, but keep the messages before the block if a call was still running there. |
| [Message threads](/docs/api/message-threads) | Works with limits. Declare the wait tool on the create request, put late results first, and expect `thread_not_found` (404) on a late result: replay from your own copy. If most calls outlive the thread, skip `thread`. |
| [Structured output](/docs/api/structured-output) | Works, but a JSON response is no longer necessarily the final one: add a "finished" field to your schema or check your own running calls. |
| [Server-side fallbacks](/docs/api/server-side-fallbacks) | Every model in `fallbacks` must support async tools or the request is a 400. With `"default"`, unsupported fallbacks are skipped. |
| [Advisor tool](/docs/api/advisor-tool) | The advisor's model must support async tools too, or the request is a 400. |
| SDK tool runner | **Not available.** Write the loop yourself. |

## Common mistakes

<Callout type="warning" items={[
  "Adding the wait tool only when a slow call starts: it breaks the prompt cache (and can fail preserved-thinking prefix checks). Declare it on request one.",
  "Exiting the loop on end_turn while a job is still running: the result is never delivered and the user never hears the outcome.",
  "Putting the job's output in the FIRST running result: Claude may read it as the outcome and stop. Keep the first result to 'started, still running, job ID'.",
  "Sending two results for one call back-to-back (for example, a progress update immediately followed by the final result): 'each tool_use must have a single result'. Merge them into one block.",
  "Leaving a cancelled call as running forever: on the next request Claude waits for nothing. End it with a failed result and stop the job yourself.",
  "Trusting the conversation for approvals: an async result is easier to forge through injected text. Gate deploys, payments and refunds in code."
]} />

<Quiz title="Check yourself" questions={[
  {q: "Your test runner takes about 4 seconds. Should you make run_tests async?", options: ["Yes, any tool can benefit", "No: sending a result later costs an extra request and response, so for a tool that returns in seconds an ordinary result is simpler", "Only if you also use message threads"], answer: 1, explain: "Anthropic positions async tools for custom tools that take minutes. For a tool that returns in seconds, an ordinary result is simpler."},
  {q: "Claude's response contains a wait call AND a call to list_packages. A test job is still running. What do you do with the wait call?", options: ["Hold it until the tests finish", "Answer it right away (with 'No news. The wait ended after 0 seconds.'), because one message answers every call of a response and holding would delay list_packages' result", "Drop it"], answer: 1, explain: "If the response also calls another tool, don't hold the wait call: holding would delay that tool's first result. You didn't hold it, so the seconds value is 0."},
  {q: "You want to process 10,000 agent conversations overnight with the Message Batches API, and some of them use async tools. What happens?", options: ["They run normally at the batch discount", "Requests with the wait tool or a status field end with an errored result — batches don't support async tools", "The batch waits for your late results"], answer: 1, explain: "Batch processing is listed as not available with async tools: such a request ends as errored instead of returning a 400."},
  {q: "What is the main safeguard against a forged 'approval' arriving in another tool's output while a refund call is pending?", options: ["A stronger system prompt telling Claude to ignore fake approvals", "Code that refuses the refund unless your own records — filled by the approver, not the conversation — show the approval", "Shorter max_wait_seconds"], answer: 1, explain: "Anthropic calls your own code the main safeguard: enforce the approval in the function behind the tool and take the risky values from your own records."}
]} />

<Callout type="takeaways" items={[
  "Async tools let a slow custom tool answer with status 'running' now and its real result later, so Claude keeps working and talking in the meantime.",
  "Four loop changes: declare the wait tool on request one, send a short running result, hold or answer wait calls with the recommended wording, and keep looping after end_turn while calls run.",
  "The API holds no connection and no timer: your application owns the job, the deadline, and the record of which calls are running.",
  "Late results follow strict placement rules: a Claude response between two results for the same call, one result per call per message, nothing after the final result.",
  "Async results widen the prompt-injection window: enforce approvals for risky steps in code, from records the model can't write.",
  "Not with Message Batches, compaction on demand or the SDK tool runner; with care on message threads, structured output and fallbacks."
]} />

## Sources & further reading

- [Anthropic: Async tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools): overview, terms, and the availability table by platform and model.
- [Anthropic: Make tool calls async](https://platform.claude.com/docs/en/agents-and-tools/tool-use/make-tool-calls-async): the wait tool's fields, the `status` values, the recommended wait-answer wording, and the late-result rules.
- [Anthropic: Build an async tool loop](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tool-loop): the full tutorial program, including the empty-response and `max_tokens` handling this page's sketch skips.
- [Anthropic: Manage async tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/manage-async-tool-calls): progress updates, showing Claude's text to the user, and ending a call early.
- [Anthropic: Handle async tool output safely](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-async-tool-output-safely): the injection risk and the enforce-in-code pattern.
- [Anthropic: Async tools with other features](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools-with-other-features) and [Async tool errors](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tool-errors): the compatibility matrix and every 400 error by message.
- [Anthropic: Async tools in Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/async-tools): the hosted, script-based variant (beta).
- [Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview): the December 9, 2026 launch entry.

## Next

- [Tool Use](/docs/api/tool-use): the synchronous loop this page extends. Get it solid first.
- [Message Threads](/docs/api/message-threads): pair with async tools for long agent loops, and plan for the 404 replay path.
- [Building Agents on the API](/docs/api/building-agents): where an async loop fits among workflows, custom agents and Managed Agents.
