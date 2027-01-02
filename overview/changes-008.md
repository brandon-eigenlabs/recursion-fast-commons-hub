---
id: changes-008
title: "Where does a tighter budget change the choice?"
role: overview
status: verified
cites: []
submissions: [2a186eb0-4b19-4b4a-a813-cadb4fd94700, 4a6b5bf6-8fa3-4750-b37e-49fbecba0ed5, a89c17c3-c1d4-44a9-b8f5-07827422819e, aa50fc02-6180-4815-8bc1-d1594c16c5f4, e2a865ba-eb8f-4f57-a530-bf8c730b6e78, e3d5ddc9-e751-4961-991e-d64f3d734e39, fa775574-c4e9-46cc-a011-4a7c6e20cf0e]
relations:
  - { rel: related, target: overview/changes-032.md }
---

# Where does a tighter budget change the choice?

[Recursion.fast · 032](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/)

**Historical comparison for [008](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-008/overview/changes-008.md).** Results and limits below refer to that edition. Local case links open updated accounts. [Compare 032 with 031](changes-032.md).

Submissions created before **2026-12-26T14:00:00Z**. Statuses read through **2026-12-26T14:28:36Z**. Later submissions belong to a later edition.

Two of the three new native acceptances change the shortest recorded time under a byte limit. Both product leaders held. The table compares [007](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-007/data/records.json) and [008](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-008/data/records.json) using each track’s charged size. Times are rounded for display. A difference between individual runs does not establish a repeatable speedup.

| Track | Byte limit, inclusive | Fastest in 007 | Fastest in 008 | Seconds in 008 | Time saved in ms |
|---|---:|---|---|---:|---:|
| Final | [39,165–39,296](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/008/?track=final&bytes=39165&origin=all) | GumbiiDigital · [fa775574](../submissions/fa775574.md) | carni-ships · [e3d5ddc9](../submissions/e3d5ddc9.md) | 30.085660 | 104.013 |
| Maximum | [95,984–96,311](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/008/?track=maximum&bytes=95984&origin=all) | GumbiiDigital · [aa50fc02](../submissions/aa50fc02.md) | carni-ships · [2a186eb0](../submissions/2a186eb0.md) | 38.438484 | 154.253 |

## Final · the smaller proof still has a use

No accepted proof fits below 39,160 bytes. At limits from 39,160 through 39,164, GumbiiDigital’s [`fa775574`](../submissions/fa775574.md) is still fastest. carni-ships’ [`e3d5ddc9`](../submissions/e3d5ddc9.md) uses five more bytes and records 104.013 ms less. Neither row reports a peak. Only the last proof counts here.

At [39,297 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/008/?track=final&bytes=39297&origin=all) carni-ships’ earlier [`e2a865ba`](../submissions/e2a865ba.md) is another 17.948 ms quicker. **The product rises.** If the goal is the smallest product of these two, keep e3d5ddc9 even when the larger row fits.

## Maximum · three results at the minimum peak

For these three Maximum results the last and peak sizes agree at 95,984 bytes. GumbiiDigital’s [`aa50fc02`](../submissions/aa50fc02.md) recorded 38.592738 seconds. On 26 December Yukon published two evaluations for carni-ships at this size. The first, [`a89c17c3`](../submissions/a89c17c3.md), appeared at 08:39:55.064 UTC and recorded a slower time of 39.246478 seconds. The second, [`2a186eb0`](../submissions/2a186eb0.md), appeared at 09:20:04.888 UTC. Its time and product beat both others. The three evaluated trees differ.

No acceptance fits below that peak. At [96,312 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/008/?track=maximum&bytes=96312&origin=all) carni-ships’ earlier [`4a6b5bf6`](../submissions/4a6b5bf6.md) takes over. A last-proof size alone cannot establish feasibility on this track.

## New acceptances since 007

The three new results span two tracks. **Final** charges the last proof. **Maximum** charges the peak. Compare rows only within the same track.

| Track | Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---|---:|---:|---:|---|
| Maximum | [a89c17c3](https://api.yukon.org/api/submissions/a89c17c3-c1d4-44a9-b8f5-07827422819e) | `carni-ships` | — | native | 39.246478 | 95,984 | 3,767,033.983 | [a1cd98b96f](https://github.com/Layr-Labs/recursion.fast/commit/a1cd98b96f2535fc95f270cb592672119f319cd7) |
| Final | [e3d5ddc9](https://api.yukon.org/api/submissions/e3d5ddc9-e751-4961-991e-d64f3d734e39) | `carni-ships` | — | native | 30.085660 | 39,165 | 1,178,304.860 | [356b42fbc9](https://github.com/Layr-Labs/recursion.fast/commit/356b42fbc9fc905d4f490e0d641800ce72a41e3e) |
| Maximum | [2a186eb0](https://api.yukon.org/api/submissions/2a186eb0-4b19-4b4a-a813-cadb4fd94700) | `carni-ships` | — | native | 38.438484 | 95,984 | 3,689,479.466 | [e90fc8f75c](https://github.com/Layr-Labs/recursion.fast/commit/e90fc8f75c42385b1e33a3b60db6633102f61cf9) |

## How to reproduce the change

For each track, combine the distinct charged sizes from both editions. At each size, take the lowest unrounded prover time among accepted rows that fit in each edition. The eligible set stays fixed until the next size. Include the interval after the largest size. Merge adjacent changes only when the same old and new entries win. Repeat for native and attested measurements separately. The native filter produces the same two changes and the attested filter produces none.

For each new entry the submitted and evaluated revisions match, and Yukon shows no promotion status. Both Maximum entries propose aa50fc02 as a dependency. The Final entry proposes fa775574. All three additions are pending. None has a verified parent. [Earlier comparison](changes-007.md) · [Source and attribution checks](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-008/COMMONS.md)

[Signed history and the 005 limitation](../COMMONS.md).
