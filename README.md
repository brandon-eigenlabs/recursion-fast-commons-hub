# Recursion.fast · Edition 026

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/026/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-026)

Submissions created before **2027-01-01T02:00:00Z**. Statuses read through **2027-01-01T02:22:29Z**. Later submissions belong to a later edition. Across both tracks, 1,313 of 1,508 were accepted and 195 had [other outcomes](negatives/README.md).

## Which result fits your limit?

**Both product records fell.** The product is charged bytes times prover seconds. Final charges the last proof, Maximum the largest. The fastest fit depends on your limit.

| Question | Result in 026 |
|---|---|
| Can I still use the previous Final record? | Yes. Phoenix0075’s [9d0fb5b2](submissions/9d0fb5b2.md) leads from [42,827](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/026/?track=final&bytes=42827&origin=all) through 43,001 bytes at 4.631067 s. |
| Where is the new Final minimum? | At [43,487](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/026/?track=final&bytes=43487&origin=all), odinfree’s [c730c637](submissions/c730c637.md) took 4.549029 s. Compared with the prior record, 660 more bytes bought 82.038 ms and cut the product by about 0.26%. |
| Does one byte matter on Maximum? | Compare [145,349](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/026/?track=maximum&bytes=145349&origin=all) with [145,350](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/026/?track=maximum&bytes=145350&origin=all). The larger limit admits odinfree’s [435efd5f](submissions/435efd5f.md) at 4.124519 s, 17.690 ms faster and the new product minimum. |
| No size limit? | At 324,408 bytes odinfree’s [Final](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/026/?track=final&bytes=324408&origin=all) time of 3.772330 s and [Maximum](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/026/?track=maximum&bytes=324408&origin=all) time of 3.721974 s remain fastest. These come from separate filings. |

[See all 11 changed ranges](overview/changes-026.md) · [Check the two records](overview/01-evidence.md) · [Compare origins](concepts/measurement-history.md). These are single observations. Check the [live listings](overview/00-contract-and-thresholds.md) before committing compute.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 026 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 744 | 14 | [c730c637](submissions/c730c637.md) | `odinfree` | — | 4.549029 × 43,487 | 197,823.631 |
| [Maximum](overview/maximum.md) | 569 | 34 | [435efd5f](submissions/435efd5f.md) | `odinfree` | — | 4.124519 × 145,350 | 599,498.850 |

These are two points among 48 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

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
