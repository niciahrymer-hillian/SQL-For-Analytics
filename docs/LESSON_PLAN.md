# 📖 Lesson Plan — SQL-For-Analytics

> **Chain Q — Data Analytics** | Deeper, analytical SQL — taught in a live query builder.

## What This Project Is

A self-contained lesson on the SQL that analysts and analytics engineers use every day: aggregation,
joins, subqueries/CTEs, and window functions. The [interactive tour](interactive/index.html) is a
**live query builder** over an `orders` dataset — you compose clauses and see the generated SQL and the
result recompute in the browser. No database to install.

## Learning Objectives

By the end I can:

1. Aggregate with `GROUP BY` and filter groups with `HAVING` (and say why it's not `WHERE`).
2. Choose the right **join** and avoid the fan-out (row-multiplication) trap.
3. Refactor nested subqueries into readable **CTEs** (`WITH`).
4. Write **window functions**: `ROW_NUMBER/RANK`, running totals, and `LAG/LEAD` for period-over-period.
5. State SQL's **logical execution order** and use it to debug queries.
6. Recognize a few performance basics (sargable predicates, indexes, not selecting everything).

## Software You Will Use

- Any SQL engine (PostgreSQL / SQLite / DuckDB) for the real exercises.
- The interactive tour (browser only) for the guided walkthrough.

## Build Order

1. Read the aggregation + `HAVING` lesson; build a grouped query in the tour.
2. Work through join types; predict row counts before running.
3. Rewrite a nested subquery as a CTE.
4. Add a window function (rank + running total) in the dedicated step.
5. Take the quiz; keep the cheat sheet.

## Common Mistakes to Avoid

- Filtering aggregates with `WHERE` instead of `HAVING`.
- Selecting non-aggregated columns not in `GROUP BY`.
- Fan-out: joining a one-to-many then `SUM()` double-counts — aggregate first or use a window.
- Reaching for a correlated subquery where a window function is clearer and faster.

## Check Your Understanding

The interactive tour ends with a quiz (Standard #7): `HAVING` vs `WHERE`, join row counts, window vs
`GROUP BY`, and reading SQL's logical order.

## Why This Matters (Industry Application)

Data analyst, analytics engineer, and data engineer roles all assume fluent analytical SQL — it's the
lingua franca of dashboards, metrics, and ELT. Window functions and CTEs are the specific skills that
signal "can answer a real question," not just "can SELECT."

## Reflection Questions

- When is a `LEFT JOIN` + `IS NULL` the right tool, and what question does it answer?
- Give a query where a window function is strictly better than a `GROUP BY` + self-join.
- Why does `WHERE` run before `GROUP BY` but `HAVING` after?
