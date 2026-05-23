## Overview of SQL
SQL (Structured Query Language) is the standard language used to interact with relational databases.
 It allows users to define database structures, insert, retrieve, and modify data.

## Relational Structure: Data is stored in tables consisting of rows (records) and columns (attributes).

# Key Characteristics:

It is a complete database language (supports both definition and manipulation).
It is easy to use and handles large datasets efficiently.
It is the most widely used query language in real-world systems.

# Categories of SQL Commands

SQL is divided into functional categories:

DDL (Data Definition Language): Defines and modifies the structure of database objects (e.g., CREATE, ALTER, DROP).
DML (Data Manipulation Language): Used to modify or manipulate the data within tables (e.g., INSERT, UPDATE, DELETE).
DQL (Data Query Language): Focused on data retrieval (e.g., SELECT).
DCL (Data Control Language): Used for access control and permissions (e.g., GRANT, REVOKE).

# Data Definition and Constraints

DDL commands are used to build the schema and enforce data integrity.
CREATE TABLE: Used to define a new table.
Example: CREATE TABLE Student (StudentID INT PRIMARY KEY, Name VARCHAR(50), Age INT);

Integrity Constraints: Rules that ensure database correctness:

PRIMARY KEY:
 A unique identifier for each record; cannot be NULL.

FOREIGN KEY:
 Establishes a link between two tables to maintain referential integrity.

NOT NULL:
 Ensures a column cannot have an empty value.

UNIQUE: 
Ensures all values in a column are different.

# Data Querying (The SELECT Statement)
The SELECT statement is the most used SQL command for retrieving data.

Key Clauses & Operators:
WHERE: Filters records based on specific conditions.
ORDER BY: 
Sorts the results in ascending (ASC) or descending (DESC) order.
GROUP BY:
Groups rows that have the same values into summary rows (often used with aggregate functions like COUNT, AVG, SUM).

HAVING:
Used to filter groups (since WHERE cannot be used with aggregate functions).

Special Operators:
LIKE: 
 Used for pattern matching (e.g., WHERE Name LIKE 'A%' finds names starting with A).
BETWEEN: 
 Filters values within a specific range.
IN: 
 Specifies multiple possible values for a column.

# Set Operations
 Set operations combine results from two or more queries. For these to work, both queries must have the same number of columns with compatible data types.

UNION:
 Combines results and removes duplicates.

UNION ALL:
 Combines results and keeps all duplicates (faster performance).

INTERSECT:
 Returns only rows that appear in both query results.

EXCEPT: 
 Returns rows from the first query that are not in the second.

# Modifying the Database
INSERT: 
Adds new records.
Example: INSERT INTO Student (StudentID, Name, Age) VALUES (1, 'John', 20);

UPDATE: 
Modifies existing data.

Crucial: 
Always use a WHERE clause; otherwise, all rows in the table will be updated.

DELETE: 
Removes records.

Crucial: 
Using DELETE FROM TableName; without a WHERE clause removes all records but keeps the table structure intact.

# Advanced Concepts
Subqueries: 
A query nested inside another query (e.g., using a SELECT inside a WHERE clause).

NULL Handling:
 NULL represents missing or unknown data. It is not equivalent to zero or an empty string. You must use IS NULL or IS NOT NULL to check for these values.

Reliability (ACID):

Atomicity: Transactions are "all or nothing."

Consistency: Moves the database from one valid state to another.

Isolation: Transactions do not interfere with each other.

Durability: Changes are permanent once committed.