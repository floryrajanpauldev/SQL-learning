## SQL – IN Operator

The `IN` operator checks whether a column value matches any value in a specified list.

It is a shorter alternative to using multiple `OR` conditions.

### Syntax

```sql
SELECT *
FROM table_name
WHERE column_name IN (value1, value2, value3);
```

### Key Takeaways
- Checks whether a value exists in a specified list.
- Returns records that match at least one value in the list.
- Can be used with numeric, text, and date values.
- Text values must be enclosed in quotes.

/*
	Select the brand, model, price and sold columns from cars
		the brand can be 'Ford', 'Chevrolet' or 'Ferrari'
		sold must be false
*/
```sql
SELECT brand, model, price, sold
FROM cars
WHERE brand IN('Ford', 'Chevrolet', 'Ferrari')
AND sold IS FALSE;
```

/*
	Select the brand, model, condition and year from cars
		Where the year is 1961, 1963, 1965, 1967 or 1969
		and the condition is 3 or higher
		and sold is false
*/

```sql
SELECT brand, model, condition, year
FROM cars
WHERE year IN(1961, 1963, 1965, 1967, 1969)
AND condition >= 3
AND sold = FALSE;
```


/*
	Select brand, model, price and sold from cars
		filter out any cars which are sold
		show cars where the brand is none of ('Ford', 'Triumph', 'Chevrolet', 'Dodge')
		or the price is less than $50000
*/

```sql
SELECT brand, model, price, sold
FROM cars
WHERE (
    brand NOT IN('Ford', 'Triumph', 'Chevrolet', 'Dodge')
    OR price < 50000
)
AND sold = FALSE;   
```
