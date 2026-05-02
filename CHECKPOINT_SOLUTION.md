# Database Concurrency Control & Distributed Design Checkpoint

## Part 1: Transaction Management (Conceptual)

### 1.1 Concurrency Issue Identification

**Scenario:** Two users simultaneously transfer money involving the same account.

**Potential Concurrency Problem: Lost Update**

```
User A: Transfer $100 FROM Account X TO Account Y
User B: Transfer $50 FROM Account X TO Account Z

Initial State: Account X = $500

Timeline:
T1: User A reads Account X balance = $500
T2: User B reads Account X balance = $500
T3: User A deducts $100 → writes Account X = $400
T4: User B deducts $50 → writes Account X = $450

Result: Account X should be $350, but it's $450 (Lost Update)
```

**Why it happens:** Both transactions read the same initial value before either writes back, so one write overwrites the other without reflecting both deductions.

**Alternative Issues:**

- **Dirty Read**: If one transaction reads uncommitted changes from another
- **Non-repeatable Read**: If a transaction reads the same value twice and gets different results
- **Phantom Read**: If rows are inserted/deleted between reads

---

### 1.2 Locking Mechanism Proposal

**Recommended: Exclusive (Write) Lock on Account X**

```
Transaction A:
  1. Acquire EXCLUSIVE LOCK on Account X
  2. Read balance ($500)
  3. Deduct $100
  4. Write new balance ($400)
  5. Release lock

Transaction B (waits):
  1. Tries to acquire EXCLUSIVE LOCK on Account X (BLOCKED)
  2. ... waits for A to release lock ...
  3. Once A releases, acquires lock
  4. Read balance ($400)
  5. Deduct $50
  6. Write new balance ($350)
  7. Release lock

Final Result: Account X = $350 ✓
```

**Lock Types:**

- **Exclusive Lock (X)**: Prevents concurrent reads and writes. Used for writes.
- **Shared Lock (S)**: Allows concurrent reads but prevents writes.

For this scenario, we need **Exclusive Lock** because both transfers modify the account balance.

---

### 1.3 Pessimistic vs. Optimistic Locking

**Recommendation: PESSIMISTIC LOCKING**

| Aspect          | Pessimistic                         | Optimistic                          |
| --------------- | ----------------------------------- | ----------------------------------- |
| **Assumption**  | Conflicts will happen; lock early   | Conflicts are rare; check at commit |
| **Mechanism**   | Lock rows before reading            | Check version/timestamp at commit   |
| **Concurrency** | Lower (sequential)                  | Higher (parallel reads allowed)     |
| **Overhead**    | Lock management, potential deadlock | Version/timestamp checking          |
| **Best For**    | High-contention scenarios           | Low-contention scenarios            |

**Why Pessimistic for Banking:**

1. **High contention**: Popular accounts see frequent transfers
2. **Data consistency critical**: Money cannot be lost—we must prevent conflicts
3. **Real-time guarantee**: Users expect immediate correctness
4. **Regulatory compliance**: Banking requires strict ACID guarantees
5. **Risk tolerance**: Lost updates are unacceptable

**If we used Optimistic Locking:**

- Version conflict on Account X detected at commit
- Transaction would abort and retry
- During retry window, another transfer could corrupt data
- Not suitable for critical financial transactions

---

### 1.4 Concurrent Transaction Schedule

**Two Concurrent Transactions:**

```
T1: Transfer $100 FROM Acc1 TO Acc2
T2: Transfer $50 FROM Acc2 TO Acc1

Initial: Acc1 = $500, Acc2 = $300
```

#### Schedule WITHOUT Locking (UNSAFE):

| Time | T1 Operation                | Acc1 | Acc2 | T2 Operation                | Acc1 | Acc2 |
| ---- | --------------------------- | ---- | ---- | --------------------------- | ---- | ---- |
| T1   | Read Acc1                   | 500  | —    | —                           | —    | —    |
| T2   | —                           | —    | —    | Read Acc2                   | —    | 300  |
| T3   | Read Acc2                   | —    | 300  | —                           | —    | —    |
| T4   | —                           | —    | —    | Read Acc1                   | 500  | —    |
| T5   | Deduct 100 from Acc1        | 400  | —    | —                           | —    | —    |
| T6   | —                           | —    | —    | Deduct 50 from Acc2         | —    | 250  |
| T7   | Write Acc1=400, Add to Acc2 | 400  | 400  | —                           | —    | —    |
| T8   | —                           | —    | —    | Write Acc2=250, Add to Acc1 | 550  | 250  |

**Result:** Acc1 = 550, Acc2 = 250 | **UNSAFE ❌** (Inconsistent, lost intermediate update)

#### Schedule WITH Exclusive Locking (SAFE):

| Time | T1 Operation                 | Lock Status       | Acc1 | Acc2 | T2 Operation                 |
| ---- | ---------------------------- | ----------------- | ---- | ---- | ---------------------------- |
| T1   | Lock Acc1 (X)                | Acc1 locked       | —    | —    | —                            |
| T2   | Read Acc1 = 500              | —                 | 500  | —    | —                            |
| T3   | Lock Acc2 (X)                | Acc1, Acc2 locked | —    | —    | T2 waiting (blocked on Acc1) |
| T4   | Deduct 100                   | —                 | —    | —    | —                            |
| T5   | Read Acc2 = 300              | —                 | —    | 300  | —                            |
| T6   | Add 100 to Acc2              | —                 | —    | —    | —                            |
| T7   | Write Acc1 = 400, Acc2 = 400 | —                 | 400  | 400  | —                            |
| T8   | Unlock Acc1, Acc2            | Unlocked          | —    | —    | —                            |
| T9   | —                            | —                 | —    | —    | Lock Acc1 (X)                |
| T10  | —                            | —                 | —    | —    | Lock Acc2 (X)                |
| T11  | —                            | —                 | —    | —    | Read Acc1=400, Acc2=400      |
| T12  | —                            | —                 | —    | —    | Deduct 50 from Acc2          |
| T13  | —                            | —                 | —    | —    | Add 50 to Acc1               |
| T14  | —                            | —                 | —    | —    | Write Acc1=450, Acc2=350     |
| T15  | —                            | —                 | —    | —    | Unlock Acc1, Acc2            |

**Result:** Acc1 = 450, Acc2 = 350 | **SAFE ✓** (Correct, consistent state)

---

## Part 2: Distributed Database Planning

### 2.1 Horizontal Fragmentation Strategy

**Customers Table - Fragment by Branch**

```sql
-- Original Table
CREATE TABLE Customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    branch VARCHAR(50),
    account_type VARCHAR(20),
    registration_date DATE
);
```

**Fragmentation Strategy: Primary Key Range by Branch**

```
Fragment 1 (Tunis Branch):
  - Condition: branch = 'Tunis'
  - Customer IDs: 1001-2000
  - Location: Tunis DB Server

Fragment 2 (Sousse Branch):
  - Condition: branch = 'Sousse'
  - Customer IDs: 2001-3000
  - Location: Sousse DB Server

Fragment 3 (Sfax Branch):
  - Condition: branch = 'Sfax'
  - Customer IDs: 3001-4000
  - Location: Sfax DB Server
```

**Queries:**

```sql
-- Tunis Fragment
SELECT * FROM Customers_Tunis
WHERE branch = 'Tunis' AND customer_id BETWEEN 1001 AND 2000;

-- Sfax Fragment
SELECT * FROM Customers_Sfax
WHERE branch = 'Sfax' AND customer_id BETWEEN 3001 AND 4000;
```

**Advantages:**

- Local processing for branch-specific queries
- Reduced network traffic
- Easier load distribution
- Natural scaling per branch

---

### 2.2 Vertical Fragmentation Suggestion

**Recommended Separation: Contact Information**

```
Fragment 1 - Customer Identity (All Branches):
  - customer_id (PK)
  - name
  - branch
  - account_type
  - registration_date
  - Location: Each branch server

Fragment 2 - Sensitive Contact Data (Centralized):
  - customer_id (FK)
  - email
  - phone
  - address
  - location: Central/Secure Server
```

**Rationale for Email/Contact Separation:**

1. **Security**: Sensitive PII stored centrally with higher security
2. **Compliance**: GDPR/privacy regulations often require separate PII storage
3. **Access Control**: Different permissions for contact info vs. general customer data
4. **Reduction**: Smaller local tables improve query performance
5. **Audit Trail**: Centralized contact changes easier to audit

**Implementation:**

```sql
-- Local at each branch
CREATE TABLE Customers_Local (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    branch VARCHAR(50),
    account_type VARCHAR(20),
    registration_date DATE
);

-- Central secure server
CREATE TABLE Customers_Contact (
    customer_id INT PRIMARY KEY,
    email VARCHAR(100),
    phone VARCHAR(20),
    address VARCHAR(200),
    FOREIGN KEY (customer_id) REFERENCES Customers_Local(customer_id)
);
```

---

### 2.3 Replication Strategy

**Data Replication Decisions:**

| Data Type               | Replicate?         | Scope           | Justification                                                                  |
| ----------------------- | ------------------ | --------------- | ------------------------------------------------------------------------------ |
| **Customer Info**       | YES                | All 3 branches  | Every branch needs to verify customer identity; improves local query speed     |
| **Account Balances**    | YES (with caution) | All 3 branches  | Each branch manages own customers' accounts; prevents network bottleneck       |
| **Transaction History** | NO (Fragment only) | Branch-specific | Too large; customers rarely access other branches' history; maintain at origin |
| **Branch Metadata**     | YES                | All 3 branches  | Small reference data; needed for routing decisions                             |

**Replication Strategy Detail:**

```
Replication A: Customer Directory (Master-Slave)
┌─────────────┐
│   Tunis     │ (Master for Tunis customers)
│  Customers  │
│   [1001-    │
│    2000]    │
└────────┬────┘
         │ Replicate
    ┌────┴────┐
    │          │
┌───▼───┐  ┌──▼────┐
│Sousse │  │ Sfax   │
│(Slave)│  │(Slave) │
└───────┘  └────────┘
```

**Replication B: Account Balances (Replication within customer branch)**

```
Tunis Server:
  - Customers 1001-2000 Account Balances (Primary)
  - Replicated to: Sousse, Sfax (Read-only for audit)

Sousse Server:
  - Customers 2001-3000 Account Balances (Primary)
  - Replicated to: Tunis, Sfax (Read-only for audit)

Sfax Server:
  - Customers 3001-4000 Account Balances (Primary)
  - Replicated to: Tunis, Sousse (Read-only for audit)
```

**No Replication: Transaction History (Fragment only)**

```
Each transaction stored at origin branch:
- Tunis: All transactions by Tunis customers
- Sousse: All transactions by Sousse customers
- Sfax: All transactions by Sfax customers

Queries: Routed to appropriate branch
```

---

### 2.4 Static vs. Dynamic Allocation for Transaction History

**Recommendation: STATIC ALLOCATION**

| Aspect          | Static                                             | Dynamic                                     |
| --------------- | -------------------------------------------------- | ------------------------------------------- |
| **Definition**  | Data assigned to location at creation; stays there | Data moved based on current access patterns |
| **Overhead**    | Minimal—no runtime decisions                       | High—constant monitoring & migration        |
| **Prediction**  | Works if patterns known upfront                    | Adapts to unexpected changes                |
| **Consistency** | Simpler to reason about                            | Complex during migration                    |
| **Banking Use** | ✓ Appropriate                                      | ✗ Risky                                     |

**Why Static for Transaction History:**

1. **Predictable Access Pattern**
   - Transactions naturally belong to the customer's home branch
   - Transfers have clear origin and destination
   - Pattern is known at design time

2. **Regulatory & Audit Requirements**
   - Banking regulations require immutable transaction logs
   - Transactions must stay at origin for regulatory compliance
   - Easier audit trail when location is fixed

3. **Simplicity**
   - No need for complex migration logic
   - Easier disaster recovery
   - Clear responsibility: each branch owns its transaction history

4. **Performance**
   - Customers typically access their own branch's history
   - Rare cross-branch queries don't justify dynamic allocation overhead

5. **Data Integrity**
   - Static allocation prevents accidental data movement
   - Critical for financial records

**Implementation:**

```sql
-- At each branch, transactions stored locally
-- Tunis Server
CREATE TABLE Tunis_Transactions (
    transaction_id INT PRIMARY KEY,
    customer_id INT,
    source_account INT,
    dest_account INT,
    amount DECIMAL(10,2),
    transaction_date TIMESTAMP,
    status VARCHAR(20)
);

-- Sousse Server
CREATE TABLE Sousse_Transactions (
    transaction_id INT PRIMARY KEY,
    customer_id INT,
    source_account INT,
    dest_account INT,
    amount DECIMAL(10,2),
    transaction_date TIMESTAMP,
    status VARCHAR(20)
);

-- Sfax Server (similar)
```

**Query Routing Logic (Pseudo-code):**

```
function getTransactionHistory(customer_id):
    branch = getCustomerBranch(customer_id)  // Determines location
    if branch == 'Tunis':
        query Tunis_Transactions
    else if branch == 'Sousse':
        query Sousse_Transactions
    else:
        query Sfax_Transactions
```

---

## Summary Table: Design Decisions

| Aspect                 | Decision                            | Rationale                                                 |
| ---------------------- | ----------------------------------- | --------------------------------------------------------- |
| Concurrency Control    | Pessimistic Locking (Exclusive)     | High-contention banking scenario; data integrity critical |
| Lock Type              | Exclusive on All Modified Accounts  | Prevents lost updates and inconsistent states             |
| Horizontal Fragment    | By Branch (Tunis/Sousse/Sfax)       | Localizes data; improves query performance                |
| Vertical Fragment      | Separate Contact Info (Centralized) | Security, compliance, access control                      |
| Replicate Customers    | YES - All branches                  | Universal reference data                                  |
| Replicate Balances     | YES - Read-only copies              | Audit & verification; primary at home branch              |
| Replicate Transactions | NO                                  | Too large; predictable access patterns                    |
| Transaction History    | Static Allocation                   | Regulatory compliance, audit trail, simplicity            |

---

## Potential Follow-up Questions

1. **What happens if the Tunis server fails?**
   - Master data for customers 1001-2000 is unavailable
   - Solution: Use backup/secondary + failover replication

2. **How do you handle a transfer between Tunis and Sousse?**
   - Distributed transaction (Two-Phase Commit)
   - Lock both accounts, execute atomically

3. **Could you use eventual consistency?**
   - Not for account balances (money can't be lost)
   - Possible for transaction history (eventual propagation of read-only copies)

4. **What about network partitions?**
   - Each branch can operate independently for its customers
   - Cross-branch transactions fail until network recovers (or use compensation logic)
