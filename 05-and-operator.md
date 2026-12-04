## SQL – AND Operator

The `AND` operator combines two or more conditions in a `WHERE` clause.

A record is returned only when **all conditions are TRUE**.

### Syntax

```sql
SELECT *
FROM table_name
WHERE condition1 AND condition2;
```

### Key Takeaways
- Combines multiple conditions.
- All conditions must be TRUE for a record to be returned.
- Can be used with numeric, text, and date conditions.



/*
	Select the brand, model, color and year from cars
		exclude any green car
		show models which are 'DB' followed by any other single character
        	and the year is after 1964
*/
```sql
SELECT brand, model, color, year 
FROM cars
WHERE color != 'green' 
AND model LIKE 'DB_'
AND year > 1964

```

/*
	Select the brand, model, year, condition and price from cars
		where the condition is 3 or higher
		and the year is before 1970
			and the price is below 100,000
*/
```sql
SELECT brand, model, year, condition, price 
FROM cars
WHERE condition >= 3
AND year < 1970
AND price <= 100000;
```