---
id: changes-017
title: "A new Final product minimum and a smaller Maximum proof"
role: overview
status: verified
cites: []
submissions: [0640bca2-fabc-4d0d-97ee-b967ee55e746, 084c2a3e-db76-491c-941d-b6d7cb378d87, 1f4dad60-33eb-4cc4-93f5-44398c8d23ea, 29dc5c2e-d02a-4000-b63c-147a2b12ccc3, 3a1ff80e-3856-4eb0-a042-d5614c4cea49, 3ee65a79-3c41-4eed-b016-feac803936a1, 404b8f00-7d58-4272-96c8-fcc48a80e887, 4972ed57-a60f-4514-b186-6f0b0e7d7448, 57e49550-0614-4fbb-8989-a9af792bd92f, 64ba4eea-4dd2-4568-a2a2-e1b29252b1fb, 667abf52-66e7-4a2e-a1af-d88c85f3755d, 6bcae4b0-217e-47fa-b84d-43cce8473632, 76b33046-7fe6-4f12-af52-6c1fb78f70c4, 805893be-be5f-48bc-9593-34c7de610394, 867d7a44-e0a2-44da-92c8-58b16c1b4fe5, 8c6c2a3c-b3c3-4b9a-b9f0-6765f13df80c, 902e8c24-9920-4ded-ae96-0d81335a2bea, 9fb1d73c-a74d-40f0-b271-1583c511c52b, c0703a30-9b1e-4dca-b27c-f4b1d2287fb1, c9c7b8b8-05cb-4dd7-90a0-07cf988134ab, d2f037d0-54dd-4183-b63f-42f07550562c, d897d04c-8dcc-458b-9783-05b390887981, db151e79-6479-4f37-ab54-3c32b78353f8, db6fc781-2bf8-471d-9d2e-3e1fb3477af6, e48521f5-cb5b-4f49-b023-0cc6b6822364, e629750f-d8d1-4344-8466-961062740221, f89ea8bb-e3ee-48d8-af06-3ee2677d8818, ffa91be3-6d4c-4f3a-9129-a46669d3dd01]
relations:
  - { rel: related, target: overview/changes-023.md }
---

# A new Final product minimum and a smaller Maximum proof

[Recursion.fast · 023](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/023/)

**Historical comparison for [017](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-017/overview/changes-017.md).** Results and limits below refer to that edition. Local case links open updated accounts. [Compare 023 with 022](changes-023.md).

Submissions created before **2026-12-29T14:05:01Z**. Statuses read through **2026-12-29T14:13:29Z**. Later submissions belong to a later edition. Compare [016](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-016) with this edition. The cutoff applies to filing time. Statuses reflect the later observation.

**Final has a new lowest product.** odinfree’s [`0640bca2`](../submissions/0640bca2.md) uses 334 more charged bytes than Phoenix0075’s [`867d7a44`](../submissions/867d7a44.md) and took about 160.502 ms less. The product fell from 228,852.692 to 223,634.781 s·B. Its last proof used 43,534 bytes but its largest used 281,976. Do not carry that 43,534-byte figure over to Maximum.

For the smallest Final proof, odinfree’s [`3ee65a79`](../submissions/3ee65a79.md) still sets the lower limit. It fits at [35,391 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=final&bytes=35391&origin=all) and stays fastest through 35,745. No accepted result on Final fits at 35,390.

**Maximum has a new smallest proof by peak size.** carni-ships’ [`902e8c24`](../submissions/902e8c24.md) reached 95,601 bytes, 18 below the previous minimum. Its last proof used only 95,235. A limit of [95,600 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=95600&origin=all) still excludes every measured peak. At 95,673, [`805893be`](../submissions/805893be.md) takes over. These are observed results. The next submission can change them.

## Twelve ranges with a different fastest result

| Track | Limit in bytes, inclusive | Fastest in 016 | Fastest in 017 | Seconds in 017 | Time saved in ms |
|---|---:|---|---|---:|---:|
| Final | [43,534–43,791](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=final&bytes=43534&origin=all) | Phoenix0075 · [867d7a44](../submissions/867d7a44.md) | odinfree · [0640bca2](../submissions/0640bca2.md) | 5.137014 | 160.502 |
| Final | [43,792–50,981](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=final&bytes=43792&origin=all) | carni-ships · [e48521f5](../submissions/e48521f5.md) | odinfree · [0640bca2](../submissions/0640bca2.md) | 5.137014 | 150.632 |
| Final | [50,982–51,350](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=final&bytes=50982&origin=all) | carni-ships · [db6fc781](../submissions/db6fc781.md) | odinfree · [0640bca2](../submissions/0640bca2.md) | 5.137014 | 15.607 |
| Final | [324,408 or more](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=final&bytes=324408&origin=all) | carni-ships · [c9c7b8b8](../submissions/c9c7b8b8.md) | odinfree · [64ba4eea](../submissions/64ba4eea.md) | 4.202829 | 132.497 |
| Maximum | [95,601–95,618](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=95601&origin=all) | No fit | carni-ships · [902e8c24](../submissions/902e8c24.md) | 48.239282 | — |
| Maximum | [95,619–95,672](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=95619&origin=all) | GumbiiDigital · [db151e79](../submissions/db151e79.md) | carni-ships · [902e8c24](../submissions/902e8c24.md) | 48.239282 | 279.285 |
| Maximum | [145,691–145,691](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=145691&origin=all) | carni-ships · [f89ea8bb](../submissions/f89ea8bb.md) | odinfree · [4972ed57](../submissions/4972ed57.md) | 4.406479 | 65.951 |
| Maximum | [145,692–145,715](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=145692&origin=all) | carni-ships · [c0703a30](../submissions/c0703a30.md) | odinfree · [4972ed57](../submissions/4972ed57.md) | 4.406479 | 62.121 |
| Maximum | [145,716–145,809](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=145716&origin=all) | GumbiiDigital · [6bcae4b0](../submissions/6bcae4b0.md) | odinfree · [4972ed57](../submissions/4972ed57.md) | 4.406479 | 61.845 |
| Maximum | [145,810–145,895](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=145810&origin=all) | carni-ships · [57e49550](../submissions/57e49550.md) | odinfree · [4972ed57](../submissions/4972ed57.md) | 4.406479 | 60.828 |
| Maximum | [145,896–145,939](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=145896&origin=all) | odinfree · [d2f037d0](../submissions/d2f037d0.md) | odinfree · [4972ed57](../submissions/4972ed57.md) | 4.406479 | 0.147 |
| Maximum | [324,408 or more](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=324408&origin=all) | carni-ships · [3a1ff80e](../submissions/3a1ff80e.md) | odinfree · [404b8f00](../submissions/404b8f00.md) | 4.202337 | 129.413 |

Times are seconds. Savings compare the two recorded times in milliseconds using the unrounded vectors. The first Maximum row has no prior observation to subtract. A single recorded difference does not predict a repeatable speedup.

- **Final at 50,982 bytes.** In 016, adding one byte at 50,981 admitted [`db6fc781`](../submissions/db6fc781.md) and reduced time. In 017, [`0640bca2`](../submissions/0640bca2.md) is faster at both limits. Its range covers 7,817 integer budgets. At [51,351 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=final&bytes=51351&origin=all) GumbiiDigital’s [`ffa91be3`](../submissions/ffa91be3.md) is faster by about 1.780 ms.
- **Maximum at 145,691 bytes.** The last proof for [`4972ed57`](../submissions/4972ed57.md) used 145,406 bytes. The peak adds 285. The comparison changes at 145,691 and holds for 249 limits through 145,939. The margin over [`d2f037d0`](../submissions/d2f037d0.md) in the last 44 limits is just 0.147 ms. At 145,940 the unchanged lowest product, [`1f4dad60`](../submissions/1f4dad60.md), also gives the faster time.
- **At 324,408 bytes and above**, [`64ba4eea`](../submissions/64ba4eea.md) on Final and [`404b8f00`](../submissions/404b8f00.md) on Maximum have the shortest times. Neither is the product minimum. Compare each with its own track. The Maximum filing names the Final one in a pending declaration. The two observations do not establish independent replication.

## All 13 additions in filing order

| Filed UTC | Submission | Credit | Track | Status | Seconds | Charged bytes | On frontier | Proposed links pending |
|---|---|---|---|---|---:|---:|---|---:|
| 2026-12-29 08:10 | [667abf52](https://api.yukon.org/api/submissions/667abf52-66e7-4a2e-a1af-d88c85f3755d) | carni-ships | Final | rejected | — | — | — | 1 |
| 2026-12-29 08:43 | [76b33046](https://api.yukon.org/api/submissions/76b33046-7fe6-4f12-af52-6c1fb78f70c4) | carni-ships | Final | rejected | — | — | — | 1 |
| 2026-12-29 08:48 | [`8c6c2a3c`](../submissions/8c6c2a3c.md) | odinfree | Maximum | accepted | 4.236026 | 324,408 | No | 3 |
| 2026-12-29 08:48 | [`64ba4eea`](../submissions/64ba4eea.md) | odinfree | Final | accepted | 4.202829 | 324,408 | Yes | 4 |
| 2026-12-29 09:14 | [`902e8c24`](../submissions/902e8c24.md) | carni-ships | Maximum | accepted | 48.239282 | 95,601 | Yes | 1 |
| 2026-12-29 09:17 | [29dc5c2e](https://api.yukon.org/api/submissions/29dc5c2e-d02a-4000-b63c-147a2b12ccc3) | carni-ships | Final | rejected | — | — | — | 1 |
| 2026-12-29 09:48 | [`084c2a3e`](../submissions/084c2a3e.md) | carni-ships | Final | accepted | 4.236139 | 324,408 | No | 1 |
| 2026-12-29 10:38 | [`e629750f`](../submissions/e629750f.md) | carni-ships | Maximum | accepted | 4.217674 | 324,408 | No | 1 |
| 2026-12-29 10:59 | [`4972ed57`](../submissions/4972ed57.md) | odinfree | Maximum | accepted | 4.406479 | 145,691 | Yes | 4 |
| 2026-12-29 11:02 | [`9fb1d73c`](../submissions/9fb1d73c.md) | odinfree | Final | accepted | 5.282418 | 43,767 | No | 3 |
| 2026-12-29 11:44 | [`d897d04c`](../submissions/d897d04c.md) | odinfree | Maximum | accepted | 4.431014 | 145,906 | No | 4 |
| 2026-12-29 12:24 | [`0640bca2`](../submissions/0640bca2.md) | odinfree | Final | accepted | 5.137014 | 43,534 | Yes | 20 |
| 2026-12-29 12:30 | [`404b8f00`](../submissions/404b8f00.md) | odinfree | Maximum | accepted | 4.202337 | 324,408 | Yes | 4 |

Ten were accepted. All ten are native. Five enter the boundary. Nine earlier IDs move off it. The full boundaries have 15 Final and 39 Maximum IDs. The same twelve ranges change when comparing only native results. No attested choice changed.

**Credit and negative evidence.** All 13 attribution records were readable, including the three rejections. They show 48 pending additions naming 29 distinct submissions and no verified parent. carni-ships’ three [build rejections](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-017/negatives/outcome-rejected-build.md) each name the same proposed predecessor. No time or size was established for those attempts. Check the build result before comparing measurements.

An older failure has a different lesson. Phoenix0075’s [d4a97f5c](https://api.yukon.org/api/submissions/d4a97f5c-b82f-4497-95af-fd035480d18f) has a public archive-path message, no run reference and no verified job step. The [failure table](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-017/negatives/outcome-failed-unknown.md) separates the intake issue from the missing step. Check the editable directory in the [Final contract](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3). The [outcome register](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-017/negatives/README.md) covers all 181 submissions outside the accepted set.

## How to reproduce

Compare the [016 records](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-016/data/records.json) with [the 017 records](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-017/data/records.json). Filter accepted rows by track and evidence origin before selecting. Sort the union of charged sizes. At each size take all IDs with minimum prover time among those that fit. The answer holds up to the next distinct size, exclusive. Merge adjacent intervals only if both answers agree across the join. Report intervals where the two editions disagree. For the product, compare the full score in each vector instead.

[Signed history and the 005 limitation](../COMMONS.md).
