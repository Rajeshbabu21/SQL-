# LeetCode 197 – Rising Temperature

## Problem

Find the IDs of dates where the temperature is higher than the previous calendar day's temperature.

## SQL Solution

```sql
SELECT w.id AS Id
FROM Weather w, Weather p
WHERE w.recordDate = p.recordDate + INTERVAL '1 day'
AND w.temperature > p.temperature;
```

## Explanation

1. `Weather w, Weather p` – Uses the Weather table twice with different aliases (SELF JOIN).
2. `w.recordDate` – Refers to the current day's date.
3. `p.recordDate` – Refers to the previous day's date.
4. `INTERVAL '1 day'` – Adds one calendar day to the previous date.
5. `w.recordDate = p.recordDate + INTERVAL '1 day'` – Checks whether the two dates are consecutive.
6. `w.temperature > p.temperature` – Checks whether the current day's temperature is higher than the previous day's temperature.
7. `w.id AS Id` – Returns the current day's ID.

## Example

**Input:**

| id | recordDate | temperature |
|---|---|---|
| 1 | 2015-01-01 | 10 |
| 2 | 2015-01-02 | 25 |
| 3 | 2015-01-03 | 20 |
| 4 | 2015-01-04 | 30 |

**Output:**

| Id |
|---|
| 2 |
| 4 |

## Key Takeaway

- SELF JOIN can compare rows within the same table.
- `INTERVAL '1 day'` adds one calendar day.
- Always check consecutive dates before comparing temperatures.
