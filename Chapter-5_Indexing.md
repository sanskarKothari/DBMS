# Chapter 5: Indexing

# Introduction

Indexing is a technique used to speed up data retrieval operations in a database.

Without an index, the DBMS may need to scan the entire table to find the required record.

---

# Why Indexing is Needed?

Consider:

| RollNo | Name |
|---------|--------|
| 1 | Rahul |
| 2 | Aman |
| 3 | Priya |
| ... | ... |
| 1000000 | Rohan |

Suppose we want:

```sql
SELECT * FROM Student
WHERE RollNo = 1000000;
```

Without an index:

```text
DBMS checks row by row
```

Time Complexity:

```text
O(N)
```

For large tables this becomes slow.

---

# What is an Index?

An index is a data structure that stores:

```text
Search Key
+
Pointer to actual record
```

Just like a book index.

---

# Book Analogy

Without index:

```text
Read every page
```

With index:

```text
Go directly to page number
```

Same concept is used in databases.

---

# Working of Index

Table:

| RollNo | Name |
|---------|--------|
| 1 | Rahul |
| 2 | Aman |
| 3 | Priya |

Index:

| RollNo | Address |
|---------|---------|
| 1 | Row1 |
| 2 | Row2 |
| 3 | Row3 |

Search:

```text
RollNo = 2
```

Index directly points to:

```text
Row2
```

---

# Types of Indexes

# 1. Primary Index

Created on a primary key.

Example:

```sql
Student(
RollNo PRIMARY KEY,
Name,
Branch
)
```

Index created on:

```text
RollNo
```

---

# Example

| RollNo | Name |
|---------|--------|
| 1 | Rahul |
| 2 | Aman |
| 3 | Priya |

Index:

```text
1 → Row1
2 → Row2
3 → Row3
```

---

# 2. Secondary Index

Created on non-primary attributes.

Example:

```sql
Student(
RollNo,
Name,
Branch
)
```

Index on:

```text
Name
```

---

# Example

Search:

```sql
SELECT *
FROM Student
WHERE Name='Rahul';
```

Secondary index speeds up the search.

---

# 3. Clustered Index

Defines physical order of records.

Only one clustered index is possible.

---

# Example

Table stored as:

| RollNo | Name |
|---------|--------|
| 1 | Rahul |
| 2 | Aman |
| 3 | Priya |
| 4 | Neha |

Stored in same order as RollNo.

Index is clustered.

---

# Characteristics

- Data physically sorted
- Faster range queries
- Only one clustered index

---

# Example Query

```sql
SELECT *
FROM Student
WHERE RollNo BETWEEN 1 AND 100;
```

Very fast.

---

# 4. Non-Clustered Index

Physical data order remains unchanged.

Index stored separately.

Multiple non-clustered indexes allowed.

---

# Example

Data:

| RollNo | Name |
|---------|--------|
| 3 | Priya |
| 1 | Rahul |
| 4 | Neha |
| 2 | Aman |

Index:

| Name | Pointer |
|-------|---------|
| Aman | Row4 |
| Neha | Row3 |
| Priya | Row1 |
| Rahul | Row2 |

---

# Difference Between Clustered and Non-Clustered Index

| Clustered | Non-Clustered |
|------------|-------------|
| Data physically sorted | Data not sorted |
| One per table | Multiple allowed |
| Faster range queries | Slower range queries |
| Leaf nodes contain data | Leaf nodes contain pointers |

---

# Dense Index

Every search key has an index entry.

---

# Example

Table:

| RollNo |
|---------|
| 1 |
| 2 |
| 3 |

Index:

```text
1 → Row1
2 → Row2
3 → Row3
```

Every record indexed.

---

# Sparse Index

Not every search key appears.

Index points to blocks.

---

# Example

Table:

| RollNo |
|---------|
| 1 |
| 2 |
| 3 |
| 4 |
| 5 |
| 6 |

Index:

```text
1 → Block1
4 → Block2
```

Smaller index size.

---

# Difference Between Dense and Sparse Index

| Dense | Sparse |
|---------|---------|
| Entry for every record | Entry for some records |
| Faster search | Less storage |
| Larger size | Smaller size |

---

# Multi-Level Indexing

Single index may become huge.

Solution:

```text
Index on Index
```

---

# Example

```text
Top Index
     ↓
Second Level Index
     ↓
Data Blocks
```

Search becomes faster.

---

# B-Tree

Most important interview topic.

B-Tree is a self-balancing search tree.

Used for indexing in databases.

---

# Properties of B-Tree

1. All leaves are at same level.

2. Nodes remain balanced.

3. Search, Insert, Delete are efficient.

---

# Example

```text
           30
         /    \
      10      50
     /  \    /  \
    5  20  40  60
```

Search:

```text
Find 40
```

Path:

```text
30 → 50 → 40
```

Very fast.

---

# Complexity

```text
Search = O(log n)

Insert = O(log n)

Delete = O(log n)
```

---

# B+ Tree

Most commonly used index structure in DBMS.

Improved version of B-Tree.

---

# Structure

```text
Internal Nodes
      ↓
Internal Nodes
      ↓
Leaf Nodes
```

All actual data stored only in leaf nodes.

---

# Example

```text
          [30]
        /      \
     [10,20]  [40,50]

Leaf:
10 → 20 → 30 → 40 → 50
```

Leaf nodes are linked.

---

# Advantages of B+ Tree

1. Faster range queries

2. Sequential traversal possible

3. Better disk access

4. Smaller internal nodes

---

# B-Tree vs B+ Tree

| B-Tree | B+ Tree |
|----------|---------|
| Data in all nodes | Data only in leaf nodes |
| Slower range query | Faster range query |
| Less sequential access | Better sequential access |
| Less commonly used | Widely used |

---

# Hashing

Another indexing technique.

Used for exact searches.

---

# Working

Hash Function:

```text
h(key)
```

maps key to storage location.

---

# Example

Hash Function:

```text
h(x)=x mod 10
```

Search:

```text
RollNo = 23
```

Compute:

```text
23 mod 10 = 3
```

Store in bucket 3.

---

# Hash Table

```text
Bucket 0

Bucket 1

Bucket 2

Bucket 3 ← 23
```

---

# Collision

Two keys map to same bucket.

---

# Example

```text
23 mod 10 = 3

33 mod 10 = 3
```

Collision occurs.

---

# Collision Handling

# Chaining

```text
Bucket 3

23 → 33 → 43
```

Linked list used.

---

# Open Addressing

Find another empty bucket.

Methods:

- Linear Probing
- Quadratic Probing
- Double Hashing

---

# B+ Tree vs Hashing

| B+ Tree | Hashing |
|----------|----------|
| Range Query Supported | Not Supported |
| Ordered Data | Unordered |
| O(log n) | O(1) Average |
| Good for BETWEEN | Good for Exact Match |

---

# When to Use What?

## Use B+ Tree

```sql
WHERE Salary > 50000

WHERE Age BETWEEN 20 AND 30

ORDER BY Name
```

---

## Use Hashing

```sql
WHERE RollNo = 101
```

Exact search.

---

# Quick Revision

```text
Index
=
Speeds up searching

Primary Index
=
On Primary Key

Secondary Index
=
On Non-Key Attribute

Clustered Index
=
Physical ordering of data

Non-Clustered Index
=
Separate index structure

Dense Index
=
Entry for every record

Sparse Index
=
Entry for some records

B-Tree
=
Balanced search tree

B+ Tree
=
Data only in leaf nodes

Hashing
=
Exact match searching

Collision
=
Two keys same bucket

B+ Tree
=
Range Queries

Hashing
=
Exact Queries
```