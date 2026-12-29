---
id: 01-evidence
title: "Two ways the minimum product changed"
role: overview
status: verified
cites: [hoefler2015]
submissions: [50f13ef4-4d8a-4834-b981-7be2d0532228, 867d7a44-e0a2-44da-92c8-58b16c1b4fe5, d2f037d0-54dd-4183-b63f-42f07550562c, 1f4dad60-33eb-4cc4-93f5-44398c8d23ea]
relations:
  - { rel: derives-from, target: data/records.json }
---

# Two ways the minimum product changed

[Recursion.fast · 016](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/016/)

Both new minima exchanged a few more bytes for less measured time. Compare the latest product leader on each track with the lowest product published before it. A single timing gap cannot establish repeatability.

## Final proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [50f13ef4](https://api.yukon.org/api/submissions/50f13ef4-4d8a-4834-b981-7be2d0532228) | `kz99` | — | native | 5.324117 | 43,049 | 229,197.908 | [94d61f1780](https://github.com/Layr-Labs/recursion.fast/commit/94d61f1780af8830074481f4bcbaa13e3ef3ef7a) |
| [867d7a44](https://api.yukon.org/api/submissions/867d7a44-e0a2-44da-92c8-58b16c1b4fe5) | `Phoenix0075` | — | native | 5.297516 | 43,200 | 228,852.692 | [0d913ad8e4](https://github.com/Layr-Labs/recursion.fast/commit/0d913ad8e493101a53ca0b6d176ee32a2e3f21d2) |

[`50f13ef4`](../submissions/50f13ef4.md) was published at **2026-12-29T03:59:26.156+00:00**. [`867d7a44`](../submissions/867d7a44.md) followed at **2026-12-29T07:52:34.984+00:00**. The product changed by **-0.1506%**, time by **-0.4996%** and priced size by **+151 bytes**.

Both points remain on the boundary. The newer result saved about 26.601 ms but needed another 151 bytes. Use the earlier one at 43,199 bytes. [See the boundary](final.md).
## Maximum proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [d2f037d0](https://api.yukon.org/api/submissions/d2f037d0-54dd-4183-b63f-42f07550562c) | `odinfree` | — | native | 4.406626 | 145,896 | 642,909.128 | [8e1456dcb3](https://github.com/Layr-Labs/recursion.fast/commit/8e1456dcb35debb07aa9040ce2d466d0c7a1e7d9) |
| [1f4dad60](https://api.yukon.org/api/submissions/1f4dad60-33eb-4cc4-93f5-44398c8d23ea) | `carni-ships` | — | native | 4.389208 | 145,940 | 640,561.035 | [7b83c1e32a](https://github.com/Layr-Labs/recursion.fast/commit/7b83c1e32ae1e49e36a4ebf7d1bd1b5f00b7701b) |

[`d2f037d0`](../submissions/d2f037d0.md) was published at **2026-12-29T05:45:52.82+00:00**. [`1f4dad60`](../submissions/1f4dad60.md) followed at **2026-12-29T07:21:59.205+00:00**. The product changed by **-0.3652%**, time by **-0.3953%** and priced size by **+44 bytes**.

Both points remain on the boundary. The newer result saved about 17.418 ms for 44 more bytes. Its declaration names the earlier result. The proposed link was pending. [See the boundary](maximum.md).

## How to read the dates

For each minimum, take the accepted vector with the lowest product among those whose `evaluation.publishedAt` strictly precedes it. Compare to that earlier value, using it as the denominator. This reconstructs order from the current evaluation records. It cannot reproduce what the site displayed before an attestation or identify a cause. The rows need not be related by dependency or code.

[Check both products](02-reproduce.md) · [Test a claim about timing](../leads/repeatability.md) · [Measurement history](../concepts/measurement-history.md)
