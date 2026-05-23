 ## Relational Database Design 
# Features of Good Relational Designs
A good database design stores each fact in exactly one place. This models one clear concept per table and keeps your data clean.

## The Main Goals
Minimal Redundancy: Avoid repeating the same information over and over to save space.
No Anomalies: Prevent data errors when changing things:
Update Anomaly: Having to change the exact same fact across many different rows.  

Insertion Anomaly: Being unable to insert a new fact because it forces you to mix in an unrelated fact.  

Deletion Anomaly: Accidentally deleting a useful fact because you deleted an unrelated row.  

Lossless-Join Decomposition: If you split a messy table into smaller ones, you must be able to join them back together without losing data or creating fake, extra rows.  

Dependency Preservation: You should be able to enforce database rules on the split tables easily, without running slow, expensive table joins

## Decomposition Using Functional Dependencies

Decomposition means breaking one large table down into two or more smaller tables. We do this when a table has repeated data or breaks the rules of "Good Normal Forms" like 3NF or BCNF.

# Two Rules for a Good Split
Lossless Join: Joining the split tables together gives you exactly your original table back—no extra or missing rows. This works if the common column between the split tables uniquely identifies at least one of them.  
Dependency Preservation: You can still check all your database constraints and rules on the split tables individually without joining them back together first. 

# Normal Forms
Normalization is the process of organizing your database tables step-by-step to get rid of repeated data and modification anomalies.

# 1NF (First Normal Form): 
Every cell must contain only one single, indivisible value. You cannot have list-style values (like 17111111, 17222222 in one cell) or repeating columns like Phone1, Phone2.

# 2NF (Second Normal Form): 
Must be in 1NF, and removes partial dependencies. This means every non-key column must depend on the entire primary key, not just a part of a composite (multi-column) key.
Note: If your primary key is just a single column, it is automatically in 2NF once it hits 1NF.

# 3NF (Third Normal Form): 
Must be in 2NF, and removes transitive dependencies. Non-key columns should depend only on the primary keys, never on other non-key columns.

# BCNF (Boyce-Codd Normal Form): 
A slightly stricter, stronger version of 3NF. It says that for every rule where X determines Y, X must be a superkey (a unique identifier). 

# 4NF: 
Removes issues caused by multivalued dependencies (independent lists of facts mapped to one key).

# 5NF: 
Removes issues caused by join dependencies.

## DKNF (Domain-Key Normal Form): 
The ultimate, perfect theoretical design where all rules are automatically handled by simple domain and key constraints.

## Functional-Dependency Theory
A Functional Dependency (FD) is a rule written as X -> Y, meaning "X determines Y". If two rows have the same value for X, they must have the same value for y
Determinant: The left side (X).
Dependent: The right side (Y).
Trivial FD: A dependency where the right side is already part of the left side (e.g., AB -> A). 

## Armstrong's Axioms (The Golden Rules)
These rules let you figure out new dependencies from existing ones:   Reflexivity: 
If Y is a subset of X, then X -> Y.  
Augmentation: 
If X -> Y, then you can add Z to both sides (XZ -> YZ).  
Transitivity: 
If X -> Y and Y -> z, then X -> Z.

## Algorithms for Decomposition
These are systematic step-by-step recipes used to split up bad tables into BCNF or 3NF.
# BCNF Decomposition: 
If a table breaks BCNF rules, split it using the offending rule into two parts. Keep doing this until all tables pass. It is always lossless, but you might lose some dependencies.
# 3NF Synthesis: 
Uses the canonical cover ($F_c$) to create tables directly from your dependency rules. This method guarantees a lossless join and preserves all your dependencies. 

## Decomposition Using Multivalued Dependencies
A Multivalued Dependency (MVD) is written as X -> Y. It happens when one key independently points to multiple separate lists of things.
Example: 
A table stores a Student's independent Hobby choices and independent Language choices together. Because hobbies and languages have nothing to do with each other, you are forced to repeat rows to show every combination. This creates massive redundancy even without breaking basic functional dependency rules. The fix is to split them into two tables (Student/Hobby and Student/Language) to reach 4NF.

## Atomic Domains (Digging Deeper into 1NF)
An atomic value means a piece of data is treated as a single, indivisible unit by the database
Context matters: 
A full mailing address might be considered atomic if you just want to print a shipping label. But it is not atomic if your application needs to sort or filter data specifically by City or Postcode. If you need separate access, decompose the field.

## The Database-Design Process
Building a real database layout isn't done all at once; it's an iterative process where you move back and forth between stages:

1. Requirements Analysis (What data do users need?)
        ⬇
2. Conceptual Design (Sketching high-level ER Diagrams)
        ⬇
3. Logical Design (Turning diagrams into basic relational tables)
        ⬇
4. Schema Refinement (Using Normal Forms to clean up redundancy)
        ⬇
5. Physical Design (Choosing indexes and storage paths for speed)
        ⬇
6. Security & Application Design (Setting up views, roles, and code integration)

## Modelling Temporal Data
Standard tables only show what is true right now. Temporal data allows you to record history by tracking time dimensions alongside your facts.
The Core Time ConceptsValid Time: 
The period when a fact was true in the actual real world (e.g., the exact dates an employee lived at a specific house).  
Transaction Time: 
The exact moment the database saved that record into its system (crucial for system security logs and auditing).  
Bitemporal Data: 
A comprehensive table structure that records both Valid Time and Transaction Time together. 
Snapshot: 
A read-only look at what the data looked like at one single, exact moment in history. 