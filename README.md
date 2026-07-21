# 📊 SQL-For-Analytics

### Deeper SQL for analysis — aggregation, joins, subqueries, CTEs, and **window functions** — taught in a live query builder where every clause you add recomputes the result on real data.

![Chain Q](https://img.shields.io/badge/Chain%20Q-0891B2?style=for-the-badge) [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)](LICENSE-GPL) [![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue?style=for-the-badge)](LICENSE-AGPL)

[📖 Lesson Plan](docs/LESSON_PLAN.md) · [🎮 Interactive Tour](docs/interactive/index.html) · [🧾 Cheat Sheet](docs/CHEATSHEET.md)

<!-- SCREENSHOT PLACEHOLDER: docs/screenshots/query.png -->

## Why This Was Built

CRUD SQL gets you a table back; **analytics SQL** answers business questions. This lesson goes past
`SELECT *` into the parts analysts and data engineers actually live in: `GROUP BY` with `HAVING`, the
join types and when each is right, subqueries vs **CTEs** for readable pipelines, and **window
functions** — running totals, rankings, and period-over-period — the single biggest level-up in
practical SQL.

The [interactive tour](docs/interactive/index.html) is a **live query builder** over a small `orders`
dataset: pick an aggregate, a group-by dimension, a `HAVING` filter, and a sort, and watch both the
**generated SQL** and the **result table** update. A dedicated step computes a `RANK()` and a running
total so window functions stop being abstract.

## Why This Matters (Industry Application)

Every analytics and data-engineering role assumes fluent analytical SQL. Dashboards, metrics, cohort
analysis, and ELT models are all SQL underneath — window functions and CTEs are what separate "can
query a table" from "can answer a business question with data."

## Topics Covered

| Area | What the lesson + builder cover |
|------|-------------------------------|
| Aggregation | `GROUP BY`, `COUNT/SUM/AVG/MIN/MAX`, `HAVING` vs `WHERE` |
| Joins | INNER / LEFT / RIGHT / FULL — and the fan-out trap |
| Subqueries & CTEs | Scalar/`IN`/correlated subqueries; `WITH` for readable pipelines |
| Window functions | `OVER (PARTITION BY … ORDER BY …)`, `ROW_NUMBER/RANK`, running totals, `LAG/LEAD` |
| Query order | The logical order SQL runs (`FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY`) |
| Performance | Sargable predicates, indexes, avoiding `SELECT *` in analytics |

## How This Connects

Chain Q (Data Analytics). Deeper SQL underpins **BI-Dashboards** (the queries behind the charts),
**Pandas-EDA** (the same operations in a dataframe), and every data-engineering project in Chain I.

---
Dual licensed — [GPL v3](LICENSE-GPL) and [AGPL v3](LICENSE-AGPL).
