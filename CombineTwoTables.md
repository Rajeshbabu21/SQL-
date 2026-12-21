# LeetCode 175: Combine Two Tables



## 1. Problem Statement

Write a PostgreSQL query to report the first name, last name, city, and state of each person.

If a person does not have an address, display NULL for the city and state.

## 2. Table Structures

### Person Table

| Column | Data Type | Key |
|---|---|---|
| personId | INT | Primary Key |
| lastName | VARCHAR | |
| firstName | VARCHAR | |

### Address Table

| Column | Data Type | Key |
|---|---|---|
| addressId | INT | Primary Key |
| personId | INT | Foreign Key |
| city | VARCHAR | |
| state | VARCHAR | |

## 3. Sample Input

### Person

| personId | lastName | firstName |
|---:|---|---|
| 1 | Wang | Allen |
| 2 | Alice | Bob |

### Address

| addressId | personId | city | state |
|---:|---:|---|---|
| 1 | 2 | New York City | New York |
| 2 | 3 | New York City | New York |

## 4. Expected Output

| firstName | lastName | city | state |
|---|---|---|---|
| Allen | Wang | NULL | NULL |
| Bob | Alice | New York City | New York |

## 5. Hint

- Identify the Primary Key and Foreign Key.
- Use LEFT JOIN to retain every person.
- Match `Person.personId` with `Address.personId`.
- Select the four required columns.

## 6. Your SQL Solution

```sql
SELECT
    Person.firstName,
    Person.lastName,
    Address.city,
    Address.state
FROM Person
LEFT JOIN Address
    ON Person.personId = Address.personId;
```

