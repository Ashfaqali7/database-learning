## 🔐 Advanced Constraints & Relationships

Building on Week 1's basics, today we explore advanced constraint techniques and complex relationship patterns. We'll cover multi-column constraints, circular dependencies, polymorphic associations, and advanced TypeORM relationship features.

---

## 🧮 Advanced Constraint Types

### 1. Multi-Column Constraints

**UNIQUE constraints across multiple columns:**

```sql
-- Composite unique constraint
CREATE TABLE user_profiles (
  user_id INT,
  platform VARCHAR(50), -- 'twitter', 'facebook', etc.
  username VARCHAR(100),
  UNIQUE(user_id, platform) -- One profile per platform per user
);
```

**CHECK constraints with multiple columns:**

```sql
CREATE TABLE salary_history (
  employee_id INT,
  start_date DATE,
  end_date DATE,
  salary DECIMAL(10,2),
  CHECK (end_date > start_date), -- End after start
  CHECK (salary > 0 AND salary < 1000000) -- Reasonable range
);
```

### 2. Exclusion Constraints (PostgreSQL-specific)

**Prevent overlapping date ranges:**

```sql
CREATE TABLE room_bookings (
  room_id INT,
  guest_name VARCHAR(100),
  check_in DATE,
  check_out DATE,
  EXCLUDE (room_id WITH =, daterange(check_in, check_out) WITH &&)
);
```

This prevents double-booking the same room for overlapping dates.

### 3. Deferrable Constraints

**Constraints checked at COMMIT instead of per statement:**

```sql
CREATE TABLE accounts (
  id SERIAL PRIMARY KEY,
  balance DECIMAL(10,2) CHECK (balance >= 0) DEFERRABLE INITIALLY DEFERRED
);

-- Constraint checked only at COMMIT
BEGIN;
UPDATE accounts SET balance = -100 WHERE id = 1; -- Allowed temporarily
UPDATE accounts SET balance = balance + 100 WHERE id = 1; -- Fix it
COMMIT; -- Constraint checked here
```

---

## 🧱 Advanced Relationship Patterns

### 1. Self-Referencing Relationships

**Employee hierarchy:**

```ts
@Entity('employees')
export class Employee {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column({ nullable: true })
  managerId: number;

  @ManyToOne(() => Employee, employee => employee.subordinates)
  @JoinColumn({ name: 'managerId' })
  manager: Employee;

  @OneToMany(() => Employee, employee => employee.manager)
  subordinates: Employee[];
}
```

**Category tree structure:**

```ts
@Entity('categories')
export class Category {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column({ nullable: true })
  parentId: number;

  @ManyToOne(() => Category, category => category.children)
  @JoinColumn({ name: 'parentId' })
  parent: Category;

  @OneToMany(() => Category, category => category.parent)
  children: Category[];
}
```

### 2. Polymorphic Associations

**Single table for multiple entity types:**

```ts
@Entity('comments')
export class Comment {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  content: string;

  @Column()
  commentableType: string; // 'post', 'video', 'photo'

  @Column()
  commentableId: number;   // ID of the related entity
}

// Usage
const postComments = await commentRepo.find({
  where: { commentableType: 'post', commentableId: 1 }
});
```

### 3. Many-to-Many with Extra Data

**Order items with quantities:**

```ts
@Entity('order_items')
export class OrderItem {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  orderId: number;

  @Column()
  productId: number;

  @Column()
  quantity: number;

  @Column('decimal', { precision: 10, scale: 2 })
  unitPrice: number;

  @ManyToOne(() => Order, order => order.items)
  @JoinColumn({ name: 'orderId' })
  order: Order;

  @ManyToOne(() => Product, product => product.orderItems)
  @JoinColumn({ name: 'productId' })
  product: Product;
}
```

---

## 🔄 Complex Relationship Loading

### Custom Relation Loading

```ts
// Load relations conditionally
const users = await userRepo.find({
  relations: {
    posts: {
      where: { published: true },
      order: { createdAt: 'DESC' },
      take: 5
    }
  }
});
```

### Relation with Query Builder

```ts
const usersWithStats = await userRepo
  .createQueryBuilder('user')
  .leftJoin('user.posts', 'post')
  .leftJoin('user.comments', 'comment')
  .addSelect('COUNT(DISTINCT post.id)', 'postCount')
  .addSelect('COUNT(DISTINCT comment.id)', 'commentCount')
  .groupBy('user.id')
  .getRawAndEntities();
```

### Lazy Loading with Custom Methods

```ts
@Entity()
export class User {
  @OneToMany(() => Post, post => post.user)
  posts: Promise<Post[]>;

  // Custom lazy loading method
  async getPublishedPosts(): Promise<Post[]> {
    return await this.posts.then(posts =>
      posts.filter(post => post.published)
    );
  }
}
```

---

## ⚠️ Advanced Constraint Pitfalls

### Circular Foreign Key References

**Problem:** Table A references B, B references A.

```sql
-- This creates issues
CREATE TABLE employees (
  id SERIAL PRIMARY KEY,
  manager_id INT REFERENCES employees(id)
);
```

**Solution:** Allow NULLs and update after insertion.

```sql
-- Insert employee first
INSERT INTO employees (name) VALUES ('John');

-- Then set manager
UPDATE employees SET manager_id = 1 WHERE id = 2;
```

### Constraint Performance Impact

**Check constraints are evaluated on every insert/update:**

```sql
-- Expensive CHECK constraint
ALTER TABLE orders ADD CONSTRAINT check_total
CHECK (total = (SELECT SUM(quantity * price) FROM order_items WHERE order_id = id));
```

**Better:** Calculate total in application code or use triggers.

### Deferrable Constraint Deadlocks

```sql
-- Can cause deadlocks if not careful
SET CONSTRAINTS ALL DEFERRED;

-- Multiple transactions waiting for each other
```

---

## 🧱 Implementing Business Rules with Constraints

### 1. Status Transition Constraints

```sql
CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  status VARCHAR(20) CHECK (status IN ('pending', 'confirmed', 'shipped', 'delivered')),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  shipped_at TIMESTAMP,
  delivered_at TIMESTAMP,

  -- Business rules
  CHECK (
    (status = 'pending' AND shipped_at IS NULL AND delivered_at IS NULL) OR
    (status = 'confirmed' AND shipped_at IS NULL AND delivered_at IS NULL) OR
    (status = 'shipped' AND shipped_at IS NOT NULL AND delivered_at IS NULL) OR
    (status = 'delivered' AND shipped_at IS NOT NULL AND delivered_at IS NOT NULL)
  ),
  CHECK (delivered_at >= shipped_at OR delivered_at IS NULL),
  CHECK (shipped_at >= created_at OR shipped_at IS NULL)
);
```

### 2. Age Validation with Dynamic Checks

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  birth_date DATE,
  age INT GENERATED ALWAYS AS (
    EXTRACT(YEAR FROM CURRENT_DATE) - EXTRACT(YEAR FROM birth_date)
  ) STORED,

  CHECK (age >= 13 AND age <= 120),
  CHECK (birth_date <= CURRENT_DATE)
);
```

---

## 🔍 Advanced Querying with Relations

### Recursive Queries for Hierarchies

```sql
-- Get all subordinates of an employee
WITH RECURSIVE employee_hierarchy AS (
  SELECT id, name, manager_id, 0 as level
  FROM employees
  WHERE id = 1 -- Starting employee

  UNION ALL

  SELECT e.id, e.name, e.manager_id, eh.level + 1
  FROM employees e
  JOIN employee_hierarchy eh ON e.manager_id = eh.id
)
SELECT * FROM employee_hierarchy ORDER BY level, name;
```

### TypeORM Recursive Relations

```ts
// Custom repository method
async getEmployeeHierarchy(employeeId: number): Promise<Employee[]> {
  return await this.createQueryBuilder('employee')
    .where('employee.id = :id', { id: employeeId })
    .leftJoinAndSelect('employee.subordinates', 'sub')
    .leftJoinAndSelect('sub.subordinates', 'sub2')
    .getMany();
}
```

---

## 🧪 Testing Advanced Constraints

### Setup Complex Schema

```sql
CREATE TABLE companies (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE departments (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  company_id INT REFERENCES companies(id) ON DELETE CASCADE,
  parent_dept_id INT REFERENCES departments(id),
  budget DECIMAL(12,2) CHECK (budget > 0),
  UNIQUE(company_id, name) -- Dept names unique per company
);

CREATE TABLE employees (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE,
  dept_id INT REFERENCES departments(id),
  manager_id INT REFERENCES employees(id),
  salary DECIMAL(10,2) CHECK (salary >= 30000),
  hire_date DATE DEFAULT CURRENT_DATE,
  CHECK (hire_date <= CURRENT_DATE)
);
```

### Test Constraint Violations

```sql
-- Test circular reference
INSERT INTO employees (name, email, manager_id) VALUES ('John', 'john@test.com', 1);

-- Test CHECK constraint
INSERT INTO employees (name, email, salary) VALUES ('Jane', 'jane@test.com', 25000);

-- Test UNIQUE constraint
INSERT INTO departments (name, company_id) VALUES ('HR', 1);
INSERT INTO departments (name, company_id) VALUES ('HR', 1); -- Duplicate
```

---

## 🚀 Performance Optimization

### Partial Indexes on Constraints

```sql
-- Index only active constraints
CREATE INDEX idx_active_orders ON orders(status) WHERE status != 'cancelled';

-- Index for foreign key with condition
CREATE INDEX idx_dept_company_active ON departments(company_id)
WHERE budget > 10000;
```

### Constraint Exclusion

```sql
-- Partitioned table with constraints
CREATE TABLE sales_2024 (
  CHECK (sale_date >= '2024-01-01' AND sale_date < '2025-01-01')
) INHERITS (sales);

-- Optimizer can skip partitions
SELECT * FROM sales WHERE sale_date >= '2023-01-01' AND sale_date < '2024-01-01';
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Composite Constraints | Multiple columns | `UNIQUE(user_id, platform)` |
| Deferrable Constraints | Checked at COMMIT | `DEFERRABLE INITIALLY DEFERRED` |
| Exclusion Constraints | Prevent overlaps | Date ranges, room bookings |
| Self-Referencing | Table references itself | Employee hierarchy |
| Polymorphic Relations | Multiple entity types | Comments on posts/videos |
| Circular Dependencies | A→B→A relationships | Use NULLs and updates |

---

## 🔄 Handling Circular Dependencies

### Problem Example

```ts
// TypeORM circular dependency
@Entity()
export class Author {
  @ManyToMany(() => Book)
  @JoinTable()
  books: Book[];
}

@Entity()
export class Book {
  @ManyToMany(() => Author)
  authors: Author[];
}
```

### Solutions

**1. Forward References:**
```ts
import { forwardRef } from '@nestjs/common';

@Entity()
export class Author {
  @ManyToMany(() => forwardRef(() => Book))
  @JoinTable()
  books: Book[];
}

@Entity()
export class Book {
  @ManyToMany(() => forwardRef(() => Author))
  authors: Author[];
}
```

**2. Separate Files:**
```ts
// author.entity.ts
@Entity()
export class Author {
  @ManyToMany(() => Book, book => book.authors)
  @JoinTable()
  books: Book[];
}

// book.entity.ts
@Entity()
export class Book {
  @ManyToMany(() => Author, author => author.books)
  authors: Author[];
}
```

---

## 🧾 Summary

| Constraint Type | Use Case | PostgreSQL Feature |
|-----------------|----------|-------------------|
| Multi-column UNIQUE | Composite keys | `UNIQUE(col1, col2)` |
| Exclusion | Prevent overlaps | `EXCLUDE (range WITH &&)` |
| Deferrable | Batch operations | `DEFERRABLE INITIALLY DEFERRED` |
| Self-reference | Hierarchies | FK to same table |
| Polymorphic | Multiple types | Type + ID columns |
| Business Rules | Domain logic | Complex CHECK constraints |

---

## 🧩 Quick Interview Question

> **Q:** How do you handle a many-to-many relationship that needs additional data like quantity or timestamp?
> **A:** Create a junction table with the foreign keys plus the additional columns, rather than using a basic many-to-many join table.
