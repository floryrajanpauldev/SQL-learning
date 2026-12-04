SQL – BETWEEN

The BETWEEN operator filters records within a specified range. It includes both the starting and ending values.

/*
	Select cars made between 1980 and 1989
		show the brand, model, year and price
*/

```sql
SELECT brand, model, year, price 
FROM cars
WHERE year BETWEEN 1980 AND 1989
```

/*
	Select brand, model, condition, color and price from cars
		where the price is between $20,000 and $60,000
		and the condition is between 1 and 3
		and the color contains red
*/
```sql
SELECT brand, model, condition, color, price
FROM cars
WHERE price BETWEEN 20000 AND 60000
AND condition BETWEEN 1 AND 3
AND color LIKE '%red%'
```


Key Takeaways
BETWEEN checks whether a value falls within a range.
Both boundary values are included.
It can be used with numbers, dates, and text values.