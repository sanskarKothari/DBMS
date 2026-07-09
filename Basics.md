# Chapter 1: DBMS Basics

# 1. Data vs Information

## Data
Raw facts and figures that do not have meaning by themselves.

### Examples
- 25
- Rahul
- 50000

These values alone don't tell us anything.

---

## Information

Processed and organized data that has meaning.

### Example

Rahul earns ₹50,000 per month.

Now the data has context and meaning.

---

## Difference Between Data and Information

| Data | Information |
|--------|--------|
| Raw facts | Processed facts |
| No context | Meaningful |
| Input | Output |

---

# 2. What is a Database?

A database is an organized collection of related data.

### Example

| Roll No | Name | Branch |
|----------|--------|--------|
| 101 | Rahul | CSE |
| 102 | Aman | ME |

---

## Real-Life Examples

- ATM records
- Railway reservation system
- Hospital records
- Facebook user data
- Banking systems

---

# 3. What is DBMS?

DBMS stands for:

**Database Management System**

A DBMS is software that allows users to:

- Store data
- Retrieve data
- Update data
- Delete data
- Manage security
- Control concurrent access

---

## Examples of DBMS

- MySQL
- PostgreSQL
- Oracle Database
- SQL Server
- SQLite

---

# 4. Need for DBMS

Before DBMS, data was stored in files.

Example:

```text
student.txt
employee.txt
salary.txt
```

This created many problems.

---

## Data Redundancy

Same information stored multiple times.

Example:

```text
Student File:
Rahul

Library File:
Rahul
```

Duplicate storage wastes memory.

---

## Data Inconsistency

One file updated while another is not.

Example:

```text
Student File:
Rahul Sharma

Library File:
Rahul
```

Different versions of same data.

---

## Difficult Data Access

Finding specific information becomes difficult.

Example:

Find all students from Rajasthan.

Need to search multiple files manually.

---

## Security Problems

Anyone can access files.

No proper authorization mechanism.

---

## No Concurrency Control

Two users modifying the same file can create conflicts.

---

# 5. Advantages of DBMS

## Reduced Redundancy

Data stored once.

---

## Better Consistency

Single source of truth.

---

## Improved Security

Role-based access control.

---

## Data Integrity

Rules ensure valid data.

Example:

```sql
CHECK (Age >= 18)
```

---

## Backup and Recovery

Data can be recovered after crashes.

---

## Concurrent Access

Multiple users can access database simultaneously.

---

# 6. Characteristics of DBMS

## Self Describing Nature

DBMS stores metadata.

Metadata = Data about Data

Examples:

- Table names
- Column names
- Data types

---

## Data Abstraction

Hide unnecessary details from users.

---

## Data Independence

Storage changes should not affect applications.

---

## Multiple Views

Different users see different information.

### Example

Teacher:

```text
Marks
Attendance
```

Student:

```text
Marks
```

---

# 7. Database Users

## Naive Users

Use predefined applications.

Examples:

- ATM users
- Railway reservation users

---

## Application Programmers

Write programs that interact with databases.

---

## Sophisticated Users

Use SQL directly.

Examples:

- Data Analysts
- Data Scientists

---

## Database Administrator (DBA)

Manages the entire database.

---

# 8. DBA (Database Administrator)

## Responsibilities

### Database Design

Design tables and relationships.

---

### Security Management

Control access permissions.

Example:

```sql
GRANT SELECT ON Student TO User1;
```

---

### Backup

Create backups regularly.

---

### Recovery

Restore database after failures.

---

### Performance Tuning

Optimize queries and indexes.

---

# 9. Three Schema Architecture

Introduced to achieve Data Independence.

---

## External Level

User View.

Example:

Student sees:

```text
Name
Marks
```

---

## Conceptual Level

Logical structure of entire database.

Example:

```text
Student
Course
Faculty
Department
```

---

## Internal Level

Physical storage level.

Examples:

- Disk blocks
- B-Tree indexes
- Hash indexes

---

## Architecture Diagram

```text
Users
  |
External Level
  |
Conceptual Level
  |
Internal Level
  |
Database
```

---

# 10. Data Independence

## Physical Data Independence

Changes in storage should not affect applications.

Example:

```text
Heap File
    ↓
B-Tree Index
```

Application remains unchanged.

---

## Logical Data Independence

Changes in logical schema should not affect users.

Example:

Before:

```text
Student(ID, Name)
```

After:

```text
Student(ID, Name, Email)
```

Old applications still work.

---

## Interview Question

Which is easier?

**Physical Data Independence**

because storage changes are hidden from users.

---

# 11. Schema vs Instance

## Schema

Structure of database.

Example:

```sql
Student(
    ID,
    Name,
    Branch
)
```

Changes rarely.

---

## Instance

Actual data present at a particular moment.

Example:

```text
101 Rahul CSE
102 Aman ME
```

Changes frequently.

---

## Difference

| Schema | Instance |
|----------|-----------|
| Blueprint | Actual Data |
| Rarely changes | Changes frequently |
| Structure | Content |

---

# 12. DBMS Languages

## DDL (Data Definition Language)

Used to define database structure.

Commands:

```sql
CREATE
ALTER
DROP
TRUNCATE
```

---

## DML (Data Manipulation Language)

Used to manipulate data.

Commands:

```sql
INSERT
UPDATE
DELETE
```

---

## DQL (Data Query Language)

Used to retrieve data.

Command:

```sql
SELECT
```

---

## TCL (Transaction Control Language)

Used for transaction management.

Commands:

```sql
COMMIT
ROLLBACK
SAVEPOINT
```

---

## DCL (Data Control Language)

Used for access control.

Commands:

```sql
GRANT
REVOKE
```

---

# 13. OLTP vs OLAP

## OLTP

Online Transaction Processing

### Examples

- ATM transactions
- Railway reservations
- E-commerce orders

### Characteristics

- Large number of transactions
- Small amount of data per transaction
- Fast response time

---

## OLAP

Online Analytical Processing

### Examples

- Business Intelligence
- Sales Analysis
- Data Warehousing

### Characteristics

- Complex queries
- Large datasets
- Historical analysis

---

## Difference

| OLTP | OLAP |
|--------|--------|
| Transaction Processing | Data Analysis |
| Current Data | Historical Data |
| Frequent Updates | Read Intensive |
| Fast Transactions | Complex Queries |

---

# 14. Types of Databases

## Hierarchical Database

Tree structure.

```text
Company
|
+-- HR
|
+-- IT
```

---

## Network Database

Many-to-many relationships.

---

## Relational Database

Data stored in tables.

Examples:

- MySQL
- PostgreSQL
- Oracle

---

## NoSQL Database

Stores unstructured data.

Examples:

- MongoDB
- Cassandra
- Redis

---

# Frequently Asked Interview Questions

### Q1. What is DBMS?

Software used to store, manage, retrieve and manipulate data.

---

### Q2. Difference between Database and DBMS?

Database = Collection of Data

DBMS = Software that manages data

---

### Q3. What are advantages of DBMS?

- Reduced Redundancy
- Better Security
- Data Integrity
- Backup and Recovery
- Concurrency Control

---

### Q4. Difference between Schema and Instance?

Schema = Structure

Instance = Actual Data

---

### Q5. What is Data Independence?

Ability to change schema/storage without affecting applications.

---

### Q6. Difference between OLTP and OLAP?

OLTP → Transactions

OLAP → Analysis

---

# Quick Revision

```text
Data → Raw facts

Information → Processed data

Database → Collection of related data

DBMS → Software managing database

Schema → Structure

Instance → Actual data

DDL → CREATE ALTER DROP

DML → INSERT UPDATE DELETE

DQL → SELECT

TCL → COMMIT ROLLBACK

DCL → GRANT REVOKE

OLTP → Transaction Processing

OLAP → Data Analysis

DBA → Security + Backup + Recovery

Physical Independence → Storage changes

Logical Independence → Schema changes
```