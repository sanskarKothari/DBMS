# Chapter 2: ER Diagram

# Entity Relationship (ER) Model

The ER Model is a conceptual model used to design databases.

It helps represent:

- Entities
- Attributes
- Relationships

before creating database tables.

---

# Entity

An entity is a real-world object that can be uniquely identified.

## Examples

- Student
- Employee
- Department
- Course

---

## Entity Set

Collection of similar entities.

### Example

Student Entity Set

```text
Student1
Student2
Student3
```

All students together form an entity set.

---

# Attributes

Attributes are properties of an entity.

## Example

Student

```text
Student
│
├── RollNo
├── Name
├── Age
└── Branch
```

---

# Types of Attributes

## Simple Attribute

Cannot be divided further.

### Examples

- Age
- Salary
- Gender

---

## Composite Attribute

Can be divided into smaller attributes.

### Example

```text
Address
│
├── City
├── State
└── PIN Code
```

---

## Single-Valued Attribute

Only one value for each entity.

### Example

```text
Roll Number
```

A student can have only one roll number.

---

## Multi-Valued Attribute

Can have multiple values.

### Example

```text
Phone Number
```

A student may have:

```text
9876543210
8765432109
```

---

## Derived Attribute

Can be calculated from another attribute.

### Example

```text
Age
```

can be calculated from:

```text
Date of Birth
```

---

## Stored Attribute

Used to derive another attribute.

### Example

```text
Date of Birth
```

Stored in database.

---

# Key Attribute

Attribute that uniquely identifies an entity.

### Example

```text
Roll Number
```

No two students can have same roll number.

---

# Relationship

A relationship represents association among entities.

---

## Example

```text
Student ------ Studies ------ Course
```

Student studies a course.

---

# Relationship Set

Collection of similar relationships.

Example:

```text
Rahul studies DBMS
Aman studies OS
```

All study relationships form a relationship set.

---

# Degree of Relationship

Number of participating entity sets.

---

## Unary Relationship

One entity participates.

Example:

```text
Employee manages Employee
```

---

## Binary Relationship

Two entities participate.

Example:

```text
Student studies Course
```

Most common relationship.

---

## Ternary Relationship

Three entities participate.

Example:

```text
Supplier supplies Product to Company
```

---

# Cardinality Ratio

Defines how many entities can participate.

---

## One-to-One (1:1)

```text
Person ↔ Passport
```

One person has one passport.

---

## One-to-Many (1:M)

```text
Department → Employees
```

One department has many employees.

---

## Many-to-One (M:1)

```text
Employees → Department
```

Many employees belong to one department.

---

## Many-to-Many (M:N)

```text
Students ↔ Courses
```

Many students can enroll in many courses.

---

# Participation Constraints

Shows whether participation is mandatory.

---

## Total Participation

Every entity must participate.

Example:

```text
Every Employee must belong to a Department.
```

---

## Partial Participation

Participation is optional.

Example:

```text
Some employees may not manage any project.
```

---

# Weak Entity Set

Entity that cannot exist without another entity.

It depends on a strong entity.

---

## Example

```text
Employee
    │
Dependent
```

Dependent cannot exist without Employee.

---

## Characteristics

- No primary key of its own
- Depends on strong entity
- Has partial key

---

# Strong Entity Set

Entity having its own primary key.

Example:

```text
Student
Employee
Department
```

---

# Generalization

Bottom-Up Approach

Combine multiple lower-level entities into a higher-level entity.

---

## Example

```text
Car
Bike
Truck
  │
Vehicle
```

Vehicle is generalized entity.

---

# Specialization

Top-Down Approach

Break higher-level entity into lower-level entities.

---

## Example

```text
Vehicle
│
├── Car
├── Bike
└── Truck
```

---

# Difference Between Generalization and Specialization

| Generalization | Specialization |
|---------------|---------------|
| Bottom-Up | Top-Down |
| Combine entities | Divide entities |
| Creates parent entity | Creates child entities |

---

# Aggregation

Treats a relationship as an entity.

Used when a relationship participates in another relationship.

---

## Example

```text
Employee
    |
 Works_On
    |
 Project

Manager manages Works_On
```

Works_On is treated as an entity.

---

# ER to Relational Model Conversion

Most important topic.

---

## Strong Entity

Entity becomes a table.

Example:

```text
Student
(RollNo, Name, Branch)
```

↓

```sql
Student(
RollNo,
Name,
Branch
)
```

---

## Weak Entity

Add primary key of strong entity.

Example:

```text
Dependent
(EmployeeID, DependentName)
```

---

## One-to-One Relationship

Add foreign key to either table.

---

## One-to-Many Relationship

Add primary key of "one" side to "many" side.

Example:

```text
Department
Employee
```

DepartmentID added in Employee table.

---

## Many-to-Many Relationship

Create separate relation.

Example:

```text
Student
Course
```

Create:

```sql
Enrollment(
StudentID,
CourseID
)
```

---

# ER Diagram Symbols

| Symbol | Meaning |
|----------|---------|
| Rectangle | Entity |
| Double Rectangle | Weak Entity |
| Diamond | Relationship |
| Double Diamond | Identifying Relationship |
| Oval | Attribute |
| Double Oval | Multi-Valued Attribute |
| Dashed Oval | Derived Attribute |
| Underlined Attribute | Key Attribute |

---

# Quick Revision

```text
Entity → Real-world object

Attribute → Property of entity

Relationship → Association among entities

Binary Relationship → Two entities

Ternary Relationship → Three entities

1:1 → One to One

1:M → One to Many

M:N → Many to Many

Weak Entity → Depends on strong entity

Strong Entity → Has primary key

Generalization → Bottom-Up

Specialization → Top-Down

Aggregation → Relationship treated as entity

ER to Table:
Entity → Table
Attribute → Column
Entity Instance → Row
```