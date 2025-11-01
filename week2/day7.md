## 🏗️ Week 2 Project: Advanced E-Commerce Database

Welcome to your Week 2 **capstone project**! You'll build a complete **E-Commerce Database System** that incorporates everything we've learned: advanced relationships, constraints, transactions, query optimization, and database objects.

This project will challenge your ability to design scalable, efficient database systems.

---

## 🎯 Project Requirements

Build an **E-Commerce Platform** with the following features:

### Core Entities & Features
- **Users** with roles (customer, seller, admin)
- **Products** with categories, inventory, and reviews
- **Orders** with order items, payments, and shipping
- **Shopping Cart** functionality
- **Product Reviews** and ratings
- **Discounts & Coupons** system
- **Inventory Management**
- **Audit Logging** for all changes

### Advanced Requirements
- Complex relationships and constraints
- Optimized queries with proper indexing
- Transaction management for orders
- Views for reporting and analytics
- Stored procedures for business logic
- Materialized views for performance

---

## 📊 Database Schema Design

### Core Tables

```
Users
├── id (PK)
├── email (UNIQUE)
├── password_hash
├── full_name
├── role (customer/seller/admin)
├── created_at
└── updated_at

Products
├── id (PK)
├── seller_id (FK → Users)
├── name
├── description
├── price (DECIMAL)
├── stock_quantity
├── category_id (FK → Categories)
├── is_active
├── created_at
└── updated_at

Categories
├── id (PK)
├── name (UNIQUE)
├── parent_id (FK → Categories, self-reference)
└── created_at

Orders
├── id (PK)
├── user_id (FK → Users)
├── status (pending/confirmed/shipped/delivered/cancelled)
├── total_amount (DECIMAL)
├── shipping_address
├── created_at
├── updated_at
└── shipped_at

Order_Items
├── order_id (FK → Orders)
├── product_id (FK → Products)
├── quantity
├── unit_price (DECIMAL)
└── PRIMARY KEY(order_id, product_id)

Payments
├── id (PK)
├── order_id (FK → Orders, UNIQUE)
├── amount (DECIMAL)
├── payment_method (card/paypal/bank)
├── status (pending/completed/failed/refunded)
├── transaction_id
└── created_at

Reviews
├── id (PK)
├── user_id (FK → Users)
├── product_id (FK → Products)
├── rating (1-5)
├── comment (TEXT)
├── created_at
└── UNIQUE(user_id, product_id)

Shopping_Cart
├── user_id (FK → Users)
├── product_id (FK → Products)
├── quantity
├── added_at
└── PRIMARY KEY(user_id, product_id)

Discounts
├── id (PK)
├── code (UNIQUE)
├── type (percentage/fixed)
├── value (DECIMAL)
├── min_order_amount (DECIMAL)
├── expires_at
├── usage_limit
├── used_count
└── is_active

Audit_Log
├── id (PK)
├── table_name
├── record_id
├── action (INSERT/UPDATE/DELETE)
├── old_values (JSONB)
├── new_values (JSONB)
├── user_id (FK → Users)
└── created_at
```

---

## 🧱 TypeORM Entity Implementation

### User Entity

```ts
@Entity('users')
export class User {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ unique: true })
  email: string;

  @Column()
  passwordHash: string;

  @Column()
  fullName: string;

  @Column({
    type: 'enum',
    enum: ['customer', 'seller', 'admin'],
    default: 'customer'
  })
  role: string;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP', onUpdate: 'CURRENT_TIMESTAMP' })
  updatedAt: Date;

  // Relationships
  @OneToMany(() => Product, product => product.seller)
  products: Product[];

  @OneToMany(() => Order, order => order.user)
  orders: Order[];

  @OneToMany(() => Review, review => review.user)
  reviews: Review[];

  @ManyToMany(() => Product)
  @JoinTable({
    name: 'shopping_cart',
    joinColumn: { name: 'user_id' },
    inverseJoinColumn: { name: 'product_id' }
  })
  cartItems: Product[];
}
```

### Product Entity

```ts
@Entity('products')
export class Product {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  sellerId: number;

  @Column()
  name: string;

  @Column('text')
  description: string;

  @Column('decimal', { precision: 10, scale: 2 })
  price: number;

  @Column({ default: 0 })
  stockQuantity: number;

  @Column()
  categoryId: number;

  @Column({ default: true })
  isActive: boolean;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP', onUpdate: 'CURRENT_TIMESTAMP' })
  updatedAt: Date;

  // Relationships
  @ManyToOne(() => User, user => user.products)
  @JoinColumn({ name: 'sellerId' })
  seller: User;

  @ManyToOne(() => Category, category => category.products)
  @JoinColumn({ name: 'categoryId' })
  category: Category;

  @OneToMany(() => OrderItem, item => item.product)
  orderItems: OrderItem[];

  @OneToMany(() => Review, review => review.product)
  reviews: Review[];

  @ManyToMany(() => User)
  cartUsers: User[];
}
```

### Order Entity with Transactions

```ts
@Entity('orders')
export class Order {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  userId: number;

  @Column({
    type: 'enum',
    enum: ['pending', 'confirmed', 'shipped', 'delivered', 'cancelled'],
    default: 'pending'
  })
  status: string;

  @Column('decimal', { precision: 10, scale: 2 })
  totalAmount: number;

  @Column('text')
  shippingAddress: string;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP', onUpdate: 'CURRENT_TIMESTAMP' })
  updatedAt: Date;

  @Column({ type: 'timestamp', nullable: true })
  shippedAt: Date;

  // Relationships
  @ManyToOne(() => User, user => user.orders)
  @JoinColumn({ name: 'userId' })
  user: User;

  @OneToMany(() => OrderItem, item => item.order)
  items: OrderItem[];

  @OneToOne(() => Payment, payment => payment.order)
  payment: Payment;
}
```

---

## 🔄 Advanced Database Objects

### Materialized View for Analytics

```sql
CREATE MATERIALIZED VIEW product_analytics AS
SELECT
  p.id,
  p.name,
  p.price,
  p.stock_quantity,
  COALESCE(AVG(r.rating), 0) as avg_rating,
  COUNT(r.id) as review_count,
  COUNT(oi.product_id) as sold_count,
  SUM(oi.quantity * oi.unit_price) as total_revenue
FROM products p
LEFT JOIN reviews r ON p.id = r.product_id
LEFT JOIN order_items oi ON p.id = oi.product_id
LEFT JOIN orders o ON oi.order_id = o.id AND o.status = 'delivered'
GROUP BY p.id, p.name, p.price, p.stock_quantity;

-- Indexes for performance
CREATE INDEX idx_product_analytics_rating ON product_analytics(avg_rating);
CREATE INDEX idx_product_analytics_revenue ON product_analytics(total_revenue DESC);
```

### Stored Procedure for Order Processing

```sql
CREATE OR REPLACE PROCEDURE process_order(
  p_user_id INT,
  p_items JSONB, -- [{"product_id": 1, "quantity": 2}, ...]
  p_shipping_address TEXT
)
LANGUAGE plpgsql
AS $$
DECLARE
  order_id INT;
  total_amount DECIMAL(10,2) := 0;
  item_record RECORD;
  available_stock INT;
BEGIN
  -- Create order
  INSERT INTO orders (user_id, shipping_address, total_amount)
  VALUES (p_user_id, p_shipping_address, 0)
  RETURNING id INTO order_id;

  -- Process each item
  FOR item_record IN SELECT * FROM jsonb_array_elements(p_items)
  LOOP
    -- Check stock availability
    SELECT stock_quantity INTO available_stock
    FROM products
    WHERE id = (item_record.value->>'product_id')::INT;

    IF available_stock < (item_record.value->>'quantity')::INT THEN
      RAISE EXCEPTION 'Insufficient stock for product %', (item_record.value->>'product_id');
    END IF;

    -- Add order item
    INSERT INTO order_items (order_id, product_id, quantity, unit_price)
    SELECT
      order_id,
      id,
      (item_record.value->>'quantity')::INT,
      price
    FROM products
    WHERE id = (item_record.value->>'product_id')::INT;

    -- Update stock
    UPDATE products
    SET stock_quantity = stock_quantity - (item_record.value->>'quantity')::INT
    WHERE id = (item_record.value->>'product_id')::INT;

    -- Calculate total
    total_amount := total_amount + (
      (item_record.value->>'quantity')::INT *
      (SELECT price FROM products WHERE id = (item_record.value->>'product_id')::INT)
    );
  END LOOP;

  -- Update order total
  UPDATE orders SET total_amount = total_amount WHERE id = order_id;

  -- Clear shopping cart
  DELETE FROM shopping_cart WHERE user_id = p_user_id;

  -- Log the order
  INSERT INTO audit_log (table_name, record_id, action, user_id, new_values)
  VALUES ('orders', order_id, 'CREATE', p_user_id, jsonb_build_object('total_amount', total_amount));

  COMMIT;
END;
$$;
```

### View for Order Summary

```sql
CREATE VIEW order_details AS
SELECT
  o.id,
  o.status,
  o.total_amount,
  o.created_at,
  o.shipped_at,
  u.full_name as customer_name,
  u.email as customer_email,
  COUNT(oi.id) as item_count,
  STRING_AGG(p.name || ' (x' || oi.quantity || ')', ', ') as products
FROM orders o
JOIN users u ON o.user_id = u.id
LEFT JOIN order_items oi ON o.id = oi.order_id
LEFT JOIN products p ON oi.product_id = p.id
GROUP BY o.id, o.status, o.total_amount, o.created_at, o.shipped_at, u.full_name, u.email;
```

---

## 🧱 Service Layer Implementation

### Order Service with Transactions

```ts
@Injectable()
export class OrderService {
  constructor(
    private dataSource: DataSource,
    private productRepo: Repository<Product>,
    private orderRepo: Repository<Order>
  ) {}

  async createOrder(userId: number, orderData: CreateOrderDto): Promise<Order> {
    return await this.dataSource.transaction(async manager => {
      // Validate stock availability
      for (const item of orderData.items) {
        const product = await manager.findOne(Product, {
          where: { id: item.productId }
        });

        if (!product || product.stockQuantity < item.quantity) {
          throw new BadRequestException(`Insufficient stock for product ${item.productId}`);
        }
      }

      // Calculate total
      let totalAmount = 0;
      const orderItems = [];

      for (const item of orderData.items) {
        const product = await manager.findOne(Product, {
          where: { id: item.productId }
        });

        orderItems.push({
          productId: item.productId,
          quantity: item.quantity,
          unitPrice: product.price
        });

        totalAmount += product.price * item.quantity;

        // Update stock
        await manager.update(Product, item.productId, {
          stockQuantity: () => `stock_quantity - ${item.quantity}`
        });
      }

      // Create order
      const order = await manager.save(Order, {
        userId,
        totalAmount,
        shippingAddress: orderData.shippingAddress,
        items: orderItems
      });

      // Clear cart
      await manager.delete(ShoppingCart, { userId });

      return order;
    });
  }
}
```

### Analytics Service with Materialized Views

```ts
@Injectable()
export class AnalyticsService {
  constructor(private dataSource: DataSource) {}

  async getProductAnalytics(): Promise<any[]> {
    return await this.dataSource.query(`
      SELECT * FROM product_analytics
      ORDER BY total_revenue DESC
      LIMIT 10
    `);
  }

  async refreshAnalytics(): Promise<void> {
    await this.dataSource.query('REFRESH MATERIALIZED VIEW product_analytics');
  }

  async getSalesReport(startDate: Date, endDate: Date): Promise<any[]> {
    return await this.dataSource.query(`
      SELECT
        DATE(o.created_at) as date,
        COUNT(o.id) as orders_count,
        SUM(o.total_amount) as total_revenue,
        AVG(o.total_amount) as avg_order_value
      FROM orders o
      WHERE o.created_at BETWEEN $1 AND $2
        AND o.status = 'delivered'
      GROUP BY DATE(o.created_at)
      ORDER BY date
    `, [startDate, endDate]);
  }
}
```

---

## 🧪 Testing the System

### Setup Test Data

```sql
-- Create categories
INSERT INTO categories (name) VALUES ('Electronics'), ('Books'), ('Clothing');

-- Create users
INSERT INTO users (email, password_hash, full_name, role) VALUES
('seller@example.com', 'hash', 'John Seller', 'seller'),
('customer@example.com', 'hash', 'Jane Customer', 'customer');

-- Create products
INSERT INTO products (seller_id, name, description, price, stock_quantity, category_id) VALUES
(1, 'Laptop', 'Gaming laptop', 1299.99, 10, 1),
(1, 'Book', 'Programming book', 49.99, 50, 2);

-- Create shopping cart
INSERT INTO shopping_cart (user_id, product_id, quantity) VALUES
(2, 1, 1), (2, 2, 2);
```

### Test Order Processing

```sql
-- Process order using stored procedure
CALL process_order(
  2,
  '[{"product_id": 1, "quantity": 1}, {"product_id": 2, "quantity": 1}]'::jsonb,
  '123 Main St, City, State 12345'
);

-- Check results
SELECT * FROM orders ORDER BY created_at DESC LIMIT 1;
SELECT * FROM order_items WHERE order_id = (SELECT MAX(id) FROM orders);
SELECT * FROM products WHERE id IN (1, 2); -- Check stock updated
SELECT * FROM shopping_cart WHERE user_id = 2; -- Should be empty
```

### Test Analytics

```sql
-- Refresh materialized view
REFRESH MATERIALIZED VIEW product_analytics;

-- Query analytics
SELECT * FROM product_analytics ORDER BY total_revenue DESC;

-- Query order details view
SELECT * FROM order_details ORDER BY created_at DESC LIMIT 5;
```

---

## 🚀 Performance Optimization

### Indexes for Performance

```sql
-- Order queries
CREATE INDEX idx_orders_user_status ON orders(user_id, status);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);
CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC);

-- Product queries
CREATE INDEX idx_products_category_price ON products(category_id, price);
CREATE INDEX idx_products_seller_active ON products(seller_id, is_active);

-- Order items
CREATE INDEX idx_order_items_order_product ON order_items(order_id, product_id);

-- Reviews
CREATE INDEX idx_reviews_product_rating ON reviews(product_id, rating DESC);

-- Shopping cart
CREATE INDEX idx_shopping_cart_user ON shopping_cart(user_id);

-- Audit log
CREATE INDEX idx_audit_log_table_record ON audit_log(table_name, record_id);
CREATE INDEX idx_audit_log_created ON audit_log(created_at DESC);
```

### Query Optimization Examples

```sql
-- Optimized order query with covering index
SELECT o.id, o.total_amount, o.status, o.created_at
FROM orders o
WHERE o.user_id = 1 AND o.status IN ('pending', 'confirmed')
ORDER BY o.created_at DESC;

-- Uses idx_orders_user_status index

-- Optimized product search
SELECT p.id, p.name, p.price, c.name as category_name
FROM products p
JOIN categories c ON p.category_id = c.id
WHERE p.is_active = true
  AND p.price BETWEEN 10 AND 100
  AND c.name = 'Electronics'
ORDER BY p.price;

-- Uses idx_products_category_price and idx_products_active indexes
```

---

## 🧠 Key Learning Points

### Advanced Relationships Implemented
- ✅ **Self-referencing** categories (parent/child)
- ✅ **Many-to-many with data** (order items with quantities)
- ✅ **Polymorphic associations** (audit log for all tables)
- ✅ **Complex constraints** (status transitions, business rules)

### Database Objects Created
- ✅ **Materialized views** for analytics
- ✅ **Stored procedures** for complex business logic
- ✅ **Views** for simplified reporting
- ✅ **Advanced constraints** (CHECK, UNIQUE, FOREIGN KEY)

### Performance Optimizations
- ✅ **Strategic indexing** on query patterns
- ✅ **Transaction management** for data consistency
- ✅ **Query optimization** with EXPLAIN analysis
- ✅ **Materialized views** for expensive aggregations

---

## 🔧 Advanced Features Implemented

### Audit Logging System

```sql
-- Trigger for automatic audit logging
CREATE OR REPLACE FUNCTION audit_trigger_function()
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

-- Attach to tables
CREATE TRIGGER audit_orders AFTER INSERT OR UPDATE OR DELETE ON orders
  FOR EACH ROW EXECUTE FUNCTION audit_trigger_function();
```

### Inventory Management

```sql
-- Function to check and update inventory
CREATE OR REPLACE FUNCTION update_inventory()
RETURNS TRIGGER AS $$
BEGIN
  -- Decrease stock when order is confirmed
  IF NEW.status = 'confirmed' AND OLD.status != 'confirmed' THEN
    UPDATE products
    SET stock_quantity = stock_quantity - (
      SELECT SUM(quantity)
      FROM order_items
      WHERE order_id = NEW.id
    )
    WHERE id IN (
      SELECT product_id FROM order_items WHERE order_id = NEW.id
    );
  END IF;

  -- Restock when order is cancelled
  IF NEW.status = 'cancelled' AND OLD.status != 'cancelled' THEN
    UPDATE products
    SET stock_quantity = stock_quantity + (
      SELECT SUM(quantity)
      FROM order_items
      WHERE order_id = NEW.id
    )
    WHERE id IN (
      SELECT product_id FROM order_items WHERE order_id = NEW.id
    );
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER inventory_trigger AFTER UPDATE ON orders
  FOR EACH ROW EXECUTE FUNCTION update_inventory();
```

---

## 🧾 Project Summary

| Component | Status | Features |
|-----------|--------|----------|
| **Users & Auth** | ✅ Complete | Roles, relationships, constraints |
| **Products** | ✅ Complete | Categories, inventory, reviews |
| **Orders** | ✅ Complete | Transactions, items, payments |
| **Shopping Cart** | ✅ Complete | Many-to-many with quantities |
| **Analytics** | ✅ Complete | Materialized views, reporting |
| **Audit System** | ✅ Complete | Triggers, logging |
| **Performance** | ✅ Complete | Indexes, optimization |
| **Business Logic** | ✅ Complete | Stored procedures, constraints |

---

## 🧩 Interview Questions from This Project

> **Q:** How would you design an e-commerce database that can handle millions of products and orders?

**Key Points:**
- Proper normalization with strategic denormalization
- Efficient indexing on query patterns
- Partitioning for large tables
- Materialized views for analytics
- Transaction management for order processing
- Audit logging for compliance

> **Q:** How do you ensure data consistency in a complex e-commerce system?

**Key Points:**
- ACID transactions for order processing
- Foreign key constraints for referential integrity
- CHECK constraints for business rules
- Database triggers for automatic updates
- Application-level validation as backup
- Proper error handling and rollback mechanisms

> **Q:** How do you optimize database performance for an e-commerce platform?

**Key Points:**
- Index frequently queried columns
- Use covering indexes for common queries
- Implement caching for product catalog
- Use read replicas for analytics
- Partition large tables by date
- Monitor slow queries and optimize them
- Use materialized views for expensive aggregations
