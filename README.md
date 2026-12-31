# Recursion.fast · Edition 023

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/023/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-023)

Submissions created before **2026-12-31T07:55:00Z**. Statuses read through **2026-12-31T08:20:56Z**. Later submissions belong to a later edition. Across both tracks, 1,278 of 1,467 were accepted and 189 had [other outcomes](negatives/README.md).

## Which result fits your byte limit?

**Maximum first fits at 92,904 peak bytes.** At [92,903](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/023/?track=maximum&bytes=92903&origin=all) the snapshot has no accepted result. One more byte admits odinfree’s [4e0a64bd](submissions/4e0a64bd.md) at 60.071453 seconds. At [92,968](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/023/?track=maximum&bytes=92968&origin=all), carni-ships’ [06b7dd78](submissions/06b7dd78.md) saves 831.191 ms.

| Limit | Fastest recorded fit at this limit |
|---|---|
| [42,997 Final bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/023/?track=final&bytes=42997&origin=all) | odinfree’s [53fa9f86](submissions/53fa9f86.md) leads through 43,146 bytes. |
| [43,147 Final bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/023/?track=final&bytes=43147&origin=all) | mickeyjoes’ [140b8393](submissions/140b8393.md) fits and holds the lowest Final product. |
| [145,228 Maximum bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/023/?track=maximum&bytes=145228&origin=all) | odinfree’s [a2e28a9f](submissions/a2e28a9f.md) leads. |
| [145,229 Maximum bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/023/?track=maximum&bytes=145229&origin=all) | carni-ships’ [73cb05e6](submissions/73cb05e6.md) saves 34.499 ms and holds the lowest Maximum product. |
| [292,680 Maximum bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/023/?track=maximum&bytes=292680&origin=all) | odinfree’s [5a40d0b7](submissions/5a40d0b7.md) is faster again, with a higher product. |

[Compare 23 additions and every changed range](overview/changes-023.md) · [Check the product minima](overview/01-evidence.md) · [Compare origins](concepts/measurement-history.md). Each time is a single observation. Check the live listings before acting.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 023 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 723 | 12 | [140b8393](submissions/140b8393.md) | `mickeyjoes` | — | 4.700911 × 43,147 | 202,830.227 |
| [Maximum](overview/maximum.md) | 555 | 32 | [73cb05e6](submissions/73cb05e6.md) | `carni-ships` | — | 4.304734 × 145,229 | 625,172.250 |

These are two points among 44 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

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
