# Reading 8: SQL
## SQL Bolt (Lessons 1-4, 13-18)
- Structured Query Language
- Query, manipulate, and transform data from a relational database
- Data stored in 2-D tables

Lesson 1: SELECT queries 101
- SELECT column, another_column FROM myTable
- Can only SELECT column names
- SELECT * to select all

Lesson 2: Queries with constraints
- SELECT column FROM myTable WHERE condition
- =, !=, <,<=, >, >=
- BETWEEN ... AND ...
- NOT BETWEEN ... AND ...
- IN 
  - number exists in a list
- NOT IN
  - number does not exist in a list

Lesson 3: Queries with constraints part 2
- String operations
- = - string exact match
- !=, <, > all valid (case sensitive)
- LIKE - case insensitive exact match
- NOT LIKE - case insensitive no match
- % - denotes 0 or more characters
- - - denotes only one character (no more or less)
- IN (...) string exists in a list
- NOT IN (...)

Lesson 4: Filtering and Sorting Query Results
- SELECT DISTINCT - discards rows that have a duplicate column value
- ORDER BY - each row is sorted alpha-numerically based on specified column's value
- LIMIT and OFFSET - limits max number of rows to return, offsets number of rows to count from

Lesson 13: Inserting Rows
- INSERT INTO myTable (col1, col2, col3 etc.) VALUES (val1, val2, val3 etc.)

