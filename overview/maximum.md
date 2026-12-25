---
id: maximum
title: "Maximum proof size · 30 tradeoffs"
role: overview
status: verified
cites: [kung1975]
submissions: [a8d4a08f-7e9f-4995-8b4f-3462c1851188, 82a2ebad-94e8-47f4-9fe5-073bfab7dfcd, 4a6b5bf6-8fa3-4750-b37e-49fbecba0ed5]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/budget-frontier.md }
---

# Maximum proof size · 30 tradeoffs

[Recursion.fast · 002](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/002/)

Submissions created before **2026-12-25T03:50:00Z**. Statuses read through **2026-12-25T04:51:25Z**. Later submissions belong to a later edition.

For `max-proof-size`, use the **largest proof**. The product, prover time and size all go down for a strict improvement in all three objectives. A point can improve just one and remain useful.

| Question | Case | Seconds | Bytes | Product s·B |
|---|---|---:|---:|---:|
| Lowest product | [`a8d4a08f`](../submissions/a8d4a08f.md) | 4.449942 | 146,132 | 650,278.910 |
| Fastest | [`82a2ebad`](../submissions/82a2ebad.md) | 4.347023 | 324,408 | 1,410,208.999 |
| Smallest | [`4a6b5bf6`](../submissions/4a6b5bf6.md) | 36.268607 | 96,312 | 3,493,102.048 |

For a tie on size the summary chooses the faster time. For a tie on time it chooses the smaller size. Equal products favor faster time and then smaller size. The full boundary retains all exact ties.

## Full boundary

Of 404 accepted rows, **30** are nondominated. 12 of these use attested scores. Read down from the fastest until the size fits your budget. The first match gives a fastest result. The reader can recompute this list using [native results alone](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/002/?track=maximum&origin=native), which yields 22 boundary rows.

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [82a2ebad](https://api.yukon.org/api/submissions/82a2ebad-94e8-47f4-9fe5-073bfab7dfcd) | `carni-ships` | — | native | 4.347023 | 324,408 | 1,410,208.999 | [1de1093c2c](https://github.com/Layr-Labs/recursion.fast/commit/1de1093c2c41e1ea243df469c29f53b5d772a689) |
| [a6fd2e0f](https://api.yukon.org/api/submissions/a6fd2e0f-4de7-469b-b38c-56872a806297) | `carni-ships` | — | attested | 4.353051 | 320,000 | 1,392,976.384 | [a0f8163023](https://github.com/Layr-Labs/recursion.fast/commit/a0f8163023c41a8040731192eda12045bdb2d823) |
| [7776f1d1](https://api.yukon.org/api/submissions/7776f1d1-5c13-4df1-b610-e304f88c8895) | `carni-ships` | — | attested | 4.376224 | 308,968 | 1,352,113.174 | [6e1d513149](https://github.com/Layr-Labs/recursion.fast/commit/6e1d51314995dc46d3658564d047e18f583cae02) |
| [a629c8e3](https://api.yukon.org/api/submissions/a629c8e3-6e8b-46e1-aacb-a9879b50bb8a) | `carni-ships` | — | native | 4.381668 | 307,968 | 1,349,413.562 | [5fc2583f83](https://github.com/Layr-Labs/recursion.fast/commit/5fc2583f83648c33d6c9691e862ca8eb85c48404) |
| [78be2d00](https://api.yukon.org/api/submissions/78be2d00-a323-417f-89bb-a526d4b5b50e) | `carni-ships` | — | native | 4.416312 | 306,968 | 1,355,666.440 | [0191e52a00](https://github.com/Layr-Labs/recursion.fast/commit/0191e52a008376b7a94224fae3e0d473e0300692) |
| [a8d4a08f](https://api.yukon.org/api/submissions/a8d4a08f-7e9f-4995-8b4f-3462c1851188) | `carni-ships` | — | native | 4.449942 | 146,132 | 650,278.910 | [11ee911b91](https://github.com/Layr-Labs/recursion.fast/commit/11ee911b91cbe165944b89241a4e443887efb955) |
| [12cfab1b](https://api.yukon.org/api/submissions/12cfab1b-6a72-4903-a28a-bcc82b7a5c86) | `GumbiiDigital` | — | native | 4.471398 | 145,786 | 651,867.184 | [2df1c4724c](https://github.com/Layr-Labs/recursion.fast/commit/2df1c4724cf4b8fac3178bd49b83b7010335e809) |
| [069d9b23](https://api.yukon.org/api/submissions/069d9b23-75b8-4ac6-ac20-82d3bac02264) | `carni-ships` | — | native | 4.479725 | 145,691 | 652,655.684 | [e7200c6144](https://github.com/Layr-Labs/recursion.fast/commit/e7200c6144e89a8d98407fb29c3c6d32472638fe) |
| [65bf4793](https://api.yukon.org/api/submissions/65bf4793-bffe-4943-a147-4fa9bfdfff44) | `carni-ships` | — | native | 4.512432 | 145,632 | 657,154.430 | [97b294fd15](https://github.com/Layr-Labs/recursion.fast/commit/97b294fd15460b6d03a9d26e06bc3303dbb21303) |
| [7ac9f1da](https://api.yukon.org/api/submissions/7ac9f1da-46ea-4879-96c5-bb7f0623f1b9) | `carni-ships` | — | native | 4.539888 | 145,132 | 658,883.097 | [78b2301af6](https://github.com/Layr-Labs/recursion.fast/commit/78b2301af65a03a629b27cc58bbd1d0de0cfc74b) |
| [a4580ca5](https://api.yukon.org/api/submissions/a4580ca5-d0c2-4f3a-a60b-3b643247fedb) | `carni-ships` | — | native | 4.617252 | 144,882 | 668,956.749 | [f4de8d5a7d](https://github.com/Layr-Labs/recursion.fast/commit/f4de8d5a7d1ea999798bbacaf36d534d30d38f25) |
| [1003f91d](https://api.yukon.org/api/submissions/1003f91d-7b47-4f27-ad09-279aa6887056) | `carni-ships` | — | native | 4.723987 | 144,632 | 683,239.731 | [cb1405288b](https://github.com/Layr-Labs/recursion.fast/commit/cb1405288bb06f4b59d7238fe052879cd2ccc8ac) |
| [e021623f](https://api.yukon.org/api/submissions/e021623f-9abc-45dc-8ae0-5b49552c5919) | `carni-ships` | — | native | 4.806535 | 144,382 | 693,977.190 | [ca42a2336a](https://github.com/Layr-Labs/recursion.fast/commit/ca42a2336a8873298a464c0509d3c0e26c9cbb49) |
| [05ee54a9](https://api.yukon.org/api/submissions/05ee54a9-5870-4490-9a37-0002e06b8072) | `carni-ships` | — | native | 5.293065 | 144,132 | 762,900.088 | [048964dcab](https://github.com/Layr-Labs/recursion.fast/commit/048964dcaba71a78c8462df3d75d83e492bb07c7) |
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

Displayed times and products here are rounded. Use the [full values](../data/records.json) to compare close rows. [How the calculation works](../concepts/budget-frontier.md) · [Which measurements to use](../concepts/measurement-history.md) · [Live results in JSON](https://api.yukon.org/api/benchmarks/f2785f73-5e8d-4c08-806c-a8b4e0869a72/submissions).
