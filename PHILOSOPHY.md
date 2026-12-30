# Engineering principles

> Start with the decision a user needs to make. Build the simplest system they can rely on, even during failure and recovery. Make sure you can tell when it breaks that promise.

## 1. Whoever adds complexity must justify it

Judge simplicity by what someone must understand, change, verify and recover to support one behavior. Shorter code can hide extra state or a required order of operations.

Before adding state, a branch, dependency or abstraction, show a counterexample to the simpler design, a measured bottleneck or a larger cost avoided. Check what existing code and libraries already guarantee. When the benefit is unclear, keep the simpler design.

Unexpected complexity is evidence. Raise it before costs accumulate. Identify the requirement causing it, compare the alternatives against the same guarantees and recommend a path. Reopen settled decisions only with new evidence. Get the user's agreement to change a guarantee.

## 2. Make decisions within the bounds of agreement

Separate facts, inferences and assumptions. Investigate facts you can check. Decide independently when the user's goal and existing agreements settle the choice. When rules conflict without a basis to choose, or a genuinely new rule is needed, show the smallest case where outcomes differ and recommend an option.

Own progress within the request. Carry agreed decisions through planning, verification, review and handoff without asking the user to remember them or prompt routine transitions. Respect the requested stopping point and existing permissions. A recommendation, draft or passing test grants no permission to publish or merge.

## 3. Give each fact and decision one owner

Keep each rule in one authoritative place. Derive state from existing facts. If you store a derived value, explain why, how long it remains valid and how it stays consistent. Treat issue excerpts as references to the agreement. Reconcile them when the agreement changes.

Give each component only the information and authority it needs. If two paths decide the same thing, look for a shared owner. Similar code can express rules that change independently. Keep independent verification calculations separate from product decisions.

## 4. Fix the cause and simplify what remains

Compare the failing case with its closest valid neighbor. Identify the difference that warrants a different result. Correct the faulty assumption or misplaced responsibility, then remove superseded paths and workarounds.

Within scope, change as much as needed to preserve the agreement. Verify what changed and what stayed fixed. When a distinct commitment really applies only to a group or period, record its reason and limits.

## 5. Design for failure and recovery

Consider interruptions, retries, partial failures, concurrent changes and corrections to past inputs. Reuse normal processing rules during recovery. Protect valid results on reruns. For reproducibility, retain enough information to recover the inputs and decisions the user relies on.

If an internal invariant breaks, withhold affected results and stop that work. Protect interdependent results together. Continue only demonstrably isolated work. Stop the whole operation if you cannot establish what remains trustworthy.

Handle foreseeable external failures at their owning boundary. Keep failures visible. Avoid duplicate defenses and unsupported fallbacks that manufacture success.

## 6. Design for independent verification

Before implementing important behavior, derive invariants and expected results from the user's goal. Identify the responsible decision and the observation that could refute it. Trace the whole user path, including side effects and recovery. A component check establishes only the part it exercises.

For core logic, require two kinds of evidence even when they cost extra. Compare actual results with expectations derived independently of the implementation. Then reproduce a real defect or introduce a plausible fault in isolation and confirm that the check catches the specific error. The result under test cannot choose its own expected answer.

Search broadly for counterexamples, including rare combinations. Weigh reachability, impact and detection difficulty. Retain the smallest example or property that distinguishes each cause. Keep tests maintainable as implementation details change.

## 7. Improve the project and the way you work

Assume the next contributor sees only the files they open, copies the nearest example and takes the shortest path that compiles. Make that path preserve the whole agreement. Remove invalid choices, use types or access boundaries, and enforce mechanically decidable rules with executable checks. Document what needs judgment.

When a defect escapes or the user has to restore a settled decision, find the first missed decision. Fix it where the next agent will encounter it. Leave the project usable without the conversation. Remove procedures that add work without changing outcomes.

Improve project code, checks, tools and guidance within the agreed scope. Propose shared changes with a concrete failure and evidence of improvement. Change shared methods only with the user's agreement.
