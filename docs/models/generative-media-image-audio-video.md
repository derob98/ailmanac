# Generative Media: Image, Audio & Video AI

> Source: https://derob98.github.io/ailmanac/docs/models/generative-media-image-audio-video · AILmanac (CC BY 4.0) · last verified 2026-06-28

Beyond text chat — a map of AI for images, video, voice and music: the major tools, the durable skills, and the rights/ethics that matter.

<LevelBadge level="beginner" />

Most of AILmanac is about AI that **writes and reasons** — text models like Claude. But a whole other branch of AI **makes media**: pictures, video, voices and music from a prompt. This page is a provider-neutral **map** of that landscape: the archetypes, the notable tools (each verified to exist), how they differ from text LLMs, the skills that carry over, and the rights-and-ethics rules you can't skip.

<Callout type="objectives" items={[
  "Know the main archetypes of generative media — image, video, voice/music, speech-to-text — and a real tool in each",
  "Understand how media models differ from a text chat model like Claude",
  "Learn the durable skills: prompting for media, iteration, and reference inputs",
  "Respect the non-negotiables: usage rights, provenance/watermarking, and deepfake/consent ethics",
]} />

<VerifyNote lastVerified="2026-06-28" source="https://artificialanalysis.ai/">
Specific **model versions, capabilities, resolutions, prices and which tool is "best" change almost monthly** in generative media — even faster than in text. Treat any version number or price here as perishable. This page teaches the durable parts (archetypes + skills + ethics); for today's specifics check each tool's own page (linked in Sources) or an independent tracker like Artificial Analysis. Note also that products get **renamed, merged, or discontinued** — for example, OpenAI wound down the standalone Sora app first, and then shut down the Sora 2 Videos API itself on 2026-09-24 with no one-to-one replacement (per [OpenAI's deprecations page](https://developers.openai.com/api/docs/deprecations), checked 2026-12-28).
</VerifyNote>

## How media models differ from a text LLM

If you've only used a chat model, four differences matter:

- **Different output, different "correct."** A text model returns one mostly-deterministic best answer. A media model returns an **artifact** (an image, a clip, a voice take) where there is no single right answer — only ones you like more or less. You generate *several* and pick.
- **You usually can't edit the output by editing the prompt alone.** Tweaking one word can change the whole image. Real control comes from **reference inputs** (a starting image, a style image, a reference voice) plus tool-specific controls, not just words.
- **Seeds and variation are part of the workflow.** Many tools let you re-roll, vary, or lock a "seed" for reproducibility. Iteration is the norm, not a failure.
- **The cost unit is different.** Text bills by tokens; media bills by **image, second of video, or character/minute of audio** — and video especially can get expensive fast.

<Callout type="tip" items={[
  "Mental model: a text model is a writer who gives you the answer; a media model is a slot machine with a steering wheel — you pull, then steer with references and re-rolls until it's right.",
  "Generate a batch and curate. Your taste — knowing which of 4 outputs is best — is half the skill.",
]} />

## The map: archetypes and notable tools

Think in **archetypes** — the lineups shuffle constantly, the categories are stable. Every tool named below was verified to exist with a real URL (in Sources); specific versions are intentionally left vague because they churn.

### Image generation (text-to-image)

Turn a text prompt — and optionally reference images — into a still picture.

- **Midjourney** — closed, hosted; known for a strong default aesthetic and style/reference controls.
- **OpenAI image generation** (the DALL·E / GPT Image line) — closed, hosted; tightly integrated into ChatGPT and the API.
- **Google's Gemini image generation** ("Nano Banana") and **Imagen** — closed, hosted; wired into Gemini and Google Cloud.
- **Adobe Firefly** — closed, hosted; built for creative workflows and trained with **commercial use in mind** (see rights, below).
- **Stable Diffusion** (Stability AI) and **FLUX** (Black Forest Labs) — **open-weight** model families you can download and run yourself, the backbone of the local/open image ecosystem.

### Video generation (text/image-to-video)

Generate short clips — increasingly with synchronized audio — from a prompt or a starting image.

- **OpenAI Sora** — was a frontier video model; OpenAI discontinued the consumer app and then shut down the Sora 2 Videos API on 2026-09-24, with no one-to-one replacement. A textbook example of why availability goes stale.
- **Google Veo** — frontier video, with native audio in recent versions.
- **Runway** — a creative suite built around its Gen-series video models.
- **Kling** (by Kuaishou) and **Pika** — fast-moving video tools popular for social/short-form content.

### Voice, speech & music (audio)

- **ElevenLabs** — closed, hosted; lifelike text-to-speech and voice tools (voice cloning has real consent implications — see ethics).
- **Suno** and **Udio** — generate full songs (vocals + instrumentation) from a text prompt.
- **OpenAI Whisper** — the other direction: **speech-to-text** (transcription). It's **open-weight** (MIT-licensed), so you can run it yourself or call a hosted API. Speech-to-text is the quiet workhorse behind captions, voice notes, and meeting transcripts.

<Callout type="tip" items={[
  "The single biggest fork (same as for text models): CLOSED hosted tools (often the best quality, least setup) vs OPEN-WEIGHT models like Stable Diffusion, FLUX and Whisper that you can self-host for privacy, control, and lower cost at scale.",
  "Don't pick by leaderboard. For your actual look/sound, generate a few real examples in 2-3 tools and judge with your own eyes and ears.",
]} />

## How to get a good result from a media model

The workflow is more like a photo shoot than a Google search. These steps are tool-agnostic (for what OpenAI's, Google's and FLUX's own guides say, vendor by vendor, see [Prompting image & video models](/docs/models/prompting-image-and-video-models)):

<Steps items={[
  {title: "Describe subject, then context", body: "Lead with the main subject, then add setting, action, and mood. 'A red fox' is weak; 'a red fox curled asleep in fresh snow, soft morning light' gives the model something to work with."},
  {title: "Specify the medium and style", body: "Say what KIND of image/video/voice it is: photo vs illustration vs 3D render; camera/lens or art style; for audio, the genre, tempo, and emotional tone. Style is where most of the look lives."},
  {title: "Add reference inputs when you can", body: "A starting image, a style-reference image, or a reference voice clip controls the result far more reliably than adjectives. This is the durable skill text-only prompters miss."},
  {title: "Generate a batch, then curate", body: "Produce several variations. Pick the closest one — your taste is part of the tool. Don't expect the first roll to be the keeper."},
  {title: "Iterate narrowly", body: "Change ONE thing at a time (lighting, or pose, or palette) and re-roll, or use the tool's edit/vary/inpaint features. Rewriting the whole prompt every time loses what was working."},
  {title: "Check rights and provenance before you ship", body: "Confirm the license covers your use (commercial?), and keep/attach provenance (Content Credentials) so the asset is traceable. Disclose that it's AI-generated where that matters."},
]} />

<PromptCard title="Example image-generation prompt (medium → subject → style → details)">{`A cinematic wide-angle photograph of a lighthouse on a rocky cliff
at golden hour, waves crashing below, dramatic storm clouds parting.
Style: moody, high dynamic range, shot on a 24mm lens, shallow depth of field.
Mood: hopeful, epic. Aspect ratio 16:9.

Tip: if the result is close, change ONE element next pass
(e.g. "blue hour" instead of "golden hour") and re-roll —
or add a reference image to lock the look.`}</PromptCard>

## Rights, provenance & ethics — the non-negotiables

Media AI raises issues text chat usually doesn't. Treat these as part of the job, not an afterthought.

**Usage & commercial rights.** Every tool has its own license, and they differ a lot. Some restrict commercial use, some grant it only on paid tiers, and outputs can resemble copyrighted or trademarked work. Adobe Firefly, for instance, leans on training data chosen with commercial safety in mind — but you should still **read the actual license for the tool and tier you're on** rather than assume.

**Provenance & watermarking.** A growing standard, **C2PA / Content Credentials**, attaches tamper-evident "nutrition label" metadata recording how an asset was made and edited. Many major image and video tools now embed it. Keep that provenance intact, and prefer tools that support it — it's becoming the norm for trustworthy media.

**Deepfakes, voices & consent.** Realistic face- and voice-generation can impersonate real people. Don't clone a voice or likeness without explicit consent, never use generated media to deceive, and follow the law in your jurisdiction. Voice-cloning consent and disclosure of AI-generated content aren't just etiquette — increasingly they're legal requirements.

<Callout type="warning" items={[
  "Generated media can carry usage-rights limits and deepfake/consent risks — check each tool's license and disclose AI-generated content."
]} />

## What transfers from your text-AI skills

Good news: a lot of what you already know carries over.

- **Clear, specific prompting** — being concrete about what you want beats vague wishes, in every modality.
- **Iteration over one-shot** — the same "draft, critique, refine" loop you'd use with Claude applies, just with re-rolls and reference images instead of follow-up messages. See [Prompting basics](/docs/prompting/basics).
- **Choosing the right tool for the task** — the framework from [Choosing a model](/docs/models/choosing-a-model) (constraints first, then a tiny real-world test) works just as well for media.
- **Understanding what the model actually is** — knowing these are pattern-learners, not magic, keeps your expectations and your ethics straight. See [Foundations](/docs/foundations).

## Check yourself

<Quiz title="Check yourself" questions={[
  {
    q: "What's the most reliable way to control the look of a media model's output — beyond words?",
    options: [
      "Writing a much longer prompt",
      "Providing reference inputs (a starting image, style image, or reference voice)",
      "Lowering the temperature",
      "Asking the model to try harder"
    ],
    answer: 1,
    explain: "Reference inputs steer image/video/voice generation far more reliably than adjectives. This is the durable skill text-only prompters often miss."
  },
  {
    q: "Which of these is an OPEN-WEIGHT tool you can download and run yourself?",
    options: [
      "Midjourney",
      "OpenAI Sora",
      "Stable Diffusion / FLUX / Whisper",
      "ElevenLabs"
    ],
    answer: 2,
    explain: "Stable Diffusion and FLUX (image) and Whisper (speech-to-text) are open-weight, so you can self-host them. Midjourney and ElevenLabs are closed, hosted services, as Sora was before its shutdown."
  },
  {
    q: "What is C2PA / Content Credentials?",
    options: [
      "A subscription tier for premium models",
      "A benchmark that ranks image quality",
      "An open standard that attaches tamper-evident provenance metadata to media",
      "A type of GPU used to render video"
    ],
    answer: 2,
    explain: "C2PA / Content Credentials is a provenance standard — a 'nutrition label' recording how an asset was created and edited, designed to be tamper-evident."
  },
  {
    q: "Before using AI-generated media commercially, the safest move is to:",
    options: [
      "Assume anything you generate is free to use",
      "Read the actual license for the specific tool and tier you're on",
      "Only worry about it if someone complains",
      "Remove any metadata so it can't be traced"
    ],
    answer: 1,
    explain: "Licenses vary widely by tool and even by pricing tier, and some restrict commercial use. Read the real terms — and keep provenance intact rather than stripping it."
  }
]} />

## Flashcards

<Flashcards cards={[
  { front: "How does a media model differ from a text LLM at output time?", back: "It returns an artifact with no single 'correct' answer — you generate several variations and curate, rather than getting one best response." },
  { front: "Image archetype: name a closed tool and an open-weight one.", back: "Closed/hosted: Midjourney, OpenAI image gen, Google Gemini image, Adobe Firefly. Open-weight (self-hostable): Stable Diffusion, FLUX." },
  { front: "What does Whisper do, and what's special about its license?", back: "Speech-to-text (transcription) — the opposite direction from TTS. It's open-weight (MIT), so you can run it yourself or via a hosted API." },
  { front: "Most reliable control lever beyond the prompt text?", back: "Reference inputs: a starting image, a style-reference image, or a reference voice clip." },
  { front: "What is C2PA / Content Credentials?", back: "An open provenance standard that attaches tamper-evident metadata describing how media was created and edited — a 'nutrition label' for content." },
  { front: "Two ethics rules for voices and faces?", back: "Get explicit consent before cloning a real voice or likeness, and disclose AI-generated content — both increasingly legal requirements, not just etiquette." }
]} />

<Callout type="takeaways" items={[
  "Generative media is a separate branch of AI from text chat: it makes images, video, voice and music, and you steer it with references and re-rolls, not just words.",
  "Think in archetypes — image, video, voice/music, speech-to-text — and remember the closed-vs-open-weight fork (e.g. Midjourney vs Stable Diffusion/FLUX; hosted TTS vs open Whisper).",
  "The durable skills transfer from text AI: specific prompting, iteration, and choosing the right tool for the task.",
  "Rights and ethics are part of the work: check the license for your tool and tier, keep provenance (C2PA/Content Credentials), get consent for voices/likenesses, and disclose AI-generated media.",
  "Specifics rot fast — verify versions, prices and capabilities against each tool's own page before relying on them."
]} />

## Sources & further reading

- Midjourney — https://www.midjourney.com/
- OpenAI image generation (DALL·E 3) — https://openai.com/index/dall-e-3/
- OpenAI Image generation API guide — https://platform.openai.com/docs/guides/image-generation
- Google — Gemini image generation ("Nano Banana") — https://gemini.google/overview/image-generation/
- Google DeepMind — Veo (video) — https://deepmind.google/models/veo/
- Adobe Firefly — https://firefly.adobe.com/
- Black Forest Labs — FLUX — https://bfl.ai/
- OpenAI Sora — https://openai.com/index/sora/
- Runway — https://runwayml.com/
- Kling (Kuaishou) — https://kling.ai/
- MiniMax H3 / Hailuo 3.0 — https://huggingface.co/MiniMaxAI/MiniMax-H3 · deep dive: [MiniMax H3 open-weight omni video model](/docs/models/minimax-h3-open-video-model)
- Pika — https://pika.art/
- ElevenLabs — https://elevenlabs.io/
- Suno — https://suno.com/
- Udio — https://www.udio.com/
- OpenAI Whisper (open-source speech-to-text) — https://github.com/openai/whisper
- C2PA — Coalition for Content Provenance and Authenticity — https://c2pa.org/
- Content Credentials — https://contentcredentials.org/
- Artificial Analysis (independent model/price tracker) — https://artificialanalysis.ai/


## Next

- [Prompting image & video models](/docs/models/prompting-image-and-video-models) — what the official guides agree on and where they split: parameters vs words, negative prompts, text, edits, video timing
- [MiniMax H3 (Hailuo 3.0): The Open-Weight Omni Video Model](/docs/models/minimax-h3-open-video-model)
- [AI explainer videos: the code-driven pipeline](/docs/models/ai-explainer-videos-code-driven) — the other way to make video: a coding model writes a deterministic animation program, so text stays sharp, numbers stay correct, and you can re-render after an edit
- [World models: what you can actually build today](/docs/models/world-models-spatial-intelligence) — the modality past video: interactive frame generators capped at 60 seconds, versus 3D generators that hand you exportable Gaussian splats
