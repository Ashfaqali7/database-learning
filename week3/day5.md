## 🗂️ Database Partitioning & Sharding

As databases grow to millions or billions of records, traditional single-table approaches become inefficient. Partitioning and sharding are techniques to split large datasets across multiple storage units for better performance, scalability, and manageability. Today we explore PostgreSQL partitioning and distributed sharding strategies.

---

## 🧮 Database Partitioning

### What is Partitioning?

**Partitioning** divides a large table into smaller, more manageable pieces called partitions, while maintaining the appearance of a single table to applications.

**Benefits:**
- ✅ Faster queries on specific partitions
- ✅ Easier maintenance (backup, delete old data)
- ✅ Better index performance
- ✅ Improved vacuum performance

### PostgreSQL Partitioning Types

#### 1. Range Partitioning

**Partitions based on a range of values.**

```sql
-- Create partitioned table
CREATE TABLE sales (
  id SERIAL,
  sale_date DATE NOT NULL,
  customer_id INT,
  amount DECIMAL(10,2)
) PARTITION BY RANGE (sale_date);

-- Create partitions
CREATE TABLE sales_2023 PARTITION OF sales
FOR VALUES FROM ('2023-01-01') TO ('2024-01-01');

CREATE TABLE sales_2024 PARTITION OF sales
FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');

CREATE TABLE sales_2025 PARTITION OF sales
FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
```

#### 2. List Partitioning

**Partitions based on discrete values.**

```sql
-- Partition by region
CREATE TABLE orders (
  id SERIAL,
  customer_id INT,
  region VARCHAR(20),
  amount DECIMAL(10,2)
) PARTITION BY LIST (region);

CREATE TABLE orders_north PARTITION OF orders
FOR VALUES IN ('North', 'Northeast');

CREATE TABLE orders_south PARTITION OF orders
FOR VALUES IN ('South', 'Southeast');

CREATE TABLE orders_west PARTITION OF orders
FOR VALUES IN ('West', 'Southwest');

CREATE TABLE orders_east PARTITION OF orders
FOR VALUES IN ('East', 'Midwest');
```

#### 3. Hash Partitioning

**Distributes rows evenly using a hash function.**

```sql
-- Partition by customer_id hash
CREATE TABLE user_events (
  id SERIAL,
  user_id INT,
  event_type VARCHAR(50),
  event_data JSONB,
  created_at TIMESTAMP
) PARTITION BY HASH (user_id);

-- Create 4 partitions
CREATE TABLE user_events_0 PARTITION OF user_events
FOR VALUES WITH (MODULUS 4, REMAINDER 0);

CREATE TABLE user_events_1 PARTITION OF user_events
FOR VALUES WITH (MODULUS 4, REMAINDER 1);

CREATE TABLE user_events_2 PARTITION OF user_events
FOR VALUES WITH (MODULUS 4, REMAINDER 2);

CREATE TABLE user_events_3 PARTITION OF user_events
FOR VALUES WITH (MODULUS 4, REMAINDER 3);
```

---

## 🏗️ Implementing Partitioning in TypeORM

### Migration for Partitioned Tables

```ts
export class CreatePartitionedSalesTable1640000000000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    // Create partitioned table
    await queryRunner.query(`
      CREATE TABLE sales (
        id SERIAL,
        sale_date DATE NOT NULL,
        customer_id INT,
        amount DECIMAL(10,2)
      ) PARTITION BY RANGE (sale_date);
    `);

    // Create partitions
    await queryRunner.query(`
      CREATE TABLE sales_2024 PARTITION OF sales
      FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
    `);

    await queryRunner.query(`
      CREATE TABLE sales_2025 PARTITION OF sales
      FOR VALUES FROM ('2025-01-01') TO ('2026-01-01');
    `);

    // Create indexes on partitions
    await queryRunner.query(`
      CREATE INDEX idx_sales_2024_customer_date
      ON sales_2024(customer_id, sale_date);
    `);

    await queryRunner.query(`
      CREATE INDEX idx_sales_2025_customer_date
      ON sales_2025(customer_id, sale_date);
    `);
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query('DROP TABLE IF EXISTS sales CASCADE;');
  }
}
```

### Automatic Partition Creation

```ts
@Injectable()
export class PartitionManagerService {
  constructor(private dataSource: DataSource) {}

  async createMonthlyPartition(tableName: string, year: number, month: number): Promise<void> {
    const startDate = new Date(year, month - 1, 1);
    const endDate = new Date(year, month, 1);

    const partitionName = `${tableName}_${year}_${month.toString().padStart(2, '0')}`;

    await this.dataSource.query(`
      CREATE TABLE IF NOT EXISTS ${partitionName}
      PARTITION OF ${tableName}
      FOR VALUES FROM ('${startDate.toISOString().split('T')[0]}')
      TO ('${endDate.toISOString().split('T')[0]}');
    `);

    // Create indexes on new partition
    await this.dataSource.query(`
      CREATE INDEX IF NOT EXISTS idx_${partitionName}_date
      ON ${partitionName}(created_at);
    `);
  }

  async ensurePartitionExists(tableName: string, date: Date): Promise<void> {
    const year = date.getFullYear();
    const month = date.getMonth() + 1;

    const partitionName = `${tableName}_${year}_${month.toString().padStart(2, '0')}`;

    const exists = await this.dataSource.query(`
      SELECT EXISTS (
        SELECT 1 FROM pg_tables
        WHERE tablename = '${partitionName}'
      );
    `);

    if (!exists[0].exists) {
      await this.createMonthlyPartition(tableName, year, month);
    }
  }
}
```

---

## 🗂️ Database Sharding

### What is Sharding?

**Sharding** splits data across multiple database servers (shards), unlike partitioning which keeps data on the same server.

**When to Shard:**
- Single server can't handle the load
- Data exceeds single server capacity
- Geographic distribution needed
- Different data access patterns

### Sharding Strategies

#### 1. Hash-Based Sharding

```ts
export class HashShardingStrategy {
  private shards: string[] = ['shard1', 'shard2', 'shard3', 'shard4'];

  getShardId(userId: number): string {
    // Simple hash function
    const hash = this.simpleHash(userId.toString());
    return this.shards[Math.abs(hash) % this.shards.length];
  }

  private simpleHash(str: string): number {
    let hash = 0;
    for (let i = 0; i < str.length; i++) {
      const char = str.charCodeAt(i);
      hash = ((hash << 5) - hash) + char;
      hash = hash & hash; // Convert to 32-bit integer
    }
    return hash;
  }
}
```

#### 2. Range-Based Sharding

```ts
export class RangeShardingStrategy {
  private ranges: Array<{ min: number; max: number; shard: string }> = [
    { min: 1, max: 1000000, shard: 'shard1' },
    { min: 1000001, max: 2000000, shard: 'shard2' },
    { min: 2000001, max: 3000000, shard: 'shard3' },
    { min: 3000001, max: Number.MAX_SAFE_INTEGER, shard: 'shard4' }
  ];

  getShardId(userId: number): string {
    const range = this.ranges.find(r => userId >= r.min && userId <= r.max);
    return range?.shard || 'shard1';
  }
}
```

#### 3. Directory-Based Sharding

```ts
@Injectable()
export class DirectoryShardingService {
  constructor(private dataSource: DataSource) {}

  async getShardForUser(userId: number): Promise<string> {
    // Lookup shard in directory table
    const result = await this.dataSource.query(`
      SELECT shard_id FROM user_shard_directory
      WHERE user_id = $1
    `, [userId]);

    return result[0]?.shard_id || 'default_shard';
  }

  async assignUserToShard(userId: number, shardId: string): Promise<void> {
    await this.dataSource.query(`
      INSERT INTO user_shard_directory (user_id, shard_id)
      VALUES ($1, $2)
      ON CONFLICT (user_id) DO UPDATE SET shard_id = $2
    `, [userId, shardId]);
  }
}
```

---

## 🏢 Sharding Architecture

### Shard-Aware Application Layer

```ts
@Injectable()
export class ShardedDatabaseService {
  private shardConnections: Map<string, DataSource> = new Map();

  constructor(private shardingStrategy: HashShardingStrategy) {
    this.initializeShardConnections();
  }

  private initializeShardConnections(): void {
    // Initialize connections to each shard
    const shards = ['shard1', 'shard2', 'shard3', 'shard4'];

    for (const shard of shards) {
      const dataSource = new DataSource({
        type: 'postgres',
        host: `${shard}.database.internal`,
        port: 5432,
        database: 'ecommerce',
        username: 'app_user',
        password: process.env.DB_PASSWORD,
        // ... other config
      });

      this.shardConnections.set(shard, dataSource);
    }
  }

  async getConnectionForUser(userId: number): Promise<DataSource> {
    const shardId = this.shardingStrategy.getShardId(userId);
    const connection = this.shardConnections.get(shardId);

    if (!connection) {
      throw new Error(`No connection available for shard ${shardId}`);
    }

    return connection;
  }

  async executeOnShard<T>(
    userId: number,
    operation: (connection: DataSource) => Promise<T>
  ): Promise<T> {
    const connection = await this.getConnectionForUser(userId);
    return await operation(connection);
  }
}
```

### Sharded Repository Pattern

```ts
@Injectable()
export class ShardedUserRepository {
  constructor(private shardedDb: ShardedDatabaseService) {}

  async findById(userId: number): Promise<User> {
    return await this.shardedDb.executeOnShard(userId, async (connection) => {
      const userRepo = connection.getRepository(User);
      return await userRepo.findOne({
        where: { id: userId },
        relations: ['profile', 'orders']
      });
    });
  }

  async create(userData: Partial<User>): Promise<User> {
    // For new users, we need to choose a shard
    const userId = await this.generateUserId();
    const shardId = this.shardingStrategy.getShardId(userId);

    return await this.shardedDb.executeOnShard(userId, async (connection) => {
      const userRepo = connection.getRepository(User);
      const user = userRepo.create({ ...userData, id: userId });
      return await userRepo.save(user);
    });
  }

  private async generateUserId(): Promise<number> {
    // Implement distributed ID generation (Snowflake, etc.)
    return Date.now(); // Simplified
  }
}
```

---

## 🔄 Cross-Shard Queries

### Scatter-Gather Pattern

```ts
@Injectable()
export class AnalyticsService {
  constructor(private shardedDb: ShardedDatabaseService) {}

  async getTotalUsers(): Promise<number> {
    const shards = ['shard1', 'shard2', 'shard3', 'shard4'];
    const promises = shards.map(async (shardId) => {
      const connection = this.shardedDb.getShardConnection(shardId);
      const result = await connection.query('SELECT COUNT(*) as count FROM users');
      return parseInt(result[0].count);
    });

    const results = await Promise.all(promises);
    return results.reduce((sum, count) => sum + count, 0);
  }

  async getTopProducts(limit: number = 10): Promise<Product[]> {
    // This is complex - requires aggregating across shards
    const allProducts = await this.getProductsFromAllShards();

    // Sort and limit in application
    return allProducts
      .sort((a, b) => b.salesCount - a.salesCount)
      .slice(0, limit);
  }

  private async getProductsFromAllShards(): Promise<Product[]> {
    const shards = ['shard1', 'shard2', 'shard3', 'shard4'];
    const promises = shards.map(async (shardId) => {
      const connection = this.shardedDb.getShardConnection(shardId);
      return await connection.getRepository(Product).find({
        select: ['id', 'name', 'salesCount']
      });
    });

    const results = await Promise.all(promises);
    return results.flat();
  }
}
```

### Shard-Aware Service Layer

```ts
@Injectable()
export class OrderService {
  constructor(
    private shardedDb: ShardedDatabaseService,
    private inventoryService: InventoryService
  ) {}

  async createOrder(userId: number, orderData: CreateOrderDto): Promise<Order> {
    // All order data for a user goes to the same shard
    return await this.shardedDb.executeOnShard(userId, async (connection) => {
      return await connection.transaction(async (manager) => {
        // Validate inventory (might need cross-shard call)
        await this.validateInventory(orderData.items);

        // Create order
        const order = await manager.save(Order, {
          userId,
          totalAmount: orderData.total,
          items: orderData.items
        });

        // Update inventory
        await this.updateInventory(orderData.items);

        return order;
      });
    });
  }

  private async validateInventory(items: OrderItem[]): Promise<void> {
    // This might require checking inventory across shards
    // Implementation depends on how inventory is sharded
  }
}
```

---

## ⚖️ Partitioning vs Sharding

| Aspect | Partitioning | Sharding |
|--------|-------------|----------|
| **Scope** | Single database server | Multiple database servers |
| **Data Distribution** | Same server, different files | Different servers |
| **Query Complexity** | Transparent to application | Application must be shard-aware |
| **Scalability** | Limited by single server | Highly scalable |
| **Failure Impact** | Affects entire database | Isolated to one shard |
| **Maintenance** | Easier | More complex |
| **Cost** | Lower | Higher |

---

## 🧪 Testing Partitioning & Sharding

### Partitioning Tests

```sql
-- Test range partitioning
INSERT INTO sales (sale_date, customer_id, amount) VALUES
('2024-01-15', 1, 100.00),  -- Goes to sales_2024
('2024-06-15', 2, 200.00),  -- Goes to sales_2024
('2025-01-15', 3, 300.00);  -- Goes to sales_2025

-- Verify partitioning
SELECT
  schemaname,
  tablename,
  tableowner
FROM pg_tables
WHERE tablename LIKE 'sales%'
ORDER BY tablename;

-- Check partition sizes
SELECT
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size
FROM pg_tables
WHERE tablename LIKE 'sales_%'
ORDER BY tablename;
```

### Sharding Tests

```ts
describe('ShardingStrategy', () => {
  let strategy: HashShardingStrategy;

  beforeEach(() => {
    strategy = new HashShardingStrategy();
  });

  it('should distribute users evenly across shards', () => {
    const shardCounts = { shard1: 0, shard2: 0, shard3: 0, shard4: 0 };

    // Test with 1000 users
    for (let i = 1; i <= 1000; i++) {
      const shard = strategy.getShardId(i);
      shardCounts[shard]++;
    }

    // Each shard should have roughly 250 users (25% each)
    expect(shardCounts.shard1).toBeGreaterThan(200);
    expect(shardCounts.shard1).toBeLessThan(300);
    // Similar checks for other shards
  });

  it('should return same shard for same user', () => {
    const shard1 = strategy.getShardId(123);
    const shard2 = strategy.getShardId(123);

    expect(shard1).toBe(shard2);
  });
});
```

---

## 🚀 Performance Optimization

### Partition Pruning

```sql
-- Query automatically prunes irrelevant partitions
EXPLAIN SELECT * FROM sales WHERE sale_date >= '2024-01-01' AND sale_date < '2024-07-01';

-- Output shows only relevant partitions are scanned:
-- Partition Selector
--   Selected partitions: sales_2024
```

### Index Optimization for Partitions

```sql
-- Local indexes on partitions
CREATE INDEX idx_sales_2024_customer ON sales_2024(customer_id);
CREATE INDEX idx_sales_2025_customer ON sales_2025(customer_id);

-- Global index (PostgreSQL 11+)
CREATE INDEX idx_sales_customer ON sales(customer_id) GLOBAL;
```

### Shard Connection Pooling

```ts
// Configure connection pools for each shard
const shardConfig = {
  shard1: {
    type: 'postgres',
    host: 'shard1.db.internal',
    port: 5432,
    database: 'ecommerce',
    max: 20,  // Higher for busy shards
    min: 5,
    idleTimeoutMillis: 30000,
  },
  shard2: {
    // Similar config...
  }
};
```

---

## ⚠️ Common Challenges & Solutions

### 1. Cross-Shard Queries

**Problem:** Joins across shards are expensive or impossible.

```sql
-- Difficult: User data on one shard, orders on another
SELECT u.name, o.total FROM users u JOIN orders o ON u.id = o.user_id;
```

**Solutions:**
- Denormalize data (store user name in orders)
- Use application-side joins
- Implement summary tables

### 2. Rebalancing Shards

**Problem:** Some shards become hotter than others.

**Solutions:**
- Implement consistent hashing
- Use shard splitting/merging
- Plan for growth from the beginning

### 3. Distributed Transactions

**Problem:** ACID transactions across shards.

**Solutions:**
- Avoid cross-shard transactions
- Use saga pattern
- Implement eventual consistency

---

## 🧱 Migration Strategies

### From Single Table to Partitioned

```sql
-- Create partitioned table
CREATE TABLE orders_new (
  id SERIAL,
  customer_id INT,
  order_date DATE,
  amount DECIMAL(10,2)
) PARTITION BY RANGE (order_date);

-- Create partitions
CREATE TABLE orders_2023 PARTITION OF orders_new
FOR VALUES FROM ('2023-01-01') TO ('2024-01-01');

CREATE TABLE orders_2024 PARTITION OF orders_new
FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');

-- Migrate data
INSERT INTO orders_new SELECT * FROM orders;

-- Rename tables
ALTER TABLE orders RENAME TO orders_old;
ALTER TABLE orders_new RENAME TO orders;
```

### From Single Database to Sharded

```sql
-- 1. Create shard routing table
CREATE TABLE shard_routes (
  table_name VARCHAR(50),
  shard_key VARCHAR(50),
  shard_id VARCHAR(20),
  PRIMARY KEY (table_name, shard_key)
);

-- 2. Implement routing logic in application
-- 3. Gradually migrate data to shards
-- 4. Update application to use sharded queries
-- 5. Remove old single database
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Partitioning | Split table within one database | Range, List, Hash partitioning |
| Sharding | Split data across multiple databases | Hash-based, Range-based sharding |
| Partition Pruning | Query optimizer skips irrelevant partitions | Automatic in PostgreSQL |
| Shard Key | Column used to determine shard | user_id, customer_id |
| Cross-Shard Query | Query spanning multiple shards | Expensive, avoid when possible |
| Rebalancing | Redistributing data across shards | Required as data grows |

---

## 🔧 Monitoring & Maintenance

### Partition Monitoring

```sql
-- Check partition sizes
SELECT
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size,
  n_tup_ins,
  n_tup_upd,
  n_tup_del
FROM pg_stat_user_tables
WHERE tablename LIKE 'sales_%'
ORDER BY tablename;

-- Monitor partition growth
CREATE OR REPLACE FUNCTION check_partition_sizes()
RETURNS TABLE (partition_name text, size_mb numeric) AS $$
BEGIN
  RETURN QUERY
  SELECT
    schemaname || '.' || tablename,
    pg_total_relation_size(schemaname||'.'||tablename) / 1024 / 1024
  FROM pg_tables
  WHERE tablename LIKE 'sales_%'
  ORDER BY 2 DESC;
END;
$$ LANGUAGE plpgsql;
```

### Shard Monitoring

```sql
-- Create shard health check
CREATE OR REPLACE FUNCTION check_shard_health(shard_host text)
RETURNS json AS $$
DECLARE
  result json;
BEGIN
  -- Connect to shard and run health checks
  -- Return metrics like connection count, query latency, disk usage
  RETURN result;
END;
$$ LANGUAGE plpgsql;
```

---

## 🧾 Summary

| Strategy | Use Case | Complexity | Scalability |
|----------|----------|------------|-------------|
| **Partitioning** | Large tables on single server | Low | Medium |
| **Sharding** | Data exceeds single server | High | High |
| **Federation** | Different schemas per shard | Very High | Very High |

---

## 🧩 Quick Interview Question

> **Q:** What's the difference between database partitioning and sharding?

**A:** Partitioning splits a large table into smaller pieces within the same database server for better performance and maintenance, while sharding distributes data across multiple separate database servers for horizontal scalability. Partitioning is transparent to applications, but sharding requires application awareness of data distribution.
