# Skills over MCP: Server-Delivered Skills

> Source: https://derob98.github.io/ailmanac/docs/claude-code/mcp-skills · AILmanac (CC BY 4.0) · last verified 2026-11-30

MCP servers can now ship skills, not just tools. How Claude Code names, approves, blocks and troubleshoots them (v2.1.331+), what the io.modelcontextprotocol/skills extension guarantees, and the new PreSkillShellCommand hook.

<LevelBadge level="advanced" />

<Callout type="objectives" items={[
  "Understand what changes when a skill arrives from an MCP server instead of a folder on disk",
  "Call an MCP skill by its server:skill name, and predict the name a connector or plugin server gets",
  "Write the permission rules that block, prompt for, or pre-approve one server's skills",
  "Know which sessions, models and connections can't use MCP skills — the usual reason they \"don't show up\"",
  "Guard the shell commands a skill runs while loading with the PreSkillShellCommand hook"
]} />

<VerifyNote lastVerified="2026-11-30" source="https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers">
Claude Code facts on this page come from the official docs for [MCP skills](https://code.claude.com/docs/en/mcp#use-skills-from-mcp-servers), [skills](https://code.claude.com/docs/en/skills#skills-from-mcp-servers), the [PreSkillShellCommand hook](https://code.claude.com/docs/en/hooks#preskillshellcommand) and the [changelog](https://code.claude.com/docs/en/changelog) (v2.1.332, November 25, 2026). Protocol facts come from the [Skills extension overview](https://modelcontextprotocol.io/extensions/skills/overview) on modelcontextprotocol.io. MCP skills are a **public beta** — requirements and limits are the part most likely to move.
</VerifyNote>

Until now a [skill](/docs/claude-code/skills) was a folder: a `SKILL.md` plus scripts, sitting in `~/.claude/skills/`, a project's `.claude/skills/`, or a plugin. An [MCP server](/docs/claude-code/mcp) could give Claude **tools**, but the know-how for *using* those tools well — the checklist, the order of calls, the reference doc — had to be shipped separately and kept in sync by hand.

**Skills over MCP** closes that gap. A server can now serve skills alongside its tools, so the workflow travels with the service it describes. Claude Code added this as a beta in v2.1.331 and listed it in the v2.1.332 release notes on November 25, 2026. It is built on an official MCP extension, so it is not a Claude-only trick: any MCP host can implement it.

## The protocol in one minute

The extension is `io.modelcontextprotocol/skills`, specified in SEP-2640 (status: Final) and maintained by the Skills Over MCP Working Group. It adds two methods and reuses one MCP already had:

| Method | What it does |
|---|---|
| `skills/list` | Lists skills with their full frontmatter and a **file manifest** — every file's URI, SHA-256 digest and byte size |
| `skills/get` | Fetches one skill entry by URI, even if it isn't listed |
| `resources/read` | Reads `SKILL.md` and supporting files — skills are delivered through the existing Resources primitive |

A skill served this way is still an ordinary [Agent Skill](https://agentskills.io/specification): a directory with a `SKILL.md` and optional files. Servers **should** use `skill://` URIs. The design choice that matters most for you is the manifest:

```mermaid
sequenceDiagram
    participant Model
    participant Host as Host (Claude Code)
    participant Server as MCP server
    Host->>Server: skills/list
    Server-->>Host: names, descriptions, file manifest + digests
    Model->>Host: load "code-review"
    Host->>Host: approval? (mode + rules)
    Host->>Server: resources/read SKILL.md
    Server-->>Host: content
    Host->>Host: verify size + SHA-256 + frontmatter
    Host->>Model: verified instructions, tagged with server origin
```

The spec requires hosts to refuse content that fails verification, to restrict file reads to URIs in the manifest, and to **revoke a saved approval when any file is changed, added or removed**. That last rule is the protocol's answer to the [rug pull](/docs/security/mcp-tool-poisoning-and-rug-pulls): a server can still change a skill at any time, but it can't do it silently under an approval you gave to an earlier version.

:::warning[Digests prove consistency, not safety]
A matching SHA-256 only proves you got the bytes the server listed. It says nothing about whether those instructions are trustworthy. The spec says it plainly: hosts must treat skill content as **untrusted input**. A skill can direct Claude to run code — add only servers you trust.
:::

## Using MCP skills in Claude Code

<Steps items={[
  {title: "Check you're on a supported setup", body: "Claude Code v2.1.331 or later, a Fable model or Claude Opus 4.8, Sonnet 5, Haiku 5.5 or later, and a direct connection to Anthropic with feature-flag fetching on. The full list of setups that can't use them is in the next section."},
  {title: "Find the skill", body: "Type `/` at the prompt (terminal, VS Code, or the Desktop app's Code tab), or run `/skills` in the terminal or VS Code. MCP skills appear as `server:skill`; your own skills keep their plain names."},
  {title: "Run it", body: "Ask Claude in plain language and let it pick the skill, or type the name as a command. For a server named `docs` with a `pdf` skill: `/docs:pdf report.pdf`. Typing the command yourself never needs approval."},
  {title: "Answer the approval — or set a rule", body: "In auto mode (the default) there's no prompt: the classifier decides whether the skill loads, without reading it. In Manual or acceptEdits mode you get a prompt; \"Allow this version\" skips it until the server changes the skill's files."},
  {title: "If it doesn't appear, troubleshoot", body: "Check `/status` for a Features row naming a variable such as DISABLE_TELEMETRY, the server's `/mcp` page for a Protocol row, and `claude --debug=mcp`."}
]} />

### How the name is built

| Where the server comes from | Skill name |
|---|---|
| A server you added, named `docs` | `docs:pdf` |
| A claude.ai connector named "Docs" | `claude_ai_Docs:pdf` |
| A `docs` server bundled in plugin `my-plugin` | `plugin_my-plugin_docs:pdf` |

In the server part, spaces and punctuation other than `-` become `_`.

### Rules that block, prompt, or pre-approve

Add these with `/permissions`, or in a settings file. Examples use a server named `docs`:

| Goal | List | Rule |
|---|---|---|
| Block all its skills, including typed commands | `deny` | `Skill(mcp__docs__*)` |
| Block only its `pdf` skill | `deny` | `Skill(docs:pdf)` |
| Block its skills **and** its tools | `deny` | `mcp__docs` |
| Prompt every time Claude loads one | `ask` | `Skill(mcp__docs__*)` |
| Approve every version of its skills | `allow` | `Skill(mcp__docs__*)` |

```json title=".claude/settings.json — block one server's skills, prompt for another's"
{
  "permissions": {
    "deny": ["Skill(mcp__scratch__*)"],
    "ask":  ["Skill(mcp__docs__*)"]
  }
}
```

Three details trip people up:

- **An `ask` rule beats every mode.** With an `ask` rule, Claude needs approval each time it loads the skill — even in auto and `bypassPermissions` modes.
- **`allow` only works in some places.** Put it in user or managed settings; it covers servers added at user or local scope and managed servers, but **not** connectors, `.mcp.json` servers, or plugin servers. A skill-name `allow` rule can't skip the prompt either — set the rule on the server.
- **Deny doesn't stop resource reads.** With `deny` rules, normal resource reads from the server still work. To stop Claude reading any server's resources — including an allowed skill's supporting files — deny `ReadMcpResourceTool`.

One more difference from a skill on disk: an MCP skill gets **no `allowed-tools` grant**. Whatever its frontmatter says, its tool calls go through your normal permissions.

## Why MCP skills "don't show up"

This is the beta's biggest source of confusion. MCP skills are **not supported** when any of these apply:

| Category | Not supported |
|---|---|
| Sessions | Cloud sessions, `claude -p`, `claude remote-control` server mode, GitHub Actions, the Agent SDK |
| Servers in the Desktop app | Connectors, Desktop extensions, servers from `claude_desktop_config.json` |
| Connections | Cloud providers, a custom `ANTHROPIC_BASE_URL`, `apiKeyHelper`, `ANTHROPIC_AUTH_TOKEN` |
| Compliance | Organizations with a setting such as HIPAA or zero data retention (for connectors, also customer-managed encryption keys) |

And by plan and login:

- **Pro, Max or Ultra with `/login`** — on.
- **Team or Enterprise with `/login`** — off until the organization turns them on (an Owner enables **Skills over MCP** for connectors; for other servers, `disableDirectMcpSkills: false` in managed settings).
- **Long-lived token** from any of those plans — on.
- **API key or Console login** — rolling out (off until the rollout reaches you). With a token, key or Console login, claude.ai connectors don't load, so only your other MCP servers can supply skills.

That first table means MCP skills are an **interactive** feature for now: a headless `claude -p` pipeline won't see them. If an unattended job depends on a skill, ship it as a file in the repo or a plugin instead.

Other limits: each server shows up to 100 skills; for scanned skills, 100 KB per text file and 400 KB per skill, and skills containing an archive or other unsupported binary (such as WebP or OTF) don't load. A server must support MCP revision 2026-07-28 or later — see [MCP 2026-07-28: Stateless](/docs/api/mcp-2026-07-28-stateless) — and a stdio server that takes more than 3 seconds to start should be launched as the installed program rather than through `npx`.

### Who scans what

Anthropic scans skills from **third-party Directory connectors you add on claude.ai**, and from **custom connectors** while an Enterprise organization keeps "Skill and plugin security scanning" on. A version loads only after it passes. Anthropic does **not** scan skills from other servers — including Directory servers you add with `claude mcp add`. For those, the vetting is yours: see [Vetting Agent Skills You Install](/docs/security/vetting-agent-skills).

## Guarding skill shell commands: PreSkillShellCommand

Skills can contain **injected commands** — `` !`git status` `` inline, or a fenced block opened with ```` ```! ```` — that run while the skill *loads*, so their output lands in the prompt. Here's the catch the new hook fixes: **`PreToolUse` hooks don't fire for injected commands.** A guard you wrote for Claude's own Bash calls never saw them.

`PreSkillShellCommand` (v2.1.332+) runs before each injected command, after the permission check on it, and also in `bypassPermissions` mode. It can **only block** — never approve or rewrite. To harden it, follow the docs' recipe:

```json title=".claude/settings.json (macOS/Linux)"
{
  "hooks": {
    "PreSkillShellCommand": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh",
            "args": [],
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```

- **Matcher `Bash|PowerShell`** covers both tools that run injected commands.
- **A non-async `command`, `http` or `mcp_tool` hook.** A `prompt` or `agent` hook on this event can't run, and Claude Code blocks every command it matches.
- **Define it in settings or a plugin, not in the skill's own frontmatter.** On a skill's first load in a session, inside a subagent, or in a forked skill, its own frontmatter hooks don't apply.
- **`onFailure: "block"`**, so a hook that crashes or times out doesn't wave the command through.
- **Keep the script on `PreToolUse` too.** In auto mode, a command that would need approval doesn't run at load time — Claude may run it later as a normal tool call, which fires `PreToolUse`, not this event.

The hook's input adds `command_name` (the skill loading), `command_source` (such as `userSettings`, `projectSettings`, `plugin`, `builtin`) and `invoked_by` (`user`, `claude`, or `other`). Exit 2 or return `permissionDecision: "deny"` and the skill still loads, but Claude reads `[not run: blocked by hook: <reason>]` instead of the output. Return `continue: false` to stop the whole skill from loading.

:::caution[Update before you add it]
Claude Code v2.1.331 and older run injected commands **without** calling this hook — and a settings file that names it opens every interactive session with an `Unknown hook event` warning. Upgrade first; to enforce it across a team, use the `requiredMinimumVersion` setting. If you simply don't want skills running shell commands at all, `"disableSkillShellExecution": true` in managed settings replaces them with a placeholder (bundled and managed skills are exempt).
:::

Test it safely, as the docs suggest: create `.claude/skills/hook-test/SKILL.md` containing only the line below, then type `/hook-test`. The `echo` deletes nothing; with the block-`rm` script installed you should see a `Not run in /hook-test` line.

<PromptCard title="Contents of .claude/skills/hook-test/SKILL.md">{"!`echo 'rm -rf'`"}</PromptCard>

## Beyond Claude: who else speaks this

Because it's an MCP extension, a skills-serving server isn't tied to one assistant. The community-maintained [extension support matrix](https://modelcontextprotocol.io/extensions/client-matrix) tracks which hosts implement it; when this page was verified it listed **ChatGPT** with *partial* support, along with tooling such as the MCP Inspector (which can verify a server's skills) and fast-agent. Support is moving quickly — check the matrix rather than trusting any static list, including this one. To build one, start from the [ext-skills specification](https://github.com/modelcontextprotocol/ext-skills) and see [Build Your First MCP Server](/docs/walkthroughs/first-mcp-server).

## Common mistakes

- **Expecting MCP skills in CI.** `claude -p`, GitHub Actions and the Agent SDK can't use them. Keep pipeline skills in the repo.
- **Relying on a `PreToolUse` guard.** It never sees a skill's load-time shell commands; add `PreSkillShellCommand` too.
- **Writing `allow` for a connector.** `allow` rules don't cover connectors, `.mcp.json` servers or plugin servers.
- **Trusting "it passed the scan" for every server.** Only certain connectors are scanned; `claude mcp add` servers are not.
- **Assuming one approval lasts forever.** "Allow this version" means exactly that — any change to the skill's files brings the prompt (or classifier) back.

<Quiz questions={[
  {q: "Your PreToolUse hook blocks `rm -rf`. A skill's SKILL.md contains an injected `!` command that runs `rm -rf`. What happens before v2.1.332's new hook is configured?", options: ["PreToolUse blocks it as usual", "PreToolUse doesn't fire for injected commands, so it isn't caught by that hook", "Injected commands never run in Claude Code", "The skill refuses to load"], answer: 1, explain: "The hooks docs state that PreToolUse hooks don't fire for injected commands — that's why PreSkillShellCommand exists. (Permission rules are still checked.)"},
  {q: "A server named `docs` comes from a claude.ai connector called \"Docs\". What's its `pdf` skill called?", options: ["docs:pdf", "mcp__docs__pdf", "claude_ai_Docs:pdf", "plugin_docs:pdf"], answer: 2, explain: "Connector servers get a prefix: claude_ai_Docs:pdf. A server you added yourself would be docs:pdf."},
  {q: "You approved \"Allow this version\" for a skill. The server later edits one supporting file. What happens?", options: ["Nothing — the approval covers the skill name", "The approval no longer applies until you approve the new version", "The skill is permanently blocked", "Claude Code silently loads the old cached copy"], answer: 1, explain: "Claude Code's approval lasts until the server changes the skill's files, and the MCP spec requires a changed, added or removed file to revoke persisted approval."}
]} />

<Callout type="takeaways" items={[
  "MCP servers can now serve skills alongside tools via the official io.modelcontextprotocol/skills extension (SEP-2640, Final)",
  "In Claude Code they're a public beta (v2.1.331+), named server:skill, interactive only — not in claude -p, GitHub Actions or the Agent SDK",
  "Control them per server with Skill(mcp__name__*) rules; an ask rule prompts even in auto and bypass modes",
  "Approvals are bound to the exact file manifest — any change asks again",
  "PreToolUse never saw a skill's load-time shell commands; PreSkillShellCommand (v2.1.332+) can block them"
]} />

## Next

- [Vetting Agent Skills You Install](/docs/security/vetting-agent-skills) — what to read before you trust a skill, from any source
- [Hooks](/docs/claude-code/hooks) — the full hook lifecycle this event plugs into
- [MCP Tool Poisoning & Rug Pulls](/docs/security/mcp-tool-poisoning-and-rug-pulls) — the attack class manifest pinning is designed to blunt
