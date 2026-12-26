# Recursion.fast · Edition 007

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-007)

Submissions created before **2026-12-26T08:00:00Z**. Statuses read through **2026-12-26T09:15:45Z**. Later submissions belong to a later edition. Across both tracks, 994 of 1,147 were accepted and 153 had [other outcomes](negatives/README.md).

## Which proof fits a smaller limit?

The smallest **Final** proof fell by 137 bytes to **[39,160](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=final&bytes=39160&origin=all)**. The smallest **Maximum** proof fell by 328 bytes to **[95,984](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=95984&origin=all)**. GumbiiDigital submitted both. Neither replaced the lowest product on its track.

**One byte changes the choice.** At [145,809 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=145809&origin=all) on Maximum, GumbiiDigital’s 6bcae4b0 is fastest in this snapshot. At [145,810](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=145810&origin=all), carni-ships’ 57e49550 records about 1.02 ms less but has a larger product. The published times do not establish a repeatable speedup.

### Seven ranges changed since 006

| Track | Limit in bytes, inclusive | 006 | 007 | New time in seconds |
|---|---:|---|---|---:|
| Final | [39,160–39,296](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=final&bytes=39160&origin=all) | No fit | GumbiiDigital · [fa775574](submissions/fa775574.md) | 30.189673 |
| Final | [48,434–48,689](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=final&bytes=48434&origin=all) | yudduy · [fdac5943](submissions/fdac5943.md) | carni-ships · [941f0e95](submissions/941f0e95.md) | 10.160488 |
| Maximum | [95,984–96,311](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=95984&origin=all) | No fit | GumbiiDigital · [aa50fc02](submissions/aa50fc02.md) | 38.592738 |
| Maximum | [145,558–145,631](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=145558&origin=all) | carni-ships · [0187e50b](submissions/0187e50b.md) | carni-ships · [f89ea8bb](submissions/f89ea8bb.md) | 4.472430 |
| Maximum | [145,632–145,690](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=145632&origin=all) | carni-ships · [65bf4793](submissions/65bf4793.md) | carni-ships · [f89ea8bb](submissions/f89ea8bb.md) | 4.472430 |
| Maximum | [145,691](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=145691&origin=all) | carni-ships · [069d9b23](submissions/069d9b23.md) | carni-ships · [f89ea8bb](submissions/f89ea8bb.md) | 4.472430 |
| Maximum | [145,810–146,131](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/007/?track=maximum&bytes=145810&origin=all) | GumbiiDigital · [6bcae4b0](submissions/6bcae4b0.md) | carni-ships · [57e49550](submissions/57e49550.md) | 4.467307 |

These results hold with both origins or with native measurements alone. The attested choices held throughout. [Check the comparisons and the rejected output](overview/changes-007.md). Before relying on this snapshot, check [Final](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions) and [Maximum](https://api.yukon.org/api/benchmarks/f2785f73-5e8d-4c08-806c-a8b4e0869a72/submissions) for newer results.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 007 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 570 | 25 | [db6fc781](submissions/db6fc781.md) | `carni-ships` | — | 5.152621 × 50,982 | 262,690.920 |
| [Maximum](overview/maximum.md) | 424 | 34 | [a8d4a08f](submissions/a8d4a08f.md) | `carni-ships` | — | 4.449942 × 146,132 | 650,278.910 |

These are two points among 59 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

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
