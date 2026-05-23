
## UNIT VI: INDEXING AND QUERY PROCESSING6.
Basic Concepts of IndexingIndexing is a technique used to speed up data retrieval by maintaining a 
separate helper structure that stores search keys along with pointers to the actual data rows.  
# Without Indexing: 
The database must perform a slow linear search, checking every single row one by one. 
# With Indexing: 
It can jump directly to the required row, minimizing disk read operations.  

# Indexing StructuresSingle-Level Index: 
A simple, linear list of keys and pointers. It becomes highly inefficient for large databases.   

# Multi-Level Index:   
An index built on top of another index to drastically reduce the search space.  
B+ Tree Structure: The most important indexing structure used by modern databases.  
Internal nodes store keys only to control the direction of the search.  
Leaf nodes store actual data pointers and are linked together as a structural list for fast sequential access.  
All leaf nodes stay perfectly balanced at the exact same level. 

## Ordered vs. Unordered IndicesOrdered Index:  
Records are stored sorted by key. It is highly efficient for range queries (e.g., Age > 20) but results in slower data insertions because order must be maintained.  Unordered Index (Heap File): Records are placed randomly. It allows very fast insertions but results in slow searches and inefficient range queries.  

# Specialized IndexingTemporal Indexing: 
Built to handle time-based queries and historical analysis.  Spatial Indexing: Handles locations, maps, and geometry data using specialized spatial tree shapes like R-trees or Quad-trees.  

# Query Processing and OptimizationQuery:
processing is the journey an SQL query takes from what the user writes to the final returned result.  

[SQL Query] ➔ [Parsing] ➔ [Translation] ➔ [Optimization] ➔ [Execution]

# Parsing:  
The DBMS checks if your SQL statement is written correctly with valid syntax, tables, and column names.  
Translation: Converts the parsed SQL query into Relational Algebra, which is the internal mathematical language of the database.  
Optimization: Evaluates different ways to execute the query and chooses the fastest, 
lowest-cost strategy (e.g., deciding whether to scan the whole table or use an index).  

# Execution: 
The DBMS runs the selected plan, reads the data blocks from the disk, and displays your final output. 

Query Cost: Database optimization mainly works to minimize Disk I/O operations (reading blocks from disk), 
which is the absolute most important factor in database speed.  