# SQL-learning

Learning from Scrimba - https://scrimba.com/learn-sql-c0aviq0aha

## Install Node.js on macOS

1. Download the macOS **LTS** installer from [nodejs.org](https://nodejs.org/). Choose the installer that matches your Mac (Apple silicon or Intel), open the downloaded `.pkg` file, and follow the installer prompts.
2. Open Terminal (or the VS Code terminal) and check that Node.js and npm are available:

   ```sh
   node --version
   npm --version
   ```

   Both commands should print version numbers. If they do, open this repository folder in the terminal and continue below. If a command is not found, close and reopen the terminal after installation.

## Set up PGlite

PGlite runs PostgreSQL in your Node.js app, so you can practice SQL without setting up a separate database server. In this repository folder, run:

```sh
npm init -y
npm install @electric-sql/pglite
```

Create a file named `index.mjs` with this starter program:

```js
import { PGlite } from '@electric-sql/pglite'

const db = new PGlite()

await db.exec(`
  CREATE TABLE students (
    id INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    course TEXT NOT NULL
  );

  INSERT INTO students (name, course)
  VALUES ('Alex', 'SQL'), ('Sam', 'Databases');
`)

const result = await db.query('SELECT id, name, course FROM students ORDER BY id')
console.table(result.rows)
```

Run it:

```sh
node index.mjs
```

`db.exec()` is useful for running multiple SQL statements. Use `db.query()` to run a query and read its results. For values that change, pass parameters instead of building SQL strings:

```js
const result = await db.query(
  'SELECT * FROM students WHERE course = $1',
  ['SQL'],
)
console.table(result.rows)
```

This example uses an in-memory database, so its data is reset each time you run the program. To keep it on disk between runs, initialize it with a directory path instead:

```js
const db = new PGlite('./pgdata')
```

Continue practicing by changing the SQL statements in `index.mjs`. See the [PGlite getting started guide](https://pglite.dev/docs/) for more options and examples.
