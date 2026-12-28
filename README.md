# Ratify: Engineering skills for coding agents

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

The installer needs Python 3 and symbolic links. It checks for conflicts before linking. Keep the checkout in place. Edits to existing skills apply to every linked agent.

Start a fresh session in your project. Check the three skills in Codex's `/skills`, Claude Code's `/` menu, or Antigravity's skill picker. If Antigravity skips links, register the absolute path of Ratify's `skills` folder in its skill settings.

## Start in a project

Adapt the [project guide](templates/AGENTS.md) to point to the project's agreements, cases, and local commands. Existing documents, issues, and tests can serve these roles. The installer leaves project files and agent settings untouched.

## Design and implement a feature

> Use `rat-design` to design meeting room bookings. The server might save a booking and lose the reply. What should happen when the user tries again?

[`rat-design`](skills/rat-design/SKILL.md) develops the [design and verification cases](skills/rat-design/references/design.md) together. One independent reviewer derives the results from the rules and inputs, then sees the proposed answers and looks for gaps. The skill hands off the first task and stops before coding. You can also request design alone or start from an approved design.

> Use `rat-implement` to build booking creation and retries. Leave edits and cancellations for later.

[`rat-implement`](skills/rat-implement/SKILL.md) reuses the project's cases and [checks the actual behavior locally](skills/rat-implement/references/verify.md). It instructs the agent to call `rat-review` whenever behavior, logic, or ownership changes. After a fix, the agent rechecks only the affected paths. Mechanical edits get targeted checks. You can also request verification alone without edits.

[Follow the booking example from the first question through a passing test suite that still hides a design flaw.](examples/booking.md)

## Review existing code

> Use `rat-review` to review this entire repository. Trace booking rules across the web app and calendar importer. All tests pass.

[`rat-review`](skills/rat-review/SKILL.md) also runs on its own. Give it a change, a module, or a whole repository, even with a clean working tree. It reports findings by impact, with code locations, evidence, and gaps in coverage. A standalone review leaves your files untouched.

Start a standalone review in a fresh session. An agent involved in the work needs a separate reviewer. Some environments require explicit permission to delegate. Without independent review, affected work pauses unless you explicitly agree to skip it. The report marks it as not independently reviewed.

### Use a different reviewer for one task

> Use `rat-implement` for this issue. I'll relay the review to a fresh Claude Code session. Prepare each request for me and wait for the reply.

The implementing agent coordinates the review. Start the other session with `/rat-review` and say it is the assigned reviewer. Relay the scope and guarantees first. After its first reply, share the exact revision or working tree and verification evidence with that same session. Return the findings to the implementer to check, fix, and retest. Ratify does not connect accounts or launch another CLI.

## Improve Ratify from real work

Bring a task where an agent missed a defect or created unnecessary work. Use the [evaluation guide](EVALS.md) to trace the decision, choose where to fix it, and compare the result with a similar task that already worked. Keep project-specific evidence in the project.

Try skill changes in a separate checkout so other linked sessions keep their current instructions. After updating the linked checkout, start a fresh session.
