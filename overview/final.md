---
id: final
title: "Final proof size · 14 tradeoffs"
role: overview
status: verified
cites: [kung1975]
submissions: [c730c637-a4d0-4938-acdf-b8ae69f235f9, 79c50911-c795-469c-83b2-0f4d2bb0d8bc, 3ee65a79-3c41-4eed-b016-feac803936a1]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/budget-frontier.md }
---

# Final proof size · 14 tradeoffs

[Recursion.fast · 026](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/026/)

Submissions created before **2027-01-01T02:00:00Z**. Statuses read through **2027-01-01T02:22:29Z**. Later submissions belong to a later edition.

For `final-proof-size`, use the **final proof**. The product, prover time and size all go down for a strict improvement in all three objectives. A point can improve just one and remain useful.

| Question | Case | Seconds | Bytes | Product s·B |
|---|---|---:|---:|---:|
| Lowest product | [`c730c637`](../submissions/c730c637.md) | 4.549029 | 43,487 | 197,823.631 |
| Fastest | [`79c50911`](../submissions/79c50911.md) | 3.772330 | 324,408 | 1,223,773.985 |
| Smallest | [`3ee65a79`](../submissions/3ee65a79.md) | 29.444841 | 35,391 | 1,042,082.375 |

For a tie on size the summary chooses the faster time. For a tie on time it chooses the smaller size. Equal products favor faster time and then smaller size. The full boundary retains all exact ties.

## Full boundary

Of 744 accepted rows, **14** are nondominated. 0 of these use attested scores. Read down from the fastest until the size fits your budget. The first match gives a fastest result. The reader can recompute this list using [native results alone](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/026/?track=final&origin=native), which yields 14 boundary rows.

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [79c50911](https://api.yukon.org/api/submissions/79c50911-c795-469c-83b2-0f4d2bb0d8bc) | `odinfree` | — | native | 3.772330 | 324,408 | 1,223,773.985 | [53ca2c608f](https://github.com/Layr-Labs/recursion.fast/commit/53ca2c608ffca77cba319424908c462b2addfeef) |
| [4439b6b2](https://api.yukon.org/api/submissions/4439b6b2-b2f6-4c1f-bcb9-6f25ea021b33) | `skb93` | — | native | 3.917816 | 292,680 | 1,146,666.495 | [1f59c5b1dc](https://github.com/Layr-Labs/recursion.fast/commit/1f59c5b1dc44cf6b5b56230b25794259f85ac119) |
| [6fc613b7](https://api.yukon.org/api/submissions/6fc613b7-6130-478f-ba7f-f0b8cb9a7af2) | `carni-ships` | — | native | 4.464159 | 281,976 | 1,258,785.638 | [b89c5ffa9e](https://github.com/Layr-Labs/recursion.fast/commit/b89c5ffa9e87c940a52c57af010fe65256a9887c) |
| [c730c637](https://api.yukon.org/api/submissions/c730c637-a4d0-4938-acdf-b8ae69f235f9) | `odinfree` | — | native | 4.549029 | 43,487 | 197,823.631 | [2bccb2c5e6](https://github.com/Layr-Labs/recursion.fast/commit/2bccb2c5e616690801ed647161b7e866d0cbe052) |
| [2df930be](https://api.yukon.org/api/submissions/2df930be-95a7-47d2-bc51-0834ffd4b2ea) | `mickeyjoes` | — | native | 4.582059 | 43,485 | 199,250.825 | [379ddcd3e8](https://github.com/Layr-Labs/recursion.fast/commit/379ddcd3e8877f9b8ee71b3d1af3282f1ce3b7a9) |
| [cb5b68f1](https://api.yukon.org/api/submissions/cb5b68f1-13cf-4b61-bf32-edfbe629026a) | `mickeyjoes` | — | native | 4.591113 | 43,273 | 198,671.237 | [d701dbaf20](https://github.com/Layr-Labs/recursion.fast/commit/d701dbaf206470e1cf061256a34789f51d1f982e) |
| [f2161cf9](https://api.yukon.org/api/submissions/f2161cf9-5acf-4112-bc0e-13579768dfde) | `odinfree` | — | native | 4.618567 | 43,002 | 198,607.627 | [e4f13d12f6](https://github.com/Layr-Labs/recursion.fast/commit/e4f13d12f68abcd2c106ae9fa8c8e2081ba5e9ec) |
| [9d0fb5b2](https://api.yukon.org/api/submissions/9d0fb5b2-957e-4c1f-a705-dc10f4389e66) | `Phoenix0075` | — | native | 4.631067 | 42,827 | 198,334.693 | [bd858bdf3d](https://github.com/Layr-Labs/recursion.fast/commit/bd858bdf3d097c4f03e6377e129cfa936efc8030) |
| [92dc8f3d](https://api.yukon.org/api/submissions/92dc8f3d-b4c3-49b8-921f-fbf18be6de2e) | `mickeyjoes` | — | native | 4.788654 | 42,821 | 205,054.941 | [98a557e1ff](https://github.com/Layr-Labs/recursion.fast/commit/98a557e1ff7d7df2e15dc919d3f1fa62807194c9) |
| [9983b8eb](https://api.yukon.org/api/submissions/9983b8eb-e6d5-43d5-9b5f-79a9ff667d13) | `odinfree` | — | native | 5.118494 | 41,335 | 211,572.944 | [93c7f6c4e9](https://github.com/Layr-Labs/recursion.fast/commit/93c7f6c4e9c46dec3bc2ad2c4fb8a0c0099530ac) |
| [16120b17](https://api.yukon.org/api/submissions/16120b17-65c5-4d6c-9985-be11f4b4a33f) | `odinfree` | — | native | 5.161982 | 41,254 | 212,952.421 | [ba28850db4](https://github.com/Layr-Labs/recursion.fast/commit/ba28850db40070f38face2fd1d7d749b7b615d92) |
| [f91858f4](https://api.yukon.org/api/submissions/f91858f4-565c-4c1e-b071-9d0458318959) | `skb93` | — | native | 5.781724 | 39,782 | 230,008.542 | [847c760900](https://github.com/Layr-Labs/recursion.fast/commit/847c760900e9e54290b9b463de4a05a27e67ed97) |
| [5bbc7f99](https://api.yukon.org/api/submissions/5bbc7f99-26c7-4aab-94e9-befb71aee45d) | `odinfree` | — | native | 28.202581 | 35,746 | 1,008,129.475 | [e373c8078d](https://github.com/Layr-Labs/recursion.fast/commit/e373c8078dcc116e121dcc0620c0c1e01294bd80) |
| [3ee65a79](https://api.yukon.org/api/submissions/3ee65a79-3c41-4eed-b016-feac803936a1) | `odinfree` | — | native | 29.444841 | 35,391 | 1,042,082.375 | [007d7292c8](https://github.com/Layr-Labs/recursion.fast/commit/007d7292c82a94d338b9e3eb7409f4658ee6cce9) |

Displayed times and products here are rounded. Use the [full values](../data/records.json) to compare close rows. [How the calculation works](../concepts/budget-frontier.md) · [Which measurements to use](../concepts/measurement-history.md) · [Live results in JSON](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions).
