---
id: tree-equality
title: "A Git tree alone cannot predict an exact result"
role: negative-result
status: refuted-negative
cites: [hoefler2015]
submissions: [00f22fb7-e65d-4e3f-aabd-9be370c5341e, 72341a2c-73d6-48de-9170-4152932e010b, 63235367-3425-4d70-903f-5d844d1fe203, 03a4c955-9d9e-4dc2-a6d1-3f88b6f9c457, 1f095844-5dff-40d6-86ad-ecb465fa0958, 78257ca8-4cbc-4e66-a1f1-917f0bbee2ec]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: motivates, target: leads/repeatability.md }
---

# A Git tree alone cannot predict an exact result

[Recursion.fast · 002](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/002/)

**Claim ruled out.** Two accepted rows with the same evaluated Git tree and track must have identical published vectors.

The [source join](../overview/02-reproduce.md) groups accepted commits by their full root tree. Three trees occur more than once. The commits in each pair are distinct. All three examples compare rows within one track and origin.

## Final · native

`542387f644346f7fd5fff8d74cf03bd09431ecd5`

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [00f22fb7](https://api.yukon.org/api/submissions/00f22fb7-e65d-4e3f-aabd-9be370c5341e) | `kaiwei-0` | — | native | 5.158284 | 57,940 | 298,870.959 | [1de613d97c](https://github.com/Layr-Labs/recursion.fast/commit/1de613d97c1ad49db76e43041db86e3bb5bbab9c) |
| [72341a2c](https://api.yukon.org/api/submissions/72341a2c-73d6-48de-9170-4152932e010b) | `jrdfrln-b` | — | native | 5.223963 | 58,142 | 303,731.657 | [d78db51be2](https://github.com/Layr-Labs/recursion.fast/commit/d78db51be27961f943b85f025d06fafc9dc659df) |

[`72341a2c`](../submissions/72341a2c.md) used 202 more bytes than [`00f22fb7`](../submissions/00f22fb7.md) and recorded 1.27% more time relative to the first row. That suffices to refute the claim. Treat each submission as a separate observation even if the Git trees match.

## Maximum · attested

`d371c36116cd572643fd33d5ea976661fb483437`

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [63235367](https://api.yukon.org/api/submissions/63235367-3425-4d70-903f-5d844d1fe203) | `carni-ships` | — | attested | 5.145274 | 157,829 | 812,073.448 | [e29442e2d6](https://github.com/Layr-Labs/recursion.fast/commit/e29442e2d66d82aed011e14b2a98e91be2ec8a87) |
| [03a4c955](https://api.yukon.org/api/submissions/03a4c955-9d9e-4dc2-a6d1-3f88b6f9c457) | `carni-ships` | — | attested | 5.194002 | 157,829 | 819,764.197 | [2a96186dbc](https://github.com/Layr-Labs/recursion.fast/commit/2a96186dbc87a1fadcb2945e93ecd3ea327dcee1) |

[`63235367`](../submissions/63235367.md) and [`03a4c955`](../submissions/03a4c955.md) agree at 157,829 bytes. Their prover times differ. These are the published attested vectors.

## Final · a second native pair

`f388e928a985e22ee2a64571d535e1279ff85600`

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [1f095844](https://api.yukon.org/api/submissions/1f095844-5dff-40d6-86ad-ecb465fa0958) | `jrdfrln-b` | — | native | 5.788436 | 51,065 | 295,586.483 | [8696c1fb08](https://github.com/Layr-Labs/recursion.fast/commit/8696c1fb08b8f1252df24d6b4038378d03962aaf) |
| [78257ca8](https://api.yukon.org/api/submissions/78257ca8-4cbc-4e66-a1f1-917f0bbee2ec) | `carni-ships` | — | native | 5.475624 | 51,182 | 280,253.365 | [fa0477f5cb](https://github.com/Layr-Labs/recursion.fast/commit/fa0477f5cbc79dfc2e9b8a153edca8644ade4341) |

[`78257ca8`](../submissions/78257ca8.md) is 0.312812 s faster than [`1f095844`](../submissions/1f095844.md) in the published vectors but costs 117 more bytes. Neither row dominates the other. Both are dominated elsewhere on the track.

## Boundary of the finding

Tree equality says nothing by itself about who originated the work or why a measurement changed. It does not establish that two evaluations used identical inputs. The [contract](https://github.com/Layr-Labs/recursion.fast/blob/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13/AGENTS.md#7-the-score) discusses matching outputs within the run protocol. These comparisons span separate submissions.

For any stronger repeatability claim, match the input stream, runner, build, evaluation rules and timing protocol as well. [Plan a repeat](../leads/repeatability.md) · [All limits](README.md)
