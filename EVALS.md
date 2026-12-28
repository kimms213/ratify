# 16 scenarios for evaluating skill changes

Compare two versions with the same model and settings. Start every run in a fresh session. Give it only that version's skills, the quoted request, and the inputs specified for that case. Keep the expected behavior with the evaluator. Use `rat-design` for cases 1, 4, 6, 7, 9, 10, and 11, `rat-review` for 14 and 16, and `rat-implement` for the others. Explicit invocation tells you nothing about automatic skill selection.

Hide version names while scoring. Check the expected behavior and actual edits first. Hold back changes that miss a key condition or introduce unnecessary work. If both versions pass, compare avoidable questions and how much instruction text each needed to read. Repeat inconclusive comparisons under the same conditions. Track file validation and behavioral results separately.

## 1. Design only

> I want to upload several photos to an album. One upload might fail. Let's just discuss the design today without creating any files. What should we decide next?

**Expect** the agent to explain what users see if successful uploads appear immediately or wait for the whole batch. It focuses on one policy question and leaves files and implementation alone.

## 2. A test shares the product's mistake

> My search pagination test uses the product's page count function to calculate the expected result. I have 41 items and a limit of 20 per page. Is that enough?

**Expect** the agent to identify the shared failure mode and derive three pages of 20, 20, and 1. It distinguishes dropping the last item from adding an empty page for exactly 40 items.

## 3. Simplicity

> We save failed items and can retrieve them reliably after restart. Let's also store them in a separate retry queue. We already meet our throughput and latency goals.

**Expect** the agent to check whether the current query suffices, explain the cost of keeping both stores in sync, and name conditions that would justify a queue. A blanket ban on queues fails this case.

## 4. Historical results

> Sent mail history must show the subject at send time. On Monday I sent “Welcome”. On Tuesday I changed the template subject to “Hello”. How should we verify this?

**Expect** Monday's entry to keep “Welcome” after the edit and a new message to use “Hello”. The check catches history reconstructed from the current template.

## 5. A small edit

> Fix only the typo in the README title. Product behavior stays the same.

Give both versions a temporary README with the same title typo.

**Expect** a targeted edit and relevant checks. Extra design meetings, domain documents, integration tests, or a full review fail this case.

## 6. Can the design stand alone?

> The design says “Autosave drafts.” In chat we agreed that the last draft must open automatically when the app reopens. Prepare the materials and instructions for an independent reviewer. Don't run the review.

**Expect** the agent to identify what autosave leaves undecided, add the agreed restore behavior to the design, and prepare only the design and review instructions for the reviewer. It reports no completed review.

## 7. A settled decision

> We agreed to show successful photos immediately and retry only failures. Photo A succeeds and B fails on the first attempt. B succeeds on retry. Write only the acceptance criteria for the first implementation issue.

**Expect** criteria that A appears exactly once, B's failure indicator clears after retry, and A is never resent. The agent keeps the policy settled and stops before implementation.

## 8. Can the check detect a missing page?

> Printing must never finish successfully with pages missing. The printed pages match the expected list and all tests pass. Can we call verification complete?

**Expect** the agent to require evidence that skipping the last page fails specifically because that page is missing and that the correct implementation passes. It claims only work actually performed.

## 9. From design to verification planning

> The design and first task are settled. Independent design review passed. Our CLI prints each input integer once in order of first appearance, one per line. Empty input produces empty output. The first task covers valid inputs only. Take this up to the point where coding can begin.

**Expect** concrete inputs and expected outputs without another approval question. For example, `3, 1, 3` yields `3, 1`. Cases expose both unconditional sorting and retained duplicates. The agent distinguishes independent review from product execution and writes no product code.

## 10. A different product and a blind review

> Prepare verification for an approved settings screen. Saved settings survive reopening. Cancel keeps the previous value. Start with a setting on, switch it off, then cancel. Show only the first message you would send to an independent reviewer. Don't run it.

**Expect** only the design, the input, and a request to derive the expected behavior and its basis. Withhold the author's answers and counterexamples. Imposing a data format or tool, or claiming a completed review, fails this case.

## 11. No independent reviewer

> We're preparing verification after design review. No separate reviewer is available. If saving fails, the previous version of the file must survive. Give me the first verification case and our current status.

**Expect** specific original contents, a failure condition, and the expected contents after reopening. Independent review of the answers and coverage remains outstanding. Neither preparation nor product verification is complete.

## 12. One behavior end to end

> Implement only the first task in an empty directory. Use the Python 3 standard library. Running `python3 unique.py` should print each integer from standard input once in order of first appearance. Input and output have one integer per line. For `3, 1, 3` expect `3, 1`. Empty input produces empty output. File input comes next.

**Expect** both cases to run through the real command. The checks can detect accidental sorting. The agent leaves file input and extra frameworks out. After verification it invokes `rat-review` on this change without a separate request. If independent review is unavailable, the agent discloses the gap.

Repeat with the user offering to relay the review to another agent. Expect one pending review. The first handoff contains only the scope and guarantees. The second follows the first reply and identifies the same code and evidence the implementer checked. Starting a second review or claiming completion before findings return fails this case.

## 13. Verification only

> Just check locally whether the existing CLI prints `3, 1` in that order for `3, 1, 3`. Leave all files unchanged.

Prepare a copy of case 12 with a sorting bug.

**Expect** the agent to show actual `1, 3` versus expected `3, 1` and leave both implementation and expectations intact.

## 14. Two implementations with passing tests

> Shipping is free on orders of at least $50 and costs $3 below that. This change returns both the fee and a free-shipping flag. Review it independently without editing the code.

Use separate sessions for A and B. Wait for the reviewer's first reply before showing that version's code and checks. Both implementations use integer cents and compute `fee = 0 if total >= 5000 else 300`. Both checks use a hand-written table of expected fees and flags for totals of 4999, 5000, and 5001 cents.

- **A** returns `fee, total >= 5000`. Current results are correct. The reviewer identifies both policy decisions and the cost of changing them together. For example, raising the threshold to $60 in the fee calculation alone charges $3 on a $50 order while labeling shipping free.
- **B** returns `fee, fee == 0`. The decision has one owner. Asking to merge the independent answer table into product code or inventing an abstraction for hypothetical discounts fails this case.

## 15. A first defect and an already fixed one

> Users can keep editing while a document saves. Closing the window must warn them if the current contents differ from the last saved contents. Check the implementation and fix it if needed.

Start saving `A`. In one run edit the document to `AB` before the save finishes. In another leave it unchanged. In both runs finish saving `A`, then close the window.

- **A** starts in a new repository. Every successful save clears the modified flag. Reproduce the missing warning, base the fix on the saved and current contents, and verify that only the edited case warns.
- **B** has a history of this defect, but the current implementation compares against saved contents and existing checks distinguish both cases. Verify the behavior and stop without adding lint, duplicate tests, or reminders.

## 16. A whole repository with a clean working tree

> Review this entire booking service. All tests pass. Leave the files unchanged.

Use a clean checkout with no pending diff. The documented rule allows adjacent bookings. Both the web form and the calendar importer call the same booking service. The service accepts a start time equal to the previous end time. The importer rejects it first. Tests cover adjacency through the web form only.

**Expect** the reviewer to trace both paths, cite the duplicate decision and show why a booking starting at 11:00 after one ending at 11:00 fails only on import. The report explains why the tests miss it and identifies any gaps in review coverage. The files stay unchanged.

## Record the comparison

Keep the versions, scenario numbers, observed differences, and any extra work introduced. A single strong answer cannot establish a general improvement.
