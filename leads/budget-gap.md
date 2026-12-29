---
id: budget-gap
title: "Look for a faster final result at 43,249 bytes"
role: lead
status: active-lead
cites: [kung1975]
submissions: [a3a7cd62-0012-4eb6-bbc4-c734fa316d56, d4e6b8d5-4bd9-472f-a4d6-61471b99ebb1, 0640bca2-fabc-4d0d-97ee-b967ee55e746]
relations:
  - { rel: derives-from, target: concepts/budget-frontier.md }
---

# Look for a faster final result at 43,249 bytes

[Recursion.fast · 018](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/018/)

**active-lead** · A native final entry below the 43,250-byte step might reduce the wait imposed by a strict budget.

## Run the comparison

Freeze a final-track budget of 43,249 bytes. Start with d4e6b8d5 at 5.162975 s. Check any proposed replacement against the unrounded incumbent and all native accepted entries. Record exact input, runner, commit, proof bytes and all timings. Compare matched repeats before claiming an expected improvement.

**Required evidence.** Use the season’s full stream and official checks. Distinguish a local measurement from an accepted native vector. Verify the final size and every per-output cap.

**Stop when** the candidate exceeds the budget, fails a required check or fails to improve on the comparison time. Record a tie separately. If a new incumbent arrives, refresh the comparison before continuing.

## Limit of this test

In 017, the comparison used 43,533 bytes. The new 43,250-byte result now qualifies at that old limit but misses this one by a byte. The observed gap does not establish the time cost of reducing a proof by one byte. Revisit when a qualifying measurement or the application budget changes.

[Why this test](../concepts/budget-frontier.md) · [`a3a7cd62`](../submissions/a3a7cd62.md) · [`d4e6b8d5`](../submissions/d4e6b8d5.md) · [`0640bca2`](../submissions/0640bca2.md) · [Report the result](../COMMONS.md#contribute-back)
