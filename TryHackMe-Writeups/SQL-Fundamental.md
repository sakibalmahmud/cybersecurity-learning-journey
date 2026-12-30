# SQL Fundamentals – TryHackMe

**Room Link:** https://tryhackme.com/room/sqlfundamentals

## Introduction

Databases are organized collections of structured information or data that are easily accessible and can be manipulated or analyzed.

**There are 2 types of databases:**

1. **Relational Databases:** Store structured data, meaning the data inserted into the database follows a predefined structure. For example, user data may consist of `first_name`, `last_name`, `email_address`, `username`, and `password`. When a new user joins, an entry is created in the database following this structure.

2. **Non-relational Databases:** Instead of storing data in the tabular format described above, they store data in a non-tabular format.

## Task 3 – SQL

SQL is a programming language that can be used to query, define, and manipulate data stored in a relational database.

**The Benefits of SQL and Relational Databases:**

- **Fast:** Relational databases can return massive amounts of data quickly thanks to indexing and optimized query processing.
- **Easy to Learn:** Unlike many programming languages, SQL uses English-like syntax, making it easier to learn.
- **Reliable:** Relational databases help ensure data accuracy by enforcing a structure that data must follow before it can be inserted.
- **Flexible:** SQL offers a wide range of querying capabilities, allowing users to perform large-scale data analysis efficiently.

We can connect to SQL in the lab machine using the following command and the password provided by TryHackMe:

```bash
user@tryhackme$ mysql -u root -p
```

## Task 4 – Database and Table Statements

There are different types of SQL statements that help us understand how SQL interacts with databases.

**CREATE DATABASE:** Used to create a new database.

```sql
mysql> CREATE DATABASE database_name;
```

**SHOW DATABASES:** After creating a database, we can view all available databases using the `SHOW DATABASES` statement.

```sql
mysql> SHOW DATABASES;
```

**USE DATABASE:** Used to select and activate a database.

```sql
mysql> USE thm_bookmarket_db;
```

**DESCRIBE:** Used to describe the structure and columns inside a table.

```sql
mysql> DESCRIBE book_inventory;
```

**ALTER:** The `ALTER` statement can be used to make changes to a table, such as renaming columns, changing data types, or removing columns.

```sql
mysql> ALTER TABLE book_inventory
ADD page_count INT;
```

**Practical Questions:**

**1. Using the statement you've learned to list all databases, it should reveal a database with a flag for a name. What is it?**

I used the `SHOW DATABASES;` statement inside SQL and found the flag.

**Answer:**

`THM{575a947132312f97b30ee5aeebba629b723d30f9}`

**2. In the list of available databases, you should also see the `task_4_db` database. Set this as your active database and list all tables in this database. What is the flag present here?**

**Answer:**

`THM{692aa7eaec2a2a827f4d1a8bed1f90e5e49d2410}`

## Task 5 – CRUD Operations

CRUD stands for **C**reate, **R**ead, **U**pdate, and **D**elete. These are the basic operations in any system that manages data.

**Create Operation (INSERT):** The Create operation adds new records to a table.

```sql
mysql> INSERT INTO books (id, name, published_date, description)
    VALUES (1, "Android Security Internals", "2014-10-14", "An In-Depth Guide to Android's Security Architecture");

Query OK, 1 row affected (0.01 sec)
```

**Read Operation (SELECT):** The `SELECT` statement retrieves records from a table. The `*` symbol indicates that all columns should be retrieved.

```sql
mysql> SELECT * FROM books;
```

If we want to select specific columns, such as `name` and `description`, we specify them instead of using the `*` symbol.

```sql
mysql> SELECT name, description FROM books;
```

**Update Operation (UPDATE):** The Update operation modifies an existing record within a table.

```sql
mysql> UPDATE books
    SET description = "An In-Depth Guide to Android's Security Architecture."
    WHERE id = 1;
```

**Summary:**

- **Create (INSERT statement):** Adds a new record to the table.
- **Read (SELECT statement):** Retrieves records from the table.
- **Update (UPDATE statement):** Modifies existing data in the table.
- **Delete (DELETE statement):** Removes records from the table.

**Practical Questions:**

**1. Using the `tools_db` database, what is the name of the tool in the `hacking_tools` table that can be used to perform man-in-the-middle attacks on wireless networks?**

I used a `SELECT` query to retrieve the tool name.

**Answer:** Wi-Fi Pineapple

**2. Using the `tools_db` database, what is the shared category for both USB Rubber Ducky and Bash Bunny?**

I used the following query:

```sql
SELECT category
FROM hacking_tools
WHERE name IN ('USB Rubber Ducky', 'Bash Bunny');
```

**Answer:** USB attack

## Task 6 – Clauses

A clause is a part of an SQL statement that specifies the criteria for retrieving or manipulating data.

This task focuses on the following clauses: `DISTINCT`, `GROUP BY`, `ORDER BY`, and `HAVING`.

**DISTINCT Clause:** The `DISTINCT` clause is used to avoid duplicate records in a query by returning only unique values.

```sql
mysql> SELECT DISTINCT name FROM books;
+----------------------------+
| name                       |
+----------------------------+
| Android Security Internals |
| Bug Bounty Bootcamp        |
| Car Hacker's Handbook      |
| Designing Secure Software  |
| Ethical Hacking            |
+----------------------------+
```

**GROUP BY Clause:** The `GROUP BY` clause groups records that have the same values in specified columns. It is useful when working with aggregate functions.

```sql
mysql> SELECT name, COUNT(*)
    FROM books
    GROUP BY name;
```

**ORDER BY Clause:** The `ORDER BY` clause sorts the records returned by a query in ascending or descending order. We can use `ASC` and `DESC` to specify the sorting direction.

```sql
mysql> SELECT *
    FROM books
    ORDER BY published_date ASC;
```

**Practical Questions:**

**1. Using the `tools_db` database, what is the total number of distinct categories in the `hacking_tools` table?**

I used the following query:

```sql
SELECT COUNT(DISTINCT category)
FROM hacking_tools;
```

**Answer:** 6

**2. Using the `tools_db` database, what is the first tool (by name) in ascending order from the `hacking_tools` table?**

I used the following query:

```sql
SELECT *
FROM hacking_tools
ORDER BY name ASC;
```

**Answer:** Bash Bunny

**3. Using the `tools_db` database, what is the first tool (by name) in descending order from the `hacking_tools` table?**

I used the following query:

```sql
SELECT *
FROM hacking_tools
ORDER BY name DESC;
```

**Answer:** Wi-Fi Pineapple

## Task 7 – Operators

When working with SQL and dealing with logic and comparisons, operators help us filter and manipulate data effectively.

**LIKE Operator:** The `LIKE` operator is commonly used with clauses like `WHERE` to filter for specific patterns within a column.

```sql
mysql> SELECT *
    FROM books
    WHERE description LIKE "%guide%";
```

**AND Operator:** The `AND` operator uses multiple conditions within a query and returns `TRUE` if all conditions are true.

```sql
mysql> SELECT *
    FROM books
    WHERE category = "Offensive Security"
    AND name = "Bug Bounty Bootcamp";
```

**OR Operator:** The `OR` operator combines multiple conditions and returns `TRUE` if at least one condition is true.

```sql
mysql> SELECT *
    FROM books
    WHERE name LIKE "%Android%"
    OR name LIKE "%iOS%";
```

**BETWEEN Operator:** The `BETWEEN` operator checks whether a value exists within a defined range.

```sql
mysql> SELECT *
    FROM books
    WHERE id BETWEEN 2 AND 4;
```

**Equal To Operator:** The `=` operator compares two expressions and checks whether they are equal.

```sql
mysql> SELECT *
    FROM books
    WHERE name = "Designing Secure Software";
```

**Not Equal To Operator:** The `!=` operator checks whether two expressions are not equal.

```sql
mysql> SELECT *
    FROM books
    WHERE category != "Offensive Security";
```

**Less Than Operator:** The `<` operator checks whether a value is less than another value.

```sql
mysql> SELECT *
    FROM books
    WHERE published_date < "2020-01-01";
```

**Practical Questions:**

**1. Using the `tools_db` database, which tool falls under the Multi-tool category and is useful for pentesters and geeks?**

I used the following query:

```sql
SELECT *
FROM hacking_tools
WHERE category = 'Multi-tool'
AND description LIKE '%pentesters%'
AND description LIKE '%geeks%';
```

**Answer:** Flipper Zero

**2. Using the `tools_db` database, what is the category of tools with an amount greater than or equal to 300?**

I used the following query:

```sql
SELECT category
FROM hacking_tools
WHERE amount >= 300;
```

**Answer:** RFID cloning

## Task 8 – Functions

When working with data, functions help us simplify queries, perform calculations, and manipulate data.

**CONCAT() Function:** This function combines two or more strings. It is useful for combining text from different columns.

```sql
mysql> SELECT CONCAT(name, " is a type of ", category, " book.") AS book_info
FROM books;
```

**SUBSTRING() Function:** This function retrieves a substring from a string, starting at a specified position. The length of the substring can also be specified.

```sql
mysql> SELECT SUBSTRING(published_date, 1, 4) AS published_year
FROM books;
```

**LENGTH() Function:** This function returns the number of bytes in a string.

```sql
mysql> SELECT LENGTH(name) AS name_length
FROM books;
```

**COUNT() Function:** This function returns the number of records or values within a query.

```sql
mysql> SELECT COUNT(*) AS total_books
FROM books;
```

**SUM() Function:** This function calculates the sum of all non-NULL values in a specified column.

```sql
mysql> SELECT SUM(price) AS total_price
FROM books;
```

**Practical Questions:**

**1. Using the `tools_db` database, what is the tool with the longest name based on character length?**

I used the following query:

```sql
SELECT name, LENGTH(name) AS name_length
FROM hacking_tools
ORDER BY name_length DESC;
```

**Answer:** USB Rubber Ducky

**2. Using the `tools_db` database, what is the total sum of all tools?**

I used the following query:

```sql
SELECT SUM(amount) AS total
FROM hacking_tools;
```

**Answer:** 1444

**3. Using the `tools_db` database, what are the tool names where the amount does not end in 0, and group the tool names concatenated by "&"?**

I used the following query:

```sql
SELECT GROUP_CONCAT(name SEPARATOR ' & ') AS name_nonzero
FROM hacking_tools
WHERE SUBSTRING(amount, -1, 1) != '0';
```

**Answer:** Flipper Zero & iCopy-XS
