## SQL – OR Operator

The `OR` operator combines two or more conditions in a `WHERE` clause.

A record is returned when **at least one condition is TRUE**.

### Syntax

```sql
SELECT *
FROM table_name
WHERE condition1 OR condition2;
```

### Key Takeaways
- Combines multiple conditions.
- At least one condition must be TRUE for a record to be returned.
- Can be used with numeric, text, and date conditions.



/*
	Find the brand, model, condition and price of cars
		where the price is less than $250,000
		or the brand is Porsche,
		only show cars with condition > 3
*/
```sql
SELECT brand, model, condition, price FROM cars
	WHERE (price < 250000
	OR brand = 'Porsche')
	AND condition > 3;

```