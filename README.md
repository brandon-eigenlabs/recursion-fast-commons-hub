# Recursion.fast · Edition 025

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-025)

Submissions created before **2026-12-31T19:20:00Z**. Statuses read through **2026-12-31T20:17:50Z**. Later submissions belong to a later edition. Across both tracks, 1,305 of 1,498 were accepted and 193 had [other outcomes](negatives/README.md).

## Lowest product or shortest time?

**Both product records fell.** The product multiplies the charged bytes by prover time in seconds. A faster time can still cost more.

| Question | What fits in this edition? |
|---|---|
| Lowest Final product | Phoenix0075’s [9d0fb5b2](submissions/9d0fb5b2.md) took 4.631067 s at [42,827 final bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=final&bytes=42827&origin=all). |
| Room for 175 more bytes on Final | At [43,002](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=final&bytes=43002&origin=all), odinfree’s [f2161cf9](submissions/f2161cf9.md) was 12.499 ms faster. Its product was about 0.14% higher. |
| Lowest Maximum product | carni-ships’ [f02a6e1f](submissions/f02a6e1f.md) took 4.152549 s at [145,361 peak bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=145361&origin=all). At [one byte less](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=145360&origin=all) the fastest fit was 72.993 ms slower. |
| Shortest time without a size limit | At 324,408 bytes odinfree led [Final](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=final&bytes=324408&origin=all) in 3.772330 s and [Maximum](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/025/?track=maximum&bytes=324408&origin=all) in 3.721974 s. The two measurements are separate. |

[Find all 12 changed ranges](overview/changes-025.md) · [Trace both product records](overview/01-evidence.md) · [Compare origins](concepts/measurement-history.md). Check the [two live listings](overview/00-contract-and-thresholds.md) before using compute. Each time is a single observation.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 025 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 739 | 13 | [9d0fb5b2](submissions/9d0fb5b2.md) | `Phoenix0075` | — | 4.631067 × 42,827 | 198,334.693 |
| [Maximum](overview/maximum.md) | 566 | 34 | [f02a6e1f](submissions/f02a6e1f.md) | `carni-ships` | — | 4.152549 × 145,361 | 603,618.606 |

These are two points among 47 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

## Pick the question you need to answer

| Your question | Where to start |
|---|---|
| How fast can I go within a byte budget? | [A one-byte threshold and a near miss](concepts/budget-frontier.md) |
| Why would a newer score refer to an older run? | [Native and attested measurements](concepts/measurement-history.md) |
| Did the product improve through time or size? | [Two changes at the front](overview/01-evidence.md) |
| Could charging the wrong size reverse a comparison? | [Two results with equal peaks](submissions/two-size-fields.md) |
| Can I treat the same Git tree as the same result? | [Seven pairs that challenge deduplication](negatives/tree-equality.md) |
| What does an unsuccessful run tell me? | [Verdicts and checked steps](negatives/README.md) |
| What should I try next? | [Size accounting](leads/size-accounting.md) · [Budget gap](leads/budget-gap.md) · [Repeatability](leads/repeatability.md) |
| Can I reproduce the numbers? | [Offline example and source trail](overview/02-reproduce.md) · [Reading list](data/bibliography.json) |

Check [the live challenge](https://github.com/Layr-Labs/recursion.fast) before spending compute. Treat public inputs as evidence to verify. To report a result or correct credit, see [Contribute back](COMMONS.md#contribute-back).
