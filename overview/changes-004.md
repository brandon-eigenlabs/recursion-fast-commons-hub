---
id: changes-004
title: "Which result fit 140,000 bytes on Maximum in 004?"
role: overview
status: verified
cites: []
submissions: [64522518-81cf-40b5-8ab5-71eae14fbd12, 3d2d9694-efb8-4e52-bbda-eb188bcee58e, 2639c02e-abde-4dbf-acc3-8745d3c661d2, 8b6433fc-2430-45ed-8fc4-cee7ff49fea3, 76b340f5-3a31-4b1e-a4f5-0c1ad0d4d298, b7ffc3b7-2126-4c38-b6c2-7747f1d75fde, 7045977d-7b83-489a-a9e3-3d69990c8de2, c6dc5879-ad86-4fda-9dde-12826e3f4139, aceb790f-79a7-4f1d-b7ac-5044f6eebc16]
relations:
  - { rel: related, target: overview/changes-026.md }
---

# Which result fit 140,000 bytes on Maximum in 004?

[Recursion.fast · 026](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/026/)

**Historical comparison for [004](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-004/overview/changes-004.md).** Results and limits below refer to that edition. Local case links open updated accounts. [Compare 026 with 025](changes-026.md).

Submissions created before **2026-12-25T14:00:00Z**. Statuses read through **2026-12-25T14:25:03Z**. Later submissions belong to a later edition.

**For native measurements**, choose [`2639c02e`](../submissions/2639c02e.md) · `carni-ships` · 16.192875 s. This changes the answer for every Maximum limit from **120,864 through 143,381 bytes**, inclusive. The same limit with [both origins](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/004/?track=maximum&bytes=140000&origin=all) still selects [`7045977d`](../submissions/7045977d.md) · `ArthurOstapenko` · 9.857596 s, an attested result at 134,413 bytes. [Compare Native only](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/004/?track=maximum&bytes=140000&origin=native).

## The same 120,864 bytes in three editions

Each edition link opens the native view at 140,000 bytes. These are the fastest qualifying published times. All three charge exactly 120,864 bytes.

| Edition | Case | Submitted by | Prover seconds |
|---|---|---|---:|
| [002](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/002/?track=maximum&bytes=140000&origin=native) | [`64522518`](../submissions/64522518.md) | `yudduy` | 16.252516840584576 |
| [003](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/003/?track=maximum&bytes=140000&origin=native) | [`3d2d9694`](../submissions/3d2d9694.md) | `carni-ships` | 16.207529881969094 |
| [004](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/004/?track=maximum&bytes=140000&origin=native) | [`2639c02e`](../submissions/2639c02e.md) | `carni-ships` | 16.192875301465392 |

**The difference since 003 is 14.655 ms.** Both carni-ships submissions declare yudduy’s [`64522518`](../submissions/64522518.md). Neither has a verified parent edge. A shared declaration and two individual timings cannot establish independent replication or a repeatable gain. [How to test repeatability](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-004/leads/repeatability.md).

**One byte either way.** Compare [120,863](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/004/?track=maximum&bytes=120863&origin=native) with [120,864](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/004/?track=maximum&bytes=120864&origin=native) and [143,381](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/004/?track=maximum&bytes=143381&origin=native) with [143,382](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/004/?track=maximum&bytes=143382&origin=native). Just below the range the earlier [c6dc5879](https://api.yukon.org/api/submissions/c6dc5879-ad86-4fda-9dde-12826e3f4139) still wins. Just above it [aceb790f](https://api.yukon.org/api/submissions/aceb790f-79a7-4f1d-b7ac-5044f6eebc16) still wins.

## Why the new result is missing from the full frontier

Two attested measurements at 116,052 bytes beat the new native result on all three coordinates. The combined winner at 140,000 bytes is faster too, but needs more space. Remove attested measurements **before** computing the native frontier. Filtering an existing frontier discards the answer.

| Track | Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---|---:|---:|---:|---|
| Maximum | [2639c02e](https://api.yukon.org/api/submissions/2639c02e-abde-4dbf-acc3-8745d3c661d2) | `carni-ships` | — | native | 16.192875 | 120,864 | 1,957,135.680 | [0c3c81d868](https://github.com/Layr-Labs/recursion.fast/commit/0c3c81d868140fbc0a1e53c7fa23f97ffd3e2de1) |
| Maximum | [76b340f5](https://api.yukon.org/api/submissions/76b340f5-3a31-4b1e-a4f5-0c1ad0d4d298) | `yukonautominer` | — | attested | 15.653069 | 116,052 | 1,816,569.979 | [0d6717d72c](https://github.com/Layr-Labs/recursion.fast/commit/0d6717d72cb9a13baec81b99a617ccafcab3ae22) |
| Maximum | [b7ffc3b7](https://api.yukon.org/api/submissions/b7ffc3b7-2126-4c38-b6c2-7747f1d75fde) | `carni-ships` | — | attested | 15.872655 | 116,052 | 1,842,053.313 | [a480163290](https://github.com/Layr-Labs/recursion.fast/commit/a480163290f7a23e57e1ce7df30c9ed68dd3fc25) |
| Maximum | [7045977d](https://api.yukon.org/api/submissions/7045977d-7b83-489a-a9e3-3d69990c8de2) | `ArthurOstapenko` | — | attested | 9.857596 | 134,413 | 1,324,988.987 | [a320c5084b](https://github.com/Layr-Labs/recursion.fast/commit/a320c5084b96ff1e28c82becb204f5b864070415) |

[See the two evidence channels](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-004/concepts/measurement-history.md) · [All Maximum tradeoffs](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-004/overview/maximum.md)

## What held up from 003?

Every recorded field for the 1,102 earlier submissions matches [003](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-003/data/records.json). No Final choice changed. Both tracks keep their product minima and their full frontiers, with 21 points on Final and 30 on Maximum. All six ranges that changed between 002 and 003 with both origins included [still give the 003 answers](changes-003.md). No attested-only choice changed in either interval.

The other arrival, [8b6433fc-2430-45ed-8fc4-cee7ff49fea3](https://api.yukon.org/api/submissions/8b6433fc-2430-45ed-8fc4-cee7ff49fea3) by `carni-ships`, [failed on Final](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-004/negatives/outcome-failed-run.md). The job names the combined certification, verification and measurement step. That does not isolate a cause. There is no official vector to rank. Attribution returned HTTP 404, so any parentage remains unknown.

**Reproduce it.** Compare [002](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-002/data/records.json), [003](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-003/data/records.json) and [004](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-004/data/records.json). For each track and origin filter, keep accepted records within the limit. Order by unrounded time, charged size and full ID. Repeat at every distinct size in the union of the two editions under comparison. Between successive sizes the set of eligible rows stays fixed.

[Reproduction steps](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-004/overview/02-reproduce.md) · [Earlier byte limits](changes-002.md) · [All other outcomes](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-004/negatives/README.md)
