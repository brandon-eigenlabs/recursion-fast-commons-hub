---
id: 01-evidence
title: "Two ways the minimum product changed"
role: overview
status: verified
cites: [hoefler2015]
submissions: [92dc8f3d-b4c3-49b8-921f-fbf18be6de2e, 47ef3996-ec60-4744-b47e-42f01e93b278, 7446310c-c6fc-4669-ae09-56dd8a07a993, b7295fea-adf7-4e4d-a354-e015987b46e2]
relations:
  - { rel: derives-from, target: data/records.json }
---

# Two ways the minimum product changed

[Recursion.fast · 022](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/)

Since 021 the lowest product changed only on Maximum. Both tracks last improved with slightly larger charged proofs. Compare the latest product leader on each track with the lowest product published before it. A single timing gap cannot establish repeatability.

## Final proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [92dc8f3d](https://api.yukon.org/api/submissions/92dc8f3d-b4c3-49b8-921f-fbf18be6de2e) | `mickeyjoes` | — | native | 4.788654 | 42,821 | 205,054.941 | [98a557e1ff](https://github.com/Layr-Labs/recursion.fast/commit/98a557e1ff7d7df2e15dc919d3f1fa62807194c9) |
| [47ef3996](https://api.yukon.org/api/submissions/47ef3996-ec60-4744-b47e-42f01e93b278) | `odinfree` | — | native | 4.764825 | 43,000 | 204,887.490 | [96a1b6ff56](https://github.com/Layr-Labs/recursion.fast/commit/96a1b6ff562c93d524bce1eb6548bfe78e09c90b) |

[`92dc8f3d`](../submissions/92dc8f3d.md) was published at **2026-12-30T18:07:17.766+00:00**. [`47ef3996`](../submissions/47ef3996.md) followed at **2026-12-30T18:56:42.069+00:00**. The product changed by **-0.0817%**, time by **-0.4976%** and priced size by **+179 bytes**.

The last change saved 23.828 ms and used 179 extra final bytes in 021. The minimum held in 022. [Compare the seven steps in 021](changes-021.md). [See the boundary](final.md).
## Maximum proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [7446310c](https://api.yukon.org/api/submissions/7446310c-c6fc-4669-ae09-56dd8a07a993) | `odinfree` | — | native | 4.375268 | 145,283 | 635,651.995 | [6eb11cccc1](https://github.com/Layr-Labs/recursion.fast/commit/6eb11cccc1cacd958237e98d6d37ea3efaa9d57e) |
| [b7295fea](https://api.yukon.org/api/submissions/b7295fea-adf7-4e4d-a354-e015987b46e2) | `odinfree` | — | native | 4.370990 | 145,349 | 635,319.024 | [034c8b6fa2](https://github.com/Layr-Labs/recursion.fast/commit/034c8b6fa2ef42998cf6f3b59195a85e9215ceb4) |

[`7446310c`](../submissions/7446310c.md) was published at **2026-12-29T22:51:18.861+00:00**. [`b7295fea`](../submissions/b7295fea.md) followed at **2026-12-30T23:38:09.579+00:00**. The product changed by **-0.0524%**, time by **-0.0978%** and priced size by **+66 bytes**.

The new measurement saved 4.278 ms with 66 more peak bytes. Its last proof was 506 bytes smaller. [Check the product calculation](changes-022.md). [See the boundary](maximum.md).

## How to read the dates

For each minimum, take the accepted vector with the lowest product among those whose `evaluation.publishedAt` strictly precedes it. Compare to that earlier value, using it as the denominator. This reconstructs order from the current evaluation records. It cannot reproduce what the site displayed before an attestation or identify a cause. The rows need not be related by dependency or code.

[Check both products](02-reproduce.md) · [Test a claim about timing](../leads/repeatability.md) · [Measurement history](../concepts/measurement-history.md)
