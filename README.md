# Ratify: Engineering skills for coding agents

Ratify pairs [seven engineering principles](PHILOSOPHY.md) with two skills for Codex, Claude Code, and Google Antigravity. Agree on what a correct result looks like before writing code. Then check that a plausible bug actually fails the test. Even when every test passes, have an independent reviewer look for decisions the code makes twice.

## Install

Clone Ratify outside your project. In the Ratify directory, run the following command with just the agents you use.

```sh
./scripts/link-skills codex claude antigravity
```

| Agent | User skill directory | Start a design | Implement it |
| --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills) | `~/.agents/skills/` | `$design-and-verify` | `$implement` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `/design-and-verify` | `/implement` |
| [Antigravity](https://antigravity.google/docs/skills) | `~/.gemini/config/skills/` | `Use the design-and-verify skill` | `Use the implement skill` |

Already using Ratify with Codex? Run `./scripts/link-skills claude antigravity` to add the other two. The original `./scripts/link-codex` still works.

The installer needs Python 3 and symbolic links. It links each skill directory, including its references, to the same checkout. It keeps matching links and checks all requested paths for conflicts before linking. Keep the checkout in place. Updates there apply to every linked agent.

Start a fresh session in your project. Check that both skills appear in Codex's `/skills`, Claude Code's `/` menu, or Antigravity's skill picker. If your Antigravity version skips links, register the absolute path of Ratify's `skills` folder in its skill settings.

## Try it on a feature

> Use the `design-and-verify` skill to design meeting room bookings. The server might save a booking and lose the reply. What should happen when the user tries again?

The agent helps you distinguish a retry from a new request for the same room and time. It records the policy, gets an independent review, and prepares inputs and expected results. It stops before implementation.

> Use the `implement` skill to build booking creation and retries. Leave edits and cancellations for later.

The agent implements the user-facing behavior, runs local checks, and addresses findings from an independent review. You get the evidence and a summary of what remains unverified.

[Follow the booking example from the first question through a passing test suite that still hides a design flaw.](examples/booking.md)

## Choose a skill

| Skill | What it does | Where it stops |
| --- | --- | --- |
| [`design-and-verify`](skills/design-and-verify/SKILL.md) | [Design](skills/design-and-verify/references/design.md) and [verification planning](skills/design-and-verify/references/setup-verification.md) | The design, first task, verification plan, inputs, and expected results are ready. |
| [`implement`](skills/implement/SKILL.md) | Implementation, [local verification](skills/implement/references/verify.md), [independent review](skills/implement/references/review.md), and [prevention of recurring defects](skills/implement/references/correct.md) | The agent has checked the agreed behavior and reported results and limitations. |

You can ask for design alone or start with verification planning from an approved design. To check existing work without edits, give `implement` a verification-only scope. Minor edits need only relevant checks.

Independent review requires a separate agent with no prior conversation. Some environments require you to request delegation explicitly. If a review cannot run, the agent should say which review it skipped.

Adapt the [project instructions](templates/AGENTS.md) to your project if useful. Keep the design location and local check commands there. The installer leaves project files and agent settings untouched.

## Change the skills

Fix project-specific problems in that project's code and checks. For a change to a shared skill, pick a failure case and a valid comparison case from the [evaluation scenarios](EVALS.md). Run each version in fresh sessions. Check what improved and what extra work the change introduced.

If you use symlinks, test changes in a separate checkout. Apply reviewed changes to the linked copy and start a fresh session.
