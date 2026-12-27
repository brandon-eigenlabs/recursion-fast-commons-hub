# Recursion.fast · Edition 011

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/011/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-011)

Submissions created before **2026-12-27T08:00:00Z**. Statuses read through **2026-12-27T08:55:11Z**. Later submissions belong to a later edition. Across both tracks, 1,031 of 1,194 were accepted and 163 had [other outcomes](negatives/README.md).

## What fits now?

**Final** now fits in [37,688 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/011/?track=final&bytes=37688&origin=all), 123 fewer than in 010. At [37,811](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/011/?track=final&bytes=37811&origin=all), the old minimum still wins on time. Which one you want depends on whether you need the shortest run or a smaller product.

**Maximum** now fits at [95,739 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/011/?track=maximum&bytes=95739&origin=all). Two more bytes admit a faster proof. Farther up the curve, check [145,309](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/011/?track=maximum&bytes=145309&origin=all) and [145,310](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/011/?track=maximum&bytes=145310&origin=all). Each selects a different new result. Neither track changed its lowest product.

| Track | Limit in bytes, inclusive | Fastest in 010 | Fastest in 011 | Seconds in 011 | Difference in ms |
|---|---:|---|---|---:|---:|
| Final | [37,688–37,810](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/011/?track=final&bytes=37688&origin=all) | No fit | carni-ships · [8e1f08e2](submissions/8e1f08e2.md) | 30.178961 | — |
| Maximum | [95,739–95,740](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/011/?track=maximum&bytes=95739&origin=all) | No fit | GumbiiDigital · [9998d58f](submissions/9998d58f.md) | 41.993925 | — |
| Maximum | [145,307–145,309](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/011/?track=maximum&bytes=145307&origin=all) | carni-ships · [7ac9f1da](submissions/7ac9f1da.md) | carni-ships · [597d9536](submissions/597d9536.md) | 4.487004 | 52.884 |
| Maximum | [145,310–145,334](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/011/?track=maximum&bytes=145310&origin=all) | GumbiiDigital · [5beb64e8](submissions/5beb64e8.md) | carni-ships · [0fd6e264](submissions/0fd6e264.md) | 4.477872 | 54.413 |
| Maximum | [145,335–145,346](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/011/?track=maximum&bytes=145335&origin=all) | carni-ships · [0187e50b](submissions/0187e50b.md) | carni-ships · [0fd6e264](submissions/0fd6e264.md) | 4.477872 | 49.684 |
| Maximum | [145,347–145,557](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/011/?track=maximum&bytes=145347&origin=all) | carni-ships · [0187e50b](submissions/0187e50b.md) | carni-ships · [c7ca55bd](submissions/c7ca55bd.md) | 4.474891 | 52.665 |

[Compare the six ranges and the outcome changes](overview/changes-011.md) · Recheck the live [Final](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions) and [Maximum](https://api.yukon.org/api/benchmarks/f2785f73-5e8d-4c08-806c-a8b4e0869a72/submissions) listings before using these limits.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 011 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 584 | 28 | [db6fc781](submissions/db6fc781.md) | `carni-ships` | — | 5.152621 × 50,982 | 262,690.920 |
| [Maximum](overview/maximum.md) | 447 | 39 | [a8d4a08f](submissions/a8d4a08f.md) | `carni-ships` | — | 4.449942 × 146,132 | 650,278.910 |

These are two points among 67 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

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
