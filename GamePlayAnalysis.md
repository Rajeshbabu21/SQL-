# LeetCode 511 – Game Play Analysis I

## Problem

Find the first login date for each player.

## SQL Solution

```sql
SELECT
    player_id,
    MIN(event_date) AS first_login
FROM Activity
GROUP BY player_id;
```

## Explanation

1. `SELECT player_id` – Retrieves each player's ID.
2. `MIN(event_date)` – Finds the earliest login date for each player.
3. `AS first_login` – Renames the output column to `first_login`.
4. `FROM Activity` – Retrieves records from the Activity table.
5. `GROUP BY player_id` – Groups all login records belonging to the same player.

## Example

**Input:**

| player_id | device_id | event_date | games_played |
|---|---|---|---|
| 1 | 2 | 2016-03-01 | 5 |
| 1 | 2 | 2016-05-02 | 6 |
| 2 | 3 | 2017-06-25 | 1 |
| 3 | 1 | 2016-03-02 | 0 |
| 3 | 4 | 2018-07-03 | 5 |

**Output:**

| player_id | first_login |
|---|---|
| 1 | 2016-03-01 |
| 2 | 2017-06-25 |
| 3 | 2016-03-02 |

## Key Takeaway

- `GROUP BY` – Groups records by player.
- `MIN()` – Finds the earliest date.
- `MAX()` – Finds the latest date.
- Aggregate functions like `MIN()` are useful when finding the earliest or latest values within groups.
