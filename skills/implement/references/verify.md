# Verify locally

Find the design, acceptance criteria, prepared plan and cases, and prior results. Focus effort on costly or hard-to-detect errors.

- Reuse established expectations. Fill gaps from independent evidence before implementing the affected behavior. Never derive the answer key from product decisions or output. Change it only for an agreed policy change or a demonstrated error, and record the reason.
- Prefer a small decision table or a hand calculation when sufficient. If independent computation is necessary, calculate only the decision in question. Add a check when it catches a missed error or reduces the cost of verification or diagnosis.
- Exercise the public interface with existing tools. Substitute only external dependencies and only as needed. Observe user-visible results and check for forbidden side effects. Confirm guarantees through relevant failures and recovery. When persistence matters, close and reopen the store.
- For core logic, require both independent comparison and evidence of fault detection. Reproduce a past defect or introduce a plausible fault in an isolated copy. Confirm failure for the intended wrong result and success on the correct implementation. Setup and build errors do not count. Mark checks you could not run as unverified.
- Search broadly for counterexamples and establish which contract violations are reachable. Keep a minimal case per cause. Checks should survive internal refactoring that preserves behavior.

Report commands, inputs, differences between expected and actual results, faults caught, and residual risks. When possible, extract tables, diffs, or traces directly from runs. Distinguish simulated evidence from observations in production.
