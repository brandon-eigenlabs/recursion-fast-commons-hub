# Recursion.fast · Edition 003

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/003/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-003)

Submissions created before **2026-12-25T07:50:00Z**. Statuses read through **2026-12-25T08:45:18Z**. Later submissions belong to a later edition. Across both tracks, 964 of 1,102 were accepted and 138 had [other outcomes](negatives/README.md).

## What changed at a fixed byte limit?

On **Final**, [50,000 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/003/?track=final&bytes=50000) now selects carni-ships’ [78046f5b](submissions/78046f5b.md) at 10.125650 s. On **Maximum**, try [145,691](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/003/?track=maximum&bytes=145691) then [145,692](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/003/?track=maximum&bytes=145692). A different submission fits with one more byte. The lowest product stayed the same on each track.

One more change appears only with the **Native only** filter. At 140,000 bytes on Maximum, [both origins](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/003/?track=maximum&bytes=140000) still select [7045977d](submissions/7045977d.md). [Native only](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/003/?track=maximum&bytes=140000&origin=native) switches from [64522518](submissions/64522518.md) to [3d2d9694](submissions/3d2d9694.md).

[Compare six ranges and a seventh native-only range with edition 002](overview/changes-003.md) · [Check the smallest Final result](submissions/8be9866f.md) · [Read the new rejection](negatives/outcome-rejected-runtime.md)

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 554 | 21 | [db6fc781](submissions/db6fc781.md) | `carni-ships` | — | 5.152621 × 50,982 | 262,690.920 |
| [Maximum](overview/maximum.md) | 410 | 30 | [a8d4a08f](submissions/a8d4a08f.md) | `carni-ships` | — | 4.449942 × 146,132 | 650,278.910 |

These are two points among 51 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

## Pick the question you need to answer

| Your question | Where to start |
|---|---|
| How fast can I go within a byte budget? | [A one-byte threshold and a near miss](concepts/budget-frontier.md) |
| Why would a newer score refer to an older run? | [Native and attested measurements](concepts/measurement-history.md) |
| Did the product improve through time or size? | [Two changes at the front](overview/01-evidence.md) |
| Could charging the wrong size reverse a comparison? | [Two results with equal peaks](submissions/two-size-fields.md) |
| Can I treat the same Git tree as the same result? | [Three pairs that challenge deduplication](negatives/tree-equality.md) |
| What does an unsuccessful run tell me? | [Verdicts and checked steps](negatives/README.md) |
| What should I try next? | [Size accounting](leads/size-accounting.md) · [Budget gap](leads/budget-gap.md) · [Repeatability](leads/repeatability.md) |
| Can I reproduce the numbers? | [Offline example and source trail](overview/02-reproduce.md) · [Reading list](data/bibliography.json) |

Check [the live challenge](https://github.com/Layr-Labs/recursion.fast) before spending compute. Treat public inputs as evidence to verify. To report a result or correct credit, see [Contribute back](COMMONS.md#contribute-back).
