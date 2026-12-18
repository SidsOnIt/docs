```sql
-- *** SELECT STATEMENTS ***

-- Basic SELECT: Retrieve specific or all columns from a table
SELECT column1, column2 FROM table_name;
SELECT * FROM table_name;

-- WHERE: Filter rows based on a condition
SELECT column1 FROM table_name WHERE column2 = value;

-- AND/OR: Combine multiple conditions
SELECT * FROM table_name WHERE column1 = value1 AND column2 = value2;

-- IN: Match against multiple values
SELECT * FROM table_name WHERE column_name IN ('value1', 'value2');

-- LIKE: Match patterns (% for wildcard)
SELECT * FROM table_name WHERE column_name LIKE 'prefix%';

-- ORDER BY: Sort results ascending (ASC) or descending (DESC)
SELECT * FROM table_name ORDER BY column_name ASC;

-- LIMIT/OFFSET: Control the number of rows returned
SELECT * FROM table_name LIMIT 10 OFFSET 5;

-- GROUP BY/HAVING: Aggregate results and filter groups
SELECT column1, COUNT(*) FROM table_name GROUP BY column1 HAVING COUNT(*) > 5;

-- SUBQUERY: Use results from another query
SELECT column1 FROM table_name WHERE column2 = (SELECT MAX(column2) FROM table_name);

-- JOIN: Combine rows from two or more tables
SELECT t1.column1, t2.column2
FROM table1 AS t1
JOIN table2 AS t2 ON t1.common_column = t2.common_column;

-- UNION: Combine results from multiple SELECT statements
SELECT column1 FROM table1 UNION SELECT column1 FROM table2;

-- *** INSERT STATEMENTS ***

-- Insert a single row
INSERT INTO table_name (column1, column2) VALUES (value1, value2);

-- Insert multiple rows
INSERT INTO table_name (column1, column2) VALUES
(value1a, value2a),
(value1b, value2b);

-- Insert from another table or query
INSERT INTO table_name (column1, column2) 
SELECT column3, column4 FROM another_table WHERE condition;

-- *** UPDATE STATEMENTS ***

-- Update specific rows based on a condition
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;

-- Conditional updates using CASE
UPDATE table_name SET column1 = CASE
    WHEN condition1 THEN value1
    WHEN condition2 THEN value2
    ELSE value3
END WHERE condition;

-- *** DELETE STATEMENTS ***

-- Delete specific rows
DELETE FROM table_name WHERE condition;

-- Delete all rows (keep table structure)
DELETE FROM table_name;

-- Delete with a subquery condition
DELETE FROM table_name WHERE column1 IN (
    SELECT column1 FROM another_table WHERE condition
);

-- *** DROP STATEMENTS ***

-- Drop a table completely
DROP TABLE table_name;

-- Drop a column (SQLite workaround: create a new table)
-- SQLite does not natively support dropping columns.
CREATE TABLE new_table AS SELECT column1, column2 FROM table_name;
DROP TABLE table_name;
ALTER TABLE new_table RENAME TO table_name;

-- Drop an index, trigger, or view
DROP INDEX index_name;
DROP TRIGGER trigger_name;
DROP VIEW view_name;

-- *** CREATE TABLE AND SCHEMA MODIFICATIONS ***

-- Create a new table
CREATE TABLE table_name (
    id INTEGER PRIMARY KEY,
    column1 TEXT NOT NULL,
    column2 INTEGER DEFAULT 0
);

-- Add a new column
ALTER TABLE table_name ADD COLUMN new_column TEXT;

-- Rename a table
ALTER TABLE table_name RENAME TO new_table_name;

-- Rename a column (SQLite 3.25+)
ALTER TABLE table_name RENAME COLUMN old_column_name TO new_column_name;

-- *** TRANSACTIONS ***

-- Wrap multiple queries in a transaction
BEGIN TRANSACTION;

-- Example: Batch insert
INSERT INTO table_name (column1, column2) VALUES ('value1', 1);
INSERT INTO table_name (column1, column2) VALUES ('value2', 2);

-- Commit changes or roll back in case of failure
COMMIT;
ROLLBACK;

-- *** PRAGMAS AND META-QUERIES ***

-- List all tables
SELECT name FROM sqlite_master WHERE type = 'table';

-- List all columns in a table
PRAGMA table_info(table_name);

-- Save column names to a list (Python example)
cursor.execute("PRAGMA table_info(your_table_name)")
column_names = [column[1] for column in cursor.fetchall()]

-- Enable foreign key constraints
PRAGMA foreign_keys = ON;

-- Check database integrity
PRAGMA integrity_check;

-- *** AGGREGATE FUNCTIONS ***

-- COUNT: Total number of rows
SELECT COUNT(*) FROM table_name;

-- SUM: Total of a numeric column
SELECT SUM(column_name) FROM table_name;

-- AVG: Average value of a numeric column
SELECT AVG(column_name) FROM table_name;

-- MIN/MAX: Smallest or largest value in a column
SELECT MIN(column_name) FROM table_name;
SELECT MAX(column_name) FROM table_name;

-- *** INDEXES ***

-- Create an index to optimize queries
CREATE INDEX index_name ON table_name (column1, column2);

-- Drop an index
DROP INDEX index_name;

-- Create a UNIQUE index to enforce unique values
CREATE UNIQUE INDEX unique_index_name ON table_name (column_name);

-- *** STRING FUNCTIONS ***

-- CONCAT, LENGTH, LOWER/UPPER, TRIM, etc.
SELECT LENGTH(column_name), LOWER(column_name), UPPER(column_name) 
FROM table_name;

SELECT TRIM(column_name) FROM table_name;

SELECT column1 || ' ' || column2 AS full_name FROM table_name;

-- SUBSTR: Extract a substring
SELECT SUBSTR(column_name, start, length) FROM table_name;

-- Replace a substring
SELECT REPLACE(column_name, 'old_text', 'new_text') FROM table_name;

-- *** DATE AND TIME FUNCTIONS ***

-- Get the current date and time
SELECT DATE('now'), TIME('now'), DATETIME('now');
SELECT DATETIME('now', 'localtime');

-- Add or subtract days
SELECT DATE('now', '+7 days');
SELECT DATE('now', '-30 days');

-- Format a date
SELECT STRFTIME('%Y-%m-%d', 'now');

```