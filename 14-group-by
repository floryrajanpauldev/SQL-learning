# GROUP BY in SQL

## What is GROUP BY?

`GROUP BY` is used to group rows that have the same values in one or more columns.

It is commonly used with aggregate functions such as:

- `COUNT()`
- `SUM()`
- `AVG()`
- `MAX()`
- `MIN()`

It allows us to perform calculations on each group instead of the entire table.

## Syntax

```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM table_name
GROUP BY column_name;
```

## GROUP BY with COUNT()

Groups records by brand and counts how many products belong to each brand.

```sql
SELECT brand, COUNT(*)
FROM products
GROUP BY brand;
```

## GROUP BY with SUM()

Groups products by brand and calculates the total price for each brand.

```sql
SELECT brand, SUM(price)
FROM products
GROUP BY brand;
```

## GROUP BY with AVG()

Calculates the average product price for each brand.

```sql
SELECT brand, AVG(price)
FROM products
GROUP BY brand;
```

## GROUP BY with Multiple Columns

We can group records using more than one column.

```sql
SELECT brand, category, COUNT(*)
FROM products
GROUP BY brand, category;
```

This groups products by each unique combination of brand and category.

## GROUP BY with WHERE

`WHERE` filters rows before they are grouped.

```sql
SELECT brand, COUNT(*)
FROM products
WHERE price > 100
GROUP BY brand;
```

Only products with a price greater than 100 are included in the grouping.

## Important Notes

- `GROUP BY` combines rows with matching values into groups.
- It is commonly used with aggregate functions.
- `WHERE` filters individual rows before grouping.
- Every selected column that is not inside an aggregate function generally needs to appear in `GROUP BY` (subject to database-specific functional dependency rules).
- `GROUP BY` does not automatically sort the results. Use `ORDER BY` when sorting is required.

## Real-world Use Cases

- Count the number of orders per customer.
- Calculate total sales per product category.
- Calculate average salary per department.
- Find the highest order amount per customer.

## Remember

`GROUP BY` groups rows based on matching column values, while aggregate functions perform calculations on each group.

/*
	Select the brand, and a count of the brand from cars
		alias the count as brand_count
		group by the brand column
*/
```sql
SELECT brand, count(brand) as brand_count
FROM cars
GROUP BY brand

```
output
┌─────────┬─────────────────┬─────────────┐
│ (index) │ brand           │ brand_count │
├─────────┼─────────────────┼─────────────┤
│ 0       │ 'Ford'          │ 9           │
│ 1       │ 'Maserati'      │ 1           │
│ 2       │ 'Dodge'         │ 5           │
│ 3       │ 'Ferrari'       │ 3           │
│ 4       │ 'Chevrolet'     │ 4           │
│ 5       │ 'Porsche'       │ 5           │
│ 6       │ 'Rolls-Royce'   │ 1           │
│ 7       │ 'Jaguar'        │ 4           │
│ 8       │ 'Toyota'        │ 1           │
│ 9       │ 'Bentley'       │ 4           │
│ 10      │ 'Aston Martin'  │ 5           │
│ 11      │ 'Triumph'       │ 5           │
│ 12      │ 'Alfa Romeo'    │ 1           │
│ 13      │ 'Lotus'         │ 1           │
│ 14      │ 'Lamborghini'   │ 1           │
│ 15      │ 'Mercedes-Benz' │ 5           │
│ 16      │ 'Nissan'        │ 1           │
│ 17      │ 'BMW'           │ 1           │
│ 18      │ 'Volkswagen'    │ 2           │
└─────────┴─────────────────┴─────────────┘


/*
	Select the condition, and a count of the condition from cars
		group by the condition column
*/

```sql
SELECT condition, COUNT(condition) AS condition_count
FROM cars
GROUP BY condition
```
┌─────────┬───────────┬─────────────────┐
│ (index) │ condition │ condition_count │
├─────────┼───────────┼─────────────────┤
│ 0       │ 3         │ 14              │
│ 1       │ 5         │ 17              │
│ 2       │ 4         │ 16              │
│ 3       │ 0         │ 1               │
│ 4       │ 2         │ 6               │
│ 5       │ 1         │ 5               │
└─────────┴───────────┴─────────────────┘

/*
	Select:
		* the brand
		* a count of the brand
		* and an average of the price for each brand
		* round the average down to the nearest number
		* alias the average as 'AVG' in your output
	From cars where
		the car has not been sold
	Group the table by brand.
*/

```sql
SELECT brand, COUNT(brand), FLOOR(AVG(price)) AS AVG
FROM cars
WHERE sold IS FALSE
GROUP BY brand;

```