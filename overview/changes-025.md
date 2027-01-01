---
id: changes-025
title: "Twelve ranges with a faster fit"
role: overview
status: verified
cites: []
submissions: [06b7dd78-536d-44e3-b392-fd4836a77ff2, 0c67e9c2-0f60-4b74-b684-066f110558c9, 140b8393-9663-42bc-beef-9fe44f0b676c, 14a232d9-728a-4f8d-91a3-742825d7b25c, 2df930be-95a7-47d2-bc51-0834ffd4b2ea, 30b80ed3-91a8-45d5-9c6b-b5b6b58650a1, 383684f4-af47-4013-be87-204dd6d28288, 3ee65a79-3c41-4eed-b016-feac803936a1, 3f0a02f5-49fe-4ac5-9e10-81db4778bb05, 415d2ac2-cf0a-423e-a127-3e5bdcefc8e2, 4285eff9-c036-4467-9343-4c65e5d089cd, 4439b6b2-b2f6-4c1f-bcb9-6f25ea021b33, 44f15c8d-5ab9-4575-9ee0-77004d9570e9, 475c802b-cb0f-48db-b211-2b020182e88f, 4b896b40-8853-42d8-b45e-1bcbd2909649, 53fa9f86-8544-4f8e-a406-ff70b7d7c0f3, 56d45623-3675-4c8a-897a-3cb9164b9bd3, 5a40d0b7-1dc8-4197-881f-55148bc97e77, 666b1dab-d158-44e2-887f-2c0fb9476d30, 6fc613b7-6130-478f-ba7f-f0b8cb9a7af2, 7045977d-7b83-489a-a9e3-3d69990c8de2, 73cb05e6-543b-445d-baaf-ec3834de334c, 7526fa0f-c66f-4c92-bb90-e7edacedd0d0, 79c50911-c795-469c-83b2-0f4d2bb0d8bc, 8752e226-1a9c-4935-92e2-19c7fec8b704, 92dc8f3d-b4c3-49b8-921f-fbf18be6de2e, 9a6a0066-abca-479f-9533-08e1b0cc6023, 9d0fb5b2-957e-4c1f-a705-dc10f4389e66, a11b984c-1b82-4c58-9375-5c051e2478dd, ba1dc197-90ad-4ae1-af0a-e5c0860e35e4, dff6b441-6c69-4405-9e90-e31b3ba6aeae, e0a4c823-2513-4acb-9ddf-ea7718f47f3e, e501d4cb-4870-48ed-a6ea-01e14c94178a, ee823202-be45-4f68-8dc3-c87039c6807e, f02a6e1f-506a-45a4-86cc-d055a28fdd6f, f2161cf9-5acf-4112-bc0e-13579768dfde, f3281f7b-3fe2-4f57-9992-c2a92f5d6bbe]
relations:
  - { rel: related, target: overview/changes-026.md }
---

# Twelve ranges with a faster fit

[Recursion.fast · 026](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/026/)

**Historical comparison for [025](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-025/overview/changes-025.md).** Results and limits below refer to that edition. Local case links open updated accounts. [Compare 026 with 025](changes-026.md).

Submissions created before **2026-12-31T19:20:00Z**. Statuses read through **2026-12-31T20:17:50Z**. Later submissions belong to a later edition. Of 21 new filings, 19 were accepted. Nine joined the frontier, five on Final and four on Maximum. Both product minima fell. The fastest fitting result changed in seven ranges on Final and five on Maximum.

## Where small changes matter

* **Maximum.** At [145,360 peak bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=145360&origin=all) odinfree’s [`44f15c8d`](../submissions/44f15c8d.md) leads at 4.225541 s. Raise the limit to [145,361](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=145361&origin=all) and carni-ships’ [`f02a6e1f`](../submissions/f02a6e1f.md) fits. Its 4.152549 s is 72.993 ms faster. This is also the lowest product. Counting its last proof of 144,662 bytes would understate the charge by 699 bytes.
* **Final.** Phoenix0075’s [`9d0fb5b2`](../submissions/9d0fb5b2.md) holds the lowest product at 42,827 final bytes. Its 292,680-byte peak does not enter this score. At [43,002 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=final&bytes=43002&origin=all) odinfree’s [`f2161cf9`](../submissions/f2161cf9.md) takes 12.499 ms less. The extra 175 bytes raise the product from 198,334.693480 to 198,607.627251 byte-seconds, about 0.14%. For the fastest fit, switch. For the smaller product, keep the first result.

Compare the [immediate predecessors](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-025/overview/01-evidence.md) by publication time. Relative to **edition 024** itself, the new minima took 69.845 ms less on Final and 152.186 ms less on Maximum. The changes from the intervening records were 24.756 ms and 5.288 ms. All differences use full precision before rounding.

## Every changed range

Each link opens the first limit in an inclusive range. Both origins are in view. The same changes occur when restricted to native filings. The unchanged intervals still matter. For example, on Final at [281,976](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=final&bytes=281976&origin=all) through 292,679 bytes, [`6fc613b7`](../submissions/6fc613b7.md) stays ahead. At [140,000 peak bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=140000&origin=all) ArthurOstapenko’s [`7045977d`](../submissions/7045977d.md) leads on Maximum. Restrict that search to [native](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=140000&origin=native) and odinfree’s [`0c67e9c2`](../submissions/0c67e9c2.md) leads in both editions.

| Track | Charged byte limit | Fastest in 024 | Fastest in 025 |
|---|---:|---|---|
| Final | [42,827–42,996](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=final&bytes=42827&origin=all) | mickeyjoes [`92dc8f3d`](../submissions/92dc8f3d.md) · 4.788654 s | Phoenix0075 [`9d0fb5b2`](../submissions/9d0fb5b2.md) · 4.631067 s |
| Final | [42,997–43,001](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=final&bytes=42997&origin=all) | odinfree [`53fa9f86`](../submissions/53fa9f86.md) · 4.729910 s | Phoenix0075 [`9d0fb5b2`](../submissions/9d0fb5b2.md) · 4.631067 s |
| Final | [43,002–43,146](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=final&bytes=43002&origin=all) | odinfree [`53fa9f86`](../submissions/53fa9f86.md) · 4.729910 s | odinfree [`f2161cf9`](../submissions/f2161cf9.md) · 4.618567 s |
| Final | [43,147–43,484](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=final&bytes=43147&origin=all) | mickeyjoes [`140b8393`](../submissions/140b8393.md) · 4.700911 s | odinfree [`f2161cf9`](../submissions/f2161cf9.md) · 4.618567 s |
| Final | [43,485–281,975](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=final&bytes=43485&origin=all) | mickeyjoes [`140b8393`](../submissions/140b8393.md) · 4.700911 s | mickeyjoes [`2df930be`](../submissions/2df930be.md) · 4.582059 s |
| Final | [292,680–324,407](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=final&bytes=292680&origin=all) | carloshmiranda [`383684f4`](../submissions/383684f4.md) · 4.170305 s | skb93 [`4439b6b2`](../submissions/4439b6b2.md) · 3.917816 s |
| Final | [324,408 and up](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=final&bytes=324408&origin=all) | carni-ships [`8752e226`](../submissions/8752e226.md) · 4.043248 s | odinfree [`79c50911`](../submissions/79c50911.md) · 3.772330 s |
| Maximum | [145,315–145,340](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=145315&origin=all) | carni-ships [`73cb05e6`](../submissions/73cb05e6.md) · 4.304734 s | carni-ships [`e0a4c823`](../submissions/e0a4c823.md) · 4.228307 s |
| Maximum | [145,341–145,360](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=145341&origin=all) | carni-ships [`73cb05e6`](../submissions/73cb05e6.md) · 4.304734 s | odinfree [`44f15c8d`](../submissions/44f15c8d.md) · 4.225541 s |
| Maximum | [145,361–292,679](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=145361&origin=all) | carni-ships [`73cb05e6`](../submissions/73cb05e6.md) · 4.304734 s | carni-ships [`f02a6e1f`](../submissions/f02a6e1f.md) · 4.152549 s |
| Maximum | [292,680–324,407](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=292680&origin=all) | odinfree [`5a40d0b7`](../submissions/5a40d0b7.md) · 4.166143 s | carni-ships [`f02a6e1f`](../submissions/f02a6e1f.md) · 4.152549 s |
| Maximum | [324,408 and up](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=324408&origin=all) | odinfree [`4b896b40`](../submissions/4b896b40.md) · 4.050503 s | odinfree [`dff6b441`](../submissions/dff6b441.md) · 3.721974 s |

The smallest recorded Final charge is [35,391 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=final&bytes=35391&origin=all) for odinfree’s [`3ee65a79`](../submissions/3ee65a79.md). On the other track, [92,903 peak bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=92903&origin=all) still yields no Maximum result. From [92,904](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=92904&origin=all) to 92,967, carni-ships’ [`30b80ed3`](../submissions/30b80ed3.md) is fastest. At [92,968](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=92968&origin=all) the lead returns to [`06b7dd78`](../submissions/06b7dd78.md).

The shortest recorded times now belong to separate filings on each track. These are single measurements. Even the two Maximum filings [`666b1dab`](../submissions/666b1dab.md) and [`3f0a02f5`](../submissions/3f0a02f5.md) by carni-ships with the [same Git tree](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-025/negatives/tree-equality.md) differed by 17.427 ms. This pair does not estimate the noise in any other comparison.

## Which filings entered?

The cutoff applies to **creation time**. The measurements for [`f02a6e1f`](../submissions/f02a6e1f.md), [`f2161cf9`](../submissions/f2161cf9.md) and [`4439b6b2`](../submissions/4439b6b2.md) arrived after the cutoff on filings. All 19 accepted additions are native. The frontiers now hold 13 Final and 34 Maximum results. For [`415d2ac2`](../submissions/415d2ac2.md) the Final charge is 35,841 bytes. Its peak is unknown.

On Maximum, odinfree’s [e501d4cb](https://api.yukon.org/api/submissions/e501d4cb-4870-48ed-a6ea-01e14c94178a) was rejected after a timeout. On Final, carni-ships’ [56d45623](https://api.yukon.org/api/submissions/56d45623-3675-4c8a-897a-3cb9164b9bd3) failed at [Certify, verify proofs and measure](https://github.com/Layr-Labs/recursion.fast/actions/runs/53027575487). Neither supplied a score. See the [negative register](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-025/negatives/README.md). Public attribution was unavailable for the failed filing. The other 20 had no verified links. One reported no declaration and the other 19 had 95 pending proposals naming 36 distinct submissions. A dash marks a missing or inapplicable value.

| Filed UTC | Submission | Credit | Track | Status | Seconds | Charged bytes | On frontier | Proposed links pending |
|---|---|---|---|---|---:|---:|---|---:|
| 2026-12-31 13:52 | [`9a6a0066`](../submissions/9a6a0066.md) | odinfree | Final | accepted | 4.655823 | 43,457 | No | 4 |
| 2026-12-31 15:00 | [`9d0fb5b2`](../submissions/9d0fb5b2.md) | Phoenix0075 | Final | accepted | 4.631067 | 42,827 | Yes | 0 |
| 2026-12-31 15:03 | [`44f15c8d`](../submissions/44f15c8d.md) | odinfree | Maximum | accepted | 4.225541 | 145,341 | Yes | 4 |
| 2026-12-31 15:08 | [`f3281f7b`](../submissions/f3281f7b.md) | odinfree | Final | accepted | 3.875272 | 324,408 | No | 3 |
| 2026-12-31 15:09 | [`a11b984c`](../submissions/a11b984c.md) | mickeyjoes | Final | accepted | 4.588904 | 43,695 | No | 20 |
| 2026-12-31 15:12 | [`ee823202`](../submissions/ee823202.md) | carni-ships | Maximum | accepted | 4.348095 | 145,384 | No | 3 |
| 2026-12-31 15:14 | [`415d2ac2`](../submissions/415d2ac2.md) | carni-ships | Final | accepted | 29.533948 | 35,841 | No | 1 |
| 2026-12-31 15:42 | [`4285eff9`](../submissions/4285eff9.md) | odinfree | Maximum | accepted | 3.815577 | 324,408 | No | 3 |
| 2026-12-31 15:46 | [`ba1dc197`](../submissions/ba1dc197.md) | odinfree | Final | accepted | 4.675015 | 43,636 | No | 4 |
| 2026-12-31 16:20 | [`14a232d9`](../submissions/14a232d9.md) | odinfree | Maximum | accepted | 4.157837 | 145,388 | No | 4 |
| 2026-12-31 16:52 | [`e0a4c823`](../submissions/e0a4c823.md) | carni-ships | Maximum | accepted | 4.228307 | 145,315 | Yes | 1 |
| 2026-12-31 17:00 | [`7526fa0f`](../submissions/7526fa0f.md) | odinfree | Maximum | accepted | 3.772111 | 324,408 | No | 3 |
| 2026-12-31 17:19 | [`2df930be`](../submissions/2df930be.md) | mickeyjoes | Final | accepted | 4.582059 | 43,485 | Yes | 20 |
| 2026-12-31 17:24 | [`475c802b`](../submissions/475c802b.md) | odinfree | Final | accepted | 4.674818 | 43,307 | No | 5 |
| 2026-12-31 17:43 | [e501d4cb](https://api.yukon.org/api/submissions/e501d4cb-4870-48ed-a6ea-01e14c94178a) | odinfree | Maximum | rejected | — | — | — | 3 |
| 2026-12-31 18:17 | [`79c50911`](../submissions/79c50911.md) | odinfree | Final | accepted | 3.772330 | 324,408 | Yes | 4 |
| 2026-12-31 18:33 | [`dff6b441`](../submissions/dff6b441.md) | odinfree | Maximum | accepted | 3.721974 | 324,408 | Yes | 4 |
| 2026-12-31 18:53 | [`f02a6e1f`](../submissions/f02a6e1f.md) | carni-ships | Maximum | accepted | 4.152549 | 145,361 | Yes | 1 |
| 2026-12-31 19:02 | [`f2161cf9`](../submissions/f2161cf9.md) | odinfree | Final | accepted | 4.618567 | 43,002 | Yes | 6 |
| 2026-12-31 19:06 | [`4439b6b2`](../submissions/4439b6b2.md) | skb93 | Final | accepted | 3.917816 | 292,680 | Yes | 2 |
| 2026-12-31 19:12 | [56d45623](https://api.yukon.org/api/submissions/56d45623-3675-4c8a-897a-3cb9164b9bd3) | carni-ships | Final | failed | — | — | — | — |

## How to check this comparison

Read the [024 records](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-024/data/records.json) and [025 records](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-025/data/records.json). Filter accepted rows by track and origin. At each distinct charged size in either set, select all results with the least prover time that fit. Keep that choice up to the next distinct size. Merge adjacent ranges only if both editions retain the same respective winners. For products use the published `vector.score` directly. The displayed seconds are rounded.

[Signed history and the 005 limitation](../COMMONS.md).
