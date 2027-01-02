# Recursion.fast · Edition 031

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-031)

Submissions created before **2027-01-02T10:00:00Z**. Statuses read through **2027-01-02T10:18:58Z**. Later submissions belong to a later edition. Across both tracks, 1,343 of 1,542 were accepted and 199 had [other outcomes](negatives/README.md).

## When more bytes buy a faster result

**Final.** Phoenix0075’s [7995d2ad](submissions/7995d2ad.md) has the lowest product and is the fastest fit from [43,236](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=43236&origin=all) through [43,576 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=43576&origin=all). At [43,577 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=final&bytes=43577&origin=all), carni-ships’ [d0ad4746](submissions/d0ad4746.md) took **12.484 ms less**. Its 341 extra bytes cost it the product comparison.

**Maximum.** odinfree’s [0fbf8a2e](submissions/0fbf8a2e.md) has the lowest product. Its last proof grew by 576 bytes against [4ea98fa6](submissions/4ea98fa6.md), yet its peak fell by four bytes. A limit of [132,250 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=maximum&bytes=132250&origin=all) still favors odinfree’s [5082f018](submissions/5082f018.md). At [132,251 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/031/?track=maximum&bytes=132251&origin=all), the new record fits.

These are individual measurements from the dated snapshot. A new run can change the order. [Check every changed limit and all ten filings](overview/changes-031.md) · [Compare both products](overview/01-evidence.md) · [Read the negative results](negatives/README.md)

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 031 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 759 | 14 | [7995d2ad](submissions/7995d2ad.md) | `Phoenix0075` | — | 4.508646 × 43,236 | 194,935.821 |
| [Maximum](overview/maximum.md) | 584 | 15 | [0fbf8a2e](submissions/0fbf8a2e.md) | `odinfree` | — | 4.124180 × 132,251 | 545,426.993 |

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
