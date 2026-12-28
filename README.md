# Recursion.fast · Edition 014

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-014)

Submissions created before **2026-12-28T20:30:00Z**. Statuses read through **2026-12-28T21:10:31Z**. Later submissions belong to a later edition. Across both tracks, 1,130 of 1,304 were accepted and 174 had [other outcomes](negatives/README.md).

## Which result fits?

**Final first fits at [35,785 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=final&bytes=35785&origin=all).** carni-ships’ [dd224ce5](submissions/dd224ce5.md) opens the range. At [36,028](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=final&bytes=36028&origin=all) use odinfree’s [356e2782](submissions/356e2782.md). It stays fastest through 40,027 bytes, replacing three earlier choices along the way.

**Maximum first fits at a [95,619-byte peak](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=maximum&bytes=95619&origin=all).** GumbiiDigital’s [db151e79](submissions/db151e79.md) ends at 95,210 bytes. A limit that covers only that last proof misses the peak by 409 bytes.

**Minimum product or shortest time?** The new Maximum product leader [7650a7c8](submissions/7650a7c8.md) by carni-ships is fastest at limits from [146,132](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=maximum&bytes=146132&origin=all) through 306,967 bytes. At [306,968](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=maximum&bytes=306968&origin=all) a different result is faster but has more than twice the product. [Compare the ten ranges and 78 additions](overview/changes-014.md).

| Track | Limit in bytes, inclusive | Fastest in 013 | Fastest in 014 | Seconds in 014 | Time saved in ms |
|---|---:|---|---|---:|---:|
| Final | [35,785–36,027](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=final&bytes=35785&origin=all) | No fit | carni-ships · [dd224ce5](submissions/dd224ce5.md) | 29.491223 | — |
| Final | [36,028–37,301](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=final&bytes=36028&origin=all) | No fit | odinfree · [356e2782](submissions/356e2782.md) | 28.239954 | — |
| Final | [37,302–39,557](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=final&bytes=37302&origin=all) | carni-ships · [d09bee98](submissions/d09bee98.md) | odinfree · [356e2782](submissions/356e2782.md) | 28.239954 | 1,725.250 |
| Final | [39,558–39,561](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=final&bytes=39558&origin=all) | carni-ships · [8be9866f](submissions/8be9866f.md) | odinfree · [356e2782](submissions/356e2782.md) | 28.239954 | 601.927 |
| Final | [39,562–40,027](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=final&bytes=39562&origin=all) | carni-ships · [fdec5eea](submissions/fdec5eea.md) | odinfree · [356e2782](submissions/356e2782.md) | 28.239954 | 324.494 |
| Final | [324,408 or more](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=final&bytes=324408&origin=all) | carni-ships · [f077c80f](submissions/f077c80f.md) | carni-ships · [c9c7b8b8](submissions/c9c7b8b8.md) | 4.335326 | 6.104 |
| Maximum | [95,619–95,672](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=maximum&bytes=95619&origin=all) | No fit | GumbiiDigital · [db151e79](submissions/db151e79.md) | 48.518567 | — |
| Maximum | [146,068–146,131](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=maximum&bytes=146068&origin=all) | carni-ships · [57e49550](submissions/57e49550.md) | odinfree · [49dece27](submissions/49dece27.md) | 4.460392 | 6.915 |
| Maximum | [146,132–306,967](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=maximum&bytes=146132&origin=all) | carni-ships · [a8d4a08f](submissions/a8d4a08f.md) | carni-ships · [7650a7c8](submissions/7650a7c8.md) | 4.439680 | 10.262 |
| Maximum | [324,408 or more](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/014/?track=maximum&bytes=324408&origin=all) | carni-ships · [dc9cfe5a](submissions/dc9cfe5a.md) | carni-ships · [308b5d4c](submissions/308b5d4c.md) | 4.335935 | 8.695 |

Recorded minima use both measurement origins. A dash means there was no previous fit. Check the [Final](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions) and [Maximum](https://api.yukon.org/api/benchmarks/f2785f73-5e8d-4c08-806c-a8b4e0869a72/submissions) listings for later verdicts.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 014 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 632 | 24 | [db6fc781](submissions/db6fc781.md) | `carni-ships` | — | 5.152621 × 50,982 | 262,690.920 |
| [Maximum](overview/maximum.md) | 498 | 43 | [7650a7c8](submissions/7650a7c8.md) | `carni-ships` | — | 4.439680 × 146,132 | 648,779.366 |

These are two points among 67 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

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
