# LIMIT in SQL

## What is LIMIT?

`LIMIT` is used to restrict the number of rows returned by a SQL query.

It is useful when we want to retrieve only a specific number of records instead of all the rows in a table.

## Syntax

```sql
SELECT column1, column2
FROM table_name
LIMIT number;
```

## Example

Retrieve only the first 5 products:

```sql
SELECT *
FROM products
LIMIT 5;
```

This query returns a maximum of 5 rows.

## LIMIT with ORDER BY

We can combine `LIMIT` with `ORDER BY` to retrieve the top records based on a particular condition.

```sql
SELECT *
FROM products
ORDER BY price DESC
LIMIT 3;
```

This returns the 3 most expensive products.

## LIMIT with OFFSET

`OFFSET` specifies how many rows to skip before returning the requested number of rows.

```sql
SELECT *
FROM products
LIMIT 5 OFFSET 10;
```

This skips the first 10 rows and returns the next 5 rows.

## Important Notes

- `LIMIT` controls how many rows are returned.
- `ORDER BY` determines the order of the returned rows.
- `OFFSET` skips a specified number of rows.
- Always use `ORDER BY` when you need predictable results.

## Real-world Use Cases

- Displaying the first 10 products.
- Showing the latest 5 orders.
- Implementing pagination in applications.
- Retrieving the top 3 highest-priced products.

**Remember:** `LIMIT` restricts the number of rows returned, not the number of rows stored in the table.

/*
	Select the brand, model, year and price from the cars table
		order the results by the price in descending order
		limit the results to 1
*/
```sql
SELECT brand, model, year, price
FROM cars
ORDER BY price DESC
LIMIT 1;
```


/*
	Select the brand, model, color and price from cars
		where the color is a shade of 'red'
		and sold is false
		order by price
		limit the results to 5
*/
```sql
SELECT brand, model, color, price
FROM cars
WHERE color LIKE '%red%'
AND sold = FALSE
ORDER BY price
LIMIT 5;
```