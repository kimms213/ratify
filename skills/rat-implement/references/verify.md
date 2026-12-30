# Check the behavior and correct the cause

## Compare what users get with independent expectations

Reuse project cases and commands. Before coding, derive missing expectations from agreements or independent evidence. Change them only for an agreed policy change or a demonstrated error. Record why.

When conditions interact, combine representative inputs and boundaries with prior states and event orders. Include relevant races, interruptions, retries, and corrections. Try all combinations when cheap. Otherwise prioritize costly or hard-to-detect failures.

Exercise the public interface. Check results and side effects against invariants, including before and after recovery. Compare what must change or stay fixed across runs. Two paths can agree on the same wrong answer. Reopen stored state when durability matters. Name substitutes for external systems and their limits.

Keep exploratory sweeps and outputs outside the repo. Retain only cases that add distinct coverage. Extend existing checks first. Reduce each failure cause to a minimal example or a fast property check.

## Show the check can fail

For core logic, show the independent comparison catches a realistic defect. A check that failed for the original defect and passes after the fix qualifies.

Otherwise reproduce a known defect or inject a plausible fault in a disposable copy. Leave live data and the working tree untouched. Confirm failure for the intended difference and success on the correct version. Setup failures don't count.

Show the command, input, and expected and actual effects. Mark unexercised behavior as unverified.

## When something slips through

Compare the failure with its nearest valid case. Find the cause, why checks missed it, and where else it applies. Act on first occurrences that expose structural flaws or costly, hard-to-detect risks.

Remove the invalid path or restrict it through types or access boundaries. Reserve lint rules for recurring risks that justify upkeep and allow precise detection. Recheck legitimate use and remove obsolete safeguards.

Improve the project within its agreements. Bring a concrete failure and evidence of improvement to the user before changing shared methods.
