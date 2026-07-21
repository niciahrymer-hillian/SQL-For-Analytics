# 🧾 SQL for Analytics — Key Objectives & Cheat Sheet

*The keep-forever, one-page reference.*

## Key objectives (what this project proves I can do)

- Aggregate with `GROUP BY`/`HAVING` and know why `HAVING` ≠ `WHERE`.
- Pick the right join and avoid the fan-out (row-multiplication) trap.
- Turn nested subqueries into readable **CTEs**.
- Write **window functions** for ranking, running totals, and period-over-period.
- Reason about SQL's **logical execution order** to debug queries.

## Logical execution order (memorize this)

```
FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT
```

Consequences: `WHERE` can't see aggregates (use `HAVING`); `SELECT` aliases don't exist yet in `WHERE`/`GROUP BY` (but do in `ORDER BY`).

## Aggregation

```sql
SELECT region, SUM(amount) AS total, COUNT(*) AS n
FROM orders
WHERE amount > 0          -- filters ROWS
GROUP BY region
HAVING SUM(amount) > 300  -- filters GROUPS
ORDER BY total DESC;
```

## Joins

| Join | Returns |
|---|---|
| `INNER` | Only matching rows |
| `LEFT` | All left rows (+ nulls where no match) |
| `RIGHT` / `FULL` | Mirror / both sides |

- "Rows in A with no match in B": `A LEFT JOIN B … WHERE B.key IS NULL`.
- **Fan-out:** join one-to-many, then `SUM(A.col)` double-counts. Pre-aggregate the many side or use a window.

## CTEs (readable pipelines)

```sql
WITH per_region AS (
  SELECT region, SUM(amount) AS total FROM orders GROUP BY region
),
ranked AS (
  SELECT *, RANK() OVER (ORDER BY total DESC) AS rk FROM per_region
)
SELECT * FROM ranked WHERE rk <= 3;
```

## Window functions (keep every row, add a calc)

```sql
SELECT id, region, amount,
  ROW_NUMBER() OVER (PARTITION BY region ORDER BY amount DESC) AS rn,
  RANK()       OVER (ORDER BY amount DESC)                     AS rnk,
  SUM(amount)  OVER (ORDER BY id)                              AS running_total,
  amount - LAG(amount) OVER (ORDER BY id)                      AS delta_prev
FROM orders;
```

- `PARTITION BY` = restart the window per group. `ORDER BY` inside `OVER` defines the frame order.
- `ROW_NUMBER` (no ties) vs `RANK` (gaps on ties) vs `DENSE_RANK` (no gaps).

## Performance basics

- Filter on **sargable** predicates (avoid wrapping the column in a function, e.g. `WHERE date >= '2024-01-01'` not `WHERE YEAR(date)=2024`).
- Index the columns you filter/join on.
- Don't `SELECT *` in analytics — name the columns.

## 30-second self-check

1. Filter groups? → **HAVING.**
2. Left rows with no match? → **LEFT JOIN … WHERE right IS NULL.**
3. Running total? → **SUM(x) OVER (ORDER BY …).**
4. Why can't `WHERE` use an aggregate? → It runs **before** `GROUP BY`.
