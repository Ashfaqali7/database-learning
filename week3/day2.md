## 🔐 Locks & Deadlocks in PostgreSQL

Understanding database locks is essential for building concurrent applications. Locks prevent conflicts when multiple users access the same data simultaneously, but improper locking can cause deadlocks and performance issues. Today we explore PostgreSQL's locking mechanisms and how to handle them effectively.

---

## 🧮 PostgreSQL Lock Types

### Table-Level Locks

| Lock Mode | Description | Conflicts With |
|-----------|-------------|----------------|
| **ACCESS SHARE** | Read-only operations | ACCESS EXCLUSIVE |
| **ROW SHARE** | SELECT FOR SHARE | EXCLUSIVE, ACCESS EXCLUSIVE |
| **ROW EXCLUSIVE** | INSERT, UPDATE, DELETE | SHARE, SHARE ROW EXCLUSIVE, EXCLUSIVE, ACCESS EXCLUSIVE |
| **SHARE UPDATE EXCLUSIVE** | VACUUM, CREATE INDEX CONCURRENTLY | SHARE UPDATE EXCLUSIVE, SHARE, SHARE ROW EXCLUSIVE, EXCLUSIVE, ACCESS EXCLUSIVE |
| **SHARE** | CREATE INDEX | ROW EXCLUSIVE, SHARE UPDATE EXCLUSIVE, SHARE ROW EXCLUSIVE, EXCLUSIVE, ACCESS EXCLUSIVE |
| **SHARE ROW EXCLUSIVE** | Like EXCLUSIVE but allows ROW EXCLUSIVE | SHARE, SHARE ROW EXCLUSIVE, EXCLUSIVE, ACCESS EXCLUSIVE |
| **EXCLUSIVE** | UPDATE of table | SHARE ROW EXCLUSIVE, SHARE UPDATE EXCLUSIVE, SHARE, ROW EXCLUSIVE, ROW SHARE, ACCESS SHARE |
| **ACCESS EXCLUSIVE** | ALTER TABLE, DROP TABLE | All other modes |

### Row-Level Locks

| Lock Mode | SQL Command | Description |
|-----------|-------------|-------------|
| **FOR UPDATE** | SELECT ... FOR UPDATE | Exclusive lock, blocks reads/writes |
| **FOR NO KEY UPDATE** | SELECT ... FOR NO KEY UPDATE | Allows updates to non-key columns |
| **FOR SHARE** | SELECT ... FOR SHARE | Shared lock, allows other shared locks |
| **FOR KEY SHARE** | SELECT ... FOR KEY SHARE | Allows updates to non-key columns |

---

## 🔍 Lock Monitoring & Analysis

### View Current Locks

```sql
-- All locks in the system
SELECT
  locktype,
  relation::regclass as table_name,
  mode,
  granted,
  pid,
  usename
FROM pg_locks l
JOIN pg_stat_activity a ON l.pid = a.pid
WHERE relation IS NOT NULL
ORDER BY relation;

-- Locks held by current session
SELECT * FROM pg_locks WHERE pid = pg_backend_pid();
```

### Lock Wait Analysis

```sql
-- Sessions waiting for locks
SELECT
  w.pid as waiting_pid,
  w.usename as waiting_user,
  w.query as waiting_query,
  l.pid as holding_pid,
  l.usename as holding_user,
  l.query as holding_query
FROM pg_stat_activity w
JOIN pg_locks wl ON w.pid = wl.pid AND wl.granted = false
JOIN pg_locks hl ON wl.relation = hl.relation AND hl.granted = true
JOIN pg_stat_activity l ON hl.pid = l.pid;
```

### Lock Statistics

```sql
-- Lock wait statistics
SELECT
  schemaname,
  tablename,
  mode,
  granted,
  count(*) as lock_count
FROM pg_locks l
JOIN pg_stat_user_tables t ON l.relation = t.relid
GROUP BY schemaname, tablename, mode, granted
ORDER BY lock_count DESC;
```

---

## ⚠️ Deadlock Detection & Prevention

### What is a Deadlock?

A deadlock occurs when two or more transactions are waiting for each other to release locks, creating a circular dependency.

**Example:**
```
Transaction A: Locks Table 1, waits for Table 2
Transaction B: Locks Table 2, waits for Table 1
Result: Both transactions hang indefinitely
```

### PostgreSQL Deadlock Detection

PostgreSQL automatically detects deadlocks and terminates one transaction with an error:

```
ERROR:  deadlock detected
DETAIL:  Process 1234 waits for ShareLock on transaction 5678; blocked by process 5678.
Process 5678 waits for ShareLock on transaction 1234; blocked by process 1234.
HINT:  See server log for query details.
CONTEXT:  while updating tuple (0,1) in relation "accounts"
```

### Deadlock Prevention Strategies

#### 1. Consistent Lock Ordering

```ts
// Always acquire locks in the same order
async transferMoney(fromId: number, toId: number, amount: number) {
  // Sort IDs to ensure consistent ordering
  const [firstId, secondId] = fromId < toId ? [fromId, toId] : [toId, fromId];

  return await this.dataSource.transaction(async manager => {
    const firstAccount = await manager.findOne(Account, {
      where: { id: firstId },
      lock: { mode: 'pessimistic_write' }
    });

    const secondAccount = await manager.findOne(Account, {
      where: { id: secondId },
      lock: { mode: 'pessimistic_write' }
    });

    // Transfer logic...
  });
}
```

#### 2. Minimize Lock Duration

```ts
// Bad: Hold locks during slow operations
await this.dataSource.transaction(async manager => {
  const account = await manager.findOne(Account, {
    where: { id: 1 },
    lock: { mode: 'pessimistic_write' }
  });

  // Slow operation holds lock
  await this.sendEmail(account.email); // DON'T DO THIS

  await manager.update(Account, { id: 1 }, { balance: 100 });
});

// Good: Release locks before slow operations
await this.dataSource.transaction(async manager => {
  const account = await manager.findOne(Account, { where: { id: 1 } });
  await manager.update(Account, { id: 1 }, { balance: 100 });
});

// Send email after transaction
await this.sendEmail(account.email);
```

#### 3. Use Appropriate Lock Modes

```sql
-- Use FOR SHARE for read operations that need consistency
SELECT * FROM products WHERE id = 1 FOR SHARE;

-- Use FOR UPDATE only when you actually need to update
SELECT * FROM accounts WHERE id = 1 FOR UPDATE;
```

---

## 🧱 Advanced Locking Patterns

### Optimistic vs Pessimistic Locking

#### Optimistic Locking (Version-based)

```ts
@Entity()
export class Product {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Version()
  @Column({ default: 0 })
  version: number;
}

// Usage
async updateProduct(id: number, updates: Partial<Product>, expectedVersion: number) {
  const result = await this.productRepo.update(
    { id, version: expectedVersion },
    { ...updates, version: expectedVersion + 1 }
  );

  if (result.affected === 0) {
    throw new ConflictException('Product was modified by another user');
  }
}
```

#### Pessimistic Locking (Lock-based)

```ts
async updateProductWithLock(id: number, updates: Partial<Product>) {
  return await this.dataSource.transaction(async manager => {
    // Lock the row
    const product = await manager.findOne(Product, {
      where: { id },
      lock: { mode: 'pessimistic_write' }
    });

    // Update safely
    await manager.update(Product, { id }, updates);
  });
}
```

### Advisory Locks

Application-level locks for coordinating between processes:

```sql
-- Acquire advisory lock
SELECT pg_advisory_lock(12345);

-- Do work...

-- Release lock
SELECT pg_advisory_unlock(12345);
```

```ts
// In application
async performExclusiveOperation() {
  await this.dataSource.query('SELECT pg_advisory_lock(12345)');

  try {
    // Exclusive operation
    await this.doSomethingExclusive();
  } finally {
    await this.dataSource.query('SELECT pg_advisory_unlock(12345)');
  }
}
```

---

## 🔄 Lock Escalation & Management

### Lock Escalation in PostgreSQL

PostgreSQL doesn't escalate row locks to table locks (unlike some databases), but you can monitor when many row locks might indicate a problem:

```sql
-- Check for sessions with many locks
SELECT
  pid,
  usename,
  count(*) as lock_count
FROM pg_locks l
JOIN pg_stat_activity a ON l.pid = a.pid
WHERE l.granted = true
GROUP BY pid, usename
HAVING count(*) > 100
ORDER BY lock_count DESC;
```

### Lock Timeout

Set timeouts to prevent indefinite waiting:

```sql
-- Set lock timeout (in milliseconds)
SET lock_timeout = '5000'; -- 5 seconds

-- In application
SET LOCAL lock_timeout = '10000'; -- 10 seconds for this transaction
```

### Lock Monitoring Dashboard

```sql
-- Comprehensive lock monitoring
CREATE VIEW lock_monitor AS
SELECT
  l.pid,
  a.usename,
  a.client_addr,
  a.query_start,
  now() - a.query_start as duration,
  l.locktype,
  l.mode,
  l.granted,
  l.relation::regclass as table_name
FROM pg_locks l
LEFT JOIN pg_stat_activity a ON l.pid = a.pid
WHERE l.relation IS NOT NULL
ORDER BY a.query_start;

-- Usage
SELECT * FROM lock_monitor WHERE duration > interval '30 seconds';
```

---

## 🧪 Testing Locks & Deadlocks

### Setup Test Environment

```sql
CREATE TABLE test_accounts (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  balance DECIMAL(10,2) DEFAULT 1000
);

INSERT INTO test_accounts (name) VALUES ('Alice'), ('Bob'), ('Charlie');
```

### Simulate Deadlock

```sql
-- Terminal 1
BEGIN;
UPDATE test_accounts SET balance = 1100 WHERE id = 1;

-- Terminal 2
BEGIN;
UPDATE test_accounts SET balance = 1200 WHERE id = 2;

-- Terminal 1 (tries to lock account 2)
UPDATE test_accounts SET balance = 1050 WHERE id = 2; -- Waits for Terminal 2

-- Terminal 2 (tries to lock account 1 - DEADLOCK!)
UPDATE test_accounts SET balance = 1150 WHERE id = 1; -- Deadlock detected
```

### Test Lock Timeout

```sql
-- Terminal 1
BEGIN;
SELECT * FROM test_accounts WHERE id = 1 FOR UPDATE;

-- Terminal 2 (will timeout after 5 seconds)
SET lock_timeout = '5000';
SELECT * FROM test_accounts WHERE id = 1 FOR UPDATE; -- Will fail with lock timeout
```

### Test Advisory Locks

```sql
-- Session 1
SELECT pg_advisory_lock(12345); -- Acquires lock

-- Session 2
SELECT pg_advisory_lock(12345); -- Blocks until Session 1 releases

-- Session 1
SELECT pg_advisory_unlock(12345); -- Session 2 now gets the lock
```

---

## 🚀 Performance Optimization

### Lock-Aware Query Design

```sql
-- Use NOWAIT to fail immediately instead of waiting
SELECT * FROM products WHERE id = 1 FOR UPDATE NOWAIT;

-- Use SKIP LOCKED to skip locked rows
SELECT * FROM queue_table
WHERE status = 'pending'
FOR UPDATE SKIP LOCKED
LIMIT 10;
```

### Index Impact on Locking

```sql
-- Without index: table lock
UPDATE products SET price = price * 1.1 WHERE category = 'electronics';

-- With index: only relevant rows locked
CREATE INDEX idx_products_category ON products(category);
UPDATE products SET price = price * 1.1 WHERE category = 'electronics';
```

### Connection Pool Configuration

```ts
// Configure connection pool for lock-heavy applications
{
  type: 'postgres',
  // ... other config
  extra: {
    max: 20,        // Maximum connections
    min: 5,         // Minimum connections
    acquireTimeoutMillis: 60000,
    idleTimeoutMillis: 30000,
    // Important for locks
    allowExitOnIdle: true
  }
}
```

---

## 🧱 Lock Management Best Practices

### Application-Level Strategies

```ts
@Injectable()
export class LockService {
  constructor(private dataSource: DataSource) {}

  async withLock<T>(
    lockId: number,
    operation: () => Promise<T>,
    timeoutMs: number = 30000
  ): Promise<T> {
    // Try to acquire advisory lock
    const lockResult = await this.dataSource.query(
      'SELECT pg_try_advisory_lock($1)',
      [lockId]
    );

    if (!lockResult[0].pg_try_advisory_lock) {
      throw new ConflictException('Resource is locked by another process');
    }

    try {
      // Set timeout for the operation
      await this.dataSource.query(`SET LOCAL lock_timeout = ${timeoutMs}`);

      return await operation();
    } finally {
      // Always release the lock
      await this.dataSource.query('SELECT pg_advisory_unlock($1)', [lockId]);
    }
  }
}

// Usage
await this.lockService.withLock(
  userId,
  async () => {
    // Critical section - only one process can execute this per user
    await this.updateUserBalance(userId, amount);
  }
);
```

### Database-Level Monitoring

```sql
-- Create monitoring function
CREATE OR REPLACE FUNCTION check_lock_contention()
RETURNS TABLE (
  waiting_pid int,
  waiting_query text,
  holding_pid int,
  holding_query text,
  duration interval
) AS $$
BEGIN
  RETURN QUERY
  SELECT
    w.pid,
    w.query,
    h.pid,
    h.query,
    now() - w.query_start
  FROM pg_stat_activity w
  JOIN pg_locks wl ON w.pid = wl.pid AND wl.granted = false
  JOIN pg_locks hl ON wl.relation = hl.relation AND hl.granted = true
  JOIN pg_stat_activity h ON hl.pid = h.pid
  WHERE w.state = 'active'
    AND now() - w.query_start > interval '10 seconds';
END;
$$ LANGUAGE plpgsql;

-- Usage
SELECT * FROM check_lock_contention();
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Deadlock | Circular lock dependency | Two transactions waiting for each other |
| Lock Escalation | Row locks become table locks | PostgreSQL doesn't escalate |
| Advisory Locks | Application-level coordination | pg_advisory_lock() |
| Lock Timeout | Maximum wait time for locks | SET lock_timeout |
| NOWAIT | Fail immediately if locked | SELECT ... FOR UPDATE NOWAIT |
| SKIP LOCKED | Skip locked rows | SELECT ... FOR UPDATE SKIP LOCKED |

---

## 🔧 Lock Troubleshooting

### Common Lock Issues

1. **Long-running transactions**
   - Solution: Keep transactions short, monitor with `pg_stat_activity`

2. **Lock contention on hot tables**
   - Solution: Use queue tables, batch operations

3. **Deadlock-prone applications**
   - Solution: Consistent lock ordering, retry logic

4. **Connection pool exhaustion**
   - Solution: Increase pool size, reduce connection lifetime

### Lock Analysis Queries

```sql
-- Find blocking queries
SELECT
  blocked.pid as blocked_pid,
  blocked.query as blocked_query,
  blocking.pid as blocking_pid,
  blocking.query as blocking_query
FROM pg_stat_activity blocked
JOIN pg_locks blocked_locks ON blocked.pid = blocked_locks.pid
JOIN pg_locks blocking_locks ON blocked_locks.relation = blocking_locks.relation
JOIN pg_stat_activity blocking ON blocking.pid = blocking_locks.pid
WHERE blocked_locks.granted = false
  AND blocking_locks.granted = true;

-- Lock wait statistics
SELECT
  mode,
  count(*) as count,
  avg(extract(epoch from (now() - query_start))) as avg_wait_seconds
FROM pg_stat_activity a
JOIN pg_locks l ON a.pid = l.pid
WHERE l.granted = false
GROUP BY mode
ORDER BY count DESC;
```

---

## 🧾 Summary

| Lock Type | Use Case | Performance Impact | Deadlock Risk |
|-----------|----------|-------------------|---------------|
| **Table Locks** | DDL operations | High (blocks table) | Low |
| **Row Locks** | DML operations | Low (blocks rows) | Medium |
| **Advisory Locks** | Application coordination | Low | Low (if used properly) |
| **Optimistic Locks** | High concurrency | Medium | None |
| **Pessimistic Locks** | Critical sections | High | High |

---

## 🧩 Quick Interview Question

> **Q:** How do you prevent deadlocks in a database application?

**A:** Use consistent lock ordering (always acquire locks in the same sequence), keep transactions short, use appropriate lock modes, implement retry logic for deadlock victims, and monitor for lock contention patterns.
