---
id: changes-024
title: "Two faster choices at unchanged sizes"
role: overview
status: verified
cites: []
submissions: [0346b04d-37b6-4da2-b744-c20f4e2cc747, 06b7dd78-536d-44e3-b392-fd4836a77ff2, 0c67e9c2-0f60-4b74-b684-066f110558c9, 140b8393-9663-42bc-beef-9fe44f0b676c, 178eb3e4-1bfe-48ea-96c0-efea03264847, 30b80ed3-91a8-45d5-9c6b-b5b6b58650a1, 383684f4-af47-4013-be87-204dd6d28288, 3ee65a79-3c41-4eed-b016-feac803936a1, 3f0a02f5-49fe-4ac5-9e10-81db4778bb05, 40a8ad43-232b-499e-907b-ebb378aa29a2, 4b896b40-8853-42d8-b45e-1bcbd2909649, 4e0a64bd-374d-42bc-88b3-0f0068d1840f, 4fa8c00e-f6cf-447a-948b-688365b9d661, 5a40d0b7-1dc8-4197-881f-55148bc97e77, 5bbc7f99-26c7-4aab-94e9-befb71aee45d, 7045977d-7b83-489a-a9e3-3d69990c8de2, 73cb05e6-543b-445d-baaf-ec3834de334c, 73fdd030-371e-445d-beec-659e1797f5ea, 8752e226-1a9c-4935-92e2-19c7fec8b704, 9394e8bf-b47c-4f59-bb44-b1f863e5f0de, c2549303-d861-435e-9734-cd2414b3eb66, e9dac872-69f9-4838-8597-6780178728ff]
relations:
  - { rel: related, target: overview/changes-031.md }
---

# Two faster choices at unchanged sizes

[Recursion.fast · 031](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/)

**Historical comparison for [024](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-024/overview/changes-024.md).** Results and limits below refer to that edition. Local case links open updated accounts. [Compare 031 with 030](changes-031.md).

Submissions created before **2026-12-31T13:50:00Z**. Statuses read through **2026-12-31T14:19:45Z**. Later submissions belong to a later edition. Compare [023](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-023) with 024. Two questions give different answers. Which record has the lowest time × charged bytes? Which is fastest under your byte limit?

## Every changed limit

| Track | Inclusive byte limits | Fastest in 023 | Fastest in 024 | Seconds in 024 | Observed difference |
|---|---|---|---|---:|---:|
| Final | [324,408](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/024/?track=final&bytes=324408&origin=all) and above | odinfree’s [`4fa8c00e`](../submissions/4fa8c00e.md) | carni-ships’ [`8752e226`](../submissions/8752e226.md) | 4.043248 | 7.419 ms less |
| Maximum | [92,904](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/024/?track=maximum&bytes=92904&origin=all) through [92,967](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/024/?track=maximum&bytes=92967&origin=all) | odinfree’s [`4e0a64bd`](../submissions/4e0a64bd.md) | carni-ships’ [`30b80ed3`](../submissions/30b80ed3.md) | 59.777206 | 294.247 ms less |

Each comparison holds the limit fixed across editions. Each new choice uses the same charged size as the entry it replaced. The table covers the combined and native-only views. Attested-only choices stayed the same. Differences use unrounded observations. A single measurement per filing provides no estimate of repeatability.

### Does the next byte change the choice?

* **Final.** At [324,407 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/024/?track=final&bytes=324407&origin=all), carloshmiranda’s [`383684f4`](../submissions/383684f4.md) leads at 4.170305 seconds using 292,680 bytes. One more byte of allowance admits the faster result. That step saves 127.057 ms within 024. Only 7.419 ms of that comparison is the change in best time between editions at 324,408 bytes.
* **Maximum.** At [92,903 peak bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/024/?track=maximum&bytes=92903&origin=all) no accepted filing fits. The smallest peak stayed at 92,904 bytes. Both the old and new choices fit there. The change covers 64 integer limits. At [92,968](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/024/?track=maximum&bytes=92968&origin=all) carni-ships’ [`06b7dd78`](../submissions/06b7dd78.md) takes 59.240261 seconds, 536.944 ms less than the fastest fit one byte below.
* **Maximum just below 324,408 bytes.** At [324,407 peak bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/024/?track=maximum&bytes=324407&origin=all), odinfree’s [`5a40d0b7`](../submissions/5a40d0b7.md) leads at 4.166143 seconds. It uses 292,680 peak bytes. At the other extreme, Final accepts a much smaller charged size. Its first eligible result is odinfree’s [`3ee65a79`](../submissions/3ee65a79.md) at [35,391 final bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/024/?track=final&bytes=35391&origin=all). That record supplies no peak size for a Maximum comparison.
* **Same number, different track.** At [324,408 peak bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/024/?track=maximum&bytes=324408&origin=all), carni-ships’ [`3f0a02f5`](../submissions/3f0a02f5.md) took 4.058038 seconds. That is 7.535 ms slower than odinfree’s [`4b896b40`](../submissions/4b896b40.md) on Maximum. A Final result alone cannot replace a Maximum measurement. Even two Maximum runs with the same root tree and equal sizes differed by [17.427 ms](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-024/negatives/tree-equality.md). Those two observations give no uncertainty bound for Final.

## Both product minima held

The lowest Final product belongs to mickeyjoes’ [`140b8393`](../submissions/140b8393.md) at 43,147 last-proof bytes. The lowest Maximum product belongs to carni-ships’ [`73cb05e6`](../submissions/73cb05e6.md) at 145,229 peak bytes. That last proof was 144,346 bytes. It would seem to fit a 145,228-byte limit if you ignored the peak. The Maximum rule charges the peak.

At [140,000 peak bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/024/?track=maximum&bytes=140000&origin=all) ArthurOstapenko’s [`7045977d`](../submissions/7045977d.md) still leads with both origins. Use [native only](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/024/?track=maximum&bytes=140000&origin=native) and odinfree’s [`0c67e9c2`](../submissions/0c67e9c2.md) leads. Keep the origin filter fixed across editions.

## What entered this comparison?

All eight accepted additions were native measurements. One joined each frontier and displaced one earlier result on that track. The counts remain 12 on Final and 32 on Maximum. Of the six other acceptances, carni-ships’ [`e9dac872`](../submissions/e9dac872.md) has a 36,055-byte final proof with no reported peak. At that limit odinfree’s [`5bbc7f99`](../submissions/5bbc7f99.md) still leads on Final. A missing peak is unknown.

On Maximum, carni-ships’ [73fdd030](https://api.yukon.org/api/submissions/73fdd030-371e-445d-beec-659e1797f5ea) was rejected after a timeout. The [measurement step](https://github.com/Layr-Labs/recursion.fast/actions/runs/52976287726) failed on odinfree’s [c2549303](https://api.yukon.org/api/submissions/c2549303-d861-435e-9734-cd2414b3eb66). Neither supplied an official vector. See the [negative register](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-024/negatives/README.md). Public attribution for the failed filing was unavailable. A dash means no value was available. The other nine filings have 15 pending proposals naming ten distinct submissions and no verified edges.

| Filed UTC | Submission | Credit | Track | Status | Seconds | Charged bytes | On frontier | Proposed links pending |
|---|---|---|---|---|---:|---:|---|---:|
| 2026-12-31 07:56 | [`0346b04d`](../submissions/0346b04d.md) | carni-ships | Maximum | accepted | 4.321153 | 145,260 | No | 3 |
| 2026-12-31 08:09 | [`9394e8bf`](../submissions/9394e8bf.md) | carni-ships | Final | accepted | 4.837424 | 43,123 | No | 2 |
| 2026-12-31 08:33 | [73fdd030](https://api.yukon.org/api/submissions/73fdd030-371e-445d-beec-659e1797f5ea) | carni-ships | Maximum | rejected | — | — | — | 2 |
| 2026-12-31 08:57 | [`40a8ad43`](../submissions/40a8ad43.md) | carni-ships | Final | accepted | 4.754821 | 43,695 | No | 2 |
| 2026-12-31 09:39 | [`178eb3e4`](../submissions/178eb3e4.md) | carni-ships | Final | accepted | 4.719114 | 43,340 | No | 2 |
| 2026-12-31 09:49 | [`30b80ed3`](../submissions/30b80ed3.md) | carni-ships | Maximum | accepted | 59.777206 | 92,904 | Yes | 1 |
| 2026-12-31 10:50 | [`e9dac872`](../submissions/e9dac872.md) | carni-ships | Final | accepted | 29.672504 | 36,055 | No | 1 |
| 2026-12-31 10:50 | [`3f0a02f5`](../submissions/3f0a02f5.md) | carni-ships | Maximum | accepted | 4.058038 | 324,408 | No | 1 |
| 2026-12-31 12:04 | [`8752e226`](../submissions/8752e226.md) | carni-ships | Final | accepted | 4.043248 | 324,408 | Yes | 1 |
| 2026-12-31 13:49 | [c2549303](https://api.yukon.org/api/submissions/c2549303-d861-435e-9734-cd2414b3eb66) | odinfree | Maximum | failed | — | — | — | — |

## Recheck the ranges

Compare the [023 records](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-023/data/records.json) and the [024 records](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-024/data/records.json). Select accepted rows by track and origin. At each charged size in the union, compare the least prover time among rows that fit. Retain ties. The result holds until the next distinct size. Compare products separately using the published scalar. Time and size are independent constraints.

[Signed history and the 005 limitation](../COMMONS.md).
