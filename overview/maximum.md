---
id: maximum
title: "Maximum proof size · 34 tradeoffs"
role: overview
status: verified
cites: [kung1975]
submissions: [f02a6e1f-506a-45a4-86cc-d055a28fdd6f, dff6b441-6c69-4405-9e90-e31b3ba6aeae, 30b80ed3-91a8-45d5-9c6b-b5b6b58650a1]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/budget-frontier.md }
---

# Maximum proof size · 34 tradeoffs

[Recursion.fast · 025](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/)

Submissions created before **2026-12-31T19:20:00Z**. Statuses read through **2026-12-31T20:17:50Z**. Later submissions belong to a later edition.

For `max-proof-size`, use the **largest proof**. The product, prover time and size all go down for a strict improvement in all three objectives. A point can improve just one and remain useful.

| Question | Case | Seconds | Bytes | Product s·B |
|---|---|---:|---:|---:|
| Lowest product | [`f02a6e1f`](../submissions/f02a6e1f.md) | 4.152549 | 145,361 | 603,618.606 |
| Fastest | [`dff6b441`](../submissions/dff6b441.md) | 3.721974 | 324,408 | 1,207,437.993 |
| Smallest | [`30b80ed3`](../submissions/30b80ed3.md) | 59.777206 | 92,904 | 5,553,541.504 |

For a tie on size the summary chooses the faster time. For a tie on time it chooses the smaller size. Equal products favor faster time and then smaller size. The full boundary retains all exact ties.

## Full boundary

Of 566 accepted rows, **34** are nondominated. 6 of these use attested scores. Read down from the fastest until the size fits your budget. The first match gives a fastest result. The reader can recompute this list using [native results alone](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&origin=native), which yields 28 boundary rows.

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [dff6b441](https://api.yukon.org/api/submissions/dff6b441-6c69-4405-9e90-e31b3ba6aeae) | `odinfree` | — | native | 3.721974 | 324,408 | 1,207,437.993 | [5b45a6860c](https://github.com/Layr-Labs/recursion.fast/commit/5b45a6860c00ab5dc4765c74df2807920db1a766) |
| [f02a6e1f](https://api.yukon.org/api/submissions/f02a6e1f-506a-45a4-86cc-d055a28fdd6f) | `carni-ships` | — | native | 4.152549 | 145,361 | 603,618.606 | [8267ffbf7d](https://github.com/Layr-Labs/recursion.fast/commit/8267ffbf7d64fecc2e74b9a8588516aed306878f) |
| [44f15c8d](https://api.yukon.org/api/submissions/44f15c8d-5ab9-4575-9ee0-77004d9570e9) | `odinfree` | — | native | 4.225541 | 145,341 | 614,144.405 | [22af6bc00b](https://github.com/Layr-Labs/recursion.fast/commit/22af6bc00beda90a5292c7bbd7f8f1513f1252d3) |
| [e0a4c823](https://api.yukon.org/api/submissions/e0a4c823-2513-4acb-9ddf-ea7718f47f3e) | `carni-ships` | — | native | 4.228307 | 145,315 | 614,436.471 | [7be2252231](https://github.com/Layr-Labs/recursion.fast/commit/7be2252231cbe4a805f7f4bee0de4449cf420f62) |
| [73cb05e6](https://api.yukon.org/api/submissions/73cb05e6-543b-445d-baaf-ec3834de334c) | `carni-ships` | — | native | 4.304734 | 145,229 | 625,172.250 | [758c8a9b1b](https://github.com/Layr-Labs/recursion.fast/commit/758c8a9b1bfac7972ee1d5840967dde13b085948) |
| [a2e28a9f](https://api.yukon.org/api/submissions/a2e28a9f-097d-403a-a1ce-23745bde9995) | `odinfree` | — | native | 4.339233 | 145,155 | 629,861.365 | [c1eeed0ece](https://github.com/Layr-Labs/recursion.fast/commit/c1eeed0ece0010533cd76d29e4ba98d01b2465bb) |
| [7ac9f1da](https://api.yukon.org/api/submissions/7ac9f1da-46ea-4879-96c5-bb7f0623f1b9) | `carni-ships` | — | native | 4.539888 | 145,132 | 658,883.097 | [78b2301af6](https://github.com/Layr-Labs/recursion.fast/commit/78b2301af65a03a629b27cc58bbd1d0de0cfc74b) |
| [a4580ca5](https://api.yukon.org/api/submissions/a4580ca5-d0c2-4f3a-a60b-3b643247fedb) | `carni-ships` | — | native | 4.617252 | 144,882 | 668,956.749 | [f4de8d5a7d](https://github.com/Layr-Labs/recursion.fast/commit/f4de8d5a7d1ea999798bbacaf36d534d30d38f25) |
| [90cb042f](https://api.yukon.org/api/submissions/90cb042f-08a9-446d-89cd-94fde8114c80) | `GumbiiDigital` | — | native | 4.646961 | 143,907 | 668,730.174 | [d3fb6b94fd](https://github.com/Layr-Labs/recursion.fast/commit/d3fb6b94fdfb7441214cb68927dceb8dc6970d81) |
| [254e3548](https://api.yukon.org/api/submissions/254e3548-05e5-42e8-99af-9e6b85edebd7) | `carni-ships` | — | native | 5.752844 | 143,882 | 827,730.715 | [47f3546b9c](https://github.com/Layr-Labs/recursion.fast/commit/47f3546b9cd33b1700827beb31e56296c2b21076) |
| [4592d930](https://api.yukon.org/api/submissions/4592d930-78b7-4585-ab99-3384f811d9f2) | `carni-ships` | — | native | 6.022586 | 143,757 | 865,788.882 | [2517775b59](https://github.com/Layr-Labs/recursion.fast/commit/2517775b59ace08158ba1a652a1372d27aad59cf) |
| [45b36353](https://api.yukon.org/api/submissions/45b36353-e09d-4b80-856a-873da49e0da6) | `carni-ships` | — | native | 6.909190 | 143,632 | 992,380.845 | [324f67aadb](https://github.com/Layr-Labs/recursion.fast/commit/324f67aadb0cbe02a78e159c513e249b5875125d) |
| [d2f805bc](https://api.yukon.org/api/submissions/d2f805bc-869d-449a-8401-a1dd29fc9490) | `carni-ships` | — | native | 6.986736 | 143,507 | 1,002,645.552 | [e2c1620ce7](https://github.com/Layr-Labs/recursion.fast/commit/e2c1620ce7a2f4913d0197de74a87e8617c7c28a) |
| [aceb790f](https://api.yukon.org/api/submissions/aceb790f-79a7-4f1d-b7ac-5044f6eebc16) | `carni-ships` | — | native | 8.022551 | 143,382 | 1,150,289.340 | [ff77f6386b](https://github.com/Layr-Labs/recursion.fast/commit/ff77f6386b0738ea129e850158b380db981be9b7) |
| [7045977d](https://api.yukon.org/api/submissions/7045977d-7b83-489a-a9e3-3d69990c8de2) | `ArthurOstapenko` | — | attested | 9.857596 | 134,413 | 1,324,988.987 | [a320c5084b](https://github.com/Layr-Labs/recursion.fast/commit/a320c5084b96ff1e28c82becb204f5b864070415) |
| [1d6036df](https://api.yukon.org/api/submissions/1d6036df-5185-45d3-991f-47ff681e5395) | `carni-ships` | — | attested | 9.884961 | 132,701 | 1,311,744.165 | [e73de425a1](https://github.com/Layr-Labs/recursion.fast/commit/e73de425a11f278dbf2bf915d08810719c33a971) |
| [01302305](https://api.yukon.org/api/submissions/01302305-f01f-43d7-ad6b-d45418074e93) | `carni-ships` | — | attested | 10.394217 | 131,901 | 1,371,007.589 | [d72646e094](https://github.com/Layr-Labs/recursion.fast/commit/d72646e0942029612676d1ccae28724b45863f91) |
| [ed888405](https://api.yukon.org/api/submissions/ed888405-9609-4957-b594-25b8ca55bb65) | `yukonautominer` | — | attested | 11.661195 | 131,501 | 1,533,458.741 | [dbab0e3a7a](https://github.com/Layr-Labs/recursion.fast/commit/dbab0e3a7ad5364506adbe4eb0e126a3cf6b8c8b) |
| [0c67e9c2](https://api.yukon.org/api/submissions/0c67e9c2-0f60-4b74-b684-066f110558c9) | `odinfree` | — | native | 13.031522 | 110,696 | 1,442,537.358 | [40f7d3890a](https://github.com/Layr-Labs/recursion.fast/commit/40f7d3890ad0d4c9de9c5da568f2ea519f491466) |
| [ae76cf4c](https://api.yukon.org/api/submissions/ae76cf4c-98f2-410d-a959-3a3123d8dc26) | `dadon` | — | attested | 33.171388 | 102,919 | 3,413,966.119 | [c07154d476](https://github.com/Layr-Labs/recursion.fast/commit/c07154d4761e4879195b36fc5ce956e8f8bdbb4a) |
| [3a4a0080](https://api.yukon.org/api/submissions/3a4a0080-34d8-48c1-a270-48a5c1a437b4) | `dadon` | — | attested | 35.370528 | 101,581 | 3,592,973.602 | [a4095555f3](https://github.com/Layr-Labs/recursion.fast/commit/a4095555f31647807eb9a7b776b7cf74e710586c) |
| [4a6b5bf6](https://api.yukon.org/api/submissions/4a6b5bf6-8fa3-4750-b37e-49fbecba0ed5) | `carni-ships` | — | native | 36.268607 | 96,312 | 3,493,102.048 | [f0a6e37a91](https://github.com/Layr-Labs/recursion.fast/commit/f0a6e37a913758586966de36b8c69f80a3cb12d0) |
| [2a186eb0](https://api.yukon.org/api/submissions/2a186eb0-4b19-4b4a-a813-cadb4fd94700) | `carni-ships` | — | native | 38.438484 | 95,984 | 3,689,479.466 | [e90fc8f75c](https://github.com/Layr-Labs/recursion.fast/commit/e90fc8f75c42385b1e33a3b60db6633102f61cf9) |
| [6bd7659c](https://api.yukon.org/api/submissions/6bd7659c-f33a-45ad-a812-1626bf3144b2) | `GumbiiDigital` | — | native | 40.226026 | 95,961 | 3,860,129.688 | [46a8423316](https://github.com/Layr-Labs/recursion.fast/commit/46a8423316dda0a75960c00834ce8da4ffa8ecaf) |
| [fbef59d5](https://api.yukon.org/api/submissions/fbef59d5-2147-4d88-ae48-b55a2c26977b) | `carni-ships` | — | native | 40.567051 | 95,741 | 3,883,930.006 | [8e51205060](https://github.com/Layr-Labs/recursion.fast/commit/8e512050605c6174292dc005d6d86d583b2fdce2) |
| [9998d58f](https://api.yukon.org/api/submissions/9998d58f-406b-4f12-8d5f-ee59f6ecec77) | `GumbiiDigital` | — | native | 41.993925 | 95,739 | 4,020,456.420 | [134723f375](https://github.com/Layr-Labs/recursion.fast/commit/134723f375349011883564a480a79307463e0efa) |
| [805893be](https://api.yukon.org/api/submissions/805893be-be5f-48bc-9593-34c7de610394) | `carni-ships` | — | native | 42.956576 | 95,673 | 4,109,784.531 | [c6ccd43b7c](https://github.com/Layr-Labs/recursion.fast/commit/c6ccd43b7c7a603bf273171c03110f1bfbc26ec9) |
| [344e6d68](https://api.yukon.org/api/submissions/344e6d68-1fec-49e1-bc95-44a71b2ee875) | `carni-ships` | — | native | 47.187131 | 95,490 | 4,505,899.172 | [a174a707a4](https://github.com/Layr-Labs/recursion.fast/commit/a174a707a434859300f8650739aa7a6b223c8562) |
| [864aed50](https://api.yukon.org/api/submissions/864aed50-049c-4638-bcaf-719dfd5b7454) | `odinfree` | — | native | 48.142792 | 94,976 | 4,572,409.854 | [3d54f8053c](https://github.com/Layr-Labs/recursion.fast/commit/3d54f8053c4e5f587231c7b6c747ca8cde138d2a) |
| [980c7b14](https://api.yukon.org/api/submissions/980c7b14-ab71-4752-bfc3-ca4e3182e703) | `odinfree` | — | native | 49.766337 | 93,960 | 4,676,045.047 | [90ce4924bf](https://github.com/Layr-Labs/recursion.fast/commit/90ce4924bfb8ea68917cce10e1ec31acec242c6b) |
| [5cbecba6](https://api.yukon.org/api/submissions/5cbecba6-b268-4ca9-b8e9-c0100cc6fe6a) | `odinfree` | — | native | 50.065947 | 93,896 | 4,700,992.195 | [dedef26974](https://github.com/Layr-Labs/recursion.fast/commit/dedef2697420df5b7456eb3259465afe737ea1d8) |
| [740cf856](https://api.yukon.org/api/submissions/740cf856-cb7e-4b1e-8936-37f397f0b979) | `carni-ships` | — | native | 58.836865 | 93,096 | 5,477,476.776 | [e4789b5ac1](https://github.com/Layr-Labs/recursion.fast/commit/e4789b5ac189483c87d9796260a62bbd43f73a2b) |
| [06b7dd78](https://api.yukon.org/api/submissions/06b7dd78-536d-44e3-b392-fd4836a77ff2) | `carni-ships` | — | native | 59.240261 | 92,968 | 5,507,448.628 | [26fb54b039](https://github.com/Layr-Labs/recursion.fast/commit/26fb54b039a85acfe3db79fb704b84bfe496a0a1) |
| [30b80ed3](https://api.yukon.org/api/submissions/30b80ed3-91a8-45d5-9c6b-b5b6b58650a1) | `carni-ships` | — | native | 59.777206 | 92,904 | 5,553,541.504 | [5a1270f639](https://github.com/Layr-Labs/recursion.fast/commit/5a1270f639595ebd6fe7b5ed62115aa7c026217b) |

Displayed times and products here are rounded. Use the [full values](../data/records.json) to compare close rows. [How the calculation works](../concepts/budget-frontier.md) · [Which measurements to use](../concepts/measurement-history.md) · [Live results in JSON](https://api.yukon.org/api/benchmarks/f2785f73-5e8d-4c08-806c-a8b4e0869a72/submissions).
