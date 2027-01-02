---
id: tree-equality
title: "A Git tree alone cannot predict an exact result"
role: negative-result
status: refuted-negative
cites: [hoefler2015]
submissions: [00f22fb7-e65d-4e3f-aabd-9be370c5341e, 72341a2c-73d6-48de-9170-4152932e010b, 63235367-3425-4d70-903f-5d844d1fe203, 03a4c955-9d9e-4dc2-a6d1-3f88b6f9c457, 1f095844-5dff-40d6-86ad-ecb465fa0958, 78257ca8-4cbc-4e66-a1f1-917f0bbee2ec, 7624574e-550d-46a6-937a-d02ec91a1e36, e2a865ba-eb8f-4f57-a530-bf8c730b6e78, 6bcae4b0-217e-47fa-b84d-43cce8473632, 39e2b517-0b71-45fb-bd45-cf3b7e9b57dc, 5beb64e8-617c-465a-a0e4-aaf599695980, 0187e50b-85f0-47ff-84d8-65fec1698901, c0703a30-9b1e-4dca-b27c-f4b1d2287fb1, 666b1dab-d158-44e2-887f-2c0fb9476d30, 3f0a02f5-49fe-4ac5-9e10-81db4778bb05, 4b896b40-8853-42d8-b45e-1bcbd2909649]
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: motivates, target: leads/repeatability.md }
---

# A Git tree alone cannot predict an exact result

[Recursion.fast · 032](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/)

**Claim ruled out.** Two accepted rows with the same evaluated Git tree and track must have identical published vectors.

The [source join](../overview/02-reproduce.md) groups accepted commits by their full root tree. Seven trees occur more than once. The commits in each pair are distinct. Each comparison holds the track and evaluation origin fixed.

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

## Final · the smallest proof in 006

`9b93c39c327a3b2b4b0a9d6c10101fd6097f1a06`

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [7624574e](https://api.yukon.org/api/submissions/7624574e-550d-46a6-937a-d02ec91a1e36) | `eylonyogev` | — | native | 30.320446 | 39,510 | 1,197,960.831 | [a43c1c2849](https://github.com/Layr-Labs/recursion.fast/commit/a43c1c2849f2bc282f9c791db663a116b0bc647e) |
| [e2a865ba](https://api.yukon.org/api/submissions/e2a865ba-eb8f-4f57-a530-bf8c730b6e78) | `carni-ships` | — | native | 30.067712 | 39,297 | 1,181,570.862 | [3e26b93a7f](https://github.com/Layr-Labs/recursion.fast/commit/3e26b93a7fa4318564753361d9c38f54466cc43c) |

carni-ships’ [`e2a865ba`](../submissions/e2a865ba.md) records **213 fewer bytes** and about **252.73 ms less** than eylonyogev’s [`7624574e`](../submissions/7624574e.md). Discarding the later measurement on the basis of its tree would hide the [first feasible Final choice in 006](../overview/changes-006.md). Neither submission reports a peak.

## Maximum · one byte separates two peaks

`8e2113a5f83dadcb3f0a8622ad3a551ef7bef0ba`

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [6bcae4b0](https://api.yukon.org/api/submissions/6bcae4b0-217e-47fa-b84d-43cce8473632) | `GumbiiDigital` | — | native | 4.468324 | 145,716 | 651,106.331 | [0460d969d5](https://github.com/Layr-Labs/recursion.fast/commit/0460d969d54ef7e4e1566b03c2bbece1864dc757) |
| [39e2b517](https://api.yukon.org/api/submissions/39e2b517-0b71-45fb-bd45-cf3b7e9b57dc) | `carni-ships` | — | native | 4.512795 | 145,715 | 657,581.906 | [c2374a0876](https://github.com/Layr-Labs/recursion.fast/commit/c2374a08765f2a31ff065afbaae9e514f37ade3d) |

carni-ships’ [`39e2b517`](../submissions/39e2b517.md) uses one byte less at the peak and records **44.47 ms more** than GumbiiDigital’s [`6bcae4b0`](../submissions/6bcae4b0.md). Within the 006 comparison, at 145,715 bytes carni-ships’ [`c0703a30`](../submissions/c0703a30.md) beats 39e2b517. The faster 6bcae4b0 is one byte too large. At 145,716 it takes the lead.

## Maximum · the smaller last proof has the larger peak

`c580c9ccc4661e315180a4843288c7b826a7b8f5`

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [5beb64e8](https://api.yukon.org/api/submissions/5beb64e8-617c-465a-a0e4-aaf599695980) | `GumbiiDigital` | — | native | 4.532285 | 145,310 | 658,586.378 | [c45e638a16](https://github.com/Layr-Labs/recursion.fast/commit/c45e638a16220347c8fe20333e6789c7ef549dbd) |
| [0187e50b](https://api.yukon.org/api/submissions/0187e50b-85f0-47ff-84d8-65fec1698901) | `carni-ships` | — | native | 4.527556 | 145,335 | 658,012.326 | [5a0cce52a7](https://github.com/Layr-Labs/recursion.fast/commit/5a0cce52a7a2d3ca270511fd4b4dc4d3ebc0c8ce) |

GumbiiDigital’s [`5beb64e8`](../submissions/5beb64e8.md) ends at 145,246 bytes. carni-ships’ [`0187e50b`](../submissions/0187e50b.md) ends at 144,775. Their peak sizes reverse that order. At 145,334 bytes the first one fits and the second misses by one byte. At 145,335 both fit and the second records about **4.73 ms less**. Counting the smaller last proof would lead to the wrong choice between these two. [The 011 result 0fd6e264](../submissions/0fd6e264.md) is faster than either at both limits. [Check the two limits](../overview/changes-006.md).

In all three pairs added in 006 the later entry names the earlier one in a pending declaration. None of these proposals is a confirmed dependency. Distinct commits and a matching tree alone cannot establish independent reproduction.

## Maximum · equal sizes and different times in 024

`63337465630de2dae8f0f627382f121abd4a9261`

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [666b1dab](https://api.yukon.org/api/submissions/666b1dab-d158-44e2-887f-2c0fb9476d30) | `carni-ships` | — | native | 4.075465 | 324,408 | 1,322,113.483 | [140aef7ba4](https://github.com/Layr-Labs/recursion.fast/commit/140aef7ba4971c9a0d093bf5bf464bd482e00ded) |
| [3f0a02f5](https://api.yukon.org/api/submissions/3f0a02f5-49fe-4ac5-9e10-81db4778bb05) | `carni-ships` | — | native | 4.058038 | 324,408 | 1,316,460.088 | [e1bef14c91](https://github.com/Layr-Labs/recursion.fast/commit/e1bef14c91a37553cb19d41ede2ccf02bd57e770) |

carni-ships submitted two distinct commits with this same root tree. Both native runs used 324,408 bytes at the peak and at the end. The recorded time fell by **17.427 ms** from [`666b1dab`](../submissions/666b1dab.md) to [`3f0a02f5`](../submissions/3f0a02f5.md). Both declared odinfree’s [`4b896b40`](../submissions/4b896b40.md). Both declarations are pending and neither establishes a verified dependency.

The difference is larger than the [7.419 ms change on Final](../overview/changes-024.md). Two runs on Maximum cannot estimate variation on Final. Use the published numbers to choose a result at a given limit. A repeatable speed claim needs comparable repeats.

## Boundary of the finding

Tree equality says nothing by itself about who originated the work or why a measurement changed. It does not establish that two evaluations used identical inputs. The [contract](https://github.com/Layr-Labs/recursion.fast/blob/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13/AGENTS.md#7-the-score) discusses matching outputs within the run protocol. These comparisons span separate submissions.

For any stronger repeatability claim, match the input stream, runner, build, evaluation rules and timing protocol as well. [Plan a repeat](../leads/repeatability.md) · [All limits](README.md)
