# Improve Ratify from real work

Start with a real incident, such as a bug that passed review, a policy decision made twice, or a needless approval round. Bring the original request and a link to the work or a short excerpt. The evaluator can recover the rest from the project. Keep private material in its original workspace.

> Use this guide to investigate the attached work. Find the first decision that went wrong, show what the agent could have known then, and recommend the smallest effective change. Assess it only as far as the evidence allows.

## Reconstruct the decision

Find the starting revision, the instructions and skills actually loaded, and the evidence available at the time. Trace the first consequential divergence through the diff, check output, or conversation. What did the agent do, what should have happened under the agreement, and what did it cost? Cite the source. Mark missing evidence explicitly.

Before proposing a fix, name an observable sign of success and the nearest real case that already worked. State what must remain unchanged there. Count avoidable user interventions, such as restoring a settled decision, finding a missing check or prompting an authorized transition. Separate them from genuine product choices. Include unnecessary work in the comparison. A new review that catches one defect might also delay every routine edit.

## Fix the cause where it lives

- If the contract was unclear, settle it in the project. If two places can make the same decision, remove the extra authority. If a check missed the defect, improve that check.
- If a skill never loaded, inspect discovery and the project entry point first. If work stalled between skills, identify who owned the transition and what the next agent could actually see. If it loaded, identify which instruction was missing, ambiguous, contradictory, or ineffective. Prefer removing a choice or replacing a rule over adding a reminder.
- Propose a shared change only when the cause can recur across projects. Show why a project fix alone leaves it open. Get user agreement before changing shared methods.

## Check the change

For a project fix, exercise the original failure and the working neighbor through the real path. For a skill change, replay both tasks from their original starting points with the current and proposed skills. Use fresh sessions with the same model, settings, tools, and access. Preserve the original wording and invocation. An explicit skill call cannot test automatic selection.

Expose only the selected skills and the original task materials. Keep the later fix, evaluator notes, and scoring criteria out of reach. Compare the actual edits, results, and interventions against the criteria set earlier. When deciding whether a skill earns its cost, include a run without it.

Keep the change only if it addresses the failure, preserves the working case, and justifies any extra work. If the baseline succeeds too, runs disagree, or the starting state is unavailable, mark the effect **inconclusive**. Check the next comparable live task before generalizing.

## Leave a short record

Use the existing issue, review, or handoff. Record only what helps the next decision.

| Question | Evidence |
| --- | --- |
| What happened? | Task and revision, expected and observed outcome, consequence |
| What let it through? | First wrong decision, source, proposed change and owner |
| What changed in practice? | Before and after for both cases, links to results, added work |
| What follows? | Keep, revise, remove, or defer. Name any open question for the next live task. |
