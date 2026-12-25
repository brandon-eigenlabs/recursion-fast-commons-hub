---
id: budget-frontier
title: "Choose a budget before choosing a winner"
role: concept
status: verified
cites: [kung1975]
submissions: [db6fc781-2bf8-471d-9d2e-3e1fb3477af6, 59637fe0-9e2a-428c-97f7-b75cb9d54291, 6fc613b7-6130-478f-ba7f-f0b8cb9a7af2, fdac5943-f88c-4c82-b737-10787c406b12]
relations:
  - { rel: derives-from, target: data/frontier.json }
  - { rel: motivates, target: leads/budget-gap.md }
---

# Choose a budget before choosing a winner

[Recursion.fast · 002](../README.md) · [Contract](../overview/00-contract-and-thresholds.md) · [Evidence](../COMMONS.md) · [Results](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/002/)

For a hard size limit, filter on the **charged bytes** and take the least prover time. For a transport problem that cares about every intermediate proof, start on the maximum track. A final-track budget says nothing about earlier sizes.

## What fits

These are illustrative limits in bytes. They have no effect on Yukon’s acceptance rules. All times in the table are rounded. Each link opens an official record.

| Track | At most, bytes | Fastest in the edition | Fastest native only |
|---|---:|---|---|
| Final | 50,000 | [`fdac5943`](https://api.yukon.org/api/submissions/fdac5943-f88c-4c82-b737-10787c406b12) · 10.1738 s · 48,402 B | [`fdac5943`](https://api.yukon.org/api/submissions/fdac5943-f88c-4c82-b737-10787c406b12) · 10.1738 s · 48,402 B |
| Final | 50,981 | [`fdac5943`](https://api.yukon.org/api/submissions/fdac5943-f88c-4c82-b737-10787c406b12) · 10.1738 s · 48,402 B | [`fdac5943`](https://api.yukon.org/api/submissions/fdac5943-f88c-4c82-b737-10787c406b12) · 10.1738 s · 48,402 B |
| Final | 50,982 | [`db6fc781`](https://api.yukon.org/api/submissions/db6fc781-2bf8-471d-9d2e-3e1fb3477af6) · 5.1526 s · 50,982 B | [`db6fc781`](https://api.yukon.org/api/submissions/db6fc781-2bf8-471d-9d2e-3e1fb3477af6) · 5.1526 s · 50,982 B |
| Final | 60,000 | [`f458c70f`](https://api.yukon.org/api/submissions/f458c70f-f15e-4fef-b158-606b65fc86b0) · 5.1076 s · 57,188 B | [`f458c70f`](https://api.yukon.org/api/submissions/f458c70f-f15e-4fef-b158-606b65fc86b0) · 5.1076 s · 57,188 B |
| Final | 120,000 | [`4546019b`](https://api.yukon.org/api/submissions/4546019b-814a-4300-8777-a9e095372f6d) · 4.8576 s · 105,696 B | [`f458c70f`](https://api.yukon.org/api/submissions/f458c70f-f15e-4fef-b158-606b65fc86b0) · 5.1076 s · 57,188 B |
| Maximum | 140,000 | [`7045977d`](https://api.yukon.org/api/submissions/7045977d-7b83-489a-a9e3-3d69990c8de2) · 9.8576 s · 134,413 B | [`64522518`](https://api.yukon.org/api/submissions/64522518-81cf-40b5-8ab5-71eae14fbd12) · 16.2525 s · 120,864 B |
| Maximum | 146,131 | [`12cfab1b`](https://api.yukon.org/api/submissions/12cfab1b-6a72-4903-a28a-bcc82b7a5c86) · 4.4714 s · 145,786 B | [`12cfab1b`](https://api.yukon.org/api/submissions/12cfab1b-6a72-4903-a28a-bcc82b7a5c86) · 4.4714 s · 145,786 B |
| Maximum | 146,132 | [`a8d4a08f`](https://api.yukon.org/api/submissions/a8d4a08f-7e9f-4995-8b4f-3462c1851188) · 4.4499 s · 146,132 B | [`a8d4a08f`](https://api.yukon.org/api/submissions/a8d4a08f-7e9f-4995-8b4f-3462c1851188) · 4.4499 s · 146,132 B |
| Maximum | 150,000 | [`a8d4a08f`](https://api.yukon.org/api/submissions/a8d4a08f-7e9f-4995-8b4f-3462c1851188) · 4.4499 s · 146,132 B | [`a8d4a08f`](https://api.yukon.org/api/submissions/a8d4a08f-7e9f-4995-8b4f-3462c1851188) · 4.4499 s · 146,132 B |

Raising a final-track budget from **50,981 to 50,982** admits [`db6fc781`](../submissions/db6fc781.md) at 5.1526 s. Just below that threshold the fastest row is [`fdac5943`](../submissions/fdac5943.md) at 10.1738 s. This jump reflects the set of available submissions. It says nothing about the effect of adding a byte to a given implementation.

[Try the one-byte change](https://brandon-eigenlabs.github.io/recursion-fast-commons-hub/editions/002/?track=final&bytes=50981) · [Compare the two evaluation origins](measurement-history.md)

## Product versus frontier

Minimize all three published numbers. A dominates B when it is no worse on all three and strictly better on at least one. Keep every ID for tied vectors. On these positive products the time and size coordinates already imply the product order for a dominating pair. A direct three-coordinate scan agreed with a sweep sorted by time then bytes.

| Yukon ID | Submitted by | Coauthors | Origin | Prover s | Charged bytes | Product s·B | Evaluated commit |
|---|---|---|---|---:|---:|---:|---|
| [db6fc781](https://api.yukon.org/api/submissions/db6fc781-2bf8-471d-9d2e-3e1fb3477af6) | `carni-ships` | — | native | 5.152621 | 50,982 | 262,690.920 | [69dc231dfc](https://github.com/Layr-Labs/recursion.fast/commit/69dc231dfc96823155a8e151cbea6e83747f5e33) |
| [59637fe0](https://api.yukon.org/api/submissions/59637fe0-9e2a-428c-97f7-b75cb9d54291) | `GumbiiDigital` | — | native | 5.294048 | 51,432 | 272,283.467 | [60f85f2ee5](https://github.com/Layr-Labs/recursion.fast/commit/60f85f2ee59b5caf176c6aaea609bfcb62e19230) |
| [6fc613b7](https://api.yukon.org/api/submissions/6fc613b7-6130-478f-ba7f-f0b8cb9a7af2) | `carni-ships` | — | native | 4.464159 | 281,976 | 1,258,785.638 | [b89c5ffa9e](https://github.com/Layr-Labs/recursion.fast/commit/b89c5ffa9e87c940a52c57af010fe65256a9887c) |

[`59637fe0`](../submissions/59637fe0.md) beats [`6fc613b7`](../submissions/6fc613b7.md) on product yet lies inside the frontier. [`db6fc781`](../submissions/db6fc781.md) improves on all three of its coordinates. The faster row [`6fc613b7`](../submissions/6fc613b7.md) stays on the boundary despite its higher product.

At a fixed **51,432** bytes, matching the lowest product would require approximately **5.107538 s**. To escape this one dominator while still larger, time must fall strictly below **5.152621 s**. The product target is stricter. Compare using the full numbers and check every other row again. Neither calculation sets a promotion threshold.

[The ordering idea](../papers/kung1975.md) · [A reproducible calculation](../overview/02-reproduce.md) · [A test of the gap](../leads/budget-gap.md)
