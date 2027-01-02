---
id: changes-007
title: "Where does one more byte change the fastest choice?"
role: overview
status: verified
cites: []
submissions: [0187e50b-85f0-47ff-84d8-65fec1698901, 01a36606-eeae-431d-8259-acdd3779eb3d, 069d9b23-75b8-4ac6-ac20-82d3bac02264, 08f36c7d-2c95-4fcf-ad61-bb7563b10ab3, 0c61a0a5-61d3-4b77-b06e-61def1fa0579, 3841ee1b-5a1f-439e-a814-4b8589d5d176, 4a6b5bf6-8fa3-4750-b37e-49fbecba0ed5, 57e49550-0614-4fbb-8989-a9af792bd92f, 5a72b6e9-352f-4f75-a8dc-440e306905e2, 65bf4793-bffe-4943-a147-4fa9bfdfff44, 6bcae4b0-217e-47fa-b84d-43cce8473632, 7ac9f1da-46ea-4879-96c5-bb7f0623f1b9, 941f0e95-16c5-4203-bc19-72f579f56c88, 97bbf442-7770-45a2-8a3e-49a474f8a046, a8d4a08f-7e9f-4995-8b4f-3462c1851188, aa50fc02-6180-4815-8bc1-d1594c16c5f4, c0703a30-9b1e-4dca-b27c-f4b1d2287fb1, e2a865ba-eb8f-4f57-a530-bf8c730b6e78, f89ea8bb-e3ee-48d8-af06-3ee2677d8818, fa775574-c4e9-46cc-a011-4a7c6e20cf0e, fdac5943-f88c-4c82-b737-10787c406b12]
relations:
  - { rel: related, target: overview/changes-030.md }
---

# Where does one more byte change the fastest choice?

[Recursion.fast · 030](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/)

**Historical comparison for [007](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-007/overview/changes-007.md).** Results and limits below refer to that edition. Local case links open updated accounts. [Compare 030 with 029](changes-030.md).

Submissions created before **2026-12-26T08:00:00Z**. Statuses read through **2026-12-26T09:15:45Z**. Later submissions belong to a later edition.

**Five new accepted rows change the fastest fit across seven ranges.** They split into two on Final and three on Maximum. The product winners are unchanged. The comparison uses the accepted [006 rows](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-006/data/records.json) and [007 rows](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-007/data/records.json). A tie on time would favor the smaller proof. The times here are individual observations, rounded for display.

| Track | Limit in bytes, inclusive | 006 | 007 | New time in seconds |
|---|---:|---|---|---:|
| Final | [39,160–39,296](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=final&bytes=39160&origin=all) | No fit | GumbiiDigital · [fa775574](../submissions/fa775574.md) | 30.189673 |
| Final | [48,434–48,689](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=final&bytes=48434&origin=all) | yudduy · [fdac5943](../submissions/fdac5943.md) | carni-ships · [941f0e95](../submissions/941f0e95.md) | 10.160488 |
| Maximum | [95,984–96,311](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=95984&origin=all) | No fit | GumbiiDigital · [aa50fc02](../submissions/aa50fc02.md) | 38.592738 |
| Maximum | [145,558–145,631](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=145558&origin=all) | carni-ships · [0187e50b](../submissions/0187e50b.md) | carni-ships · [f89ea8bb](../submissions/f89ea8bb.md) | 4.472430 |
| Maximum | [145,632–145,690](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=145632&origin=all) | carni-ships · [65bf4793](../submissions/65bf4793.md) | carni-ships · [f89ea8bb](../submissions/f89ea8bb.md) | 4.472430 |
| Maximum | [145,691](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=145691&origin=all) | carni-ships · [069d9b23](../submissions/069d9b23.md) | carni-ships · [f89ea8bb](../submissions/f89ea8bb.md) | 4.472430 |
| Maximum | [145,810–146,131](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=145810&origin=all) | GumbiiDigital · [6bcae4b0](../submissions/6bcae4b0.md) | carni-ships · [57e49550](../submissions/57e49550.md) | 4.467307 |

## Final rewards the last proof

At 39,159 bytes no accepted result fits. At 39,160, GumbiiDigital’s [`fa775574`](../submissions/fa775574.md) is feasible. No peak is reported. At 39,297, carni-ships’ [`e2a865ba`](../submissions/e2a865ba.md) uses 137 more bytes and records about 121.96 ms less.

The other switch starts at 48,434 bytes. carni-ships’ [`941f0e95`](../submissions/941f0e95.md) uses 32 more bytes than yudduy’s [`fdac5943`](../submissions/fdac5943.md) and records about 13.34 ms less. The peak for 941f0e95 is **281,976**. Do not treat it as a 48,434-byte solution to a limit on every step. At 48,690 carni-ships’ [`0c61a0a5`](../submissions/0c61a0a5.md) takes over.

**One rejection has no timing vector.** For GumbiiDigital’s [5a72b6e9](https://api.yukon.org/api/submissions/5a72b6e9-352f-4f75-a8dc-440e306905e2), Yukon reports a step 16 output verification median of 87.680 ms against a 64 ms limit. See [the recorded reason](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-007/negatives/outcome-rejected-output.md). This is a verification limit. It cannot rank prover times. The later 39,160-byte acceptance lists this attempt among its proposed dependencies. The evaluated trees differ. The records establish neither a confirmed dependency nor the cause of the new verdict.

## Maximum rewards a small peak

GumbiiDigital’s [`aa50fc02`](../submissions/aa50fc02.md) reports 95,984 bytes for both the last proof and the peak. At 96,312 bytes two earlier submissions tie on size. carni-ships’ [`4a6b5bf6`](../submissions/4a6b5bf6.md) is faster than GumbiiDigital’s [`01a36606`](../submissions/01a36606.md) and the new smaller row.

For carni-ships’ [`f89ea8bb`](../submissions/f89ea8bb.md), charging the 145,175-byte last proof would admit the row **383 bytes too early**. Use its 145,558-byte peak. It takes over from [`0187e50b`](../submissions/0187e50b.md) and dominates both [`65bf4793`](../submissions/65bf4793.md) and [`069d9b23`](../submissions/069d9b23.md), all submitted by carni-ships. The last of these held the 006 choice for exactly one byte limit, 145,691. At 145,692, [`c0703a30`](../submissions/c0703a30.md) still wins.

At 145,809, GumbiiDigital’s [`6bcae4b0`](../submissions/6bcae4b0.md) records 4.468324 s. One more byte admits carni-ships’ [`57e49550`](../submissions/57e49550.md) at 4.467307 s. Its last proof measures 145,782 bytes, but the peak determines eligibility. The actual difference in charged sizes between the two results is **94 bytes**. The new result records 1.02 ms less, yet its product is higher. At 146,132, carni-ships’ [`a8d4a08f`](../submissions/a8d4a08f.md) has both the shortest eligible time and the lowest product on this track.

## Three other acceptances

All three are carni-ships submissions. Each has an accepted alternative with a lower product, less time and fewer charged bytes. On Final compare [`3841ee1b`](../submissions/3841ee1b.md) with [`0c61a0a5`](../submissions/0c61a0a5.md). On Maximum compare [`97bbf442`](../submissions/97bbf442.md) with [`7ac9f1da`](../submissions/7ac9f1da.md) and [`08f36c7d`](../submissions/08f36c7d.md) with [`f89ea8bb`](../submissions/f89ea8bb.md). Acceptance alone does not put a row on the boundary.

| Track | Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---|---:|---:|---:|---|
| Maximum | [f89ea8bb](https://api.yukon.org/api/submissions/f89ea8bb-e3ee-48d8-af06-3ee2677d8818) | `carni-ships` | — | native | 4.472430 | 145,558 | 650,998.018 | [66221a04f3](https://github.com/Layr-Labs/recursion.fast/commit/66221a04f32e66750f0865a49af1e6cb500924bb) |
| Maximum | [97bbf442](https://api.yukon.org/api/submissions/97bbf442-7770-45a2-8a3e-49a474f8a046) | `carni-ships` | — | native | 4.545083 | 145,181 | 659,859.635 | [14f21b0137](https://github.com/Layr-Labs/recursion.fast/commit/14f21b0137ecb3d6ba694a1504fb625e5bd817c8) |
| Final | [3841ee1b](https://api.yukon.org/api/submissions/3841ee1b-5a1f-439e-a814-4b8589d5d176) | `carni-ships` | — | native | 10.141106 | 49,202 | 498,962.674 | [ceee8479c8](https://github.com/Layr-Labs/recursion.fast/commit/ceee8479c811a39f4f37247a25814bc7ee9524aa) |
| Maximum | [aa50fc02](https://api.yukon.org/api/submissions/aa50fc02-6180-4815-8bc1-d1594c16c5f4) | `GumbiiDigital` | — | native | 38.592738 | 95,984 | 3,704,285.318 | [53702bcc84](https://github.com/Layr-Labs/recursion.fast/commit/53702bcc84128f4022789efb423609f46190b710) |
| Maximum | [08f36c7d](https://api.yukon.org/api/submissions/08f36c7d-2c95-4fcf-ad61-bb7563b10ab3) | `carni-ships` | — | native | 4.482828 | 145,705 | 653,170.465 | [3be21b039e](https://github.com/Layr-Labs/recursion.fast/commit/3be21b039ef0998fdcb962eff993a9e36536a2af) |
| Final | [941f0e95](https://api.yukon.org/api/submissions/941f0e95-16c5-4203-bc19-72f579f56c88) | `carni-ships` | — | native | 10.160488 | 48,434 | 492,113.063 | [def40a9840](https://github.com/Layr-Labs/recursion.fast/commit/def40a98401c776f4d1fd64f46f9bd0721a6565c) |
| Final | [fa775574](https://api.yukon.org/api/submissions/fa775574-c4e9-46cc-a011-4a7c6e20cf0e) | `GumbiiDigital` | — | native | 30.189673 | 39,160 | 1,182,227.594 | [ac56026f3f](https://github.com/Layr-Labs/recursion.fast/commit/ac56026f3f138f0145d9c23ffe6aa291f2efd0c2) |
| Maximum | [57e49550](https://api.yukon.org/api/submissions/57e49550-0614-4fbb-8989-a9af792bd92f) | `carni-ships` | — | native | 4.467307 | 145,810 | 651,378.093 | [d1f96128f3](https://github.com/Layr-Labs/recursion.fast/commit/d1f96128f3b5d781e72bfcec080ada7902af4e7f) |

## Check the comparison

All nine additions use native evaluations. None has a promotion status. Each new acceptance reports the same submitted and evaluated revision for that entry. Across the nine entries the public attribution records show 60 proposed additions and no confirmed dependency. The rejected entry reports an evaluated revision but no public submission commit. Creation determines inclusion. Publication occurred after 08:00 UTC for two covered entries on 26 December, 57e49550 at 08:00:18.336 and fa775574 at 08:02:47.335.

For each track and origin filter, take the union of the two editions’ accepted byte sizes. At each size, compare the shortest prover time among accepted rows that fit, using the unrounded fields in `vector`. Between adjacent sizes the same entries fit. Include the interval above the largest recorded size. Keep the old ID as well as the new one when grouping adjacent limits. Repeat with Native only and Attested only. [Earlier changes](changes-006.md) · [Check the credit and source fields](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-007/COMMONS.md)

[Signed history and the 005 limitation](../COMMONS.md).
