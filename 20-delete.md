# DELETE in SQL

## What is DELETE?

`DELETE` is used to remove existing records (rows) from a database table.

It is a Data Manipulation Language (DML) command.

## Syntax

```sql
DELETE FROM table_name
WHERE condition;
```

## Example

Delete a specific product using its ID:

```sql
DELETE FROM products
WHERE id = 101;
```

This removes the product whose ID is 101.

## DELETE Multiple Rows

We can delete multiple records that match a condition.

```sql
DELETE FROM products
WHERE brand = 'Apple';
```

This deletes all products belonging to the Apple brand.

## DELETE Without WHERE

```sql
DELETE FROM products;
```

This removes **all rows** from the products table but keeps the table structure intact.

## Important Notes

- `DELETE FROM` specifies the table from which records will be removed.
- `WHERE` identifies which records should be deleted.
- Without a `WHERE` clause, all rows in the table will be deleted.
- `DELETE` removes records, not the table itself.
- Always verify your `WHERE` condition before executing a DELETE statement.

## Remember

`DELETE` = Remove existing records from a table.

**Important distinction:**
- `DELETE` removes rows.
- `DROP TABLE` removes the entire table structure and its data.
- `TRUNCATE` removes all rows while keeping the table structure.


/*
	Delete from the cars table, any record where
		condition is 0
*/
```sql
DELETE FROM cars
WHERE condition = 0;
```

/*
	Delete any record from the cars table where sold is TRUE
*/
```sql
DELETE FROM cars
WHERE sold = TRUE;
```

