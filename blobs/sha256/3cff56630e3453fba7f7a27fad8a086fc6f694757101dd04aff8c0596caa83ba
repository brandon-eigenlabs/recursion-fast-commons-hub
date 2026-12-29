---
id: two-size-fields
title: "Why the last proof and the peak tell different stories"
role: overview
status: verified
cites: []
submissions: [db6fc781-2bf8-471d-9d2e-3e1fb3477af6, 6fc613b7-6130-478f-ba7f-f0b8cb9a7af2, 29274b08-5d57-42e3-a1ce-cc5705c826a2, 1f4dad60-33eb-4cc4-93f5-44398c8d23ea]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: motivates, target: leads/size-accounting.md }
---

# Why the last proof and the peak tell different stories

[Recursion.fast · 017](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/)

A final-track result can have a small last proof and a much larger earlier one. Charge the size for the **submitted track**. Reserve any other calculation for sensitivity analysis. See the [scoring rule](https://github.com/Layr-Labs/recursion.fast/blob/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13/AGENTS.md#7-the-score).

## A reversal on paper

Compare two accepted final-track rows from `carni-ships`. Both report 281,976 peak bytes. The slower row has the lower product.

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [db6fc781](https://api.yukon.org/api/submissions/db6fc781-2bf8-471d-9d2e-3e1fb3477af6) | `carni-ships` | — | native | 5.152621 | 50,982 | 262,690.920 | [69dc231dfc](https://github.com/Layr-Labs/recursion.fast/commit/69dc231dfc96823155a8e151cbea6e83747f5e33) |
| [6fc613b7](https://api.yukon.org/api/submissions/6fc613b7-6130-478f-ba7f-f0b8cb9a7af2) | `carni-ships` | — | native | 4.464159 | 281,976 | 1,258,785.638 | [b89c5ffa9e](https://github.com/Layr-Labs/recursion.fast/commit/b89c5ffa9e87c940a52c57af010fe65256a9887c) |

- [`db6fc781`](../submissions/db6fc781.md) has a final size of 50,982 bytes. Substituting its recorded peak gives 5.152620923006907 × 281,976 ≈ **1,452,915.44** s·B.
- [`6fc613b7`](../submissions/6fc613b7.md) ends at the peak. Its product stays at **1,258,785.64** s·B.

That substitution reverses the order. It establishes only the effect of changing one number in a formula. Neither hypothetical score enters the maximum track. An actual maximum-track result needs its own submission and all intermediate proofs to pass.

## A maximum-track check

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [29274b08](https://api.yukon.org/api/submissions/29274b08-5d57-42e3-a1ce-cc5705c826a2) | `carni-ships` | — | native | 4.501801 | 324,408 | 1,460,420.150 | [7db15e2181](https://github.com/Layr-Labs/recursion.fast/commit/7db15e21816e4999aff1048471cc55f5fb01abea) |
| [1f4dad60](https://api.yukon.org/api/submissions/1f4dad60-33eb-4cc4-93f5-44398c8d23ea) | `carni-ships` | — | native | 4.389208 | 145,940 | 640,561.035 | [7b83c1e32a](https://github.com/Layr-Labs/recursion.fast/commit/7b83c1e32ae1e49e36a4ebf7d1bd1b5f00b7701b) |

[`29274b08`](../submissions/29274b08.md) ended at **306,968** bytes. Yukon charges **324,408**. Reading only the last proof would understate the size by 17,440 bytes. For comparison, [`1f4dad60`](../submissions/1f4dad60.md) has the lowest published maximum-track product in this edition.

[Reproduce with the record file](../overview/02-reproduce.md) · [Test a fixed budget](../concepts/budget-frontier.md)
