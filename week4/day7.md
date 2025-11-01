## 🚀 Week 4 Capstone: Scalable API with Caching & Replication

Welcome to the **final capstone project** of the Database Learning Program! You'll build a **production-ready, highly scalable API** that incorporates everything we've learned about advanced database scaling, caching, replication, security, and performance optimization. This project will challenge you to design and implement a system that can handle millions of requests while maintaining data consistency and high availability.

---

## 🎯 Project Requirements

Build a **Global E-Commerce Platform API** with the following enterprise-grade features:

### Core Features
- **Product Catalog** with advanced search and filtering
- **User Management** with authentication and authorization
- **Shopping Cart & Orders** with inventory management
- **Real-time Analytics** with caching and aggregation
- **Multi-region Deployment** with cross-region replication
- **Advanced Security** with encryption and audit trails

### Advanced Requirements
- Handle 10,000+ concurrent users
- Sub-100ms response times for cached data
- 99.99% uptime with automated failover
- Global data replication across regions
- Real-time inventory synchronization
- Advanced analytics with materialized views

---

## 🏗️ System Architecture Overview

### Multi-Region, Multi-Database Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Region 1      │    │   Region 2      │    │   Region 3      │
│   (US-East)     │    │   (EU-West)     │    │   (Asia-Pacific)│
├─────────────────┤    ├─────────────────┤    ├─────────────────┤
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │
│ │  API Gate-  │ │    │ │  API Gate-  │ │    │ │  API Gate-  │ │
│ │    way      │ │    │ │    way      │ │    │ │    way      │ │
│ └─────────────┘ │    └─────────────┘ │    └─────────────┘ │
├─────────────────┤    ├─────────────────┤    ├─────────────────┤
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │
│ │   Redis     │ │    │ │   Redis     │ │    │ │   Redis     │ │
│ │  Cluster    │ │    │ │  Cluster    │ │    │ │  Cluster    │ │
│ └─────────────┘ │    └─────────────┘ │    └─────────────┘ │
├─────────────────┤    ├─────────────────┤    ├─────────────────┤
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │
│ │ PostgreSQL  │ │    │ │ PostgreSQL  │ │    │ │ PostgreSQL  │ │
│ │   Primary   │ │    │ │   Primary   │ │    │ │   Primary   │ │
│ └─────────────┘ │    └─────────────┘ │    └─────────────┘ │
├─────────────────┤    ├─────────────────┤    ├─────────────────┤
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │
│ │ PostgreSQL  │ │    │ │ PostgreSQL  │ │    │ │ PostgreSQL  │ │
│ │ Replicas x3 │ │    │ │ Replicas x3 │ │    │ │ Replicas x3 │ │
│ └─────────────┘ │    └─────────────┘ │    └─────────────┘ │
├─────────────────┤    ├─────────────────┤    ├─────────────────┤
│ ┌─────────────┐ │    │ ┌─────────────┐ │    │ ┌─────────────┐ │
│ │   CDN       │ │    │ │   CDN       │ │    │ │   CDN       │ │
│ │  (Cloud-   │ │    │ │  (Cloud-   │ │    │ │  (Cloud-   │ │
│ │   Front)    │ │    │ │   Front)    │ │    │ │   Front)    │ │
│ └─────────────┘ │    └─────────────┘ │    └─────────────┘ │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌─────────────────┐
                    │  Global Load   │
                    │   Balancer     │
                    └─────────────────┘
```

---

## 🧱 Core Database Schema

### Sharded Tables with Replication

```sql
-- Users table (hash sharded by user_id)
CREATE TABLE users (
  user_id BIGINT PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  full_name VARCHAR(100),
  region VARCHAR(20) DEFAULT 'us-east',
  status VARCHAR(20) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) PARTITION BY HASH (user_id);

-- Products table (range sharded by category, replicated globally)
CREATE TABLE products (
  product_id BIGSERIAL PRIMARY KEY,
  sku VARCHAR(50) UNIQUE NOT NULL,
  name VARCHAR(255) NOT NULL,
  description TEXT,
  category_id INT NOT NULL,
  price DECIMAL(10,2) NOT NULL,
  inventory_quantity INT DEFAULT 0,
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) PARTITION BY RANGE (category_id);

-- Orders table (hash sharded by user_id, with local replicas)
CREATE TABLE orders (
  order_id BIGSERIAL PRIMARY KEY,
  user_id BIGINT NOT NULL,
  order_number VARCHAR(50) UNIQUE NOT NULL,
  status VARCHAR(20) DEFAULT 'pending',
  total_amount DECIMAL(10,2) NOT NULL,
  shipping_address JSONB,
  billing_address JSONB,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
) PARTITION BY HASH (user_id);

-- Order items (colocated with orders by user_id)
CREATE TABLE order_items (
  order_item_id BIGSERIAL PRIMARY KEY,
  order_id BIGINT NOT NULL,
  product_id BIGINT NOT NULL,
  quantity INT NOT NULL,
  unit_price DECIMAL(10,2) NOT NULL,
  total_price DECIMAL(10,2) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (order_id) REFERENCES orders(order_id),
  FOREIGN KEY (product_id) REFERENCES products(product_id)
) PARTITION BY HASH ((order_id / 1000000)); -- Colocate with orders

-- Inventory movements (time-series partitioned)
CREATE TABLE inventory_movements (
  movement_id BIGSERIAL PRIMARY KEY,
  product_id BIGINT NOT NULL,
  movement_type VARCHAR(20) NOT NULL, -- 'sale', 'restock', 'adjustment'
  quantity_change INT NOT NULL,
  reason TEXT,
  reference_id BIGINT, -- order_id or adjustment_id
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (product_id) REFERENCES products(product_id)
) PARTITION BY RANGE (created_at);

-- User sessions (short-term, cached heavily)
CREATE TABLE user_sessions (
  session_id VARCHAR(255) PRIMARY KEY,
  user_id BIGINT NOT NULL,
  ip_address INET,
  user_agent TEXT,
  expires_at TIMESTAMP NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(user_id)
);

-- Analytics events (high volume, time-series)
CREATE TABLE analytics_events (
  event_id BIGSERIAL PRIMARY KEY,
  event_type VARCHAR(50) NOT NULL,
  user_id BIGINT,
  session_id VARCHAR(255),
  product_id BIGINT,
  event_data JSONB,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) PARTITION BY RANGE (created_at);
```

---

## ⚡ Advanced Caching Architecture

### Multi-Level Caching Strategy

```ts
@Injectable()
export class GlobalCachingService {
  constructor(
    private l1Cache: LocalMemoryCache,    // Application memory
    private l2Cache: RedisClusterCache,   // Redis cluster per region
    private l3Cache: GlobalRedisCache,    // Cross-region Redis
    private cdnCache: CDNCacheService     // Global CDN
  ) {}

  async get<T>(key: string, options: CacheOptions = {}): Promise<T | null> {
    const { region = 'local', ttl } = options;

    // L1: Local application cache (fastest)
    const l1Data = await this.l1Cache.get<T>(key);
    if (l1Data) {
      this.recordCacheHit('l1', region);
      return l1Data;
    }

    // L2: Regional Redis cache
    const l2Data = await this.l2Cache.get<T>(key, region);
    if (l2Data) {
      await this.l1Cache.set(key, l2Data, 300); // Warm L1
      this.recordCacheHit('l2', region);
      return l2Data;
    }

    // L3: Global Redis cache
    const l3Data = await this.l3Cache.get<T>(key);
    if (l3Data) {
      await this.l1Cache.set(key, l3Data, 300);
      await this.l2Cache.set(key, l3Data, 1800, region);
      this.recordCacheHit('l3', region);
      return l3Data;
    }

    // L4: CDN cache (for static content)
    const cdnData = await this.cdnCache.get<T>(key);
    if (cdnData) {
      this.recordCacheHit('cdn', region);
      return cdnData;
    }

    this.recordCacheMiss(region);
    return null;
  }

  async set<T>(key: string, data: T, options: CacheOptions = {}): Promise<void> {
    const { region = 'local', l1Ttl = 300, l2Ttl = 1800, l3Ttl = 3600, cdnTtl } = options;

    // Set all levels with different TTLs
    const promises = [
      this.l1Cache.set(key, data, l1Ttl),
      this.l2Cache.set(key, data, l2Ttl, region),
      this.l3Cache.set(key, data, l3Ttl)
    ];

    if (cdnTtl) {
      promises.push(this.cdnCache.set(key, data, cdnTtl));
    }

    await Promise.allSettled(promises);
  }

  async invalidate(key: string, options: { global?: boolean } = {}): Promise<void> {
    const promises = [
      this.l1Cache.delete(key),
      this.l2Cache.delete(key)
    ];

    if (options.global) {
      promises.push(this.l3Cache.delete(key));
      promises.push(this.cdnCache.invalidate(key));
    }

    await Promise.allSettled(promises);
  }

  // Cache warming for popular data
  @Cron('0 */30 * * * *') // Every 30 minutes
  async warmPopularData(): Promise<void> {
    const popularProducts = await this.getPopularProducts(100);
    const featuredCategories = await this.getFeaturedCategories();

    // Warm product data
    for (const product of popularProducts) {
      await this.set(`product:${product.id}`, product, {
        l1Ttl: 1800,
        l2Ttl: 7200,
        l3Ttl: 14400,
        cdnTtl: 86400
      });
    }

    // Warm category data
    for (const category of featuredCategories) {
      await this.set(`category:${category.id}`, category, {
        l1Ttl: 3600,
        l2Ttl: 14400,
        l3Ttl: 28800,
        cdnTtl: 172800 // 2 days
      });
    }
  }

  private recordCacheHit(level: string, region: string): void {
    // Record metrics for monitoring
    this.metrics.increment(`cache.${level}.hits`, { region });
  }

  private recordCacheMiss(region: string): void {
    this.metrics.increment('cache.misses', { region });
  }
}
```

### Intelligent Cache Invalidation

```ts
@Injectable()
export class SmartCacheInvalidator {
  private dependencyGraph = new Map<string, Set<string>>();

  constructor(private cache: GlobalCachingService) {
    this.buildDependencyGraph();
  }

  async invalidateEntity(entityType: string, entityId: number, region?: string): Promise<void> {
    const primaryKey = `${entityType}:${entityId}`;
    const dependentKeys = new Set([primaryKey]);

    // Find all dependent cache keys
    this.findDependentKeys(primaryKey, dependentKeys);

    // Invalidate all dependent keys
    const invalidationPromises = Array.from(dependentKeys).map(key =>
      this.cache.invalidate(key, { global: true })
    );

    await Promise.allSettled(invalidationPromises);

    // Update last modified timestamp for cache versioning
    await this.updateLastModified(entityType, entityId);
  }

  private buildDependencyGraph(): void {
    // Define cache key dependencies
    this.addDependency('user:123', ['user:123:profile', 'user:123:orders', 'user:123:cart']);
    this.addDependency('product:456', ['product:456:details', 'category:electronics:products']);
    this.addDependency('order:789', ['user:123:orders', 'order:789:items', 'analytics:sales']);
  }

  private addDependency(parentKey: string, dependentKeys: string[]): void {
    if (!this.dependencyGraph.has(parentKey)) {
      this.dependencyGraph.set(parentKey, new Set());
    }
    dependentKeys.forEach(key => this.dependencyGraph.get(parentKey).add(key));
  }

  private findDependentKeys(key: string, allKeys: Set<string>): void {
    const dependents = this.dependencyGraph.get(key);
    if (dependents) {
      for (const dependent of dependents) {
        if (!allKeys.has(dependent)) {
          allKeys.add(dependent);
          this.findDependentKeys(dependent, allKeys); // Recursive
        }
      }
    }
  }

  private async updateLastModified(entityType: string, entityId: number): Promise<void> {
    const key = `${entityType}:${entityId}:lastModified`;
    await this.cache.set(key, Date.now(), {
      l1Ttl: 86400,
      l2Ttl: 86400,
      l3Ttl: 86400
    });
  }

  // Cache versioning for optimistic concurrency
  async getWithVersioning<T>(key: string): Promise<{ data: T; version: number } | null> {
    const data = await this.cache.get<T>(key);
    const versionKey = `${key}:lastModified`;
    const version = await this.cache.get<number>(versionKey);

    if (data && version) {
      return { data, version };
    }

    return null;
  }
}
```

---

## 🏢 Sharded Database Architecture

### Shard-Aware Service Layer

```ts
@Injectable()
export class ShardedDatabaseService {
  private shardConnections = new Map<string, DataSource>();
  private shardingStrategy: ConsistentHashSharding;

  constructor(private config: DatabaseConfig) {
    this.shardingStrategy = new ConsistentHashSharding();
    this.initializeShardConnections();
  }

  private initializeShardConnections(): void {
    // Initialize connections to all shards across regions
    const shards = this.config.getAllShards();

    for (const shard of shards) {
      const dataSource = new DataSource({
        type: 'postgres',
        host: shard.host,
        port: shard.port,
        database: shard.database,
        username: shard.username,
        password: shard.password,
        // Connection pool optimized for sharding
        extra: {
          max: 50,
          min: 10,
          idleTimeoutMillis: 30000,
          acquireTimeoutMillis: 60000,
          // Health checks
          healthCheck: true,
          healthCheckQuery: 'SELECT 1',
          healthCheckInterval: 30000
        }
      });

      this.shardConnections.set(shard.id, dataSource);
    }
  }

  async executeOnShard<T>(
    shardKey: string | number,
    operation: (connection: DataSource) => Promise<T>
  ): Promise<T> {
    const shardId = this.shardingStrategy.getShard(shardKey.toString());
    const connection = this.shardConnections.get(shardId);

    if (!connection) {
      throw new Error(`No connection available for shard ${shardId}`);
    }

    return await operation(connection);
  }

  async executeCrossShard<T>(
    operation: (connections: Map<string, DataSource>) => Promise<T>
  ): Promise<T> {
    // For operations that need to touch multiple shards
    return await operation(this.shardConnections);
  }

  // Health monitoring for shards
  async getShardHealth(): Promise<Map<string, ShardHealth>> {
    const healthChecks = Array.from(this.shardConnections.entries()).map(
      async ([shardId, connection]) => {
        try {
          const startTime = Date.now();
          await connection.query('SELECT 1');
          const latency = Date.now() - startTime;

          return [shardId, { status: 'healthy', latency, lastChecked: new Date() }];
        } catch (error) {
          return [shardId, { status: 'unhealthy', error: error.message, lastChecked: new Date() }];
        }
      }
    );

    const results = await Promise.all(healthChecks);
    return new Map(results);
  }
}
```

### Cross-Shard Query Coordination

```ts
@Injectable()
export class CrossShardQueryService {
  constructor(private shardedDb: ShardedDatabaseService) {}

  async getUserOrderHistory(userId: number): Promise<Order[]> {
    // User data and orders are on the same shard
    return await this.shardedDb.executeOnShard(userId, async (connection) => {
      return await connection.getRepository(Order).find({
        where: { userId },
        relations: ['items', 'items.product'],
        order: { createdAt: 'DESC' },
        take: 50
      });
    });
  }

  async getGlobalSalesAnalytics(dateRange: DateRange): Promise<SalesAnalytics> {
    // This requires aggregating data across all shards
    const shardResults = await this.shardedDb.executeCrossShard(async (connections) => {
      const promises = Array.from(connections.values()).map(async (connection) => {
        const result = await connection.query(`
          SELECT
            COUNT(*) as order_count,
            SUM(total_amount) as total_sales,
            AVG(total_amount) as avg_order_value
          FROM orders
          WHERE created_at BETWEEN $1 AND $2
        `, [dateRange.start, dateRange.end]);

        return result[0];
      });

      return await Promise.all(promises);
    });

    // Aggregate results from all shards
    return this.aggregateShardResults(shardResults);
  }

  async searchProductsGlobally(query: ProductSearchQuery): Promise<Product[]> {
    // Parallel search across all shards
    const shardResults = await this.shardedDb.executeCrossShard(async (connections) => {
      const promises = Array.from(connections.values()).map(async (connection) => {
        return await connection.getRepository(Product).find({
          where: {
            name: Like(`%${query.term}%`),
            isActive: true,
            categoryId: query.categoryId
          },
          take: 50 // Top 50 from each shard
        });
      });

      return await Promise.all(promises);
    });

    // Merge and deduplicate results
    const allProducts = shardResults.flat();
    return this.mergeAndDeduplicateProducts(allProducts, query.limit || 100);
  }

  private aggregateShardResults(results: any[]): SalesAnalytics {
    return results.reduce((acc, result) => ({
      totalOrders: acc.totalOrders + parseInt(result.order_count),
      totalSales: acc.totalSales + parseFloat(result.total_sales || 0),
      avgOrderValue: acc.avgOrderValue + parseFloat(result.avg_order_value || 0)
    }), { totalOrders: 0, totalSales: 0, avgOrderValue: 0 });
  }

  private mergeAndDeduplicateProducts(products: Product[], limit: number): Product[] {
    // Remove duplicates by product_id (in case of replication)
    const uniqueProducts = new Map<number, Product>();
    products.forEach(product => uniqueProducts.set(product.productId, product));

    // Sort by relevance (simplified)
    const sortedProducts = Array.from(uniqueProducts.values())
      .sort((a, b) => b.rating - a.rating);

    return sortedProducts.slice(0, limit);
  }
}
```

---

## 🔄 Replication & High Availability

### Multi-Region Replication Setup

```ts
@Injectable()
export class MultiRegionReplicationManager {
  constructor(
    private regions: RegionManager,
    private replicationService: ReplicationService,
    private failoverManager: FailoverManager
  ) {}

  async setupGlobalReplication(): Promise<void> {
    const regions = await this.regions.getAllRegions();

    // Setup bidirectional replication between all regions
    for (const region1 of regions) {
      for (const region2 of regions) {
        if (region1.id !== region2.id) {
          await this.setupBidirectionalReplication(region1, region2);
        }
      }
    }

    // Setup conflict resolution
    await this.setupConflictResolution();

    // Configure automated failover
    await this.configureAutomatedFailover();
  }

  private async setupBidirectionalReplication(region1: Region, region2: Region): Promise<void> {
    // Setup logical replication from region1 to region2
    await this.replicationService.createPublication(
      `region_${region1.id}_to_${region2.id}`,
      ['users', 'products', 'orders'], // Tables to replicate
      region1
    );

    await this.replicationService.createSubscription(
      `region_${region1.id}_to_${region2.id}`,
      region2
    );

    // Setup logical replication from region2 to region1
    await this.replicationService.createPublication(
      `region_${region2.id}_to_${region1.id}`,
      ['users', 'products', 'orders'],
      region2
    );

    await this.replicationService.createSubscription(
      `region_${region2.id}_to_${region1.id}`,
      region1
    );
  }

  async handleRegionalFailure(failedRegionId: string): Promise<void> {
    console.log(`Handling failure in region: ${failedRegionId}`);

    // Find healthiest available region
    const targetRegion = await this.selectBestFailoverTarget(failedRegionId);

    // Promote target region to primary for affected data
    await this.promoteRegionToPrimary(targetRegion, failedRegionId);

    // Update DNS and routing
    await this.updateGlobalRouting(targetRegion, failedRegionId);

    // Notify monitoring systems
    await this.alertingService.alert('Regional Failover',
      `Failed over from ${failedRegionId} to ${targetRegion.id}`
    );
  }

  private async selectBestFailoverTarget(failedRegionId: string): Promise<Region> {
    const availableRegions = (await this.regions.getAllRegions())
      .filter(r => r.id !== failedRegionId && r.status === 'healthy');

    // Score regions based on capacity, latency, and data freshness
    const scoredRegions = await Promise.all(
      availableRegions.map(async (region) => ({
        region,
        score: await this.calculateRegionScore(region, failedRegionId)
      }))
    );

    return scoredRegions.sort((a, b) => b.score - a.score)[0].region;
  }

  private async calculateRegionScore(region: Region, failedRegionId: string): Promise<number> {
    let score = 100;

    // Prefer regions with more capacity
    score += region.capacityPercent;

    // Prefer regions closer to failed region (for user experience)
    const distancePenalty = this.calculateDistancePenalty(region, failedRegionId);
    score -= distancePenalty;

    // Prefer regions with fresher data
    const dataLag = await this.getDataLag(region, failedRegionId);
    score -= dataLag / 60; // 1 point per minute of lag

    return Math.max(0, score);
  }
}
```

---

## 📊 Real-Time Analytics & Materialized Views

### Advanced Analytics with Materialized Views

```sql
-- Real-time sales analytics
CREATE MATERIALIZED VIEW sales_analytics AS
SELECT
  DATE_TRUNC('hour', o.created_at) as hour,
  COUNT(DISTINCT o.order_id) as orders_count,
  COUNT(DISTINCT o.user_id) as unique_customers,
  SUM(o.total_amount) as total_revenue,
  AVG(o.total_amount) as avg_order_value,
  COUNT(oi.order_item_id) as items_sold,
  SUM(oi.quantity) as total_quantity_sold
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
WHERE o.status = 'completed'
  AND o.created_at >= CURRENT_DATE - INTERVAL '90 days'
GROUP BY DATE_TRUNC('hour', o.created_at)
ORDER BY hour DESC;

-- Product performance analytics
CREATE MATERIALIZED VIEW product_performance AS
SELECT
  p.product_id,
  p.name,
  p.category_id,
  c.name as category_name,
  COUNT(oi.order_item_id) as times_ordered,
  SUM(oi.quantity) as total_quantity_sold,
  SUM(oi.total_price) as total_revenue,
  AVG(oi.unit_price) as avg_selling_price,
  MAX(o.created_at) as last_ordered_at,
  -- Calculate trending score
  (COUNT(oi.order_item_id) * 0.4 +
   SUM(oi.total_price) * 0.4 +
   EXTRACT(EPOCH FROM (CURRENT_DATE - MAX(o.created_at)::date)) / 86400 * -0.2) as trending_score
FROM products p
JOIN categories c ON p.category_id = c.category_id
LEFT JOIN order_items oi ON p.product_id = oi.product_id
LEFT JOIN orders o ON oi.order_id = o.order_id AND o.status = 'completed'
WHERE p.is_active = true
GROUP BY p.product_id, p.name, p.category_id, c.name;

-- User behavior analytics
CREATE MATERIALIZED VIEW user_behavior AS
SELECT
  u.user_id,
  u.region,
  COUNT(DISTINCT o.order_id) as total_orders,
  SUM(o.total_amount) as total_spent,
  AVG(o.total_amount) as avg_order_value,
  MAX(o.created_at) as last_order_date,
  MIN(o.created_at) as first_order_date,
  -- Customer lifetime value
  SUM(o.total_amount) / GREATEST(1, EXTRACT(DAY FROM CURRENT_DATE - MIN(o.created_at)::date)) * 30 as monthly_clv,
  -- Recency, Frequency, Monetary (RFM) score
  CASE
    WHEN MAX(o.created_at) >= CURRENT_DATE - INTERVAL '30 days' THEN 3
    WHEN MAX(o.created_at) >= CURRENT_DATE - INTERVAL '90 days' THEN 2
    ELSE 1
  END +
  CASE
    WHEN COUNT(DISTINCT o.order_id) >= 10 THEN 3
    WHEN COUNT(DISTINCT o.order_id) >= 3 THEN 2
    ELSE 1
  END +
  CASE
    WHEN SUM(o.total_amount) >= 1000 THEN 3
    WHEN SUM(o.total_amount) >= 100 THEN 2
    ELSE 1
  END as rfm_score
FROM users u
LEFT JOIN orders o ON u.user_id = o.user_id AND o.status = 'completed'
GROUP BY u.user_id, u.region;

-- Refresh materialized views every 5 minutes
CREATE OR REPLACE FUNCTION refresh_analytics_views()
RETURNS void AS $$
BEGIN
  REFRESH MATERIALIZED VIEW CONCURRENTLY sales_analytics;
  REFRESH MATERIALIZED VIEW CONCURRENTLY product_performance;
  REFRESH MATERIALIZED VIEW CONCURRENTLY user_behavior;
END;
$$ LANGUAGE plpgsql;
```

### Real-Time Analytics API

```ts
@Controller('analytics')
export class AnalyticsController {
  constructor(
    private analyticsService: AnalyticsService,
    private cache: GlobalCachingService
  ) {}

  @Get('sales/realtime')
  async getRealTimeSales(@Query() params: AnalyticsQuery): Promise<SalesAnalytics> {
    const cacheKey = `analytics:sales:${JSON.stringify(params)}`;

    // Try cache first
    const cached = await this.cache.get<SalesAnalytics>(cacheKey);
    if (cached) return cached;

    // Generate analytics
    const analytics = await this.analyticsService.generateSalesAnalytics(params);

    // Cache for 5 minutes
    await this.cache.set(cacheKey, analytics, {
      l1Ttl: 300,
      l2Ttl: 600,
      l3Ttl: 1200
    });

    return analytics;
  }

  @Get('products/trending')
  async getTrendingProducts(@Query() limit: number = 20): Promise<ProductPerformance[]> {
    const cacheKey = `analytics:products:trending:${limit}`;

    const cached = await this.cache.get<ProductPerformance[]>(cacheKey);
    if (cached) return cached;

    const trending = await this.analyticsService.getTrendingProducts(limit);

    await this.cache.set(cacheKey, trending, {
      l1Ttl: 600,
      l2Ttl: 1800,
      l3Ttl: 3600
    });

    return trending;
  }

  @Get('users/segments')
  async getUserSegments(): Promise<UserSegments> {
    const cacheKey = 'analytics:users:segments';

    const cached = await this.cache.get<UserSegments>(cacheKey);
    if (cached) return cached;

    const segments = await this.analyticsService.segmentUsers();

    await this.cache.set(cacheKey, segments, {
      l1Ttl: 1800,
      l2Ttl: 3600,
      l3Ttl: 7200
    });

    return segments;
  }

  @Post('refresh')
  @UseGuards(AdminGuard)
  async refreshAnalytics(): Promise<{ success: boolean; message: string }> {
    try {
      await this.analyticsService.refreshAllViews();

      // Invalidate related caches
      await this.cache.invalidate('analytics:*', { global: true });

      return { success: true, message: 'Analytics refreshed successfully' };
    } catch (error) {
      return { success: false, message: error.message };
    }
  }
}
```

---

## 🛡️ Security Implementation

### Advanced Security Features

```ts
@Injectable()
export class AdvancedSecurityService {
  constructor(
    private encryption: EncryptionService,
    private audit: AuditService,
    private rateLimiter: RateLimiterService
  ) {}

  async authenticateUser(credentials: LoginCredentials): Promise<AuthResult> {
    // Rate limiting
    await this.rateLimiter.checkLimit(credentials.email, 'login', 5, 300); // 5 attempts per 5 minutes

    // Validate credentials
    const user = await this
