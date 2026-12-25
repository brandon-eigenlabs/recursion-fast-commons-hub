---
id: 00-contract-and-thresholds
title: "Two tracks, one decision about size"
role: overview
status: verified
cites: []
submissions: []
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: related, target: https://github.com/Layr-Labs/recursion.fast/blob/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13/benchmark.json }
  - { rel: related, target: https://github.com/Layr-Labs/recursion.fast/blob/e321d110381647f6257e4f59446863b91f567340/harness/season.toml }
---

# Two tracks, one decision about size

[Recursion.fast · 004](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/004/)

Recursion.fast measures a Lean-certified prover on a stream of 16 steps. Choose the track by what the consumer needs to check. Start with the [official entry instructions](https://github.com/Layr-Labs/recursion.fast/blob/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13/AGENTS.md), [Yukon track definitions](https://github.com/Layr-Labs/recursion.fast/blob/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13/benchmark.json) and [pinned season](https://github.com/Layr-Labs/recursion.fast/blob/e321d110381647f6257e4f59446863b91f567340/harness/season.toml).

## What earns a result

- **Final proof size.** The last proof must pass. Intermediate outputs remain subject to the runner’s limits. Price the bytes of the final proof alone.
- **Maximum proof size.** Every proof must pass. Charge the largest proof in the stream, even if the last one is smaller. Submit each track separately.
- **Both tracks.** Sum the 16 timed prover wall times in seconds. Multiply by the priced bytes to get the headline product in second-bytes. Yukon also retains time and bytes as objectives in their own right. All three are minimized. A valid result can be accepted even if another observation beats it everywhere.

The [official score and verdict rules](https://github.com/Layr-Labs/recursion.fast/blob/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13/AGENTS.md#7-the-score) control. This edition has **no scalar improvement threshold**. Platform acceptance, raw promotion state and the Hub’s calculated Pareto boundary are distinct.

## Reproduce the setting

The season uses 131,072 blocks of 32 bytes per step, for 2,097,152 blocks. Every output has a 1,048,576-byte cap under the season’s sizing rule. A checked proof has a 64 ms verification cap on the median of three judged times. The request limit is 20 s. These are separate constraints. The verifier’s median never replaces prover time in the product.

The production listing specifies Ubuntu 24.04, AMD EPYC 9R14, eight physical cores with one thread per core and 64 GiB RAM. The pinned [Lean version](https://github.com/Layr-Labs/recursion.fast/blob/e321d110381647f6257e4f59446863b91f567340/lean-toolchain) is 4.36.0. A successful local build or smoke test does not award a score. Preserve the original evaluation conditions for a timing comparison.

## Where to start

These come from `baselineMetrics` in the benchmark responses. They are reference values, separate from submitted results. The scalar `baselineScore` is null. The links lead to the live public listings, which can move beyond this edition.

| Track | Entry directory | Baseline seconds | Charged bytes | Product s·B |
|---|---|---:|---:|---:|
| [`final-proof-size`](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions) | `submissions/final` | 8.344010 | 116,752 | 974,179.826 |
| [`max-proof-size`](https://api.yukon.org/api/benchmarks/f2785f73-5e8d-4c08-806c-a8b4e0869a72/submissions) | `submissions/every` | 8.426634 | 247,528 | 2,085,827.761 |

[Final tradeoffs](final.md) · [Maximum tradeoffs](maximum.md) · [Budget examples](../concepts/budget-frontier.md) · [Run stopped early](../negatives/README.md) · [Scoring history](../concepts/measurement-history.md)
