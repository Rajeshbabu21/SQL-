# LeetCode 183 – Customers Who Never Order

## Problem

Find all customers who never placed an order.

## SQL Solution

```sql
SELECT name AS Customers
FROM Customers
LEFT JOIN Orders
ON Customers.id = Orders.customerId
WHERE Orders.customerId IS NULL;
```

## Explanation

1. `LEFT JOIN` – Returns all customers, including those who have not placed any orders.
2. `ON Customers.id = Orders.customerId` – Matches customers with their corresponding orders.
3. `WHERE Orders.customerId IS NULL` – Filters customers who do not have any matching orders.
4. `AS Customers` – Renames the output column to `Customers`, as required.

## Example

**Input:**

**Customers**

| id | name |
|---|---|
| 1 | Joe |
| 2 | Henry |
| 3 | Sam |
| 4 | Max |

**Orders**

| id | customerId |
|---|---|
| 1 | 3 |
| 2 | 1 |

**Output:**

| Customers |
|---|
| Henry |
| Max |
