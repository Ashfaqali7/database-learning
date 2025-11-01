## 🗝️ What Are Primary Keys and Foreign Keys?

Primary Keys (PK) and Foreign Keys (FK) are the **foundation** of relational databases. They ensure data integrity and establish relationships between tables.

Think of them like this:
- **Primary Key** = A person's ID card (unique identifier)
- **Foreign Key** = A reference to someone's ID in another document

Without them, your database is just a messy spreadsheet — no structure, no relationships.

---

## ⚙️ Primary Key (PK) — The Unique Identifier

A **Primary Key** is a column (or combination of columns) that **uniquely identifies each row** in a table.

### Key Rules:
- ✅ **Must be unique** for every row
- ✅ **Cannot be NULL**
- ✅ **Only one per table** (though it can span multiple columns)

### Real-World Analogy:
Your **passport number** — no two people have the same one, and everyone has one.

---

## 🔗 Foreign Key (FK) — The Relationship Builder

A **Foreign Key** is a column that **references the Primary Key** of another table, creating a link between them.

### Key Rules:
- ✅ **Can be NULL** (optional relationship)
- ✅ **Can have duplicates** (many rows can reference the same parent)
- ✅ **Maintains referential integrity**

### Real-World Analogy:
Your **employee ID** references your company's employee database.

---

## 🧮 Simple Example: Users and Posts

Let's create two tables with a relationship.

### 1. Users Table (Parent)

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,        -- Primary Key
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE
);
```

### 2. Posts Table (Child)

```sql
CREATE TABLE posts (
  id SERIAL PRIMARY KEY,
  title VARCHAR(200),
  content TEXT,
  user_id INT REFERENCES users(id)  -- Foreign Key
);
```

Now:
- Each `user` has a unique `id`
- Each `post` has a `user_id` that **must** match an existing `users.id`

---

## 🔍 How Foreign Keys Enforce Data Integrity

### Insert Valid Data ✅

```sql
INSERT INTO users (name, email) VALUES ('Ali', 'ali@gmail.com');
INSERT INTO posts (title, content, user_id) VALUES ('My First Post', 'Hello World!', 1);
```

Works fine — user 1 exists.

### Try Invalid Data ❌

```sql
INSERT INTO posts (title, content, user_id) VALUES ('Orphan Post', 'No parent!', 999);
```

**Error:** `violates foreign key constraint` — user 999 doesn't exist.

---

## 🧱 Implementing in Nest.js + TypeORM

### 1. User Entity

```ts
import { Entity, PrimaryGeneratedColumn, Column, OneToMany } from 'typeorm';
import { Post } from './post.entity';

@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column({ unique: true })
  email: string;

  @OneToMany(() => Post, post => post.user)
  posts: Post[];
}
```

### 2. Post Entity

```ts
import { Entity, PrimaryGeneratedColumn, Column, ManyToOne, JoinColumn } from 'typeorm';
import { User } from './user.entity';

@Entity()
export class Post {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  title: string;

  @Column()
  content: string;

  @Column()
  userId: number;

  @ManyToOne(() => User, user => user.posts)
  @JoinColumn({ name: 'userId' })
  user: User;
}
```

### 3. Usage in Service

```ts
// Create user
const user = await userRepo.save({ name: 'Ali', email: 'ali@gmail.com' });

// Create post linked to user
const post = await postRepo.save({
  title: 'My Post',
  content: 'Content here',
  userId: user.id
});

// Fetch user with posts
const userWithPosts = await userRepo.findOne({
  where: { id: 1 },
  relations: ['posts']
});
```

---

## ⚠️ Common Mistakes & How to Avoid Them

### ❌ Mistake 1: Using Non-Unique Columns as FK

```sql
-- Bad: email is unique but not guaranteed
user_email VARCHAR(150) REFERENCES users(email)
```

**Problem:** If you update the email, the FK breaks.

**Fix:** Always reference the Primary Key.

### ❌ Mistake 2: Forgetting Cascade Rules

```sql
-- When deleting a user, posts become orphans
DELETE FROM users WHERE id = 1;  -- Posts still exist with user_id = 1
```

**Fix:** Use cascade deletes (see next section).

### ❌ Mistake 3: Making PK Too Complex

```sql
-- Bad: Composite PK with many columns
PRIMARY KEY (first_name, last_name, dob)
```

**Problem:** Hard to reference, slow joins.

**Fix:** Use auto-incrementing ID as PK.

---

## 🔄 Cascade Actions — Automatic Relationship Management

Foreign keys can automatically handle updates/deletes:

### Types:
- `ON DELETE CASCADE` — Delete child rows when parent is deleted
- `ON UPDATE CASCADE` — Update FK when PK changes
- `ON DELETE SET NULL` — Set FK to NULL when parent deleted

### Example:

```sql
CREATE TABLE posts (
  id SERIAL PRIMARY KEY,
  title VARCHAR(200),
  user_id INT REFERENCES users(id) ON DELETE CASCADE
);
```

Now when you delete a user, all their posts are automatically deleted.

### In TypeORM:

```ts
@ManyToOne(() => User, user => user.posts, { onDelete: 'CASCADE' })
@JoinColumn({ name: 'userId' })
user: User;
```

---

## 🧪 Testing the Relationship

### 1. Insert Sample Data

```sql
INSERT INTO users (name, email) VALUES
('Ali', 'ali@gmail.com'),
('Sara', 'sara@gmail.com');

INSERT INTO posts (title, content, user_id) VALUES
('Ali Post 1', 'Content 1', 1),
('Ali Post 2', 'Content 2', 1),
('Sara Post 1', 'Content 3', 2);
```

### 2. Query with JOIN

```sql
SELECT u.name, p.title
FROM users u
JOIN posts p ON u.id = p.user_id;
```

**Output:**
```
name | title
-----|----------
Ali  | Ali Post 1
Ali  | Ali Post 2
Sara | Sara Post 1
```

### 3. Test Cascade Delete

```sql
DELETE FROM users WHERE id = 1;
SELECT * FROM posts;  -- Only Sara's post remains
```

---

## 🧠 Key Interview Concepts

| Concept       | Description                          | Example                  |
|---------------|--------------------------------------|--------------------------|
| Primary Key   | Unique identifier per row            | `id SERIAL PRIMARY KEY`  |
| Foreign Key   | References another table's PK        | `user_id INT REFERENCES users(id)` |
| Referential Integrity | FK must point to existing PK      | Prevents orphan records  |
| Cascade       | Auto-update/delete related rows      | `ON DELETE CASCADE`      |
| Composite PK  | PK with multiple columns             | `(order_id, product_id)` |

---

## 🚀 Performance Tip

- **Index your Foreign Keys** for faster joins:

```sql
CREATE INDEX idx_posts_user_id ON posts(user_id);
```

TypeORM does this automatically for `@JoinColumn`.

---

## 🧾 Summary

| Feature       | Primary Key                  | Foreign Key                     |
|---------------|------------------------------|---------------------------------|
| Purpose       | Unique identification        | Establish relationships         |
| Uniqueness    | Must be unique               | Can repeat                      |
| Null Allowed  | No                           | Yes                            |
| Table Impact  | One per table                | Can reference any table         |
| TypeORM       | `@PrimaryGeneratedColumn()`  | `@ManyToOne()` + `@JoinColumn()`|

---

## 🧩 Quick Interview Question

> **Q:** Can a table have multiple foreign keys?
> **A:** Yes! A `orders` table might have `user_id` and `product_id` foreign keys.
