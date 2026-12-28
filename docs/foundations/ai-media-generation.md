# AI Media Generation (Images, Audio, Video)

> Source: https://derob98.github.io/ailmanac/docs/foundations/ai-media-generation · AILmanac (CC BY 4.0) · last verified 2026-08-02

Where image/audio/video generation fits — and where Claude does and doesn't.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Tell apart understanding media (input) from generating media (output)",
  "Know the three generation categories: image, audio, video",
  "Use Claude as the director: briefs, prompts, shot lists, and critique",
  "Remember the responsible-use basics: rights, consent, disclosure",
]} />

<VerifyNote lastVerified="2026-08-02" source="https://platform.claude.com/docs">
Which media a given Claude model can take as input or produce changes over time — confirm current multimodal capabilities in the official docs.
</VerifyNote>

Most of this site is about working with **text** (and reading images/PDFs). But "AI" also means **generating** images, audio, and video. Here's how that fits — and an honest note on where Claude sits.

## Two different things: understanding vs generating

- **Understanding media (input).** Claude is **multimodal**: it can *look at* images and read PDFs to analyze, extract, and describe them — see [Vision, PDF & File Input](/docs/api/vision-pdf-files).
- **Generating media (output).** Creating *new* images, audio, or video is a **different class of model** (diffusion/audio/video models), often from other tools/providers. Treat "make me an image" as a separate capability from "reason about this image."

:::note[Where Claude fits]
Claude's strength is language and reasoning (and understanding visual input). For *producing* images/audio/video you'll generally use dedicated generative tools. Claude is excellent as the **director**: writing the detailed prompts, briefs, shot lists, and scripts those tools consume — and critiquing the results.
:::

## The landscape (categories, not endorsements)

- **Image generation** — text-to-image models for art, mockups, marketing visuals.
- **Audio** — text-to-speech (voices), music generation, transcription (speech-to-text).
- **Video** — text-to-video and image-to-video, advancing quickly.

We don't rank specific products here (they change monthly); evaluate them like any model — [Choosing a Model & Provider](/docs/foundations/choosing-a-model-provider). For a provider-neutral map of the actual tools, see [Generative media: image, audio, video](/docs/models/generative-media-image-audio-video).

## Using Claude to get better media

The director loop, in four moves:

<Steps items={[
  {title: "Brief", body: "Tell Claude what the asset is for, who sees it, the format (still, clip, voiceover) and any hard constraints like aspect ratio or brand colors."},
  {title: "Prompt-craft", body: "Ask Claude to turn the rough idea into a rich, specific generation prompt: subject, style, lighting, composition. For video or audio, ask for a script, scene breakdown, or shot list instead."},
  {title: "Generate elsewhere", body: "Paste the prompt into the dedicated image, audio, or video tool and produce a few variations."},
  {title: "Critique and iterate", body: "Describe what's off (or attach the result, since Claude can read images) and have Claude refine the prompt, changing one thing at a time."},
]} />

<PromptCard title="Claude as the director (paste into Claude, then use the output in your image tool)">{`I need an image for [where it will be used, e.g. a blog header about remote work].
Audience: [who]. Format: [aspect ratio, e.g. 16:9]. Constraints: [brand colors, no text in image, etc.].

Write 3 alternative image-generation prompts. Each one should name:
the subject, the setting, the style or medium (photo, illustration, 3D),
lighting, camera framing, and mood. Keep each under 80 words.
Then tell me which one you'd pick and why.`}</PromptCard>

Want vendor-by-vendor detail on how image and video models read prompts (and the parameters that do what words can't)? See [Prompting image & video models](/docs/models/prompting-image-and-video-models).

## Responsible use

Generated media raises real issues: rights/licensing of outputs, deepfakes and consent, and disclosure. Use it ethically and label AI-generated media where it matters — see [Responsible Use](/docs/security/responsible-use).

<Quiz title="Check yourself" questions={[
  {
    q: "You want Claude to help with a new marketing image. What role does Claude play best?",
    options: [
      "It renders the final image itself",
      "The director: writing the prompt, brief, or shot list, and critiquing results",
      "It replaces the need to check licensing",
      "None, because it can't work with images at all"
    ],
    answer: 1,
    explain: "Generating media is a different class of model. Claude's strength is language and reasoning, so it writes the prompts and briefs those tools consume and critiques what comes back."
  },
  {
    q: "Claude analyzing a screenshot you upload is an example of...",
    options: [
      "Generating media (output)",
      "Understanding media (input)",
      "Text-to-video",
      "Speech-to-text"
    ],
    answer: 1,
    explain: "Claude is multimodal on the input side: it can look at images and read PDFs. Producing new images is the separate, generation side."
  },
  {
    q: "Which of these is part of responsible use of generated media?",
    options: [
      "Assuming every output is free to use commercially",
      "Cloning a real person's voice without asking",
      "Checking the output's rights and labeling AI-generated media where it matters",
      "Removing provenance metadata before publishing"
    ],
    answer: 2,
    explain: "Rights and licensing, consent around deepfakes, and disclosure are the three issues the page flags."
  },
]} />

<Callout type="tip" items={[
  "Understanding media and generating media are different capabilities, usually from different models.",
  "Let Claude direct: brief, prompt, critique, then iterate one change at a time.",
  "Check rights, get consent for real likenesses or voices, and disclose AI-generated media.",
]} />

## Next

- [Prompting image & video models](/docs/models/prompting-image-and-video-models)
- [Vision, PDF & File Input](/docs/api/vision-pdf-files)
- [Responsible Use, Ethics & Verification](/docs/security/responsible-use)
