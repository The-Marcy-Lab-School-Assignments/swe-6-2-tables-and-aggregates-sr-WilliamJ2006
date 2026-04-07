# Short Response: Creating Tables and Aggregates

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a data type? Why does it matter what type you assign to a column? Give an example of what could go wrong if you used the wrong type.

**Your answer:**
A data type is the type of value that a column holds, for example `Int` or `Text`. If you use the wrong data type, the column will only accept that data type so any of the right data types will get automatically rejected by the table.

---

## Question 2

What is a constraint? Name two constraints and explain what each one enforces.

**Your answer:**
An example of a constraint is `NOT NULL`, this constraint tells sql that this column can't be empty or blank/no assigned value. Another exmaple is `UNIQUE`, unique tells sql that in this table, meaning two rows can't have any repeating values for that column.

---

## Question 3

What is the difference between `WHERE` and `HAVING`? Can you use both in the same query? If so, what does each one do?

**Your answer:**
The difference between `WHERE` and `HAVING` is how `WHERE` filters for rows based on a condition before any aggregate functions run, while `HAVING` runs and filters by a condition after aggregate functions and grouping.

---

## Question 4

What is a seed file? Why is seeding important when working on a team?

**Your answer:**
A seed file is a `sql` file that builds the database and table from scratch. It contains a `DROP` to reset the database when the seed file, this is used in testing and not in production to ensure the database works as intended and expected. A `CREATE` to create both the database and the table we're inserting into the database, for the table we include the column name, data type, and constraints. And lastly `INSERT INTO` for filling our table with data.

Seeding is important in a team as it allows for all members to recreate the environment to both test and build off of, ensuring the result is predictable and expected.

---

## Question 5

You have a table called `orders` with a `customer_name` column and a `total` column. Write a SQL query that shows each customer's total spending, but only includes customers who have spent more than $100 in total.

```sql
-- Your query here
SELECT customer_name, SUM(total) AS total_spent FROM orders GROUP BY customer_name HAVING SUM(total) > 100;
```
