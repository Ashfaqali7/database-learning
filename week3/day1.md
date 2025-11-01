## 🔒 Advanced Transactions & Isolation Levels

Building on Week 2's transaction basics, today we dive deep into **isolation levels**, **concurrency control**, and **advanced transaction management**. Understanding these concepts is crucial for building reliable, high-performance applications that handle multiple users simultaneously.

---

## 🧮 Isolation Levels Deep Dive

### The Problem: Concurrent Access

When multiple transactions run simultaneously, they can interfere with each other:

- **Dirty Reads:** Transaction A reads uncommitted changes from Transaction B
- **Non-Repeatable Reads:** Transaction A reads the same row twice, gets different values
- **Phantom Reads:** Transaction A runs the same query twice, gets different result sets
- **Lost Updates:** Two transactions update the same data, one change is lost

### PostgreSQL Isolation Levels

| Level | Dirty Read | Non-Repeatable | Phantom Read | Performance |
|-------|------------|----------------|--------------|-------------|
| **Read Uncommitted** | ❌ Allowed | ❌ Allowed | ❌ Allowed | ⚡ Fastest |
| **Read Committed** | ✅ Prevented | ❌ Allowed | ❌ Allowed | ⚡ Fast |
| **Repeatable Read** | ✅ Prevented | ✅ Prevented | ❌ Allowed | 🟡 Medium |
| **Serializable** | ✅ Prevented | ✅ Prevented | ✅ Prevented | 🐌 Slowest |

**PostgreSQL Default:** Read Committed

---

## 🔍 Detailed Isolation Level Examples

### Read Committed (Default)

**Allows:**
- ✅ Committed changes from other transactions
- ❌ Uncommitted changes (dirty reads)

**Example:**
```sql
-- Session 1
BEGIN;
UPDATE accounts SET balance = 200 WHERE id = 1;

-- Session 2 (can only see committed data)
SELECT balance FROM accounts WHERE id = 1; -- Still shows old value

-- Session 1
COMMIT;

-- Session 2
SELECT balance FROM accounts WHERE id = 1; -- Now shows 200
```

### Repeatable Read

**Guarantees:**
- ✅ Same data for the duration of transaction
- ✅ No non-repeatable reads

**Example:**
```sql
-- Session 1
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM accounts WHERE id = 1; -- Returns 100

-- Session 2
BEGIN;
UPDATE accounts SET balance = 200 WHERE id = 1;
COMMIT;

-- Session 1 (still sees old value)
SELECT balance FROM accounts WHERE id = 1; -- Still returns 100
COMMIT;
```

### Serializable

**Most restrictive:**
- ✅ Complete isolation
- ✅ No concurrent effects
- ❌ Can cause serialization failures

**Example:**
```sql
-- Two transactions trying to do conflicting operations
-- PostgreSQL will abort one with "could not serialize access"
```

---

## 🧱 Advanced Transaction Control

### Savepoints for Partial Rollbacks

```sql
BEGIN;

-- Main transaction work
INSERT INTO orders (user_id, total) VALUES (1, 100);

SAVEPOINT order_created;

-- Additional work that might fail
INSERT INTO order_items (order_id, product_id, quantity) VALUES
(currval('orders_id_seq'), 1, 5);

-- If something goes wrong here
ROLLBACK TO SAVEPOINT order_created;

-- Order still exists, but items don't
COMMIT;
```

### Nested Transactions (Subtransactions)

```sql
BEGIN;

-- Outer transaction
INSERT INTO users (name) VALUES ('John');

  BEGIN; -- Nested transaction
  INSERT INTO profiles (user_id, bio) VALUES (currval('users_id_seq'), 'Bio');

  -- If nested fails, only inner rolls back
  ROLLBACK;

-- Outer continues
COMMIT;
```

### Transaction-Scoped Temporary Tables

```sql
BEGIN;

-- Temp table only exists for this transaction
CREATE TEMPORARY TABLE temp_cart (
  product_id INT,
  quantity INT
) ON COMMIT DROP; -- Auto-dropped when transaction ends

-- Use temp table
INSERT INTO temp_cart VALUES (1, 5), (2, 3);

-- Convert to real order
INSERT INTO orders (user_id, total)
SELECT 1, SUM(p.price * tc.quantity)
FROM temp_cart tc
JOIN products p ON tc.product_id = p.id;

COMMIT; -- Temp table disappears
```

---

## 🔄 TypeORM Advanced Transaction Patterns

### Transaction with Custom Isolation

```ts
@Injectable()
export class OrderService {
  constructor(private dataSource: DataSource) {}

  async processHighValueOrder(orderData: CreateOrderDto): Promise<Order> {
    // Use serializable for critical operations
    return await this.dataSource.transaction('SERIALIZABLE', async manager => {
      // Validate inventory
      for (const item of orderData.items) {
        const stock = await manager.query(`
          SELECT stock_quantity FROM products WHERE id = $1 FOR UPDATE
        `, [item.productId]);

        if (stock[0].stock_quantity < item.quantity) {
          throw new Error(`Insufficient stock for product ${item.productId}`);
        }
      }

      // Create order
      const order = await manager.save(Order, {
        userId: orderData.userId,
        totalAmount: orderData.total,
        status: 'confirmed'
      });

      // Update inventory
      for (const item of orderData.items) {
        await manager.query(`
          UPDATE products
          SET stock_quantity = stock_quantity - $1
          WHERE id = $2
        `, [item.quantity, item.productId]);
      }

      return order;
    });
  }
}
```

### Optimistic Concurrency Control

```ts
@Entity()
export class Product {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column({ default: 0 })
  version: number; // Optimistic lock

  @Version()
  @Column()
  version: number;
}

// Usage
async updateProduct(id: number, updates: Partial<Product>) {
  try {
    await this.productRepo.update(id, updates);
  } catch (error) {
    if (error.code === '23505') { // Unique violation
      throw new ConflictException('Product was modified by another user');
    }
    throw error;
  }
}
```

### Pessimistic Locking

```ts
async transferMoney(fromId: number, toId: number, amount: number) {
  return await this.dataSource.transaction(async manager => {
    // Lock accounts for update
    const fromAccount = await manager.findOne(Account, {
      where: { id: fromId },
      lock: { mode: 'pessimistic_write' }
    });

    const toAccount = await manager.findOne(Account, {
      where: { id: toId },
      lock: { mode: 'pessimistic_write' }
    });

    if (fromAccount.balance < amount) {
      throw new BadRequestException('Insufficient funds');
    }

    // Transfer
    await manager.update(Account, fromId, {
      balance: () => `balance - ${amount}`
    });

    await manager.update(Account, toId, {
      balance: () => `balance + ${amount}`
    });
  });
}
```

---

## ⚠️ Common Concurrency Issues & Solutions

### Lost Updates

**Problem:** Two transactions update the same data, one overwrites the other.

```sql
-- Transaction A: Read balance = 100
-- Transaction B: Read balance = 100
-- Transaction A: UPDATE balance = 150
-- Transaction B: UPDATE balance = 120 (overwrites A!)
```

**Solutions:**
1. **Pessimistic Locking:** `SELECT ... FOR UPDATE`
2. **Optimistic Locking:** Version columns
3. **Atomic Operations:** `UPDATE ... SET balance = balance + 10`

### Deadlocks

**Problem:** Two transactions wait for each other indefinitely.

```sql
-- Transaction A: Lock account 1, wait for account 2
-- Transaction B: Lock account 2, wait for account 1
-- DEADLOCK!
```

**Prevention:**
- Always acquire locks in the same order
- Keep transactions short
- Use timeouts
- Handle deadlock exceptions

```ts
async transferMoney(fromId: number, toId: number, amount: number) {
  // Always lock lower ID first to prevent deadlocks
  const [firstId, secondId] = fromId < toId ? [fromId, toId] : [toId, fromId];

  return await this.dataSource.transaction(async manager => {
    try {
      const firstAccount = await manager.findOne(Account, {
        where: { id: firstId },
        lock: { mode: 'pessimistic_write' }
      });

      const secondAccount = await manager.findOne(Account, {
        where: { id: secondId },
        lock: { mode: 'pessimistic_write' }
      });

      // Transfer logic...
    } catch (error) {
      if (error.code === '40P01') { // Deadlock detected
        throw new ConflictException('Transaction failed due to deadlock, please retry');
      }
      throw error;
    }
  });
}
```

---

## 🧪 Testing Isolation Levels

### Setup Test Environment

```sql
CREATE TABLE test_accounts (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  balance DECIMAL(10,2) DEFAULT 100
);

INSERT INTO test_accounts (name) VALUES ('Alice'), ('Bob');
```

### Test Read Committed

```sql
-- Terminal 1
BEGIN;
UPDATE test_accounts SET balance = 200 WHERE id = 1;

-- Terminal 2 (can see uncommitted changes in Read Committed)
SELECT balance FROM test_accounts WHERE id = 1; -- Still 100

COMMIT;

-- Terminal 2
SELECT balance FROM test_accounts WHERE id = 1; -- Now 200
```

### Test Repeatable Read

```sql
-- Terminal 1
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT balance FROM test_accounts WHERE id = 1; -- 100

-- Terminal 2
BEGIN;
UPDATE test_accounts SET balance = 300 WHERE id = 1;
COMMIT;

-- Terminal 1 (still sees old value)
SELECT balance FROM test_accounts WHERE id = 1; -- Still 100
COMMIT;
```

### Test Serializable

```sql
-- Terminal 1
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT SUM(balance) FROM test_accounts; -- 200

-- Terminal 2
BEGIN ISOLATION LEVEL SERIALIZABLE;
INSERT INTO test_accounts (name, balance) VALUES ('Charlie', 50);
COMMIT;

-- Terminal 1 (will fail)
SELECT SUM(balance) FROM test_accounts; -- Serialization failure!
COMMIT;
```

---

## 🚀 Performance Considerations

### Choosing Isolation Levels

| Use Case | Recommended Level | Reason |
|----------|------------------|---------|
| **Read-heavy analytics** | Read Committed | Fast, acceptable inconsistencies |
| **Financial transactions** | Repeatable Read | Prevents lost updates |
| **Critical operations** | Serializable | Complete isolation |
| **Simple reads** | Read Uncommitted | Maximum performance |

### Monitoring Transaction Performance

```sql
-- Active transactions
SELECT * FROM pg_stat_activity WHERE state = 'active';

-- Locks held
SELECT
  locktype,
  relation::regclass,
  mode,
  granted
FROM pg_locks
WHERE pid = pg_backend_pid();

-- Transaction ID age
SELECT txid_current(), txid_snapshot_xmin(txid_current_snapshot());
```

### Optimization Strategies

1. **Keep transactions short**
2. **Use appropriate isolation levels**
3. **Handle deadlocks gracefully**
4. **Use connection pooling**
5. **Monitor for long-running transactions**

---

## 🧱 Advanced Transaction Patterns

### Saga Pattern for Distributed Transactions

```ts
// Instead of single transaction across services
async function processOrder(orderData: CreateOrderDto) {
  const sagaId = generateSagaId();

  try {
    // Step 1: Reserve inventory
    await inventoryService.reserveItems(sagaId, orderData.items);

    // Step 2: Process payment
    await paymentService.authorizePayment(sagaId, orderData.payment);

    // Step 3: Create shipment
    await shippingService.createShipment(sagaId, orderData.shipping);

    // Step 4: Confirm order
    await orderService.confirmOrder(sagaId);

  } catch (error) {
    // Compensating actions
    await shippingService.cancelShipment(sagaId);
    await paymentService.refundPayment(sagaId);
    await inventoryService.releaseItems(sagaId);
    throw error;
  }
}
```

### Two-Phase Commit (2PC)

```ts
// Coordinator manages distributed transaction
class TransactionCoordinator {
  async executeDistributedTransaction(operations: Operation[]) {
    try {
      // Phase 1: Prepare
      for (const op of operations) {
        await op.prepare();
      }

      // Phase 2: Commit
      for (const op of operations) {
        await op.commit();
      }
    } catch (error) {
      // Rollback all
      for (const op of operations) {
        await op.rollback();
      }
    }
  }
}
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| ACID | Transaction properties | Atomicity, Consistency, Isolation, Durability |
| Isolation Levels | Concurrency control | Read Committed, Serializable |
| Dirty Read | Reading uncommitted data | Seeing changes before COMMIT |
| Deadlock | Circular waiting | Two transactions blocking each other |
| Savepoint | Partial rollback | ROLLBACK TO SAVEPOINT |
| Pessimistic Locking | Lock before access | SELECT ... FOR UPDATE |
| Optimistic Locking | Check conflicts at commit | Version columns |

---

## 🔧 Transaction Management Best Practices

### Application Level

```ts
@Injectable()
export class DatabaseService {
  constructor(private dataSource: DataSource) {}

  async executeInTransaction<T>(
    operation: (manager: EntityManager) => Promise<T>,
    isolationLevel: 'READ COMMITTED' | 'REPEATABLE READ' | 'SERIALIZABLE' = 'READ COMMITTED'
  ): Promise<T> {
    return await this.dataSource.transaction(isolationLevel, operation);
  }

  async withRetry<T>(
    operation: () => Promise<T>,
    maxRetries: number = 3
  ): Promise<T> {
    for (let attempt = 1; attempt <= maxRetries; attempt++) {
      try {
        return await operation();
      } catch (error) {
        if (attempt === maxRetries || !this.isRetryableError(error)) {
          throw error;
        }
        await this.delay(attempt * 100); // Exponential backoff
      }
    }
  }

  private isRetryableError(error: any): boolean {
    return error.code === '40001' || // Serialization failure
           error.code === '40P01';   // Deadlock detected
  }

  private delay(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}
```

### Database Level

```sql
-- Set default transaction isolation
ALTER DATABASE mydb SET default_transaction_isolation = 'read committed';

-- Monitor long-running transactions
SELECT
  pid,
  now() - xact_start as duration,
  query
FROM pg_stat_activity
WHERE state = 'active'
  AND now() - xact_start > interval '30 seconds'
ORDER BY duration DESC;
```

---

## 🧾 Summary

| Isolation Level | Use Case | Performance | Consistency |
|----------------|----------|-------------|-------------|
| Read Uncommitted | Simple reads | ⚡ Fastest | 🟥 Weakest |
| Read Committed | General use | ⚡ Fast | 🟡 Medium |
| Repeatable Read | Financial ops | 🟡 Medium | 🟢 Strong |
| Serializable | Critical ops | 🐌 Slowest | 🟢 Strongest |

---

## 🧩 Quick Interview Question

> **Q:** When would you use Serializable isolation level instead of Read Committed?

**A:** Serializable provides complete isolation and prevents all concurrency anomalies (dirty reads, non-repeatable reads, phantom reads), making it ideal for critical operations where data consistency is paramount, even at the cost of performance and potential serialization failures.
