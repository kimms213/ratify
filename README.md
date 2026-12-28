# Ratify: Engineering skills for coding agents

Ratify pairs [seven engineering principles](PHILOSOPHY.md) with two Codex skills. Agree on what a correct result looks like before writing code. Then check that a plausible bug actually fails the test. Even when every test passes, have an independent reviewer look for decisions the code makes twice.

## Try it on a feature

> `$design-and-verify` Let's design meeting room bookings. The server might save a booking and lose the reply. What should happen when the user tries again?

The agent helps you distinguish a retry from a new request for the same room and time. It records the policy, gets an independent review, and prepares inputs and expected results. It stops before implementation.

> `$implement` Build booking creation and retries. Leave edits and cancellations for later.

The agent implements the user-facing behavior, runs local checks, and addresses findings from an independent review. You get the evidence and a summary of what remains unverified.

[Follow the booking example from the first question through a passing test suite that still hides a design flaw.](examples/booking.md)

## Install

Clone Ratify outside your project. From the Ratify directory, run this once.

```sh
./scripts/link-codex
```

The script needs Python 3 and symbolic link support. It links both skills into `~/.agents/skills/`, keeps matching links, and stops if another file or link occupies either path. Keep the clone in place and start a new Codex session in your project.

See the [Codex skills guide](https://developers.openai.com/codex/skills) for other installation options. In your project, point agents to the design and local checks. Adapt the [AGENTS.md template](templates/AGENTS.md) to your existing instructions if useful.

## Choose a skill

| Skill | What it does | Where it stops |
| --- | --- | --- |
| [`$design-and-verify`](skills/design-and-verify/SKILL.md) | [Design](skills/design-and-verify/references/design.md) and [verification planning](skills/design-and-verify/references/setup-verification.md) | The design, first task, verification plan, inputs, and expected results are ready. |
| [`$implement`](skills/implement/SKILL.md) | Implementation, [local verification](skills/implement/references/verify.md), [independent review](skills/implement/references/review.md), and [prevention of recurring defects](skills/implement/references/correct.md) | The agent has checked the agreed behavior and reported results and limitations. |

You can ask for design alone or start with verification planning from an approved design. To check existing work without edits, give `$implement` a verification-only scope. Minor edits need only relevant checks.

Independent review requires a separate agent with no prior conversation. Some environments require you to request delegation explicitly. If a review cannot run, the agent should say which review it skipped.

## Change the skills

Fix project-specific problems in that project's code and checks. For a change to a shared skill, pick a failure case and a valid comparison case from the [evaluation scenarios](EVALS.md). Run each version in fresh sessions. Check what improved and what extra work the change introduced.

If you use symlinks, test changes in a separate checkout. Apply reviewed changes to the linked copy and start a fresh session.
