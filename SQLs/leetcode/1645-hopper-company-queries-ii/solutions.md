# 1645. Hopper Company Queries II - Solutions

## Solution 1

`M` is the month scaffold (1–12), needed because every month must appear in the
output even with `0` working drivers. `D` collapses each driver's active month to
`1` if they joined before 2020, or to their actual join month otherwise, so
`active_drivers` reduces to a simple `M.month >= D.joining_month` range join,
grouped by month.

`valid_rides` counts working drivers per month straight from the accepted
rides. Joining `AcceptedRides` to `Rides` (for `requested_at`) keeps only
accepted rides, and `YEAR(requested_at) = 2020` drops rides from other years
that share a month number. It doesn't need `M`, so months with no accepted
rides simply have no row here; the final `LEFT JOIN` from `active_drivers`
brings them back.

The count itself is `COUNT(DISTINCT ar.driver_id)`, not `COUNT(ar.ride_id)`. The
question asks for the *percentage of drivers* who worked that month, not the
*number of accepted rides* — a driver with two accepted rides in the same month
is still one working driver, so counting rides would overstate the percentage
(and could push it past what the ride/driver ratio should allow) whenever a
driver has more than one accepted ride in a given month.

Finally, `COALESCE(ROUND(v.driver_cnt * 100 / a.joined, 2), 0)` turns two
kinds of `NULL` into the `0` the problem requires:

- a month with no accepted rides has no `valid_rides` row, so `v.driver_cnt`
  is `NULL` after the `LEFT JOIN`;
- a month with zero active drivers has `a.joined = 0` (`COUNT()` returns `0`,
  not `NULL`), and division by zero yields `NULL` in MySQL rather than an
  error.

#### MySQL

```sql
WITH RECURSIVE
    M AS (
        SELECT 1 AS month
        UNION ALL
        SELECT month + 1
        FROM M
        WHERE month < 12
    ),
    D AS (
        SELECT
            driver_id,
            CASE
                WHEN YEAR(join_date) < 2020 THEN 1
                ELSE MONTH(join_date)
            END AS joining_month
        FROM Drivers
        WHERE YEAR(join_date) < 2021
    ),
    active_drivers AS (
        SELECT
            M.month,
            COUNT(driver_id) AS joined
        FROM M
        LEFT JOIN D ON M.month >= D.joining_month
        GROUP BY M.month
    ),
    valid_rides AS (
        SELECT
            MONTH(r.requested_at) AS ride_month,
            COUNT(DISTINCT ar.driver_id) AS driver_cnt
        FROM AcceptedRides ar
        JOIN Rides r ON ar.ride_id = r.ride_id
        WHERE YEAR(r.requested_at) = 2020
        GROUP BY ride_month
    )
SELECT
    a.month,
    COALESCE(ROUND(v.driver_cnt * 100 / a.joined, 2), 0) AS working_percentage
FROM active_drivers a
LEFT JOIN valid_rides v ON a.month = v.ride_month
ORDER BY a.month;
```
