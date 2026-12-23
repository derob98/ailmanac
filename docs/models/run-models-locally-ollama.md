# Run AI Models Locally with Ollama

> Source: https://derob98.github.io/ailmanac/docs/models/run-models-locally-ollama · AILmanac (CC BY 4.0) · last verified 2026-10-21

Run open-weight models (Llama, Mistral, Qwen…) on your own machine — private, offline, free to run — with Ollama. Setup, CLI, and calling it from code.

<LevelBadge level="intermediate" />

The frontier models live in the cloud, but a whole class of **open-weight** models — Llama, Mistral, Qwen, DeepSeek, Gemma — you can download and run on your own laptop or server. [Ollama](https://ollama.com/) is the simplest way to do it: one install, one command, and a model is running locally. This page gets you from zero to a running model, calling it from code, and knowing the trade-offs so you don't expect a 7B local model to behave like a frontier one.

<Callout type="objectives" items={[
  "Know WHY you'd run a model locally — and the honest trade-offs vs cloud frontier models",
  "Install Ollama and run your first model in two commands",
  "Use the core CLI: pull, run, list, ps, rm, stop",
  "Call your local model from code via Ollama's OpenAI-compatible API",
  "Understand RAM needs, model sizes and quantization — so you pick a model your machine can actually run",
  "Know when LM Studio (a GUI) is the better starting point",
]} />

## Why run a model locally (and when not to)

Running a model on your own hardware buys you four things:

- **Privacy** — your prompts and data never leave your machine. The reason teams in regulated or sensitive domains reach for local models. (See the privacy/self-host fork in [Choosing a Model](/docs/models/choosing-a-model).)
- **Offline** — no internet, no API, no outage dependency. The model is a file on your disk.
- **Cost** — no per-token bill. Once it's downloaded, running it is "free" (you pay in electricity and hardware, not API spend). If [token spend](/docs/power-user/token-economy) is your constraint at scale, local can win.
- **Control** — pin an exact version, customize behavior, and integrate without rate limits or terms-of-service surprises.

The honest trade-offs:

- **Capability gap.** A model you can run on a laptop (1B–14B parameters) is **not** in the same league as a frontier cloud model on hard reasoning, long-context, or agentic tasks. For many everyday tasks the gap is small; for the hardest ones it's large.
- **Hardware.** Bigger, more capable models need more RAM/VRAM than a typical machine has. You're often choosing the *largest model your hardware can run*, not the best model that exists.
- **You operate it.** No managed scaling, no automatic upgrades — that's the price of control.

A common, durable pattern: **prototype and pick** with a tiny eval (same method as cloud models — see [Choosing a Model](/docs/models/choosing-a-model)), use local for private/offline/cheap-at-scale work, and reach for a frontier API when the task genuinely needs the extra capability.

## Install Ollama and run your first model

<Steps items={[
  {title: "Install Ollama", body: "macOS and Windows: download the installer from ollama.com/download and run it. Linux: use the official install script (below). This installs the ollama command and a local background service."},
  {title: "Run a model", body: "ollama run <model> downloads the model on first use (it can be several GB), then drops you into an interactive chat. The first run is slow because it's pulling weights; subsequent runs are instant."},
  {title: "Chat, then exit", body: "Type a prompt and press Enter. To leave the interactive session, type /bye (or press Ctrl+D). The model stays cached on disk for next time."},
  {title: "Manage what you've downloaded", body: "Use ollama list to see installed models and ollama rm <model> to delete one and reclaim disk space."},
]} />

Linux install (macOS/Windows use the downloaded installer instead):

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

<PromptCard title="Pull and run a small model (good first choice)">{`ollama run gemma4:e2b`}</PromptCard>

That single command both downloads `gemma4:e2b` — the model Ollama's own quickstart starts with, an edge-sized Gemma 4 variant of ~2.3B *effective* parameters and a few GB on disk — and starts an interactive chat. To download without chatting yet, use `ollama pull` instead.

<VerifyNote lastVerified="2026-10-21" source="https://docs.ollama.com/quickstart">
Exact model **names, available parameter sizes and tags change often** as new releases land. The names used on this page — `gemma4:e2b`, `qwen3`, `deepseek-r1`, `gemma3`, `mistral`, `llama3.2` — were in the Ollama library at the verification date, alongside newer arrivals like `qwen3.5` and `gemma4`'s larger `12b`/`26b`/`31b` tags. Treat any specific name/size as perishable: browse the current library at <a href="https://ollama.com/library">ollama.com/library</a> for today's exact pull names and sizes.
</VerifyNote>

## The core CLI

A handful of commands cover almost everything. Run `ollama --help` for the full list.

```bash
# Download a model without starting a chat
ollama pull qwen3

# Start an interactive chat (downloads first if needed)
ollama run qwen3

# One-shot: pass the prompt inline, get the answer, exit
ollama run qwen3 "Summarize the CAP theorem in two sentences."

# List models you've downloaded
ollama list

# Show models currently loaded in memory
ollama ps

# Stop a running/loaded model (frees memory)
ollama stop qwen3

# Delete a downloaded model to reclaim disk
ollama rm qwen3
```

Inside an interactive `ollama run` session, type `/bye` to exit and `/?` to see in-session commands. The background service that actually serves models is started by `ollama serve` (the desktop app starts it for you automatically).

## Call it from code (OpenAI-compatible API)

This is the part that makes local models genuinely useful in apps. The Ollama background service exposes a local HTTP API at **`http://localhost:11434`**, on default port **11434**. It has its own native endpoints (`/api/generate`, `/api/chat`) **and** an **OpenAI-compatible** layer at `/v1` — so most code written for the OpenAI SDK works against your local model by changing two lines.

Raw HTTP with `curl` (native endpoint):

```bash
curl http://localhost:11434/api/chat -d '{
  "model": "gemma4:e2b",
  "messages": [
    { "role": "user", "content": "Why is the sky blue?" }
  ],
  "stream": false
}'
```

From Python using the official OpenAI SDK — just point `base_url` at Ollama and pass any non-empty `api_key` (Ollama requires the field but ignores its value):

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:11434/v1",
    api_key="ollama",  # required by the SDK, ignored by Ollama
)

response = client.chat.completions.create(
    model="gemma4:e2b",
    messages=[
        {"role": "system", "content": "You are a concise assistant."},
        {"role": "user", "content": "Explain gradient descent in two sentences."},
    ],
)

print(response.choices[0].message.content)
```

Because it's OpenAI-compatible, the same patterns you'd use against a hosted API carry over — including streaming and [tool use / function calling](/docs/api/tool-use), which work locally the same way they work in the cloud (subject to the model actually being good at it). Ollama's `/v1` layer covers `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/models` (and `/v1/models/{model}`) and `/v1/embeddings`.

## Hardware, model sizes and quantization

The number you'll see attached to a model — **1B, 7B, 8B, 70B** — is its **parameter count** (in billions). More parameters generally means more capable *and* more memory-hungry. The practical limit on what you can run is **RAM** (and on a GPU, **VRAM**).

**Quantization** is the key trick that makes this feasible on normal machines. The model's weights are originally stored in high precision (e.g. 16-bit), but they can be compressed to ~4-bit with a small, often barely-noticeable quality cost. Ollama ships most models quantized by default — that's why a model with billions of parameters can fit in a few GB. A rough rule of thumb (verify against the specific model's page):

- **~1B–3B** models: run comfortably on most modern laptops (a few GB of RAM).
- **~7B–8B** models: the sweet spot for capable-yet-runnable; budget several GB of free RAM.
- **~13B–14B** models: need a fairly well-specced machine.
- **~70B+** models: need a workstation/server with a lot of RAM or a strong GPU — not typical laptop territory.

A practical recipe: start with a small model (`gemma4:e2b`), confirm the workflow end-to-end, then size *up* to the largest model that still runs smoothly on your hardware — not the largest that exists.

<Flashcards title="Local-models vocabulary" cards={[
  {front: "Weights", back: "The learned numbers (parameters) that ARE the model. Running a model locally means loading its weights file into memory and computing with it."},
  {front: "Open-weight model", back: "A model whose weights you can download and run yourself (Llama, Mistral, Qwen, DeepSeek, Gemma) — the prerequisite for running locally at all."},
  {front: "Parameters (e.g. 7B)", back: "The count of weights, in billions. Higher = generally more capable and more memory-hungry. The main lever on whether your machine can run it."},
  {front: "Quantization", back: "Compressing weights to lower precision (e.g. 16-bit → 4-bit) so the model fits in far less RAM, at a small quality cost. Why billion-parameter models fit in a few GB."},
  {front: "Context window", back: "How many tokens (prompt + output) the model can consider at once. Local models often have smaller usable context than frontier models, and bigger context costs more memory."},
  {front: "Quantization tag (e.g. q4)", back: "A label on a model variant indicating its precision/size trade-off — lower bits = smaller & faster, higher bits = closer to full quality."},
]} />

## LM Studio: a GUI alternative

If a command line isn't your thing, **[LM Studio](https://lmstudio.ai/)** is a desktop app (macOS, Windows, Linux) that does the same job through a graphical interface: browse and download open models, chat with them in a built-in UI, and — like Ollama — run a **local OpenAI-compatible server** so your code can talk to it. It's the easier on-ramp for non-developers or anyone who prefers point-and-click over a terminal; Ollama tends to win when you want a scriptable CLI and a lightweight background service. Both run the same kinds of open-weight models, so the concepts on this page transfer directly.

<Quiz title="Check yourself" questions={[
  {q: "What's the single biggest honest trade-off of running a model locally vs a frontier cloud model?", options: ["Local models can't be called from code", "A laptop-sized local model is less capable on hard tasks", "Local models cost more per token"], answer: 1, explain: "The capability gap is the real trade-off: models small enough to run locally trail frontier cloud models on the hardest reasoning/agentic tasks. Code access and per-token cost are actually advantages of local."},
  {q: "Which command both downloads a model (if needed) AND starts chatting with it?", options: ["ollama pull gemma4:e2b", "ollama serve gemma4:e2b", "ollama run gemma4:e2b"], answer: 2, explain: "ollama run downloads on first use, then opens an interactive session. ollama pull only downloads; ollama serve starts the background service."},
  {q: "To call your local model from OpenAI-SDK code, what do you set?", options: ["A real paid OpenAI API key", "base_url to http://localhost:11434/v1 and any non-empty api_key", "Nothing — it works against api.openai.com automatically"], answer: 1, explain: "Point base_url at Ollama's local /v1 endpoint and pass any non-empty api_key (Ollama requires the field but ignores its value)."},
  {q: "Why can a model with billions of parameters fit in just a few GB of RAM?", options: ["The parameters are streamed from the cloud", "Quantization compresses the weights to lower precision", "Ollama only loads part of the model"], answer: 1, explain: "Quantization stores the weights at lower precision (e.g. 4-bit instead of 16-bit), shrinking the memory footprint with a small quality cost."},
]} />

<Callout type="takeaways" items={[
  "Local = privacy + offline + no per-token cost + control; the trade-off is a real capability gap and hardware limits.",
  "Two commands get you running: install Ollama, then ollama run gemma4:e2b.",
  "Core CLI: pull (download), run (chat), list, ps, stop, rm — that's most of it.",
  "Call it from code via the OpenAI-compatible endpoint: base_url http://localhost:11434/v1, any non-empty api_key.",
  "Parameter count + quantization decide if your machine can run a model — start small, size up to what runs smoothly.",
  "Prefer a GUI? LM Studio does the same job point-and-click and also exposes a local OpenAI-compatible server.",
]} />

## Sources & further reading

- [Ollama](https://ollama.com/) — official site and downloads.
- [Ollama model library](https://ollama.com/library) — current models and their exact pull names/sizes.
- [Ollama CLI reference](https://docs.ollama.com/cli) · [Ollama API docs](https://docs.ollama.com/api) — authoritative command and endpoint reference.
- [Ollama OpenAI-compatibility blog post](https://ollama.com/blog/openai-compatibility) — the `/v1` endpoint and SDK usage.
- [Ollama on GitHub](https://github.com/ollama/ollama) — source, issues, and detailed docs.
- [LM Studio](https://lmstudio.ai/) — GUI alternative for running local models.

## Next

- Downloading a community GGUF? → [GGUF Malware: The Chat Template Is a Program](/docs/security/gguf-chat-template-malware) — print the template and check the file's tail first
- Sizing a newer MoE like Qwen4? → [Qwen4-35B-A3B](/docs/models/qwen4-35b-a3b-open-weight-local) — the name says 35B, the default tag is 36–37 GB
- Before you give a pulled model tool access → [Backdoored Open Weights: The Abliterated-Model Supply Chain](/docs/security/backdoored-open-weights) — the GGUF you pull is usually hop 3 of a three-party trust chain
- Moving a big Claude system prompt to a local model? → [Why a 35 KB System Prompt Breaks on a Local Model](/docs/models/large-system-prompts-on-local-models)
- How far below 4-bit can quantization go? → [Ternary Quantization in Practice: Bonsai 2 27B in 5.95 GB](/docs/models/ternary-quantization-bonsai-2-27b) — 1.75 bits per weight, and why Ollama can't load it
- Decide local vs cloud for a task → [Choosing a Model](/docs/models/choosing-a-model)
- Make tools work locally too → [Tool Use](/docs/api/tool-use)
- Watch what running models actually costs → [Token Economy](/docs/power-user/token-economy)
