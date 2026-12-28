# Engineering principles

> Start with the decision a user needs to make. Build the simplest system they can rely on, even during failure and recovery. Make sure you can tell when it breaks that promise.

## 1. Whoever adds complexity must justify it

Judge simplicity by how much you must keep in mind to understand, change, verify, and recover one behavior. Shorter code can make the system harder to reason about if it adds state to synchronize or steps that must run in a particular order.

Before adding state, a branch, a dependency, or an abstraction, show an input that breaks the simpler design, a measured bottleneck, or a larger cost the change removes. Keep the simpler design when the benefit is unclear.

Look for simplifications in the code, the architecture, and the requirements themselves. Reopen settled decisions only when new evidence appears. Unexpected implementation complexity counts as evidence. Raise it before costs accumulate. Explain which requirement caused it, what keeping the original design would cost, and how a simpler option would affect the user's goal and guarantees. Recommend a path. Change agreed requirements or guarantees only with the user's consent.

## 2. Make decisions within the bounds of agreement

Distinguish facts, inferences, and assumptions. Investigate facts you can check through research or experiment. Decide independently when the agreed goals, rules, and examples imply an answer or clearly favor one interpretation.

Ask the user when agreed rules conflict with no basis for choosing between them, or when a case requires a genuinely new rule. Show the smallest example where the choice changes the outcome and recommend an option. Apply existing rules to unfamiliar inputs whenever they suffice.

## 3. Give each fact and decision one owner

Keep one authoritative source for each fact and a clear owner for each rule and behavior. Derive state from existing facts where possible. If you store a derived value separately, explain why, how long it remains valid, and how it stays consistent with its source.

Treat duplication as a reason to inspect the design. Is the work necessary twice? Does a responsibility sit in the wrong place? Is there a shared concept you missed? Reuse results and decisions while they remain valid. Keep policy decisions in one place. Give each component only the information and authority it needs.

Whether you keep similar code or introduce an abstraction, explain how the choice simplifies the system as a whole. Code that looks alike may mean different things and change for different reasons. Keep independent verification calculations separate from product decisions.

## 4. Fix the cause and simplify what remains

Compare the new case with its closest existing neighbor. Identify the difference that warrants a different result. If the model rests on a faulty assumption or assigns responsibility to the wrong component, fix that and remove the superseded implementation and workarounds.

Define the scope of the problem. Within that scope, the agent can make changes of any size if it preserves the agreed behavior and guarantees and can verify them. Show evidence for what changed and what stayed the same.

When a distinct commitment really does apply to a particular group or period, record the reason and limits of the exception. Check both the new case and a similar case whose behavior must stay unchanged.

## 5. Design for failure and recovery

Consider interruptions, retries, partial failures, concurrent changes, and corrections to past inputs. Reuse normal processing rules during recovery where possible. Protect valid results on reruns. When reproducibility is part of the agreement, retain enough information to recover the inputs and choices that produced the result.

If an internal invariant breaks, stop affected work immediately and withhold its results. Continue independent work only when the impact is demonstrably isolated. Stop the whole operation if you cannot establish what remains trustworthy. Protect interdependent results together.

Handle foreseeable external failures at the boundary responsible for them. Keep failures visible. Never manufacture success with an unsupported fallback. Avoid duplicate defenses and unnecessary recovery paths.

## 6. Design for independent verification

The ability to verify behavior is part of design quality. Scale the effort to the harm a mistake could cause and how hard it would be to detect. For important behavior, establish expected results, invariants, and a verification method before implementation. Observe the results and side effects users actually get. State the limits of that evidence.

For core logic, especially where wrong results look plausible, require both kinds of evidence even when they cost extra. Compare actual results with answers derived independently of the implementation. Then reproduce a past defect or introduce a plausible fault in isolation and confirm that the check catches the specific wrong result.

Search widely for counterexamples. Consider cases even if they are rare or have never occurred. Assess reachability, the guarantee at stake, and the impact of failure. Avoid defensive code for states the structure makes unreachable.

For cases with the same cause, keep a minimal reproduction and a general invariant. Apply the same standards of simplicity and maintainability to tests as to product code. Let internal structure change while the promised behavior holds.

## 7. Improve the project and the way you work

Investigate what made a mistake easy or allowed it through. Weigh the likely harm and chance of recurrence. Remove the invalid path or make correct use the natural choice. Enforce mechanically decidable rules with types and executable checks. Document the reasoning and the boundaries that require judgment.

Within the agreed scope, the agent can improve project code, checks, tools, and instructions independently. Propose lessons for other projects with a concrete failure and evidence of improvement. Change shared principles, methods, or skills only with the user's agreement.

Hold the development environment to the same standards as the product. Remove ineffective rules and procedures. Leave the next agent able to do the right thing without remembering the conversation.
