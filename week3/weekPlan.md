## 🗓 **Week 3 Plan – Advanced DBMS & Data Integrity**

### 🎯 **Goal:**

Master **data reliability, consistency, and advanced PostgreSQL features.**
This week focuses on **transactions, locking, triggers, stored procedures, and database scaling** — preparing you for real-world production-level backend systems in **Nest.js + TypeORM**.

---

### 🔹 **Day 1 — Advanced Transactions & Isolation Levels**

**Topics:**

* Deep dive into transaction lifecycle
* Isolation levels: READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE
* Concurrency problems: Dirty Read, Non-Repeatable Read, Phantom Read
* TypeORM transaction best practices

**Practice:**

* Demonstrate a dirty read and fix it using isolation level
* Perform a nested transaction using TypeORM

  ```ts
  await dataSource.transaction('SERIALIZABLE', async manager => {
    await manager.update(User, { id: 1 }, { balance: 500 });
    await manager.update(User, { id: 2 }, { balance: 1500 });
  });
  ```

---

### 🔹 **Day 2 — Locks & Deadlocks**

**Topics:**

* Row-level, Table-level, Advisory locks
* Shared vs Exclusive locks
* How deadlocks occur
* Detecting and preventing deadlocks in PostgreSQL

**Practice:**

* Simulate concurrent updates causing deadlock
* Use PostgreSQL advisory locks
* Handle locks gracefully in Nest.js

  ```ts
  await dataSource.query('SELECT pg_advisory_lock(1234)');
  // critical operation
  await dataSource.query('SELECT pg_advisory_unlock(1234)');
  ```

---

### 🔹 **Day 3 — Triggers & Stored Procedures**

**Topics:**

* What are triggers and when to use them
* AFTER INSERT, BEFORE UPDATE triggers
* Writing stored procedures in PostgreSQL
* How to invoke them from TypeORM

**Practice:**

* Create trigger to log every update in `users_audit` table
* Create a stored procedure to update stock after new order

  ```sql
  CREATE OR REPLACE FUNCTION update_stock()
  RETURNS TRIGGER AS $$
  BEGIN
    UPDATE products SET stock = stock - NEW.quantity WHERE id = NEW.product_id;
    RETURN NEW;
  END;
  $$ LANGUAGE plpgsql;
  ```

---

### 🔹 **Day 4 — Caching & Query Performance (Redis + PostgreSQL)**

**Topics:**

* Why caching matters
* Types: in-memory (Redis), query results, computed values
* How Redis improves read-heavy workloads
* Integrating Redis in Nest.js with TypeORM

**Practice:**

* Cache frequently accessed user data
* Benchmark performance with and without caching

  ```ts
  const cachedUser = await redis.get(`user:${id}`);
  if (cachedUser) return JSON.parse(cachedUser);

  const user = await this.userRepo.findOneBy({ id });
  await redis.set(`user:${id}`, JSON.stringify(user));
  ```

---

### 🔹 **Day 5 — Database Partitioning & Sharding**

**Topics:**

* Vertical vs Horizontal Partitioning
* Range, List, and Hash Partitioning in PostgreSQL
* Why and when to shard your database
* Handling large-scale data in distributed systems

**Practice:**

* Create partitioned table for `orders` by month
* Query from specific partitions using SQL

  ```sql
  CREATE TABLE orders_2025_01 PARTITION OF orders
  FOR VALUES FROM ('2025-01-01') TO ('2025-02-01');
  ```

---

### 🔹 **Day 6 — Backup, Restore, and Migrations**

**Topics:**

* Backup strategies (logical vs physical)
* Using `pg_dump` and `pg_restore`
* TypeORM migrations — generating and running safely
* Database versioning best practices

**Practice:**

* Create a new migration with TypeORM CLI
* Backup a database and restore it locally

  ```bash
  pg_dump -U postgres mydb > backup.sql
  psql -U postgres -d newdb -f backup.sql
  ```

---

### 🔹 **Day 7 — Project Challenge: Data Reliability System**

**Mini-project:**
Design and implement a **Financial Transactions System** ensuring data integrity and reliability.

**Requirements:**

* Use transactions and isolation levels
* Implement audit logging using triggers
* Integrate Redis caching for read-heavy queries
* Demonstrate backup + restore
* Show partitioning for large transaction tables

---

## 🔧 By End of Week 3, You’ll:

✅ Understand **how databases maintain data consistency under concurrency**
✅ Be able to **detect and fix deadlocks**
✅ Use **triggers and stored procedures** for automation
✅ Implement **caching, partitioning, and backups** for real systems
✅ Be confident managing **production-grade databases with TypeORM + Nest.js**
