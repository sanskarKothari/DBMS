# Chapter 7: SQL (Structured Query Language)

# Introduction

SQL (Structured Query Language) is the standard language used to interact with relational databases.

Using SQL we can:

- Create databases
- Create tables
- Insert data
- Update data
- Delete data
- Retrieve data
- Control access
- Manage transactions

---

# SQL Categories

```text
DDL
DML
DQL
TCL
DCL
```

---

# DDL (Data Definition Language)

Used to define database structure.

Commands:

```text
CREATE
ALTER
DROP
TRUNCATE
RENAME
```

---

# CREATE TABLE

Used to create a table.

```sql
CREATE TABLE Student(
    SID INT,
    Name VARCHAR(50),
    Branch VARCHAR(20)
);
```

---

# DESCRIBE TABLE

```sql
DESC Student;
```

Displays table structure.

---

# ALTER TABLE

Used to modify existing table.

---

## Add Column

```sql
ALTER TABLE Student
ADD Email VARCHAR(50);
```

---

## Modify Column

```sql
ALTER TABLE Student
MODIFY Name VARCHAR(100);
```

---

## Drop Column

```sql
ALTER TABLE Student
DROP COLUMN Email;
```

---

# DROP TABLE

Deletes entire table permanently.

```sql
DROP TABLE Student;
```

---

# TRUNCATE TABLE

Deletes all records.

Structure remains.

```sql
TRUNCATE TABLE Student;
```

---

# Difference: DROP vs TRUNCATE

| DROP | TRUNCATE |
|--------|--------|
| Deletes table | Deletes rows |
| Structure removed | Structure remains |
| Cannot recover easily | Faster operation |

---

# DML (Data Manipulation Language)

Used to modify data.

Commands:

```text
INSERT
UPDATE
DELETE
```

---

# INSERT

Insert new rows.

```sql
INSERT INTO Student
VALUES
(1,'Rahul','CSE');
```

---

## Multiple Rows

```sql
INSERT INTO Student
VALUES
(1,'Rahul','CSE'),
(2,'Aman','ME'),
(3,'Priya','EEE');
```

---

# UPDATE

Modify existing data.

```sql
UPDATE Student
SET Branch='ECE'
WHERE SID=2;
```

---

# DELETE

Remove records.

```sql
DELETE FROM Student
WHERE SID=3;
```

---

# Difference: DELETE vs TRUNCATE vs DROP

| DELETE | TRUNCATE | DROP |
|----------|----------|---------|
| Removes rows | Removes all rows | Removes table |
| WHERE allowed | WHERE not allowed | Table removed |
| Slow | Fast | Fastest |

---

# DQL (Data Query Language)

Used to retrieve data.

Command:

```sql
SELECT
```

---

# SELECT

Display all records.

```sql
SELECT * FROM Student;
```

---

# Specific Columns

```sql
SELECT Name,Branch
FROM Student;
```

---

# DISTINCT

Removes duplicates.

```sql
SELECT DISTINCT Branch
FROM Student;
```

---

# WHERE Clause

Used for filtering.

```sql
SELECT *
FROM Student
WHERE Branch='CSE';
```

---

# Operators

## Comparison Operators

```text
=
>
<
>=
<=
!=
```

---

## Logical Operators

```text
AND
OR
NOT
```

---

# Example

```sql
SELECT *
FROM Student
WHERE Branch='CSE'
AND SID>1;
```

---

# BETWEEN

```sql
SELECT *
FROM Student
WHERE SID BETWEEN 1 AND 5;
```

---

# IN

```sql
SELECT *
FROM Student
WHERE Branch IN ('CSE','ME');
```

---

# LIKE

Pattern matching.

---

## Starts With

```sql
SELECT *
FROM Student
WHERE Name LIKE 'R%';
```

---

## Ends With

```sql
SELECT *
FROM Student
WHERE Name LIKE '%l';
```

---

## Contains

```sql
SELECT *
FROM Student
WHERE Name LIKE '%ahu%';
```

---

# ORDER BY

Sorting records.

---

## Ascending

```sql
SELECT *
FROM Student
ORDER BY Name ASC;
```

---

## Descending

```sql
SELECT *
FROM Student
ORDER BY Name DESC;
```

---

# Aggregate Functions

Used on multiple rows.

---

# COUNT

```sql
SELECT COUNT(*)
FROM Student;
```

---

# SUM

```sql
SELECT SUM(Salary)
FROM Employee;
```

---

# AVG

```sql
SELECT AVG(Salary)
FROM Employee;
```

---

# MAX

```sql
SELECT MAX(Salary)
FROM Employee;
```

---

# MIN

```sql
SELECT MIN(Salary)
FROM Employee;
```

---

# GROUP BY

Groups similar rows.

---

## Example

Employee Table

| Dept | Salary |
|--------|--------|
| IT | 50000 |
| IT | 60000 |
| HR | 40000 |

Query:

```sql
SELECT Dept,
AVG(Salary)
FROM Employee
GROUP BY Dept;
```

---

# HAVING

Filters groups.

---

## Example

```sql
SELECT Dept,
AVG(Salary)
FROM Employee
GROUP BY Dept
HAVING AVG(Salary)>50000;
```

---

# Difference Between WHERE and HAVING

| WHERE | HAVING |
|---------|---------|
| Before grouping | After grouping |
| Filters rows | Filters groups |
| Aggregate not allowed | Aggregate allowed |

---

# Constraints

Used to enforce rules.

---

# NOT NULL

```sql
Name VARCHAR(50) NOT NULL
```

Cannot contain NULL.

---

# UNIQUE

```sql
Email VARCHAR(50) UNIQUE
```

No duplicates allowed.

---

# PRIMARY KEY

Uniquely identifies rows.

```sql
SID INT PRIMARY KEY
```

---

# FOREIGN KEY

Maintains relationship.

```sql
DeptID INT,
FOREIGN KEY(DeptID)
REFERENCES Department(DeptID)
```

---

# CHECK

```sql
Age INT CHECK(Age>=18)
```

---

# DEFAULT

```sql
Country VARCHAR(20)
DEFAULT 'India'
```

---

# Joins

Most important SQL topic.

---

# Sample Tables

Student

| SID | Name |
|------|------|
| 1 | Rahul |
| 2 | Aman |

Marks

| SID | Marks |
|------|--------|
| 1 | 90 |
| 2 | 80 |

---

# INNER JOIN

Returns matching rows.

```sql
SELECT *
FROM Student
INNER JOIN Marks
ON Student.SID=Marks.SID;
```

---

# LEFT JOIN

Returns all rows from left table.

```sql
SELECT *
FROM Student
LEFT JOIN Marks
ON Student.SID=Marks.SID;
```

---

# RIGHT JOIN

Returns all rows from right table.

```sql
SELECT *
FROM Student
RIGHT JOIN Marks
ON Student.SID=Marks.SID;
```

---

# FULL OUTER JOIN

Returns all rows.

```sql
SELECT *
FROM Student
FULL OUTER JOIN Marks
ON Student.SID=Marks.SID;
```

---

# SELF JOIN

Join table with itself.

```sql
SELECT A.Name,
B.Name
FROM Employee A
JOIN Employee B
ON A.ManagerID=B.EmpID;
```

---

# Subqueries

Query inside another query.

---

## Example

Find employees earning above average salary.

```sql
SELECT *
FROM Employee
WHERE Salary >
(
SELECT AVG(Salary)
FROM Employee
);
```

---

# EXISTS

```sql
SELECT *
FROM Student S
WHERE EXISTS
(
SELECT *
FROM Marks M
WHERE S.SID=M.SID
);
```

---

# ANY

```sql
SELECT *
FROM Employee
WHERE Salary > ANY
(
SELECT Salary
FROM Managers
);
```

---

# ALL

```sql
SELECT *
FROM Employee
WHERE Salary > ALL
(
SELECT Salary
FROM Managers
);
```

---

# Views

Virtual table.

No actual storage.

---

## Create View

```sql
CREATE VIEW CSEStudents AS
SELECT *
FROM Student
WHERE Branch='CSE';
```

---

# Use View

```sql
SELECT *
FROM CSEStudents;
```

---

# Advantages of Views

- Security
- Simplicity
- Data abstraction

---

# Index Creation

```sql
CREATE INDEX idx_name
ON Student(Name);
```

---

# TCL (Transaction Control Language)

Used for transaction management.

Commands:

```text
COMMIT
ROLLBACK
SAVEPOINT
```

---

# COMMIT

Permanently saves changes.

```sql
COMMIT;
```

---

# ROLLBACK

Undo changes.

```sql
ROLLBACK;
```

---

# SAVEPOINT

Creates checkpoint.

```sql
SAVEPOINT S1;
```

---

# DCL (Data Control Language)

Used for permissions.

Commands:

```text
GRANT
REVOKE
```

---

# GRANT

```sql
GRANT SELECT
ON Student
TO User1;
```

---

# REVOKE

```sql
REVOKE SELECT
ON Student
FROM User1;
```

---

# Stored Procedure

Precompiled SQL block.

---

## Example

```sql
CREATE PROCEDURE GetStudents()
BEGIN
SELECT *
FROM Student;
END;
```

---

# Trigger

Automatically executes when event occurs.

---

## Example

```sql
CREATE TRIGGER LogDelete
AFTER DELETE
ON Student
FOR EACH ROW
BEGIN
INSERT INTO Logs
VALUES('Record Deleted');
END;
```

---

# SQL Execution Order

Very important.

```sql
SELECT
FROM
WHERE
GROUP BY
HAVING
ORDER BY
```

Actual execution:

```text
FROM

WHERE

GROUP BY

HAVING

SELECT

ORDER BY
```

---

# Quick Revision

```text
CREATE
=
Create Table

ALTER
=
Modify Table

DROP
=
Delete Table

TRUNCATE
=
Delete All Rows

INSERT
=
Add Data

UPDATE
=
Modify Data

DELETE
=
Remove Data

SELECT
=
Retrieve Data

WHERE
=
Filter Rows

GROUP BY
=
Create Groups

HAVING
=
Filter Groups

INNER JOIN
=
Matching Rows

LEFT JOIN
=
All Left Rows

RIGHT JOIN
=
All Right Rows

FULL JOIN
=
All Rows

VIEW
=
Virtual Table

TRIGGER
=
Automatic Action

PROCEDURE
=
Stored SQL Block

COMMIT
=
Save Changes

ROLLBACK
=
Undo Changes

GRANT
=
Give Permission

REVOKE
=
Remove Permission
```