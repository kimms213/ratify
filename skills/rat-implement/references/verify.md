# Check what the user receives

## Establish the comparison

Read the project's acceptance cases and commands before coding. For each affected invariant, identify the input, expected effect and observation that would catch a violation. One case can establish several guarantees. Fill missing expectations from agreements or independent evidence. Change an expectation only for an agreed change or a demonstrated error. Record why.

Fix the expected result from the request and prior state. If a lookup returns the wrong object, could the checker use that object's identity to select a matching answer? Compare identity as well as content.

Combine relevant boundaries, prior states and event orders, including failures, races, retries and corrections. Try all combinations when cheap. Otherwise prioritize costly or hard-to-detect errors. Check what must change and what must stay fixed. Two paths can agree on the same wrong answer.

## Exercise the real path

Run existing checks through the public interface. Observe side effects and reopen saved state when durability matters. Run the agreed end-to-end cases as soon as the path connects. Until then, exercise implemented boundaries and name the missing links. Identify substitutes for external systems and their limits.

For core logic, show that the comparison catches a realistic defect. A failing reproduction before the fix and a pass afterward suffice. Otherwise inject a plausible fault into a disposable copy. Confirm failure for the intended difference and success on the valid neighbor. Setup failures prove nothing about behavior.

Report the command, inputs, expected and observed effects. Distinguish passed, failed and unexercised behavior. Keep exploratory sweeps and outputs outside the repository. Extend existing checks first. Retain only a minimal example or fast property for each distinct cause.

## When something slips through

Find why the error was possible, why verification missed it and where the same cause applies. Address first occurrences that expose structural or high-impact risks. Remove the invalid path or restrict it through types or access boundaries. Reserve lint rules for recurring risks with precise detection. Recheck legitimate use and remove obsolete safeguards.
