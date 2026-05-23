
## Database

The provided documents outline the fundamental concepts of database design,
 focusing on the Entity-Relationship (ER) Mo

## Database Design Process
Database design is the systematic process of creating a structure that efficiently 
stores data while ensuring data integrity, consistency, and minimal redundancy. The process typically follows five stages:

-Requirements Collection and Analysis: 
Gathering data needs from stakeholders and understanding business rules.

-Conceptual Database Design: 
Using models like the ER model to represent data concepts independently of any specific Database Management System (DBMS).

-Logical Database Design:
 Mapping the conceptual model to a specific data model (e.g., Relational Model) to create schemas.

-Physical Database Design: 
Determining file organization and access paths based on the chosen DBMS.

-Database Implementation: 
The actual creation and deployment of the database.

## ER Model Concepts

The ER model is a high-level conceptual data model used to describe the structure of
 a database in terms of entities and their relationships.

 Entities and Entity Sets
-Entity:
 A "thing" or object in the real world with an independent existence (e.g., a specific employee, a car, a house).

-Entity Set: 
A collection of similar entities (e.g., all employees in a company).

-Weak Entity:
 An entity that does not have a key attribute of its own. It depends on
  an "identifying" or "owner" entity for its existence (e.g., DEPENDENT is often a weak entity of EMPLOYEE).

 ## Types of Attributes
 Simple/Atomic:
  The smallest indivisible unit (e.g., Age).

Composite:
 Can be divided into smaller sub-parts (e.g., Address can be split into Street, City, and State).

Single-valued:
 Holds only one value for an entity (e.g., Date of Birth).

Multivalued: 
 Can have a set of values for the same entity (e.g., Phone Numbers, Degrees).

Derived: 
 Not stored physically but calculated from other attributes (e.g., Age derived from Date of Birth).

Key Attribute: 
 An attribute whose values are unique for every entity in the set (e.g., Social Security Number).

 ## Relational Model & Keys
Once the ER model is complete, it is transformed into a relational schema using tables.

Candidate Key:
 A set of attributes that could uniquely identify records (e.g., StudentID or Email).

Primary Key:
 The specific candidate key chosen to uniquely identify rows in a table.

Composite Key: 
 A key consisting of multiple attributes (e.g., combining StudentID and CourseID to identify an enrollment record).

 ## Transaction Integrity (ACID Properties)
For a database to be reliable, transactions must follow the ACID properties:

Atomicity: 
"All or nothing." A transaction must be completed entirely or not at all (e.g., if a bank transfer fails halfway, the money should not be deducted from the first account).

Consistency: 
  A transaction must move the database from one valid state to another, maintaining all integrity rules.

Isolation:
  Concurrent transactions should not interfere with each other; they should behave as if they are running sequentially.

Durability:  
  Once a transaction is committed, its changes are permanent, even in the event of a system crash.

## Extended Entity-Relationship (EER) Model
The standard ER model has limitations—specifically, it does not
 easily support Specialization (breaking an entity into sub-entities) or
  Generalization (combining entities into a higher-level entity). The EER model adds:

-Subclasses and Superclasses: e.g., EMPLOYEE (Superclass) and SECRETARY, ENGINEER (Subclasses).
-Inheritance: Subclasses inherit all attributes and relationship participations of the superclass.

## Relationships
Relationships describe how entities are associated with one another.

Cardinality Ratios:
1:1 (One-to-One):
 One entity relates to exactly one other (e.g., a Manager manages one Department).
1:N (One-to-Many):
 One entity relates to many others (e.g., one Department controls many Projects).
M:N (Many-to-Many):
 Many entities relate to many others (e.g., many Students enroll in many Courses).
Participation Constraints:
Total Participation (Existence Dependency): 
-Every entity in the set must participate in the relationship (indicated by a double line).
-Partial Participation: Only some entities participate (indicated by a single line).

