---
id: 01-evidence
title: "How the two current product records were set"
role: overview
status: verified
cites: [hoefler2015]
submissions: [c730c637-a4d0-4938-acdf-b8ae69f235f9, a3eb1764-8c4b-456f-9968-0ddf5b081db7, 435efd5f-305a-412b-b242-e5dfe6dc1f99, 62c0af6a-7199-4846-ba27-62d916575b54]
relations:
  - { rel: derives-from, target: data/records.json }
---

# How the two current product records were set

[Recursion.fast · 027](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/027/)

On Final the new minimum used fewer charged bytes and took longer. On Maximum the new minimum used more peak bytes and took less time. Each prior minimum still gives the fastest fit at some limits. Compare the latest product leader on each track with the lowest product published before it. A single timing gap cannot establish repeatability.

## Final proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [c730c637](https://api.yukon.org/api/submissions/c730c637-a4d0-4938-acdf-b8ae69f235f9) | `odinfree` | — | native | 4.549029 | 43,487 | 197,823.631 | [2bccb2c5e6](https://github.com/Layr-Labs/recursion.fast/commit/2bccb2c5e616690801ed647161b7e866d0cbe052) |
| [a3eb1764](https://api.yukon.org/api/submissions/a3eb1764-8c4b-456f-9968-0ddf5b081db7) | `odinfree` | — | native | 4.561851 | 42,843 | 195,443.378 | [7bc4f55522](https://github.com/Layr-Labs/recursion.fast/commit/7bc4f5552287064a1d7f7c68dd87231bba88a7a1) |

[`c730c637`](../submissions/c730c637.md) was published at **2026-12-31T21:43:20.501+00:00**. [`a3eb1764`](../submissions/a3eb1764.md) followed at **2027-01-01T06:47:54.655+00:00**. The product changed by **-1.2032%**, time by **+0.2819%** and priced size by **-644 bytes**.

The new minimum used 644 fewer charged bytes and took 12.822 ms longer. Both peaks were 292,680 bytes. [When is the old record faster?](changes-027.md) [See the boundary](final.md).
## Maximum proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [435efd5f](https://api.yukon.org/api/submissions/435efd5f-305a-412b-b242-e5dfe6dc1f99) | `odinfree` | — | native | 4.124519 | 145,350 | 599,498.850 | [45ab8639ec](https://github.com/Layr-Labs/recursion.fast/commit/45ab8639ecc308c5577657b3d9674d9be87914eb) |
| [62c0af6a](https://api.yukon.org/api/submissions/62c0af6a-7199-4846-ba27-62d916575b54) | `odinfree` | — | native | 4.122869 | 145,381 | 599,386.877 | [5ff67d1703](https://github.com/Layr-Labs/recursion.fast/commit/5ff67d1703a455e16b7f1c892debb24707d6156d) |

[`435efd5f`](../submissions/435efd5f.md) was published at **2026-12-31T20:05:38.311+00:00**. [`62c0af6a`](../submissions/62c0af6a.md) followed at **2027-01-01T07:00:44.484+00:00**. The product changed by **-0.0187%**, time by **-0.0400%** and priced size by **+31 bytes**.

The new minimum used 31 more peak bytes and took 1.650 ms less. Its last proof used 145,000 bytes. [Check the peak before comparing times](changes-027.md). [See the boundary](maximum.md).

## How to read the dates

For each minimum, take the accepted vector with the lowest product among those whose `evaluation.publishedAt` strictly precedes it. Compare to that earlier value, using it as the denominator. This reconstructs order from the current evaluation records. It cannot reproduce what the site displayed before an attestation or identify a cause. The rows need not be related by dependency or code.

[Check both products](02-reproduce.md) · [Test a claim about timing](../leads/repeatability.md) · [Measurement history](../concepts/measurement-history.md)
