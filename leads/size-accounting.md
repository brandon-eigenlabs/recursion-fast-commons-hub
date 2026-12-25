---
id: size-accounting
title: "Check that a results table charges the correct size"
role: lead
status: benchmark-ready
cites: []
submissions: [db6fc781-2bf8-471d-9d2e-3e1fb3477af6, 6fc613b7-6130-478f-ba7f-f0b8cb9a7af2, 29274b08-5d57-42e3-a1ce-cc5705c826a2]
relations:
  - { rel: derives-from, target: submissions/two-size-fields.md }
---

# Check that a results table charges the correct size

[Recursion.fast · 004](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/004/)

**benchmark-ready** · A table that uses the last proof for both tracks can pass examples where the last proof is also the largest.

## Run the comparison

Join the three case studies to the record file. Read the native final and peak sizes. Select final bytes for db6fc781 and 6fc613b7, peak bytes for 29274b08. Recompute products in binary64, then deliberately swap the field to check that the test catches a different answer on two rows and no change on the equal-size control.

**Required evidence.** Require an official accepted native vector and both fields on each test case. Check the charged bytes exactly before multiplying. This test can run offline on the signed data.

**Stop when** any correct calculation disagrees with the published vector, the charge rule changes or the required fields are absent. Investigate the source before changing the table.

## Limit of this test

A correct arithmetic conversion cannot transfer eligibility to the other track. A missing maximum cannot be reconstructed from the final bytes. Ask for a separate official evaluation when testing another track.

[Why this test](../submissions/two-size-fields.md) · [`db6fc781`](../submissions/db6fc781.md) · [`6fc613b7`](../submissions/6fc613b7.md) · [`29274b08`](../submissions/29274b08.md) · [Report the result](../COMMONS.md#contribute-back)
