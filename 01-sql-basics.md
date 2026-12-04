## SQL Basics – SELECT and WHERE

### SELECT

The `SELECT` statement retrieves data from a database table.

```sql
SELECT * FROM cars;
```

- `*` retrieves all columns.
- We can specify column names to retrieve only selected columns.

### FROM

The `FROM` clause specifies the table from which we want to retrieve data.

```sql
SELECT brand, model
FROM cars;
```

### WHERE

The `WHERE` clause filters records based on a specified condition.

```sql
SELECT *
FROM cars
WHERE color = 'black';
```

### Comparison Operators

| Operator | Meaning |
|---|---|
| `=` | Equal to |
| `>` | Greater than |
| `<` | Less than |
| `>=` | Greater than or equal to |
| `<=` | Less than or equal to |
| `!=` | Not equal to |

### SQL Comments

Single-line comment:

```sql
-- This is a comment
```

Multi-line comment:

```sql
/*
This is a
multi-line comment
*/
```

Comments are ignored when SQL statements are executed.

```sql

-- 1. Show all columns and records from cars
SELECT * FROM cars;

-- 2. Show only selected columns
SELECT brand, model, condition, year
FROM cars;

-- 3. Filter black cars
SELECT *
FROM cars
WHERE color = 'black';

-- 4. Show sold cars
SELECT *
FROM cars
WHERE sold = true;

-- 5. Show cars manufactured after 1990
SELECT *
FROM cars
WHERE year > 1990;

-- 6. Show cars where condition equals 0
SELECT brand, model, condition, price
FROM cars
WHERE condition = 0;

```
