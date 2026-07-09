# Chapter 9: Transaction Management

# Introduction

A Transaction is a sequence of database operations that performs a single logical unit of work.

Examples:

- ATM Withdrawal
- Online Banking Transfer
- Railway Ticket Booking
- Online Shopping Payment

---

# What is a Transaction?

A transaction consists of one or more database operations.

Example:

Transfer ₹1000 from Account A to Account B.

```sql
Read(A)

A = A - 1000

Write(A)

Read(B)

B = B + 1000

Write(B)
```

This entire sequence is treated as one transaction.

---

# Why Transactions are Needed?

Suppose:

```text
A = ₹5000
B = ₹2000
```

Transfer:

```text
₹1000
```

After deducting from A:

```text
A = ₹4000
```

System crashes before adding to B.

Result:

```text
Money Lost
```

Transaction Management prevents this problem.

---

# Transaction States

A transaction passes through several states.

---

# Active State

Transaction is executing.

```text
Read
Write
Update
```

operations are running.

---

# Partially Committed State

Last statement executed.

Changes not yet permanently saved.

---

# Committed State

Changes permanently saved.

```sql
COMMIT;
```

Transaction successful.

---

# Failed State

Transaction cannot continue.

Reasons:

- Power Failure
- System Crash
- Constraint Violation

---

# Aborted State

Transaction rolled back.

Database restored to previous state.

```sql
ROLLBACK;
```

---

# Transaction State Diagram

```text
Active
  |
  v
Partially Committed
  |
  v
Committed

If Error

Active
  |
  v
Failed
  |
  v
Aborted
```

---

# ACID Properties

Most important DBMS concept.

ACID ensures reliable transactions.

---

# A → Atomicity

Means:

```text
All or Nothing
```

Either:

```text
Entire transaction executes
```

or

```text
Nothing executes
```

---

# Example

Transfer ₹1000.

```text
Deduct from A
Add to B
```

Both must happen.

If one fails:

```text
Undo everything
```

---

# C → Consistency

Database must move from:

```text
One Valid State
to
Another Valid State
```

---

# Example

Before Transfer:

```text
A = 5000
B = 2000

Total = 7000
```

After Transfer:

```text
A = 4000
B = 3000

Total = 7000
```

Consistency maintained.

---

# I → Isolation

Concurrent transactions should not interfere.

---

# Example

Two users withdrawing money simultaneously.

Each transaction should behave as if it is running alone.

---

# D → Durability

Once committed:

```text
Changes are permanent
```

even after crash.

---

# Example

ATM transaction successful.

System crashes.

Money transfer must remain saved.

---

# ACID Summary

| Property | Meaning |
|----------|----------|
| Atomicity | All or Nothing |
| Consistency | Valid State → Valid State |
| Isolation | Independent Execution |
| Durability | Permanent Storage |

---

# Concurrent Execution

Multiple transactions execute simultaneously.

Purpose:

```text
Increase Performance
Increase Resource Utilization
```

---

# Example

T1

```text
Read(A)
Write(A)
```

T2

```text
Read(B)
Write(B)
```

Can run together.

---

# Schedule

Order in which operations execute.

---

# Example

Transactions:

```text
T1
Read(A)
Write(A)

T2
Read(B)
Write(B)
```

Possible schedule:

```text
Read(A)
Write(A)
Read(B)
Write(B)
```

---

# Serial Schedule

Transactions execute one after another.

---

# Example

```text
T1 Complete

Then

T2 Complete
```

---

# Schedule

```text
T1: Read(A)
T1: Write(A)

T2: Read(B)
T2: Write(B)
```

---

# Advantages

- Easy to understand
- No concurrency problems

---

# Disadvantages

- Slow
- Poor resource utilization

---

# Non-Serial Schedule

Transactions interleave.

---

# Example

```text
T1: Read(A)

T2: Read(B)

T1: Write(A)

T2: Write(B)
```

---

# Advantages

- Faster execution
- Better utilization

---

# Serializability

Most important GATE topic.

A non-serial schedule is serializable if:

```text
It produces same result
as some serial schedule
```

---

# Types of Serializability

```text
1. Conflict Serializability

2. View Serializability
```

---

# Conflict Serializability

Most important.

Uses precedence graph.

---

# Conflicting Operations

Two operations conflict if:

1. Different transactions

AND

2. Same data item

AND

3. At least one write

---

# Example

```text
R1(A)
W2(A)
```

Conflict exists.

---

# Non-Conflicting Example

```text
R1(A)
R2(A)
```

Both read.

No conflict.

---

# Precedence Graph

Used to test conflict serializability.

---

# Steps

1. Create node for each transaction

2. Add edge:

```text
Ti → Tj
```

if conflict occurs.

3. Check cycle.

---

# Rule

```text
No Cycle
=
Conflict Serializable

Cycle
=
Not Serializable
```

---

# Example

Schedule

```text
R1(A)

W1(A)

R2(A)

W2(A)
```

Graph:

```text
T1 → T2
```

No cycle.

Serializable.

---

# View Serializability

Less restrictive.

A schedule is view serializable if:

```text
Same reads

Same final writes
```

as a serial schedule.

---

# Recoverability

Very important.

---

# Recoverable Schedule

A transaction commits only after transactions whose data it read have committed.

---

# Example

```text
T1 Writes(A)

T2 Reads(A)

T1 Commit

T2 Commit
```

Recoverable.

---

# Non-Recoverable Schedule

```text
T1 Writes(A)

T2 Reads(A)

T2 Commit

T1 Abort
```

Problem:

```text
T2 used invalid data
```

---

# Cascading Rollback

One rollback causes multiple rollbacks.

---

# Example

```text
T1 Writes(A)

T2 Reads(A)

T3 Reads(A)

T1 Abort
```

Then:

```text
T2 Abort

T3 Abort
```

This is Cascading Rollback.

---

# Cascadeless Schedule

A transaction reads data only after it is committed.

---

# Example

```text
T1 Write(A)

T1 Commit

T2 Read(A)
```

No cascading rollback.

---

# Strict Schedule

Most desirable schedule.

---

# Rule

No transaction can:

```text
Read
or
Write
```

until previous write transaction commits.

---

# Example

```text
T1 Write(A)

T1 Commit

T2 Read(A)
```

Strict schedule.

---

# Relationship

```text
Strict
   ⊂
Cascadeless
   ⊂
Recoverable
```

Meaning:

```text
Every Strict Schedule
is Cascadeless

Every Cascadeless Schedule
is Recoverable
```

---

# Transaction Commands

# COMMIT

Permanently save changes.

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

Create checkpoint.

```sql
SAVEPOINT S1;
```

---

# Rollback to Savepoint

```sql
ROLLBACK TO S1;
```

---

# Example

```sql
UPDATE Account
SET Balance=5000;

SAVEPOINT S1;

DELETE FROM Employee;

ROLLBACK TO S1;
```

Employee deletion undone.

---

# Common Interview Questions

## Why ACID?

To ensure:

```text
Reliability
Consistency
Correctness
```

---

## Which ACID property is

"All or Nothing"?

```text
Atomicity
```

---

## Which property guarantees

committed data survives crash?

```text
Durability
```

---

## Which property handles concurrency?

```text
Isolation
```

---

# Quick Revision

```text
Transaction
=
Logical Unit of Work

ACID

A
=
Atomicity

C
=
Consistency

I
=
Isolation

D
=
Durability

Serial Schedule
=
One Transaction at a Time

Non-Serial Schedule
=
Interleaved Execution

Conflict Serializable
=
No Cycle in Graph

Recoverable
=
Commit After Dependency Commits

Cascadeless
=
Read Only Committed Data

Strict
=
No Read/Write Until Commit

Strict
⊂
Cascadeless
⊂
Recoverable

COMMIT
=
Save Changes

ROLLBACK
=
Undo Changes

SAVEPOINT
=
Checkpoint
```