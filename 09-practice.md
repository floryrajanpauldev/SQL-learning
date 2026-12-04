/*
	Select brand, model, and color from cars
		where the color is 'red'
		and the brand is not 'Ferrari'
		and the car has not been sold
*/
```sql
SELECT brand, model, color 
FROM cars
WHERE color LIKE '%red%'
AND brand != 'Ferrari'
AND sold IS FALSE;
```

/*
	Select brand, model, and color from cars
		where the color is not red, blue, or white
		and the brand is none of: Aston Martin, Bentley or Jaguar
		and sold is false
*/
```sql
SELECT brand, model, color
FROM cars
WHERE color NOT IN ('red', 'blue', 'white')
AND brand NOT IN ('Aston Martin', 'Bently', 'Jaguar')
AND sold IS FALSE
```

/*
	Select brand, model, year, sold from cars
		where the brand is 'Dodge' and year is in the 60s
		or the brand is either 'Ford' or 'Triumph' and the car is from the 70s
		only select cars where sold is not true
*/
```sql
SELECT brand, model, year, sold
FROM cars
WHERE (
    brand = 'Dodge'
    AND year BETWEEN 1960 AND 1969
)
OR (
    brand IN('Ford', 'Triumph')
    AND year BETWEEN 1970 AND 1979

)
AND sold IS FALSE;
```