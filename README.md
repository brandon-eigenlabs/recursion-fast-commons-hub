# Recursion.fast · Edition 021

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/021/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-021)

Submissions created before **2026-12-30T19:30:00Z**. Statuses read through **2026-12-30T20:18:56Z**. Later submissions belong to a later edition. Across both tracks, 1,231 of 1,418 were accepted and 187 had [other outcomes](negatives/README.md).

## What fits in 43,000 bytes?

With [42,999 Final bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/021/?track=final&bytes=42999&origin=all), mickeyjoes’ [92dc8f3d](submissions/92dc8f3d.md) is fastest. One more byte admits odinfree’s [47ef3996](submissions/47ef3996.md). It saves **23.828 ms** and has the lowest product of time and final size. Both runs report peaks of 292,680 bytes. If you must bound every step, use Maximum.

| Your constraint | What the recorded results support |
|---|---|
| [41,118 Final bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/021/?track=final&bytes=41118&origin=all) | GumbiiDigital’s [7c843993](submissions/7c843993.md) fits at 6.115299 s. |
| [324,408 Final bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/021/?track=final&bytes=324408&origin=all) | odinfree’s [1f88ae36](submissions/1f88ae36.md) is fastest overall. Its product is more than six times the minimum. |
| [93,096 Maximum bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/021/?track=maximum&bytes=93096&origin=all) | odinfree’s [a78f5e67](submissions/a78f5e67.md) is the smallest accepted peak. |
| [140,000 Maximum bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/021/?track=maximum&bytes=140000&origin=all) | ArthurOstapenko’s attested [7045977d](submissions/7045977d.md) leads. [Native only](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/021/?track=maximum&bytes=140000&origin=native) selects odinfree’s [0c67e9c2](submissions/0c67e9c2.md). |
| [145,283 Maximum bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/021/?track=maximum&bytes=145283&origin=all) | odinfree’s [7446310c](submissions/7446310c.md) keeps the lowest Maximum product. |

[Compare the 28 additions and every changed interval](overview/changes-021.md) · [Why the origin filter matters](concepts/measurement-history.md). Each timing is one observation. Check both live listings before acting.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 021 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 696 | 10 | [47ef3996](submissions/47ef3996.md) | `odinfree` | — | 4.764825 × 43,000 | 204,887.490 |
| [Maximum](overview/maximum.md) | 535 | 30 | [7446310c](submissions/7446310c.md) | `odinfree` | — | 4.375268 × 145,283 | 635,651.995 |

These are two points among 40 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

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
