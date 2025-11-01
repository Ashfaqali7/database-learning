## ⚡ Advanced Query Optimization

Building on Day 2's basics, today we dive **deep** into query optimization. We'll learn to analyze slow queries, understand execution plans, and apply advanced optimization techniques. The goal is to make your queries **blazingly fast** even with millions of records.

---

## 🔍 Understanding Query Execution

### The Query Processing Pipeline

1. **Parsing** → SQL syntax validation
2. **Rewriting** → Apply rules and views
3. **Planning** → Create execution plan (this is where optimization happens)
4. **Execution** → Run the plan

### The Planner's Job

PostgreSQL's **query planner** evaluates different execution strategies and picks the **fastest** one based on:
- Table statistics
- Available indexes
- Join methods
- Hardware resources

---

## 🧮 Analyzing Query Performance

### EXPLAIN — See the Plan

```sql
EXPLAIN SELECT * FROM users WHERE age > 25;
```

**Output:**
```
Seq Scan on users  (cost=0.00..15.00 rows=100 width=200)
```

### EXPLAIN ANALYZE — See Reality

```sql
EXPLAIN ANALYZE SELECT * FROM users WHERE age > 25;
```

**Output:**
```
Seq Scan on users  (cost=0.00..15.00 rows=100 width=200)
                     (actual time=0.005..0.015 rows=85 loops=1)
```

**Key Metrics:**
- **cost**: Estimated execution cost (lower = better)
- **rows**: Estimated vs actual rows returned
- **time**: Actual execution time
- **loops**: How many times operation executed

---

## 🚀 Common Scan Types & Optimization

### 1. Sequential Scan (Seq Scan)

**What it is:** Reads every row in the table.

**When it happens:** No suitable index, or query needs most rows.

**Performance:** Slow on large tables.

```sql
EXPLAIN ANALYZE SELECT * FROM users; -- Seq Scan
```

**Optimization:** Add indexes for filtered queries.

### 2. Index Scan

**What it is:** Uses index to find matching rows, then fetches from table.

**When it happens:** Index exists and is selective.

**Performance:** Fast for selective queries.

```sql
CREATE INDEX idx_users_age ON users(age);
EXPLAIN ANALYZE SELECT * FROM users WHERE age > 25; -- Index Scan
```

### 3. Index Only Scan

**What it is:** Gets data directly from index (no table lookup).

**When it happens:** Query only needs indexed columns.

**Performance:** Very fast!

```sql
EXPLAIN ANALYZE SELECT age FROM users WHERE age > 25; -- Index Only Scan
```

### 4. Bitmap Heap Scan

**What it is:** Combines multiple indexes efficiently.

**When it happens:** Multiple conditions with different indexes.

```sql
CREATE INDEX idx_users_age ON users(age);
CREATE INDEX idx_users_city ON users(city);

EXPLAIN ANALYZE
SELECT * FROM users
WHERE age > 25 AND city = 'Karachi'; -- Bitmap Heap Scan
```

---

## 🧱 Join Optimization

### Join Types & Performance

| Join Type | When to Use | Performance |
|-----------|-------------|-------------|
| **Nested Loop** | Small datasets | Good for small joins |
| **Hash Join** | Large datasets | Fast for large joins |
| **Merge Join** | Sorted data | Fastest when data sorted |

### Optimizing Joins

```sql
-- Bad: No indexes on join columns
SELECT u.name, o.amount
FROM users u
JOIN orders o ON u.id = o.user_id; -- Slow

-- Good: Index foreign keys
CREATE INDEX idx_orders_user_id ON orders(user_id);

-- Now uses efficient join
```

### Join Order Matters

```sql
-- PostgreSQL reorders automatically, but you can hint:
SELECT /*+ LEADING(u) */ u.name, o.amount
FROM users u
JOIN orders o ON u.id = o.user_id;
```

---

## ⚡ Advanced Optimization Techniques

### 1. Partial Indexes

**Index only a subset of rows** for better performance.

```sql
-- Index only active users
CREATE INDEX idx_active_users_email ON users(email) WHERE active = true;

-- Much smaller index, faster queries
SELECT * FROM users WHERE active = true AND email LIKE 'a%';
```

### 2. Covering Indexes

**Include all needed columns** in the index.

```sql
-- Bad: Index scan + table lookup
CREATE INDEX idx_users_age ON users(age);
SELECT name, age FROM users WHERE age > 25; -- Still needs table

-- Good: Covering index
CREATE INDEX idx_users_age_name ON users(age, name);
SELECT name, age FROM users WHERE age > 25; -- Index Only Scan
```

### 3. Expression Indexes

**Index computed values.**

```sql
-- Index on expression
CREATE INDEX idx_users_lower_email ON users(LOWER(email));

-- Now this query uses index
SELECT * FROM users WHERE LOWER(email) = 'ali@gmail.com';
```

### 4. Composite Indexes

**Multiple columns in one index.**

```sql
-- For queries filtering by multiple columns
CREATE INDEX idx_orders_user_status_date ON orders(user_id, status, created_at);

-- Can be used for:
SELECT * FROM orders WHERE user_id = 1;
SELECT * FROM orders WHERE user_id = 1 AND status = 'pending';
SELECT * FROM orders WHERE user_id = 1 AND status = 'pending' ORDER BY created_at;
```

---

## 🧪 Real-World Optimization Examples

### Case 1: E-commerce Product Search

**Slow Query:**
```sql
SELECT * FROM products
WHERE category = 'electronics'
  AND price BETWEEN 100 AND 500
  AND brand = 'Apple'
ORDER BY rating DESC
LIMIT 20;
```

**Optimization:**
```sql
-- Composite index for filters
CREATE INDEX idx_products_category_price_brand ON products(category, price, brand);

-- Index for sorting
CREATE INDEX idx_products_rating ON products(rating DESC);

-- Partial index for active products
CREATE INDEX idx_active_products ON products(category, price, brand, rating DESC)
WHERE active = true;
```

### Case 2: User Feed Query

**Slow Query:**
```sql
SELECT p.*, u.username
FROM posts p
JOIN users u ON p.user_id = u.id
WHERE p.user_id IN (
  SELECT following_id FROM follows WHERE follower_id = 1
)
ORDER BY p.created_at DESC
LIMIT 50;
```

**Optimization:**
```sql
-- Index for the subquery
CREATE INDEX idx_follows_follower ON follows(follower_id, following_id);

-- Covering index for posts
CREATE INDEX idx_posts_user_created ON posts(user_id, created_at DESC);

-- Index for users
CREATE INDEX idx_users_id_username ON users(id, username);
```

---

## 🔧 TypeORM Query Optimization

### 1. Using QueryBuilder Efficiently

```ts
// Good: Selective loading
const users = await userRepo
  .createQueryBuilder('user')
  .select(['user.id', 'user.name']) // Only needed columns
  .where('user.active = :active', { active: true })
  .orderBy('user.createdAt', 'DESC')
  .limit(100)
  .getMany();
```

### 2. Avoiding N+1 Queries

```ts
// Bad: N+1 problem
const users = await userRepo.find();
for (const user of users) {
  user.posts = await postRepo.find({ where: { userId: user.id } });
}

// Good: Single query with join
const users = await userRepo.find({
  relations: ['posts'],
  where: { active: true }
});
```

### 3. Using Indexes in TypeORM

```ts
@Entity()
export class Order {
  @Index(['userId', 'status'])
  @Index(['createdAt'])
  // ... columns
}
```

### 4. Query Result Caching

```ts
// Cache expensive queries
const users = await userRepo
  .createQueryBuilder('user')
  .cache(60000) // Cache for 1 minute
  .getMany();
```

---

## ⚠️ Common Optimization Mistakes

### ❌ Mistake 1: Over-Indexing

```sql
-- Bad: Index every column
CREATE INDEX idx_users_name ON users(name);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_age ON users(age);
CREATE INDEX idx_users_city ON users(city);

-- Problem: Slows inserts, wastes space
```

**Fix:** Index only columns used in WHERE, JOIN, ORDER BY.

### ❌ Mistake 2: Ignoring Index Selectivity

```sql
-- Bad: Index on low-selectivity column
CREATE INDEX idx_users_gender ON users(gender); -- Only M/F values

-- Problem: Index rarely used (full scan faster)
```

**Fix:** Index columns with high selectivity (>5% distinct values).

### ❌ Mistake 3: Wrong Index Order

```sql
-- Bad: Wrong column order
CREATE INDEX idx_orders_date_user ON orders(created_at, user_id);

-- For this query (user_id first in WHERE):
SELECT * FROM orders WHERE user_id = 1 AND created_at > '2023-01-01';
```

**Fix:** Put equality columns before range columns.

### ❌ Mistake 4: Not Updating Statistics

```sql
-- After bulk inserts/updates
ANALYZE users; -- Refresh planner statistics

-- Or for specific columns
ANALYZE users (age, city);
```

---

## 🧪 Measuring & Monitoring Performance

### 1. pg_stat_statements

```sql
-- Enable extension
CREATE EXTENSION pg_stat_statements;

-- View slow queries
SELECT query, calls, total_time, mean_time
FROM pg_stat_statements
ORDER BY mean_time DESC
LIMIT 10;
```

### 2. Query Execution Time

```sql
-- Time a query
\timing on
SELECT COUNT(*) FROM users WHERE age > 25;
```

### 3. Index Usage

```sql
-- Check index usage
SELECT schemaname, tablename, indexname, idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;
```

### 4. Table Bloat

```sql
-- Check for bloated tables
SELECT schemaname, tablename, n_dead_tup, n_live_tup
FROM pg_stat_user_tables
WHERE n_dead_tup > 0
ORDER BY n_dead_tup DESC;
```

---

## 🚀 Advanced PostgreSQL Features

### 1. Partial Indexes with WHERE

```sql
-- Index only recent orders
CREATE INDEX idx_recent_orders ON orders(created_at)
WHERE created_at > CURRENT_DATE - INTERVAL '30 days';
```

### 2. Index on JSONB

```sql
-- For JSON data
CREATE INDEX idx_products_metadata ON products USING GIN(metadata);

-- Query JSON efficiently
SELECT * FROM products WHERE metadata->>'category' = 'electronics';
```

### 3. BRIN Indexes for Large Tables

```sql
-- For time-series data
CREATE INDEX idx_logs_time ON logs USING BRIN(created_at);

-- Fast range queries on huge tables
SELECT * FROM logs WHERE created_at BETWEEN '2023-01-01' AND '2023-01-31';
```

---

## 🧠 Key Interview Concepts

| Concept | Tool | Purpose |
|---------|------|---------|
| EXPLAIN | Query analysis | See execution plan |
| Index Scan | Fast lookups | Use index to find rows |
| Seq Scan | Full table scan | When no index or low selectivity |
| Covering Index | Avoid table lookup | Include all needed columns |
| Composite Index | Multiple columns | Optimize complex WHERE clauses |
| Query Planner | Optimization | Chooses best execution strategy |

---

## 🔍 Query Optimization Checklist

- [ ] **Analyze slow queries** with EXPLAIN ANALYZE
- [ ] **Check index usage** on WHERE/JOIN columns
- [ ] **Use covering indexes** to avoid table lookups
- [ ] **Consider composite indexes** for multi-column filters
- [ ] **Update statistics** after schema changes
- [ ] **Monitor query performance** regularly
- [ ] **Avoid SELECT *** in production
- [ ] **Use LIMIT** for large result sets

---

## 🧾 Summary

| Technique | When to Use | Example |
|-----------|-------------|---------|
| Index Scan | Selective queries | WHERE id = ? |
| Covering Index | Query uses indexed columns only | SELECT id, name FROM users |
| Composite Index | Multiple WHERE conditions | WHERE user_id = ? AND status = ? |
| Partial Index | Subset of rows | WHERE active = true |
| Query Rewriting | Complex optimizations | CTEs, subqueries |

---

## 🧩 Quick Interview Question

> **Q:** How do you optimize a query that's doing a sequential scan on a large table?
> **A:** Add an index on the filtered column, ensure it's selective enough to be used, and check with EXPLAIN that the index scan is actually faster.
