# Accessibility: Claude as an Assistive Tool

> Source: https://derob98.github.io/ailmanac/docs/playbooks/accessibility · AILmanac (CC BY 4.0)

Using Claude for dyslexia, low vision, neurodivergence and language learning.

<LevelBadge level="beginner" />

<Callout type="objectives" items={[
  "Name five ways Claude can work as an assistive tool: reading load, low vision, focus, language learning, and writing anxiety",
  "Copy three ready-made prompts that adapt text to your pace, format and language",
  "Know the limits: an aid, not a clinician, and you decide what to share"
]} />

One of AI's most meaningful uses gets the least attention: as an **assistive tool**. Claude can adapt information to *you* — your pace, your format, your language — which can be genuinely leveling.

## Ways it helps

- **Dyslexia / reading load** — "rewrite this in short, simple sentences," "summarize the key points," "explain this in plain language."
- **Low vision** — pair with [voice mode](/docs/claude-app/voice-mode) to listen and dictate; ask for clean, well-structured text that screen readers handle well. If you use the CLI, Claude Code has a dedicated [screen reader mode and accessibility settings](/docs/claude-code/accessibility).
- **Neurodivergence / focus (ADHD, etc.)** — "break this into a checklist," "what's the one next step?", turn a wall of text into a clear plan, draft the email you're stuck on.
- **Language learners** — translate, simplify, explain idioms, practice conversation, or get the same idea at different difficulty levels.
- **Anxiety around writing** — get a non-judgmental first draft to react to, lowering the barrier to starting.

## Prompts to try

Replace the part in braces with your own text.

<PromptCard title="Make it easy to read">{`Rewrite this so it's easy to read: short sentences, simple words, one idea per
line. Keep all the meaning. Text: {paste}`}</PromptCard>

<PromptCard title="Turn it into a checklist">{`Turn this into a step-by-step checklist with the single most important step
marked. {paste}`}</PromptCard>

<PromptCard title="Learn it in your language">{`Explain this in {your language}, then give me 3 phrases to practice.`}</PromptCard>

## Keep in mind

- **It's an aid, not a clinician.** For health/medical/legal decisions, consult a professional — verify anything important ([Responsible Use](/docs/security/responsible-use)).
- **Voice and mobile** make it available wherever you are ([Voice Mode](/docs/claude-app/voice-mode), [Mobile](/docs/claude-app/mobile)).
- **Your data is yours** — share only what you're comfortable with ([Privacy](/docs/foundations/privacy)).

:::tip[The site itself]
AILmanac aims to be accessible too — clear language, level badges, keyboard-navigable, good contrast. Found an accessibility issue? [Tell us](/docs/contribute/contribute-in-10-minutes).
:::

<Quiz title="Check yourself" questions={[
  {q: "You have low vision and mostly use Claude Code in the terminal. What does this page point you to?", options: ["Nothing: the CLI is not accessible", "Claude Code's dedicated screen reader mode and accessibility settings, plus voice mode for listening and dictating", "Only the mobile app"], answer: 1, explain: "The page pairs voice mode with clean, screen-reader-friendly text, and links Claude Code's screen reader mode and accessibility settings for CLI users."},
  {q: "A wall of text is stopping you from starting a task. Which prompt pattern from this page fits best?", options: ["Ask for a longer, more detailed version", "Ask Claude to break it into a checklist and name the one next step", "Ask Claude to translate it into another language"], answer: 1, explain: "For focus and neurodivergence, the page suggests 'break this into a checklist' and 'what's the one next step?'"},
  {q: "Claude simplified a letter about a medical decision for you. What should you do before acting on it?", options: ["Act on it directly: simplification keeps all the meaning", "Verify anything important with a professional: Claude is an aid, not a clinician", "Ask Claude to confirm its own answer"], answer: 1, explain: "The page is explicit: for health, medical or legal decisions, consult a professional and verify anything important."}
]} />

<Callout type="takeaways" items={[
  "Claude can adapt information to your pace, format and language, which makes it a genuinely leveling assistive tool.",
  "Ask for the shape you need: short sentences, a checklist with one next step, or the same idea at a different difficulty or language.",
  "Voice mode and Claude Code's screen reader mode cover low vision; mobile makes it available anywhere.",
  "It's an aid, not a clinician: verify important decisions and share only what you're comfortable with."
]} />

## Next

- [Talking to Claude (Voice Mode)](/docs/claude-app/voice-mode)
- [Claude Code Accessibility (screen reader mode)](/docs/claude-code/accessibility)
- [Learning & Studying](/docs/playbooks/learning)
- [Everyday Productivity](/docs/playbooks/productivity)
