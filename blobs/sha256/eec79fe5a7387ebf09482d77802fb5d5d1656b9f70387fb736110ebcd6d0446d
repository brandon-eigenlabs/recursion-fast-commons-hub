---
id: 02-reproduce
title: "Reproduce the selection offline"
role: overview
status: verified
cites: []
submissions: []
relations:
  - { rel: derives-from, target: data/records.json }
  - { rel: derives-from, target: data/submissions.json }
---

# Reproduce the selection offline

[Recursion.fast · 023](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/023/)

Use a verified copy of [wiki-023](https://github.com/brandon-eigenlabs/recursion-fast-commons-hub/tree/wiki-023). From its root run this Python 3 example. It reads the data files only. It never downloads or runs a solver’s code.

```python
import json
from pathlib import Path

data = json.loads(Path("data/records.json").read_text(encoding="utf-8"))
rows = data["records"]
assert len({r["submission_id"] for r in rows}) == len(rows)

def xyz(r):
    v = r["vector"]
    return float(v["score"]), float(v["prover_time_s"]), v["proof_size_bytes"]

def beats(u, v):
    return u != v and all(a <= b for a, b in zip(u, v))

for track, cap in [("final-proof-size", 50981), ("max-proof-size", 140000)]:
    eligible = [r for r in rows if r["track"] == track and r["status"] == "accepted"]
    for native in (False, True):
        group = [r for r in eligible if not native or r["origin"] == "native"]
        values = [xyz(r) for r in group]
        assert all(s == t * b for s, t, b in values)
        front = [r for r in group if not any(beats(u, xyz(r)) for u in values)]
        fits = [r for r in front if xyz(r)[2] <= cap]
        pick = min(fits, key=lambda r: (*xyz(r)[1:], r["submission_id"]), default=None)
        print(track, native, len(front), pick["submission_id"] if pick else "none")
```

| Track | Native only | Boundary rows | Fastest eligible ID prefix |
|---|---|---:|---|
| Final | False | 12 | `140b8393` |
| Final | True | 12 | `140b8393` |
| Maximum | False | 32 | `7045977d` |
| Maximum | True | 26 | `0c67e9c2` |

The code compares published values as binary64 numbers. Decimal strings preserve round trips from the JSON numeric fields. The judgment product equals time multiplied by bytes at that precision for each accepted row. On **1168** rows the separate `officialScore` differs slightly. Keep it for inspection as `official_score`. It never breaks ties. Public metrics have no extra exact-score field in this cohort.

## Trace a result to source

1. Start with a full UUID in [records](../data/records.json). Append it to `https://api.yukon.org/api/submissions/`. Check the benchmark, status, evaluated commit, validity and score evidence and the three-number judgment. Compare the credited public handles. Live records can change.
2. On both tracks every accepted submission’s `submissionCommitSha` equals its `evaluatedCommitSha`. The Hub checked the commit objects and read each root tree from the public source repository. In that repository, `git show -s --format=%T <evaluated-commit>` reproduces the tree ID. Do not execute candidate code to check this fact. A missing submitted commit on a rejected run does not erase its evaluated commit.
3. Read [the final workflow](https://github.com/Layr-Labs/recursion.fast/blob/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13/.github/workflows/benchmark-final.yml) or [the every workflow](https://github.com/Layr-Labs/recursion.fast/blob/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13/.github/workflows/benchmark-every.yml) at the relevant source. Follow the literal runner pin, then `RF_HARNESS_COMMIT`. The current scoring source is [58c98d9ae4](https://github.com/Layr-Labs/recursion.fast/commit/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13). [Why older validity can coexist with it](../concepts/measurement-history.md).

| Source | Runner workflow | Pinned harness and season |
|---|---|---|
| [58c98d9ae4](https://github.com/Layr-Labs/recursion.fast/blob/58c98d9ae4a8b44c6fe79f7a75d7cfe06b75bc13/benchmark.json) | [b744580735](https://github.com/Layr-Labs/recursion.fast/blob/b744580735d74e5b74130557761ec983300ca10f/.github/workflows/benchmark-runner.yml) | [e321d11038](https://github.com/Layr-Labs/recursion.fast/blob/e321d110381647f6257e4f59446863b91f567340/harness/season.toml) |
| [8dc3fb349c](https://github.com/Layr-Labs/recursion.fast/blob/8dc3fb349c19efcf1b7d4fa622efbac6a48ebde6/benchmark.json) | [e6f5c43aff](https://github.com/Layr-Labs/recursion.fast/blob/e6f5c43aff6d430a59fba3578322c2dbf9e20250/.github/workflows/benchmark-runner.yml) | [7a8c1291ac](https://github.com/Layr-Labs/recursion.fast/blob/7a8c1291ac2913f5dc7989bbbe9a3ff95e6cf374/harness/season.toml) |

## Read status before origin

The record field `origin` preserves Yukon’s `evaluation.origin`. Restrict to `status == "accepted"` before comparing measurements. A rejection can also have a `native` evaluation, sometimes under an older scoring revision. It has no official vector. Use `score_source_ref` for the scoring revision and `validity_source_ref` for the validity evidence.

## Attribution is a separate check

For every full ID read the public `/attribution` endpoint under its submission URL through its final cursor. Compare `submissionId` across pages. The authenticated production listings and independently read public responses supplied the coverage check.

| Response | Rows | How to interpret it |
|---|---:|---|
| Listed dependencies | 1363 | Read the declared IDs as candidates for inspection. |
| Explicitly empty | 17 | A provided list of length zero. |
| No declaration | 23 | The endpoint responded. No list was supplied. |
| HTTP 404 | 64 | The endpoint did not supply an answer. Parentage is unknown. |

There are **7,141 pending additions**, including **875** that name a row on the other track. The feed returned no accepted edges. A declared ID, a shared tree, a note citation or a chronological neighbor cannot supply an accepted edge. The [accepted graph](../data/submissions.json) therefore has empty verified-parent lists. The [record file](../data/records.json) retains the difference between an empty list and unknown parentage.

[Full coverage](../COMMONS.md) · [Git tree counterexample](../negatives/tree-equality.md) · [Source and score examples](01-evidence.md)
