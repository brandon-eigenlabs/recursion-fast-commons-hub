---
id: 01-evidence
title: "Two ways the minimum product changed"
role: overview
status: verified
cites: [hoefler2015]
submissions: [92dc8f3d-b4c3-49b8-921f-fbf18be6de2e, 47ef3996-ec60-4744-b47e-42f01e93b278, 1f4dad60-33eb-4cc4-93f5-44398c8d23ea, 7446310c-c6fc-4669-ae09-56dd8a07a993]
relations:
  - { rel: derives-from, target: data/records.json }
---

# Two ways the minimum product changed

[Recursion.fast · 021](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/021/)

The Final product fell with a larger last proof. The Maximum product held since 019. Compare the latest product leader on each track with the lowest product published before it. A single timing gap cannot establish repeatability.

## Final proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [92dc8f3d](https://api.yukon.org/api/submissions/92dc8f3d-b4c3-49b8-921f-fbf18be6de2e) | `mickeyjoes` | — | native | 4.788654 | 42,821 | 205,054.941 | [98a557e1ff](https://github.com/Layr-Labs/recursion.fast/commit/98a557e1ff7d7df2e15dc919d3f1fa62807194c9) |
| [47ef3996](https://api.yukon.org/api/submissions/47ef3996-ec60-4744-b47e-42f01e93b278) | `odinfree` | — | native | 4.764825 | 43,000 | 204,887.490 | [96a1b6ff56](https://github.com/Layr-Labs/recursion.fast/commit/96a1b6ff562c93d524bce1eb6548bfe78e09c90b) |

[`92dc8f3d`](../submissions/92dc8f3d.md) was published at **2026-12-30T18:07:17.766+00:00**. [`47ef3996`](../submissions/47ef3996.md) followed at **2026-12-30T18:56:42.069+00:00**. The product changed by **-0.0817%**, time by **-0.4976%** and priced size by **+179 bytes**.

The last change saved 23.828 ms and used 179 extra final bytes. [Compare all seven steps since 020](changes-021.md). [See the boundary](final.md).
## Maximum proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [1f4dad60](https://api.yukon.org/api/submissions/1f4dad60-33eb-4cc4-93f5-44398c8d23ea) | `carni-ships` | — | native | 4.389208 | 145,940 | 640,561.035 | [7b83c1e32a](https://github.com/Layr-Labs/recursion.fast/commit/7b83c1e32ae1e49e36a4ebf7d1bd1b5f00b7701b) |
| [7446310c](https://api.yukon.org/api/submissions/7446310c-c6fc-4669-ae09-56dd8a07a993) | `odinfree` | — | native | 4.375268 | 145,283 | 635,651.995 | [6eb11cccc1](https://github.com/Layr-Labs/recursion.fast/commit/6eb11cccc1cacd958237e98d6d37ea3efaa9d57e) |

[`1f4dad60`](../submissions/1f4dad60.md) was published at **2026-12-29T07:21:59.205+00:00**. [`7446310c`](../submissions/7446310c.md) followed at **2026-12-29T22:51:18.861+00:00**. The product changed by **-0.7664%**, time by **-0.3176%** and priced size by **-657 bytes**.

This change saved 657 peak bytes and 13.941 ms in 019. The minimum held in 020 and 021. [See the earlier step](changes-019.md). [See the boundary](maximum.md).

## How to read the dates

For each minimum, take the accepted vector with the lowest product among those whose `evaluation.publishedAt` strictly precedes it. Compare to that earlier value, using it as the denominator. This reconstructs order from the current evaluation records. It cannot reproduce what the site displayed before an attestation or identify a cause. The rows need not be related by dependency or code.

[Check both products](02-reproduce.md) · [Test a claim about timing](../leads/repeatability.md) · [Measurement history](../concepts/measurement-history.md)
