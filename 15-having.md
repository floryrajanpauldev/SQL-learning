# HAVING in SQL

## What is HAVING?

`HAVING` is used to filter groups created by `GROUP BY` based on a condition.

It is commonly used with aggregate functions such as:

- `COUNT()`
- `SUM()`
- `AVG()`
- `MAX()`
- `MIN()`

While `WHERE` filters individual rows, `HAVING` filters groups after aggregation.

## Syntax

```sql
SELECT column_name, AGGREGATE_FUNCTION(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

## Example: HAVING with COUNT()

Find brands that have more than 5 products.

```sql
SELECT brand, COUNT(*)
FROM products
GROUP BY brand
HAVING COUNT(*) > 5;
```

This groups products by brand and returns only brands with more than 5 products.

## HAVING with SUM()

Find brands whose total product price is greater than 1000.

```sql
SELECT brand, SUM(price)
FROM products
GROUP BY brand
HAVING SUM(price) > 1000;
```

## HAVING with AVG()

Find brands whose average product price is greater than 500.

```sql
SELECT brand, AVG(price)
FROM products
GROUP BY brand
HAVING AVG(price) > 500;
```

## WHERE vs HAVING

| WHERE | HAVING |
|---|---|
| Filters individual rows | Filters groups |
| Applied before grouping | Applied after grouping |
| Generally used without aggregate conditions | Commonly used with aggregate functions |
| Can be used without GROUP BY | Commonly used with GROUP BY |

## Combining WHERE, GROUP BY, and HAVING

Find brands that have more than 3 products priced above 100.

```sql
SELECT brand, COUNT(*)
FROM products
WHERE price > 100
GROUP BY brand
HAVING COUNT(*) > 3;
```

**How it works:**

1. `WHERE price > 100` – Filters products before grouping.
2. `GROUP BY brand` – Groups the remaining products by brand.
3. `COUNT(*)` – Counts products in each brand group.
4. `HAVING COUNT(*) > 3` – Returns only brands with more than 3 matching products.

## Important Notes

- `HAVING` is used to filter grouped results.
- It is commonly used with aggregate functions.
- `WHERE` filters rows before aggregation.
- `HAVING` filters groups after aggregation.
- `HAVING` can also be used without an explicit `GROUP BY` to filter the single aggregate group.

## Remember

- `WHERE` = Filter rows.
- `GROUP BY` = Group rows.
- `HAVING` = Filter groups.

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
	
	Show results where the count is > 1
*/

```sql
    SELECT brand, count(brand), FLOOR(AVG(price)) AS AVG
	FROM cars
	WHERE sold IS FALSE
	GROUP BY brand
	HAVING count(brand) > 1;
```

/*
	Select:
		* year
		* a count of cars from that year, aliased as car_count
		* the maximum price
		* the minimum price
	from the table cars
		where the car has been sold
	group by year
		only show years where more than one car has been sold from that year
	order the result by car_count
*/

```sql
SELECT 
    year, 
    COUNT(year) AS car_count,
    MAX(price) AS max_price,
    MIN(price)
FROM cars
WHERE sold IS TRUE
GROUP BY year
HAVING COUNT(year) > 1
ORDER BY car_count;

```