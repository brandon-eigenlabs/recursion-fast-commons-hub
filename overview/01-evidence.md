---
id: 01-evidence
title: "Two ways the minimum product changed"
role: overview
status: verified
cites: [hoefler2015]
submissions: [a3a7cd62-0012-4eb6-bbc4-c734fa316d56, 5b23cf65-da71-49e6-8628-d0c25afba9a2, 1f4dad60-33eb-4cc4-93f5-44398c8d23ea, 7446310c-c6fc-4669-ae09-56dd8a07a993]
relations:
  - { rel: derives-from, target: data/records.json }
---

# Two ways the minimum product changed

[Recursion.fast · 020](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/020/)

The Final product fell with a larger last proof. The Maximum product held since 019. Compare the latest product leader on each track with the lowest product published before it. A single timing gap cannot establish repeatability.

## Final proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [a3a7cd62](https://api.yukon.org/api/submissions/a3a7cd62-0012-4eb6-bbc4-c734fa316d56) | `carni-ships` | — | native | 5.019098 | 43,250 | 217,075.995 | [927da4483b](https://github.com/Layr-Labs/recursion.fast/commit/927da4483b29a3c4232f6352e9158c42ca6255ed) |
| [5b23cf65](https://api.yukon.org/api/submissions/5b23cf65-da71-49e6-8628-d0c25afba9a2) | `odinfree` | — | native | 4.967101 | 43,273 | 214,941.382 | [c5cb3b370a](https://github.com/Layr-Labs/recursion.fast/commit/c5cb3b370af0b101c247a6be0e85b39e2dce8985) |

[`a3a7cd62`](../submissions/a3a7cd62.md) was published at **2026-12-29T19:28:21.58+00:00**. [`5b23cf65`](../submissions/5b23cf65.md) followed at **2026-12-30T06:05:42.862+00:00**. The product changed by **-0.9833%**, time by **-1.0360%** and priced size by **+23 bytes**.

The new minimum saved 51.997 ms and used 23 extra final bytes. [Compare the two limits](changes-020.md). [See the boundary](final.md).
## Maximum proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [1f4dad60](https://api.yukon.org/api/submissions/1f4dad60-33eb-4cc4-93f5-44398c8d23ea) | `carni-ships` | — | native | 4.389208 | 145,940 | 640,561.035 | [7b83c1e32a](https://github.com/Layr-Labs/recursion.fast/commit/7b83c1e32ae1e49e36a4ebf7d1bd1b5f00b7701b) |
| [7446310c](https://api.yukon.org/api/submissions/7446310c-c6fc-4669-ae09-56dd8a07a993) | `odinfree` | — | native | 4.375268 | 145,283 | 635,651.995 | [6eb11cccc1](https://github.com/Layr-Labs/recursion.fast/commit/6eb11cccc1cacd958237e98d6d37ea3efaa9d57e) |

[`1f4dad60`](../submissions/1f4dad60.md) was published at **2026-12-29T07:21:59.205+00:00**. [`7446310c`](../submissions/7446310c.md) followed at **2026-12-29T22:51:18.861+00:00**. The product changed by **-0.7664%**, time by **-0.3176%** and priced size by **-657 bytes**.

This transition saved 657 peak bytes and 13.941 ms in 019. The minimum held in 020. [See the earlier step](changes-019.md). [See the boundary](maximum.md).

## How to read the dates

For each minimum, take the accepted vector with the lowest product among those whose `evaluation.publishedAt` strictly precedes it. Compare to that earlier value, using it as the denominator. This reconstructs order from the current evaluation records. It cannot reproduce what the site displayed before an attestation or identify a cause. The rows need not be related by dependency or code.

[Check both products](02-reproduce.md) · [Test a claim about timing](../leads/repeatability.md) · [Measurement history](../concepts/measurement-history.md)
