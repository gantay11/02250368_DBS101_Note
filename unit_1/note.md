## View of Data

A view of data explains how data is organized, stored, and accessed in a database.

# Levels of Data Abstraction
-Physical Level
Lowest level
Describes how data is stored (files, indexes, storage)
-Logical Level
Describes what data is stored and relationships
Example:
Student(Student_ID, Name, Department)
-View Level
Highest level
Shows only required data to users
Improves security and simplicity

## Purpose of Database Systems

Database systems solve problems of traditional file systems.
-Key Purposes:
Reduce Data Redundancy (avoid duplicate data)
Ensure Data Consistency
Enable Data Sharing
Maintain Data Integrity
Provide Data Security
Support Backup & Recovery
## History of Database Systems
Evolution Stages:
  File Systems (1950s–60s)
  Separate files for each application
  High redundancy
  Hierarchical Model
  Tree structure
  Example: IBM IMS
## Network Model
Multiple parent relationships
Example: CODASYL
-Relational Model
Tables (relations)
Proposed by E.F. Codd
-Uses SQL
Modern Databases
Object-oriented
NoSQL
Distributed
Cloud databases

## Database System Applications

Used in many industries:

Banking – accounts, transactions
Airlines – booking systems
Universities – student records
E-commerce – products, orders
Healthcare – patient data
Telecom – billing systems
1.5 Database Languages
DDL (Data Definition Language)
Defines structure
Commands: CREATE, ALTER, DROP
DML (Data Manipulation Language)
Manipulates data
Commands: INSERT, UPDATE, DELETE, SELECT
DCL (Data Control Language)
Controls access
Commands: GRANT, REVOKE
TCL (Transaction Control Language)
Manages transactions
Commands: COMMIT, ROLLBACK

## Most used language: SQL

## Database Design
Stages:
Conceptual Design
-ER Model (Entities & Relationships)
Logical Design
-Convert into tables
Physical Design
-Storage, indexing, access methods
# Goals:
Reduce redundancy
Improve efficiency
Maintain integrity

## Database Engine

Core system that manages data.
Functions:
-Data Storage
-Query Processing
-Transaction Management (ACID):
-Atomicity
-Consistency
-Isolation
-Durability
-Concurrency Control
Examples:
InnoDB
PostgreSQL
Oracle Engine
## Database Architecture
Types:
1-Tier
Database + application together
2-Tier
Client ↔ Database server
3-Tier (Most common)
Presentation (UI)
Application (Logic)
Database (Storage)
## Benefits:
Scalability
Security
Performance
## Database Users
Types:
-DBA (Database Administrator)
-Security, backup, tuning
-Application Programmers
-Build apps
-Sophisticated Users
-Use complex queries
-Specialized Users
-Build special systems (AI, CAD)
-End Users
-Use applications (students, customers)

## View of Data
A database provides different levels of abstraction to hide complexity:

Physical Level: Describes how data is stored (files, indexes).
Logical Level: Describes what data is stored and relationships.
View Level: Shows only required data to users (improves security).

## Purpose of Database Systems

DBMS overcomes file system problems:

Reduces data redundancy
Maintains data consistency
Enables data sharing
Ensures data integrity
Provides data security
Supports backup and recovery

## History of Database Systems

File Systems: Separate files, high redundancy
Hierarchical Model: Tree structure (single parent)
Network Model: Multiple relationships
Relational Model: Tables (most widely used, SQL-based)
Modern DBs: NoSQL, distributed, cloud databases

## Database Applications

Used in:
Banking (accounts, transactions)
Airlines (reservations)
Universities (student records)
E-commerce (orders, payments)
Healthcare (patient records)
Telecommunications (billing systems)

## Database Languages

DDL: Defines structure (CREATE, ALTER, DROP)
DML: Manipulates data (INSERT, UPDATE, DELETE, SELECT)
DCL: Controls access (GRANT, REVOKE)
TCL: Manages transactions (COMMIT, ROLLBACK)
SQL is the standard language used.

## Database Design

Process of organizing data efficiently:

Conceptual Design: ER model (entities & relationships)
Logical Design: Convert to tables
Physical Design: Storage, indexing
✔ Goal: Reduce redundancy, improve performance, maintain integrity

## Database Engine

Core component that manages data:

Handles storage and query processing
Ensures ACID properties:
Atomicity (all or nothing)
Consistency (valid data)
Isolation (independent transactions)
Durability (permanent data)
Supports concurrency control

## Database Architecture

1-Tier: Application + DB on same system
2-Tier: Client communicates with DB server
3-Tier: UI → Application → Database
✔ Provides better scalability, security, performance

## Database Users

DBA: Manages database (security, backup, tuning)
Application Programmers: Develop applications
Sophisticated Users: Use SQL queries
End Users: Use applications (students, customers)