## 🗓 **Week 2 Plan – Intermediate DBMS & SQL Mastery**

### 🎯 **Goal:**

Learn *how databases actually store, retrieve, and optimize data.*
You’ll understand **indexes, relationships, joins, transactions, and query optimization** — essential for backend devs like you (Nest.js + TypeORM).

---

### 🔹 **Day 1 — Indexes**

**Topics:**

* What is an index and how it speeds up queries
* Types: B-Tree, Hash, Full-text, Composite
* Index impact on `SELECT`, `INSERT`, and `UPDATE`
* Index in PostgreSQL and how TypeORM creates it

**Practice:**

* Create single & composite indexes
* Measure performance with and without indexes
* Create index in TypeORM using decorators

  ```ts
  @Index('email_index')
  @Column()
  email: string;
  ```

---

### 🔹 **Day 2 — Joins (Relationships in SQL)**

**Topics:**

* INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL JOIN
* When to use which
* How joins relate to foreign keys
* How TypeORM handles joins (`relations`, `QueryBuilder`)

**Practice:**

* Build queries that combine `users`, `orders`, `products`
* Do same using TypeORM:

  ```ts
  const users = await userRepo
    .createQueryBuilder('user')
    .leftJoinAndSelect('user.orders', 'order')
    .getMany();
  ```

---

### 🔹 **Day 3 — Transactions**

**Topics:**

* What are transactions
* ACID properties (Atomicity, Consistency, Isolation, Durability)
* COMMIT, ROLLBACK
* Nest.js & TypeORM transaction manager

**Practice:**

* Example: When transferring money, debit one user and credit another atomically.

  ```ts
  await dataSource.transaction(async manager => {
    await manager.decrement(User, { id: senderId }, 'balance', amount);
    await manager.increment(User, { id: receiverId }, 'balance', amount);
  });
  ```

---

### 🔹 **Day 4 — Query Optimization**

**Topics:**

* How PostgreSQL executes queries (execution plan)
* Use `EXPLAIN ANALYZE`
* Optimize queries with indexes, normalization, and limit clauses
* Avoid N+1 problem in TypeORM

**Practice:**

* Analyze slow query
* Compare performance before/after optimization
* Apply pagination and `select` optimization

---

### 🔹 **Day 5 — Advanced Constraints & Relationships**

**Topics:**

* Unique, Check, Default, and Not Null constraints
* One-to-One, One-to-Many, Many-to-Many relationships
* Cascade delete/update behavior
* TypeORM decorators for relations

**Practice:**

* Implement all three relationships in TypeORM
* Create cascade delete example

---

### 🔹 **Day 6 — Views, Materialized Views, and Stored Procedures**

**Topics:**

* What are views & materialized views
* Pros and cons
* Using TypeORM to query views
* When to use stored procedures or functions

**Practice:**

* Create a SQL view for top customers
* Query it through TypeORM

---

### 🔹 **Day 7 — Project Challenge**

**Mini-project:**
Create a **Banking or E-Commerce System Schema**
Requirements:

* Users, Accounts, Transactions, Products, Orders
* Use relationships, indexes, and constraints
* Write a few optimized queries (with joins)

---

## 🔧 By End of Week 2, You’ll:

✅ Understand **how and why queries are fast or slow**
✅ Know **how to use indexes and joins properly**
✅ Be confident using **transactions** in Nest.js
✅ Be able to **design a performant schema**
✅ Use **TypeORM effectively for advanced DB tasks**

---
