# Chapter 10: Recovery and Concurrency Control

# Introduction

In a multi-user database environment:

```text
Many transactions execute simultaneously.
```

This creates two major challenges:

1. Recovery from failures
2. Concurrency control

Recovery ensures data is not lost after failures.

Concurrency control ensures multiple transactions execute correctly.

---

# Types of Failures

---

# Transaction Failure

Transaction cannot complete.

Causes:

- Invalid Input
- Arithmetic Error
- Constraint Violation
- Deadlock

---

# System Failure

Database crashes due to:

- Power Failure
- Operating System Crash
- Hardware Failure

---

# Media Failure

Storage device damaged.

Examples:

- Disk Crash
- SSD Failure
- Corrupted Storage

Most dangerous type of failure.

---

# Recovery Management

Recovery manager restores database to a consistent state after failure.

Goals:

```text
Atomicity

Durability
```

---

# Log-Based Recovery

Most widely used recovery technique.

---

# Log File

A log stores all database activities.

Example:

```text
<Transaction ID,
Data Item,
Old Value,
New Value>
```

---

# Example

```text
<T1, A, 5000, 4000>
```

Meaning:

```text
T1 changed A

Old Value = 5000

New Value = 4000
```

---

# Write Ahead Logging (WAL)

Important concept.

Rule:

```text
Log must be written
before actual database update.
```

---

# Why?

If system crashes:

```text
Log still exists
```

Recovery becomes possible.

---

# Deferred Update

Database updated only after commit.

---

# Example

```text
Execute Transaction

Write Log

Commit

Update Database
```

---

# Advantage

Easy recovery.

---

# Immediate Update

Database updated before commit.

---

# Example

```text
Write Log

Update Database

Commit
```

---

# Advantage

Better performance.

---

# Problem

Need both:

```text
UNDO

REDO
```

operations.

---

# UNDO Operation

Reverses incomplete transactions.

---

# Example

Before:

```text
Balance = 5000
```

Transaction:

```text
Balance = 4000
```

Crash occurs.

UNDO restores:

```text
Balance = 5000
```

---

# REDO Operation

Reapplies committed transactions.

---

# Example

Transaction committed.

Crash occurs before data reaches disk.

REDO ensures:

```text
Committed update is restored.
```

---

# Recovery Techniques

| Technique | UNDO | REDO |
|------------|------|------|
| Deferred Update | No | Yes |
| Immediate Update | Yes | Yes |

---

# Checkpointing

Very important.

---

# Problem

Large log file increases recovery time.

---

# Solution

Checkpoint.

At checkpoint:

```text
All modified data
written to disk.
```

---

# Example

```text
Log Start

T1

T2

Checkpoint

T3

T4
```

Recovery starts from checkpoint.

Not from beginning.

---

# Advantages

- Faster recovery
- Smaller search space
- Improved performance

---

# Concurrency Control

Multiple transactions execute simultaneously.

Need to maintain:

```text
Consistency
Isolation
```

---

# Problems Due to Concurrency

---

# Lost Update Problem

Two transactions update same data.

---

# Example

Initial:

```text
A = 100
```

T1:

```text
A = A + 50
```

T2:

```text
A = A - 20
```

Final value may become incorrect.

One update gets lost.

---

# Dirty Read

Reading uncommitted data.

---

# Example

T1:

```text
Write(A=500)
```

T2:

```text
Read(A=500)
```

T1:

```text
Rollback
```

T2 used invalid data.

Dirty Read occurs.

---

# Unrepeatable Read

Reading same data twice gives different results.

---

# Example

T1:

```text
Read(A)
```

T2:

```text
Update(A)
Commit
```

T1:

```text
Read(A)
```

Different value obtained.

---

# Phantom Read

New rows appear during transaction.

---

# Example

T1:

```sql
SELECT *
FROM Employee
WHERE Salary>50000;
```

T2 inserts a new employee.

T1 executes query again.

Extra row appears.

Phantom Read.

---

# Lock-Based Protocol

Most common concurrency control technique.

---

# Lock

Before accessing data:

```text
Transaction must acquire lock.
```

---

# Types of Locks

# Shared Lock (S)

Used for:

```text
Read Operation
```

---

# Example

```text
Read(A)
```

Multiple shared locks allowed.

---

# Exclusive Lock (X)

Used for:

```text
Write Operation
```

---

# Example

```text
Write(A)
```

Only one exclusive lock allowed.

---

# Compatibility Table

| Lock | Shared | Exclusive |
|--------|--------|-----------|
| Shared | Yes | No |
| Exclusive | No | No |

---

# Two Phase Locking (2PL)

Most important topic.

Guarantees:

```text
Conflict Serializability
```

---

# Phases

# Growing Phase

Transaction can:

```text
Acquire Locks
```

Cannot release locks.

---

# Shrinking Phase

Transaction can:

```text
Release Locks
```

Cannot acquire new locks.

---

# Example

```text
Acquire A

Acquire B

Release A

Release B
```

Valid 2PL.

---

# Invalid Example

```text
Acquire A

Release A

Acquire B
```

Not 2PL.

---

# Types of 2PL

---

# Basic 2PL

Follows:

```text
Growing Phase

Shrinking Phase
```

---

# Strict 2PL

Exclusive locks released only after commit.

Prevents:

```text
Cascading Rollback
```

---

# Rigorous 2PL

Both shared and exclusive locks released after commit.

Strongest version.

---

# Deadlock

Most important interview topic.

Occurs when transactions wait forever.

---

# Example

T1:

```text
Lock(A)
Wait(B)
```

T2:

```text
Lock(B)
Wait(A)
```

Both wait forever.

Deadlock occurs.

---

# Deadlock Conditions

All four must exist.

---

## Mutual Exclusion

Resource shared by only one transaction.

---

## Hold and Wait

Transaction holds one resource and waits for another.

---

## No Preemption

Resource cannot be forcibly taken.

---

## Circular Wait

Transactions form cycle.

---

# Deadlock Detection

Using Wait-For Graph.

---

# Example

```text
T1 → T2

T2 → T3

T3 → T1
```

Cycle exists.

Deadlock detected.

---

# Deadlock Prevention

Break one of four conditions.

---

# Timestamp Ordering Protocol

Alternative to locking.

---

# Timestamp

Each transaction gets unique timestamp.

```text
TS(T1)=1

TS(T2)=2
```

---

# Rule

Older transaction gets priority.

Operations violating timestamp order are rejected.

---

# Advantages

- No deadlock

---

# Disadvantages

- More rollbacks

---

# Thomas Write Rule

Improved timestamp ordering.

---

# Rule

Outdated writes can be ignored.

Instead of rollback.

---

# Benefit

Fewer rollbacks.

Better performance.

---

# Validation Protocol

Used in optimistic concurrency control.

Assumes conflicts are rare.

---

# Phases

# Read Phase

Read database.

Perform calculations.

---

# Validation Phase

Check for conflicts.

---

# Write Phase

If validation successful:

```text
Write changes
```

Otherwise rollback.

---

# Advantages

- No locks
- No deadlocks

---

# Disadvantages

- High rollback rate under heavy load

---

# Comparison

| Protocol | Deadlock |
|-----------|----------|
| Locking | Possible |
| Timestamp Ordering | No |
| Validation | No |

---

# Recovery vs Concurrency Control

| Recovery | Concurrency Control |
|------------|--------------------|
| Handles Failures | Handles Simultaneous Transactions |
| Uses Logs | Uses Locks |
| Uses UNDO/REDO | Uses Scheduling |
| Ensures Durability | Ensures Isolation |

---

# Important GATE Points

---

## WAL

```text
Log before Database Update
```

---

## Strict 2PL

```text
Conflict Serializable

Recoverable

Cascadeless
```

---

## Wait For Graph

```text
Cycle
=
Deadlock
```

---

## Timestamp Ordering

```text
Deadlock Free
```

---

## Validation Protocol

```text
Optimistic Concurrency Control
```

---

# Quick Revision

```text
Recovery
=
Restore Database After Failure

Log
=
Transaction History

UNDO
=
Reverse Changes

REDO
=
Reapply Changes

Checkpoint
=
Recovery Starting Point

Lost Update
=
One Update Overwritten

Dirty Read
=
Read Uncommitted Data

Shared Lock
=
Read Lock

Exclusive Lock
=
Write Lock

2PL
=
Growing + Shrinking

Strict 2PL
=
Release X Lock After Commit

Deadlock
=
Circular Waiting

Wait For Graph
=
Cycle Means Deadlock

Timestamp Ordering
=
Deadlock Free

Validation Protocol
=
Optimistic Protocol

WAL
=
Write Log First
```