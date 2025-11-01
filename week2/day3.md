## 🔄 Transactions in Databases

**Transactions** are the foundation of data reliability. They ensure that multiple database operations either all succeed or all fail together. Without transactions, your database could end up in inconsistent states — like transferring money but the records not updating properly.

Think of transactions as **bank transfers** — either the whole operation completes, or nothing happens.

---

## 🧮 What is a Transaction?

A **transaction** is a sequence of database operations that are treated as a **single unit of work**.

### ACID Properties

Every transaction must be:
- **A**tomic — All operations succeed or all fail
- **C**onsistent — Database remains in valid state
- **I**solated — Transactions don't interfere with each other
- **D**urable — Changes persist even after system failure

---

## ⚙️ Transaction Lifecycle

### 1. BEGIN — Start Transaction

```sql
BEGIN;
-- or
START TRANSACTION;
```

### 2. Execute Operations

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
```

### 3. COMMIT — Save Changes

```sql
COMMIT;
```

### 4. ROLLBACK — Undo Changes (if error)

```sql
ROLLBACK;
```

---

## 🧪 Real Example: Money Transfer

### Without Transaction (Dangerous!)

```sql
-- Deduct from sender
UPDATE accounts SET balance = balance - 1000 WHERE id = 1;

-- ERROR OCCURS HERE (network failure, constraint violation, etc.)

-- Add to receiver (never executes)
UPDATE accounts SET balance = balance + 1000 WHERE id = 2;
```

**Result:** Money disappears! 💸

### With Transaction (Safe!)

```sql
BEGIN;

UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
UPDATE accounts SET balance = balance + 1000 WHERE id = 2;

COMMIT;
```

**Result:** Either both operations succeed, or both are rolled back.

---

## 🔍 Transaction Implementation in TypeORM

### 1. Basic Transaction with DataSource

```ts
import { DataSource } from 'typeorm';

@Injectable()
export class AccountService {
  constructor(private dataSource: DataSource) {}

  async transferMoney(fromId: number, toId: number, amount: number) {
    const queryRunner = this.dataSource.createQueryRunner();

    await queryRunner.connect();
    await queryRunner.startTransaction();

    try {
      // Deduct from sender
      await queryRunner.manager.update(Account, { id: fromId }, {
        balance: () => `balance - ${amount}`
      });

      // Add to receiver
      await queryRunner.manager.update(Account, { id: toId }, {
        balance: () => `balance + ${amount}`
      });

      // Log transaction
      await queryRunner.manager.insert(TransactionLog, {
        fromAccountId: fromId,
        toAccountId: toId,
        amount,
        timestamp: new Date()
      });

      await queryRunner.commitTransaction();
    } catch (error) {
      await queryRunner.rollbackTransaction();
      throw error;
    } finally {
      await queryRunner.release();
    }
  }
}
```

### 2. Transaction Decorator (Cleaner)

```ts
import { Transaction, TransactionManager, EntityManager } from 'typeorm';

@Injectable()
export class AccountService {
  constructor(
    @InjectRepository(Account)
    private accountRepo: Repository<Account>
  ) {}

  @Transaction()
  async transferMoney(
    @TransactionManager() manager: EntityManager,
    fromId: number,
    toId: number,
    amount: number
  ) {
    // All operations use the same manager
    await manager.update(Account, { id: fromId }, {
      balance: () => `balance - ${amount}`
    });

    await manager.update(Account, { id: toId }, {
      balance: () => `balance + ${amount}`
    });

    await manager.insert(TransactionLog, {
      fromAccountId: fromId,
      toAccountId: toId,
      amount
    });
  }
}
```

### 3. Repository Transaction

```ts
async transferMoney(fromId: number, toId: number, amount: number) {
  await this.dataSource.transaction(async manager => {
    await manager.update(Account, { id: fromId }, {
      balance: () => `balance - ${amount}`
    });

    await manager.update(Account, { id: toId }, {
      balance: () => `balance + ${amount}`
    });
  });
}
```

---

## 🧱 Nested Transactions

### Savepoints in PostgreSQL

```sql
BEGIN;

-- Main transaction
UPDATE accounts SET balance = balance - 100 WHERE id = 1;

SAVEPOINT transfer_point;

-- Nested operation
UPDATE accounts SET balance = balance + 100 WHERE id = 2;

-- If something goes wrong in nested operation
ROLLBACK TO SAVEPOINT transfer_point;

COMMIT; -- Main transaction still commits
```

### TypeORM Nested Transactions

```ts
await this.dataSource.transaction(async manager1 => {
  await manager1.update(Account, { id: 1 }, { balance: 1000 });

  await manager1.transaction(async manager2 => {
    await manager2.update(Account, { id: 2 }, { balance: 2000 });
    // If error here, only inner transaction rolls back
  });
});
```

---

## ⚠️ Common Mistakes & Solutions

### ❌ Mistake 1: Long-Running Transactions

```ts
// Bad: Transaction holds locks too long
await this.dataSource.transaction(async manager => {
  await manager.update(Account, { id: 1 }, { balance: 100 });
  await this.sendEmail(); // Slow operation inside transaction!
  await manager.update(Account, { id: 2 }, { balance: 200 });
});
```

**Problem:** Locks held during email sending, blocking other operations.

**Fix:** Move non-database operations outside transaction.

```ts
// Good: Fast transaction, slow operations outside
await this.dataSource.transaction(async manager => {
  await manager.update(Account, { id: 1 }, { balance: 100 });
  await manager.update(Account, { id: 2 }, { balance: 200 });
});

// Send email after transaction commits
await this.sendEmail();
```

### ❌ Mistake 2: Ignoring Transaction Results

```ts
// Bad: No error handling
await this.dataSource.transaction(async manager => {
  await manager.update(Account, { id: 1 }, { balance: 100 });
  await manager.update(Account, { id: 2 }, { balance: 200 });
});
```

**Fix:** Always handle errors and rollback.

### ❌ Mistake 3: Mixing Transaction Types

```ts
// Bad: Don't mix different transaction APIs
await this.dataSource.transaction(async manager => {
  // Using manager
  await manager.update(Account, { id: 1 }, { balance: 100 });

  // Mixing with repository (wrong!)
  await this.accountRepo.update(2, { balance: 200 });
});
```

---

## 🔒 Isolation Levels

Transactions can run at different **isolation levels** that control how much they interfere with each other.

### PostgreSQL Isolation Levels

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Performance |
|-------|------------|---------------------|--------------|-------------|
| READ UNCOMMITTED | ❌ Allowed | ❌ Allowed | ❌ Allowed | Fastest |
| READ COMMITTED | ✅ Prevented | ❌ Allowed | ❌ Allowed | Fast |
| REPEATABLE READ | ✅ Prevented | ✅ Prevented | ❌ Allowed | Medium |
| SERIALIZABLE | ✅ Prevented | ✅ Prevented | ✅ Prevented | Slowest |

### Setting Isolation Level

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;
-- transaction operations
COMMIT;
```

```ts
// TypeORM
await this.dataSource.transaction('SERIALIZABLE', async manager => {
  // operations
});
```

---

## 🧪 Testing Transactions

### 1. Setup Test Data

```sql
CREATE TABLE accounts (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  balance DECIMAL(10,2) DEFAULT 0
);

INSERT INTO accounts (name, balance) VALUES
('Alice', 1000.00),
('Bob', 500.00);
```

### 2. Test Successful Transaction

```ts
// Transfer 100 from Alice to Bob
await accountService.transferMoney(1, 2, 100);

// Check balances
SELECT * FROM accounts;
/*
id | name  | balance
1  | Alice | 900.00
2  | Bob   | 600.00
*/
```

### 3. Test Failed Transaction

```ts
// Try to transfer more than balance (should fail)
try {
  await accountService.transferMoney(1, 2, 2000);
} catch (error) {
  console.log('Transaction failed:', error.message);
}

// Check balances (unchanged)
SELECT * FROM accounts;
/*
id | name  | balance
1  | Alice | 900.00
2  | Bob   | 600.00
*/
```

### 4. Test Concurrency

```ts
// Simulate concurrent transfers
const promise1 = accountService.transferMoney(1, 2, 100);
const promise2 = accountService.transferMoney(1, 2, 100);

await Promise.all([promise1, promise2]);

// Final balance should be consistent
SELECT * FROM accounts;
```

---

## 🚀 Performance Considerations

### Transaction Scope

- **Keep transactions short** — only include operations that must be atomic
- **Avoid user interaction** inside transactions
- **Use appropriate isolation levels** — higher isolation = more locking

### Monitoring

```sql
-- Check active transactions
SELECT * FROM pg_stat_activity WHERE state = 'active';

-- Check locks
SELECT * FROM pg_locks WHERE granted = false;
```

### Optimization

```ts
// Good: Batch operations
await this.dataSource.transaction(async manager => {
  const updates = [
    manager.update(Account, 1, { balance: 100 }),
    manager.update(Account, 2, { balance: 200 }),
    manager.update(Account, 3, { balance: 300 })
  ];
  await Promise.all(updates);
});
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| ACID | Atomic, Consistent, Isolated, Durable | Transaction properties |
| COMMIT | Save transaction changes | `COMMIT;` |
| ROLLBACK | Undo transaction changes | `ROLLBACK;` |
| Isolation Level | How transactions interact | SERIALIZABLE |
| Savepoint | Partial rollback point | `SAVEPOINT my_point;` |
| Deadlock | Circular waiting for locks | Two transactions waiting |

---

## 🔄 Distributed Transactions

For microservices, use **two-phase commit** or **saga pattern**.

### Saga Pattern Example

```ts
// Instead of single transaction across services
async function transferMoney(fromId: number, toId: number, amount: number) {
  try {
    // Phase 1: Debit
    await bankService.debitAccount(fromId, amount);

    // Phase 2: Credit
    await bankService.creditAccount(toId, amount);

    // Phase 3: Confirm
    await bankService.confirmTransfer(transferId);
  } catch (error) {
    // Compensating actions
    await bankService.refundAccount(fromId, amount);
    throw error;
  }
}
```

---

## 🧾 Summary

| Transaction Type | Use Case | TypeORM Method |
|------------------|----------|----------------|
| Simple | Single operation | `manager.update()` |
| Complex | Multiple operations | `dataSource.transaction()` |
| Decorated | Clean service methods | `@Transaction()` decorator |
| Nested | Partial rollbacks | Savepoints |

---

## 🧩 Quick Interview Question

> **Q:** What happens if a transaction fails halfway through?
> **A:** All changes are rolled back, database returns to its previous consistent state (Atomicity).
