# Chapter 4: Normalization

# Introduction

Normalization is the process of organizing data in a database to:

- Reduce redundancy
- Eliminate anomalies
- Improve consistency
- Improve database design

---

# Why Normalization is Needed?

Consider:

| StudentID | StudentName | DeptID | DeptName |
|------------|-------------|---------|----------|
| 1 | Rahul | D1 | CSE |
| 2 | Aman | D1 | CSE |
| 3 | Priya | D2 | EEE |

Notice:

```text
CSE appears multiple times
```

This causes redundancy.

---

# Problems Without Normalization

# 1. Update Anomaly

Suppose:

```text
CSE changes to Computer Science
```

Need to update every row.

If one row is missed:

```text
Data becomes inconsistent
```

---

# 2. Insertion Anomaly

Suppose:

```text
New Department = Mechanical
```

No student exists.

Cannot insert department information.

---

# 3. Deletion Anomaly

Suppose:

```text
Last student of EEE leaves.
```

Deleting student record removes department information.

---

# Functional Dependencies Used

Normalization is based on:

```text
Functional Dependency
```

Especially:

```text
Partial Dependency
Transitive Dependency
```

---

# First Normal Form (1NF)

# Rule

Every attribute must contain:

```text
Atomic Values
```

Meaning:

```text
No multiple values
No repeating groups
```

---

# Not in 1NF

| StudentID | Name | Phone |
|------------|------|-------------|
| 1 | Rahul | 9876,8765 |

Phone contains multiple values.

---

# Convert to 1NF

| StudentID | Name | Phone |
|------------|------|---------|
| 1 | Rahul | 9876 |
| 1 | Rahul | 8765 |

Now every cell contains a single value.

---

# Second Normal Form (2NF)

# Rule

Table must:

```text
Be in 1NF
```

AND

```text
No Partial Dependency
```

---

# Partial Dependency

A non-prime attribute depends on only part of a composite key.

---

# Example

| StudentID | CourseID | StudentName | Marks |
|------------|------------|------------|--------|
| 1 | DBMS | Rahul | 90 |

Candidate Key:

```text
(StudentID, CourseID)
```

Dependencies:

```text
StudentID → StudentName

(StudentID, CourseID) → Marks
```

StudentName depends only on StudentID.

Hence:

```text
Partial Dependency Exists
```

Not in 2NF.

---

# Convert to 2NF

Student Table

| StudentID | StudentName |
|------------|------------|
| 1 | Rahul |

Enrollment Table

| StudentID | CourseID | Marks |
|------------|------------|--------|
| 1 | DBMS | 90 |

Now partial dependency removed.

---

# Third Normal Form (3NF)

# Rule

Table must:

```text
Be in 2NF
```

AND

```text
No Transitive Dependency
```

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

# Example

| StudentID | DeptID | DeptName |
|------------|---------|----------|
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

Transitive dependency exists.

Not in 3NF.

---

# Convert to 3NF

Student Table

| StudentID | DeptID |
|------------|---------|
| 1 | D1 |

Department Table

| DeptID | DeptName |
|---------|----------|
| D1 | CSE |

Transitive dependency removed.

---

# Boyce-Codd Normal Form (BCNF)

Stronger version of 3NF.

---

# Rule

For every FD:

```text
X → Y
```

X must be a:

```text
Super Key
```

---

# Example

| Teacher | Subject |
|----------|---------|
| A | DBMS |
| B | OS |

Assume:

```text
Teacher → Subject

Subject → Teacher
```

Both determine each other.

Candidate Keys:

```text
Teacher
Subject
```

Already BCNF.

---

# BCNF Violation Example

Relation:

```text
R(Student, Course, Instructor)
```

FDs:

```text
(Student, Course) → Instructor

Instructor → Course
```

Candidate Key:

```text
(Student, Course)
```

Here:

```text
Instructor → Course
```

Instructor is not a super key.

Hence BCNF violated.

---

# BCNF Decomposition

R1

```text
Instructor
Course
```

R2

```text
Student
Instructor
```

Now BCNF achieved.

---

# Comparison

| Form | Removes |
|--------|---------|
| 1NF | Repeating Groups |
| 2NF | Partial Dependency |
| 3NF | Transitive Dependency |
| BCNF | Every Determinant Must Be Super Key |

---

# Lossless Decomposition

After decomposition:

```text
No information should be lost
```

---

# Example

Original:

```text
Student
Department
```

After decomposition:

```text
Student Table

Department Table
```

Joining them should recreate original table.

---

# Lossy Decomposition

If original table cannot be reconstructed.

Avoid this.

---

# Dependency Preserving

After decomposition:

```text
All Functional Dependencies
should still be enforceable.
```

---

# Example

Original FD:

```text
StudentID → Name
```

Should still be checkable after decomposition.

---

# Normalization Flow

```text
UNF
 ↓
1NF
 ↓
2NF
 ↓
3NF
 ↓
BCNF
```

---

# Quick Revision

```text
Normalization
=
Reduce redundancy

1NF
=
Atomic values

2NF
=
1NF + No Partial Dependency

3NF
=
2NF + No Transitive Dependency

BCNF
=
Every determinant is a Super Key

Partial Dependency
=
Depends on part of composite key

Transitive Dependency
=
A → B → C

Lossless
=
No data loss after decomposition

Dependency Preserving
=
All FDs preserved
```