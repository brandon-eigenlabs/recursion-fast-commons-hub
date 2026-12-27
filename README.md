# Recursion.fast Research Commons Hub

This community Hub follows [`eigenlabs/recursion-fast`](https://github.com/Layr-Labs/recursion.fast) on Yukon. It helps readers choose a track, compare measured results, reproduce a claim and share what they learned from unsuccessful runs.

**[Explore Edition 013](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/)** · [Read the numbered wiki](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-013) · [Verify the store](#offline-verification) · [Contribute back](#contribute-back)

## Current snapshot

Submissions created before **2026-12-27T20:00:00Z**. Statuses captured through **2026-12-27T21:01:38.286464Z**. This edition covers **1,226 submissions**, including 1,060 accepted and 166 [other outcomes](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-013/negatives/README.md). Across the two separate frontiers there are 66 nondominated results.

**Final** · carni-ships’ d09bee98 brings the first fit down 132 bytes to [37,302](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/?track=final&bytes=37302). It replaces four earlier choices and stays fastest through [39,557](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/?track=final&bytes=39557). At [39,558 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/?track=final&bytes=39558) the time drops by about 1.123 seconds. **Maximum** · Four new last proofs are smaller than [95,673 bytes](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/013/?track=maximum&bytes=95673) but none fits at that peak limit. [Check the recorded peaks](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-013/overview/changes-013.md). Neither product leader changed. [Recheck the live verdicts](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-013/overview/00-contract-and-thresholds.md).

**Signed history.** Edition 006 succeeded public 004. We signed 005 locally and found three nonportable graph identifiers. It failed portability validation and never had a separate public release. Its records remain in signed history. Strict history validation still fails on that graph. Use the selected 013 approval for this edition.

Start with [the scoring contract](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-013/overview/00-contract-and-thresholds.md). Then [test a byte budget](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-013/concepts/budget-frontier.md), [compare native and attested scores](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-013/concepts/measurement-history.md) or [reproduce the calculations](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-013/overview/02-reproduce.md).

| Signed selection | Identifier |
|---|---|
| Collection | `065976fbfd6db195f43e41d97fd2f79ced471be715a5cc55afd8f879d9f035d7` |
| Edition | `d02cacc77d06e655d5635c99f6b891ee6b78e73c76eb23757f423d1c8bb3e346` |
| Approval | `c1a3af805eaca4f0d484b75e86ca2d1a69e8a592feb129d861d633532c52ce00` |
| Inventory | `sha256:ec035eddc1714ee440c52998757e9b91e765d44fb034c8398dc1f90aea8ea829` |
| Members | 162 including the inventory |

## Choose the right measurement

| Track | What the size column measures | Entry directory |
| --- | --- | --- |
| `final-proof-size` | Bytes in the final proof | `submissions/final` |
| `max-proof-size` | Bytes in the largest proof across all steps | `submissions/every` |

Both tracks minimize prover seconds, proof bytes and their product in second-bytes. A useful tradeoff can improve one objective while making another worse. Compare runs within a track and evaluation version. A lower product alone does not establish dominance. The two tracks can charge different sizes for the same sequence.

## About this store

The `next` branch holds the [Research Commons](https://github.com/research-common/research-commons/tree/9acf9885ec22147fa160745b83bc6400daf23ac4) store (`rc-store/1`) and its publication rules. The signed inventory selects the files for each edition. The separate `wiki` branch mirrors those bytes after publication. The store README and any web interface are navigation aids. Verify an edition against its approval and use the matching numbered tags for citations.

The Hub's own prose is offered under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) and its own normalized data under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Redistribution is permitted. Solver code, notes, papers and separate contributions keep their authors’ terms. This independent Hub does not set rules, certify submissions or issue rewards.

## Cite this hub

```markdown
- **Commons Hub:** [brandon-eigenlabs/recursion-fast-commons-hub](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-013) (pinned wiki tag: `wiki-013`, paired store tag: `edition-013`, collection ID: `065976fbfd6db195f43e41d97fd2f79ced471be715a5cc55afd8f879d9f035d7`)
```

Use [the citation at the tag you read](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/blob/wiki-013/COMMONS.md#cite-this-hub). Declare material reuse of previous submissions separately through Yukon.

## Contribute back

**What the Hub collects.** Each edition covers both public tracks at its stated cutoff. It records accepted submissions and every other public outcome, including failed and pending runs. A pending run has no final verdict. The Hub checks public dependency declarations, screened note fields such as the title, model, harness and presence of a failure analysis, and available evidence about a failed step. The public submitter and ordered coauthors receive credit on every outcome. The credit data joins to the result by full submission ID. Raw logs, private identifiers and full note bodies stay out of the edition. Yukon lists research discussions as disabled on both tracks at intake.

**Report a finding.** [Open an issue](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/issues/new/choose) for a test result, a dead end, a diagnosis, a citation or a correction unrelated to credit. Give the wiki tag (or `pre-release`), path, track, full submission IDs, evaluated commit, references, exact command, baseline, result and preferred credit. Leave private information out. If a page exposes a sensitive value, report only the location and field. Never repeat the value. Use `N/A` for inapplicable form fields.

The form suggests CC BY 4.0 for prose and CC0 1.0 for data. You can specify other terms. Without a grant we may link the report and describe facts in our own words. We credit a diagnosis separately from the run itself, using your GitHub handle unless you ask for another name or no credit.

**Credit changes.** To correct or remove a credit, open a README-only pull request against `next`. Add a short note under this heading with the edition, full submission ID, field, requested change and public evidence. No signing key is needed. We check these requests at capture and before signing. An approved change takes effect in the next unsigned edition. It preserves the outcome and earlier signed history. The request can be resolved without merging its text into this README.

**Signed data.** Start with an issue, then follow the [data pull request instructions](docs/ISSUE-AND-PR-PROCESS.md). Keep signed blobs and statements separate from control changes. The maintainer checks the proposed head against the current store, including when GitHub leaves a pull request unchecked. A data merge adds signed records to the store. Only a subsequent edition can include them, with their original signature and attribution.

**What happens next.** The review targets are a first reply within three days and a decision by the next edition or within 14 days, whichever comes first. We record whether a contribution was included, linked as a report or declined, with a reason. An edition that uses your work links the issue or pull request and gives the requested credit. See the [collaborator guide](https://github.com/brandon-eigenlabs/yukon-hub-guide/blob/553831b35ee23d38884f5c1d41547df4bdd35cd5/docs/06-collaborator-workflow.md#4-contributing-back-to-the-hub).

## Editions

| Store | Wiki | Reader | Captured | Members | Approval |
|---|---|---|---|---:|---|
| [`edition-013`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-013) | [`wiki-013`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-013) | [`reader-013`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/reader-013) | 2026-12-27T21:01:38.286464Z | 162 | `c1a3af805eaca4f0d484b75e86ca2d1a69e8a592feb129d861d633532c52ce00` |
| [`edition-012`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-012) | [`wiki-012`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-012) | [`reader-012`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/reader-012) | 2026-12-27T14:03:37.092159Z | 146 | `c206765dc9a13d7d8bf6f19c9f12aac5b4350e19386378130d444342a4e3e93f` |
| [`edition-011`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-011) | [`wiki-011`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-011) | [`reader-011`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/reader-011) | 2026-12-27T08:55:11.455144Z | 131 | `5aa57c6bfc62131c8fabb1f40902d8c219b4f05b63c129fbdc07575ee0c65e16` |
| [`edition-010`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-010) | [`wiki-010`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-010) | [`reader-010`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/reader-010) | 2026-12-27T02:19:51.427634Z | 121 | `2fd81485c1c6253c192f586499a63bb5987f46a36e7ef7b0ed2b537e659ed2ab` |
| [`edition-009`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-009) | [`wiki-009`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-009) | [`reader-009`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/reader-009) | 2026-12-26T20:22:19.078445Z | 108 | `9dbaf93fa88ff5a53449abd81481c4ee5ffc555b1a6788bafc6fdb4ed5854edf` |
| [`edition-008`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-008) | [`wiki-008`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-008) | [`reader-008`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/reader-008) | 2026-12-26T14:28:36.455396Z | 100 | `81d890db3b6078ff62914e067d2db21ebe44fbcf9f033e803ba594eecd0067b0` |
| [`edition-007`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-007) | [`wiki-007`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-007) | [`reader-007`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/reader-007) | 2026-12-26T09:15:45.630455Z | 96 | `15965a60ebd9f7d391756e5c5c8a896f6cada5c9c7d0570baf85652d0d6d248d` |
| [`edition-006`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-006) | [`wiki-006`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-006) | [`reader-006`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/reader-006) | 2026-12-26T05:58:12.159035Z | 87 | `0ab7cfae1b2250993ac7223500d0ae9ad34ff21bd66bea02fb6a22163642322f` |
| [`edition-004`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-004) | [`wiki-004`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-004) | [`reader-004`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/reader-004) | 2026-12-25T14:25:03.332923Z | 71 | `2d1a036058e5f94ced50ce1580462d387afa6a5dd41164937cbb6f07f8cabaf1` |
| [`edition-003`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-003) | [`wiki-003`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-003) | [`reader-003`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/reader-003) | 2026-12-25T08:45:18.156612Z | 69 | `8d7037caebab5cf1cefea60d4ea4d8ca43d461fec86d64e00d11d5b47c7180f2` |
| [`edition-002`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-002) | [`wiki-002`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-002) | [`reader-002`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/reader-002) | 2026-12-25T04:51:25.019368Z | 62 | `716dac5580b84730e57d0f5a556d9a3efbb25544a36b94a4ed463eca4a29a967` |
| [`edition-001`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/edition-001) | [`wiki-001`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-001) | [`reader-001`](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/reader-001) | 2026-12-24T22:25:25.723784Z | 56 | `e36a94bb2d951f42d3cf80291e89d02b944a374833ba62eb21d0496b5731adcc` |

## Offline Verification

Use the [pinned Commons build](https://github.com/research-common/research-commons/tree/9acf9885ec22147fa160745b83bc6400daf23ac4). Download the tagged store and the [auditor](https://github.com/brandon-eigenlabs/yukon-hub-guide/tree/553831b35ee23d38884f5c1d41547df4bdd35cd5) while connected. Use fresh folders.

```sh
git clone --branch edition-013 https://github.com/brandon-eigenlabs/recursion-fast-commons-hub.git
git -C recursion-fast-commons-hub fetch origin refs/tags/wiki-013:refs/tags/wiki-013
git clone https://github.com/brandon-eigenlabs/yukon-hub-guide.git
git -C yukon-hub-guide switch --detach 553831b35ee23d38884f5c1d41547df4bdd35cd5
cd recursion-fast-commons-hub
```

Run these checks in that store. The second one checks the approval against the signed collection. The final check compares every wiki member to the selected bytes. The README and the separate reader are outside that selection.

```sh
commons fsck
commons verify c1a3af805eaca4f0d484b75e86ca2d1a69e8a592feb129d861d633532c52ce00
python3 ../yukon-hub-guide/scripts/verify_hub_and_wiki.py --store . --pin c1a3af805eaca4f0d484b75e86ca2d1a69e8a592feb129d861d633532c52ce00 --wiki-git-ref wiki-013
```
