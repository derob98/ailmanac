# Switching from ChatGPT to Claude

> Source: https://derob98.github.io/ailmanac/docs/models/claude-for-chatgpt-users · AILmanac (CC BY 4.0) · last verified 2026-12-23

Moving from ChatGPT to Claude without starting over: what carries over (memory, instructions, Projects, Custom GPTs, chat history), what has to be rebuilt by hand, the official memory-import flow, and a one-hour migration plan.

<LevelBadge level="beginner" />

You've used ChatGPT for a year or more. It knows your job, your tone, the projects you keep coming back to. Switching feels like you'd lose all of that. Most of it you won't. **Some** of it moves through an official import, some you rebuild in about ten minutes, and one part (your full chat history) doesn't move at all. Knowing which is which is the whole migration.

<Callout type="objectives" items={[
  "Know which ChatGPT assets move automatically, which you rebuild, and which stay behind",
  "Run Claude's official memory-import flow, and check what it actually kept",
  "Turn your custom instructions, Projects and Custom GPTs into their Claude equivalents",
  "Back up your full ChatGPT history before you cancel anything",
]} />

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
Anthropic's help center lists memory imports for the Free, Pro, Max, Ultra, Team and Enterprise plans on the web and Claude Desktop, except Enterprise organizations still on the legacy memory experience. Anthropic labels the import **experimental**: Claude "may not always successfully incorporate imported memories." Menu names differ between the updated Settings layout (**Settings → Your Claude**) and the older one (**Settings → Memory**). Plans and menus change, so check the linked page before you rely on them.
</VerifyNote>

## The migration map

Every ChatGPT asset falls into one of three buckets:

| What you have in ChatGPT | Where it goes in Claude | How it moves |
| --- | --- | --- |
| **Memory** (what ChatGPT has learned about you) | Claude's [memory](/docs/claude-app/memory) | **Official import**: export prompt in ChatGPT, paste into Claude |
| **Custom instructions** | **Instructions** in Settings → Your Claude ([custom instructions](/docs/claude-app/custom-instructions)) | **Copy-paste**: about 2 minutes |
| **Projects** (files + instructions) | Claude [Projects](/docs/claude-app/projects) (knowledge + project instructions) | **Rebuild**: re-upload the files, paste the instructions |
| **Custom GPTs** | A Claude **Project** (for a persona with reference files) or a **Skill** (for a repeatable procedure) | **Rebuild**: paste the GPT's instructions, re-upload its knowledge files |
| **GPT Actions** (calls to outside APIs) | [Connectors](/docs/claude-app/connectors) (MCP) | **Rebuild**: find or set up a connector for the same service |
| **Canvas** | [Artifacts](/docs/claude-app/artifacts) | Nothing to move: it's the same idea |
| **Full chat history** | Not imported | **Stays behind**: export it as a backup and keep it |

So the import covers the first row, and only that row. Everything else is your job, and it's mostly copy-paste.

```mermaid
flowchart LR
  A[ChatGPT] --> B[Memory]
  A --> C[Custom instructions]
  A --> D[Projects and Custom GPTs]
  A --> E[Chat history]
  B -->|official import| F[Claude memory]
  C -->|copy-paste| G[Instructions in Settings]
  D -->|rebuild| H[Claude Projects or Skills]
  E -->|data export| I[Local backup only]
```

## Step 0: back up ChatGPT before you touch anything

Do this first, even if you think you'll never look at it. Your old chats are the one asset no import carries over, and you can't get them back after you delete the account.

<Steps items={[
  {title: "Request the export", body: "On the web: profile menu → Settings → Data controls → under Export data, select Export, then Confirm export. The iOS and Android apps have the same option under Data controls."},
  {title: "Wait for the email (it can take days)", body: "OpenAI says exports can take up to 7 days to arrive, and the download link expires 24 hours after you receive it. Download it as soon as it lands, while signed in to the same account."},
  {title: "Check the ZIP opens", body: "Your conversations are stored as JSON inside the ZIP, and larger exports split them into several numbered files. If the ZIP won't extract, OpenAI suggests requesting the data through its Privacy Portal instead."},
  {title: "Keep it private", body: "The export contains everything you ever typed into ChatGPT. Store it like a password file, not in a shared folder."},
]} />

<VerifyNote lastVerified="2026-12-23" source="https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data">
OpenAI's help center: self-service export is available on ChatGPT Free, Go, Plus, Pro and eligible Edu workspaces, but **not** on ChatGPT Business, Enterprise or ChatGPT for Healthcare workspaces, where you ask your workspace owner instead. An export cannot restore chats you already deleted.
</VerifyNote>

:::tip[Your history is still useful in Claude, selectively]
There's no "import all my chats" button in Claude. But a handful of old conversations can be worth a lot: the long thread where you worked out your pricing, or the one with your editing rules. Copy those into a text file and add it to the relevant Claude Project's knowledge. Don't upload the whole export. A giant pile of old chats gives Claude a lot of noise and very little signal.
:::

## Step 1: import your memory (5 minutes)

Claude has a built-in flow for this. You don't need to write the export prompt yourself: Claude supplies one that asks the other assistant to list everything it has stored about you in a single code block.

<Steps items={[
  {title: "Open the import flow in Claude", body: "Settings → Your Claude (or Settings → Memory in the older layout) → Import. It shows Anthropic's recommended export prompt and a text box."},
  {title: "Run that prompt in ChatGPT", body: "Paste it into a new ChatGPT chat. Read the output before copying it: this is your chance to delete anything sensitive or out of date, such as an old job or your home address."},
  {title: "Paste the result back into Claude", body: "Paste into the text box and select Add to memory. Claude extracts the key information and saves it as individual memory entries you can review in the memory panel."},
  {title: "Check what it actually kept", body: "Select See what Claude learned about you, or ask in a new chat: \"I updated my memory. What did you learn about me?\" Compare the answer with what you pasted."},
]} />

What to expect from the check:

- **Work details stick, personal trivia may not.** Anthropic says Claude's memory focuses on work-related topics, so Claude may drop personal details that have nothing to do with work. That's by design, not a bug.
- **Something missing that matters?** Add it by hand: in Settings → Your Claude, select Open next to Claude's memory and use the "Tell Claude what to change" box, or just ask Claude in chat.
- **Imports can also miss.** The feature is labeled experimental. If a correction from ChatGPT is important ("never round numbers in financial summaries"), don't trust memory to carry it. Put it in your instructions (Step 2), where it applies to every chat.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude">
The same help article covers the reverse direction. You can ask Claude to write out its memories of you verbatim, or, on the web and Claude Desktop, download them as a .zip of Markdown files from Settings → Your Claude → Export memory. On Team and Enterprise plans the option only appears if the organization allows members to export their own data. So you're not locked in: the move works in both directions.
</VerifyNote>

## Step 2: move your custom instructions (2 minutes)

ChatGPT's custom instructions map onto Claude's account-wide **Instructions**: Settings → Your Claude → Instructions (called "Instructions for Claude" in the older layout). Anthropic says whatever you put there applies to all of your conversations with Claude.

Don't paste blindly. Instructions written for ChatGPT often include workarounds for ChatGPT habits you may not need anymore, and every unnecessary rule makes the others harder to follow. Have Claude do a cleanup pass first:

<PromptCard title="Clean up ChatGPT custom instructions for Claude">{`Below are the custom instructions I used in ChatGPT. I'm moving them into
Claude's account-wide Instructions.

1. Keep everything about who I am, what I work on, and how I want answers
   formatted.
2. Flag any rule that looks like a workaround for one specific assistant's
   quirks, and ask me whether I still want it.
3. Merge duplicates and resolve contradictions (ask me if unsure).
4. Return the final version as plain text, under 200 words.

<chatgpt_instructions>
[paste your ChatGPT custom instructions here]
</chatgpt_instructions>`}</PromptCard>

The `<chatgpt_instructions>` tags aren't magic. They just mark clearly where your pasted text starts and ends, a habit that works well on Claude ([XML tags](/docs/prompting/xml-tags)).

## Step 3: rebuild Projects and Custom GPTs (10 minutes each)

### A ChatGPT Project → a Claude Project

These are nearly the same thing: a workspace with its own files, instructions and chats. Create a Claude Project, upload the same files to its knowledge, and paste the Project's instructions into **Set project instructions**. One difference to know: Anthropic notes that context is **not shared between chats** in a Claude Project unless it's in the project knowledge, so anything a chat figures out that the next chat needs belongs in a knowledge file.

<VerifyNote lastVerified="2026-12-23" source="https://support.claude.com/en/articles/9517075-what-are-projects">
Projects are available on all plans, including Free, where you can create up to five. A redesigned version (one conversation that splits work into parallel cloud threads) is rolling out in beta on Pro, Max and Ultra, with Team and Enterprise owners controlling whether it's on. The steps on this page describe classic Projects. See [Projects](/docs/claude-app/projects) for both versions.
</VerifyNote>

### A Custom GPT → a Project or a Skill

A Custom GPT bundles three things: instructions, knowledge files, and sometimes Actions. In Claude they split up depending on what the GPT was *for*:

- **A persona with reference material** ("our brand-voice editor that knows our style guide") → a **Project**. The GPT's instructions become project instructions; its knowledge files become project knowledge.
- **A repeatable procedure** ("turn meeting notes into our standard summary format") → a **Skill**. Anthropic describes skills as folders of instructions, scripts and resources that Claude loads when they're relevant to the task. You don't open a special chat for one: Claude picks it up automatically. See [Skills & plugins](/docs/power-user/skills-and-plugins).
- **Actions that call an outside API** → a [connector](/docs/claude-app/connectors). There's no automatic conversion. If a connector exists for the same service, use it. Otherwise this is a developer task ([MCP](/docs/api/mcp)).

If you built the GPT yourself, its instructions are in the GPT editor's Configure tab. Copy them out before you cancel your subscription. (OpenAI is retiring Custom GPTs in favor of plugins anyway, see [ChatGPT for Claude users](/docs/models/chatgpt-for-claude-users).)

<PromptCard title="Convert a Custom GPT's instructions into Claude project instructions">{`Here are the instructions from a Custom GPT I built in ChatGPT. Rewrite them
as Claude project instructions:

- Keep the role, the audience, the output format and every hard rule.
- Remove references to GPT-specific features (Actions, the GPT store,
  "conversation starters").
- If the instructions assume files I uploaded, list which files I should
  add to the project knowledge.
- If this is really a repeatable step-by-step procedure rather than a
  persona, tell me it would work better as a Skill, and why.

<gpt_instructions>
[paste the GPT's instructions here]
</gpt_instructions>`}</PromptCard>

## Step 4: the habits that change

Your prompting skills mostly transfer: clear context, examples, and a stated output format work on every model. The [porting guide](/docs/models/porting-prompts-across-models) covers the details. A few things feel different in the first week:

- **Pick a model by the job, not the name.** Claude's app has its own model selector, and the lineup changes. Check [Which Claude should I use?](/docs/start-here/which-claude) and [models & pricing](/docs/whats-new/models-and-pricing) rather than mapping "the model I used in ChatGPT" to a Claude name.
- **Give it the whole document.** If you used to chunk long files for ChatGPT, try pasting or uploading the whole thing first. See [long context](/docs/prompting/long-context) for how to structure it.
- **Ask for the artifact.** Where you'd open Canvas, ask Claude for a document, a page or a small app and it opens as an [artifact](/docs/claude-app/artifacts) you can iterate on.
- **Usage limits work differently.** Claude plans meter usage in their own way, so a heavy ChatGPT routine can hit limits at different points. See [plans & billing](/docs/claude-app/plans-and-billing).

## Your one-hour migration checklist

<Steps items={[
  {title: "Minute 0: request the ChatGPT data export", body: "It can take days to arrive, so start it first and keep working."},
  {title: "Minute 5: import memory", body: "Settings → Your Claude → Import, run the prompt in ChatGPT, review and redact, paste back, then ask Claude what it learned."},
  {title: "Minute 15: move custom instructions", body: "Clean them up with the prompt above and paste them into Instructions."},
  {title: "Minute 20: rebuild your two or three most-used Projects or GPTs", body: "Not all of them. Rebuild the ones you opened last week. The rest can wait until you actually miss them."},
  {title: "Week 1: run both side by side", body: "Keep ChatGPT for a week. Every time Claude gets something wrong that ChatGPT got right, find the missing instruction, file or memory and add it."},
  {title: "When the export arrives: download it within 24 hours", body: "Check it opens and store it privately. Only then cancel or delete anything on the ChatGPT side."},
]} />

<Quiz questions={[
  {q: "Which ChatGPT asset does Claude's official import flow bring over?", options: ["Your full chat history", "Your memory: what the assistant has learned about you", "Your Custom GPTs", "Your Projects and their files"], answer: 1, explain: "The built-in import covers memory only. Instructions, Projects and Custom GPTs are rebuilt by copy-paste, and chat history stays in your ChatGPT data export."},
  {q: "You import your memory and Claude doesn't mention your hobby of restoring vintage bikes. What's the likely reason?", options: ["The import failed and must be repeated", "Claude's memory focuses on work-related topics, so it may not keep unrelated personal details", "Free plans can't import memory", "Memory only updates after 30 days"], answer: 1, explain: "Anthropic says Claude's memory is designed to focus on work topics and may not retain imported personal details unrelated to work. Add it by hand if it matters."},
  {q: "A Custom GPT turns meeting notes into your team's standard summary format. What's its best Claude equivalent?", options: ["A memory entry", "A Skill, because it's a repeatable procedure", "A style", "A connector"], answer: 1, explain: "A repeatable step-by-step procedure fits a Skill, which Claude loads when the task calls for it. A persona with reference files fits a Project better."},
]} />

<Callout type="takeaways" items={[
  "Start the ChatGPT data export first. It's the only copy of your chat history, it can take days to arrive, and the link expires after 24 hours.",
  "Memory moves through the official import. Review and redact the export before pasting, then ask Claude what it learned.",
  "Custom instructions, Projects and Custom GPTs move by copy-paste plus a cleanup prompt. Rebuild only the ones you actually use.",
  "Anything that must always apply belongs in Instructions or project instructions, not in imported memory, which is experimental.",
]} />

## Sources

- [Import and export your memory from Claude — Claude Help Center](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude): plans, the import steps, the work-focus caveat, and memory export.
- [Use Claude's personalization features — Claude Help Center](https://support.claude.com/en/articles/10185728-understanding-claude-s-personalization-features): account-wide Instructions vs project instructions vs skills.
- [What are projects? — Claude Help Center](https://support.claude.com/en/articles/9517075-what-are-projects): Projects on every plan, project knowledge, and the beta redesign.
- [What are skills? — Claude Help Center](https://support.claude.com/en/articles/12512176-what-are-skills): what a skill is and how Claude loads it.
- [Exporting your ChatGPT history and data — OpenAI Help Center](https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data): export steps, the 7-day and 24-hour timings, and which plans can export.

## Next

- **Make the move stick** → [Custom instructions](/docs/claude-app/custom-instructions) · [Projects](/docs/claude-app/projects) · [Memory across chats](/docs/claude-app/memory)
- **Bring your prompts too** → [Porting prompts across models](/docs/models/porting-prompts-across-models)
- **Still using both?** → [ChatGPT for Claude users](/docs/models/chatgpt-for-claude-users), the same map read in the other direction
