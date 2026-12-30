# Ratify engineering skills for coding agents

Ratify pairs [seven engineering principles](PHILOSOPHY.md) with three skills for Codex, Claude Code, and Google Antigravity. Agree on the outcome, who owns each decision, and how to spot a plausible error. Check the real behavior and have an independent reviewer examine the structure even when every test passes.

## Install

Clone Ratify outside your project. In the Ratify directory, run the following command with just the agents you use.

```sh
./scripts/link-skills codex claude antigravity
```

| Agent | User skill directory | Design | Implement | Review |
| --- | --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills/` | `$rat-design` | `$rat-implement` | `$rat-review` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `/rat-design` | `/rat-implement` | `/rat-review` |
| [Antigravity](https://antigravity.google/docs/skills) | `~/.gemini/config/skills/` | `Use rat-design` | `Use rat-implement` | `Use rat-review` |

**Upgrading from the two-skill version?** Run `git pull --ff-only`, then rerun the installer above. It replaces obsolete links from this checkout and adds `rat-review`. Update any project instructions that still refer to `design-and-verify` or `implement`. The original `./scripts/link-codex` still works for Codex alone.

The installer needs Python 3 and symbolic links. It checks for conflicts before linking. Keep the checkout in place.

Start a fresh session in your project. Check the three skills in Codex's `/skills`, Claude Code's `/` menu, or Antigravity's skill picker. If Antigravity skips links, register the absolute path of Ratify's `skills` folder in its skill settings.

## Connect a project

Adapt [the project guide](templates/AGENTS.md) in the instructions your agent reads on entry. Merge it with existing guidance. Point to the project's authoritative rules, cases, verification commands and integration policy. Keep shared procedures in the skills. The installer only manages skill links.

Each skill links to the same [principles](PHILOSOPHY.md). Keep those relative symlinks intact when moving Ratify. With a linked installation, changes in this checkout affect all linked agents.

## From agreement to delivery

| Request | Responsibility |
| --- | --- |
| Design a behavior or revise a guarantee | [`rat-design`](skills/rat-design/SKILL.md) pins invariants, owners and [acceptance cases](skills/rat-design/references/design.md), gets an independent assessment and hands off the first observable task. Design alone stops before coding. For combined requests, `rat-implement` coordinates the transition. |
| Draft an issue or resume implementation | [`rat-implement`](skills/rat-implement/SKILL.md) reconciles the current design with dependencies, open work and the actual revision. Each issue quotes the affected rules and pairs them with checks. Drafting alone stops with the draft. |
| Implement and verify | The implementer runs [local checks](skills/rat-implement/references/verify.md), challenges complexity and brings in `rat-review` for changes to behavior, logic or ownership. It follows through on review and authorized delivery before advancing dependent work. |
| Verify only | `rat-implement` exercises the existing behavior and reports evidence without changing the project or tracker. |
| Review independently | [`rat-review`](skills/rat-review/SKILL.md) examines a change, module or entire repository read-only, even with a clean working tree. |

> Use `rat-design` to design meeting room bookings. The server might save a booking and lose the reply. What should happen on retry?

> Use `rat-implement` to draft the next booking issue from the agreement. Leave it unpublished.

> Use `rat-implement` to implement creation and retries. Leave edits and cancellations for later.

> Use `rat-review` to trace booking rules across the web app and calendar importer. All tests pass.

[Follow the booking example through a passing test suite that still hides a design flaw.](examples/booking.md)

## Independent review

Start a standalone review in a fresh session. Agents involved in the work need a separate reviewer. Some environments require explicit permission to delegate. Without required independent review, affected work pauses unless you explicitly waive it. The report marks the skipped stage as **not independently reviewed**.

### Use a different reviewer for one task

> Use `rat-implement` for this issue. I'll relay the review to a fresh Claude Code session. Prepare each request for me and wait for the reply.

The implementing agent coordinates the review. Start the other session with `/rat-review` and say it is the assigned reviewer. Relay only the goal and authoritative rules first. After its first reply, share the issue, expected results, exact revision or working changes and verification evidence with that same session. Return the findings to the implementer to check, fix, and retest. Ratify does not connect accounts or launch another CLI.

## Improve Ratify from real work

Bring a task where an agent missed a defect or created unnecessary work. Use the [evaluation guide](EVALS.md) to trace the decision, choose where to fix it, and compare the result with a similar task that already worked. Keep project-specific evidence in the project.

Try skill changes in a separate checkout so other linked sessions keep their current instructions. After updating the linked checkout, start a fresh session.
