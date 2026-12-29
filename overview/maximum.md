---
id: maximum
title: "Maximum proof size · 43 tradeoffs"
role: overview
status: verified
cites: [kung1975]
submissions: [7650a7c8-0ec8-422d-93a7-57ba63f6ef96, 3a1ff80e-3856-4eb0-a042-d5614c4cea49, db151e79-6479-4f37-ab54-3c32b78353f8]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/budget-frontier.md }
---

# Maximum proof size · 43 tradeoffs

[Recursion.fast · 015](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/015/)

Submissions created before **2026-12-29T01:30:00Z**. Statuses read through **2026-12-29T02:08:52Z**. Later submissions belong to a later edition.

For `max-proof-size`, use the **largest proof**. The product, prover time and size all go down for a strict improvement in all three objectives. A point can improve just one and remain useful.

| Question | Case | Seconds | Bytes | Product s·B |
|---|---|---:|---:|---:|
| Lowest product | [`7650a7c8`](../submissions/7650a7c8.md) | 4.439680 | 146,132 | 648,779.366 |
| Fastest | [`3a1ff80e`](../submissions/3a1ff80e.md) | 4.331750 | 324,408 | 1,405,254.410 |
| Smallest | [`db151e79`](../submissions/db151e79.md) | 48.518567 | 95,619 | 4,639,296.893 |

For a tie on size the summary chooses the faster time. For a tie on time it chooses the smaller size. Equal products favor faster time and then smaller size. The full boundary retains all exact ties.

## Full boundary

Of 502 accepted rows, **43** are nondominated. 12 of these use attested scores. Read down from the fastest until the size fits your budget. The first match gives a fastest result. The reader can recompute this list using [native results alone](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/015/?track=maximum&origin=native), which yields 35 boundary rows.

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [3a1ff80e](https://api.yukon.org/api/submissions/3a1ff80e-3856-4eb0-a042-d5614c4cea49) | `carni-ships` | — | native | 4.331750 | 324,408 | 1,405,254.410 | [65af376112](https://github.com/Layr-Labs/recursion.fast/commit/65af376112ab0ebb5f2a3de4fcea7c0be2470b87) |
| [a6fd2e0f](https://api.yukon.org/api/submissions/a6fd2e0f-4de7-469b-b38c-56872a806297) | `carni-ships` | — | attested | 4.353051 | 320,000 | 1,392,976.384 | [a0f8163023](https://github.com/Layr-Labs/recursion.fast/commit/a0f8163023c41a8040731192eda12045bdb2d823) |
| [7776f1d1](https://api.yukon.org/api/submissions/7776f1d1-5c13-4df1-b610-e304f88c8895) | `carni-ships` | — | attested | 4.376224 | 308,968 | 1,352,113.174 | [6e1d513149](https://github.com/Layr-Labs/recursion.fast/commit/6e1d51314995dc46d3658564d047e18f583cae02) |
| [a629c8e3](https://api.yukon.org/api/submissions/a629c8e3-6e8b-46e1-aacb-a9879b50bb8a) | `carni-ships` | — | native | 4.381668 | 307,968 | 1,349,413.562 | [5fc2583f83](https://github.com/Layr-Labs/recursion.fast/commit/5fc2583f83648c33d6c9691e862ca8eb85c48404) |
| [78be2d00](https://api.yukon.org/api/submissions/78be2d00-a323-417f-89bb-a526d4b5b50e) | `carni-ships` | — | native | 4.416312 | 306,968 | 1,355,666.440 | [0191e52a00](https://github.com/Layr-Labs/recursion.fast/commit/0191e52a008376b7a94224fae3e0d473e0300692) |
| [7650a7c8](https://api.yukon.org/api/submissions/7650a7c8-0ec8-422d-93a7-57ba63f6ef96) | `carni-ships` | — | native | 4.439680 | 146,132 | 648,779.366 | [b7c5b1a862](https://github.com/Layr-Labs/recursion.fast/commit/b7c5b1a86221ab4b0ba1037b89b8ebedb498686d) |
| [49dece27](https://api.yukon.org/api/submissions/49dece27-f40a-4156-9ba3-991723fe361e) | `odinfree` | — | native | 4.460392 | 146,068 | 651,520.584 | [62cfd59588](https://github.com/Layr-Labs/recursion.fast/commit/62cfd59588c71288e11eb8e865784020eddd8972) |
| [57e49550](https://api.yukon.org/api/submissions/57e49550-0614-4fbb-8989-a9af792bd92f) | `carni-ships` | — | native | 4.467307 | 145,810 | 651,378.093 | [d1f96128f3](https://github.com/Layr-Labs/recursion.fast/commit/d1f96128f3b5d781e72bfcec080ada7902af4e7f) |
| [6bcae4b0](https://api.yukon.org/api/submissions/6bcae4b0-217e-47fa-b84d-43cce8473632) | `GumbiiDigital` | — | native | 4.468324 | 145,716 | 651,106.331 | [0460d969d5](https://github.com/Layr-Labs/recursion.fast/commit/0460d969d54ef7e4e1566b03c2bbece1864dc757) |
| [c0703a30](https://api.yukon.org/api/submissions/c0703a30-9b1e-4dca-b27c-f4b1d2287fb1) | `carni-ships` | — | native | 4.468600 | 145,692 | 651,039.302 | [6b00e97e25](https://github.com/Layr-Labs/recursion.fast/commit/6b00e97e25641218e00092948bfd7dd186d13f89) |
| [f89ea8bb](https://api.yukon.org/api/submissions/f89ea8bb-e3ee-48d8-af06-3ee2677d8818) | `carni-ships` | — | native | 4.472430 | 145,558 | 650,998.018 | [66221a04f3](https://github.com/Layr-Labs/recursion.fast/commit/66221a04f32e66750f0865a49af1e6cb500924bb) |
| [c7ca55bd](https://api.yukon.org/api/submissions/c7ca55bd-d2af-4b3c-a2f0-3d50acf5f36e) | `carni-ships` | — | native | 4.474891 | 145,347 | 650,412.017 | [33a3b975bf](https://github.com/Layr-Labs/recursion.fast/commit/33a3b975bf32818702b156b20f35c9314e6e0755) |
| [0fd6e264](https://api.yukon.org/api/submissions/0fd6e264-99c7-41b0-8787-5614c120c1b0) | `carni-ships` | — | native | 4.477872 | 145,310 | 650,679.575 | [f6f526732b](https://github.com/Layr-Labs/recursion.fast/commit/f6f526732b512c319bf9b26a36140f211eeffa88) |
| [597d9536](https://api.yukon.org/api/submissions/597d9536-4685-4b9e-bdf0-d9f26b5488b6) | `carni-ships` | — | native | 4.487004 | 145,307 | 651,993.163 | [de576179a8](https://github.com/Layr-Labs/recursion.fast/commit/de576179a846ddab6790924fa580f827f20ca3f9) |
| [36014dcf](https://api.yukon.org/api/submissions/36014dcf-3dba-4d2a-bbbc-061555737a04) | `carni-ships` | — | native | 4.501645 | 145,275 | 653,976.435 | [4ccef6921e](https://github.com/Layr-Labs/recursion.fast/commit/4ccef6921e981bcbce3fe20f3c3a374254aac4fa) |
| [7ac9f1da](https://api.yukon.org/api/submissions/7ac9f1da-46ea-4879-96c5-bb7f0623f1b9) | `carni-ships` | — | native | 4.539888 | 145,132 | 658,883.097 | [78b2301af6](https://github.com/Layr-Labs/recursion.fast/commit/78b2301af65a03a629b27cc58bbd1d0de0cfc74b) |
| [a4580ca5](https://api.yukon.org/api/submissions/a4580ca5-d0c2-4f3a-a60b-3b643247fedb) | `carni-ships` | — | native | 4.617252 | 144,882 | 668,956.749 | [f4de8d5a7d](https://github.com/Layr-Labs/recursion.fast/commit/f4de8d5a7d1ea999798bbacaf36d534d30d38f25) |
| [1003f91d](https://api.yukon.org/api/submissions/1003f91d-7b47-4f27-ad09-279aa6887056) | `carni-ships` | — | native | 4.723987 | 144,632 | 683,239.731 | [cb1405288b](https://github.com/Layr-Labs/recursion.fast/commit/cb1405288bb06f4b59d7238fe052879cd2ccc8ac) |
| [e021623f](https://api.yukon.org/api/submissions/e021623f-9abc-45dc-8ae0-5b49552c5919) | `carni-ships` | — | native | 4.806535 | 144,382 | 693,977.190 | [ca42a2336a](https://github.com/Layr-Labs/recursion.fast/commit/ca42a2336a8873298a464c0509d3c0e26c9cbb49) |
| [d502741b](https://api.yukon.org/api/submissions/d502741b-167a-4581-9172-3eec6cb7cbd1) | `newjordan` | — | native | 5.024959 | 144,356 | 725,383.049 | [fbc58ed393](https://github.com/Layr-Labs/recursion.fast/commit/fbc58ed393b4b59e05ab54b4597f498b65219f6e) |
| [543b99d5](https://api.yukon.org/api/submissions/543b99d5-5e8f-4732-9268-bcd735d7674c) | `newjordan` | — | native | 5.175730 | 144,131 | 745,983.096 | [40a7e23741](https://github.com/Layr-Labs/recursion.fast/commit/40a7e2374145bce57927556b9afb26d7cfc3e7a2) |
| [254e3548](https://api.yukon.org/api/submissions/254e3548-05e5-42e8-99af-9e6b85edebd7) | `carni-ships` | — | native | 5.752844 | 143,882 | 827,730.715 | [47f3546b9c](https://github.com/Layr-Labs/recursion.fast/commit/47f3546b9cd33b1700827beb31e56296c2b21076) |
| [4592d930](https://api.yukon.org/api/submissions/4592d930-78b7-4585-ab99-3384f811d9f2) | `carni-ships` | — | native | 6.022586 | 143,757 | 865,788.882 | [2517775b59](https://github.com/Layr-Labs/recursion.fast/commit/2517775b59ace08158ba1a652a1372d27aad59cf) |
| [45b36353](https://api.yukon.org/api/submissions/45b36353-e09d-4b80-856a-873da49e0da6) | `carni-ships` | — | native | 6.909190 | 143,632 | 992,380.845 | [324f67aadb](https://github.com/Layr-Labs/recursion.fast/commit/324f67aadb0cbe02a78e159c513e249b5875125d) |
| [d2f805bc](https://api.yukon.org/api/submissions/d2f805bc-869d-449a-8401-a1dd29fc9490) | `carni-ships` | — | native | 6.986736 | 143,507 | 1,002,645.552 | [e2c1620ce7](https://github.com/Layr-Labs/recursion.fast/commit/e2c1620ce7a2f4913d0197de74a87e8617c7c28a) |
| [aceb790f](https://api.yukon.org/api/submissions/aceb790f-79a7-4f1d-b7ac-5044f6eebc16) | `carni-ships` | — | native | 8.022551 | 143,382 | 1,150,289.340 | [ff77f6386b](https://github.com/Layr-Labs/recursion.fast/commit/ff77f6386b0738ea129e850158b380db981be9b7) |
| [7045977d](https://api.yukon.org/api/submissions/7045977d-7b83-489a-a9e3-3d69990c8de2) | `ArthurOstapenko` | — | attested | 9.857596 | 134,413 | 1,324,988.987 | [a320c5084b](https://github.com/Layr-Labs/recursion.fast/commit/a320c5084b96ff1e28c82becb204f5b864070415) |
| [1d6036df](https://api.yukon.org/api/submissions/1d6036df-5185-45d3-991f-47ff681e5395) | `carni-ships` | — | attested | 9.884961 | 132,701 | 1,311,744.165 | [e73de425a1](https://github.com/Layr-Labs/recursion.fast/commit/e73de425a11f278dbf2bf915d08810719c33a971) |
| [01302305](https://api.yukon.org/api/submissions/01302305-f01f-43d7-ad6b-d45418074e93) | `carni-ships` | — | attested | 10.394217 | 131,901 | 1,371,007.589 | [d72646e094](https://github.com/Layr-Labs/recursion.fast/commit/d72646e0942029612676d1ccae28724b45863f91) |
| [ed888405](https://api.yukon.org/api/submissions/ed888405-9609-4957-b594-25b8ca55bb65) | `yukonautominer` | — | attested | 11.661195 | 131,501 | 1,533,458.741 | [dbab0e3a7a](https://github.com/Layr-Labs/recursion.fast/commit/dbab0e3a7ad5364506adbe4eb0e126a3cf6b8c8b) |
| [76b340f5](https://api.yukon.org/api/submissions/76b340f5-3a31-4b1e-a4f5-0c1ad0d4d298) | `yukonautominer` | — | attested | 15.653069 | 116,052 | 1,816,569.979 | [0d6717d72c](https://github.com/Layr-Labs/recursion.fast/commit/0d6717d72cb9a13baec81b99a617ccafcab3ae22) |
| [cf0d8db6](https://api.yukon.org/api/submissions/cf0d8db6-ce34-4c27-9e27-fa53d9e232f5) | `carni-ships` | — | attested | 16.343434 | 115,556 | 1,888,581.829 | [294a672580](https://github.com/Layr-Labs/recursion.fast/commit/294a6725804fb11d2a89643efd92214b1db4926b) |
| [80a0ccc6](https://api.yukon.org/api/submissions/80a0ccc6-e0ee-43c1-8ed1-c91c74687669) | `ArthurOstapenko` | — | attested | 16.678421 | 113,780 | 1,897,670.756 | [b4ae2cff15](https://github.com/Layr-Labs/recursion.fast/commit/b4ae2cff15345f8b2f7a74234229e07c93d27e6b) |
| [5c26fc49](https://api.yukon.org/api/submissions/5c26fc49-89f4-4749-9732-37a25bc9810f) | `dadon` | — | attested | 19.435948 | 113,588 | 2,207,690.408 | [05703b1612](https://github.com/Layr-Labs/recursion.fast/commit/05703b1612da962b270b05c12f0547b2c206562d) |
| [ae76cf4c](https://api.yukon.org/api/submissions/ae76cf4c-98f2-410d-a959-3a3123d8dc26) | `dadon` | — | attested | 33.171388 | 102,919 | 3,413,966.119 | [c07154d476](https://github.com/Layr-Labs/recursion.fast/commit/c07154d4761e4879195b36fc5ce956e8f8bdbb4a) |
| [3a4a0080](https://api.yukon.org/api/submissions/3a4a0080-34d8-48c1-a270-48a5c1a437b4) | `dadon` | — | attested | 35.370528 | 101,581 | 3,592,973.602 | [a4095555f3](https://github.com/Layr-Labs/recursion.fast/commit/a4095555f31647807eb9a7b776b7cf74e710586c) |
| [4a6b5bf6](https://api.yukon.org/api/submissions/4a6b5bf6-8fa3-4750-b37e-49fbecba0ed5) | `carni-ships` | — | native | 36.268607 | 96,312 | 3,493,102.048 | [f0a6e37a91](https://github.com/Layr-Labs/recursion.fast/commit/f0a6e37a913758586966de36b8c69f80a3cb12d0) |
| [2a186eb0](https://api.yukon.org/api/submissions/2a186eb0-4b19-4b4a-a813-cadb4fd94700) | `carni-ships` | — | native | 38.438484 | 95,984 | 3,689,479.466 | [e90fc8f75c](https://github.com/Layr-Labs/recursion.fast/commit/e90fc8f75c42385b1e33a3b60db6633102f61cf9) |
| [6bd7659c](https://api.yukon.org/api/submissions/6bd7659c-f33a-45ad-a812-1626bf3144b2) | `GumbiiDigital` | — | native | 40.226026 | 95,961 | 3,860,129.688 | [46a8423316](https://github.com/Layr-Labs/recursion.fast/commit/46a8423316dda0a75960c00834ce8da4ffa8ecaf) |
| [fbef59d5](https://api.yukon.org/api/submissions/fbef59d5-2147-4d88-ae48-b55a2c26977b) | `carni-ships` | — | native | 40.567051 | 95,741 | 3,883,930.006 | [8e51205060](https://github.com/Layr-Labs/recursion.fast/commit/8e512050605c6174292dc005d6d86d583b2fdce2) |
| [9998d58f](https://api.yukon.org/api/submissions/9998d58f-406b-4f12-8d5f-ee59f6ecec77) | `GumbiiDigital` | — | native | 41.993925 | 95,739 | 4,020,456.420 | [134723f375](https://github.com/Layr-Labs/recursion.fast/commit/134723f375349011883564a480a79307463e0efa) |
| [805893be](https://api.yukon.org/api/submissions/805893be-be5f-48bc-9593-34c7de610394) | `carni-ships` | — | native | 42.956576 | 95,673 | 4,109,784.531 | [c6ccd43b7c](https://github.com/Layr-Labs/recursion.fast/commit/c6ccd43b7c7a603bf273171c03110f1bfbc26ec9) |
| [db151e79](https://api.yukon.org/api/submissions/db151e79-6479-4f37-ab54-3c32b78353f8) | `GumbiiDigital` | — | native | 48.518567 | 95,619 | 4,639,296.893 | [2a198054db](https://github.com/Layr-Labs/recursion.fast/commit/2a198054db2e3786aa024b1728d29ec05159b143) |

Displayed times and products here are rounded. Use the [full values](../data/records.json) to compare close rows. [How the calculation works](../concepts/budget-frontier.md) · [Which measurements to use](../concepts/measurement-history.md) · [Live results in JSON](https://api.yukon.org/api/benchmarks/f2785f73-5e8d-4c08-806c-a8b4e0869a72/submissions).
