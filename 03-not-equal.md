/*
	Filter out cars from 1965
		Select the brand, model, year and price
*/
```sql
Select brand, model, year, price 
FROM cars
WHERE year != 1965;
```
we can also use <> symbol instead of != to get the same results

```sql
Select brand, model, year, price 
FROM cars
WHERE year <> 1965;
```

/*
	Find cars which are not yellow
		Select the brand, model, price and color
*/
```sql
SELECT brand, model, price, color
FROM cars
WHERE color != 'yellow';
```