---
id: measurement-history
title: "When an old run has a new score"
role: concept
status: verified
cites: [hoefler2015]
submissions: [01302305-f01f-43d7-ad6b-d45418074e93, 0c67e9c2-0f60-4b74-b684-066f110558c9, 5082f018-e118-47d6-bdd3-8e7d07e53e75, 4ea98fa6-b7c8-4580-8a89-c683fd551b62]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: concepts/budget-frontier.md }
---

# When an old run has a new score

[Recursion.fast · 030](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/)

A researcher can ask two different questions. **What does Yukon display?** Use every accepted vector. **Which measurements came from the current source without a later scoring adjustment?** Restrict to native rows, then recompute dominance from scratch.

| Track | Native accepted | Attested accepted | Full boundary | Native boundary | Newly visible when recomputed |
|---|---:|---:|---:|---:|---:|
| Final | 374 | 380 | 12 | 12 | 0 |
| Maximum | 354 | 225 | 17 | 13 | 0 |

## Why the filter changes the answer

Set a maximum-track budget of **132,156 bytes**.

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [01302305](https://api.yukon.org/api/submissions/01302305-f01f-43d7-ad6b-d45418074e93) | `carni-ships` | — | attested | 10.394217 | 131,901 | 1,371,007.589 | [d72646e094](https://github.com/Layr-Labs/recursion.fast/commit/d72646e0942029612676d1ccae28724b45863f91) |
| [0c67e9c2](https://api.yukon.org/api/submissions/0c67e9c2-0f60-4b74-b684-066f110558c9) | `odinfree` | — | native | 13.031522 | 110,696 | 1,442,537.358 | [40f7d3890a](https://github.com/Layr-Labs/recursion.fast/commit/40f7d3890ad0d4c9de9c5da568f2ea519f491466) |

The fastest eligible published row is [`01302305`](../submissions/01302305.md). The fastest eligible native row is [`0c67e9c2`](../submissions/0c67e9c2.md). At 132,157 bytes, both searches select odinfree’s [`5082f018`](../submissions/5082f018.md) through 132,254 bytes. At 132,255 bytes, both switch to odinfree’s [`4ea98fa6`](../submissions/4ea98fa6.md) through 145,285 bytes. Recheck both views at 140,000 bytes in the [reproduction example](../overview/02-reproduce.md). [Try the native filter](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/?track=maximum&bytes=132156&origin=native).

## What changed

These counts cover accepted results. The origin field names how Yukon produced an evaluation. A rejected evaluation can also be `native` and has no official vector.

- **605 attested accepted rows.** Validity points to [8dc3fb349c](https://github.com/Layr-Labs/recursion.fast/commit/8dc3fb349c19efcf1b7d4fa622efbac6a48ebde6). The published score points to [58c98d9ae4](https://github.com/Layr-Labs/recursion.fast/commit/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13). The [organizer’s change note](https://github.com/Layr-Labs/recursion.fast/blob/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13/AGENTS.md#L193) describes a transition in which some older sizes and products are adjusted. Treat the vector as the displayed result under the active scoring version. It cannot establish a fresh run under all the new rules. No original size or adjustment is inferred.
- **728 native accepted rows.** Both evidence channels point to the current source. Where available, the detailed metrics let us check the priced byte count directly. 60 native final-track rows lack a peak. Leave it missing. A blank field is neither zero nor permission to substitute the last proof.
- **Every accepted row.** The three coordinates come from `judgment.scores` and match `evaluation.scores.values`. The [record file](../data/records.json) preserves the validity and score sources separately, plus their own times and evaluator IDs. The raw `evaluationSourceRef` alone does not identify the source that priced the run.

Timing is one official vector per submission. A difference is enough to order those vectors. Assess a repeatable speedup with [matched repeats](../leads/repeatability.md) and [reporting guidance](../papers/hoefler2015.md).
