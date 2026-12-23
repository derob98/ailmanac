# Reflect & Focus

> Source: https://derob98.github.io/ailmanac/docs/claude-app/reflect-and-focus · AILmanac (CC BY 4.0) · last verified 2026-12-20

Claude's monthly recap, break reminders, and quiet hours — what they surface, how they depend on memory, and the privacy trade-off worth understanding.

<LevelBadge level="beginner" />

<VerifyNote lastVerified="2026-12-20" source="https://support.claude.com/en/articles/15672559-see-your-monthly-recap">
The monthly recap is generally available, but break reminders and quiet hours are still in beta, and the Settings layout is changing. Exact paths, plan availability, and what the recap surfaces can change — check Settings and the help center for current behavior.
</VerifyNote>

<Callout type="objectives" items={["Understand what Claude Reflect surfaces in your monthly recap — and what it doesn't", "See why it depends on memory being switched on", "Configure break reminders and quiet hours under Settings → Wellbeing", "Weigh the genuine privacy trade-off before you turn it on", "Know how to read usage insights without letting them nudge you"]} />

On **July 9, 2026**, Claude added two quietly personal features in beta: **Reflect** (a monthly recap of how you use Claude) and **break reminders and quiet hours**. The recap became generally available on **November 24, 2026**, when it also reached the iPhone and Android apps. They're small in surface area but worth understanding, because they sit on top of your **memory** and shape how much of your usage Claude analyzes about you.

## What Reflect shows you

Reflect lives at **Settings → Wellbeing → Reflect** (select "View"); in the older Settings layout it's **Settings → Reflect**. Once a month it surfaces:

- the **topics you spent time on**,
- your **most active day and peak hour**, and
- **observations about how you work** with Claude.

It's available on **Free, Pro, Max, and Ultra** plans — not Team or Enterprise — on the **web, Claude Desktop, and the iOS and Android apps**. It's rolling out gradually, so not every account sees it yet.

Not everything you do counts: work that runs only on your own computer, such as local Claude Code sessions, isn't included, and neither are incognito chats or conversations that used a health integration.

<Callout type="warning">
Reflect **requires [memory](/docs/claude-app/memory) to be enabled.** That's the key dependency: the recap is generated from what Claude retains about your conversations. No memory, no recap — and turning memory on to get the recap means Claude is also carrying facts about you across chats. Decide on the memory trade-off first; the recap is downstream of it.
</Callout>

## Break reminders and quiet hours

Separately, **Settings → Wellbeing** (**Settings → Time and focus** in the older layout) lets you configure **optional break reminders** and **quiet hours** to manage your own work patterns. They're **in beta on Free, Pro, Max, and Ultra**. You set them on the web or in Claude Desktop, and they apply across web, Desktop, and mobile.

- A **break reminder** nudges you once you've spent the daily amount of time you chose; you can stop, snooze, or dismiss it.
- **Quiet hours** cover the days and start/end times you pick. Opening Claude in that window shows a reminder that you set the time aside, and you can choose "Continue".

Neither is a hard lock, and both are separate from your plan's usage limits. Turning the recap off doesn't clear them.

<Steps items={[{title: "Turn on memory (if you want Reflect)", body: "Reflect is generated from memory, so enable it first — or skip Reflect entirely and use only break reminders and quiet hours."}, {title: "Open Settings → Wellbeing → Reflect", body: "On web, Claude Desktop, or the mobile apps, open your monthly recap (Settings → Reflect in the older layout)."}, {title: "Read your first recap critically", body: "Treat topics, peak hour, and 'observations' as a mirror, not a scoreboard."}, {title: "Set break reminders and quiet hours", body: "Under Settings → Wellbeing, add break reminders and quiet hours that match how you actually want to work."}]} />

## The trade-off worth naming

Usage-insight features are useful and also, by design, **engagement-shaped**: a recap that celebrates your "most active day" is a mirror, but it can also be a nudge to come back. Reporting on Reflect's launch framed it as *quietly* encouraging more AI use. That's not a reason to avoid it — it's a reason to read it deliberately.

<Callout type="tip">
A healthy way to use Reflect: skim the *topics* to notice where your attention actually went, ignore the streak-and-peak framing, and let quiet hours — not a recap — decide when you step away. The insight is the value; the gamification is optional.
</Callout>

## How this relates to other memory features

Don't confuse the distinct things Claude calls "memory-adjacent":

| Feature | What it does | Needs memory on? |
|---|---|---|
| [Memory](/docs/claude-app/memory) | Carries facts about you across chats | — (it *is* memory) |
| **Reflect** | Monthly recap of topics, peak time, work observations | **Yes** |
| **Break reminders & quiet hours** | Opt-in nudges, set under Settings → Wellbeing | No |
| [Projects](/docs/claude-app/projects) | Scoped context for a body of work | No |

<Quiz title="Check yourself" questions={[{q: "Why does Claude Reflect require memory to be enabled?", options: ["Memory makes the app faster", "The recap is generated from what Claude retains about your conversations", "It's an arbitrary restriction"], answer: 1, explain: "Reflect summarizes topics, peak times, and work patterns — all drawn from memory. With memory off, there's nothing for it to analyze."}, {q: "Which feature does NOT depend on memory being on?", options: ["Reflect's monthly recap", "Break reminders and quiet hours", "Both depend on memory"], answer: 1, explain: "Break reminders and quiet hours are simple opt-in nudges; only Reflect's recap is generated from memory."}, {q: "What's the level-headed way to read a Reflect recap?", options: ["Treat the 'most active day' as a target to beat", "Use the topics as a mirror on your attention, and ignore the streak-style framing", "Turn off all insights"], answer: 1, explain: "The topic breakdown is genuinely informative; the peak/streak framing is engagement-shaped. Take the insight, skip the gamification."}]} />

<Callout type="takeaways" items={["Reflect (Settings → Wellbeing → Reflect) gives a monthly recap of topics, most active day, peak hour, and work observations — generally available on Free, Pro, Max, and Ultra across web, Desktop, and mobile.", "It requires memory to be enabled, because the recap is built from what Claude retains about you.", "Break reminders and quiet hours (still beta) are separate and do not need memory.", "Usage recaps are engagement-shaped by design — read the topics as a mirror and let quiet hours, not streaks, govern your breaks."]} />

## Sources & further reading

- [See your monthly recap — Claude Help Center](https://support.claude.com/en/articles/15672559-see-your-monthly-recap) — where the recap lives, plan availability, and what it shows.
- [Set break reminders and quiet hours — Claude Help Center](https://support.claude.com/en/articles/15672868-set-break-reminders-and-quiet-hours) — the Wellbeing settings, step by step.
- [Monthly recap is now available on mobile — Claude changelog](https://claude.com/changelog/monthly-recap-comes-to-phones) — the November 24, 2026 general-availability entry.
- [See a monthly recap of how you use Claude — Claude changelog](https://claude.com/changelog/monthly-recap-and-break-reminders) — the July 9, 2026 beta launch.
- [Anthropic's new Claude feature is quietly selling you on AI — TechCrunch](https://techcrunch.com/2026/07/09/anthropics-new-claude-feature-is-quietly-selling-you-on-ai/) — the reporting that framed Reflect's engagement angle.
- Related on AILmanac: [Memory Across Chats](/docs/claude-app/memory), [Projects](/docs/claude-app/projects), and [Privacy](/docs/foundations/privacy).


## Next

- [Artifacts: Live, Runnable Outputs](/docs/claude-app/artifacts)
