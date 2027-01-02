---
id: 01-evidence
title: "How the two current product records were set"
role: overview
status: verified
cites: [hoefler2015]
submissions: [a3eb1764-8c4b-456f-9968-0ddf5b081db7, 7995d2ad-b85f-4a55-a914-72e584ed9616, 4ea98fa6-b7c8-4580-8a89-c683fd551b62, 0fbf8a2e-a472-42e0-bf73-ba8c8c438293]
relations:
  - { rel: derives-from, target: data/records.json }
---

# How the two current product records were set

[Recursion.fast · 031](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/)

Both new product records took less time. On Final the new record used 393 more bytes. On Maximum it used four fewer. Compare the latest product leader on each track with the lowest product published before it. A single timing gap cannot establish repeatability.

## Final proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [a3eb1764](https://api.yukon.org/api/submissions/a3eb1764-8c4b-456f-9968-0ddf5b081db7) | `odinfree` | — | native | 4.561851 | 42,843 | 195,443.378 | [7bc4f55522](https://github.com/Layr-Labs/recursion.fast/commit/7bc4f5552287064a1d7f7c68dd87231bba88a7a1) |
| [7995d2ad](https://api.yukon.org/api/submissions/7995d2ad-b85f-4a55-a914-72e584ed9616) | `Phoenix0075` | — | native | 4.508646 | 43,236 | 194,935.821 | [40b3aa6baf](https://github.com/Layr-Labs/recursion.fast/commit/40b3aa6baf032db89220f3106886a2682371f807) |

[`a3eb1764`](../submissions/a3eb1764.md) was published at **2027-01-01T06:47:54.655+00:00**. [`7995d2ad`](../submissions/7995d2ad.md) followed at **2027-01-02T04:07:20.538+00:00**. The product changed by **-0.2597%**, time by **-1.1663%** and priced size by **+393 bytes**.

The new record took 53.205 ms less but needed 393 more final bytes. The older result remains fastest from [42,843 through 43,212 bytes](changes-031.md) with both origins included. [See the boundary](final.md).
## Maximum proof size

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [4ea98fa6](https://api.yukon.org/api/submissions/4ea98fa6-b7c8-4580-8a89-c683fd551b62) | `odinfree` | — | native | 4.172965 | 132,255 | 551,895.425 | [7c148d7de2](https://github.com/Layr-Labs/recursion.fast/commit/7c148d7de215c0827e0771d575742d91d95039e0) |
| [0fbf8a2e](https://api.yukon.org/api/submissions/0fbf8a2e-a472-42e0-bf73-ba8c8c438293) | `odinfree` | — | native | 4.124180 | 132,251 | 545,426.993 | [2ea56ed9a7](https://github.com/Layr-Labs/recursion.fast/commit/2ea56ed9a72116835aa3760c7265bc28a232e873) |

[`4ea98fa6`](../submissions/4ea98fa6.md) was published at **2027-01-01T21:12:21.673+00:00**. [`0fbf8a2e`](../submissions/0fbf8a2e.md) followed at **2027-01-02T04:06:46.109+00:00**. The product changed by **-1.1720%**, time by **-1.1691%** and priced size by **-4 bytes**.

The new record used four fewer peak bytes and took 48.784 ms less. Its last proof was 576 bytes larger. Use [the peak at 132,251](changes-031.md) to test eligibility. [See the boundary](maximum.md).

## How to read the dates

For each minimum, take the accepted vector with the lowest product among those whose `evaluation.publishedAt` strictly precedes it. Compare to that earlier value, using it as the denominator. This reconstructs order from the current evaluation records. It cannot reproduce what the site displayed before an attestation or identify a cause. The rows need not be related by dependency or code.

[Check both products](02-reproduce.md) · [Test a claim about timing](../leads/repeatability.md) · [Measurement history](../concepts/measurement-history.md)
