## 🧠 What Is an Index?

An **index** in a database is like an *index in a book*.
Instead of scanning every page (record), the DB looks up the index to jump directly to the required data.

Without an index → the DB does a **full table scan** (checks every row).
With an index → it goes straight to the matching rows, **making reads faster**.

---

## ⚙️ How Indexes Work (Simple Example)

Let’s say you have 1 million users in your `users` table:

```sql
SELECT * FROM users WHERE email = 'ali@gmail.com';
```

Without an index:

* PostgreSQL checks every row (slow).

With an index on `email`:

* PostgreSQL uses a **B-Tree** to find the row directly (fast).

💡 Indexes are stored separately from your table — they hold **key → row pointer** mappings.

---

## 🔹 Common Index Types in PostgreSQL

| Type                                 | Description                                  | Example Use                                   |
| ------------------------------------ | -------------------------------------------- | --------------------------------------------- |
| **B-Tree (default)**                 | Balanced tree for equality and range queries | Most common (`WHERE email = ?` or `age > 30`) |
| **Hash Index**                       | Fast for equality checks only                | `WHERE token = ?`                             |
| **GIN (Generalized Inverted Index)** | For array, JSONB, full-text search           | `WHERE tags @> ['nodejs']`                    |
| **GiST (Generalized Search Tree)**   | For geometric or full-text data              | Location search                               |
| **BRIN (Block Range Index)**         | For very large sequential data               | Logs or timestamps                            |

---

## 🔍 Creating Indexes (SQL Way)

```sql
CREATE INDEX idx_user_email ON users(email);
```

Composite (multi-column) index:

```sql
CREATE INDEX idx_user_name_email ON users(name, email);
```

Unique index (no duplicates):

```sql
CREATE UNIQUE INDEX unique_user_email ON users(email);
```

Delete an index:

```sql
DROP INDEX idx_user_email;
```

---

## 🧱 How Indexes Affect Performance

| Operation  | Effect                                      |
| ---------- | ------------------------------------------- |
| **SELECT** | ⚡ Much faster when filtering/sorting        |
| **INSERT** | ⏳ Slightly slower (must update index too)   |
| **UPDATE** | ⏳ Slightly slower if indexed column changes |
| **DELETE** | ⚙️ Slight overhead (index cleanup)          |

✅ **Rule:** Use indexes for *columns you search, sort, or join on frequently.*

❌ Don’t over-index — each index takes storage and slows writes.

---

## 🧮 Internal Example: Why Indexes Matter

Let’s say:

* You have 1 million users
* You search by `email` often

### Without index:

Postgres checks **1,000,000 rows**

### With index:

It goes through the **B-Tree (log₂(1,000,000) ≈ 20 comparisons)**

🚀 That’s ~50,000× faster in large datasets.

---

## 🧰 Implementing Indexes in Nest.js + TypeORM

Let’s do it properly 👇

### 1. **Entity with Index Decorator**

```ts
import { Entity, Column, PrimaryGeneratedColumn, Index } from 'typeorm';

@Entity()
@Index(['firstName', 'lastName']) // composite index
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Index({ unique: true }) // unique single index
  @Column()
  email: string;

  @Column()
  firstName: string;

  @Column()
  lastName: string;
}
```

This creates SQL like:

```sql
CREATE UNIQUE INDEX "IDX_user_email" ON "user" ("email");
CREATE INDEX "IDX_user_firstName_lastName" ON "user" ("firstName", "lastName");
```

---

### 2. **Manually Creating Indexes via Migration**

If you prefer to control indexes in migrations:

```ts
import { MigrationInterface, QueryRunner } from "typeorm";

export class AddUserIndexes1700000000000 implements MigrationInterface {
  async up(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`CREATE INDEX "IDX_user_email" ON "user" ("email")`);
  }

  async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`DROP INDEX "IDX_user_email"`);
  }
}
```

Then run:

```bash
npm run typeorm migration:run
```

---

## 🧪 3. Checking Index Usage

You can check if Postgres is using your index:

```sql
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'ali@gmail.com';
```

If you see `Index Scan`, it’s working ✅
If you see `Seq Scan`, Postgres is doing a slow full scan ❌

---

## 🧩 4. Real Example: E-commerce Optimization

### Case:

You frequently query:

```sql
SELECT * FROM orders WHERE user_id = 5 ORDER BY created_at DESC LIMIT 10;
```

So add index:

```sql
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at DESC);
```

In TypeORM:

```ts
@Entity()
@Index(['userId', 'createdAt'])
export class Order {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  userId: number;

  @Column()
  createdAt: Date;
}
```

Now fetching latest orders per user becomes **blazingly fast** ⚡

---

## ⚠️ 5. When *Not* to Use Indexes

Avoid indexes when:

* The table is **small** (Postgres can scan it faster).
* The column has **low cardinality** (few distinct values, e.g., `isActive` true/false).
* You **frequently update** indexed columns.
* You **don’t query** that column directly.

Example:
Don’t index `gender` or `status` (true/false) — 50% of rows will still be scanned.

---

## 🔍 6. Partial Indexes (Bonus)

You can index **only a subset** of rows to save space:

```sql
CREATE INDEX idx_active_users ON users(email) WHERE is_active = true;
```

This is great for large datasets where you only query active items.

---

## 🧾 Summary

| Concept         | Meaning                               |
| --------------- | ------------------------------------- |
| **Index**       | Data structure that speeds up lookups |
| **Common Type** | B-Tree (default), Hash, GIN, GiST     |
| **When to Use** | Frequent filters, sorts, joins        |
| **Tradeoff**    | Slower writes, more storage           |
| **TypeORM**     | Use `@Index()` decorator              |
| **Check Usage** | `EXPLAIN ANALYZE` in PostgreSQL       |

---

## 🧠 Quick Interview Tip

> **Q:** What happens when you index a column with many duplicate values?
> **A:** The index becomes less selective, so the database may ignore it and do a full scan instead.

