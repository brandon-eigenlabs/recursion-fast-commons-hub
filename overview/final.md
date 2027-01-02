---
id: final
title: "Final proof size · 14 tradeoffs"
role: overview
status: verified
cites: [kung1975]
submissions: [7995d2ad-b85f-4a55-a914-72e584ed9616, 1ceea434-a6c1-4bf9-8f46-a734b6178649, 3ee65a79-3c41-4eed-b016-feac803936a1]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/budget-frontier.md }
---

# Final proof size · 14 tradeoffs

[Recursion.fast · 032](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/)

Submissions created before **2027-01-02T13:30:00Z**. Statuses read through **2027-01-02T14:16:50Z**. Later submissions belong to a later edition.

For `final-proof-size`, use the **final proof**. The product, prover time and size all go down for a strict improvement in all three objectives. A point can improve just one and remain useful.

| Question | Case | Seconds | Bytes | Product s·B |
|---|---|---:|---:|---:|
| Lowest product | [`7995d2ad`](../submissions/7995d2ad.md) | 4.508646 | 43,236 | 194,935.821 |
| Fastest | [`1ceea434`](../submissions/1ceea434.md) | 3.670969 | 324,408 | 1,190,891.774 |
| Smallest | [`3ee65a79`](../submissions/3ee65a79.md) | 29.444841 | 35,391 | 1,042,082.375 |

For a tie on size the summary chooses the faster time. For a tie on time it chooses the smaller size. Equal products favor faster time and then smaller size. The full boundary retains all exact ties.

## Full boundary

Of 760 accepted rows, **14** are nondominated. 0 of these use attested scores. Read down from the fastest until the size fits your budget. The first match gives a fastest result. The reader can recompute this list using [native results alone](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/?track=final&origin=native), which yields 14 boundary rows.

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [1ceea434](https://api.yukon.org/api/submissions/1ceea434-a6c1-4bf9-8f46-a734b6178649) | `odinfree` | — | native | 3.670969 | 324,408 | 1,190,891.774 | [dcd7702a3b](https://github.com/Layr-Labs/recursion.fast/commit/dcd7702a3b7560fd163f69025093e35c93779e33) |
| [4439b6b2](https://api.yukon.org/api/submissions/4439b6b2-b2f6-4c1f-bcb9-6f25ea021b33) | `skb93` | — | native | 3.917816 | 292,680 | 1,146,666.495 | [1f59c5b1dc](https://github.com/Layr-Labs/recursion.fast/commit/1f59c5b1dc44cf6b5b56230b25794259f85ac119) |
| [6fc613b7](https://api.yukon.org/api/submissions/6fc613b7-6130-478f-ba7f-f0b8cb9a7af2) | `carni-ships` | — | native | 4.464159 | 281,976 | 1,258,785.638 | [b89c5ffa9e](https://github.com/Layr-Labs/recursion.fast/commit/b89c5ffa9e87c940a52c57af010fe65256a9887c) |
| [d0ad4746](https://api.yukon.org/api/submissions/d0ad4746-341c-49b8-b699-9e1db9ca60bf) | `carni-ships` | — | native | 4.496162 | 43,577 | 195,929.259 | [32814e5e1a](https://github.com/Layr-Labs/recursion.fast/commit/32814e5e1afdfe7ceaa350caac7ad9f33b158408) |
| [7995d2ad](https://api.yukon.org/api/submissions/7995d2ad-b85f-4a55-a914-72e584ed9616) | `Phoenix0075` | — | native | 4.508646 | 43,236 | 194,935.821 | [40b3aa6baf](https://github.com/Layr-Labs/recursion.fast/commit/40b3aa6baf032db89220f3106886a2682371f807) |
| [9176c45a](https://api.yukon.org/api/submissions/9176c45a-59bc-41c1-b106-a61b3faef20a) | `odinfree` | — | native | 4.535680 | 43,213 | 196,000.346 | [ff2422fda2](https://github.com/Layr-Labs/recursion.fast/commit/ff2422fda2d7764ddf025c8583c7120ef8734b7d) |
| [a3eb1764](https://api.yukon.org/api/submissions/a3eb1764-8c4b-456f-9968-0ddf5b081db7) | `odinfree` | — | native | 4.561851 | 42,843 | 195,443.378 | [7bc4f55522](https://github.com/Layr-Labs/recursion.fast/commit/7bc4f5552287064a1d7f7c68dd87231bba88a7a1) |
| [9d0fb5b2](https://api.yukon.org/api/submissions/9d0fb5b2-957e-4c1f-a705-dc10f4389e66) | `Phoenix0075` | — | native | 4.631067 | 42,827 | 198,334.693 | [bd858bdf3d](https://github.com/Layr-Labs/recursion.fast/commit/bd858bdf3d097c4f03e6377e129cfa936efc8030) |
| [92dc8f3d](https://api.yukon.org/api/submissions/92dc8f3d-b4c3-49b8-921f-fbf18be6de2e) | `mickeyjoes` | — | native | 4.788654 | 42,821 | 205,054.941 | [98a557e1ff](https://github.com/Layr-Labs/recursion.fast/commit/98a557e1ff7d7df2e15dc919d3f1fa62807194c9) |
| [9983b8eb](https://api.yukon.org/api/submissions/9983b8eb-e6d5-43d5-9b5f-79a9ff667d13) | `odinfree` | — | native | 5.118494 | 41,335 | 211,572.944 | [93c7f6c4e9](https://github.com/Layr-Labs/recursion.fast/commit/93c7f6c4e9c46dec3bc2ad2c4fb8a0c0099530ac) |
| [16120b17](https://api.yukon.org/api/submissions/16120b17-65c5-4d6c-9985-be11f4b4a33f) | `odinfree` | — | native | 5.161982 | 41,254 | 212,952.421 | [ba28850db4](https://github.com/Layr-Labs/recursion.fast/commit/ba28850db40070f38face2fd1d7d749b7b615d92) |
| [f91858f4](https://api.yukon.org/api/submissions/f91858f4-565c-4c1e-b071-9d0458318959) | `skb93` | — | native | 5.781724 | 39,782 | 230,008.542 | [847c760900](https://github.com/Layr-Labs/recursion.fast/commit/847c760900e9e54290b9b463de4a05a27e67ed97) |
| [5bbc7f99](https://api.yukon.org/api/submissions/5bbc7f99-26c7-4aab-94e9-befb71aee45d) | `odinfree` | — | native | 28.202581 | 35,746 | 1,008,129.475 | [e373c8078d](https://github.com/Layr-Labs/recursion.fast/commit/e373c8078dcc116e121dcc0620c0c1e01294bd80) |
| [3ee65a79](https://api.yukon.org/api/submissions/3ee65a79-3c41-4eed-b016-feac803936a1) | `odinfree` | — | native | 29.444841 | 35,391 | 1,042,082.375 | [007d7292c8](https://github.com/Layr-Labs/recursion.fast/commit/007d7292c82a94d338b9e3eb7409f4658ee6cce9) |

Displayed times and products here are rounded. Use the [full values](../data/records.json) to compare close rows. [How the calculation works](../concepts/budget-frontier.md) · [Which measurements to use](../concepts/measurement-history.md) · [Live results in JSON](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions).
