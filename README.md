# Recursion.fast · Edition 017

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-017)

Submissions created before **2026-12-29T14:05:01Z**. Statuses read through **2026-12-29T14:13:29Z**. Later submissions belong to a later edition. Across both tracks, 1,172 of 1,353 were accepted and 181 had [other outcomes](negatives/README.md).

## Where one byte changes the choice

**Final** · At [43,533 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=final&bytes=43533&origin=all) Phoenix0075’s [867d7a44](submissions/867d7a44.md) is fastest. One more byte admits odinfree’s [0640bca2](submissions/0640bca2.md). Its **5.137014 seconds at 43,534 bytes** give the lowest product on Final. It stays fastest through 51,350 bytes.

**Maximum** · The smallest accepted peak is now [95,601 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=95601&origin=all). carni-ships’ [902e8c24](submissions/902e8c24.md) fits there even though the previous edition had no fit. For a [145,939-byte limit](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=145939&origin=all), use odinfree’s [4972ed57](submissions/4972ed57.md) as the time comparison. The lowest product, carni-ships’ [1f4dad60](submissions/1f4dad60.md), needs **145,940 bytes**.

| Track | Limit in bytes, inclusive | Fastest in 016 | Fastest in 017 | Seconds in 017 | Time saved in ms |
|---|---:|---|---|---:|---:|
| Final | [43,534–43,791](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=final&bytes=43534&origin=all) | Phoenix0075 · [867d7a44](submissions/867d7a44.md) | odinfree · [0640bca2](submissions/0640bca2.md) | 5.137014 | 160.502 |
| Final | [43,792–50,981](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=final&bytes=43792&origin=all) | carni-ships · [e48521f5](submissions/e48521f5.md) | odinfree · [0640bca2](submissions/0640bca2.md) | 5.137014 | 150.632 |
| Final | [50,982–51,350](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=final&bytes=50982&origin=all) | carni-ships · [db6fc781](submissions/db6fc781.md) | odinfree · [0640bca2](submissions/0640bca2.md) | 5.137014 | 15.607 |
| Final | [324,408 or more](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=final&bytes=324408&origin=all) | carni-ships · [c9c7b8b8](submissions/c9c7b8b8.md) | odinfree · [64ba4eea](submissions/64ba4eea.md) | 4.202829 | 132.497 |
| Maximum | [95,601–95,618](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=95601&origin=all) | No fit | carni-ships · [902e8c24](submissions/902e8c24.md) | 48.239282 | — |
| Maximum | [95,619–95,672](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=95619&origin=all) | GumbiiDigital · [db151e79](submissions/db151e79.md) | carni-ships · [902e8c24](submissions/902e8c24.md) | 48.239282 | 279.285 |
| Maximum | [145,691–145,691](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=145691&origin=all) | carni-ships · [f89ea8bb](submissions/f89ea8bb.md) | odinfree · [4972ed57](submissions/4972ed57.md) | 4.406479 | 65.951 |
| Maximum | [145,692–145,715](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=145692&origin=all) | carni-ships · [c0703a30](submissions/c0703a30.md) | odinfree · [4972ed57](submissions/4972ed57.md) | 4.406479 | 62.121 |
| Maximum | [145,716–145,809](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=145716&origin=all) | GumbiiDigital · [6bcae4b0](submissions/6bcae4b0.md) | odinfree · [4972ed57](submissions/4972ed57.md) | 4.406479 | 61.845 |
| Maximum | [145,810–145,895](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=145810&origin=all) | carni-ships · [57e49550](submissions/57e49550.md) | odinfree · [4972ed57](submissions/4972ed57.md) | 4.406479 | 60.828 |
| Maximum | [145,896–145,939](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=145896&origin=all) | odinfree · [d2f037d0](submissions/d2f037d0.md) | odinfree · [4972ed57](submissions/4972ed57.md) | 4.406479 | 0.147 |
| Maximum | [324,408 or more](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/017/?track=maximum&bytes=324408&origin=all) | carni-ships · [3a1ff80e](submissions/3a1ff80e.md) | odinfree · [404b8f00](submissions/404b8f00.md) | 4.202337 | 129.413 |

Each row compares the fastest **recorded** prover times at the same byte limit in 016 and 017. A new row begins whenever either choice changes. “No fit” means no accepted result met the limit in that edition. [Check the 13 additions and the evidence](overview/changes-017.md). Check the [Final](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions) and [Maximum](https://api.yukon.org/api/benchmarks/f2785f73-5e8d-4c08-806c-a8b4e0869a72/submissions) listings for later filings before using a threshold.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 017 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 655 | 15 | [0640bca2](submissions/0640bca2.md) | `odinfree` | — | 5.137014 × 43,534 | 223,634.781 |
| [Maximum](overview/maximum.md) | 517 | 39 | [1f4dad60](submissions/1f4dad60.md) | `carni-ships` | — | 4.389208 × 145,940 | 640,561.035 |

These are two points among 54 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

## Pick the question you need to answer

| Your question | Where to start |
|---|---|
| How fast can I go within a byte budget? | [A one-byte threshold and a near miss](concepts/budget-frontier.md) |
| Why would a newer score refer to an older run? | [Native and attested measurements](concepts/measurement-history.md) |
| Did the product improve through time or size? | [Two changes at the front](overview/01-evidence.md) |
| Could charging the wrong size reverse a comparison? | [Two results with equal peaks](submissions/two-size-fields.md) |
| Can I treat the same Git tree as the same result? | [Six pairs that challenge deduplication](negatives/tree-equality.md) |
| What does an unsuccessful run tell me? | [Verdicts and checked steps](negatives/README.md) |
| What should I try next? | [Size accounting](leads/size-accounting.md) · [Budget gap](leads/budget-gap.md) · [Repeatability](leads/repeatability.md) |
| Can I reproduce the numbers? | [Offline example and source trail](overview/02-reproduce.md) · [Reading list](data/bibliography.json) |

Check [the live challenge](https://github.com/Layr-Labs/recursion.fast) before spending compute. Treat public inputs as evidence to verify. To report a result or correct credit, see [Contribute back](COMMONS.md#contribute-back).
