# Recursion.fast · Edition 009

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/009/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-009)

Submissions created before **2026-12-26T20:00:00Z**. Statuses read through **2026-12-26T20:22:19Z**. Later submissions belong to a later edition. Across both tracks, 1,004 of 1,162 were accepted and 158 had [other outcomes](negatives/README.md).

## What fits below the old minimum?

**Maximum** now has a fit at [95,741 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/009/?track=maximum&bytes=95741&origin=all), 243 bytes below the old minimum. With 220 more bytes, a second option cuts 341.025 ms from the recorded time. Its last proof is smaller, yet its peak is larger. Use the peak for this track.

**Final** now has one fastest fit across two former ranges. At [39,185 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/009/?track=final&bytes=39185&origin=all) the new choice is 112 bytes smaller and 30.460 ms faster than the previous choice at 39,297. Neither product leader changed.

| Track | Limit in bytes, inclusive | Fastest in 008 | Fastest in 009 | Seconds in 009 | Time saved in ms |
|---|---:|---|---|---:|---:|
| Maximum | [95,741–95,960](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/009/?track=maximum&bytes=95741&origin=all) | No fit | carni-ships · [fbef59d5](submissions/fbef59d5.md) | 40.567051 | — |
| Maximum | [95,961–95,983](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/009/?track=maximum&bytes=95961&origin=all) | No fit | GumbiiDigital · [6bd7659c](submissions/6bd7659c.md) | 40.226026 | — |
| Final | [39,185–39,296](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/009/?track=final&bytes=39185&origin=all) | carni-ships · [e3d5ddc9](submissions/e3d5ddc9.md) | carni-ships · [af69df02](submissions/af69df02.md) | 30.037251 | 48.408 |
| Final | [39,297–39,557](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/009/?track=final&bytes=39297&origin=all) | carni-ships · [e2a865ba](submissions/e2a865ba.md) | carni-ships · [af69df02](submissions/af69df02.md) | 30.037251 | 30.460 |

[Check the boundaries and the five timeouts](overview/changes-009.md) · Recheck live [Final](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions) and [Maximum](https://api.yukon.org/api/benchmarks/f2785f73-5e8d-4c08-806c-a8b4e0869a72/submissions) before relying on these individual measurements.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 009 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 574 | 26 | [db6fc781](submissions/db6fc781.md) | `carni-ships` | — | 5.152621 × 50,982 | 262,690.920 |
| [Maximum](overview/maximum.md) | 430 | 36 | [a8d4a08f](submissions/a8d4a08f.md) | `carni-ships` | — | 4.449942 × 146,132 | 650,278.910 |

These are two points among 62 tradeoffs. Use the full values in [the data](data/records.json) for calculations. Times and products above are rounded.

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
