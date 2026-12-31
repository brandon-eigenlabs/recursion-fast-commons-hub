---
id: changes-010
title: "A 37,811-byte Final proof and a one-byte switch on Maximum"
role: overview
status: verified
cites: []
submissions: [05ee54a9-5870-4490-9a37-0002e06b8072, 254e3548-05e5-42e8-99af-9e6b85edebd7, 29201d33-843d-4157-bcc9-b6e45d0f55dc, 4c3388c0-02f3-4c52-aa2a-944e2b6b83c1, 543b99d5-5e8f-4732-9268-bcd735d7674c, 59050f30-1517-429f-8f3e-50b8303e4ec6, 6850ede6-566d-4b9e-96e4-fb899539b681, 9a11b28e-501e-4e11-9559-17229e754deb, 9da70bf0-0c65-43cc-b282-7e3bd1eaca31, a023c1e4-af3d-4c92-b8dd-9d23461653ab, a8d4a08f-7e9f-4995-8b4f-3462c1851188, c2d00cb6-5a3e-41be-a595-6c8c0830cb00, cccb9d2a-59f7-4d1b-8e7b-451edca69ee0, d502741b-167a-4581-9172-3eec6cb7cbd1, db6fc781-2bf8-471d-9d2e-3e1fb3477af6, e021623f-9abc-45dc-8ae0-5b49552c5919, e3d5ddc9-e751-4961-991e-d64f3d734e39, e6b1fa67-341f-4965-9ce5-675edbe002ce, edc07871-5133-4494-a365-496e9ba547b8, f89ea8bb-e3ee-48d8-af06-3ee2677d8818, fa775574-c4e9-46cc-a011-4a7c6e20cf0e, fba71761-6d79-4c02-970f-073aabc52ad2, ffa91be3-6d4c-4f3a-9129-a46669d3dd01]
relations:
  - { rel: related, target: overview/changes-025.md }
---

# A 37,811-byte Final proof and a one-byte switch on Maximum

[Recursion.fast · 025](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/)

**Historical comparison for [010](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-010/overview/changes-010.md).** Results and limits below refer to that edition. Local case links open updated accounts. [Compare 025 with 024](changes-025.md).

Submissions created before **2026-12-27T02:00:00Z**. Statuses read through **2026-12-27T02:19:51Z**. Later submissions belong to a later edition.

Four of 14 new acceptances change the fastest fit across six ranges. Compare the [009 records](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-009/data/records.json) with [010](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-010/data/records.json). The last column subtracts the new run time from the old one before rounding. Individual measurements cannot establish a repeatable speedup.

| Track | Limit in bytes, inclusive | Fastest in 009 | Fastest in 010 | Seconds in 010 | Difference in ms |
|---|---:|---|---|---:|---:|
| Final | [37,811–39,159](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=final&bytes=37811&origin=all) | No fit | carni-ships · [edc07871](../submissions/edc07871.md) | 30.087576 | — |
| Final | [39,160–39,164](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=final&bytes=39160&origin=all) | GumbiiDigital · [fa775574](../submissions/fa775574.md) | carni-ships · [edc07871](../submissions/edc07871.md) | 30.087576 | 102.097 |
| Final | [51,351–51,847](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=final&bytes=51351&origin=all) | carni-ships · [db6fc781](../submissions/db6fc781.md) | GumbiiDigital · [ffa91be3](../submissions/ffa91be3.md) | 5.135234 | 17.387 |
| Maximum | [144,131](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=maximum&bytes=144131&origin=all) | carni-ships · [254e3548](../submissions/254e3548.md) | newjordan · [543b99d5](../submissions/543b99d5.md) | 5.175730 | 577.114 |
| Maximum | [144,132–144,355](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=maximum&bytes=144132&origin=all) | carni-ships · [05ee54a9](../submissions/05ee54a9.md) | newjordan · [543b99d5](../submissions/543b99d5.md) | 5.175730 | 117.336 |
| Maximum | [144,356–144,381](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=maximum&bytes=144356&origin=all) | carni-ships · [05ee54a9](../submissions/05ee54a9.md) | newjordan · [d502741b](../submissions/d502741b.md) | 5.024959 | 268.106 |

## Final · three proofs below the old minimum

At [37,810 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=final&bytes=37810&origin=all) no accepted result fits. At 37,811, carni-ships’ [`edc07871`](../submissions/edc07871.md) fits exactly. Only the last proof counts here. This result has no reported peak. Its size cannot establish a fit on Maximum.

In publication order, [`a023c1e4`](../submissions/a023c1e4.md) at 38,826 bytes, [`e6b1fa67`](../submissions/e6b1fa67.md) at 37,844 and edc07871 all improve on [`fa775574`](../submissions/fa775574.md) in size, time and product. At [39,165](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=final&bytes=39165&origin=all) the old [`e3d5ddc9`](../submissions/e3d5ddc9.md) is faster again. Its margin is only 1.916 ms.

## Final · fastest or lowest product?

At [51,350](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=final&bytes=51350&origin=all), [`db6fc781`](../submissions/db6fc781.md) wins on both. One extra byte admits [`ffa91be3`](../submissions/ffa91be3.md). Its run takes 17.387 ms less, but its proof uses 369 more bytes. The product rises from 262,690.920 to 263,699.421 s·B. Both report a peak of 281,976 bytes. At [51,848](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=final&bytes=51848&origin=all) [`c2d00cb6`](../submissions/c2d00cb6.md) wins on time. Neither [`9a11b28e`](../submissions/9a11b28e.md) nor [`9da70bf0`](../submissions/9da70bf0.md) beats db6fc781 on any of the three coordinates.

## Maximum · why a single byte gets its own row

At [144,130 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=maximum&bytes=144130&origin=all) [`254e3548`](../submissions/254e3548.md) still wins. At exactly 144,131, two new peaks fit. [`543b99d5`](../submissions/543b99d5.md) records 91.800 ms less than [`29201d33`](../submissions/29201d33.md) at that same size. The difference against 009 shrinks at 144,132 because [`05ee54a9`](../submissions/05ee54a9.md) then qualified in 009.

At [144,356 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=maximum&bytes=144356&origin=all) [`d502741b`](../submissions/d502741b.md) takes over for 26 byte limits. At [144,382](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=maximum&bytes=144382&origin=all), [`e021623f`](../submissions/e021623f.md) is faster again. The other five new Maximum results all have larger peaks and longer times than [`f89ea8bb`](../submissions/f89ea8bb.md). The lowest Maximum product still belongs to [`a8d4a08f`](../submissions/a8d4a08f.md).

## All 14 additions

| Track | Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---|---:|---:|---:|---|
| Maximum | [4c3388c0](https://api.yukon.org/api/submissions/4c3388c0-02f3-4c52-aa2a-944e2b6b83c1) | `newjordan` | — | native | 4.485454 | 146,124 | 655,432.476 | [7dec09df05](https://github.com/Layr-Labs/recursion.fast/commit/7dec09df056fb1fe7f81f8dcef04578655124291) |
| Maximum | [d502741b](https://api.yukon.org/api/submissions/d502741b-167a-4581-9172-3eec6cb7cbd1) | `newjordan` | — | native | 5.024959 | 144,356 | 725,383.049 | [fbc58ed393](https://github.com/Layr-Labs/recursion.fast/commit/fbc58ed393b4b59e05ab54b4597f498b65219f6e) |
| Final | [ffa91be3](https://api.yukon.org/api/submissions/ffa91be3-6d4c-4f3a-9129-a46669d3dd01) | `GumbiiDigital` | — | native | 5.135234 | 51,351 | 263,699.421 | [67c12419d7](https://github.com/Layr-Labs/recursion.fast/commit/67c12419d708a15c5edf19133045d5d5c5612ca6) |
| Final | [a023c1e4](https://api.yukon.org/api/submissions/a023c1e4-af3d-4c92-b8dd-9d23461653ab) | `carni-ships` | — | native | 30.100388 | 38,826 | 1,168,677.662 | [02e531917a](https://github.com/Layr-Labs/recursion.fast/commit/02e531917a901c60d56ae856dcee6c18dd720590) |
| Maximum | [59050f30](https://api.yukon.org/api/submissions/59050f30-1517-429f-8f3e-50b8303e4ec6) | `carni-ships` | — | native | 4.491068 | 146,132 | 656,288.713 | [64b13462d7](https://github.com/Layr-Labs/recursion.fast/commit/64b13462d7f070e51094b73bb27ee56b1cd42de6) |
| Final | [e6b1fa67](https://api.yukon.org/api/submissions/e6b1fa67-341f-4965-9ce5-675edbe002ce) | `zkfriendly` | — | native | 30.113209 | 37,844 | 1,139,604.272 | [ad8a685395](https://github.com/Layr-Labs/recursion.fast/commit/ad8a6853956c87ed172ce11de53be97129289d79) |
| Maximum | [cccb9d2a](https://api.yukon.org/api/submissions/cccb9d2a-59f7-4d1b-8e7b-451edca69ee0) | `GumbiiDigital` | — | native | 4.480000 | 145,686 | 652,673.325 | [12607bf6e4](https://github.com/Layr-Labs/recursion.fast/commit/12607bf6e4084a4a923ff019cbc283637ad4081f) |
| Maximum | [543b99d5](https://api.yukon.org/api/submissions/543b99d5-5e8f-4732-9268-bcd735d7674c) | `newjordan` | — | native | 5.175730 | 144,131 | 745,983.096 | [40a7e23741](https://github.com/Layr-Labs/recursion.fast/commit/40a7e2374145bce57927556b9afb26d7cfc3e7a2) |
| Final | [9da70bf0](https://api.yukon.org/api/submissions/9da70bf0-0c65-43cc-b282-7e3bd1eaca31) | `GumbiiDigital` | — | native | 5.176490 | 51,526 | 266,723.817 | [8596d6ef0e](https://github.com/Layr-Labs/recursion.fast/commit/8596d6ef0e4a6c15663fa642c92362c4a20ea2ef) |
| Maximum | [29201d33](https://api.yukon.org/api/submissions/29201d33-843d-4157-bcc9-b6e45d0f55dc) | `newjordan` | — | native | 5.267530 | 144,131 | 759,214.331 | [b40757657d](https://github.com/Layr-Labs/recursion.fast/commit/b40757657de8899bbbe88c77ed4b91dc12fd94e9) |
| Final | [9a11b28e](https://api.yukon.org/api/submissions/9a11b28e-501e-4e11-9559-17229e754deb) | `carni-ships` | — | native | 5.174203 | 51,272 | 265,291.712 | [88cf769e69](https://github.com/Layr-Labs/recursion.fast/commit/88cf769e69a1130fc71e5f21cd40291f8ec18ae3) |
| Maximum | [fba71761](https://api.yukon.org/api/submissions/fba71761-6d79-4c02-970f-073aabc52ad2) | `carni-ships` | — | native | 4.486781 | 146,132 | 655,662.336 | [ec9e9ef1e2](https://github.com/Layr-Labs/recursion.fast/commit/ec9e9ef1e2767873e3f6681c20e26acc4b149364) |
| Maximum | [6850ede6](https://api.yukon.org/api/submissions/6850ede6-566d-4b9e-96e4-fb899539b681) | `GumbiiDigital` | — | native | 4.506791 | 145,994 | 657,964.449 | [8bb0e34966](https://github.com/Layr-Labs/recursion.fast/commit/8bb0e34966262fa17ee1dd38049643ed321f3b7a) |
| Final | [edc07871](https://api.yukon.org/api/submissions/edc07871-5133-4494-a365-496e9ba547b8) | `carni-ships` | — | native | 30.087576 | 37,811 | 1,137,641.324 | [d55138d56b](https://github.com/Layr-Labs/recursion.fast/commit/d55138d56ba7bdd2d4f0c13ab3ee9578292d75b9) |

All 14 are native acceptances with matching submitted and evaluated revisions. None carries a promotion status or a verified parent. The 91 proposed additions to their dependencies remain pending. For example, edc07871 names zkfriendly’s e6b1fa67, which names GumbiiDigital’s fa775574. This documents credit. It does not establish independent replication or verified reuse. The [outcome register](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-010/negatives/README.md) has no additions.

## Reproduce the ranges

For each track, combine the distinct charged sizes from both editions. At each size, take the lowest unrounded prover time among accepted results that fit in each edition. The eligible set stays fixed until the next size. Include the interval after the largest size. Merge adjacent changes only when the same old and new entries win. Repeat for native and attested measurements separately. The native filter gives the same six changes. The attested filter gives none.

[Previous comparison](changes-009.md) · [Source and attribution checks](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-010/COMMONS.md)

[Signed history and the 005 limitation](../COMMONS.md).
