# Check the behavior and correct the cause

## Compare what users get with independent expectations

Use the project's cases and commands. Fill missing expectations from the agreement or other independent evidence before implementing the behavior. Keep a small table, hand calculation, or invariant when it suffices. If computation is necessary, isolate the decision in question. Change expected results only for an agreed policy change or a demonstrated error. Record why.

Exercise the public interface. Check the result and side effects, including what must stay untouched. Observe relevant failures and recovery. Reopen persistent state when durability matters. Identify substitutes for external systems and limits on what they demonstrate.

## Show the check can fail

For core logic, especially when wrong results look plausible, demonstrate both the independent comparison and detection of a realistic defect. A check that caught the original wrong outcome before the fix and passes afterward already qualifies.

Otherwise reproduce a known defect or introduce a plausible fault in a disposable copy of the code under test. Keep the working tree and live data untouched. Confirm the check fails for the intended difference and passes on the correct version. Build and setup failures prove nothing about the behavior.

Show the command, input, and expected and actual effects. Prefer a short diff or trace from the run. Mark anything unexercised as unverified.

## When something slips through

The implementing agent compares the failure with the nearest valid case. Find what allowed the mistake and why it escaped detection. Check related paths for the same cause. Act even on a first occurrence when it exposes a structural flaw or a costly, hard-to-detect risk.

Remove the invalid path or restrict who can make the decision. Use types or access boundaries when they suffice. Keep a minimal regression case per cause. Add a dedicated lint rule only for a recurring risk that can be detected precisely and warrants the upkeep. Check that legitimate use still works and remove obsolete safeguards.

Improve the project within its agreements. Bring a concrete failure and evidence of improvement to the user before changing shared methods.
