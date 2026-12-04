## SQL – ORDER BY

The `ORDER BY` clause sorts records based on one or more columns.

### Syntax

```sql
SELECT *
FROM table_name
ORDER BY column_name ASC;
```

### Sorting Options

| Keyword | Meaning |
|---|---|
| `ASC` | Ascending order |
| `DESC` | Descending order |

### Key Takeaways
- `ORDER BY` sorts query results.
- `ASC` sorts from smallest to largest or A to Z.
- `DESC` sorts from largest to smallest or Z to A.
- If no sorting direction is specified, SQL uses ascending order by default.
- Multiple columns can be used for sorting.


## SQL – Aggregate Functions

Aggregate functions perform calculations on a group of rows and return a single result.

### Common Aggregate Functions

| Function | Purpose |
|---|---|
| `COUNT()` | Counts rows |
| `SUM()` | Calculates the total |
| `AVG()` | Calculates the average |
| `MIN()` | Returns the smallest value |
| `MAX()` | Returns the largest value |

### Syntax

```sql
SELECT AGGREGATE_FUNCTION(column_name)
FROM table_name;
```

### Key Takeaways
- Aggregate functions perform calculations on multiple records.
- They return a single value for the selected group of rows.
- They are commonly used with `GROUP BY` and `HAVING`.
- `COUNT(*)` counts rows.


/*
	Select the brand, model and year from the cars table
		order by the brand
*/
```sql
SELECT brand, model, year
FROM cars
ORDER BY brand;
```

/*
	Select the brand, model, condition and price from cars
    	where the car is not sold
        and the condition is not 5
		order the table by condition in descending order
		and by price in ascending order
*/

```sql
Select brand, model, condition, price, sold
FROM cars
WHERE sold = FALSE
AND condition != 5
ORDER BY condition DESC, price;
```