# Recursion.fast · Edition 019

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/019/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-019)

Submissions created before **2026-12-30T01:15:00Z**. Statuses read through **2026-12-30T02:16:25Z**. Later submissions belong to a later edition. Across both tracks, 1,193 of 1,377 were accepted and 184 had [other outcomes](negatives/README.md).

## What fits on Maximum?

At [145,282 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/019/?track=maximum&bytes=145282&origin=all) the fastest accepted measurement comes from odinfree’s [d6b6a3e7](submissions/d6b6a3e7.md) at **4.407800 s**. Raise the limit by one byte and [7446310c](submissions/7446310c.md) by the same submitter wins at **4.375268 s**. Its peak was **145,283 bytes**. The last proof alone would understate the cost by 241 bytes.

| Choose a limit | Fastest at that limit | Why it matters |
|---|---|---|
| [93,960 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/019/?track=maximum&bytes=93960&origin=all) | odinfree · [980c7b14](submissions/980c7b14.md) | First fit, 1,530 bytes below the minimum in 018 |
| [94,976 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/019/?track=maximum&bytes=94976&origin=all) | odinfree · [864aed50](submissions/864aed50.md) | The next step cuts 1.624 seconds |
| [95,490 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/019/?track=maximum&bytes=95490&origin=all) | carni-ships · [344e6d68](submissions/344e6d68.md) | The smallest in 018 still wins here |
| [320,000 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/019/?track=maximum&bytes=320000&origin=all) | carni-ships · [a6fd2e0f](submissions/a6fd2e0f.md) | This attested run drops out of the [native comparison](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/019/?track=maximum&bytes=320000&origin=native) |

[Compare all 13 changed intervals with 018](overview/changes-019.md). These are individual measurements. The **Final** track gained four acceptances and kept the same fastest choices at every byte limit.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 019 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 666 | 13 | [a3a7cd62](submissions/a3a7cd62.md) | `carni-ships` | — | 5.019098 × 43,250 | 217,075.995 |
| [Maximum](overview/maximum.md) | 527 | 34 | [7446310c](submissions/7446310c.md) | `odinfree` | — | 4.375268 × 145,283 | 635,651.995 |

These are two points among 47 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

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
