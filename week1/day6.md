## 📊 Database Design & ER Diagrams

Database design is the **blueprint** of your application. A well-designed schema is maintainable, scalable, and performs well. ER (Entity Relationship) diagrams are the visual tools that help you plan and communicate your database structure.

Think of ER diagrams as the **architectural drawings** of your database.

---

## 🧮 What is an ER Diagram?

An **Entity Relationship Diagram** is a visual representation of:
- **Entities** (tables)
- **Attributes** (columns)
- **Relationships** between entities

### Basic Symbols

| Symbol | Meaning | Example |
|--------|---------|---------|
| 🔲 | Entity (Table) | `User`, `Order` |
| 🔗 | Relationship | `places`, `contains` |
| ○ | Attribute | `name`, `email` |
| 🔑 | Primary Key | `id` |
| ⚪ | Foreign Key | `user_id` |

### Cardinality Notations

| Notation | Meaning |
|----------|---------|
| 1:1 | One-to-One |
| 1:N | One-to-Many |
| M:N | Many-to-Many |

---

## 🏗️ Database Design Process

### Step 1: Identify Entities

**What are the main objects in your system?**

For an **E-commerce System**:
- User
- Product
- Order
- Category
- Review

### Step 2: Define Attributes

**What properties does each entity have?**

```
User
├── id (PK)
├── name
├── email
├── password
└── created_at

Product
├── id (PK)
├── name
├── description
├── price
├── stock_quantity
└── category_id (FK)
```

### Step 3: Identify Relationships

**How do entities connect?**

- User **places** Order (1:N)
- Order **contains** Product (M:N)
- Product **belongs to** Category (N:1)

### Step 4: Resolve Many-to-Many

**Convert M:N to junction tables**

```
Order_Product (junction)
├── order_id (FK)
├── product_id (FK)
└── quantity
```

---

## 🧱 Converting ERD to TypeORM Entities

### Example: E-commerce Schema

```ts
// User Entity
@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column({ unique: true })
  email: string;

  @OneToMany(() => Order, order => order.user)
  orders: Order[];
}

// Product Entity
@Entity()
export class Product {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column('decimal', { precision: 10, scale: 2 })
  price: number;

  @Column({ default: 0 })
  stockQuantity: number;

  @ManyToOne(() => Category, category => category.products)
  category: Category;

  @ManyToMany(() => Order)
  @JoinTable({
    name: 'order_products',
    joinColumn: { name: 'product_id' },
    inverseJoinColumn: { name: 'order_id' }
  })
  orders: Order[];
}

// Order Entity
@Entity()
export class Order {
  @PrimaryGeneratedColumn()
  id: number;

  @Column('decimal', { precision: 10, scale: 2 })
  totalAmount: number;

  @ManyToOne(() => User, user => user.orders)
  user: User;

  @ManyToMany(() => Product)
  products: Product[];
}

// Category Entity
@Entity()
export class Category {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @OneToMany(() => Product, product => product.category)
  products: Product[];
}
```

---

## 🎨 ER Diagram Tools

### Free Tools
- **Draw.io** (diagrams.net) — Web-based, free
- **Lucidchart** — Free tier available
- **dbdiagram.io** — Database-specific

### Professional Tools
- **ERwin** — Enterprise modeling
- **Visio** — Microsoft Office suite

### Code-Based
- **Mermaid** — Text-to-diagram
- **PlantUML** — UML diagrams

---

## 🧪 Best Practices for Database Design

### 1. Normalization

**Apply proper normal forms:**

- **1NF:** Atomic values, no repeating groups
- **2NF:** No partial dependencies
- **3NF:** No transitive dependencies

### 2. Naming Conventions

```sql
-- Tables: snake_case, plural
users, products, order_items

-- Columns: snake_case
user_id, created_at, total_amount

-- Primary Keys: id
id (not user_id in users table)

-- Foreign Keys: referenced_table_id
user_id, product_id, category_id
```

### 3. Data Types

```sql
-- Use appropriate types
id SERIAL PRIMARY KEY
email VARCHAR(255) UNIQUE
price DECIMAL(10,2)
created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
is_active BOOLEAN DEFAULT true
description TEXT
```

---

## ⚠️ Common Design Mistakes

### ❌ Mistake 1: God Tables

```sql
-- Bad: Everything in one table
CREATE TABLE everything (
  user_name VARCHAR(100),
  user_email VARCHAR(150),
  product_name VARCHAR(100),
  order_date DATE,
  category_name VARCHAR(50)
);
```

**Problem:** Redundant data, update anomalies.

**Fix:** Normalize into separate tables.

### ❌ Mistake 2: Missing Constraints

```sql
-- Bad: No constraints
CREATE TABLE orders (
  id INT,
  user_id INT,
  amount DECIMAL
);
```

**Problem:** Invalid data possible.

**Fix:** Add PK, FK, CHECK constraints.

### ❌ Mistake 3: Poor Naming

```sql
-- Bad: Unclear names
CREATE TABLE tbl_usr (
  usr_id INT PRIMARY KEY,
  usr_nme VARCHAR(100),
  usr_eml VARCHAR(150)
);
```

**Fix:** Use clear, consistent names.

---

## 🔍 Analyzing Existing Schemas

### View Table Structure

```sql
-- PostgreSQL: Describe table
\d users

-- MySQL: Describe table
DESCRIBE users;

-- Show all tables
SELECT table_name FROM information_schema.tables
WHERE table_schema = 'public';
```

### View Relationships

```sql
-- Show foreign keys
SELECT
  tc.table_name,
  kcu.column_name,
  ccu.table_name AS foreign_table_name,
  ccu.column_name AS foreign_column_name
FROM information_schema.table_constraints AS tc
JOIN information_schema.key_column_usage AS kcu
  ON tc.constraint_name = kcu.constraint_name
JOIN information_schema.constraint_column_usage AS ccu
  ON ccu.constraint_name = tc.constraint_name
WHERE constraint_type = 'FOREIGN KEY';
```

---

## 🧱 Implementing in Nest.js

### 1. Generate Migration from Entities

```bash
npm run typeorm migration:generate src/migrations/CreateInitialSchema
```

### 2. Run Migration

```bash
npm run typeorm migration:run
```

### 3. Verify Schema

```sql
-- Check if tables exist
SELECT table_name FROM information_schema.tables WHERE table_schema = 'public';

-- Check relationships
\d users
\d products
\d orders
```

---

## 🚀 Performance Considerations

### Indexing Strategy

```sql
-- Index foreign keys
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_products_category_id ON products(category_id);

-- Composite indexes for common queries
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at);
CREATE INDEX idx_products_category_price ON products(category_id, price);
```

### Partitioning Large Tables

```sql
-- Partition orders by year
CREATE TABLE orders_2024 PARTITION OF orders
FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Entity | Table in ER diagram | User, Product |
| Attribute | Column in table | name, email |
| Cardinality | Relationship type | 1:1, 1:N, M:N |
| Normalization | Eliminating redundancy | 1NF, 2NF, 3NF |
| Denormalization | Adding redundancy for performance | Storing user_name in orders |

---

## 📈 Real-World Example: Blog System

### ER Diagram Structure

```
User (1) ──── (N) Post
  │              │
  │              │
  └───── (N) Comment
         │
         │
        (1)
       Post
```

### TypeORM Implementation

```ts
@Entity()
export class User {
  @OneToMany(() => Post, post => post.author)
  posts: Post[];

  @OneToMany(() => Comment, comment => comment.author)
  comments: Comment[];
}

@Entity()
export class Post {
  @ManyToOne(() => User, user => user.posts)
  author: User;

  @OneToMany(() => Comment, comment => comment.post)
  comments: Comment[];
}

@Entity()
export class Comment {
  @ManyToOne(() => User, user => user.comments)
  author: User;

  @ManyToOne(() => Post, post => post.comments)
  post: Post;
}
```

---

## 🧾 Summary

| Design Phase | Activities | Output |
|--------------|------------|--------|
| Requirements | Identify entities, relationships | Business rules |
| Conceptual | High-level ER diagram | Entity types, relationships |
| Logical | Detailed ER diagram | Attributes, keys, constraints |
| Physical | Table creation scripts | SQL DDL statements |

---

## 🧩 Quick Interview Question

> **Q:** What's the difference between logical and physical database design?
> **A:** Logical design focuses on what data to store and relationships, physical design focuses on how to store it efficiently in a specific DBMS.
