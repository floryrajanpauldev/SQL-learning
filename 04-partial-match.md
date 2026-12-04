# SQL – LIKE and NOT LIKE

## LIKE – Partial Matching

The `LIKE` operator searches for a specified pattern in a text column.

It is commonly used when we don't know the complete text value.

### Syntax

```sql
SELECT column_name
FROM table_name
WHERE column_name LIKE 'pattern';
```

### NOT LIKE – Excluding Partial Matches

The `NOT LIKE` operator retrieves records that do not match the specified pattern.

```sql
SELECT *
FROM cars
WHERE brand NOT LIKE '%toy%';
```

This retrieves cars whose brand does not contain `toy`.

## SQL Wildcards

| Wildcard | Meaning |
|---|---|
| `%` | Matches zero or more characters |
| `_` | Matches exactly one character |

### Examples

```sql
-- Starts with T
SELECT * FROM cars
WHERE brand LIKE 'T%';

-- Ends with a
SELECT * FROM cars
WHERE brand LIKE '%a';

-- Contains toy
SELECT * FROM cars
WHERE brand LIKE '%toy%';

-- Does not contain toy
SELECT * FROM cars
WHERE brand NOT LIKE '%toy%';
```

## Key Takeaways

- `LIKE` is used for partial text matching.
- `NOT LIKE` excludes matching records.
- `%` represents zero or more characters.
- `_` represents exactly one character.


/*
	Select the brand, model, color and year
		find any car where the color includes 'green'
*/
```sql
SELECT brand, model, color, year
FROM cars
WHERE color LIKE '%green%';
```

/*
	Select the brand, model, color and year
		find any car where the color does not includes 'green'
*/

```sql
SELECT brand, model, color, year
FROM cars
WHERE color NOT LIKE '%green%';
```

/*
	Select the brand, model, color and year for cars
		where the model is 'DB' followed by any other single character
*/

```sql
SELECT brand, model, color, year
FROM cars
WHERE model LIKE 'DB%';
```