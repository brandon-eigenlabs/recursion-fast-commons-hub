# Recursion.fast · Edition 032

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-032)

Submissions created before **2027-01-02T13:30:00Z**. Statuses read through **2027-01-02T14:16:50Z**. Later submissions belong to a later edition. Across both tracks, 1,345 of 1,544 were accepted and 199 had [other outcomes](negatives/README.md).

## What changes at 324,408 bytes?

**Final.** odinfree’s [1ceea434](submissions/1ceea434.md) took 3.670969 seconds. At [324,408 final bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/?track=final&bytes=324408&origin=all) or more, it replaces [dea4da03](submissions/dea4da03.md) as the fastest fit, a difference of 22.597 ms. With [one byte less](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/?track=final&bytes=324407&origin=all), skb93’s [4439b6b2](submissions/4439b6b2.md) remains the fastest fit.

**Maximum.** At [324,408 peak bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/?track=maximum&bytes=324408&origin=all), odinfree’s [a60ef0c6](submissions/a60ef0c6.md) keeps the fastest time. The new [7b76347b](submissions/7b76347b.md) used the same peak and took 19.881 ms longer.

**Optimizing the product?** Keep the [two earlier references](overview/01-evidence.md). Both held. These times are individual measurements. [Check the two additions and the limits](overview/changes-032.md) · [Read the negative results](negatives/README.md)

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 032 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 760 | 14 | [7995d2ad](submissions/7995d2ad.md) | `Phoenix0075` | — | 4.508646 × 43,236 | 194,935.821 |
| [Maximum](overview/maximum.md) | 585 | 15 | [0fbf8a2e](submissions/0fbf8a2e.md) | `odinfree` | — | 4.124180 × 132,251 | 545,426.993 |

These are two points among 29 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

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
