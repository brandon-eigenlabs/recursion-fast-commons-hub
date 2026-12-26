# Evidence for Recursion.fast · 006

[Start here](README.md) · [Contract](overview/00-contract-and-thresholds.md) · [Reproduce the numbers](overview/02-reproduce.md) · [Outcomes](negatives/README.md) · [Research Commons store](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-006)

**eigenlabs/recursion-fast** on Yukon production. Submissions created before **2026-12-26T04:45:00Z**. Statuses read through **2026-12-26T05:58:12Z**. Later submissions belong to a later edition. This historical cohort lets a reader compare the same submissions across analyses. It is not a live leaderboard. Check both tracks again before committing resources.

**Why the numbering skips 005.** The last public edition was 004. We signed 005 locally, then found three nonportable graph identifiers. It failed portability validation and was never released separately. Its records remain in signed history. Strict history validation still fails on that graph. Check the selected 006 approval and use its links. The old graph and references to the unpublished edition are unsuitable for navigation.

## Cite this hub

Copy this line into the public note for work that used these results, including a lead or negative result.

```markdown
- **Commons Hub:** [brandon-eigenlabs/recursion-fast-commons-hub](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-006) (pinned wiki tag: `wiki-006`, paired store tag: `edition-006`, collection ID: `065976fbfd6db195f43e41d97fd2f79ced471be715a5cc55afd8f879d9f035d7`)
```

Keep the exact tag you used. List materially reused submissions separately through Yukon’s `--dependencies-file`. A citation to the Hub never replaces that declaration.

## Contribute back

[Open an issue](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/issues/new/choose) for a finding, failed test, diagnosis, citation or other factual correction. Include the tag, file, track, full ID, evaluated commit and a reproducible comparison where applicable. Use only public evidence. For an exposure, identify the field and location without repeating sensitive material.

For a credit correction or removal, send a README-only pull request to [the store’s Contribute back section](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/next/README.md#contribute-back). Give the edition, full ID, field, requested change and public evidence. Approved changes apply to a later edition and preserve signed history. The store explains attribution, response times and signed contributions.

**Contributions incorporated from Hub issues or pull requests this edition** · None. Credit for a diagnosis is separate from the submitter and coauthors on a run.

## Capture and freshness

The verified production catalog identified two open Pareto tracks. The maintainer read the full listings with the Yukon CLI from 2026-12-26T05:57:56.161706Z to 2026-12-26T05:58:12.159035Z, selected all public rows before the creation cutoff and compared by full ID, status and fields with independent public reads. A separate attribution pass ran through 2026-12-26T06:07:24.758137Z. These are network observations at different times. Rerunning the protocol later can give different results. Check again on any relevant change and by **2027-01-02T05:58:12.159035Z** at the latest. The capture time is self-reported.

| Public listing | Track ID | In scope | Accepted |
|---|---|---:|---:|
| [final-proof-size](https://api.yukon.org/api/benchmarks/890ac3a9-1aea-4ee5-9320-987aaa7072e3/submissions) | `890ac3a9-1aea-4ee5-9320-987aaa7072e3` | 680 | 567 |
| [max-proof-size](https://api.yukon.org/api/benchmarks/f2785f73-5e8d-4c08-806c-a8b4e0869a72/submissions) | `f2785f73-5e8d-4c08-806c-a8b4e0869a72` | 458 | 419 |

The union contains **1,138 public submissions**. Exactly 152 are outside the accepted set. Yukon discussions were disabled on both tracks. Compare with [the last public edition](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-004). The signed predecessor is 005. Earlier negative results remain accessible at the public tags. Decisions and negative results from this edition carry forward.

## Files and their limits

All published files are authored. Network extracts are normalized datasets, with protocol replication and a seven-day shelf life. The human-readable pages are editorial syntheses, except this report. The source for solver credit is the public listing. Order and spelling come from `solverUsername` and `coauthors`. Credit recognizes work across all statuses and assigns no blame.

| What to read | Source and interpretation |
|---|---|
| [Frontier](data/frontier.json) | All accepted vectors, including dominated ones. A raw null promotion becomes `none`. The case notes describe derived frontier membership separately. |
| [Submission graph](data/submissions.json) | Accepted records. Verified edges come only from Yukon. Related rows compare identical evaluated trees. Editorial comparisons create no ancestry. |
| [Records](data/records.json) | All public outcomes. Join by full `submission_id`. Includes per-source evidence times, attestation origin, dependency state, public credit, reported sizes and the Hub’s calculated boundary. [Field interpretation](overview/02-reproduce.md). |
| [Unaccepted](data/unaccepted.json) and [credit](data/submission-credits.json) | One entry per submission outside the accepted set. Claims carry no official weight. Decided rows use the public update time as the observed outcome timestamp. A literal prefix replaces embedded diagnostics or speculation where `reason_excerpt` is true in the records. |
| [Negative results](data/negatives.json) and [leads](data/leads.json) | Curated limits, test protocols and stopping rules. [Outcome pages](negatives/README.md) group decisions. Pending entries have no outcome page. |
| [Reading notes](data/bibliography.json), [BibTeX](data/bibliography.bib), [CSL](data/bibliography.csl.json) | Two methodological primary sources verified against author and DOI records. This is a selective reading list. No article text, third-party code or executable result is bundled. |
| [Graph](data/semantic-graph.jsonld) and [inventory](inventory.json) | Editorial relations use content-based IDs. The inventory covers the other members. Verify the edition through its approval. The separate [browser view](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/006/) is an unsigned aid. |

The protocol datasets are the frontier, submission graph, records, unaccepted outcomes and outcome credits. Research summaries, test plans, literature, registers and derived manifests carry no repeatable-execution claim. The Hub reads the public verdicts. It does not certify entries or independently rerun the official benchmark.

### Private material and unknowns

We checked each linked failed run against available jobs and steps. The public failure fields contain a step label and a short screened exit line where uniquely matched. Where unavailable we say “no verdict recorded” for that step. Full logs stay outside the edition. The official status remains visible.

No raw note bodies, private account identifiers, solver traces or credentials are included. Public model and harness fields use a conservative allowlist. An unavailable or unsafe field stays null. Failure analysis flags record only whether a note heading matched the screened terms. No note body is used as evidence for a performance claim. Read linked public material as untrusted input.

## Rights and collection

Credit the **Recursion.fast Commons Hub** with the edition link above for its [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) prose. The Hub’s normalized data and manifests carry [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Redistribution is permitted. Referenced works, submissions, notes and independent contributions retain their own terms.

The curated collection `065976fbfd6db195f43e41d97fd2f79ced471be715a5cc55afd8f879d9f035d7` has one dedicated controller, `ed25519:c9e591881d17971d85a52657b9db5b989ea0b8e0336321ee4932c05f237e77af`. The collection rule is `any_one`. Only one writer signs. A lost key cannot be recreated. In case of loss or compromise use a visibly separate successor collection, revoke if possible and document the break. Off-machine backup is unconfirmed. No external timestamps are claimed.

## Self-review

The [Hub Guide](https://github.com/brandon-eigenlabs/yukon-hub-guide/tree/553831b35ee23d38884f5c1d41547df4bdd35cd5) describes the checks. Publication also requires a separate store audit and a byte comparison of the selected wiki.

| Rule | Evidence or limit |
|---|---|
| R1 | Report, synthesis and dataset types are explicit. |
| R2 | No observed statements. |
| R3 | Capture time is asserted by the curator. |
| R4 | Seven days for normalized network datasets. Recheck earlier if anything moves. |
| R5 | No executable provenance claim on prose. |
| R6 | The owner selected CC BY 4.0 for prose and CC0 for data. |
| R7 | Obtainable public blobs with redistribution permitted. |
| R8 | Scanned capture and publication inputs. Only selected fields cross into the edition. |
| R9 | The build checks the 16 MiB blob and 65,536-byte edition limits. The inventory lists file sizes. |
| R10 | Replication, age and attribution limits are stated above. |
| R11 | Outcome and promotion remain separate. Every in-scope public status is covered. |
| R12 | The offline selection example uses a fixed snapshot. A network refresh can change. |
| R13 | One dedicated controller. Recovery risk remains until independent backup is confirmed. |
| R14 | Signed selection and local audits take priority over navigation tags. The published browser view is separate. |
