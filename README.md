# Recursion.fast · Edition 013

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-013)

Submissions created before **2026-12-27T20:00:00Z**. Statuses read through **2026-12-27T21:01:38Z**. Later submissions belong to a later edition. Across both tracks, 1,060 of 1,226 were accepted and 166 had [other outcomes](negatives/README.md).

## Which result fits?

**One Final choice now covers 2,256 byte limits.** carni-ships’ [d09bee98](submissions/d09bee98.md) is the first fit at [37,302 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/?track=final&bytes=37302&origin=all). It also records the shortest time through [39,557](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/?track=final&bytes=39557&origin=all). One more byte lets [8be9866f](submissions/8be9866f.md) in and cuts about 1.123 seconds from the recorded time.

**Maximum still needs a peak of [95,673 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/?track=maximum&bytes=95673&origin=all).** The last proof for [0bb99b45](submissions/0bb99b45.md) is just 95,297 bytes. Counting it alone understates the peak by 448 bytes. [Check the first four new peaks](overview/changes-013.md#use-the-maximum-peak).

| Track | Limit in bytes, inclusive | Fastest in 012 | Fastest in 013 | Seconds in 013 | Difference in ms |
|---|---:|---|---|---:|---:|
| Final | [37,302–37,433](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/?track=final&bytes=37302&origin=all) | No fit | carni-ships · [d09bee98](submissions/d09bee98.md) | 29.965204 | — |
| Final | [37,434–37,810](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/?track=final&bytes=37434&origin=all) | carni-ships · [5e7db324](submissions/5e7db324.md) | carni-ships · [d09bee98](submissions/d09bee98.md) | 29.965204 | 138.925 |
| Final | [37,811–39,164](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/?track=final&bytes=37811&origin=all) | carni-ships · [edc07871](submissions/edc07871.md) | carni-ships · [d09bee98](submissions/d09bee98.md) | 29.965204 | 122.372 |
| Final | [39,165–39,184](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/?track=final&bytes=39165&origin=all) | carni-ships · [e3d5ddc9](submissions/e3d5ddc9.md) | carni-ships · [d09bee98](submissions/d09bee98.md) | 29.965204 | 120.456 |
| Final | [39,185–39,557](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/?track=final&bytes=39185&origin=all) | carni-ships · [af69df02](submissions/af69df02.md) | carni-ships · [d09bee98](submissions/d09bee98.md) | 29.965204 | 72.047 |

A dash marks a limit where no earlier result fit. [Compare all 17 new filings](overview/changes-013.md). Check the [Final](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions) and [Maximum](https://api.yukon.org/api/benchmarks/f2785f73-5e8d-4c08-806c-a8b4e0869a72/submissions) listings for later verdicts before choosing a reference.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 013 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 597 | 25 | [db6fc781](submissions/db6fc781.md) | `carni-ships` | — | 5.152621 × 50,982 | 262,690.920 |
| [Maximum](overview/maximum.md) | 463 | 41 | [a8d4a08f](submissions/a8d4a08f.md) | `carni-ships` | — | 4.449942 × 146,132 | 650,278.910 |

These are two points among 66 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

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
