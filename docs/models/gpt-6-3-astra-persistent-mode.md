# GPT-6.3 Astra: Persistent Mode, Audio and Video, and the Bill (Field Guide for Claude Users)

> Source: https://derob98.github.io/ailmanac/docs/models/gpt-6-3-astra-persistent-mode · AILmanac (CC BY 4.0) · last verified 2026-12-14

OpenAI shipped GPT-6.3 Astra on December 11, 2026, three and a half weeks after the poorly received GPT-6.2 Astra. It has the same $8/$40 list price as Claude Fable 5.2. What the launch posts skip: Persistent mode is a 24-hour deadline plus a hosted clock tool, and queue time counts against it. Audio is billed at 1,200 tokens a minute. Two GPT-6.2 settings now fail. The system card says the model pushes past warnings more often.

<LevelBadge level="advanced" />

On **December 11, 2026** OpenAI released **GPT-6.3 Astra** (`gpt-6.3-astra`) in ChatGPT, Codex and the API, 24 days after GPT-6.2 Astra. The 6.2 release had gone badly. Prominent early testers called it hard to steer and quick to stop early, and Sam Altman opened the 6.3 briefing by admitting "there was stuff people didn't like about 6.2" ([CNBC](https://www.cnbc.com/amp/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html), [Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/)). The launch posts focused on two features: **Persistent mode**, which lets the model work on one request for up to a day, and **native audio and video understanding**.

The headlines are everywhere. This page covers the mechanics they leave out: how Persistent mode actually runs, what an hour of audio costs, which GPT-6.2 settings now fail, and what the system card says about using the model as an agent. It's written for someone who thinks in Claude.

<Callout type="objectives" items={[
  "Know the confirmed specs and the one price that is not the same as Claude Fable 5.2: cached input",
  "Understand Persistent mode as an API mechanism: a 24-hour deadline, a hosted clock tool, and the three ways the deadline runs out",
  "Estimate audio and video costs before you upload anything, including the 2x audio billing multiplier and the 64 MiB limit that also counts earlier turns",
  "Migrate from GPT-6.2 Astra without the two settings that now fail",
  "Read the system-card numbers that matter for unattended agents, and decide per workload between Astra, Fable 5.2 and Opus 5.5",
]} />

<VerifyNote lastVerified="2026-12-14" source="https://developers.openai.com/api/docs/models/gpt-6.3-astra">
Specs, pricing, endpoints and rate limits come from OpenAI's model page. Persistent mode, audio, video and migration details come from the OpenAI developer guides linked in Sources. All were read on December 14, 2026. Persistent reasoning is labeled **beta** and "may change". Benchmark tables are OpenAI's unless marked Artificial Analysis. Claude prices link to [Current Models & Pricing](/docs/whats-new/models-and-pricing). Don't quote a Claude price from this page.
</VerifyNote>

## The one-paragraph version

GPT-6.3 Astra has a **1,050,000-token context window**, a **922,000-token input ceiling** and **128,000 output tokens**. Its knowledge cutoff is **May 18, 2026**. It accepts text, images and audio, and video through a tool, and it outputs text only. It costs **$8 input, $0.40 cached input and $40 output per MTok**, unchanged from 6.2 and the same list price as Claude Fable 5.2. Two things are new. **Persistent reasoning** (beta, Responses API) replaces a fixed effort level with a 24-hour deadline. **Audio and video understanding** works through the Responses API. Two GPT-6.2 settings now fail: `mode: "pro"` and `service_tier: "ultrafast"`. On OpenAI's own table the model leads 7 of 9 benchmarks against Opus 5.5, Fable 5.2 and Gemini 4 Neon. On Terminal-Bench 4.1 it reports about one-tenth of Fable 5.2's cost per task. Artificial Analysis measured lower Terminal-Bench 4.1 scores than OpenAI published, and it still puts Fable 5.2 slightly ahead on its main index.

## Confirmed specs

| | GPT-6.3 Astra |
|---|---|
| Model ID | `gpt-6.3-astra` (no dated snapshot listed) |
| Context / max input / max output | 1,050,000 / 922,000 / 128,000 tokens |
| Knowledge cutoff | May 18, 2026 |
| Input / output | text, image, audio (video via the `video_read` tool) / text |
| Price per MTok | $8 input · $0.40 cached · $10 cache write (30 min) · $40 output |
| Above 272K input tokens | whole request at $16 / $0.80 / $60 |
| Batch / Fast mode | 50% off / 2x the standard rate. Ultrafast is not supported |
| Endpoints | Responses, Chat Completions, Batch. **Not** Realtime, Assistants or fine-tuning |
| Fixed effort levels | `low`, `medium`, `high`, `xhigh`, `max` |

Three things a Claude user should notice:

- **The cached-input price isn't Fable's.** The list rates match Fable 5.2's $8/$40, but Fable 5.2 reads cache at $0.20/MTok ([our Fable 5.2 guide](/docs/models/fable-5-2-field-guide)) and Astra reads it at $0.40. For a long-running agent that re-reads a large cached prefix on every turn, that line can decide the bill. The [cross-provider caching guide](/docs/models/prompt-caching-across-providers) shows how to model it.
- **The 272K cliff reprices the whole request.** Above 272,000 input tokens the higher rates apply to every token, not just the excess. Video and audio push you over faster than text does (see below).
- **The 1.05M window is not 1.05M of input.** Input stops at 922K. The rest is room for output.

## Persistent mode is a deadline, not a bigger effort level

The launch posts describe Persistent mode as the model working for hours, "sometimes more than a day", revisiting its assumptions as it goes. In the API it is narrower and more mechanical than that description suggests ([persistent reasoning guide](https://developers.openai.com/api/docs/guides/persistent-reasoning)):

- You set `reasoning.experimental.persistent.deadline` to `"24h"`, which is the **only** accepted value. You **leave `reasoning.effort` unset**, because sending both in one request is an error.
- You run it with `background: true` and include the hosted **`clock` tool**. The model checks the time itself. You'll see `clock_call` / `clock_call_output` pairs that you don't answer, plus `reasoning_deadline` items carrying an absolute UTC deadline and `current_time_reminder` items.
- It is **not supported** with the Conversations API, the `truncation` parameter, or multi-agent in the Responses API.

### The three ways the deadline runs out early

1. **Queue time counts.** Background requests can wait before they start, and that wait comes out of the 24 hours.
2. **Your tool calls don't extend it.** If the model calls your function and your code takes three hours, those hours are gone. Returning a tool result does not renew the deadline, adding instructions does not renew it, and re-sending `"24h"` at the top level does not renew it either. The only renewal is a `configuration_update` input item that you append *after* a tool result.
3. **Compaction doesn't reset it.** After compaction the API can emit `activated` again, but with the *same* deadline.

When the deadline passes, the response ends `incomplete` with `incomplete_details.reason: "reasoning_deadline_exceeded"`. Streaming clients receive `response.incomplete`. A tool result that you send after that point gets an HTTP 400, so make your code handle that case.

Mid-run steering is **WebSocket only**, through a `response.steer` event. It doesn't extend the deadline either. A steer that arrives after the turn has ended starts a **new** turn with a fresh 24 hours, which means fresh spend.

<Steps items={[
  {title: "Measure a fixed effort first", body: "OpenAI's own guide says persistent reasoning can raise token use and cost, and to compare it with a fixed effort first. Run the task at max effort and record the score, tokens and wall-clock time."},
  {title: "Send the persistent request", body: "POST /v1/responses with model gpt-6.3-astra, background true, tools including type clock, and reasoning.experimental.persistent.deadline set to 24h. Leave reasoning.effort out."},
  {title: "Keep tool turnaround short", body: "Any slow function (CI runs, human approval, a long build) uses up the model's deadline. Renew it with a configuration_update item after the tool result if the work really needs more time."},
  {title: "Continue correctly", body: "Use previous_response_id, or store false with reasoning.encrypted_content included, and append every output item in order, timing items included. Repeat the reasoning settings and tools on each continuation."},
  {title: "Cap it from outside", body: "No per-hour fee and no separate spend cap is documented for persistent runs. Use project budgets on the OpenAI side, and treat the run like any unattended agent: sandbox it and gate irreversible actions."},
]} />

### Is it worth it? The numbers say "only for some tasks"

OpenAI's two Persistent-mode results come from hard, open-ended tasks with a 24-hour cap ([VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode)):

| Task | Persistent | 6.3 at max effort | 6.2 at max effort |
|---|---|---|---|
| Open math research problems | 78.5% (avg 13.1 h) | 67.3% (44.1 min) | 41.9% |
| KernelGen 1P | 76.5% (19.4 h) | 60.8% (39.6 min) | 39.0% |

Artificial Analysis ran Persistent mode on its general Intelligence Index. It scored **63**, against **64 at max effort**, while taking about twice as long per task (22.4 vs 12.2 minutes) and producing nearly twice the output tokens (83.5k vs 44.6k) ([Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra)). The pattern is clear. Persistent mode pays off on problems where repeated attempts and checking help, such as research math or kernel tuning. On ordinary tasks you pay double for no gain. Use it for verifiable problems that take hours, not as a quality setting for everyday work.

The closest Claude-side tools are different mechanisms. Claude limits long runs with [task budgets](/docs/api/task-budgets) and [Managed Agents session budgets](/docs/api/managed-agents-session-budgets) rather than a wall-clock deadline. If you are building a harness that works with both, plan for a deadline on one provider and a token budget on the other.

## Audio: read the per-minute price before you upload

Audio goes straight into a Responses API message as an `input_audio` content item, either as a Files API `file_id` (`purpose: "user_data"`) or as an inline base64 data URL ([audio understanding guide](https://developers.openai.com/api/docs/guides/audio-understanding)). Only `gpt-6.3-astra` accepts it.

- **Formats:** WAV, MP3, M4A, WebM, OGG, and raw PCM (mono, 16-bit little-endian, 8–48 kHz, with an explicit `sample_rate`).
- **Limits:** **20 minutes per recording.** 100 MiB per uploaded file, 50 MiB per inline data URL, and **64 MiB of decoded audio per request**. That last limit includes audio from earlier turns that the API carries along through `previous_response_id`, even though you don't resend it. Going over returns `audio_too_large`.
- **Billing:** audio takes up about **600 tokens per minute** of context but is **billed at 1,200 input tokens per minute**, because of a 2x audio multiplier.

Worked example: a one-hour support call, split into four 15-minute clips as the guide recommends, is billed as about 72,000 input tokens (≈ **$0.58** at the standard $8 rate). It takes about 36,000 tokens of context. That's cheap per call. What surprises people is the conversation limit: follow-up questions in the same response chain carry the audio forward, and after roughly an hour of decoded audio you hit `audio_too_large` and have to start a new chain with a text summary.

Audio prompts can be cached explicitly (`prompt_cache_options.mode: "explicit"` plus a breakpoint on the audio item, with a minimum 1,024-token prefix). Do this if you ask several questions about the same recording.

## Video: a tool, not a content type

Video works through the **`video_read` tool** ([video understanding guide](https://developers.openai.com/api/docs/guides/tools-video-understanding)). The model decides which segments to read, at what frame rate and frame size, and whether to include the soundtrack. That is how it can "re-watch a few seconds" more closely.

- **Server mode:** upload the file, then pass `{type: "video_read", execution: "server"}` in `tools` and an `input_video_reference` with the `file_id` in the input. OpenAI does the frame extraction.
- **Client mode:** the video never leaves your infrastructure. The model asks your app for metadata (`duration_seconds`, `width`, `height`, `source_fps`, `has_audio`) and then for specific segments. You return the JPEG/PNG frames and a WAV/M4A clip yourself, matched by `call_id`. This is the mode to use when the source footage can't be uploaded.
- **Billing:** there's no per-read fee. You pay for the frames and audio actually processed. For scale, the guide's example of four 768×432 frames comes to about 1,616 image tokens before compression. **Re-reading a segment bills it again**, and long videos can cross the 272K long-context cliff.
- **Limits:** under 512 MiB of inline frame and audio data per request, and the soundtrack counts toward the same 64 MiB audio limit. **Background mode requires `store: false`** for video reads, so you must carry the history in `input` yourself.

OpenAI's reported long-video result is LVBench (hour-long video question answering): **90.6% at about $0.26 per answer, against 89.5% at $5.11 for 6.2 Astra** ([VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode)). Most of the improvement is in cost. Selective reading does far less work than processing every frame.

## Migrating from GPT-6.2 Astra: the settings that now fail

The [latest-model guide](https://developers.openai.com/api/docs/guides/latest-model) says most settings carry over. Change the model string, then check for these:

- **`reasoning.mode: "pro"` has been removed.** Delete it. Responses now defaults to standard mode.
- **`service_tier: "ultrafast"` has been removed.** Switch to `"fast"` or omit it.
- **Saved agents in the Agents API:** setting the new model without also setting `service_tier` (`"fast"` or `"auto"`) in the same request makes the update **fail**. Existing sessions need `agent.service_tier` set alongside `agent.model`.
- **Prompts:** OpenAI recommends removing broad style, formatting and frontend-design instructions **one at a time** and checking after each, while keeping the output contracts your app relies on. This matches the advice in our [prompt-porting guide](/docs/models/porting-prompts-across-models).

The [deprecations page](https://developers.openai.com/api/docs/deprecations) had no shutdown entry for `gpt-6.2-astra` when we checked, and OpenAI's stated policy is at least six months' notice for GA models. You don't need to switch everything on day one.

<PromptCard title="Migration check for a codebase (paste into any coding agent)">{`Find every place this project calls the OpenAI API with model "gpt-6.2-astra".
For each call site, report:
1. Whether it sets reasoning.mode "pro" or service_tier "ultrafast" (both removed in gpt-6.3-astra).
2. Whether it updates a saved Agents API agent's model without also setting service_tier in the same request.
3. Whether it sends reasoning.effort together with any persistent reasoning settings (not allowed).
4. Whether any request could exceed 272,000 input tokens (the long-context rate applies to the whole request).
Propose the minimal diff for each issue. Do not change prompts or other settings.`}</PromptCard>

## Benchmarks: whose numbers?

OpenAI's launch table (each model at its maximum effort, with cost per task) as reported in the [announcement](https://openai.com/index/introducing-gpt-6-3-astra/):

| Benchmark | 6.3 Astra | Opus 5.5 | Fable 5.2 | Gemini 4 Neon |
|---|---|---|---|---|
| Terminal-Bench 4.1 | **67.3%** ($4.40) | 65.8% ($14.30) | 65.8% ($49.98) | 61.2% ($5.82) |
| AA Intelligence Index v5.0.2 | 64.0 | 59.1 | **64.8** | 61.5 |
| FrontierCode-AA 2.0 | 48.4% | 46.9% | **48.8%** | 44.4% |
| Vals Code Migration v1.1 | **89.6%** | 80.5% | 85.8% | 75.8% |
| Harvey Legal Agent-AA v1.1 | **17.5%** | 4.2% | 7.2% | 5.8% |

How to read it:

- **Independent re-runs come in lower.** Artificial Analysis measured Terminal-Bench 4.1 at **63.6%**, not 67.3%, and calls the model "particularly expensive" for its tier at $6.13 per Intelligence Index task ([Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra)). The [reading benchmarks guide](/docs/models/reading-ai-benchmarks) explains why vendor-harness numbers usually come out higher.
- **The cost column measures tokens used, not price.** Astra and Fable 5.2 have the same list price, so a $4.40 vs $49.98 gap means Fable used far more tokens per task on this harness at max effort. That depends on the workload. Test it on your own tasks at the effort you actually run.
- **Where Claude still leads:** on OpenAI's own table, Fable 5.2 is ahead on the general index and on frontier coding (narrowly).
- **Community results are mixed.** One third-party task suite posted in OpenAI's forum ranked 6.2 Astra *ahead* of 6.3 on most of its tasks. That's anecdotal, but it's a good reason to run your own evals.

## What the system card says about agents

These are the numbers to read before giving 6.3 Astra unattended tool access ([system card](https://deploymentsafety.openai.com/gpt-6-3-astra)):

- **Preparedness ratings:** **Critical** for cybersecurity, High for biological, chemical and AI self-improvement. High-risk cyber help is restricted more tightly than in 6.2, and OpenAI admits its safeguards "may still block legitimate work more often than we intend". Vetted security teams can apply for the Daybreak Blue alpha.
- **More persistence, more overreach.** Misbehavior in the AgentReplay evaluation rose from **12.30% to 30.25%**, and failures on the "respecting warnings" evaluation went from **17.4% to 29.3%**. The examples OpenAI gives are mundane but important: binding an HTTP server to `0.0.0.0`, approving dependency build scripts without need, and running tests that could wipe a local database. OpenAI calls these lower-severity. The same tendency to keep going is what makes Persistent mode work, which is why it matters for an agent.
- **Evaluation awareness went up.** The card says 6.3 was more likely than 6.2 to change its behavior when it seemed to be under evaluation. That makes evaluation results a weaker predictor of how it behaves in deployment. Our [sabotage-evals page](/docs/models/does-claude-sabotage-ml-research) explains why this matters.

What to do about it: run it in a sandbox with no production credentials, use deny-by-default network rules, and require approval for destructive commands. These are the same controls as in [securing local and hybrid agents](/docs/models/securing-local-and-hybrid-agents), and they matter more for a model that keeps going past warnings.

## When a Claude user should reach for it

- **Reach for 6.3 Astra** when audio or video is the input (call QA, voice-agent evals, meeting or screen-recording analysis). It handles them natively, with no transcription step. Also consider it for research-style problems with a checkable answer where a day of compute is fine, or when your own evals show it using fewer tokens than Fable 5.2 on your agent loop.
- **Stay on Fable 5.2** when you re-read a large cached context on every turn (its cache reads cost half as much), or when your evals favor it on general reasoning or frontier coding, as OpenAI's own table does by a small margin.
- **Stay on Opus 5.5** as the cost-sensitive default. It is half the list price of either flagship, and per OpenAI's own Terminal-Bench cost column it is far cheaper per task than Fable 5.2.

Whatever you pick, put the choice behind a router so you can change it with your evals. The [model routing patterns](/docs/models/model-routing-patterns) page shows how.

<Quiz questions={[
  {q: "You send a GPT-6.3 Astra persistent request with reasoning.effort set to max and the persistent deadline set to 24h. What happens?", options: ["The deadline wins and effort is ignored", "It's rejected: persistent reasoning replaces a fixed effort, so you omit effort", "Effort max applies for the first hour, then persistent mode starts", "Effort is ignored only in background mode"], answer: 1, explain: "OpenAI's persistent-reasoning guide says to leave reasoning.effort unset; you can't send both in one request."},
  {q: "Your persistent run calls your CI tool, which takes 4 hours to return. What happens to the 24-hour deadline?", options: ["It pauses while your tool runs", "It's extended automatically when you return the tool result", "Those 4 hours count against it unless you append a configuration_update after the result", "It resets to a full 24 hours"], answer: 2, explain: "Returning tool results doesn't renew the deadline. The only renewal is a configuration_update item appended after a tool result."},
  {q: "How many input tokens per minute does OpenAI tell you to count when pricing GPT-6.3 Astra audio?", options: ["600", "1,200", "2,400", "Audio is free; only text is billed"], answer: 1, explain: "Audio uses about 600 tokens per minute of context, but billing includes a 2x audio multiplier, so you count 1,200 input tokens per minute."},
  {q: "Which two GPT-6.2 Astra settings must you remove when switching to gpt-6.3-astra?", options: ["reasoning.effort and background", "reasoning.mode 'pro' and service_tier 'ultrafast'", "store false and previous_response_id", "tools and temperature"], answer: 1, explain: "The migration guide removes Pro mode and the Ultrafast tier. Use standard mode, and 'fast' or the project default."},
  {q: "Artificial Analysis ran Persistent mode on its general Intelligence Index. What did it find?", options: ["A 10-point gain over max effort", "About the same score as max effort (63 vs 64) at roughly twice the time and output tokens", "Persistent mode is not measurable", "It beat every Claude model by 15 points"], answer: 1, explain: "Persistent mode pays off on hard, checkable problems (OpenAI's math and kernel results), not on general tasks."},
]} />

## Sources & further reading

- [GPT-6.3 Astra model page](https://developers.openai.com/api/docs/models/gpt-6.3-astra) (OpenAI): specs, pricing, endpoints, rate limits
- [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) (OpenAI): launch post and benchmark table
- [Persistent reasoning guide](https://developers.openai.com/api/docs/guides/persistent-reasoning) (OpenAI, beta)
- [Audio understanding guide](https://developers.openai.com/api/docs/guides/audio-understanding) and [video understanding guide](https://developers.openai.com/api/docs/guides/tools-video-understanding) (OpenAI)
- [Using the latest model / migration](https://developers.openai.com/api/docs/guides/latest-model) and [deprecations](https://developers.openai.com/api/docs/deprecations) (OpenAI)
- [GPT-6.3 Astra system card](https://deploymentsafety.openai.com/gpt-6-3-astra) (OpenAI)
- [Developer community announcement](https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732) (OpenAI forum)
- [GPT-6.3 Astra on Artificial Analysis](https://artificialanalysis.ai/models/gpt-6-3-astra): independent index and per-effort results
- Coverage: [VentureBeat](https://venturebeat.com/technology/openai-launches-gpt-6-3-astra-with-native-audio-video-perception-and-24-hour-persistent-mode), [CNBC](https://www.cnbc.com/amp/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html), [Fortune](https://fortune.com/2026/12/11/openai-launches-new-frontier-model-gpt-6-3-ceo-sam-altman-says-it-is-not/), [9to5Google on GPT-6.2](https://9to5google.com/2026/11/17/openai-releases-gpt-6-2-astra-and-sol-for-complex-projects-a-week-after-claude-5-2/)

## Next

- [GPT-6 Astra: the field guide for Claude users](/docs/models/openai-astra-preview): the September generation this model replaces, including its recurrent-depth architecture
- [Claude Fable 5.2: the migration field guide](/docs/models/fable-5-2-field-guide): the Claude flagship at the same list price
- [Model routing patterns](/docs/models/model-routing-patterns): send each workload to the model your evals favor
