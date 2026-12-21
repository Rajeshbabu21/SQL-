
# SQL Interview – Question 182

**Difficulty:** Easy  
**Topic:** SELF JOIN

## Problem

Find employees who have the same salary as their managers.

Display:
- Employee name (alias: `Employee`)

## Table: Employee

| Column | Type |
|---|---|
| id | INTEGER (Primary Key) |
| name | VARCHAR |
| salary | INTEGER |
| managerId | INTEGER (Foreign Key) |

## Sample Input

| id | name | salary | managerId |
|---|---|---:|---|
| 1 | Joe | 70000 | 3 |
| 2 | Henry | 80000 | 4 |
| 3 | Sam | 70000 | NULL |
| 4 | Max | 90000 | NULL |
| 5 | Anna | 80000 | 2 |

## Expected Output

| Employee |
|---|
| Joe |
| Anna |



## Your Solution

```sql
SELECT e.name AS Employee
FROM Employee e
JOIN Employee m
    ON e.managerId = m.id
WHERE e.salary > m.salary;
```


