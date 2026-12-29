---
id: 01-evidence
title: "Two ways the minimum product changed"
role: overview
status: verified
cites: [hoefler2015]
submissions: [03ec6070-17f6-4347-bba3-3c7ab7247dc4, a3a7cd62-0012-4eb6-bbc4-c734fa316d56, d2f037d0-54dd-4183-b63f-42f07550562c, 1f4dad60-33eb-4cc4-93f5-44398c8d23ea, 4972ed57-a60f-4514-b186-6f0b0e7d7448, d4e6b8d5-4bd9-472f-a4d6-61471b99ebb1]
relations:
  - { rel: derives-from, target: data/records.json }
---

# Two ways the minimum product changed

[Recursion.fast · 018](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/018/)

On Final the latest product leader saved time and bytes. On Maximum the leader needed slightly more space. Only Final changed its product minimum since 017. Compare the latest product leader on each track with the lowest product published before it. A single timing gap cannot establish repeatability.

## Final proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [03ec6070](https://api.yukon.org/api/submissions/03ec6070-17f6-4347-bba3-3c7ab7247dc4) | `eylonyogev` | — | native | 5.091628 | 43,649 | 222,244.485 | [f7b4c25af5](https://github.com/Layr-Labs/recursion.fast/commit/f7b4c25af53ff020de568f6eaa57cb1bec569f91) |
| [a3a7cd62](https://api.yukon.org/api/submissions/a3a7cd62-0012-4eb6-bbc4-c734fa316d56) | `carni-ships` | — | native | 5.019098 | 43,250 | 217,075.995 | [927da4483b](https://github.com/Layr-Labs/recursion.fast/commit/927da4483b29a3c4232f6352e9158c42ca6255ed) |

[`03ec6070`](../submissions/03ec6070.md) was published at **2026-12-29T18:08:41.208+00:00**. [`a3a7cd62`](../submissions/a3a7cd62.md) followed at **2026-12-29T19:28:21.58+00:00**. The product changed by **-2.3256%**, time by **-1.4245%** and priced size by **-399 bytes**.

The last change saved both 399 bytes and about 72.530 ms. The intermediate leader had already displaced d4e6b8d5. [Compare all three steps with 017](changes-018.md). [See the boundary](final.md).
## Maximum proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [d2f037d0](https://api.yukon.org/api/submissions/d2f037d0-54dd-4183-b63f-42f07550562c) | `odinfree` | — | native | 4.406626 | 145,896 | 642,909.128 | [8e1456dcb3](https://github.com/Layr-Labs/recursion.fast/commit/8e1456dcb35debb07aa9040ce2d466d0c7a1e7d9) |
| [1f4dad60](https://api.yukon.org/api/submissions/1f4dad60-33eb-4cc4-93f5-44398c8d23ea) | `carni-ships` | — | native | 4.389208 | 145,940 | 640,561.035 | [7b83c1e32a](https://github.com/Layr-Labs/recursion.fast/commit/7b83c1e32ae1e49e36a4ebf7d1bd1b5f00b7701b) |

[`d2f037d0`](../submissions/d2f037d0.md) was published at **2026-12-29T05:45:52.82+00:00**. [`1f4dad60`](../submissions/1f4dad60.md) followed at **2026-12-29T07:21:59.205+00:00**. The product changed by **-0.3652%**, time by **-0.3953%** and priced size by **+44 bytes**.

This transition first appeared in 016. The leader still holds. The earlier point traded 44 fewer bytes for 17.418 ms more. At the same peak limit as that earlier point [4972ed57](../submissions/4972ed57.md) is now faster. [See the boundary](maximum.md).

## How to read the dates

For each minimum, take the accepted vector with the lowest product among those whose `evaluation.publishedAt` strictly precedes it. Compare to that earlier value, using it as the denominator. This reconstructs order from the current evaluation records. It cannot reproduce what the site displayed before an attestation or identify a cause. The rows need not be related by dependency or code.

[Check both products](02-reproduce.md) · [Test a claim about timing](../leads/repeatability.md) · [Measurement history](../concepts/measurement-history.md)
