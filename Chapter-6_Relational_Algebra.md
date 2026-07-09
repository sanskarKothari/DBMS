# Chapter 6: Relational Algebra

# Introduction

Relational Algebra is a procedural query language.

It forms the theoretical foundation of SQL.

It tells:

```text
What to do
AND
How to do it
```

---

# Basic Operations

Relational Algebra consists of:

```text
Selection (σ)

Projection (π)

Union (∪)

Set Difference (-)

Intersection (∩)

Cartesian Product (×)

Rename (ρ)
```

These are called Primitive Operations.

---

# Sample Tables

## Student

| SID | Name | Branch |
|------|--------|--------|
| 1 | Rahul | CSE |
| 2 | Aman | ME |
| 3 | Priya | EEE |

---

## Marks

| SID | Subject | Marks |
|------|---------|--------|
| 1 | DBMS | 90 |
| 2 | OS | 80 |
| 3 | DBMS | 95 |

---

# Selection (σ)

Used to select rows.

Equivalent to:

```sql
WHERE
```

clause in SQL.

---

## Syntax

```text
σ(condition)(Relation)
```

---

## Example

Find students from CSE.

```text
σ(Branch='CSE')(Student)
```

Result:

| SID | Name | Branch |
|------|--------|--------|
| 1 | Rahul | CSE |

---

# Multiple Conditions

```text
σ(Branch='CSE' AND SID=1)(Student)
```

---

# Projection (π)

Used to select columns.

Equivalent to:

```sql
SELECT column
```

---

## Syntax

```text
π(attributes)(Relation)
```

---

## Example

Display only Name.

```text
π(Name)(Student)
```

Result:

| Name |
|--------|
| Rahul |
| Aman |
| Priya |

---

# Multiple Attributes

```text
π(Name,Branch)(Student)
```

---

# Difference Between Selection and Projection

| Selection | Projection |
|------------|------------|
| Select Rows | Select Columns |
| Uses σ | Uses π |
| Reduces tuples | Reduces attributes |

---

# Union (∪)

Combines tuples from two relations.

---

# Conditions

Relations must have:

```text
Same number of columns

Compatible data types
```

---

## Example

R

| ID |
|-----|
| 1 |
| 2 |

S

| ID |
|-----|
| 2 |
| 3 |

Operation:

```text
R ∪ S
```

Result:

| ID |
|-----|
| 1 |
| 2 |
| 3 |

Duplicates removed.

---

# Set Difference (-)

Returns tuples present in first relation but not in second.

---

## Example

R

| ID |
|-----|
| 1 |
| 2 |
| 3 |

S

| ID |
|-----|
| 2 |
| 3 |

Operation:

```text
R - S
```

Result:

| ID |
|-----|
| 1 |

---

# Intersection (∩)

Returns common tuples.

---

## Example

R

| ID |
|-----|
| 1 |
| 2 |
| 3 |

S

| ID |
|-----|
| 2 |
| 3 |
| 4 |

Operation:

```text
R ∩ S
```

Result:

| ID |
|-----|
| 2 |
| 3 |

---

# Cartesian Product (×)

Combines every row of first relation with every row of second relation.

---

## Example

Student

| SID | Name |
|------|------|
| 1 | Rahul |
| 2 | Aman |

Department

| DID |
|------|
| D1 |
| D2 |

Operation:

```text
Student × Department
```

Result:

| SID | Name | DID |
|------|------|------|
| 1 | Rahul | D1 |
| 1 | Rahul | D2 |
| 2 | Aman | D1 |
| 2 | Aman | D2 |

---

# Formula

If:

```text
R has m rows

S has n rows
```

Then:

```text
R × S

contains

m × n rows
```

---

# Rename (ρ)

Used to rename relation or attributes.

---

## Syntax

```text
ρ(NewName)(Relation)
```

---

## Example

```text
ρ(StudentInfo)(Student)
```

---

# Join Operation

Most important topic.

Join combines related tuples from two relations.

---

# Theta Join (θ Join)

Join based on condition.

---

## Syntax

```text
R ⋈ condition S
```

---

## Example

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

Operation:

```text
Student ⋈ Student.SID=Marks.SID Marks
```

Result:

| SID | Name | Marks |
|------|------|--------|
| 1 | Rahul | 90 |
| 2 | Aman | 80 |

---

# Equi Join

Join condition uses:

```text
=
```

operator.

---

## Example

```text
Student.SID = Marks.SID
```

---

# Natural Join

Automatically joins common attributes.

Duplicate columns removed.

---

## Example

Student

| SID | Name |
|------|------|
| 1 | Rahul |

Marks

| SID | Marks |
|------|--------|
| 1 | 90 |

Operation:

```text
Student ⋈ Marks
```

Result:

| SID | Name | Marks |
|------|------|--------|
| 1 | Rahul | 90 |

Only one SID column appears.

---

# Outer Joins

Used when unmatched tuples are also required.

---

# Left Outer Join

All tuples from left relation.

---

## Example

Student

| SID | Name |
|------|------|
| 1 | Rahul |
| 2 | Aman |

Marks

| SID | Marks |
|------|--------|
| 1 | 90 |

Result:

| SID | Name | Marks |
|------|------|--------|
| 1 | Rahul | 90 |
| 2 | Aman | NULL |

---

# Right Outer Join

All tuples from right relation.

---

# Full Outer Join

All tuples from both relations.

---

# Semi Join

Returns only matching tuples from one relation.

---

# Division Operator (÷)

Very important for GATE.

Used for:

```text
"FOR ALL" type queries
```

---

## Example

Student-Course

| Student | Course |
|----------|---------|
| Rahul | DBMS |
| Rahul | OS |
| Aman | DBMS |
| Aman | OS |
| Aman | CN |

Required:

```text
Students who completed
all courses:
DBMS and OS
```

Operation:

```text
StudentCourse ÷ RequiredCourses
```

Result:

| Student |
|----------|
| Rahul |
| Aman |

---

# Relational Algebra Query Examples

---

## Example 1

Find all CSE students.

```text
σ(Branch='CSE')(Student)
```

---

## Example 2

Display only student names.

```text
π(Name)(Student)
```

---

## Example 3

Find students scoring above 90.

```text
σ(Marks>90)(Marks)
```

---

## Example 4

Display Name and Marks.

```text
π(Name,Marks)
(
Student ⋈ Student.SID=Marks.SID Marks
)
```

---

## Example 5

Find students enrolled in DBMS.

```text
σ(Subject='DBMS')(Marks)
```

---

# Operator Precedence

Highest:

```text
σ
π
```

Then:

```text
⋈
×
```

Then:

```text
∪
∩
-
```

---

# Important Symbols

| Symbol | Meaning |
|----------|----------|
| σ | Selection |
| π | Projection |
| ∪ | Union |
| ∩ | Intersection |
| - | Difference |
| × | Cartesian Product |
| ⋈ | Join |
| ÷ | Division |
| ρ | Rename |

---

# Quick Revision

```text
σ
=
Selection
(Row Filter)

π
=
Projection
(Column Selection)

∪
=
Union

∩
=
Intersection

-
=
Difference

×
=
Cartesian Product

⋈
=
Join

ρ
=
Rename

÷
=
Division

Natural Join
=
Automatic Join on Common Attributes

Left Join
=
All Left Tuples

Right Join
=
All Right Tuples

Full Join
=
All Tuples

Division
=
FOR ALL Queries
```