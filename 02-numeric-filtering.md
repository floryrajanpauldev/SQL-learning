## Numeric Filtering in SQL

Numeric filtering allows us to retrieve records based on numerical conditions.

We use the `WHERE` clause with comparison operators to filter numeric values.

### Example

```sql
SELECT brand, model, condition, price
FROM cars
WHERE condition > 3;
```

This retrieves cars whose condition value is greater than 3.

### Comparison Operators

| Operator | Meaning | Example |
|---|---|---|
| `=` | Equal to | `condition = 3` |
| `>` | Greater than | `price > 20000` |
| `<` | Less than | `price < 20000` |
| `>=` | Greater than or equal to | `year >= 2020` |
| `<=` | Less than or equal to | `year <= 2020` |
| `!=` | Not equal to | `price != 10000` |

### Key Takeaway

The `WHERE` clause filters rows based on a condition. Comparison operators help us filter numeric columns using values and ranges.


/*
	Select the brand, model, condition and price from cars
		find results where the price is less than $50,000
*/
```sql
SELECT brand, model, condition, price
FROM cars
WHERE price < 50000;
```