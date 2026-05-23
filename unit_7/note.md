## Transactions, Concurrency Control, and Recovery Systems
# Simple Transaction Models
A transaction is a collection of database operations that forms a single logical unit of work.

# Basic Operations
Read(X): 
Transfers data item $X$ from the database on disk into a local buffer in main memory.

write(X): 
Transfers the updated value of data item X from the local buffer back out to the database disk.

## Transaction States
During its lifetime, a transaction moves through several stages:
Active: 
The initial state where the transaction is executing its read/write operations.
Partially Committed: 
After the final statement has been executed, but before the modifications are permanently saved to disk.
Committed: 
Successfully completed! Changes are now permanent.
Failed: 
Normal execution can no longer proceed due to an error or hardware crash.Aborted: 
The transaction is rolled back, and the database is restored to its exact state before the transaction started.

## Transaction Atomicity, Isolation, and Durability (ACID)

# Atomicity ("All-or-Nothing"): 
Either all operations of the transaction happen successfully, or none of them do. If a crash happens midway, the database undoes (rolls back) all partial actions.
# Isolation: 
Multiple transactions can run at the exact same time without interfering with each other. Concurrency control ensures that the intermediate states of a running transaction are hidden from other concurrent transactions.
# Durability: 
Once a transaction commits, its updates are safely and permanently written to non-volatile storage (the disk). Even if the entire system crashes or loses power a millisecond later, the data remains intact.

## Transaction Isolation Levels 
While perfect isolation is the safest option, running transactions fully isolated can slow down a database. SQL allows designers to choose lower isolation levels to boost speed, trading off strict safety for performance.

## Concurrency Anomalies (The Risks)
# Dirty Read: 
Transaction A reads data modified by Transaction B before Transaction B has committed. If Transaction B aborts, Transaction A just read fake data.
# Non-Repeatable Read: 
Transaction A reads a row value. Transaction B updates that same row and commits. Transaction A reads it again and finds a completely different value. 
# Phantom Read: 
Transaction A reads a set of rows matching a condition (e.g., Salary > 5000). Transaction B inserts a brand new row that matches the condition. Transaction A re-runs the query and sees a new "phantom" row.

## Serializability
When multiple transactions execute concurrently, their steps are interleaved in a Schedule.
# Serial Schedule: 
Transactions run completely one after another (no overlapping steps). This is perfectly safe but highly inefficient.
# Concurrent Schedule: 
Transactions overlap execution steps to maximize performance. 
# Serializability:  
A concurrent schedule is considered valid and correct if its final outcome yields the exact same database state as a serial execution.

## Types of Serializability

# Conflict Serializability:  
A schedule is conflict serializable if we can transform it into a serial schedule by repeatedly swapping pairs of adjacent, non-conflicting operations. Two operations conflict if they belong to different transactions, touch the exact same data item, and at least one of them is a Write.
# View Serializability: 
A slightly broader, less strict mathematical mapping that ensures transactions read and write identical data sequences as a serial baseline layout.
# Lock-Based Protocols
Locks are tokens used by the database engine to manage access to data items, ensuring concurrent transactions do not overwrite each other's work.

## Lock Types

# Shared Lock (S): 
Acquired for reading data. Multiple transactions can hold a Shared lock on the exact same item simultaneously.

# Exclusive Lock (X): 
Acquired for writing data. Only one transaction can hold an Exclusive lock on an item. No other transaction can read or write it while the lock is active.

## Two-Phase Locking Protocol (2PL)
This protocol guarantees conflict serializability by requiring that a transaction acquires and releases locks in two distinct, strict phases:
# Growing Phase: 
The transaction may acquire new locks but cannot release any existing locks.
# Shrinking Phase: 
The transaction may release locks but cannot acquire any new ones.

## Deadlock Handling
A Deadlock occurs when Transaction A holds a lock that Transaction B needs, while Transaction B holds a lock that Transaction A needs. Both sit waiting forever, completely stuck.

## Deadlock Prevention
The system checks for potential deadlocks before allocating a lock, using system timestamps to decide priority:

# Wait-Die Scheme (Non-preemptive): 
If an older transaction wants a lock held by a younger transaction, the older one waits. If a younger transaction wants a lock held by an older one, the younger one dies (aborts).

# Wound-Wait Scheme (Preemptive): 
If an older transaction wants a lock held by a younger transaction, the older one "wounds" (forces an abort on) the younger one to take the lock. If a younger transaction asks for a lock from an older one, the younger one waits.

# Deadlock Detection and Recovery 
The database allows deadlocks to happen naturally but actively monitors them:
# Wait-For Graph: 
The DBMS maintains a directed graph where nodes represent transactions and arrows show who is waiting for whom. If a cycle (loop) forms in the graph, a deadlock exists.
# Recovery: 
The system selects a "victim" transaction, aborts it to release its locks, and rolls back its changes so the remaining transactions can proceed.

## Concurrency Control Mechanisms 

Beyond locks, databases use other smart architectures to safely schedule transactions:
# Timestamp-Ordering Protocol: 
Every transaction receives a unique timestamp when it starts. The database processes conflicting read and write operations strictly in chronological order of their timestamps. If a transaction tries to read or write a value "from the future," it is immediately aborted and restarted.
# Validation-Based (Optimistic) Protocol: 
Transactions execute quickly without checking for locks, writing changes into private local buffers. Before completing, the transaction enters a Validation Phase to check if any other transaction altered the same data items. If no conflicts occurred, it commits; if a conflict is found, it aborts and restarts.

## Recovery Algorithms
When a system crashes, loses power, or suffers a hardware fault, Recovery Algorithms restore the database to a consistent, uncorrupted state.
# The Write-Ahead Log (WAL)
Before any data item is modified on the actual disk, a record describing the change must first be written into a secure, sequential Log file on non-volatile storage.

# ARIES Recovery Algorithm 
Advanced databases widely use the ARIES framework for handling crashes. It runs in three successive steps:
# Analysis Phase: 
Scans the log forward from the last known checkpoint to identify active transactions and dirty pages in memory at the time of the crash.
# Redo Phase: 
Repeats all logged changes forward to restore the database state exactly to the moment of the failure (bringing the system back to safety).
# Undo Phase: 
Steps backward through the log to undo and erase the changes of all transactions that were still active and uncommitted when the system crashed.

## Remote Backup Systems
To protect data against catastrophic physical events (like fires, floods, or complete power grid failures), companies mirror their primary database to a separate geographic location.
# Primary Site: 
The main operational database server handling active day-to-day user transactions.
# Backup Site (Remote/Secondary): 
A separate server that mirrors the primary database state using log replication.

