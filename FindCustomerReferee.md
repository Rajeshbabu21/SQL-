# LeetCode 584 – Find Customer Referee

**Difficulty:** Easy  
**Topics:** WHERE, NULL, Comparison Operators

## Problem

Find the names of customers who are not referred by the customer with `id = 2`.

## Sample Input

**Customer Table**

| id | name | referee_id |
|---:|---|---:|
| 1 | Will | NULL |
| 2 | Jane | NULL |
| 3 | Alex | 2 |
| 4 | Bill | NULL |
| 5 | Zack | 1 |
| 6 | Mark | 2 |

## Sample Output

| name |
|---|
| Will |
| Jane |
| Bill |
| Zack |

## Explanation

- **Will:** `referee_id` is NULL → Included.
- **Jane:** `referee_id` is NULL → Included.
- **Alex:** `referee_id = 2` → Excluded.
- **Bill:** `referee_id` is NULL → Included.
- **Zack:** `referee_id = 1` → Included.
- **Mark:** `referee_id = 2` → Excluded.

## SQL Solution (PostgreSQL)

```sql
SELECT name
FROM Customer
WHERE referee_id <> 2
   OR referee_id IS NULL;
```


