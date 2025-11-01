## 🔗 Data Relationships in Databases

Data relationships are the **heart** of relational databases. They define how tables connect and share information. Without relationships, you'd have isolated tables with no way to link related data.

Think of relationships like family connections:
- **One-to-One:** Like spouses (each person has one spouse)
- **One-to-Many:** Like parents and children (one parent, many kids)
- **Many-to-Many:** Like friends (many friends on both sides)

---

## 🧮 The Three Types of Relationships

### 1. One-to-One (1:1)

**Definition:** Each record in Table A relates to exactly one record in Table B, and vice versa.

**Real-World Example:**
- User ↔ Profile (each user has exactly one profile)
- Person ↔ Passport (one person, one passport)

**SQL Example:**

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100)
);

CREATE TABLE profiles (
  id SERIAL PRIMARY KEY,
  bio TEXT,
  user_id INT UNIQUE REFERENCES users(id)
);
```

**Why UNIQUE?** Ensures one profile per user.

---

### 2. One-to-Many (1:N)

**Definition:** One record in Table A can relate to many records in Table B, but each B record belongs to only one A.

**Real-World Example:**
- User ↔ Posts (one user, many posts)
- Author ↔ Books (one author, many books)

**SQL Example:**

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100)
);

CREATE TABLE posts (
  id SERIAL PRIMARY KEY,
  title VARCHAR(200),
  user_id INT REFERENCES users(id)  -- Many posts can reference one user
);
```

---

### 3. Many-to-Many (M:N)

**Definition:** Records in Table A can relate to many in Table B, and vice versa.

**Real-World Example:**
- Students ↔ Courses (many students per course, many courses per student)
- Products ↔ Tags (many tags per product, many products per tag)

**SQL Example:** Requires a **junction table**

```sql
CREATE TABLE students (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100)
);

CREATE TABLE courses (
  id SERIAL PRIMARY KEY,
  title VARCHAR(200)
);

-- Junction table
CREATE TABLE enrollments (
  student_id INT REFERENCES students(id),
  course_id INT REFERENCES courses(id),
  PRIMARY KEY (student_id, course_id)
);
```

---

## 🧱 Implementing Relationships in TypeORM

### 1. One-to-One Relationship

```ts
// User Entity
@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @OneToOne(() => Profile, profile => profile.user)
  profile: Profile;
}

// Profile Entity
@Entity()
export class Profile {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  bio: string;

  @OneToOne(() => User, user => user.profile)
  @JoinColumn()
  user: User;
}
```

**Usage:**

```ts
// Create user with profile
const user = await userRepo.save({
  name: 'Ali',
  profile: { bio: 'Developer' }
});
```

---

### 2. One-to-Many Relationship

```ts
// User Entity
@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @OneToMany(() => Post, post => post.user)
  posts: Post[];
}

// Post Entity
@Entity()
export class Post {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  title: string;

  @ManyToOne(() => User, user => user.posts)
  user: User;
}
```

**Usage:**

```ts
// Fetch user with posts
const userWithPosts = await userRepo.findOne({
  where: { id: 1 },
  relations: ['posts']
});
```

---

### 3. Many-to-Many Relationship

```ts
// Student Entity
@Entity()
export class Student {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @ManyToMany(() => Course)
  @JoinTable()
  courses: Course[];
}

// Course Entity
@Entity()
export class Course {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  title: string;

  @ManyToMany(() => Student)
  students: Student[];
}
```

**Usage:**

```ts
// Enroll student in courses
const student = await studentRepo.findOne({
  where: { id: 1 },
  relations: ['courses']
});
```

---

## 🔍 Relationship Mapping with QueryBuilder

TypeORM's QueryBuilder gives you fine control over relationships.

### Left Join Example

```ts
const usersWithPosts = await dataSource
  .getRepository(User)
  .createQueryBuilder('user')
  .leftJoinAndSelect('user.posts', 'post')
  .where('user.id = :id', { id: 1 })
  .getOne();
```

### Inner Join Example

```ts
const usersWithOrders = await dataSource
  .getRepository(User)
  .createQueryBuilder('user')
  .innerJoinAndSelect('user.orders', 'order')
  .where('order.total > :amount', { amount: 100 })
  .getMany();
```

---

## ⚠️ Common Mistakes & How to Avoid Them

### ❌ Mistake 1: Wrong Relationship Direction

```ts
// Wrong: Posts should be One-to-Many from User
@OneToOne(() => Post)
posts: Post[];
```

**Problem:** Each user can only have one post.

**Fix:** Use `@OneToMany` for multiple posts per user.

### ❌ Mistake 2: Forgetting Relations in Queries

```ts
// Wrong: Won't load related data
const user = await userRepo.findOneBy({ id: 1 });
console.log(user.posts); // undefined
```

**Fix:** Add `relations: ['posts']`

### ❌ Mistake 3: Many-to-Many Without Junction Table

```sql
-- Wrong: Direct many-to-many (doesn't work)
CREATE TABLE student_courses (
  student_id INT,
  course_id INT
);
```

**Problem:** No primary key, duplicates possible.

**Fix:** Add composite primary key.

---

## 🧪 Testing Relationships with Sample Data

### Setup Tables

```sql
-- Users
INSERT INTO users (name) VALUES ('Ali'), ('Sara'), ('John');

-- Posts (One-to-Many)
INSERT INTO posts (title, user_id) VALUES
('Ali Post 1', 1),
('Ali Post 2', 1),
('Sara Post 1', 2);

-- Profiles (One-to-One)
INSERT INTO profiles (bio, user_id) VALUES
('Developer', 1),
('Designer', 2);

-- Courses
INSERT INTO courses (title) VALUES ('Math'), ('Science'), ('History');

-- Enrollments (Many-to-Many)
INSERT INTO enrollments (student_id, course_id) VALUES
(1, 1), (1, 2),  -- Ali in Math and Science
(2, 2), (2, 3);  -- Sara in Science and History
```

### Query Examples

```sql
-- Get user with profile and posts
SELECT u.name, p.bio, po.title
FROM users u
LEFT JOIN profiles pr ON u.id = pr.user_id
LEFT JOIN posts po ON u.id = po.user_id;

-- Get students with their courses
SELECT s.name, c.title
FROM students s
JOIN enrollments e ON s.id = e.student_id
JOIN courses c ON e.course_id = c.id;
```

---

## 🚀 Performance Considerations

### Eager vs Lazy Loading

**Eager Loading:** Load relationships immediately
```ts
@OneToMany(() => Post, post => post.user, { eager: true })
posts: Post[];
```

**Lazy Loading:** Load only when accessed
```ts
@OneToMany(() => Post, post => post.user)
posts: Promise<Post[]>;
```

**When to use:**
- **Eager:** When you always need the related data
- **Lazy:** When relationships are optional

### Indexing Foreign Keys

```sql
CREATE INDEX idx_posts_user_id ON posts(user_id);
CREATE INDEX idx_profiles_user_id ON profiles(user_id);
```

Speeds up joins significantly.

---

## 🧠 Key Interview Concepts

| Relationship | Symbol | Example | TypeORM Decorator |
|--------------|--------|---------|-------------------|
| One-to-One   | 1:1    | User-Profile | `@OneToOne()` |
| One-to-Many  | 1:N    | User-Posts | `@OneToMany()` |
| Many-to-One  | N:1    | Post-User | `@ManyToOne()` |
| Many-to-Many | M:N    | Student-Course | `@ManyToMany()` |

---

## 🔄 Self-Join Relationships

**Definition:** A table references itself.

**Example:** Employee hierarchy

```sql
CREATE TABLE employees (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  manager_id INT REFERENCES employees(id)
);
```

**TypeORM:**

```ts
@ManyToOne(() => Employee, employee => employee.subordinates)
manager: Employee;

@OneToMany(() => Employee, employee => employee.manager)
subordinates: Employee[];
```

---

## 🧾 Summary

| Relationship | Use Case | Implementation |
|--------------|----------|----------------|
| 1:1 | User-Profile | `@OneToOne` + `@JoinColumn` |
| 1:N | User-Posts | `@OneToMany` + `@ManyToOne` |
| M:N | Student-Course | `@ManyToMany` + `@JoinTable` |
| Self | Manager-Employee | Reference same entity |

---

## 🧩 Quick Interview Question

> **Q:** How do you represent a many-to-many relationship in a database?
> **A:** Using a junction table with foreign keys to both tables and a composite primary key.
