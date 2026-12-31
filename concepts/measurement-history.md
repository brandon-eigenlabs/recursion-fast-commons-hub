---
id: measurement-history
title: "When an old run has a new score"
role: concept
status: verified
cites: [hoefler2015]
submissions: [7045977d-7b83-489a-a9e3-3d69990c8de2, 0c67e9c2-0f60-4b74-b684-066f110558c9]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/budget-frontier.md }
---

# When an old run has a new score

[Recursion.fast · 025](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/)

A researcher can ask two different questions. **What does Yukon display?** Use every accepted vector. **Which measurements came from the current source without a later scoring adjustment?** Restrict to native rows, then recompute dominance from scratch.

| Track | Native accepted | Attested accepted | Full boundary | Native boundary | Newly visible when recomputed |
|---|---:|---:|---:|---:|---:|
| Final | 359 | 380 | 13 | 13 | 0 |
| Maximum | 341 | 225 | 34 | 28 | 0 |

## Why the filter changes the answer

Set a maximum-track budget of **140,000 bytes**.

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [7045977d](https://api.yukon.org/api/submissions/7045977d-7b83-489a-a9e3-3d69990c8de2) | `ArthurOstapenko` | — | attested | 9.857596 | 134,413 | 1,324,988.987 | [a320c5084b](https://github.com/Layr-Labs/recursion.fast/commit/a320c5084b96ff1e28c82becb204f5b864070415) |
| [0c67e9c2](https://api.yukon.org/api/submissions/0c67e9c2-0f60-4b74-b684-066f110558c9) | `odinfree` | — | native | 13.031522 | 110,696 | 1,442,537.358 | [40f7d3890a](https://github.com/Layr-Labs/recursion.fast/commit/40f7d3890ad0d4c9de9c5da568f2ea519f491466) |

The fastest eligible published row is [`7045977d`](../submissions/7045977d.md). The fastest eligible native row is [`0c67e9c2`](../submissions/0c67e9c2.md). Both are now on the full boundary. At 110,696 through 131,500 bytes the native run leads even with both origins included. At 131,501 an attested result takes over on the combined chart. The native run still leads its own filter up to 143,381. In [020](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-020/concepts/measurement-history.md) the fastest native fit at 140,000 was dominated in the full set. Recompute each filtered boundary from accepted rows, even when hiding dots happens to give the same answer. [Try the native filter](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=140000&origin=native).

## What changed

These counts cover accepted results. The origin field names how Yukon produced an evaluation. A rejected evaluation can also be `native` and has no official vector.

- **605 attested accepted rows.** Validity points to [8dc3fb349c](https://github.com/Layr-Labs/recursion.fast/commit/8dc3fb349c19efcf1b7d4fa622efbac6a48ebde6). The published score points to [58c98d9ae4](https://github.com/Layr-Labs/recursion.fast/commit/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13). The [organizer’s change note](https://github.com/Layr-Labs/recursion.fast/blob/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13/AGENTS.md#L193) describes a transition in which some older sizes and products are adjusted. Treat the vector as the displayed result under the active scoring version. It cannot establish a fresh run under all the new rules. No original size or adjustment is inferred.
- **700 native accepted rows.** Both evidence channels point to the current source. Where available, the detailed metrics let us check the priced byte count directly. 60 native final-track rows lack a peak. Leave it missing. A blank field is neither zero nor permission to substitute the last proof.
- **Every accepted row.** The three coordinates come from `judgment.scores` and match `evaluation.scores.values`. The [record file](../data/records.json) preserves the validity and score sources separately, plus their own times and evaluator IDs. The raw `evaluationSourceRef` alone does not identify the source that priced the run.

Timing is one official vector per submission. A difference is enough to order those vectors. Assess a repeatable speedup with [matched repeats](../leads/repeatability.md) and [reporting guidance](../papers/hoefler2015.md).
