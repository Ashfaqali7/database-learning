## 🧩 **1. What is a Database?**

**Answer:**
A database is an organized collection of data that allows efficient storage, retrieval, and management.
Most modern databases use SQL (Structured Query Language) to perform CRUD (Create, Read, Update, Delete) operations.

**Example:**

* MySQL, PostgreSQL → Relational Databases
* MongoDB → NoSQL Database

---

## 🗝 **2. What is a Primary Key?**

**Answer:**
A **Primary Key (PK)** uniquely identifies each record in a table.
It **cannot be NULL** and **must be unique** for every row.

**Example (SQL):**

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100)
);
```

**In TypeORM:**

```ts
@PrimaryGeneratedColumn()
id: number;
```

---

## 🔗 **3. What is a Foreign Key?**

**Answer:**
A **Foreign Key (FK)** is a field that establishes a relationship between two tables by referencing the primary key of another table.

**Example (SQL):**

```sql
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id)
);
```

**In TypeORM:**

```ts
@ManyToOne(() => User, (user) => user.orders)
user: User;
```

✅ Ensures **referential integrity** — every order must belong to a valid user.

---

## 🧠 **4. Difference between Primary Key and Foreign Key**

| Feature     | Primary Key                  | Foreign Key                         |
| ----------- | ---------------------------- | ----------------------------------- |
| Purpose     | Uniquely identifies a record | Establishes relation between tables |
| Uniqueness  | Must be unique               | Can repeat                          |
| Null Values | Not allowed                  | Allowed                             |
| Table       | Defined in same table        | References another table            |

---

## 🔄 **5. Can a Foreign Key reference something other than a Primary Key?**

**Answer:**
Usually, a foreign key references a primary key,
but it can also reference a **unique column**, as long as it’s uniquely constrained.

**Example:**

```sql
CREATE TABLE employees (
  emp_code VARCHAR(20) UNIQUE
);

CREATE TABLE payroll (
  emp_code VARCHAR(20) REFERENCES employees(emp_code)
);
```

---

## 🧱 **6. What is Normalization?**

**Answer:**
Normalization is the process of **structuring data** in a database to reduce redundancy and improve integrity.
You break a big table into smaller related tables using foreign keys.

**Goal:** Avoid duplication, make updates safe, and save space.

---

## 🧩 **7. What are Normal Forms?**

| Normal Form | Rule                                         | Example                           |
| ----------- | -------------------------------------------- | --------------------------------- |
| **1NF**     | Each column must have atomic (single) values | No multiple values in one field   |
| **2NF**     | No partial dependency on composite key       | Split composite keys              |
| **3NF**     | No transitive dependency                     | Non-key columns depend only on PK |

✅ Most production databases use **3NF**.

---

## ⚙️ **8. Example of Normalization**

**Before (Unnormalized):**

| OrderID | CustomerName | Product |
| ------- | ------------ | ------- |
| 1       | Ali          | Laptop  |
| 2       | Ali          | Mouse   |

**After (Normalized):**

**customers**

| id | name |
| -- | ---- |
| 1  | Ali  |

**orders**

| id | product | customer_id |
| -- | ------- | ----------- |
| 1  | Laptop  | 1           |
| 2  | Mouse   | 1           |

---

## 🚀 **9. What is Denormalization?**

**Answer:**
Denormalization is the process of **intentionally duplicating data** to improve **query speed** by reducing JOIN operations.

**Example:**
Instead of joining to get the customer name, store it directly in the `orders` table.

✅ Faster reads
❌ Harder updates (you must update in multiple places)

---

## ⚖️ **10. Difference between Normalization and Denormalization**

| Feature          | Normalization       | Denormalization           |
| ---------------- | ------------------- | ------------------------- |
| Goal             | Remove redundancy   | Improve read performance  |
| Data Duplication | Low                 | High                      |
| Query Speed      | Slower (uses JOINs) | Faster                    |
| Best For         | OLTP (transactions) | OLAP (analytics, caching) |

---

## 🧩 **11. What is Data Redundancy?**

**Answer:**
It’s when the same data is stored in multiple places — leading to inconsistency, wasted storage, and more maintenance.
Normalization reduces redundancy.

---

## 🧩 **12. What are Database Relationships?**

| Type             | Description                      | Example                |
| ---------------- | -------------------------------- | ---------------------- |
| **One-to-One**   | One record relates to one record | A user has one profile |
| **One-to-Many**  | One record relates to many       | A user has many orders |
| **Many-to-Many** | Many records relate to many      | Students and Courses   |

**TypeORM Examples:**

```ts
@OneToOne(() => Profile)
profile: Profile;

@OneToMany(() => Order, (order) => order.user)
orders: Order[];

@ManyToMany(() => Course)
@JoinTable()
courses: Course[];
```

---

## 🔐 **13. What is a Constraint in a Database?**

**Answer:**
A rule enforced on a column to maintain data integrity.

| Constraint  | Description                       |
| ----------- | --------------------------------- |
| PRIMARY KEY | Uniquely identifies a record      |
| FOREIGN KEY | Links tables                      |
| UNIQUE      | No duplicate values               |
| CHECK       | Ensures condition (e.g. age > 18) |
| NOT NULL    | Column cannot be empty            |

---

## 🧠 **14. What is Referential Integrity?**

**Answer:**
It ensures that a foreign key value always refers to an existing record in the parent table.

**Example:**
You can’t create an order with a `user_id` that doesn’t exist.

---

## 🧮 **15. What is a Candidate Key and Composite Key?**

* **Candidate Key:** A column (or set of columns) that can uniquely identify a record.
* **Composite Key:** A key made up of multiple columns.

**Example:**

```sql
CREATE TABLE enrollments (
  student_id INT,
  course_id INT,
  PRIMARY KEY (student_id, course_id)
);
```

---

## ⚡ **16. What are Cascading Actions in Foreign Keys?**

**Answer:**
Actions triggered when the parent record is updated or deleted.

| Action            | Description                         |
| ----------------- | ----------------------------------- |
| ON DELETE CASCADE | Deletes child rows automatically    |
| ON UPDATE CASCADE | Updates FK references automatically |

**Example (TypeORM):**

```ts
@ManyToOne(() => User, (user) => user.orders, { onDelete: 'CASCADE' })
user: User;
```

---

## 🧩 **17. What are the advantages of using Foreign Keys?**

✅ Maintain data consistency
✅ Prevent orphaned data
✅ Automatically manage relationships (cascade)
✅ Help ORM and query optimizer understand structure

---

## 🧩 **18. What is a Schema in a Database?**

**Answer:**
A schema is a logical grouping of database objects (tables, views, indexes).
It helps organize data — like folders in a file system.

---

## 🧩 **19. How do you represent relationships in ERD (Entity Relationship Diagram)?**

* **1:1 →** Straight line with single cardinality
* **1:N →** One-to-many arrow
* **M:N →** Many-to-many connector via join table

---

## 💬 **20. Real Interview Scenario**

> **Q:** Suppose you have a `users` table and an `orders` table. Each user can place many orders.
> How will you represent this relationship using TypeORM?

**Answer:**

```ts
@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @OneToMany(() => Order, (order) => order.user)
  orders: Order[];
}

@Entity()
export class Order {
  @PrimaryGeneratedColumn()
  id: number;

  @ManyToOne(() => User, (user) => user.orders)
  user: User;
}
```

---

## 🧠 Bonus: Quick MCQ Review

1️⃣ A table can have how many primary keys?
→ **One**

2️⃣ Can a foreign key be NULL?
→ **Yes**

3️⃣ What happens when you delete a parent row that has dependent children without cascade?
→ **Error**

4️⃣ Which is faster: normalized or denormalized?
→ **Denormalized (for reads)**

5️⃣ What is the main goal of normalization?
→ **Remove redundancy, ensure consistency**

## Week 2 Day 1

## 🔹 1. What is an Index in a Database?

**Answer:**
An **index** is a data structure (usually a B-Tree) that improves the speed of data retrieval operations on a table at the cost of additional space and slower writes.

**In simple terms:**
👉 Index = Like an index in a book — it helps you find data quickly without scanning the whole table.

**Example:**
```sql
CREATE INDEX idx_users_email ON users(email);
````

**In TypeORM:**

```ts
@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Index()
  @Column()
  email: string;
}
```

---

## 🔹 2. Why Do We Use Indexes?

**Answer:**
We use indexes to:

* Speed up `SELECT` queries.
* Optimize joins and filtering.
* Improve sorting and searching performance.

**Trade-off:**
Indexes make reads faster but **writes slower** (inserts, updates, deletes).

---

## 🔹 3. What Are the Types of Indexes in PostgreSQL?

| Type                                 | Description                       | Use Case                                     |
| ------------------------------------ | --------------------------------- | -------------------------------------------- |
| **B-Tree (default)**                 | Balanced tree structure           | Most general-purpose queries (`=`, `<`, `>`) |
| **Hash Index**                       | Hash table                        | Equality comparisons only (`=`)              |
| **GIN (Generalized Inverted Index)** | Indexes array, JSONB, text search | Full-text search                             |
| **GiST (Generalized Search Tree)**   | Supports ranges, geometric data   | Spatial data, range queries                  |
| **BRIN (Block Range Index)**         | Stores min/max of blocks          | Large sequential data (e.g., logs)           |

---

## 🔹 4. What Is the Difference Between a Clustered and Non-Clustered Index?

| Feature               | Clustered Index                | Non-Clustered Index                |
| --------------------- | ------------------------------ | ---------------------------------- |
| Storage               | Reorders table data physically | Keeps a separate structure         |
| One per Table         | ✅ Yes                          | ✅ Many                             |
| Speed                 | Faster for range queries       | Good for lookups                   |
| PostgreSQL Equivalent | Table’s **Primary Key**        | Normal indexes you create manually |

**In PostgreSQL:**

> The `PRIMARY KEY` automatically creates a **clustered index**.

---

## 🔹 5. What Is a Composite (Multi-Column) Index?

**Answer:**
An index that covers **multiple columns** together to optimize combined queries.

**Example:**

```sql
CREATE INDEX idx_users_city_age ON users(city, age);
```

**In TypeORM:**

```ts
@Entity()
@Index(['city', 'age'])
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  city: string;

  @Column()
  age: number;
}
```

**Query using this index:**

```sql
SELECT * FROM users WHERE city = 'Karachi' AND age = 25;
```

---

## 🔹 6. What’s the Difference Between Single-Column and Multi-Column Indexes?

| Feature          | Single-Column  | Multi-Column        |
| ---------------- | -------------- | ------------------- |
| Columns Covered  | One            | Two or more         |
| Best For         | Simple lookups | Combined conditions |
| Order Importance | ❌ No           | ✅ Yes               |
| Example          | `email`        | `(city, age)`       |

**Important:**
PostgreSQL uses a composite index **only** if the query includes the **leftmost column(s)** of the index.

Example:

```sql
CREATE INDEX idx_users_city_age ON users(city, age);
```

✅ Used for: `WHERE city = 'Lahore' AND age = 22`
❌ Not used for: `WHERE age = 22`

---

## 🔹 7. What Are the Downsides of Using Too Many Indexes?

**Answer:**

* Slower **inserts**, **updates**, and **deletes** (every index must also be updated).
* More **disk space** usage.
* Maintenance overhead (especially during bulk writes).
* Can cause suboptimal query plans if overused.

**Rule of Thumb:**
👉 Use indexes **only** on columns that are frequently used in WHERE, JOIN, or ORDER BY clauses.

---

## 🔹 8. What Is a Unique Index?

**Answer:**
A unique index ensures all values in a column (or combination of columns) are **distinct**.

**Example:**

```sql
CREATE UNIQUE INDEX idx_users_email_unique ON users(email);
```

**In TypeORM:**

```ts
@Entity()
@Index(['email'], { unique: true })
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  email: string;
}
```

**Note:**
Declaring `@Column({ unique: true })` also automatically creates a unique index.

---

## 🔹 9. How Can You Check If a Query Is Using an Index in PostgreSQL?

**Answer:**
Use the **`EXPLAIN ANALYZE`** command.

**Example:**

```sql
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'ali@gmail.com';
```

If the output shows `Index Scan`, the index is being used.
If it shows `Seq Scan`, the query is doing a **full table scan** (index not used).

---

## 🔹 10. When Should You Avoid Using Indexes?

**Avoid indexes when:**

* The table is **small** (index overhead > benefit).
* The column has **low selectivity** (many duplicate values, e.g. `gender`).
* The data is **frequently updated** (indexes slow down writes).

---

## 🔹 11. Real Example (PostgreSQL + TypeORM)

**Entity Example:**

```ts
@Entity()
@Index(['userId', 'status', 'createdAt'])
export class Order {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  userId: number;

  @Column()
  status: string;

  @Column()
  createdAt: Date;
}
```

**Optimized Query:**

```sql
SELECT * FROM orders
WHERE user_id = 5
AND status = 'delivered'
ORDER BY created_at DESC;
```

This uses the composite index for filtering and sorting — **no full scan** needed.

---

## 🔹 12. How Does Indexing Affect Joins?

**Answer:**
Indexes on the **join columns** improve performance dramatically by allowing the database to quickly match rows between tables.

**Example:**

```sql
SELECT * FROM orders
JOIN users ON orders.user_id = users.id;
```

✅ Create an index on `orders.user_id` and `users.id` for efficient joining.

---

## 🔹 13. What is a Partial Index?

**Answer:**
A partial index covers **only rows that meet a condition** — ideal for sparse data.

**Example:**

```sql
CREATE INDEX idx_active_users ON users(email) WHERE active = true;
```

✅ Faster than indexing the whole table because it only covers active users.

---

## 🔹 14. How to Drop an Index?

```sql
DROP INDEX idx_users_email;
```

In TypeORM migration:

```ts
await queryRunner.dropIndex('users', 'idx_users_email');
```

---

## 🔹 15. Quick Recap

| Concept         | Description                 | Example                 |
| --------------- | --------------------------- | ----------------------- |
| Index           | Improves query performance  | `CREATE INDEX idx_name` |
| B-Tree          | Default index type          | Most queries            |
| Composite Index | Multiple columns            | `(city, age)`           |
| Unique Index    | Prevent duplicates          | `email`                 |
| Partial Index   | Index with condition        | `WHERE active = true`   |
| Trade-off       | Faster reads, slower writes | Always balance          |

---

# 🚀 **Week 2: Intermediate Database Concepts**

## 🔹 **16. What is a Database Transaction?**

**Answer:**
A transaction is a **single unit of work** that either **succeeds completely** or **fails completely**.
It ensures data consistency and integrity.

**ACID Properties:**
- **Atomicity:** All-or-nothing
- **Consistency:** Data remains valid
- **Isolation:** Transactions don't interfere
- **Durability:** Changes persist

**Example (PostgreSQL):**
```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

---

## 🔹 **17. What is COMMIT and ROLLBACK?**

**Answer:**
- **COMMIT:** Saves all changes made in the transaction permanently.
- **ROLLBACK:** Undoes all changes made in the transaction.

**Example:**
```sql
BEGIN;
DELETE FROM users WHERE id = 1;
-- If something goes wrong
ROLLBACK;  -- User is not deleted
-- If everything is fine
COMMIT;    -- User is deleted
```

---

## 🔹 **18. What are Isolation Levels in Databases?**

**Answer:**
Isolation levels control how transactions **interact** with each other.

| Level              | Dirty Reads | Non-Repeatable | Phantom Reads |
| ------------------ | ----------- | -------------- | ------------- |
| **Read Uncommitted** | ✅ Allowed   | ✅ Allowed     | ✅ Allowed    |
| **Read Committed**   | ❌ Prevented | ✅ Allowed     | ✅ Allowed    |
| **Repeatable Read**  | ❌ Prevented | ❌ Prevented   | ✅ Allowed    |
| **Serializable**     | ❌ Prevented | ❌ Prevented   | ❌ Prevented  |

**PostgreSQL Default:** Read Committed

---

## 🔹 **19. What is a Lock in a Database?**

**Answer:**
A lock prevents other transactions from **accessing or modifying** the same data simultaneously.

**Types:**
- **Shared Lock (S):** Multiple transactions can read
- **Exclusive Lock (X):** Only one transaction can modify

**Example:**
```sql
BEGIN;
SELECT * FROM users WHERE id = 1 FOR UPDATE;  -- Exclusive lock
-- Other transactions must wait
COMMIT;
```

---

## 🔹 **20. What is a Deadlock?**

**Answer:**
A deadlock occurs when **two or more transactions** are waiting for each other to release locks, creating a circular dependency.

**Example:**
- Transaction A locks Table1, waits for Table2
- Transaction B locks Table2, waits for Table1
- **Result:** Both transactions hang forever

**Prevention:**
- Always acquire locks in the **same order**
- Use **timeout** for lock waits
- Keep transactions **short**

---

## 🔹 **21. What is a Trigger in PostgreSQL?**

**Answer:**
A trigger is a **function that automatically executes** when a specific event occurs on a table (INSERT, UPDATE, DELETE).

**Example:**
```sql
CREATE OR REPLACE FUNCTION update_timestamp()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = CURRENT_TIMESTAMP;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER set_timestamp
  BEFORE UPDATE ON users
  FOR EACH ROW
  EXECUTE FUNCTION update_timestamp();
```

---

## 🔹 **22. What is a Stored Procedure?**

**Answer:**
A stored procedure is a **precompiled collection of SQL statements** stored in the database that can be executed repeatedly.

**Advantages:**
- Faster execution
- Reduced network traffic
- Code reusability
- Security

**Example:**
```sql
CREATE OR REPLACE PROCEDURE transfer_money(
  from_account INT,
  to_account INT,
  amount DECIMAL
)
LANGUAGE plpgsql
AS $$
BEGIN
  UPDATE accounts SET balance = balance - amount WHERE id = from_account;
  UPDATE accounts SET balance = balance + amount WHERE id = to_account;
  COMMIT;
END;
$$;
```

---

## 🔹 **23. What is a View in PostgreSQL?**

**Answer:**
A view is a **virtual table** based on the result of a SELECT query.
It doesn't store data physically but provides a way to simplify complex queries.

**Example:**
```sql
CREATE VIEW active_users AS
SELECT id, name, email
FROM users
WHERE active = true;
```

---

## 🔹 **24. What is a Materialized View?**

**Answer:**
A materialized view **physically stores** the result of a query, unlike a regular view.
It's useful for expensive queries that don't change often.

**Example:**
```sql
CREATE MATERIALIZED VIEW user_stats AS
SELECT
  COUNT(*) as total_users,
  AVG(age) as avg_age,
  MAX(created_at) as latest_user
FROM users;

-- Refresh when needed
REFRESH MATERIALIZED VIEW user_stats;
```

---

## 🔹 **25. Difference between View and Materialized View**

| Feature          | View              | Materialized View     |
| ---------------- | ----------------- | --------------------- |
| Storage          | No physical data  | Stores data physically |
| Performance      | Slower (computed) | Faster (pre-computed) |
| Data Freshness   | Always up-to-date | May be stale           |
| Updates          | Automatic         | Manual refresh needed  |
| Use Case         | Simple queries    | Complex aggregations   |

---

# 🚀 **Week 3: Advanced Database Concepts**

## 🔹 **26. What is Database Partitioning?**

**Answer:**
Partitioning splits a large table into **smaller, more manageable pieces** called partitions, while maintaining the appearance of a single table.

**Types:**
- **Range Partitioning:** Based on value ranges
- **List Partitioning:** Based on discrete values
- **Hash Partitioning:** Even distribution using hash

**Example (Range):**
```sql
CREATE TABLE sales (
  id SERIAL,
  sale_date DATE,
  amount DECIMAL
) PARTITION BY RANGE (sale_date);

CREATE TABLE sales_2023 PARTITION OF sales
FOR VALUES FROM ('2023-01-01') TO ('2024-01-01');
```

---

## 🔹 **27. What is Database Sharding?**

**Answer:**
Sharding splits data across **multiple database servers** (shards).
Unlike partitioning (same server), sharding uses **different physical servers**.

**Key Concepts:**
- **Shard Key:** Column used to determine which shard data goes to
- **Rebalancing:** Redistributing data when adding/removing shards
- **Cross-shard queries:** Complex and expensive

---

## 🔹 **28. Difference between Partitioning and Sharding**

| Feature       | Partitioning          | Sharding                  |
| ------------- | --------------------- | ------------------------ |
| Scope         | Single database       | Multiple databases       |
| Performance   | Improved query perf   | Horizontal scalability   |
| Complexity    | Low                   | High                     |
| Data Location | Same server           | Different servers        |
| Query Impact  | Transparent           | May require app changes  |

---

## 🔹 **29. What is Caching in Databases?**

**Answer:**
Caching stores frequently accessed data in **fast storage** (memory/Redis) to reduce database load and improve response times.

**Types:**
- **Application Cache:** In-memory (Node.js)
- **Database Cache:** Query result cache
- **Distributed Cache:** Redis cluster

**Example (Redis with Node.js):**
```ts
const cached = await redis.get(`user:${userId}`);
if (!cached) {
  const user = await db.query('SELECT * FROM users WHERE id = $1', [userId]);
  await redis.setex(`user:${userId}`, 3600, JSON.stringify(user));
  return user;
}
return JSON.parse(cached);
```

---

## 🔹 **30. What is Cache Invalidation?**

**Answer:**
Cache invalidation removes **stale data** from cache when the underlying data changes.

**Strategies:**
- **Write-through:** Update cache immediately
- **Write-behind:** Update cache asynchronously
- **TTL (Time-to-Live):** Automatic expiration

**Example:**
```ts
// When updating user
await db.query('UPDATE users SET name = $1 WHERE id = $2', [name, userId]);
await redis.del(`user:${userId}`);  // Invalidate cache
```

---

## 🔹 **31. What are Isolation Levels in Advanced Databases?**

**Answer:**
Building on basic isolation levels, advanced databases offer more granular control:

| Level              | Performance | Consistency | Use Case              |
| ------------------ | ----------- | ----------- | -------------------- |
| **Read Uncommitted** | Fastest     | Weakest     | Rarely used          |
| **Read Committed**   | Fast        | Good        | Most applications    |
| **Repeatable Read**  | Slower      | Strong      | Financial systems    |
| **Serializable**     | Slowest     | Strongest   | Critical transactions|

**PostgreSQL Specific:**
- **Read Committed** is default
- **Serializable** uses predicate locking

---

## 🔹 **32. What is MVCC (Multi-Version Concurrency Control)?**

**Answer:**
MVCC allows multiple transactions to **read and write** simultaneously without conflicts by maintaining **multiple versions** of data.

**How it works:**
- Each transaction sees a **snapshot** of the database
- Writers create new versions instead of modifying existing data
- Old versions are cleaned up by VACUUM

**Benefits:**
- Readers never block writers
- Writers never block readers
- High concurrency

---

## 🔹 **33. What is Database Replication?**

**Answer:**
Replication copies data from a **primary database** to one or more **secondary databases** for high availability and read scaling.

**Types:**
- **Synchronous:** All replicas must confirm writes
- **Asynchronous:** Primary doesn't wait for replicas
- **Semi-synchronous:** Some replicas must confirm

**PostgreSQL Example:**
```sql
-- On primary
ALTER SYSTEM SET wal_level = replica;
ALTER SYSTEM SET max_wal_senders = 3;

-- Create replication user
CREATE USER replicator REPLICATION LOGIN ENCRYPTED PASSWORD 'password';
```

---

## 🔹 **34. What is a WAL (Write-Ahead Log)?**

**Answer:**
WAL is a **log file** that records all changes to the database before they are applied to the actual data files.

**Purpose:**
- **Crash Recovery:** Replay changes after a crash
- **Replication:** Send changes to replicas
- **Point-in-Time Recovery:** Restore to any point in time

**How it works:**
1. Write change to WAL
2. Apply change to memory
3. Flush to disk periodically

---

## 🔹 **35. What is Database Backup and Recovery?**

**Answer:**
Backup creates copies of data for disaster recovery.
Recovery restores data from backups.

**Backup Types:**
- **Logical:** SQL dump (portable)
- **Physical:** File copy (faster restore)
- **Incremental:** Only changed data

**Example (PostgreSQL):**
```bash
# Logical backup
pg_dump mydb > backup.sql

# Physical backup
pg_basebackup -D /backup -Ft -z

# Restore
pg_restore -d mydb backup.dump
```

---

# 🚀 **Week 4: Production-Ready Database Systems**

## 🔹 **36. How do you design a database for high availability?**

**Answer:**
Use a combination of:
- **Replication:** Primary + multiple replicas
- **Load Balancing:** Distribute reads across replicas
- **Automatic Failover:** Promote replica to primary when primary fails
- **Monitoring:** Health checks and alerts
- **Backups:** Regular automated backups

**Example Architecture:**
```
┌─────────────┐    ┌─────────────┐
│   Primary   │───▶│  Replica 1  │
│  (Writes)   │    │ (Reads)     │
└─────────────┘    └─────────────┘
       │                │
       └─────────────┐  │
                     ▼  ▼
              ┌─────────────┐
              │ Load Balancer │
              └─────────────┘
```

---

## 🔹 **37. What is Database Sharding at Scale?**

**Answer:**
At scale, sharding involves:
- **Consistent Hashing:** Even data distribution
- **Auto-rebalancing:** Automatic data redistribution
- **Shard Metadata:** Tracking which data is where
- **Cross-shard Queries:** Coordinating queries across shards

**Challenges:**
- Complex application logic
- Cross-shard transactions are hard
- Rebalancing requires careful planning

---

## 🔹 **38. How do you handle database migrations in production?**

**Answer:**
- **Version Control:** Keep migrations in Git
- **Backward Compatibility:** Ensure old code works with new schema
- **Zero-Downtime:** Use techniques like expand-contract
- **Rollback Plan:** Always have a way to undo
- **Testing:** Test migrations on staging first

**Example Migration:**
```ts
export class AddUserRole1640000000000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`
      ALTER TABLE users ADD COLUMN role VARCHAR(20) DEFAULT 'user';
    `);
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`
      ALTER TABLE users DROP COLUMN role;
    `);
  }
}
```

---

## 🔹 **39. What is Database Security?**

**Answer:**
Database security involves:
- **Authentication:** Verifying user identity
- **Authorization:** Controlling access permissions
- **Encryption:** Protecting data at rest and in transit
- **Auditing:** Logging all access and changes

**PostgreSQL Security Features:**
- **Roles and Permissions:** GRANT/REVOKE
- **Row-Level Security:** RLS policies
- **SSL/TLS:** Encrypted connections
- **pgAudit:** Detailed audit logging

---

## 🔹 **40. How do you optimize database performance?**

**Answer:**
1. **Indexing:** Add appropriate indexes
2. **Query Optimization:** Use EXPLAIN, avoid N+1 queries
3. **Caching:** Implement multi-level caching
4. **Connection Pooling:** Reuse connections
5. **Partitioning:** Split large tables
6. **Archiving:** Move old data to separate tables

**Monitoring Queries:**
```sql
-- Slow queries
SELECT query, total_time, calls
FROM pg_stat_statements
WHERE mean_time > 1000
ORDER BY mean_time DESC;

-- Cache hit ratio
SELECT
  sum(blks_hit) * 100 / (sum(blks_hit) + sum(blks_read)) as cache_hit_ratio
FROM pg_stat_database;
```

---

## 🔹 **41. Real-World Scenario: E-Commerce Database Design**

**Question:** Design a database for an e-commerce platform that must handle:
- 1M+ products
- 100K+ daily orders
- Real-time inventory
- Global users

**Key Considerations:**
- **Sharding:** Shard by region or user_id
- **Partitioning:** Partition orders by date
- **Caching:** Cache product data, user sessions
- **Replication:** Read replicas for product searches
- **Indexing:** Composite indexes on common queries

**Schema Highlights:**
```sql
-- Products table (sharded by category)
CREATE TABLE products (
  product_id BIGSERIAL PRIMARY KEY,
  category_id INT,
  name VARCHAR(255),
  price DECIMAL(10,2),
  inventory INT
) PARTITION BY HASH (category_id);

-- Orders table (partitioned by date)
CREATE TABLE orders (
  order_id BIGSERIAL PRIMARY KEY,
  user_id BIGINT,
  total DECIMAL(10,2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) PARTITION BY RANGE (created_at);
```

---

## 🔹 **42. Advanced Indexing Strategies**

**Question:** When should you use different index types?

**Answer:**
- **B-Tree:** Default, good for range queries (=, <, >, BETWEEN)
- **Hash:** Fast equality lookups, small indexes
- **GIN:** Arrays, full-text search, JSONB
- **GiST:** Geometric data, text search with ranking
- **BRIN:** Large tables with correlated data (logs, time-series)

**Example:**
```sql
-- GIN for product tags
CREATE INDEX idx_products_tags ON products USING GIN (tags);

-- BRIN for log timestamps
CREATE INDEX idx_logs_time ON system_logs USING BRIN (created_at);
```

---

## 🔹 **43. Database Scaling Interview Questions**

**Q1:** How would you scale a database from 1M to 1B users?

**Q2:** What's the difference between horizontal and vertical scaling?

**Q3:** How do you handle database migrations in a distributed system?

**Q4:** What are the challenges of database sharding?

**Q5:** How do you ensure data consistency across multiple database instances?

---

## 🔹 **44. Production Database Checklist**

- [ ] **Monitoring:** Query performance, connection counts, disk usage
- [ ] **Backups:** Automated daily backups with testing
- [ ] **Security:** SSL, least privilege, audit logging
- [ ] **High Availability:** Replication, failover, load balancing
- [ ] **Performance:** Proper indexing, query optimization, caching
- [ ] **Maintenance:** Regular vacuum, reindexing, updates
- [ ] **Disaster Recovery:** Tested recovery procedures, RTO/RPO defined

---

## 🔹 **45. Final Interview Tips**

**Preparation:**
- Understand your database's architecture deeply
- Practice explaining concepts with examples
- Be ready for system design questions
- Know trade-offs of different approaches

**Common Questions:**
- Design a database for [specific use case]
- Optimize a slow query
- Handle database scaling challenges
- Explain ACID properties and isolation levels
- Design for high availability and disaster recovery

**Key Takeaways:**
- **Normalization** reduces redundancy
- **Indexing** speeds up queries
- **Transactions** ensure consistency
- **Replication** provides availability
- **Partitioning/Sharding** enables scaling
- **Caching** improves performance
- **Security** protects data
- **Monitoring** prevents issues

**Remember:** Every design decision involves trade-offs. Always consider the specific requirements of your application!
