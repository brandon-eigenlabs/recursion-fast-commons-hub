# What a run can rule out

[Home](../README.md) · [Evidence and coverage](../COMMONS.md) · [Contribute back](../COMMONS.md#contribute-back)

Submissions created before **2026-12-26T20:00:00Z**. Statuses read through **2026-12-26T20:22:19Z**. Later submissions belong to a later edition.

**158 outside the accepted set.** 102 rejected, 45 failed and 11 cancelled. No row is pending in this cohort. None of these rows has an official score. Start with the verdict. A missing measurement cannot establish that a method is slow.

**A recurring stop.** 37 of 102 rejections start with `secure16: timeout`. This counts run IDs, including repeated attempts. It gives no probability of failure or diagnosis. Look first for completion of the named phase on a matched run before interpreting a timed result.

**A different kind of evidence.** Of 45 failed runs, 43 yielded one named step and a checked exit line. For the remainder the correct reading is “no verdict recorded” for the step. The platform status remains `failed`.

| Evidence | Status | Scope |
|---|---|---|
| [Cancelled runs](../negatives/outcome-cancelled.md) | `unaccepted-lead` | 11 rows |
| [The combined workflow step failed](../negatives/outcome-failed-run.md) | `unaccepted-lead` | 30 rows |
| [Setup stopped before measurement](../negatives/outcome-failed-setup.md) | `unaccepted-lead` | 13 rows |
| [No verified failure step](../negatives/outcome-failed-unknown.md) | `unaccepted-lead` | 2 rows |
| [Build or source checks](../negatives/outcome-rejected-build.md) | `unaccepted-lead` | 35 rows |
| [Final output did not pass](../negatives/outcome-rejected-output.md) | `unaccepted-lead` | 7 rows |
| [A run stopped before scoring](../negatives/outcome-rejected-runtime.md) | `unaccepted-lead` | 60 rows |
| [A Git tree alone cannot predict an exact result](../negatives/tree-equality.md) | `refuted-negative` | counterexample |
| [Look for a faster final result at 50,981 bytes](../leads/budget-gap.md) | `active-lead` | lead-limit |
| [Check that a results table charges the correct size](../leads/size-accounting.md) | `benchmark-ready` | lead-limit |
| [Separate a timing difference from a reproducible gain](../leads/repeatability.md) | `proof-obligation` | lead-limit |

The [outcomes](../data/unaccepted.json) include claims and undecided entries. Join the [credit file](../data/submission-credits.json) on the full UUID. [Limits](../data/negatives.json) describe the scope of each result. Use [test plans](../data/leads.json) to revisit them. Public credit identifies the work, without assigning responsibility for the outcome.
