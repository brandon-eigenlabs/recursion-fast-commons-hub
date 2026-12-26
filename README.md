# Recursion.fast · Edition 008

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/008/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-008)

Submissions created before **2026-12-26T14:00:00Z**. Statuses read through **2026-12-26T14:28:36Z**. Later submissions belong to a later edition. Across both tracks, 997 of 1,150 were accepted and 153 had [other outcomes](negatives/README.md).

## Where do five bytes matter?

On **Final** the fastest choice changes as the limit rises from [39,164](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/008/?track=final&bytes=39164&origin=all) to [39,165 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/008/?track=final&bytes=39165&origin=all). The two proofs differ by five bytes. On **Maximum**, three entries now share the smallest peak. Choose by recorded time when the limit binds.

| Track | Byte limit, inclusive | Fastest in 007 | Fastest in 008 | Seconds in 008 | Time saved in ms |
|---|---:|---|---|---:|---:|
| Final | [39,165–39,296](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/008/?track=final&bytes=39165&origin=all) | GumbiiDigital · [fa775574](submissions/fa775574.md) | carni-ships · [e3d5ddc9](submissions/e3d5ddc9.md) | 30.085660 | 104.013 |
| Maximum | [95,984–96,311](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/008/?track=maximum&bytes=95984&origin=all) | GumbiiDigital · [aa50fc02](submissions/aa50fc02.md) | carni-ships · [2a186eb0](submissions/2a186eb0.md) | 38.438484 | 154.253 |

These are differences between single published measurements. The product leaders and smallest sizes held. The same two ranges changed with native entries alone. The attested choices held at every limit.

[Check the size and product trade-offs](overview/changes-008.md) · Check live [Final](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions) and [Maximum](https://api.yukon.org/api/benchmarks/f2785f73-5e8d-4c08-806c-a8b4e0869a72/submissions) before relying on this snapshot.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 008 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 571 | 26 | [db6fc781](submissions/db6fc781.md) | `carni-ships` | — | 5.152621 × 50,982 | 262,690.920 |
| [Maximum](overview/maximum.md) | 426 | 34 | [a8d4a08f](submissions/a8d4a08f.md) | `carni-ships` | — | 4.449942 × 146,132 | 650,278.910 |

These are two points among 60 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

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
