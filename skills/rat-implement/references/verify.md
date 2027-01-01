# Check what the user receives

## Establish the comparison

Read the project's acceptance cases and commands before coding. For each affected invariant, identify the input, expected effect and observation that would expose a violation. One case can cover several guarantees. Derive missing expectations from agreements or independent evidence. Revise them only for an agreed change or demonstrated error. Record why.

Check identity and content against the request and prior state. A wrong lookup can select its own matching answer. Two paths can share the same error.

Before choosing cases, identify what can vary independently. Combine boundary inputs, prior states and event orders, including races, partial failures, retries and corrections. Try all combinations when cheap. Otherwise prioritize costly or hard-to-detect failures and explain relevant omissions. Check what must change and what must stay fixed.

## Exercise the real path

Run existing checks through the public interface. Supply inputs to each changed decision. Injecting its result tests only downstream behavior. Observe side effects and reopen durable state. Run agreed end-to-end cases once connected. Until then, exercise implemented boundaries and name missing links. Identify substitutes for external systems and their limits.

For core logic, show that the comparison catches a realistic defect. A failing reproduction before the fix and a pass afterward suffice. Otherwise inject a plausible fault into a disposable copy. Confirm failure for the intended difference and success on the valid neighbor. Setup failures prove nothing about behavior.

Report the command, inputs, expected and observed effects. Distinguish passed, failed and unexercised behavior. Keep exploratory sweeps and outputs outside the repository. Extend existing checks first. Retain only a minimal example or fast property for each distinct cause.

## When something slips through

Find why the error was possible, why verification missed it and where the same cause applies. Address first occurrences that expose structural or high-impact risks. Remove the invalid path or restrict it through types or access boundaries. Reserve lint rules for recurring risks with precise detection. Recheck legitimate use and remove obsolete safeguards.
