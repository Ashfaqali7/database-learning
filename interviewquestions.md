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




