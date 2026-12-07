# SQL Injection and Prevention

## 1. What is SQL Injection?

SQL Injection (SQLi) is a security vulnerability that occurs when an application incorrectly handles user input and allows malicious SQL statements to be executed against a database.

Attackers can enter malicious input through a frontend application. If the backend does not properly process that input, it may be interpreted as part of an SQL query.

This can compromise the security and integrity of an application and its database.

## 2. What Can SQL Injection Do?

An attacker may attempt to:

- **Expose sensitive data:** Access confidential database information.
- **Bypass authentication:** Gain unauthorized access.
- **Modify data:** Change existing database records.
- **Delete data:** Remove records from database tables.
- **Execute administrative operations:** Perform unauthorized database operations.

## 3. How Does SQL Injection Happen?

Imagine we have a `cars` table and want to retrieve cars based on a brand entered by the user.

The user enters `Ford` as the brand.

### Step 1: Create an SQL Query with a Placeholder

```sql
/*
 Select the brand, model and price from cars
 In the WHERE clause, match against our placeholder value
*/

SELECT brand, model, price
FROM cars
WHERE brand = <<BRAND>>;
```

`<<BRAND>>` is a custom placeholder that will be replaced with the user's input.

### Step 2: Replace the Placeholder with User Input

```javascript
// Replace placeholder with user input
query = query.replace('<<BRAND>>', userInput);
```

If the user enters `Ford`, the resulting SQL query becomes:

```sql
SELECT brand, model, price
FROM cars
WHERE brand = 'Ford';
```

This returns cars whose brand is Ford.

### Step 3: Malicious User Input

An attacker could provide malicious input instead of a normal brand name.

```javascript
const userInput = `'Ford' OR 1=1`;
```

When the placeholder is replaced, the resulting SQL query becomes:

```sql
SELECT brand, model, price
FROM cars
WHERE brand = 'Ford' OR 1=1;
```

### Why Does This Return All Cars?

Let's break down the WHERE condition:

- `brand = 'Ford'` – Checks whether the car brand is Ford.
- `1=1` – This condition is ALWAYS TRUE.
- `OR` – Only one condition needs to be TRUE.

Since `1=1` is always TRUE, the entire WHERE condition becomes TRUE for every row.

**Result:** Instead of returning only Ford cars, the query returns ALL cars from the table.

This is an example of SQL Injection.

---

## 4. Preventing SQL Injection Using Parameterization

Parameterization separates SQL instructions from user-provided values.

Instead of directly replacing user input inside an SQL query, we use a parameter placeholder.

### SQL Query

```sql
/*
 Select the brand, model and price from cars
 Use a parameter value of $1
 Pass the user input in index.js
*/

SELECT brand, model, price
FROM cars
WHERE brand = $1;
```

### Passing User Input

The `$1` is a positional parameter placeholder.

The application passes the user's input separately from the SQL query.

For example, in a Node.js PostgreSQL application:

```javascript
const userInput = 'Ford';

const result = await client.query(
    'SELECT brand, model, price FROM cars WHERE brand = $1',
    [userInput]
);
```

If the user enters:

```javascript
const userInput = `'Ford' OR 1=1`;
```

The entire input is treated as a brand value, not executable SQL.

**Important:** The SQL statement and its parameter values are sent separately. The database does not interpret the parameter as part of the SQL command.

---

## 5. Five Ways to Prevent SQL Injection

### 1. Parameterized Queries

Use parameterized queries to separate SQL instructions from user input.

- SQL queries contain placeholders.
- User input is passed separately as parameter values.
- Parameters are treated as data, not executable SQL.
- This prevents user input from changing the intended SQL query.

### 2. Use ORMs (Object-Relational Mappers)

ORMs allow developers to work with database records as objects rather than writing raw SQL for every operation.

They provide an abstraction layer between application code and the database.

Examples:
- SQLAlchemy (Python)
- Django ORM (Python)
- Prisma (JavaScript/TypeScript)

ORMs can help prevent SQL Injection by using parameterized queries internally.

**Important:** ORMs do not automatically guarantee security. Unsafe raw SQL queries or improperly constructed dynamic queries can still introduce SQL Injection vulnerabilities.

### 3. Validate and Sanitize Inputs

Validate user input before processing it.

- Check that inputs follow the expected format.
- Reject unexpected or invalid values.
- Use allowlists to specify acceptable input values.
- Apply appropriate input validation on the backend.

For example, if the application expects a car brand, we can validate that the input matches an allowed brand.

**Important:** Input validation is an additional security layer. It does not replace parameterized queries.

### 4. Limit Database Privileges

Follow the principle of least privilege.

- Give database accounts only the permissions they need.
- Avoid using administrator or superuser accounts for normal application operations.
- Restrict access to sensitive tables and operations.

For example, an application that only needs to read car records should not have permission to delete database tables.

This limits the potential damage if an application is compromised.

### 5. Use Web Application Firewalls (WAFs)

A Web Application Firewall (WAF) helps identify and block potentially malicious web requests.

It can detect common SQL Injection patterns and block suspicious requests before they reach the application.

Examples of WAF services and tools:

- AWS WAF
- Cloudflare WAF
- ModSecurity

WAFs provide an additional layer of protection but should not replace secure coding practices.

---

## 6. Important Notes

- SQL Injection occurs when malicious input changes the intended SQL query.
- Directly concatenating or replacing user input in SQL queries is unsafe.
- `OR 1=1` is a common example of an always-true condition.
- Parameterized queries separate SQL instructions from user-provided data.
- ORMs provide an abstraction layer and often use parameterized queries.
- Input validation helps reject unexpected values.
- Database privileges should follow the principle of least privilege.
- WAFs provide an additional layer of protection.

## Remember

**The five prevention techniques:**

1. Parameterized Queries
2. ORMs
3. Input Validation and Sanitization
4. Limiting Database Privileges
5. Web Application Firewalls (WAFs)

**Most important takeaway:** Always use parameterized queries when passing user input to a database. Other security measures provide additional layers of protection.

