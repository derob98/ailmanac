# Mistral 5 Nano and Flash: Open Weights With a Licence You Have to Read (Dec 2026)

> Source: https://derob98.github.io/ailmanac/docs/models/mistral-5-nano-flash-open-weight · AILmanac (CC BY 4.0) · last verified 2026-12-22

On December 17, 2026 Mistral put Mistral 5 Nano (95B total, 6.7B active) and Mistral 5 Flash (422B total, 24B active) into public preview: open weights, 1M context, 256K output, text and image in, at $0.105 / $0.30 and $0.21 / $0.60 per 1M tokens. What matters before you build on them: the 'modified MIT' licence requires a separate commercial agreement, for any use at all, if you serve the model to others or your company makes over $1B a year; Flash ties DeepSeek V4.1 Flash on the index but costs half as much per output token; and 'preview' means red teaming is still running.

<LevelBadge level="intermediate" />

Mistral opened its **Mistral 5** generation on **December 17, 2026** with two models in **public preview**: **Mistral 5 Nano** and **Mistral 5 Flash**. Both are mixture-of-experts models built with NVIDIA through the Nemotron Coalition. Both have downloadable weights on Hugging Face, a **1M-token context window**, **256K max output**, and text-and-image input. Both are on Mistral's API, priced well below the current Claude, GPT and Gemini workhorse tiers.

They also come with a licence that is easy to misread. The weights are under a "modified MIT" licence, and the modification does a lot of work. This lesson covers what the two models are, what they cost hosted and self-hosted, the licence test you should run before writing any code, and where they fit next to Claude.

<Callout type="objectives" items={[
  "Tell the two models apart: Nano (95B total, 6.7B active, one GPU) vs Flash (422B total, 24B active, a multi-GPU node)",
  "Apply the licence test: does the Model-as-a-Service clause or the $1B revenue clause put you outside 'open'?",
  "Price them honestly against Claude Haiku 5.5 and DeepSeek V4.1 Flash, including the 100K-token point where the comparison with Haiku flips",
  "Serve the weights with the settings Mistral publishes: its vLLM fork, the reasoning and tool-call parsers, reasoning_effort, and the recommended sampling",
  "Read 'public preview' correctly: what is still missing and which of Mistral's own warnings to take seriously"
]} />

<VerifyNote lastVerified="2026-12-22" source="https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview">
Release date, preview status, context and output limits come from Mistral's release note. Model IDs, aliases and features come from the [Mistral 5 Nano](https://docs.mistral.ai/models/mistral-5-nano) and [Mistral 5 Flash](https://docs.mistral.ai/models/mistral-5-flash) model pages. Prices come from [Mistral's pricing page](https://docs.mistral.ai/inference/pricing). Exact parameter counts, precision, required hardware, reasoning levels, recommended sampling, serving flags, known limitations and the benchmark tables come from the Hugging Face model cards for [Nano](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) and [Flash](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview). Licence terms come from the [Nano LICENSE.md](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md). The Flash model card states the same licence name and terms, but we did not read the Flash licence file itself. **Unresolved:** the docs model pages show several output-modality icons, while the Hugging Face cards say "text out". We treat output as text only. Batch prices did not appear on the pricing page when we checked. Benchmarks are Mistral's own tables, quoting Artificial Analysis indices; no independent run had been published as of this check.
</VerifyNote>

## The one-sentence version

Nano is a cheap long-context model you can run on one data-center GPU, and Flash is a DeepSeek-class open model at half DeepSeek's peak output price. Neither is "open" in the MIT sense if you sell inference or work at a large company, so read the licence first.

## The two models at a glance

| | Mistral 5 Nano | Mistral 5 Flash |
|---|---|---|
| API ID (alias) | `mistral-5-nano` (`mistral-5-0-nano`) | `mistral-5-flash` (`mistral-5-0-flash`) |
| Hugging Face repo | `mistralai/NemoChonk-Nano-95B-A7B-Preview` | `mistralai/NemoChonk-Flash-422B-A24B-Preview` |
| Parameters, total / active | 95.2B / 6.7B | 422.1B / 24.1B |
| Context / max output | 1M / 256K | 1M / 256K |
| Input / output | Text + image / text | Text + image / text |
| Mistral's aim | High-volume, latency- and cost-sensitive work | Agentic and coding work |
| API price per 1M tokens (input / cached / output) | $0.105 / $0.0125 / $0.30 | $0.21 / $0.025 / $0.60 |
| Required hardware (model card) | 1× H100 or 1× H200 | 8× H100, 4× H200, 2× B200 or 2× B300 |
| Reasoning effort | `low`, `high` (default), `max` | `low`, `high` (default), `max` |
| Status | Public preview | Public preview |

Mistral also lists **regional inference at +10%** on the pricing page. If you need data to stay in a region, use that column in your estimate, not the headline one.

A naming note that trips people up: the Hugging Face repo calls Nano "A7B", but the model card gives **6.7B** active parameters. The repo name is rounded; the model card has the exact figure.

## The licence test: run it before anything else

The weights ship under the **Mistral 5 Ecosystem Open-Weight License**. The licence file describes itself as "a modified version of the MIT license", and the modification is a gate in front of everything else. In plain terms (this is our reading, not legal advice):

- If you run a **Model-as-a-Service business**, meaning you give a third party access to the model or a derivative for inference or post-training, via an API, hosted endpoint or any other route, **or**
- your organization's revenue is **over $1 billion US dollars in any 12 consecutive months**,

then you need a **separate commercial licence from Mistral before using the model or its derivatives for any purpose**.

The licence also carves out exceptions. Embedding the model in an end-user product, or simply relaying requests, is not counted as Model-as-a-Service. Internal, temporary testing and benchmarking is exempt, and so is any use through Mistral's own products.

<Steps items={[
  {title: "Check revenue first", body: "If your company passes $1B in revenue over any 12-month window, stop: you need a commercial agreement before any use, including internal production use. The internal-testing exemption covers temporary evaluation, not deployment."},
  {title: "Then check what you are shipping", body: "Are you exposing the model, or a fine-tune of it, so that someone outside your organization can send it prompts and get completions? That is the Model-as-a-Service case, and it also needs the separate licence."},
  {title: "Then check the carve-out", body: "A product where the model is an embedded component, like a feature inside your app where users never address the model directly, is excluded from the Model-as-a-Service definition. If that describes you and you are under the revenue line, the MIT-style terms apply."},
  {title: "Keep the notice", body: "Like MIT, the licence requires the copyright notice in copies. Keep the LICENSE file with any redistributed weights or fine-tunes."},
  {title: "When unsure, use the API", body: "Calling Mistral's own hosted API counts as use through Mistral's products, which is exempt. If the licence question is unclear and you don't need self-hosting, the API avoids it."}
]} />

Compare this with [DeepSeek-V4.1-Flash](/docs/models/deepseek-v4-1-flash-open-weight-1m), which is plain MIT, and [Qwen4-35B-A3B](/docs/models/qwen4-35b-a3b-open-weight-local), which is Apache 2.0. "Open weight" says nothing about the licence. Our page on [capability redaction in open weights](/docs/security/capability-redaction-open-weights) covers the other ways a downloadable checkpoint can differ from what the name suggests.

## What it costs, against Claude and DeepSeek

**Nano vs Claude Haiku 5.5.** [Haiku 5.5](/docs/models/haiku-5-5-the-100k-price-cliff) lists at $0.10 / $0.50 per 1M tokens for prompts up to 100,000 tokens, and $0.50 / $2.50 above that, repricing the whole request. Below the cliff, the two models have about the same input price, and Nano's output is 40% cheaper. Above it, Nano's single listed rate makes it roughly **5x cheaper on input and 8x cheaper on output**. For long-document jobs between 100K and 1M tokens, that gap is the main reason to test Nano. Whether it holds up on your task is a question only an eval can answer; see [Evaluating agents](/docs/playbooks/evaluating-agents).

**Flash vs DeepSeek V4.1 Flash.** On the Artificial Analysis Intelligence Index v5.0.2, as quoted in Mistral's own table, Flash scores **40.4** against DeepSeek V4.1 Flash 1214's **40.6**, effectively a tie. At the peak rates on our [V4.1-Flash page](/docs/models/deepseek-v4-1-flash-open-weight-1m) ($0.30 / $1.20), Flash is 30% cheaper on input and **half the price on output**. Off-peak, DeepSeek halves its prices to $0.15 / $0.60, which makes it cheaper on input and equal on output, so if your jobs can run off-peak, the price edge disappears. Re-check DeepSeek's current rate for the 1214 update before you decide. Both are 1M-context open weights; the licence is the real difference.

Neither comparison makes these models a Claude replacement. Mistral's index scores are on v5.0.2. Scores quoted on other index versions, including Google's v5.1 figure for [Gemini Helium](/docs/models/gemini-helium-field-guide), are not directly comparable. Current Claude prices are on [Models & pricing](/docs/whats-new/models-and-pricing).

## Mistral's benchmark tables, read with care

| Mistral's figures (Artificial Analysis, Max effort) | Nano | Flash |
|---|---|---|
| Intelligence Index v5.0.2 | 35.6 | 40.4 |
| Coding Agent Index v2.1 | 31.1 | 43.1 |
| Terminal-Bench 4.1 | 32.8 | 44.4 |
| HLE-Diamond | 24.6 | 32.7 |
| Cyber Index v1 (preliminary) | 64.4 | 65.0 |

Two reading notes. First, these are at **Max** reasoning effort, not the default `high`, so expect lower scores, and fewer tokens, at the default. Second, each model is compared with a hand-picked peer set: Nano with small open models (Inkling 2 Small, Qwen4 35B A3B, Qwen3.8-Flash-Next), Flash with DeepSeek V4.1 Flash 1214 and GLM-5.3. That's a reasonable choice, but it's not a comparison with Claude, GPT or Gemini. [How to read an AI benchmark](/docs/models/reading-ai-benchmarks) explains why the comparison set is part of the claim.

## Running the weights

Mistral's model cards point to a **Mistral-maintained vLLM fork** that includes the Mistral tokenizer plus parsers for reasoning and tool calls. If you serve with stock vLLM, or put a generic chat template in front of the weights, reasoning and tool calls may not parse correctly. Use the fork until upstream support is confirmed.

<PromptCard title="Serve Mistral 5 Nano with the published parsers (vLLM fork)">
{`# From Mistral's vLLM fork (linked from the Hugging Face model card)
vllm serve mistralai/NemoChonk-Nano-95B-A7B-Preview \\
  --reasoning-parser mistral \\
  --tool-call-parser mistral

# Per request: reasoning_effort = low | high (default) | max
# Recommended sampling from the model card:
#   temperature=1.0, top_p=1.0, min_p=0.005`}
</PromptCard>

Before you plan hardware, keep these points in mind:

- **Quantization is auto-detected from the checkpoint.** You don't need a `--quantization` flag. The Nano card lists MXFP4 precision but also gives "1× H100 or 1× H200 (FP8)" as the requirement, so the card mixes two formats. Size your hardware on the stated requirement, not the smaller format.
- **Rough memory arithmetic (our estimate, not Mistral's):** MXFP4 stores about 4.25 bits per parameter, so Nano's 95.2B parameters come to about 50 GB of weights before the KV cache and activations. That's why one 80 GB H100 is enough. It also shows a 64 GB consumer machine would be tight at best. Flash, at about 224 GB of MXFP4 weights by the same arithmetic, is a multi-GPU job.
- **Both checkpoints ship 3-token MTP speculative decoding.** Throughput numbers from other models won't carry over; measure your own.
- **Third-party quantizations exist** (hundreds for Nano). They are not Mistral's. Treat any community GGUF the way [GGUF malware](/docs/security/gguf-chat-template-malware) says to: check the chat template before you run it.

For the general local workflow, start with [Run models locally with Ollama](/docs/models/run-models-locally-ollama). For deciding whether self-hosting is worth it at all, see [Local model or Claude?](/docs/models/local-or-claude-agent).

## What "public preview" means here

Mistral is open about the gaps. The model card says **external red teaming is ongoing**, with results to be published when available. It also lists Nano's known limitations: it is "not best in class on offensive cyber capabilities" and it "can be sensitive to prompt formatting." The second point matters most in practice. A prompt tuned on Claude may need more work here than usual, and [Porting prompts across models](/docs/models/porting-prompts-across-models) is the checklist to use.

Mistral has not published what may change before general availability, or when that will be. Preview IDs and weights can change under you, so pin the exact Hugging Face revision if you self-host, and re-run evals when Mistral updates the release notes.

<Callout type="tip" items={[
  "Try Nano for: high-volume extraction, classification and long-document work past 100K tokens, where Haiku 5.5's long-prompt rate applies and Nano's single rate is several times cheaper.",
  "Try Flash for: open-weight agentic and coding workloads where you would otherwise run DeepSeek V4.1 Flash and the licence terms fit you.",
  "Stay on Claude for: hard agentic coding, anything that needs a finished safety evaluation today, and prompts you cannot afford to re-tune for format sensitivity."
]} />

## Quick check

<Quiz questions={[
  {
    q: "A startup under $1B revenue wants to offer a public API endpoint serving a fine-tune of Mistral 5 Flash. What does the licence require?",
    options: [
      "Nothing, because it is MIT-licensed",
      "A separate commercial licence from Mistral, because giving third parties inference access is the Model-as-a-Service case",
      "Only attribution in the API docs",
      "A licence only once revenue passes $1B"
    ],
    answer: 1,
    explain: "The Model-as-a-Service clause applies regardless of revenue: giving a third party inference access to the model or a derivative, for example via an API, requires a separate agreement before any use."
  },
  {
    q: "For a 300,000-token prompt, how does Mistral 5 Nano's list price compare with Claude Haiku 5.5's?",
    options: [
      "About the same",
      "Nano is roughly 5x cheaper on input and 8x cheaper on output, because Haiku 5.5 reprices requests over 100K tokens",
      "Haiku 5.5 is cheaper",
      "Nano cannot take a 300,000-token prompt"
    ],
    answer: 1,
    explain: "Above 100K tokens Haiku 5.5 bills $0.50 / $2.50. Nano lists $0.105 / $0.30 with a 1M window. Below 100K the input prices are almost identical."
  },
  {
    q: "Why should you be careful comparing Mistral 5 Flash's index score of 40.4 with another model's published index score?",
    options: [
      "Because Mistral rounds its numbers",
      "Because it is measured at Max effort on index v5.0.2, and a figure from another index version or effort level is not on the same scale",
      "Because Artificial Analysis does not test open models",
      "Because Flash has no reasoning mode"
    ],
    answer: 1,
    explain: "Mistral's table uses Max effort and Intelligence Index v5.0.2. Google, for example, quotes Gemini Helium on v5.1. Compare only like with like."
  }
]} />

<Flashcards cards={[
  { front: "Mistral 5 Nano", back: "mistral-5-nano. 95.2B total / 6.7B active MoE. 1M context, 256K output, text + image in. $0.105 / $0.30 per 1M (cached input $0.0125). One H100 or H200." },
  { front: "Mistral 5 Flash", back: "mistral-5-flash. 422.1B total / 24.1B active MoE. 1M / 256K. $0.21 / $0.60 per 1M (cached input $0.025). 8× H100, 4× H200, 2× B200 or 2× B300." },
  { front: "The licence gate", back: "Mistral 5 Ecosystem Open-Weight License, a modified MIT. A Model-as-a-Service business or over $1B revenue in any 12 months needs a separate commercial licence for any use. Internal temporary testing and use through Mistral's products are exempt." },
  { front: "Serving settings", back: "Mistral's vLLM fork with --reasoning-parser mistral and --tool-call-parser mistral. reasoning_effort low / high (default) / max. temperature 1.0, top_p 1.0, min_p 0.005." },
  { front: "Preview caveats", back: "External red teaming still ongoing. Nano is sensitive to prompt formatting. No GA date or list of changes published." }
]} />

<Callout type="takeaways" items={[
  "Two open-weight MoEs, both with 1M context: Nano runs on one data-center GPU, Flash needs a multi-GPU node.",
  "'Modified MIT' has a real gate: Model-as-a-Service or over $1B revenue means a separate commercial licence for any use. Run the licence test before writing code.",
  "Nano's biggest edge over Haiku 5.5 is above 100K tokens. Flash ties DeepSeek V4.1 Flash on the index at half its peak output price, though DeepSeek's off-peak rate erases that edge.",
  "Use Mistral's vLLM fork and parsers. Generic templates may break reasoning and tool-call parsing.",
  "It's a preview: pin the revision, re-run evals on updates, and expect to re-tune prompts for format sensitivity."
]} />

## Sources & further reading

- [Mistral: Mistral 5 Nano and Mistral 5 Flash in public preview (release note, December 17, 2026)](https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview)
- [Mistral docs: Mistral 5 Nano](https://docs.mistral.ai/models/mistral-5-nano) and [Mistral 5 Flash](https://docs.mistral.ai/models/mistral-5-flash) model pages
- [Mistral docs: Pricing](https://docs.mistral.ai/inference/pricing)
- [Hugging Face: NemoChonk-Nano-95B-A7B-Preview model card](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) and [licence](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview/blob/main/LICENSE.md)
- [Hugging Face: NemoChonk-Flash-422B-A24B-Preview model card](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview)

## Next

- [Mistral Large 4 (Le Chonk)](/docs/models/mistral-large-4-le-chonk): Mistral's 1.05T flagship and its staged release
- [DeepSeek-V4.1-Flash](/docs/models/deepseek-v4-1-flash-open-weight-1m): the MIT-licensed open weight that Flash ties on the index
- [Local model or Claude?](/docs/models/local-or-claude-agent): when self-hosting is worth it
