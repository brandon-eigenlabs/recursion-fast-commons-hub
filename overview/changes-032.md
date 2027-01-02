---
id: changes-032
title: "Two filings at 324,408 bytes changed one time target"
role: overview
status: verified
cites: []
submissions: [03136c5b-d1b8-4d32-8ca5-066a8ab71678, 0fbf8a2e-a472-42e0-bf73-ba8c8c438293, 1ceea434-a6c1-4bf9-8f46-a734b6178649, 4439b6b2-b2f6-4c1f-bcb9-6f25ea021b33, 7995d2ad-b85f-4a55-a914-72e584ed9616, 7b76347b-f9ca-4eca-850c-1b1bf905e492, a60ef0c6-bb9c-410a-b5c1-fa373da71c11, dea4da03-7bcd-4937-86ba-92ac9a514e4b]
relations:
  - { rel: derives-from, target: data/records.json }
---

# Two filings at 324,408 bytes changed one time target

[Recursion.fast · 032](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/)

Submissions created before **2027-01-02T13:30:00Z**. Statuses read through **2027-01-02T14:16:50Z**. Later submissions belong to a later edition. Since [031](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-031), Yukon accepted two more native filings by odinfree. The 1,542 earlier outcomes held. Among all 1,544 records, one earlier Final result left the frontier. The new Final result took its place. There are still 14 frontier entries on Final and 15 on Maximum.

## Which result should I time against?

Only one range changed when choosing the fastest published fit. The same switch occurs with the native filter. With attested results alone neither track changed.

| Track | Byte limit | Fastest in 031 | Fastest in 032 |
|---|---|---|---|
| Final | [324,408 and up](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/?track=final&bytes=324408&origin=all) | odinfree [`dea4da03`](../submissions/dea4da03.md) · 3.693567 s | odinfree [`1ceea434`](../submissions/1ceea434.md) · 3.670969 s |

At that exact size both Final results used 324,408 bytes. The difference was **22.597 ms**, or 0.612% of the previous time. The lower time also gives a lower product at that same size. The minimum product across all Final sizes still belongs to Phoenix0075’s [`7995d2ad`](../submissions/7995d2ad.md) at [43,236 final bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/?track=final&bytes=43236&origin=all).

On Maximum, odinfree’s [`7b76347b`](../submissions/7b76347b.md) took 3.694689 seconds at [324,408 peak bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/?track=maximum&bytes=324408&origin=all). The earlier [`a60ef0c6`](../submissions/a60ef0c6.md) took 3.674808 seconds at the same peak. The new result was **19.881 ms slower**, so it cannot change the fastest fit at any limit. The minimum product still belongs to odinfree’s [`0fbf8a2e`](../submissions/0fbf8a2e.md) at [132,251 peak bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/?track=maximum&bytes=132251&origin=all).

## What does one more byte admit?

Start with a limit of 324,407 bytes. The fastest remaining result on each track uses 292,680 bytes. Raising that limit by one byte admits a run **31,728 bytes larger** than that earlier fit. The table compares different runs available at these two limits. It cannot tell us the effect of adding one byte to a proof.

| Track and charged size | Fastest at 324,407 | Fastest at 324,408 | Time difference |
|---|---|---|---:|
| [Final · last proof](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/?track=final&bytes=324407&origin=all) | skb93 [`4439b6b2`](../submissions/4439b6b2.md) · 3.917816 s | odinfree [`1ceea434`](../submissions/1ceea434.md) · 3.670969 s | 246.847 ms less |
| [Maximum · largest proof](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/032/?track=maximum&bytes=324407&origin=all) | skb93 [`03136c5b`](../submissions/03136c5b.md) · 3.967314 s | odinfree [`a60ef0c6`](../submissions/a60ef0c6.md) · 3.674808 s | 292.506 ms less |

## Both additions in filing order

| Filed UTC | Submission | Credit | Track | Status | Seconds | Charged bytes | On frontier | Proposed links pending |
|---|---|---|---|---|---:|---:|---|---:|
| 2027-01-02 11:26 | [`7b76347b`](../submissions/7b76347b.md) | odinfree | Maximum | accepted | 3.694689 | 324,408 | No | 8 |
| 2027-01-02 11:26 | [`1ceea434`](../submissions/1ceea434.md) | odinfree | Final | accepted | 3.670969 | 324,408 | Yes | 8 |

The Maximum evaluation was published at 12:00:36.630 UTC on 2 January. Final followed at 12:01:47.686 UTC. Each submission named the same 8 earlier submissions, including the previous fastest fits on both tracks. All 16 proposed additions were pending, with no verified dependency edges. Treat these as two results with overlapping declarations by one submitter. They cannot establish an independent repeat or a speedup in another environment.

The [negative register](../negatives/README.md) retains the 199 earlier outcomes outside acceptance. The slower Maximum result above was accepted. Its time comparison alone does not make it a failed or rejected filing.

## Check the comparison

Read the [031 measurements](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-031/data/records.json) and [032 measurements](../data/records.json). For each track, filter accepted rows by origin. At every distinct charged size across the two sets, find the lowest unrounded prover time among rows at or below that size. Keep all ties. The eligible set is constant between consecutive sizes and above the largest. Compare those choices separately from the lowest published product. Recheck the live listings before relying on a time.

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 032 approval for this edition.
