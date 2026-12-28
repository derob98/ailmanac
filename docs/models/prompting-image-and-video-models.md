# Prompting Image & Video Models: What the Official Guides Agree On (and Where They Split)

> Source: https://derob98.github.io/ailmanac/docs/models/prompting-image-and-video-models · AILmanac (CC BY 4.0) · last verified 2026-12-28

A cross-vendor prompting guide for image and video generation, built from OpenAI's, Google's and Black Forest Labs' own docs: the shared anatomy, the parameters words can't replace, negative prompts, text in images, edits, references, and video timing.

<LevelBadge level="intermediate" />

You know how to prompt a chat model. Image and video models read prompts differently: some settings only work as API parameters, some vendors have no negative-prompt field at all, and an edit prompt that's too descriptive changes things you wanted kept. This page puts the official prompting guides from OpenAI, Google and Black Forest Labs (FLUX) side by side, keeps what they agree on, and flags where they disagree.

<Callout type="objectives" items={[
  "Write a media prompt with the anatomy every vendor guide recommends",
  "Know which controls are API parameters, not words (size, duration, transparency, count)",
  "Handle 'don't include X' correctly per vendor, since the guides disagree",
  "Get legible text into an image or video",
  "Edit without collateral damage, and use reference images by number and role",
  "Control video: single shot vs cuts, timing, audio, dialogue",
]} />

<VerifyNote lastVerified="2026-12-28" source="https://developers.openai.com/api/docs/guides/image-generation">
Built from the official guides listed under Sources, read on 2026-12-28: OpenAI's image generation guide and GPT-Image-2.6 prompting cookbook, Google's Nano Banana image generation page, Gemini Omni Flash video page and Imagen prompt guide (Vertex AI), and Black Forest Labs' FLUX 3 Image prompting guide. **Model names and limits churn monthly in media AI.** Two examples from 2026: OpenAI shut down the Sora 2 Videos API on 2026-09-24 with no one-to-one replacement (per [OpenAI's deprecations page](https://developers.openai.com/api/docs/deprecations)), and Google's Gemini API replaced the Veo 3.1 Preview with Gemini Omni Flash (per the [Gemini API video page](https://aistudio.google.com/docs/video)). The techniques below are the durable part; check each vendor's page for current model IDs and numbers. Midjourney's and Runway's help centers block automated reading, so they aren't cited here.
</VerifyNote>

## Words, parameters, or a reference image?

The first decision for any control is *where* it goes. The guides are consistent about this, and getting it wrong is the most common reason a "good" prompt fails.

```mermaid
flowchart TD
    A[Something you want to control] --> B{Is it a setting?<br/>size, aspect ratio, duration,<br/>transparency, number of outputs}
    B -- yes --> P[Set the API parameter.<br/>Prose alone won't do it]
    B -- no --> C{Can you show it?<br/>a face, a product, a style}
    C -- yes --> R[Attach a reference image<br/>and name its role in the prompt]
    C -- no --> D{Is this an edit<br/>of an existing output?}
    D -- yes --> E[Short prompt: change only X,<br/>keep everything else the same]
    D -- no --> W[Describe it in words:<br/>subject, setting, style, light, camera]
```

Concrete cases from the guides:

- **Duration is a parameter.** OpenAI's (now archived) Sora guide said it plainly: writing "make it longer" in the prompt does nothing; length was set by the `seconds` parameter. Gemini Omni Flash takes duration in `response_format` too.
- **Transparency is a parameter.** Both OpenAI and Google say to set the `background` parameter to transparent and describe only the subject. Asking in words for a "checkerboard" or "transparent background" gets you a *drawn* checkerboard, which is not an alpha channel. OpenAI also tells you to verify the decoded alpha before shipping.
- **Aspect ratio is a parameter, but the prompt must agree with it.** FLUX's guide shows why: an ultra-wide frame needs content across the width ("cliffs on one side, sea on the other"). The same prompt squeezed into 9:16 has nowhere to put both sides.
- **Count is a parameter.** Google's limitations note that Nano Banana won't always produce the number of images you ask for in prose; use the request's count setting where one exists (OpenAI's is `n`).

## The anatomy every guide recommends

Strip the vendor branding off and the recommended structure is the same: **what it is, what's in it, how it looks, and what it's for.**

| Element | What to write | Why (from the guides) |
| --- | --- | --- |
| Medium first | "black-and-white film photograph", "flat vector illustration", "3D render" | FLUX's launch captions put medium and style first; OpenAI says to state "photorealistic" or "real photograph" explicitly when you want it |
| Subject and placement | who or what, and *where* each thing sits | FLUX: use sentences for relationships, like who holds what and what stands behind what |
| Setting | location, time of day, background | Google Imagen guide: start from subject, context and background, style |
| Light | source, direction, soft or hard | All three guides treat lighting as a primary control |
| Camera | shot type, angle, lens | Google and FLUX both use shot and lens language; OpenAI calls camera specs appearance cues, not exact physics |
| Purpose | "a logo for a high-end minimalist skincare brand" | Google's Nano Banana best practices: explain the intent; it changes the output |

Two rules that sound opposite but aren't:

- **Short prompts work.** FLUX 3 Image expands a short prompt into a detailed caption itself; the archived Sora guide noted short prompts give the model more creative freedom.
- **Detail buys control.** Google's best practices say to be hyper-specific. The reconciliation, which FLUX states directly: **write more only for the details you want to control.** Everything you leave out, the model decides.

Skip praise words. FLUX's guide points out its detailed captions contain no "beautiful", "iconic" or "masterpiece": every phrase names something you could point to in the frame.

<PromptCard title="A structured image prompt (works on any of the three vendors)">{`Medium: Photorealistic product photograph, studio lighting.
Subject: A matte black ceramic coffee mug on a pale oak table,
handle facing right, steam rising from the coffee.
Setting: Plain warm-gray backdrop in one color, morning window light from the left.
Camera: 45-degree angle, 85mm lens look, shallow depth of field.
Purpose: Hero image for an online shop product page.
Text: The mug's side reads "SLOW MORNING" in small white sans-serif capitals.
No other text anywhere in the image.

API settings (not prose): aspect ratio 4:5, one output per request, PNG.`}</PromptCard>

## Negative prompts: the guides disagree

This is where cross-vendor advice usually goes wrong. Here's what each source actually says:

| Source | Is there a negative-prompt field? | What the guide advises |
| --- | --- | --- |
| FLUX 3 Image | No | Replace each negative with what should be there: "an empty promenade", not "no crowds" |
| Gemini image (Nano Banana) | No dedicated field | "Semantic negative prompts": describe the scene positively, for example "an empty, deserted street" |
| Imagen (Vertex AI prompt guide) | Yes | In the negative field, list the unwanted things plainly ("wall, frame"), without "no" or "don't" |
| Gemini Omni Flash (video) | No; the parameter is unsupported | Short negatives *in the prompt* work: "No dialogue", "No extra sound effects" |
| OpenAI GPT Image | No | Use explicit exclusions where they matter: "no extra text"; in edits, state what must not appear, like logos or watermarks |

**Rule that fits all five:** for *scene content*, describe what you want to see instead of what you don't (an empty room, a clear sky, loose hair). Keep explicit "no X" for *discrete extras* the model might add on its own: extra text, dialogue, sound effects, watermarks. And never send the word "no" into a dedicated negative field.

## Getting text right

Text rendering improved a lot, but every guide still treats it as the riskiest element.

<Steps items={[
  {title: "Quote the exact words", body: "OpenAI and FLUX both say: put the text to render inside quotation marks, so the model separates the words to print from the description around them."},
  {title: "Say where and how it looks", body: "Position (top center, on the sign, on the mug) plus typography (bold sans-serif, hand-lettered) and size. Imagen's guide adds that placement isn't exact, so describe it, don't depend on it."},
  {title: "Forbid extras", body: "OpenAI recommends adding 'no extra text'. In video, Google suggests defining what background signs and plates should say, otherwise the model invents text."},
  {title: "Keep it short, spell rare names", body: "Imagen's guide suggests 25 characters or fewer and at most two or three phrases. OpenAI suggests spelling unusual brand names letter by letter and using medium or high quality for small text."},
  {title: "Check every character", body: "OpenAI's guide tells you to verify generated text, labels and numbers. Google notes Gemini does best if you first generate the text, then ask for the image containing it."},
]} />

## Editing without collateral damage

All three vendors converge on the same edit discipline:

- **Name one change and protect the rest.** Google's Nano Banana example: "Update this infographic to be in Spanish. Do not change any other elements of the image." OpenAI: say "change only X", then list what to preserve (identity, geometry, layout, lighting, labels).
- **Keep edit prompts short.** Google's Omni Flash guide warns that overly descriptive edit prompts cause unintended changes. Its example rewrites a long request to remove a phone into "Make the phone invisible. Keep everything else the same."
- **Iterate in turns, not restarts.** Google calls multi-turn conversation "the recommended way to iterate"; both Google and OpenAI let you chain from the previous output (`previous_interaction_id` on Google's Interactions API, `previous_response_id` on OpenAI's Responses API) instead of re-uploading.
- **Pixel-identical means compositing.** OpenAI's cookbook is explicit: a prompt can't guarantee untouched regions stay identical. If you need that, composite the approved edit back into the original yourself.

<PromptCard title="Edit prompt pattern">{`Change only: the jacket color, from navy to forest green.
Keep exactly the same: the person's face and pose, the background,
the lighting, the framing, and the text on the sign.`}</PromptCard>

## Reference images: number them and give each a role

OpenAI's guide says to assign every reference a number and a role (subject, style, clothing, background). FLUX's says to refer to inputs by position, "image 1", "image 2". Same idea: the model can't guess which picture is the face and which is the color palette.

<PromptCard title="Multi-reference prompt">{`Image 1 is the product: keep its shape, label and color exactly.
Image 2 is the style reference: match its soft pastel palette and paper texture.
Image 3 is the background location.
Create a flat-lay of the product from image 1, on a table in the setting
from image 3, rendered in the style of image 2.`}</PromptCard>

How many references a model accepts varies a lot and changes with each release (Google's newest Nano Banana models list up to 14; Gemini Omni Flash lists up to 6 for video). Check the current page before you design a workflow around a number.

## Video: shots, timing, sound

Video adds time, camera motion and audio. The current Google guide and OpenAI's archived Sora guide agree on the craft:

- **Decide single shot vs cuts.** Gemini Omni Flash defaults to a few shots with its own narrative. For one scene, you have to ask: "single continuous shot", "no scene cuts".
- **One camera setup, one action, one lighting recipe per shot.** The Sora guide's rule; multi-shot prompts are fine when each shot block stays distinct.
- **Time the beats.** Omni Flash accepts natural language ("After 3 seconds, a woman enters") or a timecode script. The Sora guide timed motion in counts ("four steps to the window, pauses").
- **Prompt the audio, or the model picks it.** Omni Flash generates a soundtrack by default; describe the music you want, or say "No dialogue". The Sora guide kept dialogue short in a labeled block: a 4-second clip fits one or two brief lines.
- **Reuse identical wording for recurring characters.** The Sora guide warned that small wording changes can alter identity across shots; a reference image is the stronger anchor where supported.
- **Shorter clips follow instructions better.** The Sora guide suggested two stitched short clips can beat one long one.

<PromptCard title="Timecoded video prompt (Gemini Omni Flash style)">{`[0-4s] Continuous handheld shot: a cyclist rides through a rain-wet street
at dusk, neon signs reflecting in puddles.
[4-8s] Same shot, no cut: she brakes at a red light and looks up at the sky.
[8-10s] Camera slowly pushes in on her face as the light turns green.
Sound: rain hiss, distant traffic, a soft synth pad. No dialogue.
Single continuous shot, no scene cuts.`}</PromptCard>

## Let Claude write the prompt

Claude doesn't generate images or video, but it's a strong prompt writer for the models that do (see [AI Media Generation](/docs/foundations/ai-media-generation)). Hand it the brief and this page's rules:

<PromptCard title="Paste into Claude">{`Write a prompt for [image or video] generation on [tool name].
Brief: [what it's for, audience, the scene].

Rules:
- Start with the medium, then subject and placement, setting, light, camera, purpose.
- Describe only things visible in the frame. No praise words like "stunning".
- Describe absent things positively (empty, clear, plain) instead of "no X",
  except a final line forbidding extra text, dialogue or watermarks.
- Quote any text to render and say where it goes and how it looks.
- For video: say single shot or list cuts with [0-4s] timecodes, and describe the audio.
- After the prompt, list the API settings separately: aspect ratio or size,
  duration, transparency, number of outputs.`}</PromptCard>

## Common mistakes

<Callout type="warning" items={[
  "Putting settings in prose: 'make it 20 seconds', 'transparent background', 'give me 4 versions'. Use the parameters.",
  "Writing 'no cars' into an image prompt on a model with no negative field. Describe the empty street instead.",
  "Long, descriptive edit prompts. They change things you meant to keep; name one change and protect the rest.",
  "Unlabeled reference images. Number them and give each a role.",
  "Trusting rendered text or numbers without checking every character.",
  "Copying a model ID from a blog post. In 2026 alone, both OpenAI's Sora API and Google's Veo 3.1 Preview in the Gemini API were shut down.",
]} />

<Quiz title="Check yourself" questions={[
  {
    q: "You want a 16-second clip and your prompt says 'make the video 16 seconds long'. What does the guidance say?",
    options: [
      "That works on every video model",
      "Duration is an API parameter; saying it in prose doesn't set it",
      "Add 'please' and it will comply",
      "Write the length in the negative prompt"
    ],
    answer: 1,
    explain: "OpenAI's Sora guide said 'make it longer' in the prompt does nothing, and Gemini Omni Flash takes duration in response_format. Settings go in parameters."
  },
  {
    q: "On FLUX 3 Image, which prompt best removes crowds from a seaside scene?",
    options: [
      "'A seaside promenade, no crowds'",
      "Put 'crowds' in the negative_prompt field",
      "'An empty seaside promenade at dawn'",
      "'A seaside promenade, don't show people, avoid crowds'"
    ],
    answer: 2,
    explain: "FLUX 3 Image has no negative prompt field, and its guide says to describe what fills the space instead: an empty promenade."
  },
  {
    q: "You need a logo with a transparent background. What do both OpenAI and Google advise?",
    options: [
      "Ask for a checkerboard background in the prompt",
      "Set the background parameter to transparent and describe only the subject",
      "Ask for a white background and remove it later",
      "Use a negative prompt listing 'background'"
    ],
    answer: 1,
    explain: "A drawn checkerboard isn't an alpha channel. Both vendors use a background parameter (with PNG or WebP output) and say to describe only the subject."
  },
]} />

<Flashcards cards={[
  { front: "Where does aspect ratio go?", back: "In the API parameter, and the prompt should agree with it: give a wide frame something to fill its width." },
  { front: "Semantic negative prompt", back: "Google's term for describing the desired scene positively ('an empty, deserted street') instead of listing what to exclude." },
  { front: "Edit prompt pattern", back: "Change only X. Keep everything else the same. Short beats descriptive: long edit prompts cause unintended changes." },
  { front: "Text rendering, in one line", back: "Quote the exact words, give position and typography, forbid extra text, keep it short, then check every character." },
  { front: "Reference images", back: "Number each one and give it a role: subject, style, clothing, background." },
  { front: "Single shot on Gemini Omni Flash", back: "It defaults to several shots. Ask for 'single continuous shot, no scene cuts' if you want one." },
]} />

<Callout type="tip" items={[
  "Settings are parameters. Looks you can show are references. Everything else is words.",
  "Medium first, then subject and placement, setting, light, camera, purpose. Detail only where you want control.",
  "Describe absent things positively; reserve 'no X' for extras like text, dialogue and watermarks.",
  "Edits: one change, protect the rest, iterate in turns.",
]} />

## Sources

- OpenAI — Image generation guide: https://developers.openai.com/api/docs/guides/image-generation
- OpenAI Cookbook — GPT-Image-2.6 prompting guide: https://developers.openai.com/cookbook/examples/multimodal/image-gen-1.5-prompting_guide
- OpenAI Cookbook — Sora 2 prompting guide (archived): https://developers.openai.com/cookbook/examples/sora/sora2_prompting_guide
- OpenAI — Deprecations (Sora 2 Videos API shutdown 2026-09-24): https://developers.openai.com/api/docs/deprecations
- Google — Nano Banana image generation (prompting guide, best practices, limitations): https://aistudio.google.com/docs/image-generation
- Google — Gemini Omni Flash video generation and prompt guide: https://aistudio.google.com/docs/omni
- Google — Video generation in the Gemini API: https://aistudio.google.com/docs/video
- Google Cloud — Imagen prompt and image attribute guide: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/image/img-gen-prompt-guide
- Black Forest Labs — FLUX prompting guide: https://docs.bfl.ai/guides/prompting_summary
- Black Forest Labs — FLUX technical parameters (negative prompts, aspect ratio): https://docs.bfl.ml/guides/prompting_unified_technical

## Next

- [Generative media: image, audio, video](/docs/models/generative-media-image-audio-video) — the map of tools, open vs closed, and rights and provenance
- [Porting prompts across models](/docs/models/porting-prompts-across-models) — the same discipline for text models
- [AI explainer videos: the code-driven pipeline](/docs/models/ai-explainer-videos-code-driven) — when generated video is the wrong tool and a program should draw the frames
