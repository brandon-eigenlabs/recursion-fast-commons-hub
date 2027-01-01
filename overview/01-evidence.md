---
id: 01-evidence
title: "How the two current product records were set"
role: overview
status: verified
cites: [hoefler2015]
submissions: [9d0fb5b2-957e-4c1f-a705-dc10f4389e66, c730c637-a4d0-4938-acdf-b8ae69f235f9, f02a6e1f-506a-45a4-86cc-d055a28fdd6f, 435efd5f-305a-412b-b242-e5dfe6dc1f99]
relations:
  - { rel: derives-from, target: data/records.json }
---

# How the two current product records were set

[Recursion.fast · 026](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/026/)

The Final record used more charged bytes and took less time. On Maximum, both fell. Compare each track with the previous product minimum at publication time. Compare the latest product leader on each track with the lowest product published before it. A single timing gap cannot establish repeatability.

## Final proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [9d0fb5b2](https://api.yukon.org/api/submissions/9d0fb5b2-957e-4c1f-a705-dc10f4389e66) | `Phoenix0075` | — | native | 4.631067 | 42,827 | 198,334.693 | [bd858bdf3d](https://github.com/Layr-Labs/recursion.fast/commit/bd858bdf3d097c4f03e6377e129cfa936efc8030) |
| [c730c637](https://api.yukon.org/api/submissions/c730c637-a4d0-4938-acdf-b8ae69f235f9) | `odinfree` | — | native | 4.549029 | 43,487 | 197,823.631 | [2bccb2c5e6](https://github.com/Layr-Labs/recursion.fast/commit/2bccb2c5e616690801ed647161b7e866d0cbe052) |

[`9d0fb5b2`](../submissions/9d0fb5b2.md) was published at **2026-12-31T15:42:07.412+00:00**. [`c730c637`](../submissions/c730c637.md) followed at **2026-12-31T21:43:20.501+00:00**. The product changed by **-0.2577%**, time by **-1.7715%** and priced size by **+660 bytes**.

At 660 more last-proof bytes the new result took 82.038 ms less. [What fits below 43,487?](changes-026.md) [See the boundary](final.md).
## Maximum proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [f02a6e1f](https://api.yukon.org/api/submissions/f02a6e1f-506a-45a4-86cc-d055a28fdd6f) | `carni-ships` | — | native | 4.152549 | 145,361 | 603,618.606 | [8267ffbf7d](https://github.com/Layr-Labs/recursion.fast/commit/8267ffbf7d64fecc2e74b9a8588516aed306878f) |
| [435efd5f](https://api.yukon.org/api/submissions/435efd5f-305a-412b-b242-e5dfe6dc1f99) | `odinfree` | — | native | 4.124519 | 145,350 | 599,498.850 | [45ab8639ec](https://github.com/Layr-Labs/recursion.fast/commit/45ab8639ecc308c5577657b3d9674d9be87914eb) |

[`f02a6e1f`](../submissions/f02a6e1f.md) was published at **2026-12-31T19:30:05.813+00:00**. [`435efd5f`](../submissions/435efd5f.md) followed at **2026-12-31T20:05:38.311+00:00**. The product changed by **-0.6825%**, time by **-0.6750%** and priced size by **-11 bytes**.

The new result used 11 fewer peak bytes and took 28.029 ms less. [What fits one byte below this peak?](changes-026.md) [See the boundary](maximum.md).

## How to read the dates

For each minimum, take the accepted vector with the lowest product among those whose `evaluation.publishedAt` strictly precedes it. Compare to that earlier value, using it as the denominator. This reconstructs order from the current evaluation records. It cannot reproduce what the site displayed before an attestation or identify a cause. The rows need not be related by dependency or code.

[Check both products](02-reproduce.md) · [Test a claim about timing](../leads/repeatability.md) · [Measurement history](../concepts/measurement-history.md)
