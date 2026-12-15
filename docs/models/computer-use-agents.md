# Computer-Use Agents Compared

> Source: https://derob98.github.io/ailmanac/docs/models/computer-use-agents · AILmanac (CC BY 4.0) · last verified 2026-11-30

Claude, GPT and Gemini can all drive a screen now — but each exposes a different action space, coordinate contract and safety gate. What actually breaks, and how to build a loop that survives it.

<LevelBadge level="advanced" />

Every major lab now ships a model that can look at a screen and click on it. Anthropic's computer use tool, OpenAI's `computer` tool, and Google's `computer_use` tool all solve the same shape of problem — take a screenshot, decide an action, execute it, screenshot again — and all three are *wire-incompatible with each other in ways that are not obvious until your clicks start landing 40 pixels off*.

This page is the harness-level guide, not the leaderboard. The leaderboard changes monthly; the failure modes below have been the same since the first preview shipped.

:::caution[Related security reading]
When the screen an agent drives is a *browser*, the agent also lands above a boundary the web has relied on for 30 years — see [Agentic Browsers Break the Same-Origin Policy](/docs/security/agentic-browsers-same-origin) for the UW findings on Atlas, Comet, Gemini in Chrome and Claude for Chrome.
:::

:::tip[Related pattern]
For the *shared-login* variant — an agent that drives a real Chromium session with your cookies inherited, via [ego lite](/docs/models/browser-agents-shared-login) and its ego-browser skill — the loop above collapses into a JavaScript-per-turn model and the security posture inverts (the agent has your privileges by design).
:::

<Callout type="objectives" items={[
  "Understand the agent loop all three providers share — and the three places they diverge",
  "Fix the coordinate bug that breaks most first attempts (Retina, downscaling, and image size limits)",
  "Know each provider's safety gate, because it is part of the protocol, not an optional add-on",
  "Read OSWorld honestly: what the human baseline actually means",
  "Pick reasoning effort correctly — the cheapest setting is not the one you would guess",
]} />

<VerifyNote lastVerified="2026-11-30" source="https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool">
Model names, beta headers, pixel limits and benchmark scores in this space move fast. Anthropic's `computer_toolset_20260801` needs no beta header, while its earlier `computer_2025…` tool versions are still beta. The *mechanics* below are durable; re-check any specific number, header or model id against the provider docs linked in Sources before you ship.
</VerifyNote>

## The loop everyone shares

Strip away the branding and all three are the same state machine:

<Steps items={[
  {title: "Send the task plus a screenshot", body: "The model gets your instruction and an image of the current screen. Some providers also want the current URL or a short history of recent actions."},
  {title: "The model returns an action, not a result", body: "Click at (x, y). Type this. Scroll here. It is a request for your code to do something — the model cannot touch the machine itself."},
  {title: "Your harness executes it", body: "You own this. Anthropic states it plainly: your application must run the tool; Claude cannot run it directly. You implement the screenshot capture, the mouse, the keyboard."},
  {title: "Screenshot again, feed it back", body: "The new screen goes back as a tool result. The model sees the consequence of its own action — this is the entire feedback signal."},
  {title: "Repeat until no action comes back", body: "Termination is the absence of a further action request, not a 'done' flag. Your loop needs its own step cap and stall detection."},
]} />

The consequence people miss: **the model's only perception of the world is the image you send it.** Every failure below is really a failure of that image, or of the coordinate space it implies.

## Where the three diverge

The divergence is not "which one is smarter." It is the *contract*.

| | Anthropic (Claude) | OpenAI (GPT) | Google (Gemini) |
|---|---|---|---|
| **Action space** | 17 desktop primitives, each its own member tool of `computer_toolset_20260801`: `screenshot`, `zoom`, `left_click`, `left_click_drag`, `type`, `key`, `scroll`, `hold_key`, `wait`… | Structured UI actions: `click`, `double_click`, `scroll`, `type`, `keypress`, `drag`, `move`, `wait`, `screenshot` | One set per environment: browser adds `navigate`, `go_back`, `go_forward`; mobile adds `open_app`, `list_apps`, `long_press`; desktop is OS-level mouse and keyboard commands |
| **Coordinates** | Pixels of the screenshot you returned. The toolset takes no display dimensions | Pixels; if you downscale the screenshot, you map coordinates back | **Normalized to a 1000×1000 grid** (0–999 on each axis), whatever the screen size. Each action also carries an `intent` field |
| **Loop plumbing** | Often several `tool_use` blocks per turn; run them in order, answer **every** one, echo `toolset_name` | `computer_call` with an ordered `actions` array → `computer_call_output` keyed by `call_id`; `previous_response_id` carries history so you don't resend it | Function call → `function_result` with a fresh screenshot |
| **Safety gate** | Injection classifiers automatically scan what the tool returns | `pending_safety_checks` you must explicitly acknowledge | `safety_decision` with policy categories |
| **Sweet spot** | General desktop / OS-level control | Desktop and browser, plus a code-execution path | Browser, Android mobile, and desktop, chosen per request |

The action-space row is the one that decides architecture. Google's browser and mobile sets are **semantic** — `go_back` is a concept the model can name. Anthropic's computer use is **mechanical** — going back means the model must find and click the back button, or press the right key combination. Semantic actions only exist where the environment defines them; mechanical primitives work anywhere. (For work that stays inside webpages, Anthropic now points to a separate [browser use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool) whose members act on the page itself.)

So: porting a computer-use agent between providers is **not** a model swap. It is rewriting the harness's action executor. Budget accordingly. (Same lesson as [Coding Agent CLIs Compared](/docs/models/coding-agent-clis-compared): the harness, not the model, is the thing you're actually married to.)

## The coordinate bug that eats your first week

This is the single highest-value thing on this page, because almost everyone hits it and the symptom looks like "the model is bad at clicking."

**It is not bad at clicking. Your image and your coordinate space disagree.**

Three independent causes, which stack:

### 1. Retina / HiDPI doubles your image

macOS Retina displays capture screenshots at a device pixel ratio of 2 — the image is *twice* the resolution of the logical screen coordinates. Send that raw and the model reasons about a 2880-wide image while your click executor thinks in 1440-wide logical points. Every click lands at roughly half the intended position, consistently, in one direction.

Fix: downscale by 2 before sending, **or** halve the coordinates the model returns. Not both.

### 2. Oversized images: rejected on the new toolset, silently downscaled elsewhere

Models have image size limits — and they differ *between models from the same lab*. Claude Opus 4.7 and later models, including every model that supports `computer_toolset_20260801`, accept up to **2,576 pixels** on the long edge *and* **4,784 visual tokens** in total (`⌈width / 28⌉ × ⌈height / 28⌉`, roughly 3.75 megapixels). Earlier Claude models accept **1,568 pixels** and roughly 1.15 megapixels. Check both limits: a screenshot can pass the long-edge test and still exceed the token total.

What happens above the limit now depends on the tool:

- **`computer_toolset_20260801` fails loudly.** The API doesn't downscale for you; an oversized screenshot or zoom image is rejected with a validation error.
- **Elsewhere, the trap is silent.** Ordinary image inputs are **downscaled for you**, as older computer-tool integrations relied on. The model then returns coordinates in the space of the image *it* saw, and you never learned the scale factor. OpenAI documents the same hazard: even `detail: "original"` can resize images that exceed the model's limits.

Either way the fix is identical: **always resize client-side**, remember the factor, and scale returned coordinates back up yourself. Only the older Claude tool versions also want `display_width_px`/`display_height_px` set to the dimensions you actually sent — the toolset **rejects** those fields.

### 3. Detail settings and aspect ratio

On OpenAI's tool, prefer `detail: "original"` on screenshots: OpenAI says it preserves resolution and improves click accuracy, at the cost of more input tokens. On Gemini, remember to convert: `x / 1000 * screen_width`. And if you resize without preserving aspect ratio, clicks land in the right *region* and miss the *target*.

<PromptCard title="Coordinate scaling — the shape of the fix">
{`# Before sending: shrink to fit the model's image limit, remember the factor.
# Claude Opus 4.7 and later. Older Claude models: 1568 px and ~1.15 MP.
import math
LONG_EDGE_LIMIT, MAX_VISUAL_TOKENS = 2576, 4784

scale = min(1.0, LONG_EDGE_LIMIT / max(width, height))
sent_w, sent_h = int(width * scale), int(height * scale)
while math.ceil(sent_w / 28) * math.ceil(sent_h / 28) > MAX_VISUAL_TOKENS:
    scale *= 0.99
    sent_w, sent_h = int(width * scale), int(height * scale)
# -> send the resized image. computer_toolset_20260801 takes no display dimensions.

# After the model replies: map its coordinates back to the real screen.
real_x, real_y = model_x / scale, model_y / scale
# On a Retina capture you did NOT pre-downscale, divide by the device pixel ratio too.`}
</PromptCard>

### Symptom → cause cheat sheet

| Symptom | Almost certainly |
|---|---|
| Clicks consistently offset in one direction | Coordinates from the screenshot's pixel space are applied to a display of a different size, unscaled |
| Clicks land in the right area but miss small targets | Detail lost to downscaling, or aspect ratio distorted on resize |
| Accuracy poor everywhere | Resolution too *low* — try 1280x720 as a floor |
| Model misreads tiny text (tab titles, filenames, line numbers) | It needs to zoom, and you disabled or didn't implement `zoom` |

**Resolution guidance, from the vendors themselves:** Anthropic suggests 1024x768 or 1280x720 for general desktop, 1280x800 or 1366x768 for web apps, and explicitly says to avoid going above 1920x1080. OpenAI's current examples use a 1440x900 viewport. Bigger is *not* better — you pay tokens for pixels and then throw the detail away in the downscale.

### The zoom escape hatch

In `computer_toolset_20260801`, `zoom` is one of the 17 members and is **on by default**: implement it, or withhold it with `"configs": {"zoom": {"enabled": false}}`. (In the older `computer_20251124` it was off until you set `enable_zoom: true`.) With it on, Claude zooms into a region when it needs to read small text that isn't legible at the screenshot's base resolution: sidebar filenames, tab titles, status-bar text, line numbers, button labels.

Non-obvious operational note: if Claude *isn't* zooming when you expect it to, the fix is usually to ask about **a specific region or element** rather than about the screen as a whole.

### Moving off `computer_20251124`

Claude Fable 5.2, Mythos 5.2, Opus 5.5, Sonnet 5.5 and Haiku 5.5 take computer use through `{"type": "computer_toolset_20260801"}` and return a **400** for tool versions they don't accept, such as `computer_20251124` on the Claude API. (On Amazon Bedrock those models still accept it.) In the other direction, Opus 4.7, Opus 4.6 and Sonnet 4.6 support *only* `computer_20251124`, behind the `computer-use-2025-11-24` beta header. Changing the type string is not enough:

<Steps items={[
  {title: "Strip the old fields", body: "Drop the beta header, and delete name, display_width_px, display_height_px, display_number and enable_zoom from the tools entry. The toolset rejects each of those fields."},
  {title: "Dispatch on name plus toolset_name", body: "There is no input.action any more. The action is the tool_use block's name, and the block carries toolset_name: computer. Echo that toolset_name on every tool_result."},
  {title: "Handle batches", body: "Claude often returns several actions in one turn. Run them in order and stop at the first failure. Every block needs a result: answer the skipped ones with is_error true and exactly 'Not executed: an earlier computer action in this turn failed.' Leaving one unanswered fails the request. If you can't run batches yet, set disable_parallel_tool_use in tool_choice."},
  {title: "Confirm before each block, not each turn", body: "A batch can complete a multistep action inside a single turn. If a human approves consequential actions, check before every block runs."},
  {title: "Honor repeat on key", body: "The key member takes an optional repeat from 1 to 100. A handler that ignores unknown fields presses the key once."},
  {title: "Stop pruning old screenshots", body: "On Fable 5.2, Fable 5.1, Mythos 5.2, Mythos 5.1, Opus 5.5, Sonnet 5.5 and Haiku 5.5, removing an earlier screenshot invalidates every later thinking block in the history. Past 20 images per request, a stricter per-image size limit applies to all of them, so resize smaller instead of pruning."},
]} />

## Safety gates are part of the protocol

Do not treat this as a bolt-on. In all three APIs, the safety mechanism changes the shape of your loop.

**Anthropic** trained the model to resist prompt injection *and* runs classifiers over your prompts automatically when the computer-use tools are in play. When a classifier spots a likely injection **in what the tool returns, such as a screenshot**, it steers the model to check whether the instruction really came from the user before acting on it. That is great with a human present and a poor fit for an unattended pipeline — which is why there is an opt-out, gated behind contacting support.

**OpenAI** surfaces `pending_safety_checks` that your code must explicitly acknowledge (`acknowledged_safety_checks`) before the loop proceeds. The gate is in your hands, and skipping it is a decision you make in code.

**Google** returns a `safety_decision` — allowed, `require_confirmation`, or blocked — driven by policy categories including `FINANCIAL_TRANSACTIONS`, `COMMUNICATION_TOOL`, `ACCOUNT_CREATION`, `SENSITIVE_DATA_MODIFICATION` and `LEGAL_TERMS_AND_AGREEMENTS`. You can override some categories, but Google warns the model may still ask, so always handle the decision. Prompt-injection screening of screenshots is available as an opt-in.

The threat is real and specific: **a screenshot is untrusted input.** Text rendered on a webpage, in an image, in a PDF the agent opened — all of it reaches the model through the same channel as your instructions. Anthropic's own docs note that Claude will, in some circumstances, follow instructions found in content even when they conflict with yours. Every provider's mitigation converges on the same three rules: isolate the environment, keep a human on high-impact actions, and treat everything on screen as hostile.

If the agent must log in, that risk goes up sharply — credentials plus injectable content is the worst combination in this space. See [Securing Local and Hybrid Agents](/docs/models/securing-local-and-hybrid-agents) and [Prompt Injection](/docs/security/prompt-injection) for the defensive playbook.

## Reading OSWorld honestly

**OSWorld** is the shared yardstick, and it's a good one because it's hard to fake: it drops an agent into a real OS with real applications, and grades with **execution-based** verification — a script checks whether the file actually got saved, not whether the agent claimed it did. The benchmark spans **369 tasks** (361 in the standard evaluation set, since a handful of Google Drive tasks need manual setup) and ships **134 execution-based evaluation functions**. OSWorld-Verified is the cleaned-up revision, with community-reported broken examples fixed and evaluation time cut to about an hour on AWS.

Two numbers worth holding together:

- **The human baseline is ~72.4%.** Not 100%. These tasks are genuinely fiddly, and humans fumble them too.
- **When OSWorld launched, the best model scored 12.24%.**

Frontier agents now report scores in the 70s and up — which means the headline "agents have reached human level on computer use" is *arithmetically defensible and practically misleading*. A benchmark score is a **model + harness + scaffold** result, exactly like a coding benchmark (see [The Capability–Reliability Gap](/docs/frontiers/the-capability-reliability-gap)). Your harness is not their harness. And a 75% success rate on single tasks compounds brutally: an eight-step workflow where each step is 95% reliable succeeds about 66% of the time.

Treat OSWorld as evidence the *capability* exists, and your own eval set as the only evidence that your *product* works.

## The reasoning-effort result nobody expects

Anthropic's internal benchmarking gives guidance that inverts the usual intuition. It is published only for the models that use the older `computer_20251124` tool, so treat it as a hypothesis to test on newer ones (several of which can't turn thinking off anyway):

- **Opus 4.7:** `high` effort as the default; drop to `low` for high-throughput or cost-sensitive workloads.
- **Sonnet 4.6 and Opus 4.6:** `medium` is the best accuracy-to-cost ratio. **Avoid `max`** — on UI tasks it adds token cost without improving accuracy.
- The counterintuitive one: on those models, **`low` effort uses *fewer* output tokens than disabling thinking entirely.** A little thinking prevents mistakes, and mistakes cost you retries — and retries cost far more tokens than the thinking did.

So on those models, "turn thinking off to save money" is often wrong for computer use.

One more model-selection wrinkle, again among the `computer_20251124` models: mechanical click precision is not the same axis as intelligence. Sonnet 4.6 is *more* mechanically precise at clicking than Opus 4.6, and more robust when screenshots have been heavily downscaled. Opus 4.7 narrows that gap and raises the pixel limit, so it needs less downscaling in the first place.

<Flashcards cards={[
  {front: "Why do clicks land at half the intended position on a Mac?", back: "Retina captures at device pixel ratio 2 — the screenshot is 2x the logical coordinate space. Downscale the image by 2, or halve the returned coordinates. Not both."},
  {front: "Why is server-side image downscaling a trap?", back: "The model returns coordinates in the space of the image it saw, and you never learned the scale factor. computer_toolset_20260801 now rejects oversized screenshots with a validation error instead. Always resize client-side."},
  {front: "Claude image limits for computer use", back: "Opus 4.7 and later: 2,576 px on the long edge and 4,784 visual tokens. Earlier models: 1,568 px and ~1.15 MP. With computer_toolset_20260801, anything over the limit is rejected."},
  {front: "OSWorld human baseline", back: "~72.4% — not 100%. The tasks are genuinely hard, and the original best model score was 12.24%."},
  {front: "Cheapest reasoning effort for Claude computer use", back: "Not 'off'. On Sonnet 4.6 / Opus 4.6, `low` uses fewer output tokens than disabling thinking, because fewer mistakes means fewer retries. Avoid `max` on UI tasks."},
  {front: "Gemini's action space vs Anthropic's", back: "Gemini picks a set per environment, with semantic actions in browser (navigate, go_back) and mobile (open_app), and 0–999 normalized coordinates. Claude computer use is mechanical desktop primitives in screenshot pixels."},
  {front: "safety_decision / pending_safety_checks", back: "Google returns a safety_decision (allowed / require_confirmation / blocked) by policy category; OpenAI returns pending_safety_checks your code must acknowledge before continuing. The gate is in the loop, not around it."},
]} />

## A harness that survives contact

<Steps items={[
  {title: "Sandbox first, always", body: "A container or VM with nothing valuable in it. Every provider says this and they all mean it: the agent will eventually click something you did not intend."},
  {title: "Pin the coordinate space", body: "Capture, resize client-side to your model's limit, and keep the scale factor (or convert from Gemini's 0–999 grid). Write this once and never think about it again."},
  {title: "Cap the loop", body: "Termination is 'no further action returned' — which never fires if the agent is stuck in a modal it can't dismiss. Add a max-step budget and a stall detector (identical screenshots N times running)."},
  {title: "Decide your safety-gate policy explicitly", body: "Human-in-the-loop, or unattended with an opt-out and a narrower blast radius. Do not discover this by accident when a confirmation prompt deadlocks your cron job."},
  {title: "Build a ten-task eval before you build feature two", body: "Execution-verified, like OSWorld does it: check the world changed, not that the agent said it did. This is the only number about your system that means anything."},
  {title: "Prefer the API to the pixels where you can", body: "The most reliable computer-use agent is the one that doesn't have to use the computer. If the target has an API, an MCP server, or a CLI, that path is faster, cheaper and orders of magnitude more reliable. Screens are the fallback, not the goal."},
]} />

That last step is the strategic one. Computer use is the universal adapter for software with no API — legacy desktop apps, vendor portals, anything behind a login with no integration story. It is a magnificent hack, and it is still a hack. Reach for [MCP and real tools](/docs/models/claude-mcp-local-tools) first.

<Quiz questions={[
  {
    q: "Your computer-use agent's clicks are consistently offset in one direction. What is the most likely cause?",
    options: [
      "The model is not intelligent enough for UI tasks",
      "Coordinates from the screenshot's pixel space are applied unscaled to a display of a different size",
      "The screen resolution is too high for the application",
      "You need to enable extended thinking"
    ],
    answer: 1,
    explain: "A consistent directional offset is the signature of a coordinate-space mismatch — classically a Retina 2x capture, or a screenshot you resized without scaling the returned coordinates back up. Resize client-side and keep the factor."
  },
  {
    q: "Where an API automatically downscales oversized screenshots, why is relying on it a bug rather than a convenience?",
    options: [
      "It makes the request slower",
      "It strips colour information the model needs",
      "The model returns coordinates in the resized image's space, and you never learn the scale factor to map them back",
      "It causes the request to be rejected"
    ],
    answer: 2,
    explain: "The resize happens server-side, so your code has no scale factor. The model's coordinates are correct — for an image you never saw. Resize client-side so you own the factor. (Claude's computer_toolset_20260801 rejects oversized screenshots instead.)"
  },
  {
    q: "For Claude computer use on Sonnet 4.6, which reasoning-effort setting typically costs the FEWEST output tokens?",
    options: [
      "Thinking disabled entirely",
      "low",
      "max",
      "They are all identical in cost"
    ],
    answer: 1,
    explain: "Counterintuitive but documented: `low` uses fewer output tokens than turning thinking off, because a little reasoning prevents mistakes, and mistakes cause retries that cost far more than the thinking. `max` adds cost without accuracy gains on UI tasks."
  },
  {
    q: "The OSWorld human baseline is roughly 72%. What does that imply about an agent scoring 75%?",
    options: [
      "The agent is superhuman and production-ready for any UI task",
      "The benchmark is broken and should be ignored",
      "It cleared a hard bar on average single tasks — but the score is a model+harness result, and multi-step reliability compounds downward",
      "It means the agent will succeed 75% of the time on your workflow"
    ],
    answer: 2,
    explain: "The number is real but it is a pairing of model, harness and scaffold — not a portable model score. And per-step success compounds: eight steps at 95% each is only ~66% end-to-end. Build your own execution-verified eval."
  },
  {
    q: "Why is a screenshot considered untrusted input?",
    options: [
      "Screenshots can carry malware in the image encoding",
      "Text rendered on the screen reaches the model through the same channel as your instructions, so page content can act as an injected instruction",
      "Screenshots are always too large for the API",
      "The model cannot read text in images reliably"
    ],
    answer: 1,
    explain: "This is prompt injection via pixels. Anthropic's docs note Claude will sometimes follow instructions found in content even when they conflict with yours. Hence the automatic screenshot classifiers, Google's safety_decision, and OpenAI's pending_safety_checks — the gate is built into the protocol."
  }
]} />

## Sources & further reading

- [Anthropic — Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) — member tools, batch actions, the `computer_20251124` migration, image limits, coordinate scaling, injection classifiers.
- [OpenAI — Computer use guide](https://developers.openai.com/api/docs/guides/tools-computer-use) and [integration recipes](https://developers.openai.com/api/docs/guides/tools-computer-use-integration) — the `computer_call` / `computer_call_output` loop, safety checks, screenshot detail.
- [Google — Gemini computer use](https://aistudio.google.com/docs/computer-use) — the action sets and normalized coordinates across browser, mobile and desktop; `safety_decision` policy categories.
- [OSWorld](http://osworld-v1.xlang.ai/) and [xlang-ai/OSWorld](https://github.com/xlang-ai/OSWorld) — the benchmark, its execution-based verification, and the human baseline.
- [anthropics/claude-quickstarts](https://github.com/anthropics/claude-quickstarts) — the `computer-use-demo` reference implementation (container, virtual display, agent loop).
- [openai/openai-cua-sample-app](https://github.com/openai/openai-cua-sample-app) — OpenAI's reference computer-use harness.
- [browser-use/browser-use](https://github.com/browser-use/browser-use) — a widely used model-agnostic browser-agent harness, if you want the browser case without building the loop yourself.


## Next

- [Shared-Login Browsers for AI Agents: The ego lite Pattern](/docs/models/browser-agents-shared-login)
- [Desktop Agents Without Pixels](/docs/models/desktop-agents-accessibility-tree) — the other architecture entirely: read the OS accessibility tree instead of the screen, and the coordinate bugs above stop existing. Covers the ref contract, fail-closed resolution, and the delivered-vs-not-delivered retry rule that every loop on this page also needs
