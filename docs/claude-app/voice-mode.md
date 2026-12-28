# Talking to Claude (Voice Mode)

> Source: https://derob98.github.io/ailmanac/docs/claude-app/voice-mode · AILmanac (CC BY 4.0) · last verified 2026-08-02

Hands-free, multilingual voice conversations on the Claude apps.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Know the three jobs voice mode is actually better at than typing",
  "Start a voice conversation and understand what gets saved to the chat",
  "Phrase a spoken request so the reply doesn't ramble",
  "Use the \"voice in, text out\" workflow: capture by voice, refine on screen"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://platform.claude.com/docs">
Voice availability, supported languages, and exact controls vary by app and plan and change often — confirm current behavior in the official Claude help/docs.
</VerifyNote>

Sometimes the fastest input is your voice. Voice mode lets you **talk** to Claude and hear or read its replies — great for capturing ideas, thinking out loud, or using Claude hands-free.

## What it's good for

- **Capturing ideas on the move** — narrate a messy thought; ask Claude to structure it.
- **Hands-free moments** — walking, commuting, cooking.
- **Practising and brainstorming** — a back-and-forth feels natural out loud.
- **Accessibility** — speaking can be easier than typing for many people (see [Accessibility](/docs/playbooks/accessibility)).

## Getting started

<Steps items={[
  {
    title: "Open the Claude app",
    body: "Typically the mobile app — availability varies by platform and plan, so check the note above if you don't see the control."
  },
  {
    title: "Start a voice conversation from the chat screen",
    body: "Voice is a mode *inside* a normal conversation, not a separate place. Everything you say lands in the same chat you'd otherwise type into."
  },
  {
    title: "Speak naturally, then pause",
    body: "Claude responds, and a **transcript** is saved to the chat — so you can revisit, copy, or keep working with what you said as text."
  },
  {
    title: "Pick the interaction style that fits the moment",
    body: "You can usually switch between **push-to-talk** and **hands-free**. It's **multilingual**, so speak the language you think in rather than translating in your head."
  }
]} />

## Tips for good voice results

- **Front-load the ask.** "Help me outline a wedding speech — three minutes, warm and funny" works better than meandering.
- **Say the format you want.** "Give me five bullet points" — otherwise spoken replies can ramble.
- **Use it to draft, the screen to refine.** Capture by voice, then tidy the text in the same chat.

<PromptCard title="Front-loaded spoken request">
{`Help me outline a three-minute wedding speech — warm and funny, for my
sister. Give me five bullet points, then stop so I can react to them.`}
</PromptCard>

:::tip[Voice in, text out]
A powerful workflow: brain-dump by voice, then type *"turn that into a clean email"* — the transcript becomes your raw material.
:::

<PromptCard title="Turn a voice brain-dump into something usable">
{`Everything above is a raw voice transcript — I was thinking out loud, so
it's repetitive and out of order. Turn it into a clean outline with headings.
Keep my own phrasing where it's good; cut the filler. Don't add ideas I
didn't say.`}
</PromptCard>

<Quiz questions={[
  {
    q: "You narrate a messy five-minute idea by voice and the reply rambles. What's the most likely cause?",
    options: [
      "Voice mode uses a weaker model than the text chat",
      "You never stated the ask or the output format up front",
      "Transcripts aren't saved, so Claude lost the beginning",
      "Multilingual input degrades the reply quality"
    ],
    answer: 1,
    explain: "Spoken requests ramble when they meander. Front-load the ask and name the format — \"give me five bullet points\" — and the reply tightens up."
  },
  {
    q: "After a voice conversation, what can you do with what you said?",
    options: [
      "Nothing — voice sessions are ephemeral and leave no record",
      "Only replay the audio",
      "Work with the saved transcript as text in the same chat",
      "Export it, but only on desktop"
    ],
    answer: 2,
    explain: "A transcript is saved into the chat. That's what makes the \"voice in, text out\" workflow possible: the transcript becomes raw material you then ask Claude to reshape."
  },
  {
    q: "Which language should you speak when using voice mode?",
    options: [
      "English, then ask for a translation",
      "The language you think in — voice mode is multilingual",
      "Whichever language your account was created in",
      "It must match the app's interface language"
    ],
    answer: 1,
    explain: "It's multilingual, so translating in your head before speaking only adds friction and loses nuance."
  }
]} />

<Callout type="takeaways" items={[
  "Voice wins on *input* — capture, hands-free moments, and accessibility — not on long-form editing",
  "Front-load the ask and name the output format, or spoken replies ramble",
  "The transcript is the real deliverable: capture by voice, then reshape it as text",
  "Availability and controls vary by app and plan — verify against the official docs"
]} />

## Next

- [Claude Voice with Opus & Sonnet (July 2026 update)](/docs/models/claude-voice-2026-opus-sonnet) — what changed, model picker mid-call, connected apps in voice, and how it differs from GPT-Live
- [Claude on Mobile](/docs/claude-app/mobile)
- [Getting Started with Claude.ai](/docs/claude-app/getting-started)
- [Accessibility: Claude as an Assistive Tool](/docs/playbooks/accessibility)
