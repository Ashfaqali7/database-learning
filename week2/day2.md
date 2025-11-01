## 🧩 1. What Is Query Optimization?

**Query optimization** is the process of improving the efficiency of a query — i.e., reducing the time and resources (CPU, I/O, memory) needed to execute it.

The goal is to make your SQL queries **return the same result faster** by:

* Writing efficient queries
* Using proper **indexes**
* Understanding **execution plans**
* Avoiding full table scans when unnecessary

---

## ⚙️ 2. How PostgreSQL Executes a Query

When you run a SQL query, PostgreSQL follows these steps:

1. **Parsing** → Checks SQL syntax
2. **Rewriting** → Applies rules or views
3. **Planning/Optimization** → Decides *how* to run the query
4. **Execution** → Actually runs the query and returns results

💡 The *planner* chooses between different methods (like **sequential scan**, **index scan**, **nested loop**) based on statistics about your data.

---

## 🔍 3. Understanding the Execution Plan (`EXPLAIN` & `ANALYZE`)

### 🧠 `EXPLAIN`

Shows the **query plan** PostgreSQL *thinks* it will use.

```sql
EXPLAIN SELECT * FROM users WHERE email = 'ali@gmail.com';
```

Output (example):

```
Index Scan using idx_users_email on users  (cost=0.28..8.30 rows=1 width=200)
```

### 🔬 `EXPLAIN ANALYZE`

Actually **runs the query** and shows **real runtime performance**.

```sql
EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'ali@gmail.com';
```

Output:

```
Index Scan using idx_users_email on users  (actual time=0.02..0.05 rows=1 loops=1)
```

✅ This tells you:

* Which index or scan method was used
* How long it took
* How many rows were scanned

---

## ⚡ 4. Common Scan Types (in Query Plans)

| Scan Type            | Meaning                                 | Performance                |
| -------------------- | --------------------------------------- | -------------------------- |
| **Seq Scan**         | Scans the entire table                  | ❌ Slow on large tables     |
| **Index Scan**       | Uses an index to find matching rows     | ✅ Fast                     |
| **Index Only Scan**  | Reads only index data (no table lookup) | 🚀 Very fast               |
| **Bitmap Heap Scan** | Combines multiple indexes efficiently   | ⚡ Fast on multiple filters |

---

## 🧮 5. Real Example — Optimize Step by Step

Let’s use a simple **users** table.

### Step 1 – Base Table

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(150),
  city VARCHAR(100)
);
```

Insert 1 million sample rows:

```sql
INSERT INTO users (name, email, city)
SELECT
  'User' || i,
  'user' || i || '@mail.com',
  CASE WHEN i % 2 = 0 THEN 'Karachi' ELSE 'Lahore' END
FROM generate_series(1, 1000000) AS i;
```

---

### Step 2 – Slow Query Example

```sql
EXPLAIN ANALYZE
SELECT * FROM users WHERE email = 'user999999@mail.com';
```

Output:

```
Seq Scan on users  (actual time=0.120..234.003 rows=1 loops=1)
```

❌ PostgreSQL scanned all 1 million rows — very slow.

---

### Step 3 – Create an Index

```sql
CREATE INDEX idx_users_email ON users(email);
```

Re-run:

```sql
EXPLAIN ANALYZE
SELECT * FROM users WHERE email = 'user999999@mail.com';
```

Output:

```
Index Scan using idx_users_email on users  (actual time=0.002..0.005 rows=1 loops=1)
```

✅ Now it uses the **index scan**, only scanning the relevant entry — hundreds of times faster.

---

## 💡 6. Query Optimization Techniques

### ✅ a) Select Only What You Need

Bad:

```sql
SELECT * FROM users;
```

Good:

```sql
SELECT id, name, email FROM users;
```

> Fetching unnecessary columns increases I/O and memory usage.

---

### ✅ b) Use WHERE Filters Early

PostgreSQL processes filters from left to right in the WHERE clause.

Good:

```sql
SELECT * FROM orders WHERE user_id = 5 AND status = 'delivered';
```

> Both columns can use an index if one exists.

---

### ✅ c) Avoid Functions on Indexed Columns

Bad:

```sql
SELECT * FROM users WHERE LOWER(email) = 'ali@gmail.com';
```

> `LOWER(email)` disables the index.

Good:

```sql
SELECT * FROM users WHERE email ILIKE 'ali@gmail.com';
```

---

### ✅ d) Use `LIMIT` for Pagination

Bad:

```sql
SELECT * FROM logs;
```

Good:

```sql
SELECT * FROM logs ORDER BY created_at DESC LIMIT 50;
```

---

### ✅ e) Use Proper Joins & Index Join Columns

Example:

```sql
SELECT * FROM orders
JOIN users ON orders.user_id = users.id
WHERE users.city = 'Lahore';
```

Add these indexes:

```sql
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_users_city ON users(city);
```

Now PostgreSQL will use **nested loop with index joins** — fast and efficient.

---

### ✅ f) Analyze and Vacuum

Run periodically:

```sql
ANALYZE;
VACUUM;
```

These commands refresh table statistics and clear dead tuples, helping the optimizer make better decisions.

---

## 🧱 7. TypeORM + Query Optimization Example

Let’s say we have an **Order** and **User** relationship.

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

Query:

```ts
const result = await dataSource
  .getRepository(Order)
  .createQueryBuilder('order')
  .where('order.userId = :id', { id: 5 })
  .andWhere('order.status = :status', { status: 'delivered' })
  .orderBy('order.createdAt', 'DESC')
  .limit(10)
  .getMany();
```

💡 Because of the composite index `(userId, status, createdAt)`, this query will use an **Index Scan** instead of a **Seq Scan**, improving performance drastically.

---

## 🧠 8. Key Interview Concepts

| Concept              | Meaning                               | Example                           |
| -------------------- | ------------------------------------- | --------------------------------- |
| **Seq Scan**         | Full table scan                       | No index used                     |
| **Index Scan**       | Uses index to fetch rows              | Index on `email`                  |
| **Index Only Scan**  | Fetches data from index only          | Query only uses indexed columns   |
| **Bitmap Heap Scan** | Combines multiple indexes             | `WHERE city='Karachi' AND age>25` |
| **Nested Loop Join** | Joins small + large table efficiently | `users` ↔ `orders`                |
| **Hash Join**        | Joins large datasets                  | Big analytical queries            |

---

## 🚀 9. Quick Summary

| Optimization Tip                     | Benefit                        |
| ------------------------------------ | ------------------------------ |
| Use `EXPLAIN ANALYZE`                | Understand query cost          |
| Create indexes on WHERE/JOIN columns | Faster lookups                 |
| Avoid `SELECT *`                     | Reduce I/O                     |
| Avoid functions on indexed columns   | Keep indexes usable            |
| Regular `ANALYZE` and `VACUUM`       | Maintain planner accuracy      |
| Use pagination (`LIMIT`, `OFFSET`)   | Better performance on big data |

---

## 🧩 10. PostgreSQL Visualization Tip

You can visualize plans using tools like:

* **[explain.depesz.com](https://explain.depesz.com)**
* **[explain.dalibo.com](https://explain.dalibo.com)**


