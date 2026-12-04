# COUNT() and SUM() in SQL

## 1. COUNT()

`COUNT()` is an aggregate function used to count the number of rows in a table or the number of non-NULL values in a column.

### Syntax

```sql
SELECT COUNT(column_name)
FROM table_name;
```

### COUNT(*)

Counts all rows in a table, including rows containing NULL values.

```sql
SELECT COUNT(*)
FROM products;
```

### COUNT(column_name)

Counts only the rows where the specified column is NOT NULL.

```sql
SELECT COUNT(price)
FROM products;
```

### COUNT(DISTINCT column_name)

Counts the number of unique, non-NULL values in a column.

```sql
SELECT COUNT(DISTINCT brand)
FROM products;
```

This counts each brand only once.

---

## 2. SUM()

`SUM()` is an aggregate function used to calculate the total of numeric values in a column.

### Syntax

```sql
SELECT SUM(column_name)
FROM table_name;
```

### Example

Calculate the total price of all products:

```sql
SELECT SUM(price)
FROM products;
```

### SUM() with WHERE

Calculate the total price of products belonging to a particular brand:

```sql
SELECT SUM(price)
FROM products
WHERE brand = 'Apple';
```

Only the prices of matching products are added.

---

## Important Notes

- `COUNT(*)` counts all rows.
- `COUNT(column_name)` ignores NULL values.
- `COUNT(DISTINCT column_name)` counts unique, non-NULL values.
- `SUM()` adds numeric values.
- `SUM()` ignores NULL values.
- Both are aggregate functions.

## Real-world Use Cases

- `COUNT()` – Count the total number of orders.
- `COUNT(DISTINCT)` – Count the number of unique customers.
- `SUM()` – Calculate total sales revenue.
- `SUM() + WHERE` – Calculate sales for a particular product or category.

/*
	Count the number of cars
		where sold is true
*/
```sql
SELECT COUNT(*) AS total_sold
FROM cars
WHERE sold IS TRUE;
```


/*
	Sum the price of cars
		where sold is true
	Use the alias total_earnings in your output
*/
```sql
SELECT SUM(price) AS total_earnings
FROM cars
WHERE sold IS TRUE;
```