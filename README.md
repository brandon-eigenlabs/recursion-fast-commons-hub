# Recursion.fast · Edition 010

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-010)

Submissions created before **2026-12-27T02:00:00Z**. Statuses read through **2026-12-27T02:19:51Z**. Later submissions belong to a later edition. Across both tracks, 1,018 of 1,176 were accepted and 158 had [other outcomes](negatives/README.md).

## Will a proof fit in 38,000 bytes?

**Final** now has one that fits with 189 bytes to spare. The minimum fell by 1,349 bytes to [37,811](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=final&bytes=37811&origin=all). At [51,351 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=final&bytes=51351&origin=all) a new choice cuts the recorded time by 17.387 ms, while the smaller proof still has the better product.

**Maximum** changes at a single byte. At [144,131](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=maximum&bytes=144131&origin=all) the new choice takes 577.114 ms less than the old one. At 144,132 the comparison changes because a different result already fit in 009. Neither product leader changed.

| Track | Limit in bytes, inclusive | Fastest in 009 | Fastest in 010 | Seconds in 010 | Difference in ms |
|---|---:|---|---|---:|---:|
| Final | [37,811–39,159](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=final&bytes=37811&origin=all) | No fit | carni-ships · [edc07871](submissions/edc07871.md) | 30.087576 | — |
| Final | [39,160–39,164](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=final&bytes=39160&origin=all) | GumbiiDigital · [fa775574](submissions/fa775574.md) | carni-ships · [edc07871](submissions/edc07871.md) | 30.087576 | 102.097 |
| Final | [51,351–51,847](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=final&bytes=51351&origin=all) | carni-ships · [db6fc781](submissions/db6fc781.md) | GumbiiDigital · [ffa91be3](submissions/ffa91be3.md) | 5.135234 | 17.387 |
| Maximum | [144,131](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=maximum&bytes=144131&origin=all) | carni-ships · [254e3548](submissions/254e3548.md) | newjordan · [543b99d5](submissions/543b99d5.md) | 5.175730 | 577.114 |
| Maximum | [144,132–144,355](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=maximum&bytes=144132&origin=all) | carni-ships · [05ee54a9](submissions/05ee54a9.md) | newjordan · [543b99d5](submissions/543b99d5.md) | 5.175730 | 117.336 |
| Maximum | [144,356–144,381](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/010/?track=maximum&bytes=144356&origin=all) | carni-ships · [05ee54a9](submissions/05ee54a9.md) | newjordan · [d502741b](submissions/d502741b.md) | 5.024959 | 268.106 |

[Compare the six ranges and check the recorded differences](overview/changes-010.md) · Check live [Final](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions) and [Maximum](https://api.yukon.org/api/benchmarks/f2785f73-5e8d-4c08-806c-a8b4e0869a72/submissions) before relying on individual runs.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 010 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 580 | 27 | [db6fc781](submissions/db6fc781.md) | `carni-ships` | — | 5.152621 × 50,982 | 262,690.920 |
| [Maximum](overview/maximum.md) | 438 | 37 | [a8d4a08f](submissions/a8d4a08f.md) | `carni-ships` | — | 4.449942 × 146,132 | 650,278.910 |

These are two points among 64 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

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
