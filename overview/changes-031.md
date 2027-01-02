---
id: changes-031
title: "When 341 extra bytes buy a faster run on Final"
role: overview
status: verified
cites: []
submissions: [01302305-f01f-43d7-ad6b-d45418074e93, 0c67e9c2-0f60-4b74-b684-066f110558c9, 0fbf8a2e-a472-42e0-bf73-ba8c8c438293, 1ab37839-2268-4f5d-9f08-d8e123354288, 3a2a34d9-00a0-4bb5-879b-49ebc4d661a1, 435efd5f-305a-412b-b242-e5dfe6dc1f99, 4ea98fa6-b7c8-4580-8a89-c683fd551b62, 5082f018-e118-47d6-bdd3-8e7d07e53e75, 62c0af6a-7199-4846-ba27-62d916575b54, 6faea57a-2c4a-4e79-a7d5-2ddc6359837f, 6fc613b7-6130-478f-ba7f-f0b8cb9a7af2, 7995d2ad-b85f-4a55-a914-72e584ed9616, 83263f29-6ece-4f39-ac24-1703598ee4c1, 9176c45a-59bc-41c1-b106-a61b3faef20a, a3eb1764-8c4b-456f-9968-0ddf5b081db7, a60ef0c6-bb9c-410a-b5c1-fa373da71c11, c730c637-a4d0-4938-acdf-b8ae69f235f9, c81478c7-2ff5-4c7c-be23-e70b11c5f1f5, ce5d4a86-0ba3-45c9-8a2e-762dac361e72, d0ad4746-341c-49b8-b699-9e1db9ca60bf, dea4da03-7bcd-4937-86ba-92ac9a514e4b, dfa70aab-6ea8-4dac-b739-6cd63b0f3d06, dff6b441-6c69-4405-9e90-e31b3ba6aeae]
relations:
  - { rel: related, target: overview/changes-032.md }
---

# When 341 extra bytes buy a faster run on Final

[Recursion.fast · 032](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/)

**Historical comparison for [031](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-031/overview/changes-031.md).** Results and limits below refer to that edition. Local case links open updated accounts. [Compare 032 with 031](changes-032.md).

Submissions created before **2027-01-02T10:00:00Z**. Statuses read through **2027-01-02T10:18:58Z**. Later submissions belong to a later edition. Since [030](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-030), ten more filings were accepted, five on each track. All ten are native measurements. The earlier 1,532 outcomes remain. Five entries left their frontiers but retain their full records. Final went from 12 frontier entries to 14. Maximum went from 17 to 15.

## Which Final record should I compare against?

Use Phoenix0075’s [`7995d2ad`](../submissions/7995d2ad.md) for the lowest product of time and last proof size. At a hard limit, the fastest eligible proof depends on the limit. These four native measurements all reached a **292,680-byte peak**, which Final does not charge.

| Final limit, bytes | Fastest accepted measurement, both origins included | Seconds | Product in seconds × bytes |
|---|---|---:|---:|
| [42,843](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=42843&origin=all) through 43,212 | odinfree [`a3eb1764`](../submissions/a3eb1764.md) | 4.561851 | 195,443.378 |
| [43,213](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=43213&origin=all) through 43,235 | odinfree [`9176c45a`](../submissions/9176c45a.md) | 4.535680 | 196,000.346 |
| [43,236](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=43236&origin=all) through [43,576](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=43576&origin=all) | Phoenix0075 [`7995d2ad`](../submissions/7995d2ad.md) | 4.508646 | 194,935.821 |
| [43,577](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=43577&origin=all) through [281,975](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=281975&origin=all) | carni-ships [`d0ad4746`](../submissions/d0ad4746.md) | 4.496162 | 195,929.259 |

**Two distinct comparisons.** Against the earlier product record [`a3eb1764`](../submissions/a3eb1764.md), the new product winner took 53.205 ms less and used 393 more final bytes, reducing the product by 507.557. Against the fastest fit at [43,235 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=43235&origin=all), the saving in time was 27.034 ms.

If you used odinfree’s earlier record [`c730c637`](../submissions/c730c637.md) at [43,487 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=43487&origin=all), [`7995d2ad`](../submissions/7995d2ad.md) now fits with 251 bytes to spare and took 40.383 ms less.

Allow another **341 bytes** beyond the product winner and [`d0ad4746`](../submissions/d0ad4746.md) took 12.484 ms less. Its product was 993.437 higher, so it wins on time at that limit but loses on product. At [281,976 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=281976&origin=all), carni-ships’ [`6fc613b7`](../submissions/6fc613b7.md) is faster still. Differences use the published vectors before rounding.

## What changed on Maximum?

Against the previous lowest product [`4ea98fa6`](../submissions/4ea98fa6.md), odinfree’s [`0fbf8a2e`](../submissions/0fbf8a2e.md) took **48.784 ms less** and used **four fewer peak bytes**. The product fell by 6,468.432. The last proof went the other way, from 131,368 to 131,944 bytes. Charging only the last proof would admit the new result 307 bytes too early.

At [132,250 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=maximum&bytes=132250&origin=all), [`5082f018`](../submissions/5082f018.md) is still fastest. The next byte admits [`0fbf8a2e`](../submissions/0fbf8a2e.md), which took 53.090 ms less. It stays fastest for **13,130 consecutive limits** through [145,380](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=maximum&bytes=145380&origin=all). At [145,381](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=maximum&bytes=145381&origin=all), odinfree’s [`62c0af6a`](../submissions/62c0af6a.md) took another 1.311 ms less. At 145,350 bytes the difference between [`435efd5f`](../submissions/435efd5f.md) and the new best fit is just 0.339 ms. A single run cannot establish a repeatable advantage.

**Origin can still matter.** At [132,156 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=maximum&bytes=132156&origin=all), carni-ships’ attested [`01302305`](../submissions/01302305.md) is fastest with both origins included. [Native only](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=maximum&bytes=132156&origin=native) selects odinfree’s [`0c67e9c2`](../submissions/0c67e9c2.md). Both select [`5082f018`](../submissions/5082f018.md) at 132,157.

## All changed limits

Both endpoints count. Choosing only native measurements gives the same eight changes. With only attested measurements the answers stay the same. The last row for each track extends to every higher limit in this snapshot.

| Track | Byte limit | Fastest in 030 | Fastest in 031 |
|---|---|---|---|
| Final | [43,236–43,576](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=43236&origin=all) | odinfree [`9176c45a`](../submissions/9176c45a.md) · 4.535680 s | Phoenix0075 [`7995d2ad`](../submissions/7995d2ad.md) · 4.508646 s |
| Final | [43,577–281,975](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=43577&origin=all) | odinfree [`9176c45a`](../submissions/9176c45a.md) · 4.535680 s | carni-ships [`d0ad4746`](../submissions/d0ad4746.md) · 4.496162 s |
| Final | [324,408 and up](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=324408&origin=all) | odinfree [`3a2a34d9`](../submissions/3a2a34d9.md) · 3.724784 s | odinfree [`dea4da03`](../submissions/dea4da03.md) · 3.693567 s |
| Maximum | [132,251–132,254](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=maximum&bytes=132251&origin=all) | odinfree [`5082f018`](../submissions/5082f018.md) · 4.177271 s | odinfree [`0fbf8a2e`](../submissions/0fbf8a2e.md) · 4.124180 s |
| Maximum | [132,255–145,285](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=maximum&bytes=132255&origin=all) | odinfree [`4ea98fa6`](../submissions/4ea98fa6.md) · 4.172965 s | odinfree [`0fbf8a2e`](../submissions/0fbf8a2e.md) · 4.124180 s |
| Maximum | [145,286–145,349](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=maximum&bytes=145286&origin=all) | odinfree [`ce5d4a86`](../submissions/ce5d4a86.md) · 4.142209 s | odinfree [`0fbf8a2e`](../submissions/0fbf8a2e.md) · 4.124180 s |
| Maximum | [145,350–145,380](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=maximum&bytes=145350&origin=all) | odinfree [`435efd5f`](../submissions/435efd5f.md) · 4.124519 s | odinfree [`0fbf8a2e`](../submissions/0fbf8a2e.md) · 4.124180 s |
| Maximum | [324,408 and up](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=maximum&bytes=324408&origin=all) | odinfree [`dff6b441`](../submissions/dff6b441.md) · 3.721974 s | odinfree [`a60ef0c6`](../submissions/a60ef0c6.md) · 3.674808 s |

## All ten additions

| Filed UTC | Submission | Credit | Track | Status | Seconds | Charged bytes | On frontier | Proposed links pending |
|---|---|---|---|---|---:|---:|---|---:|
| 2027-01-02 03:25 | [`7995d2ad`](../submissions/7995d2ad.md) | Phoenix0075 | Final | accepted | 4.508646 | 43,236 | Yes | 0 |
| 2027-01-02 03:27 | [`0fbf8a2e`](../submissions/0fbf8a2e.md) | odinfree | Maximum | accepted | 4.124180 | 132,251 | Yes | 7 |
| 2027-01-02 03:57 | [`dea4da03`](../submissions/dea4da03.md) | odinfree | Final | accepted | 3.693567 | 324,408 | Yes | 7 |
| 2027-01-02 04:11 | [`dfa70aab`](../submissions/dfa70aab.md) | odinfree | Maximum | accepted | 3.724466 | 324,408 | No | 7 |
| 2027-01-02 05:24 | [`c81478c7`](../submissions/c81478c7.md) | odinfree | Final | accepted | 4.536369 | 43,358 | No | 8 |
| 2027-01-02 05:45 | [`a60ef0c6`](../submissions/a60ef0c6.md) | odinfree | Maximum | accepted | 3.674808 | 324,408 | Yes | 7 |
| 2027-01-02 05:47 | [`1ab37839`](../submissions/1ab37839.md) | carni-ships | Maximum | accepted | 4.171060 | 132,410 | No | 1 |
| 2027-01-02 05:53 | [`6faea57a`](../submissions/6faea57a.md) | carni-ships | Final | accepted | 4.637014 | 43,030 | No | 1 |
| 2027-01-02 07:06 | [`83263f29`](../submissions/83263f29.md) | carni-ships | Maximum | accepted | 4.171538 | 132,354 | No | 1 |
| 2027-01-02 07:10 | [`d0ad4746`](../submissions/d0ad4746.md) | carni-ships | Final | accepted | 4.496162 | 43,577 | Yes | 1 |

At [324,408 final bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=324408&origin=all) and [324,408 peak bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=maximum&bytes=324408&origin=all), odinfree’s [`dea4da03`](../submissions/dea4da03.md) and [`a60ef0c6`](../submissions/a60ef0c6.md) replaced the fastest times on their respective tracks. Final improved by 31.218 ms against [`3a2a34d9`](../submissions/3a2a34d9.md). Maximum improved by 47.166 ms against [`dff6b441`](../submissions/dff6b441.md). Equal byte counts do not make the tracks interchangeable.

**Why the other five misses matter.** On Final, [`6faea57a`](../submissions/6faea57a.md) needed more time and bytes than [`a3eb1764`](../submissions/a3eb1764.md). The same holds for [`c81478c7`](../submissions/c81478c7.md) against [`7995d2ad`](../submissions/7995d2ad.md). On Maximum, [`1ab37839`](../submissions/1ab37839.md) and [`83263f29`](../submissions/83263f29.md) each used more time and peak bytes than [`0fbf8a2e`](../submissions/0fbf8a2e.md). At the same 324,408-byte peak, [`dfa70aab`](../submissions/dfa70aab.md) took 49.658 ms longer than [`a60ef0c6`](../submissions/a60ef0c6.md). All five were accepted. Their status and their position on a frontier answer different questions. The [negative register](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-031/negatives/README.md) retains the separate unsuccessful outcomes.

**Credit and independence.** The ten filings have 40 pending additions naming 15 distinct submissions and no verified parents. [`7995d2ad`](../submissions/7995d2ad.md) supplied no dependency declaration. That cannot establish independence. [`d0ad4746`](../submissions/d0ad4746.md) names [`7995d2ad`](../submissions/7995d2ad.md), and [`0fbf8a2e`](../submissions/0fbf8a2e.md) names [`4ea98fa6`](../submissions/4ea98fa6.md) among its seven proposals. These links do not establish the cause of a timing change.

## Check the comparison

Compare [030 records](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-030/data/records.json) with [031 records](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-031/data/records.json). For the chosen track and origin filter, use all accepted measurements and sort the union of their charged sizes. At each size, take every eligible row and keep every ID tied for the shortest time. The answer holds until another proof fits. Check the last interval too. For the lowest product, compare the unrounded score field separately. The board can move after this snapshot.

[Signed history and the 005 limitation](../COMMONS.md).
