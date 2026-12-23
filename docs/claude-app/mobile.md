# Claude on Mobile

> Source: https://derob98.github.io/ailmanac/docs/claude-app/mobile · AILmanac (CC BY 4.0) · last verified 2026-08-02

The iOS and Android apps as a first-class surface.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Decide, per task, whether mobile or desktop is the right surface",
  "Use the inputs only a phone has: voice, camera, and the share sheet",
  "Run the \"capture by voice, refine on screen\" workflow across both devices",
  "Know which work to deliberately defer to desktop instead of fighting the phone"
]} />

<VerifyNote lastVerified="2026-08-02" source="https://www.anthropic.com">
Mobile features and platform availability change — confirm current capabilities in the app stores / official docs.
</VerifyNote>

Claude isn't just a desktop tab. The **iOS and Android apps** put it in your pocket — ideal for capturing ideas, quick questions, and [voice](/docs/claude-app/voice-mode) on the go.

## What mobile is great for

- **Capture on the move.** A thought in the elevator, a photo of a whiteboard, a quick "summarize this" — mobile shines for input you'd lose otherwise.
- **Voice-first.** Talking is often faster than typing on a phone — see [Voice Mode](/docs/claude-app/voice-mode).
- **Photos & screenshots.** Snap a menu, a form, an error message, a sign, and ask about it (multimodal input).
- **Continuity.** Conversations and [Projects](/docs/claude-app/projects) sync, so you can start on mobile and finish on desktop.

## What's better on desktop

- Long-form **writing and editing**.
- Working with **big documents** or lots of files.
- **[Artifacts](/docs/claude-app/artifacts)** and anything where screen space helps.
- **Developer** work ([Claude Code](/docs/claude-code/what-is-claude-code) is desktop/CLI).

## A nice mobile workflow

**Capture by voice → refine on screen.** Brain-dump a messy idea by [voice](/docs/claude-app/voice-mode) while walking, then later ask Claude to *"turn that transcript into a clean outline."* The phone gathers raw material; you polish anywhere.

<Steps items={[
  {
    title: "Capture on the phone, without editing",
    body: "Use [voice](/docs/claude-app/voice-mode) or the camera while the thought is fresh. Don't try to make it tidy — the point is not losing it."
  },
  {
    title: "Say what it is, so the mess is expected",
    body: "A line like *\"this is a raw voice dump, don't clean it up yet\"* stops Claude from prematurely polishing a half-formed idea."
  },
  {
    title: "Switch to desktop and reshape it",
    body: "The same conversation is there. Now ask for the outline, the draft, or the [Artifact](/docs/claude-app/artifacts) — on a screen where you can actually edit."
  },
  {
    title: "Keep recurring context in a Project",
    body: "If you capture into the same topic repeatedly, put it in a [Project](/docs/claude-app/projects) so every capture lands with the background already loaded."
  }
]} />

<PromptCard title="Capture now, shape later">
{`This is a raw voice dump from a walk — don't polish it yet. Just read it
back to me as a numbered list of the distinct ideas you can find, so I can
see what's actually in there. I'll tell you which ones to develop.`}
</PromptCard>

:::tip[Use the share sheet]
On mobile you can often share text/links/images straight into Claude from other apps — a fast way to ask "summarize this" without copy-paste.
:::

<Quiz questions={[
  {
    q: "You need to rewrite a 4,000-word report with heavy editing. Which surface?",
    options: [
      "Mobile — the apps sync, so it doesn't matter",
      "Desktop — long-form editing and big documents want screen space",
      "Mobile by voice, since talking is faster than typing",
      "Either; the limiting factor is only the model"
    ],
    answer: 1,
    explain: "Mobile wins on *capture*; desktop wins on *editing*. Heavy rewriting of a long document is exactly the case to defer to a big screen."
  },
  {
    q: "What makes the phone genuinely better than the desktop for some tasks?",
    options: [
      "It has a larger context window",
      "It runs a faster model",
      "It has inputs the desktop doesn't: voice, camera, and the share sheet",
      "Projects are mobile-only"
    ],
    answer: 2,
    explain: "The phone's advantage is input, not intelligence: a camera for whiteboards and error messages, voice for hands-free capture, and the share sheet to push content in from any app."
  },
  {
    q: "Why tell Claude \"this is a raw voice dump, don't clean it up yet\"?",
    options: [
      "It disables the transcript",
      "It switches the app into voice mode",
      "It stops Claude from polishing a half-formed idea before you've chosen a direction",
      "It's required for Projects to sync"
    ],
    answer: 2,
    explain: "Naming the material as raw keeps Claude in \"show me what's here\" mode instead of committing to a draft you may not want."
  }
]} />

<Callout type="takeaways" items={[
  "Split by job, not by habit: the phone captures, the desktop edits",
  "Voice, camera, and the share sheet are the phone's real advantages — use them",
  "Label a capture as raw so Claude organizes it rather than prematurely drafting",
  "Conversations and Projects sync, so starting on mobile costs you nothing"
]} />

## Next

- [Talking to Claude (Voice Mode)](/docs/claude-app/voice-mode)
- [Getting Started with Claude.ai](/docs/claude-app/getting-started)
- [Everyday Productivity](/docs/playbooks/productivity)
