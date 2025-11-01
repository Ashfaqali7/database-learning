## 👁️ Views, Materialized Views, & Stored Procedures

Today we explore database objects that extend SQL functionality: **Views** for simplified queries, **Materialized Views** for performance, and **Stored Procedures** for complex business logic. These tools help you write cleaner, faster database code.

---

## 👁️ Views — Virtual Tables

### What is a View?

A **view** is a virtual table based on a SQL query. It doesn't store data — it shows data from underlying tables.

**Think of it as:** A saved query you can treat like a table.

### Creating Views

```sql
-- Simple view
CREATE VIEW active_users AS
SELECT id, name, email, created_at
FROM users
WHERE active = true;

-- Complex view with joins
CREATE VIEW order_summary AS
SELECT
  o.id,
  u.name as customer_name,
  o.total_amount,
  o.status,
  COUNT(oi.id) as item_count
FROM orders o
JOIN users u ON o.user_id = u.id
LEFT JOIN order_items oi ON o.id = oi.order_id
GROUP BY o.id, u.name, o.total_amount, o.status;
```

### Using Views

```sql
-- Query view like a table
SELECT * FROM active_users WHERE created_at > '2023-01-01';

-- Join with views
SELECT au.name, os.total_amount
FROM active_users au
JOIN order_summary os ON au.id = os.customer_id;
```

### TypeORM with Views

```ts
// Create view in migration
await queryRunner.query(`
  CREATE VIEW user_post_stats AS
  SELECT
    u.id,
    u.name,
    COUNT(p.id) as post_count,
    MAX(p.created_at) as last_post_date
  FROM users u
  LEFT JOIN posts p ON u.id = p.user_id
  GROUP BY u.id, u.name
`);

// Query the view
const stats = await dataSource.query('SELECT * FROM user_post_stats');
```

---

## 🏗️ Materialized Views — Cached Results

### What is a Materialized View?

A **materialized view** stores the result of a query physically on disk. It's like a cache of query results.

**Key Difference from Regular Views:**
- ✅ Stores data (fast queries)
- ❌ Needs refreshing when data changes
- ✅ Better for expensive queries

### Creating Materialized Views

```sql
-- Create materialized view
CREATE MATERIALIZED VIEW monthly_sales AS
SELECT
  DATE_TRUNC('month', created_at) as month,
  SUM(amount) as total_sales,
  COUNT(*) as order_count
FROM orders
WHERE status = 'completed'
GROUP BY DATE_TRUNC('month', created_at)
ORDER BY month DESC;

-- Create indexes on materialized view
CREATE INDEX idx_monthly_sales_month ON monthly_sales(month);
```

### Refreshing Materialized Views

```sql
-- Refresh all data
REFRESH MATERIALIZED VIEW monthly_sales;

-- Refresh concurrently (doesn't lock the view)
REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_sales;
```

### When to Use Materialized Views

**Perfect for:**
- Complex aggregations
- Dashboard data
- Historical reports
- Data that changes infrequently

**Example Use Case:**
```sql
-- Daily analytics (refreshed nightly)
CREATE MATERIALIZED VIEW daily_analytics AS
SELECT
  DATE(created_at) as date,
  COUNT(DISTINCT user_id) as active_users,
  COUNT(*) as total_actions,
  AVG(session_duration) as avg_session
FROM user_events
GROUP BY DATE(created_at);
```

---

## ⚙️ Stored Procedures — Database Functions

### What is a Stored Procedure?

A **stored procedure** is a precompiled collection of SQL statements stored in the database.

**Benefits:**
- ✅ Faster execution
- ✅ Reduced network traffic
- ✅ Code reusability
- ✅ Security (users can't see logic)

### Creating Stored Procedures

```sql
CREATE OR REPLACE PROCEDURE create_user(
  p_name VARCHAR(100),
  p_email VARCHAR(150),
  p_password_hash VARCHAR(255)
)
LANGUAGE plpgsql
AS $$
DECLARE
  user_id INT;
BEGIN
  -- Insert user
  INSERT INTO users (name, email, password_hash)
  VALUES (p_name, p_email, p_password_hash)
  RETURNING id INTO user_id;

  -- Create default profile
  INSERT INTO profiles (user_id, bio)
  VALUES (user_id, 'Welcome to our platform!');

  -- Log the creation
  INSERT INTO audit_log (action, table_name, record_id, user_id)
  VALUES ('CREATE', 'users', user_id, user_id);

  COMMIT;
END;
$$;
```

### Calling Stored Procedures

```sql
-- Call the procedure
CALL create_user('John Doe', 'john@example.com', 'hashed_password');

-- In TypeORM
await dataSource.query('CALL create_user($1, $2, $3)', [
  'John Doe',
  'john@example.com',
  'hashed_password'
]);
```

### Stored Functions (Return Values)

```sql
CREATE OR REPLACE FUNCTION get_user_orders(user_id INT)
RETURNS TABLE (
  order_id INT,
  total_amount DECIMAL(10,2),
  status VARCHAR(20),
  created_at TIMESTAMP
)
LANGUAGE plpgsql
AS $$
BEGIN
  RETURN QUERY
  SELECT o.id, o.total_amount, o.status, o.created_at
  FROM orders o
  WHERE o.user_id = get_user_orders.user_id
  ORDER BY o.created_at DESC;
END;
$$;

-- Usage
SELECT * FROM get_user_orders(1);
```

---

## 🔄 Advanced View Techniques

### Updatable Views

```sql
-- Simple updatable view
CREATE VIEW active_products AS
SELECT id, name, price, stock
FROM products
WHERE active = true;

-- Update through view
UPDATE active_products SET price = 29.99 WHERE id = 1;
```

### Partitioned Views

```sql
-- Combine multiple tables
CREATE VIEW all_logs AS
SELECT 'error' as type, * FROM error_logs
UNION ALL
SELECT 'info' as type, * FROM info_logs
UNION ALL
SELECT 'debug' as type, * FROM debug_logs;
```

### Recursive Views

```sql
-- Employee hierarchy
CREATE RECURSIVE VIEW employee_hierarchy AS
SELECT id, name, manager_id, 1 as level
FROM employees
WHERE manager_id IS NULL

UNION ALL

SELECT e.id, e.name, e.manager_id, eh.level + 1
FROM employees e
JOIN employee_hierarchy eh ON e.manager_id = eh.id;
```

---

## 🧱 TypeORM Integration

### Working with Views

```ts
// Custom repository for views
@Injectable()
export class AnalyticsRepository {
  constructor(private dataSource: DataSource) {}

  async getUserStats(): Promise<any[]> {
    return await this.dataSource.query(`
      SELECT * FROM user_post_stats
      WHERE post_count > 0
      ORDER BY post_count DESC
    `);
  }

  async refreshAnalytics(): Promise<void> {
    await this.dataSource.query('REFRESH MATERIALIZED VIEW user_post_stats');
  }
}
```

### Stored Procedure Integration

```ts
// Service method calling stored procedure
@Injectable()
export class OrderService {
  constructor(private dataSource: DataSource) {}

  async processOrder(orderData: CreateOrderDto): Promise<number> {
    const result = await this.dataSource.query(
      'SELECT * FROM process_order($1, $2, $3)',
      [orderData.userId, orderData.items, orderData.total]
    );

    return result[0].order_id;
  }
}
```

---

## ⚠️ Common Pitfalls & Solutions

### View Performance Issues

**Problem:** Views can hide expensive operations.

```sql
-- Hidden expensive query
CREATE VIEW recent_orders AS
SELECT * FROM orders
WHERE created_at > CURRENT_DATE - INTERVAL '1 year'
ORDER BY created_at DESC;

-- User does additional filtering
SELECT * FROM recent_orders WHERE total_amount > 1000; -- Still scans all recent orders
```

**Solution:** Add indexes or use materialized views for expensive views.

### Materialized View Staleness

**Problem:** Data becomes outdated.

```sql
-- Old data
SELECT * FROM monthly_sales; -- Shows last refresh data
```

**Solution:** Schedule regular refreshes.

```sql
-- Refresh every hour
CREATE OR REPLACE FUNCTION refresh_monthly_sales()
RETURNS void
LANGUAGE sql
AS $$
  REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_sales;
$$;
```

### Stored Procedure Complexity

**Problem:** Business logic in database.

```sql
-- Too much logic in stored procedure
CREATE PROCEDURE complex_business_logic(...) AS $$
-- 200 lines of complex logic
$$;
```

**Solution:** Keep stored procedures focused on data operations, move complex business logic to application layer.

---

## 🧪 Testing Views & Procedures

### Setup Test Environment

```sql
-- Create test tables
CREATE TABLE test_users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  active BOOLEAN DEFAULT true
);

CREATE TABLE test_posts (
  id SERIAL PRIMARY KEY,
  user_id INT REFERENCES test_users(id),
  title VARCHAR(200),
  content TEXT
);

-- Insert test data
INSERT INTO test_users (name) VALUES ('Alice'), ('Bob'), ('Charlie');
INSERT INTO test_posts (user_id, title, content) VALUES
(1, 'Post 1', 'Content 1'),
(1, 'Post 2', 'Content 2'),
(2, 'Post 3', 'Content 3');
```

### Create and Test View

```sql
-- Create view
CREATE VIEW user_post_counts AS
SELECT
  u.id,
  u.name,
  COUNT(p.id) as post_count
FROM test_users u
LEFT JOIN test_posts p ON u.id = p.user_id
GROUP BY u.id, u.name;

-- Test view
SELECT * FROM user_post_counts ORDER BY post_count DESC;
```

### Create and Test Stored Procedure

```sql
CREATE OR REPLACE PROCEDURE add_post(
  p_user_id INT,
  p_title VARCHAR(200),
  p_content TEXT
)
LANGUAGE plpgsql
AS $$
BEGIN
  INSERT INTO test_posts (user_id, title, content)
  VALUES (p_user_id, p_title, p_content);
END;
$$;

-- Test procedure
CALL add_post(3, 'New Post', 'New content');
SELECT * FROM test_posts WHERE user_id = 3;
```

---

## 🚀 Performance Optimization

### View Optimization

```sql
-- Add indexes to underlying tables
CREATE INDEX idx_users_active_created ON users(active, created_at);

-- Use view-specific indexes (PostgreSQL allows this)
CREATE INDEX idx_active_users_view ON users(name, email) WHERE active = true;
```

### Materialized View Optimization

```sql
-- Add indexes to materialized view
CREATE MATERIALIZED VIEW product_stats AS
SELECT
  category,
  COUNT(*) as product_count,
  AVG(price) as avg_price,
  MIN(price) as min_price,
  MAX(price) as max_price
FROM products
GROUP BY category;

CREATE INDEX idx_product_stats_category ON product_stats(category);
CREATE INDEX idx_product_stats_avg_price ON product_stats(avg_price);
```

### Stored Procedure Optimization

```sql
-- Use proper indexing for stored procedure queries
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- Analyze execution
EXPLAIN ANALYZE CALL get_user_orders(1);
```

---

## 🧠 Key Interview Concepts

| Concept | Purpose | Example |
|---------|---------|---------|
| View | Virtual table from query | `CREATE VIEW active_users AS...` |
| Materialized View | Cached query results | `CREATE MATERIALIZED VIEW stats AS...` |
| Stored Procedure | Precompiled SQL program | `CREATE PROCEDURE process_order()...` |
| Updatable View | View that allows DML | `UPDATE view_name SET col = val` |
| Recursive View | Self-referencing queries | Employee hierarchy |

---

## 🔧 Maintenance & Management

### View Management

```sql
-- List all views
SELECT table_name FROM information_schema.views
WHERE table_schema = 'public';

-- Drop view
DROP VIEW IF EXISTS active_users;

-- Alter view (recreate)
CREATE OR REPLACE VIEW active_users AS
SELECT id, name, email FROM users WHERE active = true;
```

### Materialized View Management

```sql
-- Check last refresh
SELECT relname, last_autoanalyze, last_analyze
FROM pg_stat_user_tables
WHERE relname LIKE '%materialized%';

-- Manual refresh with timing
\timing on
REFRESH MATERIALIZED VIEW user_stats;
\timing off
```

### Stored Procedure Management

```sql
-- List procedures
SELECT routine_name FROM information_schema.routines
WHERE routine_type = 'PROCEDURE';

-- Drop procedure
DROP PROCEDURE IF EXISTS create_user;

-- Modify procedure
CREATE OR REPLACE PROCEDURE create_user(...) AS $$...$$;
```

---

## 🧾 Summary

| Object Type | Stores Data | Performance | Use Case |
|-------------|-------------|-------------|----------|
| Regular View | ❌ No | Same as query | Simplify complex queries |
| Materialized View | ✅ Yes | Fast (cached) | Expensive aggregations |
| Stored Procedure | ✅ Yes (logic) | Fast (compiled) | Complex business logic |

---

## 🧩 Quick Interview Question

> **Q:** What's the difference between a view and a materialized view?
> **A:** A view is virtual and always shows current data, while a materialized view stores data physically and needs refreshing to show updates.
