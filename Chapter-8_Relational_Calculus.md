# Chapter 8: Relational Calculus

# Introduction

Relational Calculus is a Non-Procedural Query Language.

Unlike Relational Algebra:

```text
Relational Algebra
→ Specifies WHAT and HOW

Relational Calculus
→ Specifies only WHAT
```

The DBMS decides how to execute the query.

---

# Relational Algebra vs Relational Calculus

| Relational Algebra | Relational Calculus |
|--------------------|--------------------|
| Procedural | Non-Procedural |
| Specifies how to retrieve data | Specifies what data is required |
| Uses operators | Uses predicates and logic |
| Basis of query execution | Basis of SQL query formulation |

---

# Types of Relational Calculus

There are two types:

```text
1. Tuple Relational Calculus (TRC)

2. Domain Relational Calculus (DRC)
```

---

# Tuple Relational Calculus (TRC)

Variables represent:

```text
Entire Tuples (Rows)
```

---

# General Form

```text
{ t | P(t) }
```

where:

```text
t = tuple variable

P(t) = predicate condition
```

---

# Meaning

```text
Return all tuples t
for which P(t) is true
```

---

# Example Relation

Student

| SID | Name | Branch |
|------|------|--------|
| 1 | Rahul | CSE |
| 2 | Aman | ME |
| 3 | Priya | CSE |

---

# Example 1

Find all students.

```text
{ t | Student(t) }
```

Meaning:

```text
Return every tuple
from Student relation
```

---

# Example 2

Find CSE students.

```text
{ t | Student(t)
AND t.Branch='CSE' }
```

Result:

| SID | Name | Branch |
|------|------|--------|
| 1 | Rahul | CSE |
| 3 | Priya | CSE |

---

# Example 3

Find students with SID = 1.

```text
{ t | Student(t)
AND t.SID=1 }
```

Result:

| SID | Name | Branch |
|------|------|--------|
| 1 | Rahul | CSE |

---

# Domain Relational Calculus (DRC)

Variables represent:

```text
Attribute Values
```

instead of tuples.

---

# General Form

```text
{ <x1,x2,...xn> | P(x1,x2,...xn) }
```

where:

```text
x1,x2,...xn
=
Domain Variables
```

---

# Example Relation

Student

| SID | Name | Branch |
|------|------|--------|
| 1 | Rahul | CSE |
| 2 | Aman | ME |
| 3 | Priya | CSE |

---

# Example 1

Find all student records.

```text
{
<SID,Name,Branch>
|
Student(SID,Name,Branch)
}
```

---

# Example 2

Find all CSE students.

```text
{
<SID,Name,Branch>
|
Student(SID,Name,Branch)
AND Branch='CSE'
}
```

Result:

```text
(1,Rahul,CSE)

(3,Priya,CSE)
```

---

# Difference Between TRC and DRC

| TRC | DRC |
|------|------|
| Variables represent tuples | Variables represent attribute values |
| Row-oriented | Column-oriented |
| Uses tuple variables | Uses domain variables |
| More intuitive | More mathematical |

---

# Free Variable

A variable whose value appears in the result.

---

# Example

```text
{
<t>
|
Student(t)
}
```

Here:

```text
t
```

is a free variable.

---

# Bound Variable

A variable quantified by:

```text
∃ (Exists)

∀ (For All)
```

---

# Example

```text
∃x Student(x)
```

Here:

```text
x
```

is bound.

---

# Quantifiers

Relational Calculus uses two quantifiers.

---

# Existential Quantifier (∃)

Means:

```text
"There Exists"
```

---

# Example

Find students enrolled in DBMS.

Enrollment

| SID | Course |
|------|--------|
| 1 | DBMS |
| 2 | OS |

Query:

```text
{
t
|
Student(t)
AND
∃e
(
Enrollment(e)
AND
e.SID=t.SID
AND
e.Course='DBMS'
)
}
```

Meaning:

```text
There exists an enrollment
record for DBMS
```

---

# Universal Quantifier (∀)

Means:

```text
"For All"
```

---

# Example

Find students who completed all courses.

```text
∀ Course
```

condition is used.

This corresponds to:

```text
Division Operator
```

in Relational Algebra.

---

# Safe Expressions

Very important for GATE.

A query is safe if:

```text
Result is finite
```

---

# Example of Safe Query

```text
{
t
|
Student(t)
}
```

Returns finite tuples.

---

# Unsafe Expression

```text
{
t
|
NOT Student(t)
}
```

May generate infinite results.

Unsafe query.

---

# Relationship Between SQL and Relational Calculus

SQL is based mainly on:

```text
Relational Calculus
```

because SQL is non-procedural.

---

# Example

SQL:

```sql
SELECT *
FROM Student
WHERE Branch='CSE';
```

TRC Equivalent:

```text
{
t
|
Student(t)
AND
t.Branch='CSE'
}
```

---

# SQL vs Relational Algebra vs Relational Calculus

| SQL | Relational Algebra | Relational Calculus |
|------|------|------|
| Practical language | Procedural theory | Non-procedural theory |
| Used in DBMS | Used internally | Mathematical foundation |
| What data needed | What + How | Only What |

---

# Important GATE Concepts

## Procedural Language

```text
Relational Algebra
```

---

## Non-Procedural Language

```text
Relational Calculus
SQL
```

---

## Tuple Variables

Used in:

```text
TRC
```

---

## Domain Variables

Used in:

```text
DRC
```

---

## Existential Quantifier

```text
∃
```

Means:

```text
There Exists
```

---

## Universal Quantifier

```text
∀
```

Means:

```text
For All
```

---

# Quick Revision

```text
Relational Calculus
=
Non-Procedural Query Language

TRC
=
Tuple Relational Calculus

DRC
=
Domain Relational Calculus

TRC
=
Variables represent tuples

DRC
=
Variables represent attribute values

∃
=
There Exists

∀
=
For All

Free Variable
=
Appears in output

Bound Variable
=
Controlled by quantifier

Safe Query
=
Finite Result

Unsafe Query
=
Infinite Result

SQL
=
Based mainly on Relational Calculus

Relational Algebra
=
Procedural

Relational Calculus
=
Non-Procedural
```