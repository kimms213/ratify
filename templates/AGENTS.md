# Engineering guidelines

- Read the authoritative design and relevant checks before changing important behavior. When available, use `rat-design` for design and verification planning, `rat-implement` for agreed work and local checks, and `rat-review` for read-only code review.
- Give each fact one source of truth and each decision one owner. Justify new state or an exception with an input that breaks the simpler design or with measurements.
- Check results and side effects through the public interface. For regressions, compare behavior before and after the fix. Report what you ran and what remains unverified.
- Keep policy in the specification, safeguards in code and checks, and progress updates in the existing issue or pull request.
