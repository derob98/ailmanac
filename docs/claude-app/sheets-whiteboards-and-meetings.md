# Claude Sheets, Whiteboards & Meetings

> Source: https://derob98.github.io/ailmanac/docs/claude-app/sheets-whiteboards-and-meetings · AILmanac (CC BY 4.0) · last verified 2026-11-12

On November 10, 2026 Claude grew a spreadsheet, a whiteboard, a meeting participant, and renamed Dashboards to Claude Data. The press covered what they are; this page covers what they can't do — the 100,000-cell ceiling, the 144-function set, the pivot tables and find-and-replace that aren't there, the HIPAA/ZDR gap that locks out regulated teams, and the one behavior that makes Claude silently leave your call.

<LevelBadge level="beginner" />

# Claude Sheets, Whiteboards & Meetings

On **November 10, 2026** Claude stopped being a chat window that *produces* work files and started being a place where the work file lives. Four things landed at once:

- **Claude Sheets** — a real spreadsheet inside Claude, in beta.
- **Claude Whiteboards** — a shared visual board, in beta.
- **Claude Meetings** — Claude as a named participant in a Google Meet call.
- **Claude Data** — the Dashboards beta, renamed and generally available.

Every outlet covered what these *are* within hours. Almost nobody wrote down what they **aren't** — and the gap list is where every real decision lives, because it determines whether you can move a workflow into Claude or have to keep it in Excel.

<Callout type="objectives" items={[
  "The exact hard limits of Claude Sheets: 100,000 cells, 144 functions, and the eleven features that aren't in the beta",
  "Why Sheets and Claude Data have opposite data models — and which one you actually want",
  "The compliance gap that locks out HIPAA-ready, CMEK and zero-data-retention organizations",
  "The Enterprise default that makes all of this invisible to your users until an owner flips a switch",
  "The destructive thing version-history restore does to a shared sheet",
  "The condition that makes Claude leave your meeting on its own, mid-call",
  "'Interactive connectors' vs the connectors you already have — a different mechanism, not a bigger list",
]} />

<VerifyNote lastVerified="2026-11-12" source="https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets">
Sheets, Whiteboards and Meetings are all **in beta** as of this page's date and the feature lists move weekly — several of the "not supported" items below are the kind of thing that ships in a month. Numbers come from Anthropic's Help Center articles for [Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets) and [Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards) and from the launch announcement, all read on 2026-11-12. **One live source conflict:** Anthropic's own launch article lists Claude Meetings as "coming soon," while TechCrunch's same-day piece reports it as launching in beta on Team and Enterprise. Treat Meetings availability as unsettled and check the Help Center before you plan around it.
</VerifyNote>

## The plan matrix

| Surface | Status | Plans | Enterprise default |
| --- | --- | --- | --- |
| **Claude Sheets** | Beta | Pro, Max, Ultra, Team, Enterprise | **Off** until an owner enables it |
| **Claude Whiteboards** | Beta | Pro, Max, Ultra, Team, Enterprise | **Off** until an owner enables it |
| **Claude Data** | **GA** (was Dashboards beta) | All paid plans | On by default from **November 19, 2026** |
| **Claude Meetings** | Beta / announced — see note above | Team, Enterprise | Admin-gated |

Two things that catch people out:

**Free plans get none of it.** Sheets and Whiteboards start at Pro. This is a sharper line than the one drawn on October 8, when Docs, Slides and Design *left* beta and became available on every plan including Free.

**On Enterprise, these are off until somebody turns them on.** Team plans get Sheets and Whiteboards enabled by default; Enterprise does not. If you are an Enterprise user reading launch coverage and seeing no Sheets tile in your Artifacts tab, nothing is broken — an owner has to enable it in Organization settings. Whiteboards is also **not available in Claude for Teachers** at all.

## Claude Sheets: the real shape of it

The thing that distinguishes Sheets from "Claude generates an .xlsx for you" is that **Claude edits cells in the same sheet you are in**, outlining each change as it makes it, and the sheet is a shareable artifact your team can open and co-edit. It is a live surface, not a download.

You get it two ways: ask in any chat ("build me a campaign tracker"), or open the **Artifacts tab** and pick the Sheets tile — either describing what you want or starting blank.

### What's in the beta

- **144 functions.** Not "Excel's function library." A hundred and forty-four.
- Formulas you write yourself, plus direct cell editing — this is a spreadsheet, not a prompt box.
- **Conditional formatting**, dropdowns, checkboxes.
- Charts: bar, line, pie and a range of other types.
- Multiple tabs.
- **Cell comments** and simultaneous multi-user editing.
- **Import** from CSV, Google Sheets and Excel. **Export** to .xlsx or CSV, or "Send to" a partner app.
- Version history with restore.

### The hard ceiling

**A sheet holds up to 100,000 cells.**

That number deserves a moment, because spreadsheet people read "100,000" as "fine" and it often isn't. 100,000 cells is a **20-column table with 5,000 rows**. One year of daily data across 20 metrics is 7,300 cells — comfortable. One month of per-transaction exports from a mid-size store is not. And the cap is on *cells*, so empty-looking columns you formatted across still count against you.

Before you move a workflow in, do the arithmetic: columns × rows, per tab, summed.

### What is not supported

This list is the actual decision criterion, so here it is in full. Missing from the beta:

| Category | Not available |
| --- | --- |
| **Data manipulation** | Pivot tables, **find and replace**, multi-column sort, filter views, multi-select dropdowns |
| **Governance** | Protected ranges |
| **Export** | PDF export |
| **Excel power features** | Macros, VBA, Power Query, DAX, print layout |
| **Data freshness** | **Sheets can't pull live data from connected apps** |
| **Mobile** | Basic **read-only** access only |

Three of those are worth calling out specifically.

**No find and replace.** That is not an advanced feature, it is `Ctrl+H`. Its absence tells you honestly where the beta is: this is a spreadsheet you build and reason over with Claude, not one you do bulk mechanical surgery in. The intended answer is to *ask Claude* to make the change — which works, and is slower and less deterministic than the keystroke.

**No protected ranges.** Combined with multi-user editing and an agent that writes cells, you have a shared document where nothing is lockable. For a planning tracker that's fine. For a sheet that feeds a decision, assume any cell can change.

**No live data from connected apps.** See the next section — this is the single most important architectural fact about Sheets.

<Callout type="warning" items={[
  "Version-history restore is destructive. Restoring an earlier version of a sheet also removes every edit made after that point — including your collaborators'. In a sheet several people are editing live, 'let me just roll back' is a group action, not a personal undo.",
]} />

## Sheets and Claude Data have opposite data models

These two shipped on the same day and are easy to conflate. They are built on opposite assumptions, and picking the wrong one is the most expensive mistake available here.

| | **Claude Sheets** | **Claude Data** |
| --- | --- | --- |
| Where the numbers live | **In the sheet.** Typed, imported, or written by Claude | **In your warehouse or CRM.** Claude queries it |
| Freshness | A **snapshot**. Cannot pull live data from connected apps | **Live**, with caching and a configurable refresh rate |
| Who can trust it | Whoever was in the room | Your data team, via **certified query definitions** |
| Edit model | Anyone edits any cell | Query-defined; viewers can be scoped to specific queries |
| Good for | Trackers, budgets, plans, one-off analysis, scratch models | Reporting, metrics everyone must agree on, data storytelling |

The giveaway is the **certified queries** feature in Claude Data: your data team can certify the queries everyone should use, specifically so that two dashboards don't disagree about the same number. That is a governance mechanism. Sheets has no equivalent, by design — it is a document, and documents drift.

So: if the number needs to be the same number tomorrow and for everyone, it belongs in **Claude Data**. If you are figuring something out, it belongs in **Sheets**. Our [Claude Dashboards & Claude Motion](/docs/claude-app/dashboards-and-motion) page covers the warehouse side in depth — note that the "Dashboards" name in it is now **Claude Data**, and the beta plan restrictions described there were lifted at GA.

## The compliance gap

For Sheets, Anthropic states that **HIPAA, CMEK and ZDR are not yet supported** — a beta limitation. Whiteboards carries the matching restriction: unavailable for HIPAA-ready organizations, and not covered by zero-data-retention configurations.

Read that plainly. The organizations with the most spreadsheet-shaped pain — hospitals, clinics, insurers, anyone under a BAA — and the security-conscious enterprises that negotiated zero data retention are precisely the ones that **cannot use these two surfaces yet**. If your org is HIPAA-ready or on ZDR, the tile may not appear, and if it does, using it would sit outside the agreement you think you are operating under. Confirm with whoever owns that contract before putting real data in.

## Claude Whiteboards: a thinking surface, deliberately walled off

A whiteboard is an artifact you, your teammates and Claude work on together. You **dictate a brain dump** into the microphone, or type, or sketch — and Claude groups related ideas, orders the steps, connects the dependencies, and draws it as shapes and arrows. Dictation supports **25 languages** including English, French, German, Spanish, Chinese, Japanese and Korean.

When the structure settles, Claude turns the board into a doc or a deck.

<Steps
  items={[
    {title: "Start it", body: "Ask in any chat ('start a whiteboard to plan our product launch'), or open the Artifacts tab and pick the Whiteboards tile."},
    {title: "Dump, don't organize", body: "Dictate or paste everything unstructured. The value is in Claude doing the grouping and sequencing — arriving with a tidy list wastes the feature."},
    {title: "Work it live", body: "Everyone on a board edits it simultaneously and can rearrange what's there. You can follow a teammate to see what they're looking at."},
    {title: "Share it", body: "Invite by email. Inviting people outside your organization requires an org setting to be enabled first (Team/Enterprise)."},
    {title: "Convert it", body: "Have Claude turn the board into a doc or a deck, send it to Lucid, Miro or Zoho Vani, or export a PNG."},
  ]}
/>

The two limits that shape how you use it:

**You cannot import into a whiteboard.** No existing diagram, no file. It starts empty and grows from what's said on it. Export is PNG or a send-to-partner handoff; there is no round trip.

**Claude cannot see your connected apps from a whiteboard.** It works only from the board's own content. So the whiteboard is a closed room: no warehouse, no Jira, no Drive. That is a real constraint and arguably the right one for a brainstorming surface — but it means "pull last quarter's numbers onto the board" is a thing you do by hand.

Whiteboards runs on **web, Claude Desktop and Claude Mobile**, and consumes your normal plan usage limits like any other Claude feature.

## Claude Meetings: the auto-leave rule

Claude joins a **Google Meet** call as a visible participant — support for other platforms is described as following later. During the call it can draft the plan being discussed, lay a timeline out on a whiteboard, answer questions in the meeting chat, and reach into connected work apps to fetch things like last year's figures.

The design detail worth knowing before you ever use it:

<Callout type="key" items={[
  "Claude identifies itself as a participant and posts a notice in the meeting chat — it is never a silent listener.",
  "It will not join calls with external guests unless an admin has authorized that.",
  "If an external guest joins a call Claude is already in, Claude automatically leaves."
]} />

That third rule is the one that will surprise a team in practice. You are 25 minutes into an internal planning call with Claude building the plan live, a client or contractor joins, and **Claude exits on its own.** The default is privacy-preserving and defensible — but if you are running a call that external people may drop into, do not make Claude's presence load-bearing for the output. Get the artifact saved before the room's membership can change.

## Interactive connectors: a different mechanism, not a longer list

Shipped alongside the above and easy to mis-file. The [connectors](/docs/claude-app/connectors) you already have are built on the Model Context Protocol: Claude **retrieves context** from an app. **Interactive connectors** embed the partner application **inside Claude's interface**, so you work in it without switching tabs — and they ship with built-in skills, so a seller can prep for a call or an accountant can work through financials in place.

Named at launch: **Adobe, Atlassian, NetSuite**, plus **Salesforce** and **Workday** in beta. **Claude auto-connect** is in beta on eligible Team and Enterprise plans.

The distinction matters when you're deciding where a workflow lives: a retrieval connector means Claude reads your app; an interactive connector means your app is now a panel in Claude.

## Choosing between the five artifact surfaces

<Steps
  items={[
    {title: "Numbers that must agree across the company", body: "Claude Data. Certified queries, live refresh, scoped viewers. This is the only one of the five with a governance story."},
    {title: "Numbers you are working out", body: "Claude Sheets — if the result fits in 100,000 cells, needs none of the eleven unsupported features, and your org is not HIPAA-ready or on ZDR."},
    {title: "Structure you don't have yet", body: "Claude Whiteboards. Unstructured in, grouped and sequenced out, then converted to a doc or deck. Accept that it cannot see your other systems."},
    {title: "A narrative for other people", body: "Claude Docs or Slides — out of beta since October 8, 2026 and on every plan including Free. Often the right destination for a whiteboard's output."},
    {title: "Real analysis on real volume", body: "Still Excel, Sheets, or a notebook. Export .xlsx or CSV from Claude Sheets and finish the job where pivot tables and Power Query exist."},
  ]}
/>

<PromptCard title="Get a usable sheet on the first try instead of the third">
{`Build me a <WHAT IT IS> in a sheet.

Purpose: <THE DECISION THIS SHEET HAS TO SUPPORT>
Tracked per row: <THE UNIT — one campaign, one candidate, one invoice>
Columns I need: <LIST, with the type of each: text / date / currency / dropdown / checkbox / formula>
Dropdowns: <FIELD> should be a single-select from <OPTIONS>
Calculations: <WHAT SHOULD BE A FORMULA RATHER THAN TYPED>
Conditional formatting: flag <CONDITION> so it's visible at a glance
Tabs: <ONE TAB PER…>, plus a summary tab that reads from the others
Size: roughly <N> rows to start

Constraints you must respect:
- Stay under 100,000 cells total across all tabs.
- Use only single-select dropdowns (multi-select isn't supported).
- Don't rely on pivot tables, filter views or multi-column sort — build any summary as
  formulas on a dedicated tab instead.
- Every number I'll type by hand goes in one clearly-labeled input area; everything
  derived is a formula referencing it.

Tell me the cell count when you're done.`}
</PromptCard>

Two reasons that prompt is shaped that way. Naming the decision the sheet supports is what turns a generic table into the right columns — Anthropic's own guidance is to say what the sheet is *for* and what you want to track. And stating the beta's constraints up front stops Claude from proposing a pivot-table-shaped summary you then have to undo.

<Flashcards
  cards={[
    {front: "Claude Sheets cell limit", back: "100,000 cells per sheet — roughly a 20-column table with 5,000 rows. The cap counts cells, not rows, and formatted-but-empty columns count."},
    {front: "Functions in the Sheets beta", back: "144. A deliberate subset, not Excel's library."},
    {front: "Not in the Sheets beta", back: "Pivot tables, find and replace, multi-column sort, filter views, multi-select dropdowns, protected ranges, PDF export, macros, VBA, Power Query, DAX, print layout."},
    {front: "Sheets vs Claude Data", back: "Sheets holds a snapshot and cannot pull live data from connected apps. Claude Data queries your warehouse or CRM live, with caching and certified query definitions."},
    {front: "Certified queries", back: "A Claude Data feature: the data team certifies the queries everyone should use, so two dashboards can't disagree about the same number. Sheets has no equivalent."},
    {front: "Compliance gap (beta)", back: "HIPAA, CMEK and ZDR are not yet supported for Sheets; Whiteboards is unavailable to HIPAA-ready orgs and not covered by zero-data-retention configurations."},
    {front: "Enterprise default", back: "Sheets and Whiteboards are OFF on Enterprise until an owner enables them in Organization settings. On Team plans they are on by default."},
    {front: "Version-history restore", back: "Restoring an earlier version of a sheet also removes every edit made after that point — including collaborators' work."},
    {front: "Whiteboard import", back: "There is none. Boards start empty and grow from what's said on them; Claude also cannot read connected-app context from a board. Export is PNG, or send to Lucid / Miro / Zoho Vani."},
    {front: "Claude Meetings auto-leave", back: "Claude won't join calls with external guests unless an admin authorizes it, and automatically leaves a call it is already in if an external guest joins."},
    {front: "Interactive connectors", back: "Partner apps embedded inside Claude's interface (Adobe, Atlassian, NetSuite; Salesforce and Workday in beta), with built-in skills — as opposed to MCP connectors, which retrieve context from an app."},
    {front: "Claude Data", back: "The GA name for what was Claude Dashboards. Renamed because companies use their data more broadly than dashboards. All paid plans; Enterprise default from November 19, 2026."},
  ]}
/>

<Quiz
  questions={[
    {
      q: "What is the hard capacity limit of a Claude Sheet?",
      options: ["1 million cells, like Google Sheets", "100,000 cells", "10,000 rows", "There is no documented limit"],
      answer: 1,
      explain: "100,000 cells per sheet. That's about a 20-column table with 5,000 rows — and the cap counts cells across tabs, so do columns × rows before migrating a workflow in.",
    },
    {
      q: "Your team needs one revenue number that every dashboard agrees on, refreshed from the warehouse. Which surface?",
      options: [
        "Claude Sheets, with an imported CSV",
        "Claude Whiteboards",
        "Claude Data — it queries the warehouse live and supports certified query definitions",
        "Claude Slides",
      ],
      answer: 2,
      explain: "Claude Data is the only one of these with a governance story: the data team certifies the queries everyone should use, specifically so two dashboards can't disagree. Sheets holds a snapshot and cannot pull live data from connected apps.",
    },
    {
      q: "Which of these is NOT available in the Claude Sheets beta?",
      options: ["Conditional formatting", "Dropdowns and checkboxes", "Find and replace", "Cell comments"],
      answer: 2,
      explain: "Find and replace is missing, along with pivot tables, multi-column sort, filter views, multi-select dropdowns, protected ranges and PDF export. Conditional formatting, dropdowns, checkboxes and comments are all in.",
    },
    {
      q: "You're on Enterprise and see no Sheets tile in the Artifacts tab. What's the most likely reason?",
      options: [
        "Sheets isn't available on Enterprise",
        "Sheets and Whiteboards are off by default on Enterprise until an owner enables them in Organization settings",
        "You need to upgrade to Ultra",
        "The feature requires the desktop app",
      ],
      answer: 1,
      explain: "Enterprise defaults to off for both betas; Team plans default to on. Claude Data is the exception — it went GA and turns on by default for Enterprise from November 19, 2026.",
    },
    {
      q: "Claude is in a Google Meet call drafting a plan, and an external guest joins. What happens?",
      options: [
        "Claude stays but stops writing",
        "Claude asks the host for permission to continue",
        "Claude automatically leaves the call",
        "Nothing changes",
      ],
      answer: 2,
      explain: "Claude won't join calls with external guests unless an admin authorizes it, and leaves on its own if one joins a call it's already in. Save the artifact before the room's membership can change.",
    },
    {
      q: "Your organization is HIPAA-ready. Can you use Claude Sheets and Whiteboards?",
      options: [
        "Yes, both are covered like any other Claude feature",
        "No — HIPAA, CMEK and ZDR are not yet supported for Sheets, and Whiteboards is unavailable to HIPAA-ready organizations",
        "Only Sheets, not Whiteboards",
        "Only with a signed addendum for each sheet",
      ],
      answer: 1,
      explain: "This is the launch's sharpest gap: the orgs with the most spreadsheet pain are the ones currently locked out. Confirm with whoever owns your BAA or ZDR agreement before putting real data in either surface.",
    },
  ]}
/>

## Sources & further reading

- [Get started with Claude Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets) — Anthropic Help Center. Source for the 144 functions, the 100,000-cell cap, the unsupported-feature list, plan availability and the compliance notes.
- [Get started with Claude Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards) — Anthropic Help Center. Dictation languages, collaboration and sharing, export targets, the import and connected-app restrictions.
- [Claude Whiteboards, Claude Sheets, and Claude Data](https://claude.com/resources/articles/sheets-whiteboards-data) — Anthropic's launch article. The Dashboards → Claude Data rename and the reasoning behind it, certified queries, GA dates.
- [Working with Claude Sheets, Whiteboards, and Interactive Connectors](https://claude.com/resources/articles/more-ways-to-work-with-claude-sheets-whiteboards-and-interactive-connectors) — the interactive-connector mechanism and the launch partner list.
- [Anthropic launches Claude Meetings](https://techcrunch.com/2026/11/10/anthropic-launches-claude-meetings-to-turn-workplace-discussions-into-plans-and-tasks/) — TechCrunch, November 10, 2026. Google Meet, the self-identification and auto-leave behavior, and the Team/Enterprise beta claim that conflicts with Anthropic's "coming soon."
- [What are artifacts and how do I use them?](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) — the artifact framework all of these sit inside.

## Next

- [Claude Dashboards & Claude Motion](/docs/claude-app/dashboards-and-motion) — the warehouse side in depth, now shipping as **Claude Data**.
- [Artifacts: Live, Runnable Outputs](/docs/claude-app/artifacts) — the panel all of these render in, and the rest of the template set.
- [Connectors](/docs/claude-app/connectors) — the MCP-based retrieval connectors that interactive connectors sit beside, not replace.
