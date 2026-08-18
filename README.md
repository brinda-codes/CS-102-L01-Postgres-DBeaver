
# CS-102 Lesson Notes — Introduction to PostgreSQL & DBeaver

## Overview
This lesson covers installing PostgreSQL and DBeaver, connecting the two, and using SQL to create tables, insert data, and run queries. It also introduces DBeaver's GUI features for working with databases visually.

## 1. What is PostgreSQL?
PostgreSQL is a popular, open-source, relational database allowing long-term, structured storage of data that can be queried efficiently, with support for operations like sums, averages, min/max, and more.

## 2. Installing PostgreSQL (macOS)

brew install postgresql@18
postgres --version

Issue: postgres --version showed an old linked version (14.17) instead of 18, since Homebrew only links one versioned formula at a time.

Fix:

brew services stop postgresql@14
brew services start postgresql@18
brew unlink postgresql@14
brew link postgresql@18

## 3. Connecting to Postgres

psql -U postgres failed with "role postgres does not exist" — Homebrew creates a role matching the OS username instead.

Fix:

psql postgres

Optionally create a postgres role: CREATE ROLE postgres SUPERUSER LOGIN;

## 4. Creating a table

CREATE TABLE first_table (
    numeric_column numeric,
    text_column text,
    boolean_column bool
);

## 5. Inserting rows

INSERT INTO first_table (numeric_column, text_column, boolean_column)
VALUES (1, 'first row', true), (2, 'second row', false);

## 6. Querying and aggregating

SELECT SUM(numeric_column) AS total_sum FROM first_table;
SELECT COUNT(*) FILTER (WHERE boolean_column = true) AS true_count FROM first_table;

## 7. DBeaver features

- ER Diagrams — visual schema/table relationship diagrams
- Data Export/Import — CSV, Excel, JSON, XML
- Visual Data Editor — spreadsheet-style row editing

## 8. Why PostgreSQL is still widely used

1. Free and open-source
2. Highly extensible (PostGIS, pgvector, JSON support)
3. Reliable and actively maintained (ACID compliance, yearly releases)

See L01-ASSIGNMENT.md for assignment answers and proof of work.
