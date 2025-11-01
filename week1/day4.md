## 🗃️ Basic SQL Operations

SQL (Structured Query Language) is the **language** you use to talk to databases. It's like giving commands to your database — "give me this data", "store this", "update that". The four basic operations are **CRUD**: Create, Read, Update, Delete.

Think of SQL as a **conversation** with your database.

---

## 🧮 The CRUD Operations

### 1. CREATE — INSERT Data

**Purpose:** Add new records to a table.

**Basic Syntax:**
```sql
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
```

**Example with Users Table:**
```sql
INSERT INTO users (name, email, age)
VALUES ('Ali', 'ali@gmail.com', 25);
```

**Insert Multiple Rows:**
```sql
INSERT INTO users (name, email, age) VALUES
('Ali', 'ali@gmail.com', 25),
('Sara', 'sara@gmail.com', 30),
('John', 'john@test.com', 22);
```

**Insert with Default Values:**
```sql
INSERT INTO orders (user_id, amount)
VALUES (1, 99.99);  -- status and created_at use defaults
```

---

### 2. READ — SELECT Data

**Purpose:** Retrieve data from tables.

**Basic Syntax:**
```sql
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

**Select All Columns:**
```sql
SELECT * FROM users;
```

**Select Specific Columns:**
```sql
SELECT name, email FROM users;
```

**With WHERE Filter:**
```sql
SELECT * FROM users WHERE age > 25;
```

**With ORDER BY:**
```sql
SELECT * FROM users ORDER BY name ASC;
```

**With LIMIT:**
```sql
SELECT * FROM users ORDER BY created_at DESC LIMIT 10;
```

---

### 3. UPDATE — Modify Data

**Purpose:** Change existing records.

**Basic Syntax:**
```sql
UPDATE table_name
SET column1 = value1, column2 = value2, ...
WHERE condition;
```

**Example:**
```sql
UPDATE users
SET age = 26, updated_at = CURRENT_TIMESTAMP
WHERE id = 1;
```

**Update Multiple Rows:**
```sql
UPDATE products
SET price = price * 1.1
WHERE category = 'electronics';
```

**⚠️ Important:** Always use WHERE, or you'll update ALL rows!

---

### 4. DELETE — Remove Data

**Purpose:** Remove records from a table.

**Basic Syntax:**
```sql
DELETE FROM table_name WHERE condition;
```

**Example:**
```sql
DELETE FROM users WHERE id = 5;
```

**Delete All Records:**
```sql
DELETE FROM logs WHERE created_at < '2023-01-01';
```

**⚠️ Important:** Use WHERE, or you'll delete ALL rows!

---

## 🔍 Advanced SELECT Queries

### WHERE with Multiple Conditions

```sql
SELECT * FROM users
WHERE age BETWEEN 20 AND 30
  AND status = 'active'
  AND email LIKE '%@gmail.com';
```

### Aggregate Functions

```sql
-- Count rows
SELECT COUNT(*) FROM users;

-- Sum values
SELECT SUM(amount) FROM orders;

-- Average
SELECT AVG(price) FROM products;

-- Minimum/Maximum
SELECT MIN(price), MAX(price) FROM products;

-- Group by category
SELECT category, COUNT(*), AVG(price)
FROM products
GROUP BY category;
```

### JOINs — Combine Data from Multiple Tables

```sql
-- Inner Join
SELECT u.name, o.amount, o.created_at
FROM users u
JOIN orders o ON u.id = o.user_id;

-- Left Join (include users with no orders)
SELECT u.name, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.name;
```

### Subqueries

```sql
-- Find users who have placed orders
SELECT * FROM users
WHERE id IN (
  SELECT DISTINCT user_id FROM orders
);

-- Find products more expensive than average
SELECT * FROM products
WHERE price > (SELECT AVG(price) FROM products);
```

---

## 🧱 Implementing CRUD in TypeORM + Nest.js

### 1. Entity Definition

```ts
// user.entity.ts
@Entity()
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  name: string;

  @Column()
  email: string;

  @Column()
  age: number;

  @Column({ default: 'active' })
  status: string;

  @OneToMany(() => Order, order => order.user)
  orders: Order[];
}

// order.entity.ts
@Entity()
export class Order {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  userId: number;

  @Column('decimal', { precision: 10, scale: 2 })
  amount: number;

  @Column({ default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @ManyToOne(() => User, user => user.orders)
  user: User;
}
```

### 2. Service with CRUD Operations

```ts
// user.service.ts
@Injectable()
export class UserService {
  constructor(
    @InjectRepository(User)
    private userRepo: Repository<User>,
  ) {}

  // CREATE
  async createUser(data: CreateUserDto): Promise<User> {
    const user = this.userRepo.create(data);
    return await this.userRepo.save(user);
  }

  // READ
  async getAllUsers(): Promise<User[]> {
    return await this.userRepo.find({
      relations: ['orders'],
      order: { createdAt: 'DESC' }
    });
  }

  async getUserById(id: number): Promise<User> {
    return await this.userRepo.findOne({
      where: { id },
      relations: ['orders']
    });
  }

  // UPDATE
  async updateUser(id: number, data: UpdateUserDto): Promise<User> {
    await this.userRepo.update(id, data);
    return await this.userRepo.findOneBy({ id });
  }

  // DELETE
  async deleteUser(id: number): Promise<void> {
    await this.userRepo.delete(id);
  }
}
```

### 3. Controller

```ts
// user.controller.ts
@Controller('users')
export class UserController {
  constructor(private userService: UserService) {}

  @Post()
  create(@Body() data: CreateUserDto) {
    return this.userService.createUser(data);
  }

  @Get()
  findAll() {
    return this.userService.getAllUsers();
  }

  @Get(':id')
  findOne(@Param('id') id: number) {
    return this.userService.getUserById(+id);
  }

  @Patch(':id')
  update(@Param('id') id: number, @Body() data: UpdateUserDto) {
    return this.userService.updateUser(+id, data);
  }

  @Delete(':id')
  remove(@Param('id') id: number) {
    return this.userService.deleteUser(+id);
  }
}
```

---

## 🔍 Using QueryBuilder for Complex Queries

TypeORM's QueryBuilder gives you SQL-like control:

```ts
// Complex query with joins and aggregations
const usersWithOrderStats = await this.userRepo
  .createQueryBuilder('user')
  .leftJoin('user.orders', 'order')
  .select([
    'user.id',
    'user.name',
    'COUNT(order.id) as orderCount',
    'SUM(order.amount) as totalSpent'
  ])
  .groupBy('user.id')
  .having('COUNT(order.id) > 0')
  .orderBy('totalSpent', 'DESC')
  .getRawMany();
```

---

## ⚠️ Common Mistakes & How to Avoid Them

### ❌ Mistake 1: SELECT * in Production

```sql
// Bad: Fetches unnecessary data
SELECT * FROM users;

// Good: Fetch only needed columns
SELECT id, name, email FROM users;
```

**Why?** Faster queries, less memory usage.

### ❌ Mistake 2: Forgetting WHERE in UPDATE/DELETE

```sql
// Dangerous: Updates ALL users
UPDATE users SET status = 'inactive';

// Safe: Update specific user
UPDATE users SET status = 'inactive' WHERE id = 5;
```

### ❌ Mistake 3: Not Using Prepared Statements

```ts
// Bad: SQL Injection vulnerable
const result = await dataSource.query(
  `SELECT * FROM users WHERE email = '${email}'`
);

// Good: Parameterized query
const result = await dataSource.query(
  `SELECT * FROM users WHERE email = $1`,
  [email]
);
```

### ❌ Mistake 4: N+1 Query Problem

```ts
// Bad: N+1 queries
const users = await userRepo.find(); // 1 query
for (const user of users) {
  user.orders = await orderRepo.find({ where: { userId: user.id } }); // N queries
}

// Good: Single query with join
const users = await userRepo.find({ relations: ['orders'] });
```

---

## 🧪 Testing CRUD Operations

### Setup Test Data

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(150) UNIQUE,
  age INT,
  status VARCHAR(20) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE orders (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES users(id),
  amount DECIMAL(10,2),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Insert test data
INSERT INTO users (name, email, age) VALUES
('Ali', 'ali@gmail.com', 25),
('Sara', 'sara@gmail.com', 30),
('John', 'john@test.com', 22);

INSERT INTO orders (user_id, amount) VALUES
(1, 99.99), (1, 149.50), (2, 79.99);
```

### Test Queries

```sql
-- Basic SELECT
SELECT * FROM users ORDER BY name;

-- JOIN query
SELECT u.name, COUNT(o.id) as order_count, SUM(o.amount) as total
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.name;

-- UPDATE with condition
UPDATE users SET age = age + 1 WHERE age < 30;

-- DELETE with subquery
DELETE FROM orders
WHERE user_id IN (
  SELECT id FROM users WHERE status = 'inactive'
);
```

---

## 🚀 Performance Tips

### 1. Use Indexes for WHERE/JOIN Columns

```sql
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_orders_user_id ON orders(user_id);
```

### 2. Use LIMIT for Large Result Sets

```sql
SELECT * FROM logs ORDER BY created_at DESC LIMIT 100;
```

### 3. Batch Operations

```sql
-- Instead of multiple inserts
INSERT INTO users (name, email) VALUES ('User1', 'user1@test.com');
INSERT INTO users (name, email) VALUES ('User2', 'user2@test.com');

-- Use batch insert
INSERT INTO users (name, email) VALUES
('User1', 'user1@test.com'),
('User2', 'user2@test.com');
```

---

## 🧠 Key Interview Concepts

| Operation | Purpose | SQL Example | TypeORM Method |
|-----------|---------|-------------|----------------|
| CREATE | Insert data | `INSERT INTO users...` | `repo.save()` |
| READ | Query data | `SELECT * FROM users` | `repo.find()` |
| UPDATE | Modify data | `UPDATE users SET...` | `repo.update()` |
| DELETE | Remove data | `DELETE FROM users...` | `repo.delete()` |

---

## 🔍 GROUP BY and HAVING

```sql
-- Group orders by user and show totals
SELECT user_id, COUNT(*), SUM(amount), AVG(amount)
FROM orders
GROUP BY user_id
HAVING SUM(amount) > 100;
```

---

## 🧾 Summary

| Operation | Purpose | Basic Syntax | TypeORM |
|-----------|---------|--------------|---------|
| INSERT | Add records | `INSERT INTO table VALUES (...)` | `repo.save()` |
| SELECT | Read records | `SELECT cols FROM table WHERE...` | `repo.find()` |
| UPDATE | Modify records | `UPDATE table SET col=val WHERE...` | `repo.update()` |
| DELETE | Remove records | `DELETE FROM table WHERE...` | `repo.delete()` |

---

## 🧩 Quick Interview Question

> **Q:** What's the difference between WHERE and HAVING clauses?
> **A:** WHERE filters rows before grouping, HAVING filters groups after GROUP BY operations.
