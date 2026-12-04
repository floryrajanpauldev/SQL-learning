# UPDATE in SQL

## What is UPDATE?

`UPDATE` is used to modify existing records in a database table.

It is a Data Manipulation Language (DML) command.

We use the `SET` keyword to specify the columns and their new values.

## Syntax

```sql
UPDATE table_name
SET column_name = new_value
WHERE condition;
```

## Example

Update the price of a specific product:

```sql
UPDATE products
SET price = 899
WHERE id = 101;
```

This updates the price to 899 for the product with ID 101.

## Updating Multiple Columns

We can update multiple columns in a single statement.

```sql
UPDATE products
SET price = 999,
    brand = 'Apple'
WHERE id = 101;
```

This updates both the price and brand for the matching product.

## Updating Multiple Rows

We can update multiple records that match a condition.

```sql
UPDATE products
SET price = price * 1.10
WHERE brand = 'Apple';
```

This increases the price of all Apple products by 10%.

## Important Notes

- `UPDATE` modifies existing records.
- `SET` specifies the columns and their new values.
- `WHERE` identifies which records should be updated.
- Without a `WHERE` clause, **all rows in the table will be updated**.
- Always verify your `WHERE` condition before executing an UPDATE statement.

## Remember

`UPDATE` = Modify existing records in a table.

/*
	Set the sold column to true for the Ford Escort RS2000
*/
```sql
UPDATE cars SET
    sold = true
WHERE brand = 'Ford' 
AND model = 'Escort RS2000';

```

/*
	Update the record for the Aston Martin DB4 with ID 14
		set the condition to 5
		and the price to 465000
*/

```sql
UPDATE cars SET
    condition = 5,
    price = 465000
WHERE brand = 'Aston Martin'
AND model = 'DB4'
AND id = 14

```

/*
	Set the condition to 1
		and the price to $10,000
	where the car's brand is Porsche
		and sold is false
*/

```sql
UPDATE cars SET
    condition = 1,
    price = 10000
WHERE brand = 'Porsche'
AND sold = FALSE

```