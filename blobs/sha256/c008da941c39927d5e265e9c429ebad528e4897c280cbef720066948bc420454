# What a run can rule out

[Home](../README.md) · [Evidence and coverage](../COMMONS.md) · [Contribute back](../COMMONS.md#contribute-back)

Submissions created before **2027-01-02T10:00:00Z**. Statuses read through **2027-01-02T10:18:58Z**. Later submissions belong to a later edition.

**199 outside the accepted set.** 127 rejected, 58 failed and 14 cancelled. No row is pending in this cohort. None of these rows has an official score. Start with the verdict. A missing measurement cannot establish that a method is slow.

**A recurring stop.** 46 of 127 rejections start with `secure16: timeout`. This counts run IDs, including repeated attempts. It gives no probability of failure or diagnosis. Look first for completion of the named phase on a matched run before interpreting a timed result.

**A different kind of evidence.** Of 58 failed submissions, 54 yielded one named step and a checked exit line. For the remainder the correct reading is “no verdict recorded” for the step. The platform status remains `failed`. Check [the public intake messages](outcome-failed-unknown.md) before looking for a job that might have no run reference.

| Evidence | Status | Scope |
|---|---|---|
| [Cancelled runs](../negatives/outcome-cancelled.md) | `unaccepted-lead` | 14 rows |
| [The combined workflow step failed](../negatives/outcome-failed-run.md) | `unaccepted-lead` | 41 rows |
| [Setup stopped before measurement](../negatives/outcome-failed-setup.md) | `unaccepted-lead` | 13 rows |
| [No verified failure step](../negatives/outcome-failed-unknown.md) | `unaccepted-lead` | 4 rows |
| [Build or source checks](../negatives/outcome-rejected-build.md) | `unaccepted-lead` | 43 rows |
| [Final output did not pass](../negatives/outcome-rejected-output.md) | `unaccepted-lead` | 8 rows |
| [A run stopped before scoring](../negatives/outcome-rejected-runtime.md) | `unaccepted-lead` | 76 rows |
| [A Git tree alone cannot predict an exact result](../negatives/tree-equality.md) | `refuted-negative` | counterexample |
| [Compare Maximum results at 132,250 peak bytes](../leads/budget-gap.md) | `active-lead` | lead-limit |
| [Check that a results table charges the correct size](../leads/size-accounting.md) | `benchmark-ready` | lead-limit |
| [Separate a timing difference from a reproducible gain](../leads/repeatability.md) | `proof-obligation` | lead-limit |

The [outcomes](../data/unaccepted.json) include claims and undecided entries. Join the [credit file](../data/submission-credits.json) on the full UUID. [Limits](../data/negatives.json) describe the scope of each result. Use [test plans](../data/leads.json) to revisit them. Public credit identifies the work, without assigning responsibility for the outcome.
