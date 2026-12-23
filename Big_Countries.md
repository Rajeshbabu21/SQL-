# 595. Big Countries



## 1. Problem Description

A country is considered **big** if:

- It has an area of at least 3,000,000 km², OR
- It has a population of at least 25,000,000.

Write a solution to report the name, population, and area of the big countries.

## 2. Table Schema

### Table: World

| Column Name | Data Type |
|---|---|
| name | varchar |
| continent | varchar |
| area | int |
| population | int |
| gdp | bigint |

**Note:** `name` is the primary key.

## 3. Sample Input

### World

| name | continent | area | population | gdp |
|---|---|---:|---:|---:|
| Afghanistan | Asia | 3000000 | 25500100 | 20343000000 |
| Albania | Europe | 28748 | 25000000 | 12960000000 |
| Algeria | Africa | 2381741 | 37100000 | 188681000000 |
| Andorra | Europe | 468 | 78115 | 3712000000 |
| Angola | Africa | 1246700 | 20609294 | 100990000000 |

## 4. Expected Output

| name | population | area |
|---|---:|---:|
| Afghanistan | 25500100 | 3000000 |
| Albania | 25000000 | 28748 |

## 5. PostgreSQL Solution

```sql
SELECT
    name,
    population,
    area
FROM World
WHERE area >= 3000000
   OR population >= 25000000;
```



## 7. Important Learning

- At least → `>=`
- More than → `>`
- At most → `<=`
- Less than → `<`
- OR → Either condition can be TRUE
- AND → Both conditions must be TRUE



