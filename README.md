# Ratify: Engineering skills for coding agents

Ratify pairs [seven engineering principles](PHILOSOPHY.md) with three skills for Codex, Claude Code, and Google Antigravity. Agree on what a correct result looks like before writing code. Then check that a plausible bug actually fails the test. Even when every test passes, have an independent reviewer look for decisions the code makes twice.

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

## Design and implement a feature

> Use `rat-design` to design meeting room bookings. The server might save a booking and lose the reply. What should happen when the user tries again?

[`rat-design`](skills/rat-design/SKILL.md) helps you distinguish a retry from a new request for the same room and time. It records the [design](skills/rat-design/references/design.md), gets an independent review, and [prepares verification](skills/rat-design/references/setup-verification.md) with inputs and expected results. It stops before coding. You can also request design alone or start from an approved design.

> Use `rat-implement` to build booking creation and retries. Leave edits and cancellations for later.

[`rat-implement`](skills/rat-implement/SKILL.md) builds the behavior and [verifies it locally](skills/rat-implement/references/verify.md). For substantial changes, it automatically invokes `rat-review` on the change and affected paths, [fixes confirmed problems](skills/rat-implement/references/correct.md), and reruns affected checks. Minor edits get targeted checks. You can also request verification alone without edits.

[Follow the booking example from the first question through a passing test suite that still hides a design flaw.](examples/booking.md)

## Review existing code

> Use `rat-review` to review this entire repository. Trace booking rules across the web app and calendar importer. All tests pass.

[`rat-review`](skills/rat-review/SKILL.md) also runs on its own. Give it a change, a module, or a whole repository, even with a clean working tree. It reports findings by impact, with code locations, evidence, and gaps in coverage. A standalone review leaves your files untouched.

Independent review requires a separate agent with no prior conversation. Some environments require explicit permission to delegate. The agent should disclose any skipped review.

### Use a different reviewer for one task

> Use `rat-implement` for this issue. I'll relay the review to a fresh Claude Code session. Prepare each request for me and wait for the reply.

The implementing agent coordinates the review. Start the other session with `/rat-review` and say it is the assigned reviewer. Relay the scope and guarantees first. After its first reply, share the exact revision or working tree and verification evidence with that same session. Return the findings to the implementer to check, fix, and retest. Ratify does not connect accounts or launch another CLI.

## Change the skills

Adapt the [project instructions](templates/AGENTS.md) to point to your design and local checks. The installer leaves project files and agent settings untouched.

Fix project-specific problems in that project's code and checks. For a change to a shared skill, pick a failure case and a valid comparison case from the [evaluation scenarios](EVALS.md). Run each version in fresh sessions. Check what improved and what extra work the change introduced.

If you use symlinks, test changes in a separate checkout. Apply reviewed changes to the linked copy and start a fresh session.
