# Qwen4-35B-A3B: the \"35B\" Model That Downloads as 57B, and How to Run It Right

> Source: https://derob98.github.io/ailmanac/docs/models/qwen4-35b-a3b-open-weight-local · AILmanac (CC BY 4.0) · last verified 2026-12-07

Alibaba's first open-weight Qwen4 (4 December 2026, Apache 2.0) is a 1M-context multimodal MoE. The name says 35B; the safetensors hold 56.8B parameters, so a 4-bit GGUF is about 33 GB, not 20. This page explains the hybrid architecture that keeps a 1M-token KV cache near 21 GB, the 20.5B n-gram table you can push to SSD, the tokenizer split that changes token IDs, the preserved-thinking protocol, and the settings that actually matter.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={["Size the hardware correctly: why a model called 35B-A3B is a 114 GB BF16 download and a ~33 GB 4-bit GGUF","Understand the three architecture choices that make 1M tokens of context affordable on one machine, and estimate the KV cache yourself from config.json","Know which part of the model can live on SSD with little speed cost, and why","Avoid the protocol gotchas: preserved thinking, the Jinja-compat tokenizer that produces different token IDs, and tool arguments that come back as strings","Pick reasoning effort, sampling and speculative-decoding settings from the source rather than from habit"]} />

On 4 December 2026 the Qwen team put the first open-weight model of the
Qwen4 series on Hugging Face: **Qwen4-35B-A3B**, Apache 2.0, text plus image
plus video input, and a native 1,048,576-token context window. Three days
later the repository has passed 6,000 likes and 100,000 downloads, with
day-0 support in transformers, llama.cpp, Ollama, MLX, vLLM and SGLang.

Most coverage repeats the name and the benchmark chart. The more useful
facts sit lower in the model card and in the Hugging Face launch post. Start
with the one that decides whether it runs on your machine at all.

<VerifyNote lastVerified="2026-12-07" source="https://huggingface.co/Qwen/Qwen4-35B-A3B">
Parameter counts, layer layout, sampling defaults and reasoning-effort levels come from the official model card and `config.json`. File sizes come from the Hugging Face API for `Qwen/Qwen4-35B-A3B` and `ggml-org/Qwen4-35B-A3B-GGUF`, and from the Ollama `qwen4` tag list, all read on 7 December 2026. Throughput numbers are the Hugging Face launch post's own benchmarks, not independent measurements. Engine flags change quickly, so check the linked recipes before you copy one.
</VerifyNote>

## The one-sentence version

Qwen4-35B-A3B is a 256-expert MoE that does little compute per token
(the model card says 3B active, the Hugging Face post says about 3.8B),
but it carries a 20.5B-parameter n-gram lookup table and a 2B
multi-token-prediction head on top of its 35B "main" weights. You download
and store about 57B parameters, while the per-token work and the KV cache stay
small, because only one layer in four keeps one.

## Gotcha 1: "35B" is not what you download

The model card lists the parameters as *"35B with 3B activated, plus 20B
n-gram embedding and 2B MTP"*. The name only counts the first number.
The safetensors metadata on the Hub adds up to **56,823,261,808 BF16
parameters**, which is **113.6 GB** on disk. Quantized builds scale from that
total, not from 35B:

| Build | Size (read 2026-12-07) | Source |
|---|---|---|
| BF16 safetensors | 113.6 GB | `Qwen/Qwen4-35B-A3B` |
| GGUF Q8_0 | ~49.0 GB, plus 0.6 GB vision projector | `ggml-org/Qwen4-35B-A3B-GGUF` |
| GGUF Q4_K_M | ~32.9 GB, plus 0.6 GB vision projector | `ggml-org/Qwen4-35B-A3B-GGUF` |
| GGUF Q2_K | ~27.9 GB | `ggml-org/Qwen4-35B-A3B-GGUF` |
| Ollama `qwen4:latest` / `35b-a3b` | 36–37 GB | ollama.com/library/qwen4 |
| MTP drafter (optional) | 1.1 GB (Q4_0) to 3.8 GB (BF16) | `ggml-org/Qwen4-35B-A3B-GGUF` |

The practical consequence: a 35B dense model at 4 bits is usually a
20 GB file that fits a 24 GB GPU. This one is not. If you sized a machine
from the name, a 24 GB card or a 32 GB Mac will not hold the default Ollama
tag together with a useful context. Plan for 48 GB of unified memory or more,
or for offloading (see Gotcha 2).

Note also that Q2_K saves only about 5 GB over Q4_K_M. That is our reading
of the file list, and it suggests that much of the file does not shrink much
at lower bit widths. Dropping to 2 bits buys little room and costs quality.

## How it gets 1M tokens of context onto one machine

The decoder is ten repeats of a four-layer block: three **Gated DeltaNet**
layers, then one **Qwen Sparse Attention (QSA)** layer, each followed by an
MoE block. The two layer types handle memory in different ways:

- **Gated DeltaNet** is a linear-attention layer. It keeps a fixed-size
  memory and updates it with each token, so it does not grow a KV cache
  however long the context gets.
- **QSA** layers can look back at any earlier token. A small indexer
  averages keys over groups of four tokens and picks up to 512 groups per
  query, so each attention step reads at most about 2,048 real tokens
  instead of all of them.

You can estimate the KV cache yourself from `config.json`. Only the 10 QSA
layers store keys and values: 2 KV heads × 256 dimensions × 2 (K and V) ×
2 bytes = **20,480 bytes per token**. At 1,048,576 tokens that comes to about
**21 GB in BF16**. If all 40 layers kept a cache with the same shape, it
would be about 86 GB. This is our own arithmetic from the published config,
and it leaves out the small indexer cache and the fixed DeltaNet state.
Engines can shrink it further: the vLLM recipe in the launch post stores the
KV cache as `nvfp4` and the indexer keys as `fp8`.

The trade-off is that sparse attention only reads the tokens the indexer
picks. Whether that is good enough for *your* long-document task is
something to test, not assume. The page on
[Strata and Qwen3.8-Flash-Next](/docs/models/strata-qwen-flash-next-gaming-gpu)
shows how a KV setting can pass needle tests while losing accuracy on real
documents. The same caution applies here.

## Gotcha 2: over a third of the model is a lookup table

Layer 2 contains the **per-layer n-gram embedding (PLE)**, a 20.5B-parameter
table indexed by the last two and last three tokens. According to the
Hugging Face post, each token reads just **16 rows** of it (eight for the
bigram, eight for the trigram), gates them, and adds them to the residual
streams.

That access pattern is why the table is the natural thing to move off the
GPU. It accounts for over a third of the parameters you store but almost none
of the per-token compute, and each step touches a few kilobytes of it. The
oMLX runtime for Apple Silicon already supports **PLE offloading to SSD**, per
the same post. For other engines, check their Qwen4 notes before you assume
the same option exists. We did not confirm a llama.cpp equivalent.

## Gotcha 3: the tokenizer has two paths, and they disagree on IDs

Qwen ships a **reference tokenizer** (`encoding_qwen4.py`, needs `tiktoken`
and `trust_remote_code=True`) and recommends it. A Jinja chat template is
included under `tokenizer-compat/` *for backward compatibility only*.

The difference is in how control tokens are recognised. The reference
implementation tells real control tokens apart from the same characters
typed in content. Its own example shows `<think>` inside a user message
being tokenized as ordinary text, not as the reasoning delimiter. The
compat path renders the same *string*, but the tokenizer README warns that
the resulting **token IDs can differ**.

Two consequences follow, the second being our inference:

1. If you compare outputs or log-probs across engines (for example
   transformers against a GGUF build that uses the Jinja template), small
   differences can come from the tokenization path, not the weights.
2. Text that *looks* like a control token, coming from a user, a web page
   or a tool result, is handled safely only by the path that separates the two.
   If you feed untrusted content into a local agent, prefer engines and
   modes that use the reference encoding, and read
   [GGUF malware: the chat template is a program](/docs/security/gguf-chat-template-malware)
   for the template-side risks.

A second, quieter compat issue concerns **tool arguments**. The compat
response parser keeps parameter text as written. A value like `75001` stays
a string unless you pass the same `tools=` schemas to a transformers parser
that supports them (the README says it was tested with 5.24.0). Older parsers,
5.13.0 included, return strings. Validate types in your tool handler rather
than trusting the parse.

## Gotcha 4: thinking is preserved by default, and your client must cooperate

Qwen4 thinks by default at `reasoning_effort="high"`, with
`preserve_thinking` **on**. The official example appends the assistant's
`reasoning_content` back into the message history alongside its
`content`. Many OpenAI-compatible chat clients drop reasoning fields when
they rebuild history. With such a client, the model never sees its earlier
reasoning, even though the setting says it is preserved. This is our
inference from the protocol, so check what your client actually sends.

The effort levels are `xhigh`, `high` (default), `low` and `off`.
`enable_thinking=False` still works and equals `off`. The model may also
answer directly without thinking when it judges a task simple, even above
`off`. The model card warns that **lower effort is not automatically faster
in agent loops**. Shallower analysis can cause more failures and retries,
which can raise total time and tokens. Measure the time to finish the whole
task, not the time per turn.

## Settings that matter

<Steps items={[{title: "Pick sampling by mode, not by habit", body: "Thinking: temperature 1.0, top_p 0.95, top_k 20, presence_penalty 0. Non-thinking: temperature 0.7, top_p 0.80, top_k 20, presence_penalty 1.5. The card allows presence_penalty from 0 to 2 against endless repetition, but warns that high values can cause language mixing."}, {title: "Give it room to finish", body: "For agentic work inside the 1M window, the card suggests up to 262,144 tokens of reasoning and 131,072 of final answer where your framework lets you cap them separately. A low max_tokens cuts thinking runs short."}, {title: "Turn on the MTP drafter", body: "The model includes its own multi-token-prediction head. In llama.cpp: --spec-type draft-mtp --spec-draft-n-max 3. The launch post measured +22% generation speed with Q4 on an Apple M5. vLLM and SGLang recipes use 2 draft tokens."}, {title: "Raise the video budget only when you need it", body: "The shipped video preprocessor is deliberately conservative. For hour-long videos the card recommends longest_edge 469762048 (about 224k video tokens) in video_preprocessor_config.json, or the matching engine override."}, {title: "Use the dedicated parsers", body: "In vLLM and SGLang, serve with --tool-call-parser qwen4 and --reasoning-parser qwen4. A generic parser can split reasoning and tool calls incorrectly."}]} />

<PromptCard title="Local quick start (llama.cpp, Q4 with MTP drafter)">{`llama serve -hf ggml-org/Qwen4-35B-A3B-GGUF:Q4_K_M \\
  --spec-type draft-mtp --spec-draft-n-max 3

# then, from any OpenAI-compatible client:
curl http://localhost:8080/v1/chat/completions -H "Content-Type: application/json" -d '{
  "model": "qwen4",
  "messages": [{"role": "user", "content": "Summarise this repo layout"}],
  "chat_template_kwargs": {"reasoning_effort": "low"}
}'`}</PromptCard>

The equivalent with Ollama is `ollama run qwen4`. It pulls the 36–37 GB
default tag, so check your free memory first.

## How fast, on what

The Hugging Face launch post reports, for BF16 on a **single H200 (141 GB)**
with MTP speculative decoding:

| Engine | One request | 64 concurrent requests |
|---|---|---|
| vLLM | ~330 tok/s, ~90 ms to first token | ~2,660 output tok/s |
| SGLang | ~260 tok/s, ~80 ms to first token | ~2,180 output tok/s |

These are the vendors' numbers on datacenter hardware. On a Mac or a
consumer GPU, expect a fraction of that. The +22% from MTP on an M5 is the
only Apple Silicon figure published so far.

## A training lesson inside the launch post

The Hugging Face post includes a small RL fine-tuning recipe (TRL's async
GRPO, LoRA) that teaches the model to triage security alerts. Its own result
is a useful warning. On 12 held-out tasks the base model passed **4**, the
adapter after 50 updates passed **6**, and the adapter after 100 updates
passed **3**, below the base model, *while training reward kept rising*.
Keep a held-out evaluation and choose checkpoints with it, not with the
reward curve.

## When to reach for it

- **Good fit:** a private, Apache-licensed local model for long documents,
  screenshots or video, on a 48 GB+ Mac or a single large GPU, and
  self-hosted serving where small per-token compute makes high concurrency
  cheap.
- **Think twice:** 24 GB cards without offloading; workloads where every
  token of a long context must be read exactly; tasks where frontier
  quality matters more than privacy or cost. For those, see
  [Local or Claude for agent work](/docs/models/local-or-claude-agent).
- **Compare first:** the bigger Qwen3.8-Flash-Next uses the same family of
  architecture. The Hugging Face post calls the new model *comparable or
  better in some tasks*, which means it does not always win.

<Flashcards title="Qwen4 vocabulary" cards={[{front: "A3B", back: "About 3B parameters active per token (the HF post says ~3.8B). It describes compute per token, not file size."}, {front: "PLE (per-layer n-gram embedding)", back: "A 20.5B-parameter lookup table in layer 2, indexed by recent bigrams and trigrams. Each token reads 16 rows, so it can be offloaded cheaply."}, {front: "Gated DeltaNet", back: "Linear-attention layer with a fixed-size memory. Three of every four Qwen4 layers, and it grows no KV cache."}, {front: "QSA (Qwen Sparse Attention)", back: "One layer in four. An indexer picks up to 512 four-token groups, so each step attends to at most about 2,048 tokens anywhere in the context."}, {front: "MTP", back: "Multi-token prediction head (about 2B parameters) that drafts tokens for speculative decoding."}, {front: "preserve_thinking", back: "On by default. Earlier reasoning_content stays in the history, but only if your client sends it back."}]} />

## Quiz

<Quiz questions={[{q: "Why does the default 4-bit Qwen4-35B-A3B build need roughly 33–37 GB rather than ~20 GB?", options: ["Ollama stores it in BF16", "The model stores ~56.8B parameters: 35B main weights plus a 20.5B n-gram table and a 2B MTP head", "The 1M context is preallocated in the file", "The vision encoder is 15 GB"], answer: 1, explain: "The name counts only the main weights. The safetensors hold 56.8B parameters, and quantized files scale from that total."}, {q: "Roughly how large is the BF16 KV cache at the full 1M-token context, by the config arithmetic?", options: ["About 2 GB", "About 21 GB", "About 86 GB", "About 340 GB"], answer: 1, explain: "Only the 10 QSA layers keep KV: 2 heads × 256 dims × 2 × 2 bytes = 20,480 bytes per token, about 21 GB at 1M tokens. With all 40 layers it would be about 86 GB."}, {q: "Which part of the model is the best candidate for SSD offload, and why?", options: ["The MoE experts, because they are sparse", "The QSA layers, because they are few", "The PLE table, because each token reads only 16 of its rows", "The vision encoder, because it is optional"], answer: 2, explain: "The n-gram table is over a third of the stored parameters, but each step reads only a few kilobytes of it. oMLX already supports offloading it to SSD."}, {q: "You set reasoning_effort to low in a multi-step agent to save time, and total runtime goes up. What does the model card say?", options: ["That's a bug", "Lower effort can mean more failures and retries, so the whole task can take longer", "Low disables tools", "Low is only supported in SGLang"], answer: 1, explain: "Per-turn latency drops, but shallower analysis can add retries. Measure time to finish the whole task."}, {q: "A tool call returns the zip code 75001 as the string '75001' when your schema says integer. Most likely cause?", options: ["The model ignores schemas", "You used the Jinja-compat parser without passing tools= to a parser that supports typed arguments", "MTP decoding corrupts numbers", "Integers are unsupported in Qwen4"], answer: 1, explain: "The compat parser keeps parameter text as written. Pass the same tool schemas to a parser that supports them, or convert types in your handler."}]} />

## Sources & further reading

- [Qwen/Qwen4-35B-A3B model card](https://huggingface.co/Qwen/Qwen4-35B-A3B): parameter breakdown, layer layout, sampling, reasoning effort, output-length and video advice
- [Qwen4 tokenizer README](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/README-tokenizer.md): reference encoding against Jinja compat, token-ID differences, typed tool-argument parsing
- [`config.json`](https://huggingface.co/Qwen/Qwen4-35B-A3B/blob/main/config.json): the layer types and head sizes behind the KV-cache estimate
- [Hugging Face launch post: Qwen4](https://huggingface.co/blog/qwen4): QSA indexer, PLE lookups, engine recipes, MTP speed-up, H200 throughput, TRL GRPO example
- [ggml-org/Qwen4-35B-A3B-GGUF](https://huggingface.co/ggml-org/Qwen4-35B-A3B-GGUF): official GGUF quants, vision projector, MTP drafter files
- [Ollama library: qwen4](https://ollama.com/library/qwen4/tags): tag sizes
- [vLLM recipe](https://recipes.vllm.ai/Qwen/Qwen4-35B-A3B) and [SGLang cookbook](https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B)
- [heise: Qwen4 opens up](https://www.heise.de/en/news/Qwen4-opens-up-Alibaba-releases-model-with-open-weights-11549776.html): launch news coverage

## Next

- [Run models locally with Ollama](/docs/models/run-models-locally-ollama): the practical starting point if you have never served a local model
- [Strata: a 125B MoE at 94 tok/s on a 12 GB card](/docs/models/strata-qwen-flash-next-gaming-gpu): the bigger sibling architecture, and the quality bill of aggressive local tricks
- [DeepSeek, Qwen & the open models](/docs/models/deepseek-qwen-open-models): where Qwen sits in the open-weight landscape
