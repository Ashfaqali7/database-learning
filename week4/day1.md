## 🚀 Advanced Database Scaling & Partitioning

Building on Week 3's partitioning basics, today we explore advanced scaling techniques for massive databases. We'll cover horizontal scaling strategies, distributed database architectures, and real-world scaling patterns used by companies like Uber, Netflix, and Facebook.

---

## 🏗️ Horizontal Scaling Fundamentals

### Vertical vs Horizontal Scaling

| Aspect | Vertical Scaling | Horizontal Scaling |
|--------|------------------|-------------------|
| **Definition** | Add more power to single server | Add more servers |
| **Hardware** | CPU, RAM, Storage | Multiple commodity servers |
| **Cost** | Expensive (diminishing returns) | Cost-effective (linear scaling) |
| **Complexity** | Low | High |
| **Limits** | Hardware constraints | Theoretically unlimited |
| **Examples** | PostgreSQL on bigger server | Cassandra, MongoDB clusters |

### Database Sharding Strategies

#### 1. Hash-Based Sharding

**Distributes data evenly using consistent hashing.**

```ts
export class ConsistentHashSharding {
  private servers: string[] = ['db1', 'db2', 'db3', 'db4'];
  private virtualNodes = 100; // Virtual nodes per server

  getShard(userId: number): string {
    // Simple hash function
    const hash = this.fnv1aHash(userId.toString());
    const virtualNode = hash % (this.servers.length * this.virtualNodes);
    const serverIndex = Math.floor(virtualNode / this.virtualNodes);
    return this.servers[serverIndex];
  }

  private fnv1aHash(str: string): number {
    let hash = 2166136261;
    for (let i = 0; i < str.length; i++) {
      hash ^= str.charCodeAt(i);
      hash *= 16777619;
      hash = hash >>> 0; // Convert to 32-bit unsigned
    }
    return hash;
  }

  // Handle server addition/removal
  addServer(server: string): void {
    this.servers.push(server);
    // In real implementation, redistribute data
  }

  removeServer(server: string): void {
    const index = this.servers.indexOf(server);
    if (index > -1) {
      this.servers.splice(index, 1);
      // In real implementation, redistribute data
    }
  }
}
```

#### 2. Range-Based Sharding

**Shards based on data ranges (good for time-series data).**

```ts
export class RangeBasedSharding {
  private ranges: Array<{ min: number; max: number; shard: string }> = [
    { min: 1, max: 1000000, shard: 'shard_2023' },
    { min: 1000001, max: 2000000, shard: 'shard_2024_q1' },
    { min: 2000001, max: 3000000, shard: 'shard_2024_q2' },
    { min: 3000001, max: Number.MAX_SAFE_INTEGER, shard: 'shard_future' }
  ];

  getShard(userId: number): string {
    const range = this.ranges.find(r => userId >= r.min && userId <= r.max);
    return range?.shard || 'shard_default';
  }

  // Dynamic range splitting
  splitRange(shardId: string, splitPoint: number): void {
    const rangeIndex = this.ranges.findIndex(r => r.shard === shardId);
    if (rangeIndex === -1) return;

    const originalRange = this.ranges[rangeIndex];
    const newShardId = `${shardId}_split`;

    // Split the range
    this.ranges.splice(rangeIndex, 1,
      { min: originalRange.min, max: splitPoint - 1, shard: shardId },
      { min: splitPoint, max: originalRange.max, shard: newShardId }
    );
  }
}
```

#### 3. Directory-Based Sharding

**Uses a lookup table to determine shard location.**

```ts
@Injectable()
export class DirectoryShardingService {
  constructor(private dataSource: DataSource) {}

  async getShardForEntity(entityType: string, entityId: number): Promise<string> {
    const result = await this.dataSource.query(`
      SELECT shard_id FROM shard_directory
      WHERE entity_type = $1 AND entity_id = $2
    `, [entityType, entityId]);

    return result[0]?.shard_id || await this.assignNewShard(entityType, entityId);
  }

  private async assignNewShard(entityType: string, entityId: number): Promise<string> {
    // Implement shard assignment logic
    const availableShards = await this.getAvailableShards();
    const shardId = this.selectShard(availableShards);

    await this.dataSource.query(`
      INSERT INTO shard_directory (entity_type, entity_id, shard_id)
      VALUES ($1, $2, $3)
    `, [entityType, entityId, shardId]);

    return shardId;
  }

  private async getAvailableShards(): Promise<string[]> {
    // Return list of available shards based on capacity
    return ['shard1', 'shard2', 'shard3', 'shard4'];
  }

  private selectShard(availableShards: string[]): string {
    // Implement load balancing logic
    return availableShards[Math.floor(Math.random() * availableShards.length)];
  }
}
```

---

## 🏢 Distributed Database Architecture

### Shard-Aware Application Design

```ts
@Injectable()
export class DistributedDatabaseService {
  private shardConnections: Map<string, DataSource> = new Map();
  private shardingStrategy: ConsistentHashSharding;

  constructor() {
    this.shardingStrategy = new ConsistentHashSharding();
    this.initializeShardConnections();
  }

  private initializeShardConnections(): void {
    const shardConfigs = this.getShardConfigurations();

    for (const [shardId, config] of Object.entries(shardConfigs)) {
      const dataSource = new DataSource({
        type: 'postgres',
        host: config.host,
        port: config.port,
        database: config.database,
        username: config.username,
        password: config.password,
        // Connection pool settings
        extra: {
          max: 20,
          min: 5,
          idleTimeoutMillis: 30000,
          acquireTimeoutMillis: 60000,
        }
      });

      this.shardConnections.set(shardId, dataSource);
    }
  }

  async getConnectionForEntity(entityType: string, entityId: number): Promise<DataSource> {
    const shardId = await this.shardingStrategy.getShard(entityType, entityId);
    const connection = this.shardConnections.get(shardId);

    if (!connection) {
      throw new Error(`No connection available for shard ${shardId}`);
    }

    return connection;
  }

  async executeOnShard<T>(
    entityType: string,
    entityId: number,
    operation: (connection: DataSource) => Promise<T>
  ): Promise<T> {
    const connection = await this.getConnectionForEntity(entityType, entityId);
    return await operation(connection);
  }

  private getShardConfigurations() {
    // Load from environment or configuration service
    return {
      shard1: { host: 'db-shard1.internal', port: 5432, database: 'app', username: 'app', password: 'secret' },
      shard2: { host: 'db-shard2.internal', port: 5432, database: 'app', username: 'app', password: 'secret' },
      // ... more shards
    };
  }
}
```

### Cross-Shard Queries

```ts
@Injectable()
export class AnalyticsService {
  constructor(private distributedDb: DistributedDatabaseService) {}

  async getGlobalUserCount(): Promise<number> {
    // Scatter-gather pattern
    const shards = ['shard1', 'shard2', 'shard3', 'shard4'];
    const promises = shards.map(async (shardId) => {
      try {
        const connection = this.distributedDb.getShardConnection(shardId);
        const result = await connection.query('SELECT COUNT(*) as count FROM users');
        return parseInt(result[0].count);
      } catch (error) {
        console.error(`Failed to query shard ${shardId}:`, error);
        return 0; // Or implement retry logic
      }
    });

    const results = await Promise.all(promises);
    return results.reduce((sum, count) => sum + count, 0);
  }

  async getTopProductsGlobally(limit: number = 10): Promise<Product[]> {
    // This is complex - requires coordination
    const allProducts = await this.aggregateProductsFromAllShards();

    return allProducts
      .sort((a, b) => b.salesCount - a.salesCount)
      .slice(0, limit);
  }

  private async aggregateProductsFromAllShards(): Promise<Product[]> {
    const shards = ['shard1', 'shard2', 'shard3', 'shard4'];
    const promises = shards.map(async (shardId) => {
      const connection = this.distributedDb.getShardConnection(shardId);
      return await connection.getRepository(Product).find({
        select: ['id', 'name', 'salesCount'],
        order: { salesCount: 'DESC' },
        take: 100 // Top 100 from each shard
      });
    });

    const results = await Promise.all(promises);
    return results.flat();
  }
}
```

---

## 🔄 Advanced Partitioning Strategies

### Declarative Partitioning (PostgreSQL 10+)

```sql
-- Create partitioned table
CREATE TABLE user_events (
  user_id BIGINT,
  event_type VARCHAR(50),
  event_data JSONB,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) PARTITION BY RANGE (created_at);

-- Create partitions automatically
CREATE TABLE user_events_default PARTITION OF user_events DEFAULT;

-- Function to create monthly partitions
CREATE OR REPLACE FUNCTION create_monthly_partition(target_date DATE)
RETURNS VOID AS $$
DECLARE
  partition_name TEXT;
  start_date DATE;
  end_date DATE;
BEGIN
  partition_name := 'user_events_' || TO_CHAR(target_date, 'YYYY_MM');
  start_date := DATE_TRUNC('month', target_date);
  end_date := start_date + INTERVAL '1 month';

  EXECUTE format('CREATE TABLE IF NOT EXISTS %I PARTITION OF user_events
    FOR VALUES FROM (%L) TO (%L)', partition_name, start_date, end_date);

  -- Create indexes on new partition
  EXECUTE format('CREATE INDEX IF NOT EXISTS idx_%s_created_at ON %I (created_at)', partition_name, partition_name);
  EXECUTE format('CREATE INDEX IF NOT EXISTS idx_%s_user_id ON %I (user_id)', partition_name, partition_name);
END;
$$ LANGUAGE plpgsql;

-- Auto-create partitions
CREATE OR REPLACE FUNCTION auto_create_partition()
RETURNS TRIGGER AS $$
BEGIN
  PERFORM create_monthly_partition(NEW.created_at);
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_auto_partition
  BEFORE INSERT ON user_events
  FOR EACH STATEMENT
  EXECUTE FUNCTION auto_create_partition();
```

### Subpartitioning (Multi-level Partitioning)

```sql
-- Partition by year, then by month
CREATE TABLE sales (
  id SERIAL,
  customer_id INT,
  product_id INT,
  amount DECIMAL(10,2),
  sale_date DATE
) PARTITION BY RANGE (EXTRACT(YEAR FROM sale_date));

-- Create yearly partitions
CREATE TABLE sales_2023 PARTITION OF sales
FOR VALUES FROM (2023) TO (2024)
PARTITION BY RANGE (EXTRACT(MONTH FROM sale_date));

CREATE TABLE sales_2024 PARTITION OF sales
FOR VALUES FROM (2024) TO (2025)
PARTITION BY RANGE (EXTRACT(MONTH FROM sale_date));

-- Create monthly subpartitions
CREATE TABLE sales_2024_01 PARTITION OF sales_2024
FOR VALUES FROM (1) TO (2);

CREATE TABLE sales_2024_02 PARTITION OF sales_2024
FOR VALUES FROM (2) TO (3);

-- And so on...
```

---

## 🏭 Auto-Sharding Implementation

### Dynamic Shard Management

```ts
@Injectable()
export class AutoShardingManager {
  constructor(
    private distributedDb: DistributedDatabaseService,
    private monitoringService: MonitoringService
  ) {}

  @Cron('0 */30 * * * *') // Every 30 minutes
  async checkShardCapacity(): Promise<void> {
    const shardMetrics = await this.monitoringService.getShardMetrics();

    for (const [shardId, metrics] of Object.entries(shardMetrics)) {
      if (this.isShardOverloaded(metrics)) {
        await this.splitShard(shardId);
      } else if (this.isShardUnderutilized(metrics)) {
        await this.mergeShard(shardId);
      }
    }
  }

  private isShardOverloaded(metrics: ShardMetrics): boolean {
    return metrics.cpuUsage > 80 ||
           metrics.memoryUsage > 85 ||
           metrics.connectionCount > 90;
  }

  private isShardUnderutilized(metrics: ShardMetrics): boolean {
    return metrics.cpuUsage < 20 &&
           metrics.memoryUsage < 30 &&
           metrics.connectionCount < 40;
  }

  private async splitShard(shardId: string): Promise<void> {
    console.log(`Splitting overloaded shard: ${shardId}`);

    // 1. Create new shard
    const newShardId = await this.createNewShard();

    // 2. Move half the data to new shard
    await this.redistributeData(shardId, newShardId);

    // 3. Update routing tables
    await this.updateShardRouting(shardId, newShardId);

    // 4. Update application configuration
    await this.updateApplicationConfig();
  }

  private async mergeShard(shardId: string): Promise<void> {
    // Implement shard merging logic
    console.log(`Merging underutilized shard: ${shardId}`);
  }

  private async createNewShard(): Promise<string> {
    // Provision new database instance
    // Configure replication
    // Add to connection pool
    return `shard_${Date.now()}`;
  }

  private async redistributeData(fromShard: string, toShard: string): Promise<void> {
    // Complex data migration process
    // Use logical replication or custom scripts
    // Ensure data consistency during migration
  }
}
```

---

## 🧪 Testing Distributed Systems

### Shard Testing Framework

```ts
describe('DistributedDatabaseService', () => {
  let distributedDb: DistributedDatabaseService;
  let testShards: string[];

  beforeEach(async () => {
    distributedDb = new DistributedDatabaseService();
    testShards = ['shard1', 'shard2', 'shard3'];

    // Setup test databases
    for (const shard of testShards) {
      await setupTestDatabase(shard);
    }
  });

  afterEach(async () => {
    // Cleanup test databases
    for (const shard of testShards) {
      await cleanupTestDatabase(shard);
    }
  });

  it('should route entities to correct shards', async () => {
    const testEntities = [
      { type: 'user', id: 1, expectedShard: 'shard1' },
      { type: 'user', id: 1000000, expectedShard: 'shard2' },
      { type: 'user', id: 2000000, expectedShard: 'shard3' }
    ];

    for (const entity of testEntities) {
      const actualShard = await distributedDb.getShardForEntity(entity.type, entity.id);
      expect(actualShard).toBe(entity.expectedShard);
    }
  });

  it('should handle shard failures gracefully', async () => {
    // Simulate shard failure
    await simulateShardFailure('shard2');

    // Operations should still work (route to other shards or queue)
    const result = await distributedDb.executeOnShard('user', 1000000, async (conn) => {
      return await conn.query('SELECT 1');
    });

    expect(result).toBeDefined();
  });

  it('should maintain data consistency across shards', async () => {
    // Insert related data across shards
    await distributedDb.executeOnShard('user', 1, async (conn) => {
      await conn.query('INSERT INTO users (id, name) VALUES (1, \'Alice\')');
    });

    await distributedDb.executeOnShard('order', 1, async (conn) => {
      await conn.query('INSERT INTO orders (id, user_id, amount) VALUES (1, 1, 100.00)');
    });

    // Verify referential integrity (this is complex in sharded systems)
    // In practice, you might use eventual consistency or application-level checks
  });
});
```

### Load Testing Distributed Systems

```ts
describe('Distributed System Load Test', () => {
  it('should handle high concurrent load', async () => {
    const concurrentUsers = 1000;
    const operationsPerUser = 10;

    const promises = [];

    for (let userId = 1; userId <= concurrentUsers; userId++) {
      for (let op = 1; op <= operationsPerUser; op++) {
        promises.push(
          distributedDb.executeOnShard('user', userId, async (conn) => {
            return await conn.query('SELECT pg_sleep(0.01)'); // Simulate work
          })
        );
      }
    }

    const startTime = Date.now();
    await Promise.all(promises);
    const endTime = Date.now();

    const totalOperations = concurrentUsers * operationsPerUser;
    const operationsPerSecond = totalOperations / ((endTime - startTime) / 1000);

    console.log(`Processed ${operationsPerSecond} operations/second`);

    // Assert performance requirements
    expect(operationsPerSecond).toBeGreaterThan(1000); // 1000 ops/sec minimum
  });
});
```

---

## 🚀 Performance Optimization

### Connection Pool Optimization

```ts
// Advanced connection pool configuration
const shardPoolConfig = {
  // Base configuration
  max: 50,          // Maximum connections per shard
  min: 10,          // Minimum connections per shard
  idleTimeoutMillis: 30000,
  acquireTimeoutMillis: 60000,

  // Advanced settings
  evictionRunIntervalMillis: 10000,
  numTestsPerEvictionRun: 3,
  softIdleTimeoutMillis: 20000,
  testOnBorrow: true,
  testOnReturn: true,
  testOnIdle: true,

  // Health checks
  healthCheckQuery: 'SELECT 1',
  healthCheckInterval: 30000,

  // Load balancing
  loadBalancingStrategy: 'least-connections'
};
```

### Query Optimization Across Shards

```ts
@Injectable()
export class OptimizedQueryService {
  constructor(private distributedDb: DistributedDatabaseService) {}

  async getUserOrderHistory(userId: number): Promise<Order[]> {
    // User data and orders are on the same shard (by design)
    return await this.distributedDb.executeOnShard('user', userId, async (connection) => {
      return await connection.getRepository(Order).find({
        where: { userId },
        relations: ['items', 'items.product'],
        order: { createdAt: 'DESC' },
        take: 50
      });
    });
  }

  async getPopularProducts(): Promise<Product[]> {
    // This requires cross-shard aggregation
    const shardResults = await Promise.all([
      this.queryShard('shard1'),
      this.queryShard('shard2'),
      this.queryShard('shard3'),
      this.queryShard('shard4')
    ]);

    // Merge and sort results
    const allProducts = shardResults.flat();
    return this.mergeSortProducts(allProducts);
  }

  private async queryShard(shardId: string): Promise<Product[]> {
    const connection = this.distributedDb.getShardConnection(shardId);
    return await connection.query(`
      SELECT id, name, sales_count
      FROM products
      ORDER BY sales_count DESC
      LIMIT 100
    `);
  }

  private mergeSortProducts(products: Product[]): Product[] {
    // Implement distributed sort
    return products.sort((a, b) => b.salesCount - a.salesCount).slice(0, 100);
  }
}
```

---

## 🛡️ Reliability & Monitoring

### Distributed System Health Checks

```ts
@Injectable()
export class DistributedHealthCheck {
  constructor(private distributedDb: DistributedDatabaseService) {}

  async checkSystemHealth(): Promise<HealthStatus> {
    const shardHealth = await this.checkAllShards();
    const replicationHealth = await this.checkReplication();
    const queryLatency = await this.measureQueryLatency();

    return {
      overall: this.calculateOverallHealth(shardHealth, replicationHealth, queryLatency),
      shards: shardHealth,
      replication: replicationHealth,
      latency: queryLatency
    };
  }

  private async checkAllShards(): Promise<ShardHealth[]> {
    const shards = ['shard1', 'shard2', 'shard3', 'shard4'];
    const healthChecks = shards.map(async (shardId) => {
      try {
        const connection = this.distributedDb.getShardConnection(shardId);
        const startTime = Date.now();

        await connection.query('SELECT 1');

        const latency = Date.now() - startTime;

        return {
          shardId,
          status: 'healthy',
          latency,
          lastChecked: new Date()
        };
      } catch (error) {
        return {
          shardId,
          status: 'unhealthy',
          error: error.message,
          lastChecked: new Date()
        };
      }
    });

    return await Promise.all(healthChecks);
  }

  private async checkReplication(): Promise<ReplicationHealth> {
    // Check replication lag, status, etc.
    return { status: 'healthy', lag: 0 };
  }

  private async measureQueryLatency(): Promise<LatencyMetrics> {
    const latencies: number[] = [];

    for (let i = 0; i < 10; i++) {
      const startTime = Date.now();
      await this.distributedDb.executeOnShard('user', Math.floor(Math.random() * 1000000), async (conn) => {
        return await conn.query('SELECT 1');
      });
      latencies.push(Date.now() - startTime);
    }

    return {
      average: latencies.reduce((a, b) => a + b) / latencies.length,
      p95: this.calculatePercentile(latencies, 95),
      p99: this.calculatePercentile(latencies, 99)
    };
  }

  private calculatePercentile(values: number[], percentile: number): number {
    const sorted = values.sort((a, b) => a - b);
    const index = Math.ceil((percentile / 100) * sorted.length) - 1;
    return sorted[index];
  }
}
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Horizontal Scaling | Adding more servers | Sharding across multiple DB instances |
| Consistent Hashing | Even data distribution | Hash-based shard routing |
| CAP Theorem | Consistency, Availability, Partition tolerance | Trade-offs in distributed systems |
| Eventual Consistency | Data consistency over time | BASE model for high availability |
| Shard Key | Column for shard determination | user_id, tenant_id |
| Hot Spot | Overloaded shard | Shard with too much traffic |
| Rebalancing | Redistributing data | Splitting or merging shards |

---

## 🔧 Migration to Distributed Architecture

### Zero-Downtime Migration Strategy

```ts
export class MigrationOrchestrator {
  constructor(
    private oldDb: DataSource,
    private distributedDb: DistributedDatabaseService
  ) {}

  async migrateToDistributedSystem(): Promise<void> {
    // Phase 1: Setup new distributed system
    await this.setupDistributedSystem();

    // Phase 2: Dual-write to both systems
    await this.enableDualWrites();

    // Phase 3: Backfill historical data
    await this.backfillHistoricalData();

    // Phase 4: Switch read traffic
    await this.switchReadTraffic();

    // Phase 5: Switch write traffic
    await this.switchWriteTraffic();

    // Phase 6: Cleanup old system
    await this.cleanupOldSystem();
  }

  private async setupDistributedSystem(): Promise<void> {
    // Create shards
    // Setup replication
    // Configure routing
  }

  private async enableDualWrites(): Promise<void> {
    // Write to both old and new systems
    // Compare results for consistency
  }

  private async backfillHistoricalData(): Promise<void> {
    // Migrate existing data in batches
    // Use change data capture for ongoing changes
  }

  private async switchReadTraffic(): Promise<void> {
    // Gradually route reads to new system
    // Monitor performance and errors
  }

  private async switchWriteTraffic(): Promise<void> {
    // Switch all writes to new system
    // Ensure no data loss
  }

  private async cleanupOldSystem(): Promise<void> {
    // Remove old system after verification
    // Update monitoring and alerting
  }
}
```

---

## 🧾 Summary

| Scaling Approach | Use Case | Complexity | Scalability |
|------------------|----------|------------|-------------|
| **Vertical Scaling** | Small to medium apps | Low | Limited |
| **Read Replicas** | Read-heavy workloads | Medium | Good |
| **Partitioning** | Large single DB | Medium | Good |
| **Sharding** | Massive scale | High | Excellent |
| **Federation** | Different data models | Very High | Excellent |

---

## 🧩 Quick Interview Question

> **Q:** How would you design a database architecture that can handle 1 billion users with millions of daily active users?

**A:** Implement horizontal sharding with consistent hashing for even data distribution, use a combination of hash-based and range-based sharding strategies, implement read replicas for each shard, use caching layers (Redis, CDN), and design for eventual consistency where appropriate. Include comprehensive monitoring, automated rebalancing, and zero-downtime migration capabilities.
