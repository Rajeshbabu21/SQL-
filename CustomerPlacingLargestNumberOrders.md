# LeetCode 586 – Customer Placing the Largest Number of Orders

**Difficulty:** Easy  
**Topics:** GROUP BY, COUNT(), ORDER BY, DESC, LIMIT

## SQL Solution (PostgreSQL)

```sql
SELECT customer_number
FROM Orders
GROUP BY customer_number
ORDER BY COUNT(*) DESC
LIMIT 1;
```

## Explanation

1. **SELECT customer_number:** Retrieves the customer ID.
2. **FROM Orders:** Gets records from the Orders table.
3. **GROUP BY customer_number:** Groups orders belonging to each customer.
4. **ORDER BY COUNT(*) DESC:** Sorts customers by order count, highest to lowest.
5. **LIMIT 1:** Returns only the customer with the highest number of orders.

## Sample Input

| order_number | customer_number |
|---:|---:|
| 1 | 1 |
| 2 | 2 |
| 3 | 3 |
| 4 | 3 |

## Intermediate Output

| customer_number | count |
|---:|---:|
| 1 | 1 |
| 2 | 1 |
| 3 | 2 |

## Sample Output

| customer_number |
|---:|
| 3 |



