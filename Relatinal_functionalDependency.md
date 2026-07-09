# Chapter 3: Functional Dependency and Keys

# Introduction

Functional Dependency (FD) is the foundation of:

- Normalization
- Candidate Keys
- BCNF
- Database Design

Without understanding Functional Dependency, normalization becomes impossible.

---

# Functional Dependency (FD)

A Functional Dependency is a constraint between two sets of attributes.

If attribute A uniquely determines attribute B, then:

```text
A → B
```

Read as:

```text
A determines B
```

or

```text
B is functionally dependent on A
```

---

# Example 1

Student Table

| RollNo | Name | Branch |
|---------|--------|---------|
| 101 | Rahul | CSE |
| 102 | Aman | ME |
| 103 | Priya | EE |

Observe:

```text
RollNo → Name
RollNo → Branch
```

Why?

Because for every RollNo there is exactly one Name and one Branch.

---

# Example 2

Employee Table

| EmpID | Name | Salary |
|--------|--------|--------|
| E1 | Rahul | 50000 |
| E2 | Aman | 60000 |

FDs:

```text
EmpID → Name
EmpID → Salary
```

---

# Example of Invalid FD

Table:

| Name | Branch |
|---------|---------|
| Rahul | CSE |
| Rahul | EE |

Can we say:

```text
Name → Branch
```

No.

Because same Name has multiple Branch values.

Therefore:

```text
Name ↛ Branch
```

---

# Types of Functional Dependency

# 1. Trivial Functional Dependency

A dependency is trivial if:

```text
B ⊆ A
```

Example:

```text
AB → A
AB → B
ABC → AC
```

---

# Example

Given:

```text
A = {RollNo, Name}
```

Then:

```text
(RollNo, Name) → Name
```

is trivial.

Because Name is already present.

---

# 2. Non-Trivial Functional Dependency

A dependency is non-trivial if:

```text
B ⊄ A
```

Example:

```text
RollNo → Name
EmpID → Salary
```

---

# Example

```text
StudentID → Branch
```

Branch is not part of StudentID.

Hence non-trivial FD.

---

# 3. Completely Non-Trivial FD

When:

```text
A ∩ B = ∅
```

Example:

```text
RollNo → Name
```

No common attribute.

---

# Full Functional Dependency

An attribute depends on the entire key.

---

## Example

Table:

| StudentID | CourseID | Marks |
|------------|------------|--------|
| 1 | DBMS | 90 |
| 1 | OS | 85 |

Key:

```text
(StudentID, CourseID)
```

Dependency:

```text
(StudentID, CourseID) → Marks
```

Marks depends on both attributes.

This is Full Functional Dependency.

---

# Partial Dependency

Attribute depends on only part of composite key.

---

## Example

Table:

| StudentID | CourseID | StudentName |
|------------|------------|-------------|
| 1 | DBMS | Rahul |

Key:

```text
(StudentID, CourseID)
```

FD:

```text
StudentID → StudentName
```

StudentName depends only on StudentID.

This is Partial Dependency.

---

# Transitive Dependency

Occurs when:

```text
A → B
B → C

Then

A → C
```

---

## Example

Student Table

| StudentID | DeptID | DeptName |
|------------|----------|----------|
| 1 | D1 | CSE |

Dependencies:

```text
StudentID → DeptID
DeptID → DeptName
```

Therefore:

```text
StudentID → DeptName
```

This is a Transitive Dependency.

---

# Armstrong's Axioms

Used to derive Functional Dependencies.

Very important for GATE.

---

# 1. Reflexivity Rule

If:

```text
B ⊆ A
```

Then:

```text
A → B
```

---

## Example

```text
AB → A
AB → B
ABC → AC
```

Always true.

---

# 2. Augmentation Rule

If:

```text
A → B
```

Then:

```text
AC → BC
```

---

## Example

Given:

```text
RollNo → Name
```

Add Course to both sides:

```text
(RollNo, Course)
→
(Name, Course)
```

---

# 3. Transitivity Rule

If:

```text
A → B
B → C
```

Then:

```text
A → C
```

---

## Example

```text
StudentID → DeptID
DeptID → HOD
```

Then:

```text
StudentID → HOD
```

---

# Derived Rules

# Union Rule

If:

```text
A → B
A → C
```

Then:

```text
A → BC
```

---

## Example

```text
RollNo → Name
RollNo → Branch
```

Then:

```text
RollNo → NameBranch
```

---

# Decomposition Rule

If:

```text
A → BC
```

Then:

```text
A → B
A → C
```

---

# Example

```text
StudentID → NameBranch
```

Then:

```text
StudentID → Name
StudentID → Branch
```

---

# Attribute Closure

Most important topic.

Used to find:

- Candidate Key
- Super Key
- Prime Attribute

---

# Definition

Closure of A is:

```text
A+
```

All attributes that can be determined from A.

---

# Example

Attributes:

```text
A,B,C,D
```

FDs:

```text
A → B
B → C
C → D
```

Find:

```text
A+
```

---

## Step 1

Start:

```text
A+
=
{A}
```

---

## Step 2

Apply:

```text
A → B
```

Now:

```text
A+
=
{A,B}
```

---

## Step 3

Apply:

```text
B → C
```

Now:

```text
A+
=
{A,B,C}
```

---

## Step 4

Apply:

```text
C → D
```

Now:

```text
A+
=
{A,B,C,D}
```

---

Final:

```text
A+
=
{A,B,C,D}
```

---

# Super Key

Any attribute set that uniquely identifies rows.

---

## Example

Student Table

| RollNo | Name |
|---------|---------|
| 1 | Rahul |

Super Keys:

```text
RollNo

RollNo,Name

RollNo,Name,Branch
```

All uniquely identify rows.

---

# Candidate Key

Minimal Super Key.

Remove any attribute and uniqueness is lost.

---

## Example

Super Keys:

```text
RollNo

RollNo,Name

RollNo,Name,Branch
```

Candidate Key:

```text
RollNo
```

Minimal.

---

# Primary Key

Chosen Candidate Key.

Example:

```text
RollNo
```

---

# Prime Attribute

Attribute present in any Candidate Key.

---

## Example

Candidate Key:

```text
(StudentID, CourseID)
```

Prime Attributes:

```text
StudentID
CourseID
```

---

# Non Prime Attribute

Attribute not present in Candidate Key.

Example:

```text
Marks
Name
Branch
```

---

# Canonical Cover

Minimal set of Functional Dependencies.

Purpose:

```text
Remove redundancy
```

---

## Steps

1. Split RHS
2. Remove extraneous attributes
3. Remove redundant FDs

---

# Example

Given:

```text
A → BC
```

Split:

```text
A → B
A → C
```

This helps during normalization.

---

# Quick Revision

```text
A → B
=
A determines B

Trivial FD
=
AB → A

Non Trivial FD
=
A → B

Partial Dependency
=
Depends on part of key

Full Dependency
=
Depends on entire key

Transitive Dependency
=
A → B → C

Closure
=
A+

Super Key
=
Uniquely identifies rows

Candidate Key
=
Minimal Super Key

Primary Key
=
Chosen Candidate Key

Prime Attribute
=
Part of Candidate Key

Non Prime Attribute
=
Not part of Candidate Key

Armstrong Rules
=
Reflexivity
Augmentation
Transitivity
```