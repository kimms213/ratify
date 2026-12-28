# Correct a defect and prevent recurrence

**Find the cause.** Compare a minimal failing case with a similar valid one. Ask why the structure and checks allowed the problem. When useful, search related code, checks, Git history, and issues for the same cause. Weigh how easily the next change could repeat it, even if it has only happened once.

**Fix it.** For an isolated mistake, correct it and verify the fix. For a structural problem, remove unnecessary paths and correct ownership, types, or access boundaries now. Stop adding safeguards when that is enough.

**Address remaining risk.** Extend verification cases for wrong answers existing checks miss. Add a dedicated lint rule only when a likely recurring violation is precisely detectable and the benefit justifies maintenance. Point to the violation and explain the fix. Leave matters of judgment to independent review.

**Check both sides.** Confirm that misuse is blocked or fails for the intended reason and that a similar legitimate case still works. Connect new checks to the existing local checks. Remove superseded code, checks, and instructions.

Improve the project autonomously within the agreed guarantees. Change shared methods or skills only after presenting a real case and evidence of improvement and getting the user's agreement.
