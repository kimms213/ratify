# Make one behavior ready to implement

Start small with an inline example. Use existing agreements and cases. As work grows, give the next agent one entry point to the rules, acceptance cases, inputs and supporting research. Keep each decision in one place and scratch work outside the handoff.

## Define the whole path

Trace a request from initial state to the result the user relies on. Identify what may change, what must survive failure or correction and what evidence changes the decision. Separate facts from assumptions. Test external constraints that could overturn the design.

Locate the source of each fact and the owner of each rule. Show how boundaries prevent invalid actions. Justify extra state with a counterexample or measured cost. Leave reversible implementation choices open.

Pin a small end-to-end case with exact inputs or a reproducible recipe, event order, expected public effects and forbidden changes. Derive expectations independently of product code. Cite the agreement or evidence. For variable results specify observable limits. Name what requires a real environment.

Vary interacting conditions, prior states and event orders. Check a plausible wrong result against a nearby valid case. If both could pass, strengthen the observation or vary one input. Keep the smallest cases that distinguish them.

## Review independently

Use a fresh reviewer without the conversation. If assigned to review, answer the current request yourself and stop.

1. Share only the user's goal, authoritative rules and raw inputs. Separate inputs from answers in mixed documents. Ask for invariants, owners, minimum state and outcomes with supporting rules. Ask which combinations break them. Wait for the answer. Stop here for design alone.
2. Compare the answers. Reveal proposed checks and expected results. Ask the same reviewer which wrong implementation could pass and which valid case could fail. Request a distinguishing input and observation. If unavailable, give a fresh reviewer the original materials and first answer verbatim.

Resolve discrepancies and recheck affected decisions and cases. Identify pending review or disagreements. Report an explicit waiver as **not independently reviewed**. Self-review cannot substitute.

## Hand off a usable task

Start with the first behavior that can be observed and checked. Identify the risk, owner, relevant guarantees, cases and exclusions. If only part of the path can run, identify the checks available now and the milestone that connects the full case. Leave later work at goals and dependency order.

When called by the implementer, return the agreed scope and evidence. For a requested issue draft, use only the issue preparation in `rat-implement`. Follow the handoff using only what the recipient receives. Confirm the rules, inputs and expected results are accessible or reproducible there.
