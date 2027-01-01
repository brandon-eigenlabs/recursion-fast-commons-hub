---
id: changes-022
title: "A lower Maximum product and two faster Final choices"
role: overview
status: verified
cites: []
submissions: [0c67e9c2-0f60-4b74-b684-066f110558c9, 16120b17-65c5-4d6c-9985-be11f4b4a33f, 1b9fb7c1-ac92-4151-9bce-22e8dd381aa4, 1f668e09-c2b8-4b48-b505-52ada836d6c3, 1f88ae36-38b1-4cbe-b196-6703a34229e6, 243c8068-d767-48ab-b701-7a7ae9c2b947, 383684f4-af47-4013-be87-204dd6d28288, 404b8f00-7d58-4272-96c8-fcc48a80e887, 47ef3996-ec60-4744-b47e-42f01e93b278, 4b896b40-8853-42d8-b45e-1bcbd2909649, 4fa8c00e-f6cf-447a-948b-688365b9d661, 54221fb3-bf4b-4e57-8b39-0f4deb40dc19, 5cbecba6-b268-4ca9-b8e9-c0100cc6fe6a, 6085e812-1318-4c59-b654-3aec7ae2d0cb, 6fc613b7-6130-478f-ba7f-f0b8cb9a7af2, 7045977d-7b83-489a-a9e3-3d69990c8de2, 740cf856-cb7e-4b1e-8936-37f397f0b979, 7446310c-c6fc-4669-ae09-56dd8a07a993, 7c843993-d586-40ba-847b-7f471b7f3955, 8089702f-f16d-485c-ae99-488e78588434, 81164e88-1652-4218-8a41-2a16be8abfe1, 89cf82ae-62fe-4859-a8c0-306c6d776ae8, 965d137d-3a3b-4062-9427-ad59b95f9ab1, 986e4ff9-b398-470b-8d35-66e46ba77469, 9983b8eb-e6d5-43d5-9b5f-79a9ff667d13, a33ca546-e924-4550-b7cc-10a29c6c4df9, a6fd2e0f-4de7-469b-b38c-56872a806297, a78f5e67-9e07-47c5-8634-ecf2dadc6e67, b7295fea-adf7-4e4d-a354-e015987b46e2, bd146d1d-d420-4446-aa49-b3400a9088de, c3d54ada-9421-4dbd-b92c-72ca902c4483, c48b6391-db61-446d-ac57-16fcaa853cbb, cf1bac4f-25f5-4302-8ebc-a34d7d1c4396, d8521b11-4bd3-45cf-93a5-c7d92089ffd1, dee3eba0-7378-415b-abc3-71e0cb08fa97, e11a0f33-3761-4f1c-a442-4bb19ab8278d, e1779e4a-f555-45b5-893d-d4044ec429a4, eafe5277-5690-410b-8973-13684a1f83d4, f7f50516-61ed-4343-bea9-3480c82ce838]
relations:
  - { rel: related, target: overview/changes-026.md }
---

# A lower Maximum product and two faster Final choices

[Recursion.fast · 026](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/026/)

**Historical comparison for [022](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-022/overview/changes-022.md).** Results and limits below refer to that edition. Local case links open updated accounts. [Compare 026 with 025](changes-026.md).

Submissions created before **2026-12-31T01:30:00Z**. Statuses read through **2026-12-31T02:21:04Z**. Later submissions belong to a later edition. Compare [021](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-021) with this edition. Eligibility follows creation time. Four included measurements appeared after the 01:30 UTC cutoff on 31 December, namely [`4b896b40`](../submissions/4b896b40.md), [`965d137d`](../submissions/965d137d.md), [`c3d54ada`](../submissions/c3d54ada.md) and [`4fa8c00e`](../submissions/4fa8c00e.md). The last appeared at 02:04:29.463 UTC.

## When a faster run wins on product

**Maximum** charges the largest proof. At 145,348 bytes odinfree’s [`7446310c`](../submissions/7446310c.md) still leads on time. At [145,349 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=maximum&bytes=145349&origin=all) the same solver’s [`b7295fea`](../submissions/b7295fea.md) fits. It costs 66 more peak bytes and saves 4.278 ms. Its final proof shrank by 506 bytes. Using the last size of 144,536 would understate the charge by 813 bytes.

| Run | Time in seconds | Charged bytes | Product in the Yukon vector |
|---|---:|---:|---:|
| [`7446310c`](../submissions/7446310c.md) | 4.375267546158284 | 145,283 | 635651.994908514 |
| [`b7295fea`](../submissions/b7295fea.md) | 4.370989988557994 | 145,349 | 635319.0238469159 |

Divide the earlier product by 145,349. A run at the new size needs a time below roughly **4.373281 seconds** to improve that product. The measured time clears it. The product falls by 332.971. Preserve the original vector when checking a close result. The separately formatted official score for the new run is 635319.023846916.

**Final** charges the last proof. The lowest product remains odinfree’s [`47ef3996`](../submissions/47ef3996.md) at 43,000 bytes. At [43,084 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=final&bytes=43084&origin=all) mickeyjoes’ [`965d137d`](../submissions/965d137d.md) is 6.980 ms faster. To beat that product it would need less than approximately 4.755535 seconds. Its 4.757845 seconds falls short. At 43,245 bytes [`8089702f`](../submissions/8089702f.md) by the same solver saves another 9.119 ms while the product rises again. All three runs report a 292,680-byte peak.

## Which limits changed?

Compare every accepted result within each track. The table lists all changes to the fastest fit when both origins are included. The saving compares the two editions at the **same** byte limit. It is calculated before rounding times for display.

| Track | Limit in bytes, inclusive | Fastest in 021 | Fastest in 022 | Seconds in 022 | Time saved in ms |
|---|---:|---|---|---:|---:|
| Final | [41,254–41,334](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=final&bytes=41254&origin=all) | GumbiiDigital · [7c843993](../submissions/7c843993.md) | odinfree · [16120b17](../submissions/16120b17.md) | 5.161982 | 953.316 |
| Final | [43,084–43,244](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=final&bytes=43084&origin=all) | odinfree · [47ef3996](../submissions/47ef3996.md) | mickeyjoes · [965d137d](../submissions/965d137d.md) | 4.757845 | 6.980 |
| Final | [43,245–281,975](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=final&bytes=43245&origin=all) | odinfree · [47ef3996](../submissions/47ef3996.md) | mickeyjoes · [8089702f](../submissions/8089702f.md) | 4.748726 | 16.099 |
| Final | [292,680–319,999](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=final&bytes=292680&origin=all) | carni-ships · [6fc613b7](../submissions/6fc613b7.md) | carloshmiranda · [383684f4](../submissions/383684f4.md) | 4.170305 | 293.853 |
| Final | [320,000–324,407](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=final&bytes=320000&origin=all) | carni-ships · [89cf82ae](../submissions/89cf82ae.md) | carloshmiranda · [383684f4](../submissions/383684f4.md) | 4.170305 | 231.729 |
| Final | [324,408 or more](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=final&bytes=324408&origin=all) | odinfree · [1f88ae36](../submissions/1f88ae36.md) | odinfree · [4fa8c00e](../submissions/4fa8c00e.md) | 4.050667 | 124.613 |
| Maximum | [93,096–93,895](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=maximum&bytes=93096&origin=all) | odinfree · [a78f5e67](../submissions/a78f5e67.md) | carni-ships · [740cf856](../submissions/740cf856.md) | 58.836865 | 214.698 |
| Maximum | [145,349–319,999](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=maximum&bytes=145349&origin=all) | odinfree · [7446310c](../submissions/7446310c.md) | odinfree · [b7295fea](../submissions/b7295fea.md) | 4.370990 | 4.278 |
| Maximum | [324,408 or more](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=maximum&bytes=324408&origin=all) | odinfree · [404b8f00](../submissions/404b8f00.md) | odinfree · [4b896b40](../submissions/4b896b40.md) | 4.050503 | 151.834 |

The two Final rows ending at 319,999 and 324,407 bytes have the same new answer, carloshmiranda’s [`383684f4`](../submissions/383684f4.md). They appear separately because the prior answer at 320,000 was carni-ships’ attested [`89cf82ae`](../submissions/89cf82ae.md). With only native results, the earlier answer is carni-ships’ [`6fc613b7`](../submissions/6fc613b7.md) throughout that interval.

On Maximum the smallest peak holds at 93,096. At that size carni-ships’ [`740cf856`](../submissions/740cf856.md) saves 214.698 ms against odinfree’s [`a78f5e67`](../submissions/a78f5e67.md). At [320,000 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=maximum&bytes=320000&origin=all), carni-ships’ attested [`a6fd2e0f`](../submissions/a6fd2e0f.md) remains fastest. With [native results only](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=maximum&bytes=320000&origin=native), the change from [`7446310c`](../submissions/7446310c.md) to [`b7295fea`](../submissions/b7295fea.md) extends through 324,407 bytes. At 140,000 bytes ArthurOstapenko’s attested [`7045977d`](../submissions/7045977d.md) and odinfree’s native [`0c67e9c2`](../submissions/0c67e9c2.md) lead their respective origin groups.

These are the only differences in the changed ranges when filtering to native results. All attested-only answers held. At 324,408 bytes, odinfree’s [`4fa8c00e`](../submissions/4fa8c00e.md) on Final and [`4b896b40`](../submissions/4b896b40.md) on Maximum are fastest on their own tracks. Both improve on the prior fastest times at the same charged size. They are separate measured submissions. A single timing difference cannot establish repeatability.

Two unchanged limits help bracket the new results. At [41,335 final bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=final&bytes=41335&origin=all) odinfree’s [`9983b8eb`](../submissions/9983b8eb.md) is fastest. On Maximum, the new 93,096-byte result leads through 93,895 bytes. At [93,896 peak bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/022/?track=maximum&bytes=93896&origin=all) odinfree’s [`5cbecba6`](../submissions/5cbecba6.md) takes over.

## What entered this comparison?

All 26 additions are listed below. Twenty-five are accepted native results. Five joined the Final frontier and three joined the Maximum frontier. Two earlier rows on each frontier left, giving 13 Final and 31 Maximum rows. The [outcome register](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-022/negatives/README.md) now covers 188 other outcomes. odinfree cancelled [f7f50516](https://api.yukon.org/api/submissions/f7f50516-61ed-4343-bea9-3480c82ce838) with no official measurement. Attribution was unavailable on that filing. The other 25 declared 182 additions naming 40 distinct IDs. All were pending with no verified edges.

| Filed UTC | Submission | Credit | Track | Status | Seconds | Charged bytes | On frontier | Proposed links pending |
|---|---|---|---|---|---:|---:|---|---:|
| 2026-12-30 19:35 | [`16120b17`](../submissions/16120b17.md) | odinfree | Final | accepted | 5.161982 | 41,254 | Yes | 3 |
| 2026-12-30 19:38 | [`243c8068`](../submissions/243c8068.md) | odinfree | Maximum | accepted | 4.402233 | 145,384 | No | 3 |
| 2026-12-30 19:42 | [`dee3eba0`](../submissions/dee3eba0.md) | mickeyjoes | Final | accepted | 4.838583 | 43,268 | No | 19 |
| 2026-12-30 19:46 | [`e11a0f33`](../submissions/e11a0f33.md) | eylonyogev | Final | accepted | 4.866748 | 43,061 | No | 20 |
| 2026-12-30 20:36 | [`8089702f`](../submissions/8089702f.md) | mickeyjoes | Final | accepted | 4.748726 | 43,245 | Yes | 20 |
| 2026-12-30 20:57 | [`81164e88`](../submissions/81164e88.md) | odinfree | Maximum | accepted | 4.389587 | 145,288 | No | 3 |
| 2026-12-30 21:10 | [`eafe5277`](../submissions/eafe5277.md) | odinfree | Final | accepted | 4.171127 | 324,408 | No | 2 |
| 2026-12-30 21:20 | [`986e4ff9`](../submissions/986e4ff9.md) | mickeyjoes | Final | accepted | 4.888737 | 43,243 | No | 20 |
| 2026-12-30 21:46 | [`d8521b11`](../submissions/d8521b11.md) | odinfree | Maximum | accepted | 4.248789 | 324,408 | No | 3 |
| 2026-12-30 21:47 | [`740cf856`](../submissions/740cf856.md) | carni-ships | Maximum | accepted | 58.836865 | 93,096 | Yes | 1 |
| 2026-12-30 22:17 | [`a33ca546`](../submissions/a33ca546.md) | mickeyjoes | Final | accepted | 4.779959 | 43,059 | No | 20 |
| 2026-12-30 22:42 | [`1f668e09`](../submissions/1f668e09.md) | carni-ships | Final | accepted | 4.170245 | 324,408 | No | 1 |
| 2026-12-30 22:55 | [`54221fb3`](../submissions/54221fb3.md) | odinfree | Final | accepted | 4.779034 | 43,276 | No | 4 |
| 2026-12-30 23:01 | [`b7295fea`](../submissions/b7295fea.md) | odinfree | Maximum | accepted | 4.370990 | 145,349 | Yes | 4 |
| 2026-12-30 23:05 | [`cf1bac4f`](../submissions/cf1bac4f.md) | carni-ships | Maximum | accepted | 4.401580 | 145,285 | No | 1 |
| 2026-12-30 23:38 | [`bd146d1d`](../submissions/bd146d1d.md) | odinfree | Maximum | accepted | 4.210684 | 324,408 | No | 3 |
| 2026-12-30 23:40 | [`e1779e4a`](../submissions/e1779e4a.md) | odinfree | Final | accepted | 4.239236 | 324,408 | No | 2 |
| 2026-12-30 23:43 | [`1b9fb7c1`](../submissions/1b9fb7c1.md) | mickeyjoes | Final | accepted | 4.869162 | 43,184 | No | 20 |
| 2026-12-31 00:02 | [`383684f4`](../submissions/383684f4.md) | carloshmiranda | Final | accepted | 4.170305 | 292,680 | Yes | 3 |
| 2026-12-31 00:14 | [f7f50516](https://api.yukon.org/api/submissions/f7f50516-61ed-4343-bea9-3480c82ce838) | odinfree | Maximum | cancelled | — | — | — | — |
| 2026-12-31 00:22 | [`6085e812`](../submissions/6085e812.md) | carni-ships | Final | accepted | 4.792152 | 43,299 | No | 1 |
| 2026-12-31 00:23 | [`c48b6391`](../submissions/c48b6391.md) | carni-ships | Maximum | accepted | 4.198425 | 324,408 | No | 1 |
| 2026-12-31 00:37 | [`965d137d`](../submissions/965d137d.md) | mickeyjoes | Final | accepted | 4.757845 | 43,084 | Yes | 20 |
| 2026-12-31 00:46 | [`4fa8c00e`](../submissions/4fa8c00e.md) | odinfree | Final | accepted | 4.050667 | 324,408 | Yes | 3 |
| 2026-12-31 00:47 | [`4b896b40`](../submissions/4b896b40.md) | odinfree | Maximum | accepted | 4.050503 | 324,408 | Yes | 4 |
| 2026-12-31 01:00 | [`c3d54ada`](../submissions/c3d54ada.md) | carni-ships | Maximum | accepted | 4.392095 | 145,351 | No | 1 |

## Recheck the ranges

Compare the [021 records](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-021/data/records.json) with the [022 records](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-022/data/records.json). Use the same track and origin filter in both files. Keep accepted rows at or below each limit, order by unrounded prover time and keep all tied IDs. Repeat at each observed size in either set and one byte below. No timing ties affected the comparisons here. For the lowest product use the first coordinate of the published vector. [Check the evidence for both minima](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-022/overview/01-evidence.md).

[Signed history and the 005 limitation](../COMMONS.md).
