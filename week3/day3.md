## ⚡ Triggers & Stored Procedures in PostgreSQL

Triggers and stored procedures are powerful database features that allow you to implement complex business logic directly in PostgreSQL. Triggers automatically execute in response to table events, while stored procedures provide reusable SQL code blocks. Today we explore both concepts with practical examples and best practices.

---

## 🔔 Database Triggers

### What is a Trigger?

A trigger is a special type of stored procedure that automatically executes when a specific event occurs on a table (INSERT, UPDATE, DELETE).

**Use Cases:**
- Audit logging
- Data validation
- Automatic calculations
- Maintaining denormalized data
- Enforcing business rules

### Trigger Types

| Trigger Type | Timing | Event | Description |
|--------------|--------|-------|-------------|
| **BEFORE** | Before the operation | INSERT/UPDATE/DELETE | Modify data before it's saved |
| **AFTER** | After the operation | INSERT/UPDATE/DELETE | Execute after data is saved |
| **INSTEAD OF** | Instead of the operation | INSERT/UPDATE/DELETE | Replace the operation |

### Basic Trigger Syntax

```sql
CREATE OR REPLACE FUNCTION trigger_function()
RETURNS TRIGGER AS $$
BEGIN
  -- Trigger logic here
  RETURN NEW; -- or OLD, or NULL
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_name
  {BEFORE | AFTER | INSTEAD OF} {INSERT | UPDATE | DELETE}
  ON table_name
  FOR EACH ROW
  EXECUTE FUNCTION trigger_function();
```

---

## 🧱 Practical Trigger Examples

### 1. Audit Logging Trigger

```sql
-- Create audit table
CREATE TABLE audit_log (
  id SERIAL PRIMARY KEY,
  table_name VARCHAR(50),
  record_id INT,
  action VARCHAR(10),
  old_values JSONB,
  new_values JSONB,
  user_id INT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Create audit trigger function
CREATE OR REPLACE FUNCTION audit_trigger()
RETURNS TRIGGER AS $$
BEGIN
  IF TG_OP = 'DELETE' THEN
    INSERT INTO audit_log (table_name, record_id, action, old_values, user_id)
    VALUES (TG_TABLE_NAME, OLD.id, 'DELETE', row_to_json(OLD), current_user_id());
    RETURN OLD;
  ELSIF TG_OP = 'UPDATE' THEN
    INSERT INTO audit_log (table_name, record_id, action, old_values, new_values, user_id)
    VALUES (TG_TABLE_NAME, NEW.id, 'UPDATE', row_to_json(OLD), row_to_json(NEW), current_user_id());
    RETURN NEW;
  ELSIF TG_OP = 'INSERT' THEN
    INSERT INTO audit_log (table_name, record_id, action, new_values, user_id)
    VALUES (TG_TABLE_NAME, NEW.id, 'INSERT', row_to_json(NEW), current_user_id());
    RETURN NEW;
  END IF;
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

-- Attach trigger to table
CREATE TRIGGER users_audit
  AFTER INSERT OR UPDATE OR DELETE ON users
  FOR EACH ROW
  EXECUTE FUNCTION audit_trigger();
```

### 2. Auto-Timestamp Trigger

```sql
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = CURRENT_TIMESTAMP;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to multiple tables
CREATE TRIGGER products_updated_at
  BEFORE UPDATE ON products
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER orders_updated_at
  BEFORE UPDATE ON orders
  FOR EACH ROW
  EXECUTE FUNCTION update_updated_at();
```

### 3. Data Validation Trigger

```sql
CREATE OR REPLACE FUNCTION validate_order()
RETURNS TRIGGER AS $$
BEGIN
  -- Check order total is positive
  IF NEW.total_amount <= 0 THEN
    RAISE EXCEPTION 'Order total must be positive';
  END IF;

  -- Check user exists and is active
  IF NOT EXISTS (SELECT 1 FROM users WHERE id = NEW.user_id AND active = true) THEN
    RAISE EXCEPTION 'Invalid or inactive user';
  END IF;

  -- Check sufficient inventory for all items
  IF NOT EXISTS (
    SELECT 1 FROM order_items oi
    JOIN products p ON oi.product_id = p.id
    WHERE oi.order_id = NEW.id
    GROUP BY oi.order_id
    HAVING SUM(oi.quantity) <= SUM(p.stock_quantity)
  ) THEN
    RAISE EXCEPTION 'Insufficient inventory for order';
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER validate_order_trigger
  BEFORE INSERT ON orders
  FOR EACH ROW
  EXECUTE FUNCTION validate_order();
```

### 4. Maintaining Denormalized Data

```sql
-- Table with denormalized user count
CREATE TABLE categories (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  product_count INT DEFAULT 0
);

CREATE OR REPLACE FUNCTION update_category_product_count()
RETURNS TRIGGER AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    UPDATE categories SET product_count = product_count + 1
    WHERE id = NEW.category_id;
    RETURN NEW;
  ELSIF TG_OP = 'DELETE' THEN
    UPDATE categories SET product_count = product_count - 1
    WHERE id = OLD.category_id;
    RETURN OLD;
  ELSIF TG_OP = 'UPDATE' THEN
    -- Handle category change
    IF OLD.category_id != NEW.category_id THEN
      UPDATE categories SET product_count = product_count - 1 WHERE id = OLD.category_id;
      UPDATE categories SET product_count = product_count + 1 WHERE id = NEW.category_id;
    END IF;
    RETURN NEW;
  END IF;
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER maintain_category_count
  AFTER INSERT OR UPDATE OR DELETE ON products
  FOR EACH ROW
  EXECUTE FUNCTION update_category_product_count();
```

---

## ⚙️ Stored Procedures

### What is a Stored Procedure?

A stored procedure is a precompiled collection of SQL statements stored in the database that can be executed repeatedly.

**Advantages:**
- ✅ Faster execution (precompiled)
- ✅ Reduced network traffic
- ✅ Code reusability
- ✅ Security (parameterized)
- ✅ Transaction control

### Creating Stored Procedures

```sql
CREATE OR REPLACE PROCEDURE procedure_name(
  parameter1 type,
  parameter2 type DEFAULT default_value
)
LANGUAGE plpgsql
AS $$
DECLARE
  variable_name type;
BEGIN
  -- Procedure logic
END;
$$;
```

### Complex Stored Procedure Example

```sql
CREATE OR REPLACE PROCEDURE process_monthly_billing(
  p_month DATE DEFAULT CURRENT_DATE
)
LANGUAGE plpgsql
AS $$
DECLARE
  user_record RECORD;
  billing_amount DECIMAL(10,2);
  billing_period_start DATE;
  billing_period_end DATE;
BEGIN
  -- Calculate billing period
  billing_period_start := date_trunc('month', p_month);
  billing_period_end := billing_period_start + interval '1 month' - interval '1 day';

  -- Process each active user
  FOR user_record IN
    SELECT id, name FROM users WHERE active = true
  LOOP
    -- Calculate billing amount (complex business logic)
    SELECT COALESCE(SUM(amount), 0) INTO billing_amount
    FROM transactions
    WHERE user_id = user_record.id
      AND transaction_date BETWEEN billing_period_start AND billing_period_end;

    -- Apply discounts
    IF billing_amount > 100 THEN
      billing_amount := billing_amount * 0.9; -- 10% discount
    END IF;

    -- Create invoice
    INSERT INTO invoices (user_id, amount, billing_period_start, billing_period_end, status)
    VALUES (user_record.id, billing_amount, billing_period_start, billing_period_end, 'pending');

    -- Log the billing
    INSERT INTO billing_log (user_id, amount, processed_at)
    VALUES (user_record.id, billing_amount, CURRENT_TIMESTAMP);
  END LOOP;

  -- Update billing cycle
  UPDATE billing_cycles SET last_processed = CURRENT_TIMESTAMP
  WHERE month = billing_period_start;

  COMMIT;
END;
$$;
```

### Calling Stored Procedures

```sql
-- Call procedure
CALL process_monthly_billing('2024-01-01');

-- Call with default parameter
CALL process_monthly_billing();

-- In TypeORM
await dataSource.query('CALL process_monthly_billing($1)', ['2024-01-01']);
```

### Functions vs Procedures

```sql
-- Function (returns value)
CREATE OR REPLACE FUNCTION calculate_discount(price DECIMAL, discount_percent INT)
RETURNS DECIMAL AS $$
BEGIN
  RETURN price * (1 - discount_percent / 100.0);
END;
$$ LANGUAGE plpgsql;

-- Usage
SELECT calculate_discount(100.00, 10); -- Returns 90.00

-- Procedure (no return value, can modify data)
CREATE OR REPLACE PROCEDURE apply_discount(product_id INT, discount_percent INT)
LANGUAGE plpgsql AS $$
BEGIN
  UPDATE products
  SET price = price * (1 - discount_percent / 100.0)
  WHERE id = product_id;
END;
$$;
```

---

## 🧱 TypeORM Integration

### Working with Triggers

```ts
// Migration to create triggers
export class CreateTriggers1640000000000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    // Create audit trigger function
    await queryRunner.query(`
      CREATE OR REPLACE FUNCTION audit_trigger()
      RETURNS TRIGGER AS $$
      BEGIN
        INSERT INTO audit_log (table_name, record_id, action, new_values)
        VALUES (TG_TABLE_NAME, NEW.id, TG_OP, row_to_json(NEW));
        RETURN NEW;
      END;
      $$ LANGUAGE plpgsql;
    `);

    // Attach to users table
    await queryRunner.query(`
      CREATE TRIGGER users_audit
      AFTER INSERT OR UPDATE OR DELETE ON users
      FOR EACH ROW EXECUTE FUNCTION audit_trigger();
    `);
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query('DROP TRIGGER IF EXISTS users_audit ON users;');
    await queryRunner.query('DROP FUNCTION IF EXISTS audit_trigger();');
  }
}
```

### Stored Procedure Service

```ts
@Injectable()
export class BillingService {
  constructor(private dataSource: DataSource) {}

  async processMonthlyBilling(month: Date): Promise<void> {
    await this.dataSource.query('CALL process_monthly_billing($1)', [month]);
  }

  async calculateDiscount(price: number, discountPercent: number): Promise<number> {
    const result = await this.dataSource.query(
      'SELECT calculate_discount($1, $2) as discounted_price',
      [price, discountPercent]
    );
    return result[0].discounted_price;
  }

  async applyDiscount(productId: number, discountPercent: number): Promise<void> {
    await this.dataSource.query('CALL apply_discount($1, $2)', [productId, discountPercent]);
  }
}
```

---

## ⚠️ Common Pitfalls & Solutions

### Trigger Performance Issues

**Problem:** Triggers fire on every row, slowing bulk operations.

```sql
-- Slow bulk insert with trigger
INSERT INTO products (name, price) VALUES
('Product 1', 10.00),
('Product 2', 20.00),
-- ... 1000 more rows
```

**Solution:** Conditionally disable triggers for bulk operations.

```sql
-- Disable trigger temporarily
ALTER TABLE products DISABLE TRIGGER update_product_count;

-- Bulk insert
INSERT INTO products (name, price) SELECT * FROM temp_products;

-- Re-enable trigger
ALTER TABLE products ENABLE TRIGGER update_product_count;

-- Update counts manually
UPDATE categories SET product_count = (
  SELECT COUNT(*) FROM products WHERE category_id = categories.id
);
```

### Recursive Trigger Calls

**Problem:** Trigger A updates table X, firing trigger B, which updates table Y, firing trigger A again.

**Solution:** Use `WHEN` conditions or `pg_trigger_depth()`.

```sql
CREATE OR REPLACE FUNCTION safe_trigger()
RETURNS TRIGGER AS $$
BEGIN
  -- Prevent recursive calls
  IF pg_trigger_depth() > 1 THEN
    RETURN NEW;
  END IF;

  -- Trigger logic
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

### Stored Procedure Error Handling

**Problem:** Poor error handling in procedures.

```sql
-- Bad: No error handling
CREATE PROCEDURE risky_procedure() AS $$
BEGIN
  UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
  UPDATE accounts SET balance = balance + 1000 WHERE id = 2;
END;
$$;

-- Good: Proper error handling
CREATE PROCEDURE safe_procedure() AS $$
BEGIN
  BEGIN
    UPDATE accounts SET balance = balance - 1000 WHERE id = 1;
    UPDATE accounts SET balance = balance + 1000 WHERE id = 2;
  EXCEPTION
    WHEN OTHERS THEN
      -- Log error
      INSERT INTO error_log (procedure_name, error_message, error_time)
      VALUES ('safe_procedure', SQLERRM, CURRENT_TIMESTAMP);
      -- Re-raise error
      RAISE;
  END;
END;
$$;
```

---

## 🧪 Testing Triggers & Procedures

### Setup Test Environment

```sql
CREATE TABLE test_users (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE test_audit (
  id SERIAL PRIMARY KEY,
  table_name VARCHAR(50),
  record_id INT,
  action VARCHAR(10),
  new_values JSONB,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### Create and Test Trigger

```sql
-- Create audit trigger
CREATE OR REPLACE FUNCTION test_audit_trigger()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO test_audit (table_name, record_id, action, new_values)
  VALUES (TG_TABLE_NAME, NEW.id, TG_OP, row_to_json(NEW));
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER test_users_audit
  AFTER INSERT OR UPDATE OR DELETE ON test_users
  FOR EACH ROW
  EXECUTE FUNCTION test_audit_trigger();

-- Test trigger
INSERT INTO test_users (name) VALUES ('Alice');
UPDATE test_users SET name = 'Alice Smith' WHERE id = 1;

-- Check audit log
SELECT * FROM test_audit ORDER BY created_at;
```

### Create and Test Stored Procedure

```sql
CREATE OR REPLACE PROCEDURE create_test_user(
  p_name VARCHAR(100),
  p_active BOOLEAN DEFAULT true
)
LANGUAGE plpgsql
AS $$
DECLARE
  user_id INT;
BEGIN
  INSERT INTO test_users (name, active) VALUES (p_name, p_active)
  RETURNING id INTO user_id;

  -- Log creation
  INSERT INTO test_audit (table_name, record_id, action, new_values)
  VALUES ('test_users', user_id, 'PROCEDURE_CREATE', jsonb_build_object('name', p_name));
END;
$$;

-- Test procedure
CALL create_test_user('Bob', true);
CALL create_test_user('Charlie');

-- Check results
SELECT * FROM test_users;
SELECT * FROM test_audit WHERE action = 'PROCEDURE_CREATE';
```

---

## 🚀 Performance Optimization

### Trigger Optimization

```sql
-- Use WHEN conditions to avoid unnecessary executions
CREATE TRIGGER optimized_trigger
  AFTER UPDATE OF status ON orders
  FOR EACH ROW
  WHEN (OLD.status != NEW.status)
  EXECUTE FUNCTION order_status_changed();

-- Index columns used in triggers
CREATE INDEX idx_orders_status_updated ON orders(status, updated_at);
```

### Stored Procedure Optimization

```sql
-- Use proper indexing for procedure queries
CREATE INDEX idx_transactions_user_date ON transactions(user_id, transaction_date);

-- Cache execution plans
PREPARE user_transactions AS
SELECT * FROM transactions WHERE user_id = $1 AND transaction_date > $2;

-- Execute prepared statement
EXECUTE user_transactions(1, '2024-01-01');
```

### Monitoring Trigger Performance

```sql
-- Check trigger execution time
SELECT
  schemaname,
  tablename,
  trigger_name,
  event_manipulation,
  action_timing,
  action_statement
FROM information_schema.triggers
WHERE event_object_table = 'your_table';

-- Monitor trigger impact
SELECT * FROM pg_stat_user_functions
WHERE funcname LIKE '%trigger%';
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Trigger | Automatic procedure on table events | `AFTER INSERT` trigger |
| Stored Procedure | Precompiled SQL program | `CREATE PROCEDURE process_order()` |
| BEFORE Trigger | Executes before data change | Validation triggers |
| AFTER Trigger | Executes after data change | Audit logging |
| INSTEAD OF Trigger | Replaces the operation | Views with DML |
| Trigger Function | PL/pgSQL function for triggers | `RETURNS TRIGGER` |

---

## 🔧 Management & Maintenance

### Managing Triggers

```sql
-- List all triggers
SELECT * FROM information_schema.triggers WHERE trigger_schema = 'public';

-- Disable trigger
ALTER TABLE users DISABLE TRIGGER users_audit;

-- Enable trigger
ALTER TABLE users ENABLE TRIGGER users_audit;

-- Drop trigger
DROP TRIGGER IF EXISTS users_audit ON users;
```

### Managing Stored Procedures

```sql
-- List procedures
SELECT routine_name FROM information_schema.routines
WHERE routine_type = 'PROCEDURE' AND routine_schema = 'public';

-- Drop procedure
DROP PROCEDURE IF EXISTS process_monthly_billing;

-- Modify procedure
CREATE OR REPLACE PROCEDURE process_monthly_billing(...) AS $$...$$;
```

### Debugging Triggers

```sql
-- Log trigger execution
CREATE OR REPLACE FUNCTION debug_trigger()
RETURNS TRIGGER AS $$
BEGIN
  RAISE NOTICE 'Trigger fired: % on table %', TG_OP, TG_TABLE_NAME;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

---

## 🧾 Summary

| Feature | Triggers | Stored Procedures |
|---------|----------|-------------------|
| **Execution** | Automatic on events | Manual call |
| **Return Value** | NEW/OLD row | Optional |
| **Use Case** | Data integrity, auditing | Business logic, batch processing |
| **Performance** | Can slow DML operations | Generally fast |
| **Maintenance** | Harder to debug | Easier to test |

---

## 🧩 Quick Interview Question

> **Q:** What's the difference between a BEFORE trigger and an AFTER trigger?

**A:** A BEFORE trigger executes before the data change is applied, allowing you to modify the NEW row data, while an AFTER trigger executes after the data change is complete, making it ideal for audit logging or cascading updates to other tables.
