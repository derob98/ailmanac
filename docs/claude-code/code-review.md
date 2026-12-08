# Claude Code Review: PR Reviews, REVIEW.md and /code-review

> Source: https://derob98.github.io/ailmanac/docs/claude-code/code-review · AILmanac (CC BY 4.0) · last verified 2026-12-07

How Claude reviews your pull requests: the managed Code Review service vs. local /code-review vs. ultrareview, writing a REVIEW.md that cuts nits and actually gets honored, the comment commands, gating merges from CI, and keeping review spend predictable.

<LevelBadge level="intermediate" />

<Callout type="objectives" items={[
  "Pick the right way to get a Claude review: the managed Code Review service, local /code-review, ultrareview, or your own CI",
  "Write a REVIEW.md that recalibrates severity, caps nits and skips generated files — and know why it can be silently ignored",
  "Drive reviews from a pull request with the @claude review comment commands",
  "Gate a merge on Important findings from a script, without mistaking \"no verdict\" for \"no bugs\"",
  "Estimate and cap what automatic reviews cost before rolling them out"
]} />

<VerifyNote lastVerified="2026-12-07" source="https://code.claude.com/docs/en/code-review">
Facts on this page come from the official Claude Code docs: [Code Review](https://code.claude.com/docs/en/code-review), [Customize Code Review](https://code.claude.com/docs/en/code-review-customize), [Read and request reviews on a pull request](https://code.claude.com/docs/en/code-review-pull-requests), [Code Review costs and usage](https://code.claude.com/docs/en/code-review-costs), [Review locally with /code-review](https://code.claude.com/docs/en/code-review-local) and the [Claude Code changelog](https://code.claude.com/docs/en/changelog) (v2.1.334, December 1, 2026). Plans, limits and flags change often — re-check before you roll out.
</VerifyNote>

Agents now write a large share of the code in many repositories, and the bottleneck moved to review ([why that matters](/docs/frontiers/the-verification-bottleneck)). Anthropic ships **two different reviewers** under almost the same name, and mixing them up is the most common source of "my rules are ignored":

- **Code Review** (the managed service) — reviews GitHub pull requests on Anthropic's infrastructure and posts inline comments. Team and Enterprise plans; an Owner turns it on.
- **`/code-review`** (the slash command) — reviews your branch inside your own Claude Code session, on any plan. `/review` is an alias.

They read **different instruction files**, bill differently and report differently. This page puts both — plus ultrareview and your own CI — side by side, then goes deep on the part teams get wrong: `REVIEW.md`.

## Which reviewer should you use?

| Option | Starts when | Runs on | Who can use it | Reads |
|---|---|---|---|---|
| **Code Review** (managed) | PR opened / pushed (per repo setting) or an `@claude review` comment | Anthropic infrastructure | Team & Enterprise orgs on GitHub, once an Owner enables it | `CLAUDE.md` + `REVIEW.md` |
| **`/code-review`** | You type it (or ask Claude to review) | Your Claude Code session | Anyone, any plan | `CLAUDE.md` (see the REVIEW.md note below) |
| **Ultrareview** (`/code-review ultra`) | You start it from Claude Code | A cloud sandbox | Requires a claude.ai sign-in | Your branch vs. the default branch |
| **Claude in your CI** | Your pipeline's events | Your own runners | Anyone with an API key or cloud credentials | Whatever your workflow passes |
| **Your own reviewer** | You or Claude invoke a [subagent](/docs/claude-code/subagents) or [skill](/docs/claude-code/skills) | Wherever Claude Code runs | Anyone who writes one | Whatever you give it |

A rule of thumb that falls out of the table: **use `/code-review` before you push, and Code Review after.** The local command catches bugs while they're cheap to fix in your own context; the managed service is the shared, consistent gate every PR passes through.

:::caution[Not available everywhere]
The managed service isn't available to organizations with Zero Data Retention or the HIPAA configuration, isn't covered by Anthropic's BAA, and isn't yet available with customer-managed encryption keys. Ultrareview isn't available on Amazon Bedrock, Google Cloud's Agent Platform or Microsoft Foundry — there, `/code-review ultra` falls back to a local review. Check the official availability notes before you plan around either.
:::

## How a managed review works

```mermaid
flowchart LR
    PR["Pull request<br/>opened / pushed / @claude review"] --> F["Find<br/>several agents read the diff<br/>+ surrounding code in parallel"]
    F --> V["Verify<br/>candidate findings checked<br/>against the code"]
    V --> R["Rank<br/>deduplicate + sort<br/>by severity"]
    R --> P["Post<br/>inline comments, summary,<br/>'Claude Code Review' check run"]
    RM["REVIEW.md + CLAUDE.md<br/>(from the base/default branch)"] -.-> F
    RM -.-> V
    RM -.-> R
```

Four things in that pipeline shape how you should use it:

- **It reads, it doesn't run.** A review works from the diff and the surrounding code without building or executing anything. Your test suite is still the thing that proves behavior — see [CI for agent-written code](/docs/playbooks/ci-for-agent-written-code).
- **It doesn't block by itself.** The check run concludes as neutral (or skipped), which GitHub counts as passing for a required check. If you want findings to gate a merge, you do that yourself (see [Gate a merge from CI](#gate-a-merge-from-ci)) or through a Claude Approvals policy.
- **You don't pick the model.** Code Review chooses the models; you control thoroughness with the **review level** — Quick, Standard (default) or Deep — set per organization and overridable per repository.
- **Access is read-only inside the review.** It doesn't push commits; on the PR it posts comments and the check run and resolves its own earlier threads.

### Reading the findings

| Marker | Severity | Meaning |
|---|---|---|
| 🔴 | Important | A bug that should be fixed before merging |
| 🟡 | Nit | A minor issue worth fixing |
| 🟣 | Pre-existing | A bug that was already in the codebase before this PR |

To clear a finding, resolve its thread or push a fix — the next review resolves its own earlier thread when it judges the issue fixed. If you disagree, **reply** to the comment: the next review reads the replies on its earlier findings. When the same kind of wrong finding keeps coming back, that's the signal to add a rule to `REVIEW.md` rather than arguing on every PR.

## REVIEW.md: tune what gets flagged

Two files steer the managed reviewer:

- **`CLAUDE.md`** — your [project instructions](/docs/claude-code/claude-md). A review reads the root file plus the `CLAUDE.md` in the parent directories of each changed file, and can flag changes that break them.
- **`REVIEW.md`** — instructions for reviews alone: what to flag, at what severity, what to skip. Freeform Markdown at the repository root. It changes *what* the review finds and reports, not the format of the review.

Keep general project context in `CLAUDE.md` (every task reads it, including local `/code-review`), and keep review-only rules in `REVIEW.md`.

### A starter REVIEW.md

Each section below answers one symptom the official docs list: wrong things marked Important, too many nits, comments on generated code or on what CI already checks, a team rule that isn't checked, and findings that turn out to be wrong.

<PromptCard title="REVIEW.md — backend service starter (adapt the paths)">{`# Review instructions

## What Important means here

Important is reserved for findings that would break behavior, leak data,
or block a rollback: incorrect logic, queries not scoped to the caller's
tenant, PII in logs or error messages, migrations that aren't backward
compatible. Style, naming and refactoring suggestions are Nit at most.

## Cap the nits

Report at most five Nits per review.

## Do not report

- Anything CI already enforces: lint, formatting, type errors, spelling
- Generated code under \`src/gen/\`, any \`*.lock\` file, vendored code
- In \`scripts/\`, only report if near-certain and severe

## Always check

- Every new API route has an integration test
- Log lines never include email addresses, user IDs or request bodies

## Evidence bar

Behavior claims need a file:line citation in the source,
not an inference from a function's name.`}</PromptCard>

### Why your REVIEW.md gets ignored

This is the part almost nobody documents well, and it's where most "Claude ignored my rules" reports come from.

**1. It's read from the base branch, never from the PR.** Code Review reads `REVIEW.md` from the pull request's base branch or the default branch — never from the pull request's own changes. A PR that *adds* `REVIEW.md` isn't reviewed by it. Merge the file first. (This is also a security property: a PR can't rewrite the rules it's judged by.)

**2. The softening rules need a protected branch.** Lowering a finding's severity, excluding paths or classes of issue, and capping nits are honored only when the root file is read from a **protected** default branch. What counts as protection: on the default branch, a classic branch protection rule or a ruleset; on any other branch, a ruleset only. A ruleset counts if it restricts updates, or requires pull requests with at least one approval *and* dismisses stale approvals on a new push (or requires the approval to come after the last push).

| Your branch setup | Copy read | Files read |
|---|---|---|
| Default branch protected; PR targets it (or an unprotected branch) | Default branch | Root file, its includes, most subdirectory files |
| PR targets another branch protected by a ruleset | That base branch | Root file, its includes, most subdirectory files |
| Default branch unprotected, base branch has no protection | Default branch | Root file only |
| Code Review can't confirm protection (e.g. unprotected default + base with only a classic rule) | **None** | **None** |

The last row is the trap: with that setup, no `REVIEW.md` is applied at all.

**3. Includes have strict rules.** You can split rules into files and pull them in with a line containing only `@file.md`:

```markdown
# Review instructions

Report at most five Nits per review.

@review-security.md
@review-api.md
@.claude/skills/api-review/SKILL.md
```

- Included files must sit **at the repository root**, beside `REVIEW.md` — `@docs/rules.md` isn't included. The one exception is a skill, written as `.claude/skills/<folder>/SKILL.md`.
- Names must match exactly (case included) and contain no spaces. A non-matching name stays as plain text, and the check run does **not** report it as skipped.
- Includes are one level deep: an `@` line inside an included file stays plain text.
- At most **eight** included files; `REVIEW.md` plus its includes under **150,000 bytes** (a file that would cross the limit is skipped whole); a skill file at most **30,000 bytes**.
- More than **64** Markdown links to repository files across `REVIEW.md` and its includes makes the review skip your **whole** root `REVIEW.md` (http/https/mailto and `#` anchor links don't count).
- Includes are only expanded on a protected branch. On an unprotected default branch, the `@` line stays as text.

**4. An included skill only contributes its body.** Code Review doesn't read its frontmatter, doesn't run `!` injected commands, leaves `$ARGUMENTS` as written, and doesn't accept exclusions or nit caps from a skill's text — put those in `REVIEW.md` or a file beside it.

**5. Some subdirectories are skipped.** On a protected branch you can add a `REVIEW.md` in a subdirectory (for example `services/billing/REVIEW.md`) to add checks for changes under it. But files in or below directories named like tests, fixtures, examples, `generated`, `vendor`, `node_modules` and similar are skipped — put rules for those in the root file. Keep the subdirectory files that apply to one PR under 150,000 bytes in total.

:::tip[Debug it from the check run]
When something in `REVIEW.md` didn't apply, open the PR's **Checks** tab → **Claude Code Review**. The check run reports skipped include lines and says when instructions weren't applied — but, as noted above, not every silent case shows up there.
:::

## Driving reviews from the pull request

Post these as a **new top-level PR comment**, with the command alone on the first line (other text can follow). Inline diff comments, review bodies and edited comments don't count; you need write, maintain or admin permission; bot comments are ignored; the PR must be open.

<PromptCard title="Comment commands">{`@claude review          # one review now
@claude review always   # review now + review every future push on this PR
@claude review stop     # end the push subscription (also: off, pause)`}</PromptCard>

Drafts and PRs from forks are skipped by automatic reviews — request them with a comment. A misspelled `always` or `stop` is read as a plain `@claude review`. And in a repository set to **After every push**, `stop` doesn't stop push reviews; converting the PR to a draft does.

After a push that doesn't change which lines the PR adds and removes (an empty commit, a clean merge of the base, a clean rebase), Code Review can keep the earlier result instead of re-reviewing. The check run then reads **"Code review skipped — no new changes"** or **"Code review not repeated — earlier findings still open"**. Comment `@claude review` or click **Re-run** to force a fresh review.

## Gate a merge from CI

Because the check run is neutral, blocking a merge on Important findings is your job. The check run's Details text ends with a machine-readable line:

```text
<!-- bughunter-severity: {"nit":1,"normal":2,"pre_existing":0} -->
```

`normal` is the count of **Important** findings. A gate script, in the order the docs prescribe:

```bash
# CHECK_RUN_ID = id of the "Claude Code Review" run on the PR head commit:
#   gh api repos/OWNER/REPO/commits/<sha>/check-runs --jq '.check_runs[] | {id, name}'
TITLE=$(gh api repos/OWNER/REPO/check-runs/$CHECK_RUN_ID --jq .output.title)

case "$TITLE" in
  "Code review not repeated"*) echo "Earlier Important findings still open"; exit 1 ;;
  *"no new changes")           echo "No open Important findings";        exit 0 ;;
esac

IMPORTANT=$(gh api repos/OWNER/REPO/check-runs/$CHECK_RUN_ID --jq '
  (.output.text | split("\n") | last
    | scan("^<!-- bughunter-severity: (.*) -->$")[0] | fromjson)?
  // error("no severity line") | .normal') || { echo "No verdict"; exit 1; }

[ "$IMPORTANT" -eq 0 ] || { echo "$IMPORTANT Important finding(s)"; exit 1; }
```

Two details make or break this:

- **Parse only the last line.** The lines above it can contain file names from the PR — attacker-controlled text if the PR comes from an untrusted contributor.
- **A missing line is "no verdict", not "zero findings".** Treat it as a failure (or a manual check), never as a pass.

The counts include findings from earlier reviews whose threads are still open, so resolving or fixing threads is what clears the gate.

## Local /code-review in 60 seconds

<PromptCard title="/code-review — the commands worth memorizing">{`/code-review                      # your branch + uncommitted changes
/code-review main...my-feature    # one branch against another
/code-review 1234                 # a pull request by number
/code-review src/auth             # a path
/code-review low                  # fewer, higher-confidence findings
/code-review --fix                # apply findings to the working tree
/code-review --comment 1234       # post findings as inline PR comments
/code-review ultra --fix          # deeper cloud review, then apply fixes`}</PromptCard>

- In a terminal session it runs as a **background subagent** with its own context, so it doesn't fill your conversation.
- **Effort is sticky:** with no level typed, it reuses the last level you typed (`low` = fewer, more confident findings; `medium`–`max` broaden coverage). `ultra` neither uses nor updates that memory.
- **`--fix` and rewind:** a background review's `--fix` edits happen outside your session's [checkpoints](/docs/claude-code/checkpoints-and-rewind), so `/rewind` won't undo them — use git. Commit before you run it.
- **Stop Claude from launching it on its own** while keeping it typeable: set `"skillOverrides": { "code-review": "user-invocable-only" }` in a settings file.

:::note[REVIEW.md and the local command — sources disagree]
The official [`/code-review` page](https://code.claude.com/docs/en/code-review-local) says the local command follows your `CLAUDE.md` and **doesn't read `REVIEW.md`**. The [changelog for v2.1.334](https://code.claude.com/docs/en/changelog) (December 1, 2026) says it "added folder-level REVIEW.md support to `/code-review`: local reviews also follow REVIEW.md files in folders above a committed change." Until the docs catch up, put anything you need applied by **both** reviewers in `CLAUDE.md`, and test the local behavior on your own version (`claude --version`).
:::

## Keep the bill predictable

The managed service has **no flat per-review price**: it's billed on token usage through usage credits, separately from your plan's included usage, and charged to the organization. Cost per review scales with the review level, the size of the change, the complexity of the surrounding code and how many candidate issues need verifying. The number of reviews is set by each repository's **Review runs** setting — and a newly added repository starts at **After every push**, the most expensive option.

<Steps items={[
  {title: "Set a spend limit first", body: "At claude.ai/admin-settings/usage, set a monthly limit for the Claude Code Review service. Reviews are skipped (with a PR comment naming the cause) when that limit, the organization limit or the credit balance runs out — or when what's left is below the expected cost of one review."},
  {title: "Pilot on a few representative repos", body: "Enable Code Review with Review runs set to \"Once after PR creation\" or \"Manual (@claude review)\" — not the default After every push."},
  {title: "Read the real average", body: "After several reviews, open Organization settings → Claude Ship, click Edit on each repository row and read the average cost per review."},
  {title: "Do the arithmetic", body: "Average cost × PRs opened per month. If you plan to use After every push, multiply again by the typical number of pushes per PR."},
  {title: "Tune before you scale", body: "Use Quick for routine repos and Deep only for critical ones; use @claude review always to opt individual high-risk PRs into push reviews instead of a whole repository."}
]} />

Track activity at `claude.ai/analytics/code-review`. Its repository costs are estimated at list price and only cover reviews that were posted — your Anthropic bill is the source of truth.

## Common mistakes

- **Adding `REVIEW.md` in the same PR you want it to govern.** It's read from the base branch; merge it first.
- **Leaving the default branch unprotected** and wondering why nit caps and exclusions don't work.
- **Putting `@docs/review-rules.md` in `REVIEW.md`.** Only root-level files (and `.claude/skills/<folder>/SKILL.md`) are included.
- **Treating a green check as "no bugs".** The check is neutral by design; a review with no findings doesn't mean the code is correct or secure.
- **Rolling out on After every push** without a pilot or a spend limit.
- **Running `/code-review --fix` on uncommitted work** and expecting `/rewind` to undo it.

<Quiz questions={[
  {q: "Your PR adds a REVIEW.md that caps nits at three. The same PR gets 11 nits. Why?", options: ["REVIEW.md only supports caps of five or more", "Code Review reads REVIEW.md from the base or default branch, never from the PR's own changes", "Nit caps must go in CLAUDE.md", "The review level was set to Deep"], answer: 1, explain: "REVIEW.md is read from the base/default branch. Merge it first — and protect that branch, since nit caps are honored only from a protected branch."},
  {q: "Your CI gate script finds no bughunter-severity line in the check run. What should it do?", options: ["Pass — no line means zero findings", "Treat it as no verdict and fail or ask for a manual check", "Re-parse the whole Details text for the word Important", "Approve the PR automatically"], answer: 1, explain: "The docs say a missing line is no verdict rather than zero findings. And only the last line should be parsed, because lines above it can contain file names from the PR."},
  {q: "You want every PR reviewed by Claude, on the Pro plan, with no admin setup. Which option fits?", options: ["The managed Code Review service", "Local /code-review, run before you push", "Code Review with Review runs set to Manual", "There is no option on Pro"], answer: 1, explain: "The managed service is for Team and Enterprise organizations and needs an Owner to enable it. /code-review works on any plan inside your own Claude Code session."}
]} />

<Callout type="takeaways" items={[
  "Two reviewers, two rule files: the managed service reads CLAUDE.md + REVIEW.md; local /code-review is documented as reading CLAUDE.md — put shared rules there",
  "REVIEW.md comes from the base branch and its softening rules need branch protection — merge it, then protect the branch",
  "The check run never blocks on its own: gate merges on the 'normal' count from the last line, and treat a missing line as no verdict",
  "Pilot with a spend limit and 'Once after PR creation' before scaling — new repos default to After every push"
]} />

## Next

- [CI for agent-written code](/docs/playbooks/ci-for-agent-written-code) — the tests and checks a reviewer that only reads code can't replace
- [Open Code Review: the hybrid AI reviewer](/docs/models/open-code-review-hybrid-ai-reviewer) — a cross-model reviewer that doesn't share the author's context
- [CLAUDE.md](/docs/claude-code/claude-md) — write the project rules both reviewers follow
