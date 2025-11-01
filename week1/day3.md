## 🔒 Database Constraints

Constraints are the **rules** that enforce data integrity in your database. They prevent bad data from being inserted and maintain consistency. Think of them as traffic rules — they keep everything running smoothly and prevent accidents.

Without constraints, your database becomes a **wild west** of invalid data.

---

## 🧮 Types of Constraints in PostgreSQL

### 1. NOT NULL Constraint

**Purpose:** Ensures a column cannot have NULL values.

**Real-World Example:** A user's email must always exist.

**SQL:**
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL
);
```

**Insert Valid Data ✅**
```sql
INSERT INTO users (name, email) VALUES ('Ali', 'ali@gmail.com');
```

**Insert Invalid Data ❌**
```sql
INSERT INTO users (name) VALUES ('Ali');  -- Error: email is required
```

---

### 2. UNIQUE Constraint

**Purpose:** Ensures all values in a column are distinct.

**Real-World Example:** Email addresses must be unique across users.

**SQL:**
```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(150) UNIQUE
);
```

**Or on multiple columns:**
```sql
CREATE TABLE user_profiles (
  user_id INT,
  platform VARCHAR(50),
  username VARCHAR(100),
  UNIQUE(user_id, platform)  -- One profile per platform per user
);
```

---

### 3. CHECK Constraint

**Purpose:** Validates data against a condition.

**Real-World Example:** Age must be positive, price must be > 0.

**SQL:**
```sql
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  price DECIMAL(10,2) CHECK (price > 0),
  stock INT CHECK (stock >= 0)
);

CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  age INT CHECK (age >= 18 AND age <= 120)
);
```

---

### 4. DEFAULT Constraint

**Purpose:** Provides a default value when none is specified.

**Real-World Example:** Created timestamp defaults to current time.

**SQL:**
```sql
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  user_id INT,
  status VARCHAR(20) DEFAULT 'pending',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

### 5. PRIMARY KEY & FOREIGN KEY Constraints

We've covered these in Day 1, but they're also constraints:

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,  -- NOT NULL + UNIQUE
  email VARCHAR(150) UNIQUE
);

CREATE TABLE posts (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id)  -- FK constraint
);
```

---

## 🧱 Implementing Constraints in TypeORM

### Entity with Multiple Constraints

```ts
import { Entity, PrimaryGeneratedColumn, Column, Check } from 'typeorm';

@Entity()
export class Product {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ length: 100 })
  name: string;

  @Column('decimal', { precision: 10, scale: 2 })
  @Check(`"price" > 0`)
  price: number;

  @Column({ default: 0 })
  @Check(`"stock" >= 0`)
  stock: number;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;
}
```

### Validation in Nest.js Service

```ts
// product.service.ts
async createProduct(data: CreateProductDto) {
  // Additional validation
  if (data.price <= 0) {
    throw new BadRequestException('Price must be positive');
  }

  return await this.productRepo.save(data);
}
```

---

## ⚠️ Common Mistakes & How to Avoid Them

### ❌ Mistake 1: Overusing NOT NULL

```sql
-- Bad: Everything NOT NULL
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  phone VARCHAR(20) NOT NULL,  -- What if user doesn't have phone?
  bio TEXT NOT NULL           -- What if user hasn't written bio yet?
);
```

**Problem:** Makes it hard to insert incomplete data.

**Fix:** Use NOT NULL only for truly required fields.

### ❌ Mistake 2: CHECK Constraints That Are Too Restrictive

```sql
-- Bad: Too strict age check
age INT CHECK (age BETWEEN 18 AND 65)  -- What about 70-year-old users?
```

**Problem:** Legitimate data gets rejected.

**Fix:** Make constraints realistic for your business rules.

### ❌ Mistake 3: Forgetting to Handle Constraint Violations

```ts
// Bad: No error handling
try {
  await userRepo.save({ email: 'duplicate@email.com' });
} catch (error) {
  // Error swallowed
}
```

**Fix:** Handle constraint errors properly.

---

## 🔄 Cascade Rules for Foreign Keys

Foreign keys can automatically manage related data:

### Types of Cascade:

- `ON DELETE CASCADE` — Delete child records when parent is deleted
- `ON UPDATE CASCADE` — Update FK when PK changes
- `ON DELETE SET NULL` — Set FK to NULL when parent deleted
- `RESTRICT` — Prevent deletion if children exist

### Example:

```sql
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id) ON DELETE CASCADE
);
```

**In TypeORM:**

```ts
@ManyToOne(() => User, user => user.orders, { onDelete: 'CASCADE' })
user: User;
```

---

## 🧪 Testing Constraints

### 1. Setup Test Data

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE,
  age INT CHECK (age >= 18),
  status VARCHAR(20) DEFAULT 'active'
);

CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id) ON DELETE CASCADE,
  amount DECIMAL(10,2) CHECK (amount > 0),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 2. Test Valid Inserts

```sql
INSERT INTO users (name, email, age) VALUES
('Ali', 'ali@gmail.com', 25),
('Sara', 'sara@gmail.com', 30);

INSERT INTO orders (user_id, amount) VALUES
(1, 99.99),
(2, 149.50);
```

### 3. Test Constraint Violations

```sql
-- NOT NULL violation
INSERT INTO users (email, age) VALUES ('test@test.com', 25);  -- Missing name

-- UNIQUE violation
INSERT INTO users (name, email, age) VALUES ('John', 'ali@gmail.com', 22);  -- Duplicate email

-- CHECK violation
INSERT INTO users (name, email, age) VALUES ('Bob', 'bob@test.com', 15);  -- Age too low

-- FK violation
INSERT INTO orders (user_id, amount) VALUES (999, 50.00);  -- User doesn't exist
```

---

## 🚀 Performance Impact of Constraints

### Benefits ✅
- **Data Integrity:** Prevents bad data
- **Query Optimization:** PostgreSQL uses constraints for better query plans
- **Application Logic:** Less validation code needed in your app

### Costs ❌
- **Slower Inserts/Updates:** Each constraint must be checked
- **Storage:** Some constraints require indexes
- **Complexity:** More rules to understand

### Optimization Tips:
- Use constraints for data integrity, not business logic
- Index columns with UNIQUE constraints (automatic in PostgreSQL)
- Test constraint performance with large datasets

---

## 🧠 Key Interview Concepts

| Constraint | Purpose | Example | TypeORM |
|------------|---------|---------|---------|
| NOT NULL | No missing values | `name VARCHAR NOT NULL` | `{ nullable: false }` |
| UNIQUE | No duplicates | `email VARCHAR UNIQUE` | `{ unique: true }` |
| CHECK | Value validation | `age INT CHECK (age > 0)` | `@Check()` decorator |
| DEFAULT | Fallback value | `status DEFAULT 'active'` | `{ default: 'active' }` |
| FK | Relationship integrity | `REFERENCES users(id)` | `@ManyToOne()` |

---

## 🔧 Constraint Management

### Add Constraint to Existing Table

```sql
ALTER TABLE users ADD CONSTRAINT check_age CHECK (age >= 18);
ALTER TABLE users ADD CONSTRAINT unique_email UNIQUE (email);
```

### Drop Constraint

```sql
ALTER TABLE users DROP CONSTRAINT check_age;
ALTER TABLE users DROP CONSTRAINT unique_email;
```

### View Existing Constraints

```sql
SELECT conname, contype, conrelid::regclass
FROM pg_constraint
WHERE conrelid = 'users'::regclass;
```

---

## 🧾 Summary

| Constraint Type | Use Case | SQL Syntax | TypeORM |
|-----------------|----------|------------|---------|
| NOT NULL | Required fields | `column TYPE NOT NULL` | `{ nullable: false }` |
| UNIQUE | No duplicates | `UNIQUE (column)` | `{ unique: true }` |
| CHECK | Data validation | `CHECK (condition)` | `@Check('condition')` |
| DEFAULT | Default values | `DEFAULT value` | `{ default: value }` |
| FOREIGN KEY | Relationships | `REFERENCES table(column)` | `@ManyToOne()` |

---

## 🧩 Quick Interview Question

> **Q:** What's the difference between a CHECK constraint and validation in application code?
> **A:** CHECK constraints are enforced at the database level (always active), while application validation can be bypassed or changed without schema modifications.
