---
id: 01-evidence
title: "Two ways the minimum product changed"
role: overview
status: verified
cites: [hoefler2015]
submissions: [47ef3996-ec60-4744-b47e-42f01e93b278, 140b8393-9663-42bc-beef-9fe44f0b676c, 73e4fde3-fd3c-41b0-b3b4-2c24d7920671, 73cb05e6-543b-445d-baaf-ec3834de334c]
relations:
  - { rel: derives-from, target: data/records.json }
---

# Two ways the minimum product changed

[Recursion.fast · 023](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/023/)

Both product minima changed. The last step used a larger last proof on Final and a smaller peak on Maximum. Compare the latest product leader on each track with the lowest product published before it. A single timing gap cannot establish repeatability.

## Final proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [47ef3996](https://api.yukon.org/api/submissions/47ef3996-ec60-4744-b47e-42f01e93b278) | `odinfree` | — | native | 4.764825 | 43,000 | 204,887.490 | [96a1b6ff56](https://github.com/Layr-Labs/recursion.fast/commit/96a1b6ff562c93d524bce1eb6548bfe78e09c90b) |
| [140b8393](https://api.yukon.org/api/submissions/140b8393-9663-42bc-beef-9fe44f0b676c) | `mickeyjoes` | — | native | 4.700911 | 43,147 | 202,830.227 | [9b192477d8](https://github.com/Layr-Labs/recursion.fast/commit/9b192477d8adf6eb3bedf080bdc6813c848429a6) |

[`47ef3996`](../submissions/47ef3996.md) was published at **2026-12-30T18:56:42.069+00:00**. [`140b8393`](../submissions/140b8393.md) followed at **2026-12-31T03:37:30.279+00:00**. The product changed by **-1.0041%**, time by **-1.3414%** and priced size by **+147 bytes**.

The new record saved 63.914 ms and used 147 extra final bytes. Check 53fa9f86 if the limit is below 43,147 and at least 42,997 bytes. [See the limits](changes-023.md). [See the boundary](final.md).
## Maximum proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [73e4fde3](https://api.yukon.org/api/submissions/73e4fde3-fd3c-41b0-b3b4-2c24d7920671) | `carni-ships` | — | native | 4.322113 | 145,356 | 628,245.058 | [b002459d4b](https://github.com/Layr-Labs/recursion.fast/commit/b002459d4bdd146a41f05242c42b177f2585617a) |
| [73cb05e6](https://api.yukon.org/api/submissions/73cb05e6-543b-445d-baaf-ec3834de334c) | `carni-ships` | — | native | 4.304734 | 145,229 | 625,172.250 | [758c8a9b1b](https://github.com/Layr-Labs/recursion.fast/commit/758c8a9b1bfac7972ee1d5840967dde13b085948) |

[`73e4fde3`](../submissions/73e4fde3.md) was published at **2026-12-31T06:13:23.112+00:00**. [`73cb05e6`](../submissions/73cb05e6.md) followed at **2026-12-31T07:38:44.506+00:00**. The product changed by **-0.4891%**, time by **-0.4021%** and priced size by **-127 bytes**.

The last step saved 17.379 ms and 127 peak bytes. The comparison with 022 starts two steps earlier. [See all three steps](changes-023.md). [See the boundary](maximum.md).

## How to read the dates

For each minimum, take the accepted vector with the lowest product among those whose `evaluation.publishedAt` strictly precedes it. Compare to that earlier value, using it as the denominator. This reconstructs order from the current evaluation records. It cannot reproduce what the site displayed before an attestation or identify a cause. The rows need not be related by dependency or code.

[Check both products](02-reproduce.md) · [Test a claim about timing](../leads/repeatability.md) · [Measurement history](../concepts/measurement-history.md)
