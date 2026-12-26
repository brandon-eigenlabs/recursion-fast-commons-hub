---
id: measurement-history
title: "When an old run has a new score"
role: concept
status: verified
cites: [hoefler2015]
submissions: [7045977d-7b83-489a-a9e3-3d69990c8de2, 2639c02e-abde-4dbf-acc3-8745d3c661d2]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/budget-frontier.md }
---

# When an old run has a new score

[Recursion.fast · 007](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/)

A researcher can ask two different questions. **What does Yukon display?** Use every accepted vector. **Which measurements came from the current source without a later scoring adjustment?** Restrict to native rows, then recompute dominance from scratch.

| Track | Native accepted | Attested accepted | Full boundary | Native boundary | Newly visible when recomputed |
|---|---:|---:|---:|---:|---:|
| Final | 190 | 380 | 25 | 22 | 0 |
| Maximum | 199 | 225 | 34 | 26 | 4 |

## Why removing points from an existing chart gives a wrong answer

Set a maximum-track budget of **140,000 bytes**.

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [7045977d](https://api.yukon.org/api/submissions/7045977d-7b83-489a-a9e3-3d69990c8de2) | `ArthurOstapenko` | — | attested | 9.857596 | 134,413 | 1,324,988.987 | [a320c5084b](https://github.com/Layr-Labs/recursion.fast/commit/a320c5084b96ff1e28c82becb204f5b864070415) |
| [2639c02e](https://api.yukon.org/api/submissions/2639c02e-abde-4dbf-acc3-8745d3c661d2) | `carni-ships` | — | native | 16.192875 | 120,864 | 1,957,135.680 | [0c3c81d868](https://github.com/Layr-Labs/recursion.fast/commit/0c3c81d868140fbc0a1e53c7fa23f97ffd3e2de1) |

The fastest eligible published row is [`7045977d`](../submissions/7045977d.md). The fastest eligible native row is [`2639c02e`](../submissions/2639c02e.md). The latter is dominated in the full set. Hiding the attested dots on the old boundary would silently discard it. [Try the native filter](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=140000&origin=native).

## What changed

These counts cover accepted results. The origin field names how Yukon produced an evaluation. A rejected evaluation can also be `native` and has no official vector.

- **605 attested accepted rows.** Validity points to [8dc3fb349c](https://github.com/Layr-Labs/recursion.fast/commit/8dc3fb349c19efcf1b7d4fa622efbac6a48ebde6). The published score points to [58c98d9ae4](https://github.com/Layr-Labs/recursion.fast/commit/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13). The [organizer’s change note](https://github.com/Layr-Labs/recursion.fast/blob/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13/AGENTS.md#L193) describes a transition in which some older sizes and products are adjusted. Treat the vector as the displayed result under the active scoring version. It cannot establish a fresh run under all the new rules. No original size or adjustment is inferred.
- **389 native accepted rows.** Both evidence channels point to the current source. Where available, the detailed metrics let us check the priced byte count directly. 21 native final-track rows lack a peak. Leave it missing. A blank field is neither zero nor permission to substitute the last proof.
- **Every accepted row.** The three coordinates come from `judgment.scores` and match `evaluation.scores.values`. The [record file](../data/records.json) preserves the validity and score sources separately, plus their own times and evaluator IDs. The raw `evaluationSourceRef` alone does not identify the source that priced the run.

Timing is one official vector per submission. A difference is enough to order those vectors. Assess a repeatable speedup with [matched repeats](../leads/repeatability.md) and [reporting guidance](../papers/hoefler2015.md).
