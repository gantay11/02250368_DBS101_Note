## Join Expressions
A way to link data from two or more tables using a common column.

# Inner Join: 
Only keeps data that matches in both tables. (If a student doesn't have a grade, they disappear from the list).

# Left Outer Join: 
Keeps everything from the first (left) table, even if there is no match in the second (right) table. Missing data shows up as NULL (empty).

# Full Outer Join: 
Keeps absolutely everything from both tables, matching what it can.

"SQL
SELECT students.name, grades.score
FROM students
LEFT JOIN grades ON students.id = grades.student_id;"

## Views
A "saved query" that looks and acts just like a real table, but doesn't actually store any data itself.

# Why use it? 
It saves you from typing giant, messy queries over and over. You save the query once, name it, and call it like a regular table.

# Security:
You can hide sensitive columns (like salaries) by creating a view that only shows public columns (like names and departments).

SQL
-- Create the saved query
CREATE VIEW GraduateStudents AS 
SELECT id, name FROM students WHERE grade_level = 'Graduate';

-- Use it like a real table
SELECT * FROM GraduateStudents;

## Transactions
Bundling a group of SQL actions together so they run as an all-or-nothing pack.

# The Rule (ACID):  
If one step fails, the whole thing gets canceled.

# Analogy: 
Transferring money. Step 1: Subtract $100 from Account A. Step 2: Add $100 to Account B. If the power goes out after Step 1, the transaction rolls back so money doesn't just vanish.

COMMIT means save changes permanently. ROLLBACK means undo everything.

SQL
BEGIN TRANSACTION;
  UPDATE accounts SET balance = balance - 100 WHERE id = 1;
  UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT; -- Saves it. If an error happened, we would use ROLLBACK instead.

## Integrity Constraints
Safety rules you lock onto your tables to keep bad, messy data out.

# Primary Key: 
A unique ID for every row (like a Social Security Number). It cannot be empty or repeated.

# Foreign Key: 
Links a row to a primary key in another table. It stops you from adding a student to a class ID that doesn't even exist.
Check: Forces data to follow a rule (e.g., age >= 18).

SQL
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    age INT CHECK (age >= 18),
    country_id INT,
    FOREIGN KEY (country_id) REFERENCES countries(id)
);

## SQL Data Types and Schemas
Setting up your filing system (Schemas) and choosing what kind of data goes into your files (Data Types).

Schema: Think of it as a folder/directory inside your database to organize your tables (e.g., an HR folder vs. a Sales folder).

# Advanced Data Types:

TIMESTAMP: Records exact date and time.
BLOB: Stores huge binary files (like photos or PDFs).
CLOB: Stores massive blocks of text (like whole articles).

## Index Definition
A hidden shortcut map created to help the database find rows instantly.
Analogy: The index at the back of a textbook. Instead of flipping through all 500 pages to find the word "SQL", you look at the index to find the exact page.

The Catch: Indexes make reading data (SELECT) incredibly fast, but they make writing data (INSERT/UPDATE) a bit slower because the database has to update the index map every single time.

SQL
-- Creates an index to find customers by last name instantly
CREATE INDEX idx_last_name ON customers(last_name);

## Authorization
Security settings to control who is allowed to touch your data.
GRANT: Gives a user permission to do something (like read or edit a table).
REVOKE: Takes that permission back away.

SQL
GRANT SELECT ON employees TO manager_user;   -- Manager can now view the table
REVOKE DELETE ON employees FROM manager_user; -- Manager is banned from deleting rows

## Accessing SQL from Programming Languages
How standard computer apps (written in Python, Java, or C#) talk to databases.
Drivers (JDBC/ODBC): The software translators that let a programming language send a SQL statement over the network to a database.
ORMs (Object-Relational Mapping): Smart tools that let programmers interact with database tables using regular app code, completely hiding the raw SQL queries in the background.

## Functions and Stored Procedures
Saving mini-programs directly inside your database so you can reuse them easily.

They take an input, calculate something, and must return a single answer back. You can use them right inside a normal SELECT statement.

Stored Procedures: Used for complex, multi-step actions. They don't have to return a value, and they can run transactions. You run them using the CALL command.

SQL
-- Running a saved procedure program
CALL UpgradeUserToPremium(user_id => 45);

## Triggers
Automated, invisible scripts that sit and wait for something to happen.
How they work: You set them to fire automatically right BEFORE or AFTER an INSERT, UPDATE, or DELETE happens on a table.
Use case: Keeping an automated history log. If someone updates a price, a trigger can automatically copy the old price into a history log table.

SQL
CREATE TRIGGER run_after_delete
AFTER DELETE ON products
FOR EACH ROW
BEGIN
    -- Automatically log which product was deleted
    INSERT INTO trash_log(product_id) VALUES (OLD.id);
END;

## Recursive Queries
A query that repeats itself over and over until it finishes a task.
Why use it? It is mandatory for hierarchical data—things that look like a family tree, an organization chart (who reports to who), or network folder structures.
It starts at a base anchor point (e.g., the CEO) and keeps looping downward to find everyone who reports to them, step-by-step.

SQL
WITH RECURSIVE FamilyTree AS (
    SELECT id, name FROM people WHERE name = 'Grandpa' -- Start here
    UNION ALL
    SELECT p.id, p.name FROM people p 
    JOIN FamilyTree f ON p.parent_id = f.id -- Loop down to children
)
SELECT * FROM FamilyTree;

## Advanced Aggregation Features
What it is: Advanced functions used for data analysis and generating business reports.

Window Functions (OVER clause): Standard math functions like SUM() collapse your rows into a single number. Window functions calculate math values across rows without collapsing them, allowing you to view individual details alongside grouped totals.
Ranking: Tools like ROW_NUMBER() or RANK() automatically number your rows from highest to lowest based on a column (like ranking salespeople by their total sales numbers).

SQL
-- Shows individual sales amounts alongside a running total calculation
SELECT sale_date, amount,
       SUM(amount) OVER (ORDER BY sale_date) AS running_total
FROM sales;