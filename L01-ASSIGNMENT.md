# L01 Assignment — PostgreSQL & DBeaver

All proof-of-work screenshots for the tasks below are included in [postgres-01.pdf](screenshots/postgres-01.pdf).

## Task 1: Create a table

CREATE TABLE first_table (
    numeric_column numeric,
    text_column text,
    boolean_column bool
);

## Task 2: Insert at least 10 rows

INSERT INTO first_table (numeric_column, text_column, boolean_column)
VALUES
    (1, 'first row', true),
    (2, 'second row', false),
    (3, 'third row', true),
    (4, 'fourth row', false),
    (5, 'fifth row', true),
    (6, 'sixth row', false),
    (7, 'seventh row', true),
    (8, 'eighth row', false),
    (9, 'ninth row', true),
    (10, 'tenth row', false),
    (11, 'eleventh row', true),
    (12, 'twelfth row', false),
    (13, 'thirteenth row', true);

## Task 3: Sum of all numbers in numeric_column

SELECT SUM(numeric_column) AS total_sum FROM first_table;

Result: [fill in]

## Task 4: Count of true/false values in boolean_column

SELECT COUNT(*) AS true_count FROM first_table WHERE boolean_column = true;
SELECT COUNT(*) AS false_count FROM first_table WHERE boolean_column = false;

Results: true_count = ___, false_count = ___

## Task 5: Sum of numeric_column where boolean_column is true

SELECT SUM(numeric_column) AS total_sum_where_true FROM first_table WHERE boolean_column = true;

Result: [fill in]

## Task 6: Why has PostgreSQL remained the most-used database despite being 30 years old?

1. It's free and open-source.
2. It's highly extensible.
3. It's reliable and actively maintained.

## Task 7: DBeaver features not covered in lecture

### 1. ER Diagrams
Auto-generates a visual diagram of a schema's tables and relationships.

### 2. Data Export / Import
Export query results/tables to CSV, Excel, JSON, XML, or import external files into a table.

### 3. Visual Data Editor
Edit table data directly in a spreadsheet-style grid instead of writing SQL.

## Troubleshooting notes

- Version conflict: fixed with brew unlink/brew link.
- Missing postgres role: connected via psql postgres instead.
- DBeaver stale cache: fixed by refreshing the schema (F5).
