---
id: final
title: "Final proof size · 26 tradeoffs"
role: overview
status: verified
cites: [kung1975]
submissions: [db6fc781-2bf8-471d-9d2e-3e1fb3477af6, f077c80f-013b-4192-9cdd-d5ca0a939932, fa775574-c4e9-46cc-a011-4a7c6e20cf0e]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: related, target: concepts/budget-frontier.md }
---

# Final proof size · 26 tradeoffs

[Recursion.fast · 008](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/008/)

Submissions created before **2026-12-26T14:00:00Z**. Statuses read through **2026-12-26T14:28:36Z**. Later submissions belong to a later edition.

For `final-proof-size`, use the **final proof**. The product, prover time and size all go down for a strict improvement in all three objectives. A point can improve just one and remain useful.

| Question | Case | Seconds | Bytes | Product s·B |
|---|---|---:|---:|---:|
| Lowest product | [`db6fc781`](../submissions/db6fc781.md) | 5.152621 | 50,982 | 262,690.920 |
| Fastest | [`f077c80f`](../submissions/f077c80f.md) | 4.341430 | 324,408 | 1,408,394.604 |
| Smallest | [`fa775574`](../submissions/fa775574.md) | 30.189673 | 39,160 | 1,182,227.594 |

For a tie on size the summary chooses the faster time. For a tie on time it chooses the smaller size. Equal products favor faster time and then smaller size. The full boundary retains all exact ties.

## Full boundary

Of 571 accepted rows, **26** are nondominated. 3 of these use attested scores. Read down from the fastest until the size fits your budget. The first match gives a fastest result. The reader can recompute this list using [native results alone](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/008/?track=final&origin=native), which yields 23 boundary rows.

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [f077c80f](https://api.yukon.org/api/submissions/f077c80f-013b-4192-9cdd-d5ca0a939932) | `carni-ships` | — | native | 4.341430 | 324,408 | 1,408,394.604 | [b411cb7893](https://github.com/Layr-Labs/recursion.fast/commit/b411cb7893b18968559ba1b22b7a9d7060772d21) |
| [89cf82ae](https://api.yukon.org/api/submissions/89cf82ae-62fe-4859-a8c0-306c6d776ae8) | `carni-ships` | — | attested | 4.402035 | 320,000 | 1,408,651.098 | [a651183f16](https://github.com/Layr-Labs/recursion.fast/commit/a651183f16c652b20db9e4fbfb1c0f6885e350e6) |
| [6fc613b7](https://api.yukon.org/api/submissions/6fc613b7-6130-478f-ba7f-f0b8cb9a7af2) | `carni-ships` | — | native | 4.464159 | 281,976 | 1,258,785.638 | [b89c5ffa9e](https://github.com/Layr-Labs/recursion.fast/commit/b89c5ffa9e87c940a52c57af010fe65256a9887c) |
| [4546019b](https://api.yukon.org/api/submissions/4546019b-814a-4300-8777-a9e095372f6d) | `carni-ships` | — | attested | 4.857645 | 105,696 | 513,433.602 | [d74e89efc1](https://github.com/Layr-Labs/recursion.fast/commit/d74e89efc1374c1232fac81750380ea7563b51cb) |
| [d312f71a](https://api.yukon.org/api/submissions/d312f71a-a489-4c12-bb5b-6474723bbd84) | `carni-ships` | — | attested | 5.016122 | 101,210 | 507,681.735 | [b4bd58e7dc](https://github.com/Layr-Labs/recursion.fast/commit/b4bd58e7dc3e95af3afd089d74a8abc81447d647) |
| [f458c70f](https://api.yukon.org/api/submissions/f458c70f-f15e-4fef-b158-606b65fc86b0) | `carni-ships` | — | native | 5.107560 | 57,188 | 292,091.151 | [f7f8db2568](https://github.com/Layr-Labs/recursion.fast/commit/f7f8db2568befc4cd9e1766529b8cec8409f9d73) |
| [c2d00cb6](https://api.yukon.org/api/submissions/c2d00cb6-5a3e-41be-a595-6c8c0830cb00) | `carni-ships` | — | native | 5.133469 | 51,848 | 266,160.123 | [b2a1754ad3](https://github.com/Layr-Labs/recursion.fast/commit/b2a1754ad39ccd186548809ed34569dbb0a8a598) |
| [db6fc781](https://api.yukon.org/api/submissions/db6fc781-2bf8-471d-9d2e-3e1fb3477af6) | `carni-ships` | — | native | 5.152621 | 50,982 | 262,690.920 | [69dc231dfc](https://github.com/Layr-Labs/recursion.fast/commit/69dc231dfc96823155a8e151cbea6e83747f5e33) |
| [c988bfa4](https://api.yukon.org/api/submissions/c988bfa4-9ec6-448d-8018-ddfeca20258e) | `carni-ships` | — | native | 10.086641 | 48,914 | 493,377.972 | [20556eb84b](https://github.com/Layr-Labs/recursion.fast/commit/20556eb84b09d673446ff72c0eca16d8ad0f46dc) |
| [0c61a0a5](https://api.yukon.org/api/submissions/0c61a0a5-61d3-4b77-b06e-61def1fa0579) | `carni-ships` | — | native | 10.093552 | 48,690 | 491,455.045 | [9833585398](https://github.com/Layr-Labs/recursion.fast/commit/9833585398a7ffeff1e0fef8bcae6867bc9660db) |
| [941f0e95](https://api.yukon.org/api/submissions/941f0e95-16c5-4203-bc19-72f579f56c88) | `carni-ships` | — | native | 10.160488 | 48,434 | 492,113.063 | [def40a9840](https://github.com/Layr-Labs/recursion.fast/commit/def40a98401c776f4d1fd64f46f9bd0721a6565c) |
| [fdac5943](https://api.yukon.org/api/submissions/fdac5943-f88c-4c82-b737-10787c406b12) | `yudduy` | — | native | 10.173826 | 48,402 | 492,433.536 | [dfe3caafca](https://github.com/Layr-Labs/recursion.fast/commit/dfe3caafca5ea5b68103343ead07a8cdd1c218f3) |
| [4b8a70c9](https://api.yukon.org/api/submissions/4b8a70c9-b2ab-4aa9-97c4-bebb432ec278) | `carni-ships` | — | native | 10.238271 | 47,858 | 489,983.178 | [b607f5c6f6](https://github.com/Layr-Labs/recursion.fast/commit/b607f5c6f652ad75e7c9316b44b3b9485db1ef77) |
| [fca0be94](https://api.yukon.org/api/submissions/fca0be94-b98c-4ef7-bdd3-e57a3370afde) | `carni-ships` | — | native | 14.794027 | 45,714 | 676,294.145 | [440f1a9443](https://github.com/Layr-Labs/recursion.fast/commit/440f1a944387d49ee6c4d15cc9ed84e4bb131549) |
| [51574936](https://api.yukon.org/api/submissions/51574936-99e2-4e9d-bb15-f79f895d2b69) | `carni-ships` | — | native | 14.831183 | 45,554 | 675,619.692 | [75a03fef0e](https://github.com/Layr-Labs/recursion.fast/commit/75a03fef0ef0d49bff74cbba31c0efb98ec13ccb) |
| [fff77d76](https://api.yukon.org/api/submissions/fff77d76-6d8c-44d5-9227-79ac5c66e78e) | `carni-ships` | — | native | 26.359654 | 44,931 | 1,184,365.595 | [a7f9ffce65](https://github.com/Layr-Labs/recursion.fast/commit/a7f9ffce65d812dfb0a53c262be6a0ed4c892207) |
| [009faad6](https://api.yukon.org/api/submissions/009faad6-3055-4212-87d2-0d58e432a110) | `carni-ships` | — | native | 27.296880 | 43,861 | 1,197,268.460 | [e8001934e4](https://github.com/Layr-Labs/recursion.fast/commit/e8001934e4f23823c50f531f3b7a28330438d8b3) |
| [efc4c002](https://api.yukon.org/api/submissions/efc4c002-1416-49b8-ab1b-4fd8a675dce9) | `carni-ships` | — | native | 27.302447 | 43,437 | 1,185,936.399 | [c2e2857705](https://github.com/Layr-Labs/recursion.fast/commit/c2e285770541cc93266988fd5ebce2038f9111e4) |
| [16c0d566](https://api.yukon.org/api/submissions/16c0d566-533e-48e0-bf04-e8d270404629) | `carni-ships` | — | native | 27.322009 | 42,962 | 1,173,808.150 | [3d5fe989c2](https://github.com/Layr-Labs/recursion.fast/commit/3d5fe989c2159f939bc541fa3b2b76c8071b9ed9) |
| [587bfa6e](https://api.yukon.org/api/submissions/587bfa6e-175d-420e-baa3-8ff41fe8f866) | `carni-ships` | — | native | 27.367426 | 42,846 | 1,172,584.749 | [34aaa46c42](https://github.com/Layr-Labs/recursion.fast/commit/34aaa46c42080a6fbc36a780448698c04975be1e) |
| [a5e528a8](https://api.yukon.org/api/submissions/a5e528a8-be25-4cc6-bf37-1f792a98e314) | `carni-ships` | — | native | 28.191322 | 40,028 | 1,128,442.221 | [04eff7bd7f](https://github.com/Layr-Labs/recursion.fast/commit/04eff7bd7f86e5405a6206eb9d2e6142d74bf8ce) |
| [fdec5eea](https://api.yukon.org/api/submissions/fdec5eea-9ed4-4ccb-a120-6bf85b84caf7) | `carni-ships` | — | native | 28.564449 | 39,562 | 1,130,066.722 | [5f83dc4a43](https://github.com/Layr-Labs/recursion.fast/commit/5f83dc4a4376d46d2ae30f3c3fd7d15c9bad3f7a) |
| [8be9866f](https://api.yukon.org/api/submissions/8be9866f-83f6-4930-b587-eef72eca807e) | `carni-ships` | — | native | 28.841882 | 39,558 | 1,140,927.152 | [f9746cc311](https://github.com/Layr-Labs/recursion.fast/commit/f9746cc311cfba5fa3313381e6e49c005c6c6041) |
| [e2a865ba](https://api.yukon.org/api/submissions/e2a865ba-eb8f-4f57-a530-bf8c730b6e78) | `carni-ships` | — | native | 30.067712 | 39,297 | 1,181,570.862 | [3e26b93a7f](https://github.com/Layr-Labs/recursion.fast/commit/3e26b93a7fa4318564753361d9c38f54466cc43c) |
| [e3d5ddc9](https://api.yukon.org/api/submissions/e3d5ddc9-e751-4961-991e-d64f3d734e39) | `carni-ships` | — | native | 30.085660 | 39,165 | 1,178,304.860 | [356b42fbc9](https://github.com/Layr-Labs/recursion.fast/commit/356b42fbc9fc905d4f490e0d641800ce72a41e3e) |
| [fa775574](https://api.yukon.org/api/submissions/fa775574-c4e9-46cc-a011-4a7c6e20cf0e) | `GumbiiDigital` | — | native | 30.189673 | 39,160 | 1,182,227.594 | [ac56026f3f](https://github.com/Layr-Labs/recursion.fast/commit/ac56026f3f138f0145d9c23ffe6aa291f2efd0c2) |

Displayed times and products here are rounded. Use the [full values](../data/records.json) to compare close rows. [How the calculation works](../concepts/budget-frontier.md) · [Which measurements to use](../concepts/measurement-history.md) · [Live results in JSON](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions).
