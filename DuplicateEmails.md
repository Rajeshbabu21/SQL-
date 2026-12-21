# LeetCode 182 – Duplicate Emails



## Problem
Find all email addresses that appear more than once in the `Person` table.

## SQL Solution

```sql
SELECT email AS Email
FROM Person
GROUP BY email
HAVING COUNT(*) > 1;
```

## Explanation

1. `GROUP BY email` – Groups rows having the same email address.
2. `COUNT(*)` – Counts the number of occurrences of each email.
3. `HAVING COUNT(*) > 1` – Filters groups that contain more than one occurrence.
4. `AS Email` – Renames the output column to `Email`, as required.

## Example

**Input:**

| id | email |
|---|---|
| 1 | a@b.com |
| 2 | c@d.com |
| 3 | a@b.com |

**Output:**

| Email |
|---|
| a@b.com |

