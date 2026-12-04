# MAX(), MIN(), and AVG() in SQL

These are aggregate functions used to perform calculations on numeric or other supported column values.

## 1. MAX()

`MAX()` returns the highest value in a column.

### Syntax

```sql
SELECT MAX(column_name)
FROM table_name;
```

### Example

```sql
SELECT MAX(price)
FROM products;
```

Returns the highest product price.

## 2. MIN()

`MIN()` returns the lowest value in a column.

### Syntax

```sql
SELECT MIN(column_name)
FROM table_name;
```

### Example

```sql
SELECT MIN(price)
FROM products;
```

Returns the lowest product price.

## 3. AVG()

`AVG()` calculates the average of numeric values in a column.

### Syntax

```sql
SELECT AVG(column_name)
FROM table_name;
```

### Example

```sql
SELECT AVG(price)
FROM products;
```

Returns the average product price.

## Using Aggregate Functions with WHERE

Aggregate functions can be combined with `WHERE` to calculate values for specific rows.

```sql
SELECT MAX(price)
FROM products
WHERE brand = 'Apple';
```

Returns the highest price among Apple products.

## Important Notes

- `MAX()` returns the highest value.
- `MIN()` returns the lowest value.
- `AVG()` calculates the average.
- These functions ignore NULL values.
- `AVG()` works with numeric columns.
- `MAX()` and `MIN()` can also work with dates and text values, based on their ordering.
- If there are no matching non-NULL values, these functions return NULL.

## Summary

| Function | Purpose |
|---|---|
| MAX() | Highest value |
| MIN() | Lowest value |
| AVG() | Average value |

## Real-world Use Cases

- `MAX()` – Find the highest product price.
- `MIN()` – Find the lowest product price.
- `AVG()` – Calculate the average order amount.

/*
	Select the maximum retail price
		where sold is true
	Use most_expensive as an alias
*/

```sql
SELECT MAX(price) as most_expensive
FROM cars
WHERE sold IS TRUE

```

/*
	Use the AVG aggregate function to find the average price
		where the brand is Bentley

*/
```sql
SELECT AVG(price)
FROM cars
WHERE brand = 'Bentley'

```
Output -
 (index)  │ avg                  │
├─────────┼──────────────────────┤
│ 0       │ '62500.000000000000' │
└─────────┴──────────────────────┘


/*

        We can use FLOOR and CEIL to round the average down or up
			to the nearest whole number

*/

```sql
SELECT FLOOR(AVG(price))
FROM cars
WHERE brand = 'Bentley'
```
output
 (index)  │ floor   │
├─────────┼─────────┤
│ 0       │ '62500' │

```sql
SELECT CEIL(AVG(price))
FROM cars
WHERE brand = 'Bentley'
```
output
┌─────────┬─────────┐
│ (index) │ ceil    │
├─────────┼─────────┤
│ 0       │ '62500' │
└─────────┴─────────┘

/*
	Select the average, minimum and maximum price from cars
		where sold is true
	Round the average up to the nearest whole number
		and use 'avg' as the alias for that result	
*/
```sql
SELECT 
    FLOOR(AVG(price)) AS avg, 
    MAX(price),
    MIN(price)
FROM cars
WHERE sold IS TRUE
```

output 
┌─────────┬─────────┬────────┬───────┐
│ (index) │ avg     │ max    │ min   │
├─────────┼─────────┼────────┼───────┤
│ 0       │ '50208' │ 195000 │ 10000 │
└─────────┴─────────┴────────┴───────┘

