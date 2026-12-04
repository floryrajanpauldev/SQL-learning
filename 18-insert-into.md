# INSERT in SQL

## What is INSERT?

`INSERT` is used to add new records (rows) into an existing database table.

It is a Data Manipulation Language (DML) command.

## Syntax

```sql
INSERT INTO table_name (column1, column2, column3)
VALUES (value1, value2, value3);
```

## Example

Insert a new product into the `products` table:

```sql
INSERT INTO products (name, brand, price)
VALUES ('iPhone 17', 'Apple', 999);
```

This adds a new row with the specified values.

## INSERT Multiple Rows

We can insert multiple records using a single `INSERT` statement.

```sql
INSERT INTO products (name, brand, price)
VALUES
    ('Galaxy S25', 'Samsung', 899),
    ('Pixel 10', 'Google', 799),
    ('iPhone 17 Pro', 'Apple', 1099);
```

## INSERT Without Specifying Column Names

We can insert values without listing column names, but we must provide values in the exact order of the table's columns.

```sql
INSERT INTO products
VALUES (101, 'iPhone 17', 'Apple', 999);
```

This approach requires supplying values for all columns in the correct order, including appropriate values for columns that allow NULL or have defaults.

## Important Notes

- `INSERT INTO` specifies the table where records will be added.
- `VALUES` specifies the data to insert.
- The number of values must match the specified columns.
- Values must have compatible data types.
- String and date values are generally enclosed in single quotes.
- Columns with default values can be omitted when specifying column names.

## Remember

`INSERT` = Add new records to a table.

### For our example, we are adding two new cars
/*
	Retro rides have acquired two new cars this week:
		1. A Ford Escort RS2000 from 1978 in blue
				the car is from 1978, a 4/5 condition
				the car has not been sold and is listed at $39,000
		2. A 1977 Aston Martin V8 Vantage in dark green
				The car is in perfect condition
				and is listed for sale at $145,000
*/
```sql
INSERT INTO cars (brand, model, year, price, color, condition, sold)
VALUES
	('Ford Escort', 'RS2000', 1978, 39000, 'blue', 4, false ),
	('Aston Martin', 'V8 Vantage', 1977, 145000, 'dark green', 5, true)
```

/*
	Insert these two cars to the cars table:
		1. Brand: Chevrolet, model: Bel Air, year: 1955,
			retail_price: 50000, color: purple, condition 5, sold: false
		2. Brand: Porsche, model: 944 Turbo, year: 1986,
			retail_price: 48000, color: white, condition: 4, sold: false
*/

```sql
INSERT INTO cars (brand, mode, year, price, color, condition, sold)
VALUES
	('Chevrolet', 'Bel Air', 1955, 50000, 'purple' 5, FALSE),
	('Porche', 944 Turbo, 1086, 48000, 'white', 4, FALSE)

```