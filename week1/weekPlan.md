## 🗓 **Week 1 Plan – Database Fundamentals & Data Modeling**

### 🎯 **Goal:**
Understand *how databases are structured and how data integrity is maintained.*  
You’ll master **keys, relationships, normalization, and constraints**, laying a solid foundation for any backend system built with **Nest.js + TypeORM**.

---

### 🔹 **Day 1 — Primary & Foreign Keys + Normalization**

**Topics:**

* What are Primary Keys (PK) and Foreign Keys (FK)
* Difference between PK and FK
* Benefits of Foreign Keys (data integrity, relationships)
* Normalization vs. Denormalization — when and why
* TypeORM examples with PostgreSQL

**Practice:**

* Create two tables (`users`, `posts`) with a 1–Many relationship  
* Add Foreign Key constraint manually and via TypeORM decorator  

```ts
@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @OneToMany(() => Post, post => post.user)
  posts: Post[];
}

@Entity()
export class Post {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  title: string;

  @ManyToOne(() => User, user => user.posts)
  user: User;
}
````

---

### 🔹 **Day 2 — Data Relationships**

**Topics:**

* Types of relationships:

  * One-to-One
  * One-to-Many / Many-to-One
  * Many-to-Many
  * Self Join
* Real-world examples (Users → Profiles, Orders → Products)
* Relationship mapping in TypeORM

**Practice:**

* Create all three types of relationships using TypeORM decorators
* Use `relations` and `QueryBuilder` to fetch nested data

```ts
const users = await userRepo.find({ relations: ['posts'] });
```

---

### 🔹 **Day 3 — Database Constraints**

**Topics:**

* Types of constraints:

  * `NOT NULL`
  * `UNIQUE`
  * `CHECK`
  * `DEFAULT`
  * `PRIMARY KEY`, `FOREIGN KEY`
* How constraints enforce data integrity
* Cascade rules (`ON DELETE CASCADE`, `ON UPDATE CASCADE`)
* Implementing constraints in TypeORM

**Practice:**

* Add validation constraints to `users` and `posts` tables
* Implement cascade delete behavior

```ts
@OneToMany(() => Post, post => post.user, { cascade: true })
posts: Post[];
```

---

### 🔹 **Day 4 — Basic SQL Operations**

**Topics:**

* `SELECT`, `INSERT`, `UPDATE`, `DELETE`
* `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`
* Aggregate functions: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`
* Basic joins and subqueries

**Practice:**

* Write 5 SQL queries using real-world conditions
* Perform same operations using TypeORM QueryBuilder

```ts
const activeUsers = await userRepo
  .createQueryBuilder('user')
  .where('user.isActive = :isActive', { isActive: true })
  .orderBy('user.createdAt', 'DESC')
  .getMany();
```

---

### 🔹 **Day 5 — Entity Relationships in Depth**

**Topics:**

* Deep dive into relational mapping using TypeORM:

  * `@OneToOne`, `@OneToMany`, `@ManyToMany`
* Eager vs Lazy Loading
* Bidirectional vs Unidirectional relations
* Circular dependency handling

**Practice:**

* Implement `User → Profile (1:1)`
* Implement `User → Orders (1:N)`
* Implement `Order → Product (M:N)`

---

### 🔹 **Day 6 — Database Design & ER Diagrams**

**Topics:**

* What is an ER Diagram (Entity Relationship Diagram)
* How to model tables, attributes, and relations
* Converting ERD into TypeORM entities
* Best practices in schema design

**Practice:**

* Design ERD for a Blogging or E-commerce system
* Implement schema in TypeORM entities

---

### 🔹 **Day 7 — Mini Project: Data Integrity System**

**Mini-project:**
Build a **Mini Social App Schema** with:

* Users, Posts, Comments tables
* Relationships and constraints
* Use normalization up to 3rd Normal Form
* Add some denormalized fields for performance testing

**Practice Tasks:**

* Write migrations for all entities
* Insert sample data
* Run `EXPLAIN ANALYZE` on a few SELECT queries to test performance

---

## 🔧 **By End of Week 1, You’ll:**

✅ Understand **how relational databases are structured**
✅ Know how to **design schemas with strong relationships**
✅ Apply **constraints and normalization** properly
✅ Be able to **model real-world systems** with TypeORM
✅ Write clean, optimized, and maintainable SQL queries

