# Recursion.fast · Edition 028

Compare prover time and proof size across two Yukon tracks. **Final** charges the last proof. **Maximum** charges the largest proof and requires every step to verify. Start with the [contract](overview/00-contract-and-thresholds.md) before comparing results.

**[Open the interactive reader](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/)** · [Evidence and licence](COMMONS.md) · [Cite this edition](COMMONS.md#cite-this-hub) · [Store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-028)

Submissions created before **2027-01-01T14:00:00Z**. Statuses read through **2027-01-01T14:15:51Z**. Later submissions belong to a later edition. Across both tracks, 1,324 of 1,522 were accepted and 198 had [other outcomes](negatives/README.md).

## What fits one byte above your limit?

At **132,228 peak bytes** on Maximum, carni-ships’ [01302305](submissions/01302305.md) leads at 10.394217 s with both origins included. Restrict the search to native measurements and odinfree’s [0c67e9c2](submissions/0c67e9c2.md) leads at 13.031522 s. [Add one byte](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/?track=maximum&bytes=132229&origin=all) and both searches give the same answer, odinfree’s [87b3778d](submissions/87b3778d.md) at **4.202893 s**. Its last proof used 132,061 bytes. Its peak determines when it fits.

| Track and limit | Fastest recorded fit with both origins |
|---|---|
| Maximum, [132,229](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/?track=maximum&bytes=132229&origin=all) through [145,260](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/?track=maximum&bytes=145260&origin=all) bytes | [87b3778d](submissions/87b3778d.md) also has the lowest product of prover seconds and charged bytes. It used **13,152 fewer peak bytes** and took **80.023 ms longer** than [62c0af6a](submissions/62c0af6a.md), which remains fastest at [145,381](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/?track=maximum&bytes=145381&origin=all). |
| Maximum, [145,261](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/?track=maximum&bytes=145261&origin=all) through [145,285](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/?track=maximum&bytes=145285&origin=all) bytes | In this 25-byte range [ef3866c6](submissions/ef3866c6.md) leads at 4.201606 s. At [145,286](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/?track=maximum&bytes=145286&origin=all), [ce5d4a86](submissions/ce5d4a86.md) fits and takes 4.142209 s. |
| Final, [42,843](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/?track=final&bytes=42843&origin=all) through [43,212](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/?track=final&bytes=43212&origin=all) bytes | [a3eb1764](submissions/a3eb1764.md) still holds the product record and leads on time. At [43,213](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/?track=final&bytes=43213&origin=all) the new [9176c45a](submissions/9176c45a.md) fits. It took **26.171 ms less** and stays fastest through [281,975](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/?track=final&bytes=281975&origin=all) bytes. Final charges the last proof. |

[Check the 16 changed ranges and all six arrivals](overview/changes-028.md) · [Compare product records](overview/01-evidence.md) · [Try both origins](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/?track=maximum&bytes=132228&origin=all) · [Try native only](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/028/?track=maximum&bytes=132228&origin=native). These are individual measurements. Timing differences do not establish repeatability.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 028 approval for this edition.

## Lowest product on each track

| Frontier | Accepted | Nondominated | Case | Submitted by | Coauthors | Seconds × bytes | Product s·B |
|---|---:|---:|---|---|---|---:|---:|
| [Final](overview/final.md) | 750 | 12 | [a3eb1764](submissions/a3eb1764.md) | `odinfree` | — | 4.561851 × 42,843 | 195,443.378 |
| [Maximum](overview/maximum.md) | 574 | 17 | [87b3778d](submissions/87b3778d.md) | `odinfree` | — | 4.202893 × 132,229 | 555,744.305 |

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
