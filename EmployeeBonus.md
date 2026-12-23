# LeetCode 577 – Employee Bonus

**Difficulty:** Easy  
**Topics:** LEFT JOIN, WHERE, NULL

## Problem
Find the name and bonus amount of each employee whose bonus is less than 1000 or who has no bonus record.

## SQL Solution (PostgreSQL)

```sql
SELECT
    Employee.name,
    Bonus.bonus
FROM Employee
LEFT JOIN Bonus
    ON Employee.empId = Bonus.empId
WHERE Bonus.bonus < 1000
   OR Bonus.bonus IS NULL;
```

## Explanation

1. **LEFT JOIN:** Keeps every employee, even if they don't have a matching record in the Bonus table.
2. **ON:** Matches employees using `empId`.
3. **WHERE Bonus.bonus < 1000:** Selects employees with a bonus below 1000.
4. **OR Bonus.bonus IS NULL:** Includes employees who have no bonus record.

## Key Concepts

- `LEFT JOIN` – Preserves all rows from the left table.
- `IS NULL` – Checks for missing values.
- `OR` – Allows either condition to be true.
- `INNER JOIN` would exclude employees without bonus records.

## Key Takeaway

When a problem asks to include all records from one table, even when there is no matching record in another table, consider using `LEFT JOIN`.
