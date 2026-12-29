---
id: final
title: "Final proof size · 16 tradeoffs"
role: overview
status: verified
cites: [kung1975]
submissions: [867d7a44-e0a2-44da-92c8-58b16c1b4fe5, c9c7b8b8-05cb-4dd7-90a0-07cf988134ab, 3ee65a79-3c41-4eed-b016-feac803936a1]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/budget-frontier.md }
---

# Final proof size · 16 tradeoffs

[Recursion.fast · 016](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/016/)

Submissions created before **2026-12-29T07:59:57Z**. Statuses read through **2026-12-29T08:07:27Z**. Later submissions belong to a later edition.

For `final-proof-size`, use the **final proof**. The product, prover time and size all go down for a strict improvement in all three objectives. A point can improve just one and remain useful.

| Question | Case | Seconds | Bytes | Product s·B |
|---|---|---:|---:|---:|
| Lowest product | [`867d7a44`](../submissions/867d7a44.md) | 5.297516 | 43,200 | 228,852.692 |
| Fastest | [`c9c7b8b8`](../submissions/c9c7b8b8.md) | 4.335326 | 324,408 | 1,406,414.318 |
| Smallest | [`3ee65a79`](../submissions/3ee65a79.md) | 29.444841 | 35,391 | 1,042,082.375 |

For a tie on size the summary chooses the faster time. For a tie on time it chooses the smaller size. Equal products favor faster time and then smaller size. The full boundary retains all exact ties.

## Full boundary

Of 651 accepted rows, **16** are nondominated. 3 of these use attested scores. Read down from the fastest until the size fits your budget. The first match gives a fastest result. The reader can recompute this list using [native results alone](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/016/?track=final&origin=native), which yields 13 boundary rows.

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [c9c7b8b8](https://api.yukon.org/api/submissions/c9c7b8b8-05cb-4dd7-90a0-07cf988134ab) | `carni-ships` | — | native | 4.335326 | 324,408 | 1,406,414.318 | [aff82095b3](https://github.com/Layr-Labs/recursion.fast/commit/aff82095b37c1ee2d11e53e76c57277dbec95e6a) |
| [89cf82ae](https://api.yukon.org/api/submissions/89cf82ae-62fe-4859-a8c0-306c6d776ae8) | `carni-ships` | — | attested | 4.402035 | 320,000 | 1,408,651.098 | [a651183f16](https://github.com/Layr-Labs/recursion.fast/commit/a651183f16c652b20db9e4fbfb1c0f6885e350e6) |
| [6fc613b7](https://api.yukon.org/api/submissions/6fc613b7-6130-478f-ba7f-f0b8cb9a7af2) | `carni-ships` | — | native | 4.464159 | 281,976 | 1,258,785.638 | [b89c5ffa9e](https://github.com/Layr-Labs/recursion.fast/commit/b89c5ffa9e87c940a52c57af010fe65256a9887c) |
| [4546019b](https://api.yukon.org/api/submissions/4546019b-814a-4300-8777-a9e095372f6d) | `carni-ships` | — | attested | 4.857645 | 105,696 | 513,433.602 | [d74e89efc1](https://github.com/Layr-Labs/recursion.fast/commit/d74e89efc1374c1232fac81750380ea7563b51cb) |
| [d312f71a](https://api.yukon.org/api/submissions/d312f71a-a489-4c12-bb5b-6474723bbd84) | `carni-ships` | — | attested | 5.016122 | 101,210 | 507,681.735 | [b4bd58e7dc](https://github.com/Layr-Labs/recursion.fast/commit/b4bd58e7dc3e95af3afd089d74a8abc81447d647) |
| [f458c70f](https://api.yukon.org/api/submissions/f458c70f-f15e-4fef-b158-606b65fc86b0) | `carni-ships` | — | native | 5.107560 | 57,188 | 292,091.151 | [f7f8db2568](https://github.com/Layr-Labs/recursion.fast/commit/f7f8db2568befc4cd9e1766529b8cec8409f9d73) |
| [c2d00cb6](https://api.yukon.org/api/submissions/c2d00cb6-5a3e-41be-a595-6c8c0830cb00) | `carni-ships` | — | native | 5.133469 | 51,848 | 266,160.123 | [b2a1754ad3](https://github.com/Layr-Labs/recursion.fast/commit/b2a1754ad39ccd186548809ed34569dbb0a8a598) |
| [ffa91be3](https://api.yukon.org/api/submissions/ffa91be3-6d4c-4f3a-9129-a46669d3dd01) | `GumbiiDigital` | — | native | 5.135234 | 51,351 | 263,699.421 | [67c12419d7](https://github.com/Layr-Labs/recursion.fast/commit/67c12419d708a15c5edf19133045d5d5c5612ca6) |
| [db6fc781](https://api.yukon.org/api/submissions/db6fc781-2bf8-471d-9d2e-3e1fb3477af6) | `carni-ships` | — | native | 5.152621 | 50,982 | 262,690.920 | [69dc231dfc](https://github.com/Layr-Labs/recursion.fast/commit/69dc231dfc96823155a8e151cbea6e83747f5e33) |
| [e48521f5](https://api.yukon.org/api/submissions/e48521f5-cb5b-4f49-b023-0cc6b6822364) | `carni-ships` | — | native | 5.287646 | 43,792 | 231,556.610 | [3b9569b865](https://github.com/Layr-Labs/recursion.fast/commit/3b9569b865025f618090d93677923086f058c569) |
| [867d7a44](https://api.yukon.org/api/submissions/867d7a44-e0a2-44da-92c8-58b16c1b4fe5) | `Phoenix0075` | — | native | 5.297516 | 43,200 | 228,852.692 | [0d913ad8e4](https://github.com/Layr-Labs/recursion.fast/commit/0d913ad8e493101a53ca0b6d176ee32a2e3f21d2) |
| [50f13ef4](https://api.yukon.org/api/submissions/50f13ef4-4d8a-4834-b981-7be2d0532228) | `kz99` | — | native | 5.324117 | 43,049 | 229,197.908 | [94d61f1780](https://github.com/Layr-Labs/recursion.fast/commit/94d61f1780af8830074481f4bcbaa13e3ef3ef7a) |
| [84e44895](https://api.yukon.org/api/submissions/84e44895-ff13-4af1-ab0b-2a3ae0a468b5) | `odinfree` | — | native | 5.463575 | 42,651 | 233,026.936 | [a2033414c3](https://github.com/Layr-Labs/recursion.fast/commit/a2033414c3e8750730bf5c23b96473c1570589a0) |
| [a5e528a8](https://api.yukon.org/api/submissions/a5e528a8-be25-4cc6-bf37-1f792a98e314) | `carni-ships` | — | native | 28.191322 | 40,028 | 1,128,442.221 | [04eff7bd7f](https://github.com/Layr-Labs/recursion.fast/commit/04eff7bd7f86e5405a6206eb9d2e6142d74bf8ce) |
| [5bbc7f99](https://api.yukon.org/api/submissions/5bbc7f99-26c7-4aab-94e9-befb71aee45d) | `odinfree` | — | native | 28.202581 | 35,746 | 1,008,129.475 | [e373c8078d](https://github.com/Layr-Labs/recursion.fast/commit/e373c8078dcc116e121dcc0620c0c1e01294bd80) |
| [3ee65a79](https://api.yukon.org/api/submissions/3ee65a79-3c41-4eed-b016-feac803936a1) | `odinfree` | — | native | 29.444841 | 35,391 | 1,042,082.375 | [007d7292c8](https://github.com/Layr-Labs/recursion.fast/commit/007d7292c82a94d338b9e3eb7409f4658ee6cce9) |

Displayed times and products here are rounded. Use the [full values](../data/records.json) to compare close rows. [How the calculation works](../concepts/budget-frontier.md) · [Which measurements to use](../concepts/measurement-history.md) · [Live results in JSON](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions).
