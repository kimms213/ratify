# Prepare verification before coding

Read the authoritative design and implementation plan. Start with high-impact errors and wrong results that could look normal. Reuse existing evidence. Choose the order and tools to fit the product.

## What to keep

- **Verification plan.** For each key guarantee, connect inputs and events to the observation that distinguishes a correct result from a plausible error. Identify the source of expected results, environment limits, and checks to build during implementation. Use an existing acceptance table if it suffices.
- **Verification cases.** Save the key inputs and expected outcomes you can establish now. Choose a form that fits, such as a small table, source samples, user journeys, allowed states, or a measured workload. Cases can live alongside the plan.

## Completion criteria

| Area | Evidence |
| --- | --- |
| 1. Risk | The plan covers the most harmful and least visible errors, including relevant boundaries, failures, and recovery. |
| 2. Method | Each guarantee has the simplest check that can distinguish the outcomes. It is clear which dependencies to control and what requires the real environment. |
| 3. Scenarios | Initial state, inputs, events, expected results, and forbidden side effects are concrete. Cases show both what should change and what must stay the same. |
| 4. Expected results | Key answers knowable in advance have been derived independently of the implementation and reviewed. When multiple outcomes are valid, justified invariants or ranges distinguish them. |
| 5. Fault detection | Each key guarantee has a plausible violation and an observation that would reveal it. The plan names faults to reproduce after implementation. |
| 6. Reproduction and inspection | A fresh session can tell how to exercise the real user path and what evidence will let a person inspect cause and effect. |
| 7. Handoff | Inputs and acceptance criteria for the first task are ready to use. Later cases, tools to build during implementation, and open uncertainties are clearly separated. |

## Independent review

Choose the review scope by risk. Send two requests in order to the same fresh agent with no prior conversation.

1. **Derive answers.** Provide only the design and inputs. Extract inputs if a table also contains expected results. Ask for expected outcomes, supporting rules, and ambiguities. Keep the answer key and implementation hidden. Wait for the reply before comparing answers.
2. **Challenge coverage.** Now reveal the plan and answer key. Ask for inputs and outcomes that violate a guarantee while passing every check, and why the checks would miss them. Look for redundant checks and conditions tied to implementation details.

Resolve disagreements using the design and independent evidence. Reopen only the affected decision if the design contradicts itself. Ask the user only when agreements conflict or a new rule is needed. Update and recheck the affected design, answers, and checks together. If independent review cannot run, mark it as skipped and leave preparation incomplete.

## Stop before implementation

Do only the work needed to secure these cases. Defer product logic, general-purpose tooling, exercise of the real path, and fault injection until implementation.

Once all seven conditions and the independent review are complete, briefly report where to find the design, implementation plan, verification plan, and cases. Summarize changes from review, the first task, and remaining risks. Stop here. Only claim verification of behavior actually exercised.
