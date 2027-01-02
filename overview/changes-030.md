---
id: changes-030
title: "When a smaller last proof needs more peak space"
role: overview
status: verified
cites: []
submissions: [01302305-f01f-43d7-ad6b-d45418074e93, 0c67e9c2-0f60-4b74-b684-066f110558c9, 4ea98fa6-b7c8-4580-8a89-c683fd551b62, 5082f018-e118-47d6-bdd3-8e7d07e53e75, 9176c45a-59bc-41c1-b106-a61b3faef20a, 9a0f44db-deea-4476-b313-2840e62b41fb, 9e608ef9-7172-47db-aeac-58e32c10d41c, a3eb1764-8c4b-456f-9968-0ddf5b081db7, c3e3099f-8414-45f8-96f9-b1bd1ede2290, ce5d4a86-0ba3-45c9-8a2e-762dac361e72, dff6b441-6c69-4405-9e90-e31b3ba6aeae]
relations:
  - { rel: related, target: overview/changes-032.md }
---

# When a smaller last proof needs more peak space

[Recursion.fast · 032](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/)

**Historical comparison for [030](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-030/overview/changes-030.md).** Results and limits below refer to that edition. Local case links open updated accounts. [Compare 032 with 031](changes-032.md).

Submissions created before **2027-01-02T02:00:00Z**. Statuses read through **2027-01-02T02:14:55Z**. Later submissions belong to a later edition. Since [029](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-029), three filings were accepted and one run failed. All 1,528 earlier outcomes remain in the record. Final kept all 12 frontier entries. Maximum kept all 16 and gained one.

## Which baseline should I use on Maximum?

At a [132,254-byte limit](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/?track=maximum&bytes=132254&origin=all), keep odinfree’s [`5082f018`](../submissions/5082f018.md). At [132,255 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/?track=maximum&bytes=132255&origin=all), switch to odinfree’s [`4ea98fa6`](../submissions/4ea98fa6.md). Using the last proof instead of the peak would make the newer run look eligible 887 bytes too soon.

| Native result | Last proof | Charged peak | Seconds | Seconds × peak bytes |
|---|---:|---:|---:|---:|
| [`5082f018`](../submissions/5082f018.md) | 131,756 | 132,157 | 4.177271 | 552,055.557 |
| [`4ea98fa6`](../submissions/4ea98fa6.md) | 131,368 | 132,255 | 4.172965 | 551,895.425 |

The new measurement took **4.306 ms less**. Its last proof used 388 fewer bytes, while its peak used 98 more. Its product dropped by 160.133 seconds × bytes. Differences come from the recorded values before rounding. Neither measurement beats the other on both time and charged size.

**Every changed limit** falls in one interval. Both endpoints count. All 13,031 limits had the same prior answer. The switch is the same with native measurements alone. With attested measurements alone nothing changed. No Final answer changed under any filter.

| Track | Byte limit | Fastest in 029, both origins | Fastest in 030, both origins |
|---|---|---|---|
| Maximum | [132,255–145,285](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/?track=maximum&bytes=132255&origin=all) | odinfree [`5082f018`](../submissions/5082f018.md) · 4.177271 s | odinfree [`4ea98fa6`](../submissions/4ea98fa6.md) · 4.172965 s |

**Outside that interval**, the old product record still wins on time from [132,157](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/?track=maximum&bytes=132157&origin=all) through 132,254 bytes. At [132,156](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/?track=maximum&bytes=132156&origin=all), carni-ships’ attested [`01302305`](../submissions/01302305.md) leads with both origins included. With [native results alone](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/?track=maximum&bytes=132156&origin=native), odinfree’s [`0c67e9c2`](../submissions/0c67e9c2.md) leads. At [145,285](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/?track=maximum&bytes=145285&origin=all), the new product record still leads on time. At [145,286](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/?track=maximum&bytes=145286&origin=all), odinfree’s [`ce5d4a86`](../submissions/ce5d4a86.md) fits and took 30.756 ms less.

## What else entered the record?

| Filed UTC | Submission | Credit | Track | Status | Seconds | Charged bytes | On frontier | Proposed links pending |
|---|---|---|---|---|---:|---:|---|---:|
| 2027-01-01 20:33 | [`4ea98fa6`](../submissions/4ea98fa6.md) | odinfree | Maximum | accepted | 4.172965 | 132,255 | Yes | 6 |
| 2027-01-01 23:05 | [c3e3099f](https://api.yukon.org/api/submissions/c3e3099f-8414-45f8-96f9-b1bd1ede2290) | carni-ships | Maximum | failed | — | — | — | — |
| 2027-01-01 23:20 | [`9a0f44db`](../submissions/9a0f44db.md) | odinfree | Final | accepted | 4.575500 | 43,485 | No | 6 |
| 2027-01-01 23:59 | [`9e608ef9`](../submissions/9e608ef9.md) | odinfree | Maximum | accepted | 3.735375 | 324,408 | No | 7 |

**Final.** odinfree’s [`9a0f44db`](../submissions/9a0f44db.md) used 43,485 bytes in the last proof. At [that limit](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/?track=final&bytes=43485&origin=all), odinfree’s [`9176c45a`](../submissions/9176c45a.md) used 272 fewer bytes and took 39.820 ms less. The lowest product still belongs to odinfree’s [`a3eb1764`](../submissions/a3eb1764.md) at [42,843 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/?track=final&bytes=42843&origin=all). All three runs reached 292,680 bytes at their peak. Only their last proofs count here.

**Maximum at [324,408 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/030/?track=maximum&bytes=324408&origin=all).** odinfree’s [`9e608ef9`](../submissions/9e608ef9.md) trailed [`dff6b441`](../submissions/dff6b441.md) by 13.401 ms at the same peak.

**Failed run.** carni-ships’ [c3e3099f](https://api.yukon.org/api/submissions/c3e3099f-8414-45f8-96f9-b1bd1ede2290) stopped in the combined certification, verification and measurement step. The public result has no timing or charged size. The [negative register](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-030/negatives/README.md) preserves the outcome. The step alone cannot identify the cause. Attribution was unavailable for this filing, so the dash in the last column means unknown.

**How independent are these results?** The three accepted filings are native measurements by odinfree. They list 19 pending additions involving 11 distinct submissions and no verified parent. All three name [`5082f018`](../submissions/5082f018.md). The two later acceptances also name [`4ea98fa6`](../submissions/4ea98fa6.md). These declarations do not establish reuse. The timings cannot establish a repeatable improvement or explain its cause.

## Check the comparison

Compare [029 records](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-029/data/records.json) with [030 records](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-030/data/records.json). Keep accepted rows on the chosen track and filter by origin before comparing times. At each distinct charged size across the two sets, include every run at or below that limit. Keep every tie for the shortest recorded time. The answer holds until another run becomes eligible. For a product record, compare the score field separately. Recheck the board before allocating compute.

[Signed history and the 005 limitation](../COMMONS.md).
