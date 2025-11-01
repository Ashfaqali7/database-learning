## 🚀 Advanced Caching & Query Performance

Building on Week 3's caching basics, today we explore advanced caching strategies for massive scale applications. We'll cover distributed caching architectures, cache consistency patterns, and performance optimization techniques used by high-traffic systems like Twitter, Instagram, and Amazon.

---

## 🏗️ Distributed Caching Architecture

### Multi-Level Caching Hierarchy

```ts
@Injectable()
export class MultiLevelCacheManager {
  constructor(
    private l1Cache: MemoryCache,    // Application memory
    private l2Cache: RedisCache,     // Redis cluster
    private l3Cache: CDNCache        // CDN/Edge caching
  ) {}

  async get<T>(key: string): Promise<T | null> {
    // L1: Fastest, smallest
    const l1Data = await this.l1Cache.get<T>(key);
    if (l1Data) return l1Data;

    // L2: Medium speed, larger
    const l2Data = await this.l2Cache.get<T>(key);
    if (l2Data) {
      // Populate L1
      await this.l1Cache.set(key, l2Data, 300); // 5 minutes
      return l2Data;
    }

    // L3: Slowest, largest (CDN)
    const l3Data = await this.l3Cache.get<T>(key);
    if (l3Data) {
      // Populate L1 and L2
      await this.l1Cache.set(key, l3Data, 300);
      await this.l2Cache.set(key, l3Data, 3600); // 1 hour
      return l3Data;
    }

    return null;
  }

  async set<T>(key: string, data: T, options: CacheOptions = {}): Promise<void> {
    const { l1Ttl = 300, l2Ttl = 3600, l3Ttl = 86400 } = options;

    // Set all levels with different TTLs
    await Promise.allSettled([
      this.l1Cache.set(key, data, l1Ttl),
      this.l2Cache.set(key, data, l2Ttl),
      this.l3Cache.set(key, data, l3Ttl)
    ]);
  }

  async invalidate(key: string): Promise<void> {
    // Invalidate all levels
    await Promise.allSettled([
      this.l1Cache.delete(key),
      this.l2Cache.delete(key),
      this.l3Cache.delete(key)
    ]);
  }
}
```

### Redis Cluster Configuration

```ts
// redis-cluster.config.ts
export const redisClusterConfig = {
  // Cluster mode
  cluster: {
    enableReadyCheck: false,
    redisOptions: {
      password: process.env.REDIS_PASSWORD,
      tls: process.env.NODE_ENV === 'production'
    }
  },

  // Sentinel mode for high availability
  sentinels: [
    { host: 'redis-sentinel-1', port: 26379 },
    { host: 'redis-sentinel-2', port: 26379 },
    { host: 'redis-sentinel-3', port: 26379 }
  ],
  name: 'mymaster',

  // Standalone mode with replicas
  replicas: [
    { host: 'redis-replica-1', port: 6379 },
    { host: 'redis-replica-2', port: 6379 },
    { host: 'redis-replica-3', port: 6379 }
  ]
};
```

---

## 🔄 Cache Consistency Patterns

### Cache-Aside Pattern (Lazy Loading)

```ts
@Injectable()
export class CacheAsideService {
  constructor(
    private cache: RedisCache,
    private database: DatabaseService
  ) {}

  async getUser(userId: number): Promise<User> {
    const cacheKey = `user:${userId}`;

    // Try cache first
    const cachedUser = await this.cache.get<User>(cacheKey);
    if (cachedUser) {
      // Cache hit - return data
      return cachedUser;
    }

    // Cache miss - fetch from database
    const user = await this.database.getUserById(userId);
    if (user) {
      // Populate cache asynchronously (don't block response)
      this.cache.set(cacheKey, user, 900).catch(err =>
        console.error('Cache write failed:', err)
      );
    }

    return user;
  }

  async updateUser(userId: number, updates: Partial<User>): Promise<User> {
    // Update database first
    const updatedUser = await this.database.updateUser(userId, updates);

    // Invalidate cache
    const cacheKey = `user:${userId}`;
    await this.cache.delete(cacheKey);

    // Optionally warm cache with updated data
    await this.cache.set(cacheKey, updatedUser, 900);

    return updatedUser;
  }
}
```

### Write-Through Pattern

```ts
@Injectable()
export class WriteThroughCache {
  constructor(
    private cache: RedisCache,
    private database: DatabaseService
  ) {}

  async updateUser(userId: number, updates: Partial<User>): Promise<User> {
    // Update database
    const updatedUser = await this.database.updateUser(userId, updates);

    // Update cache immediately
    const cacheKey = `user:${userId}`;
    await this.cache.set(cacheKey, updatedUser, 900);

    return updatedUser;
  }

  async getUser(userId: number): Promise<User> {
    const cacheKey = `user:${userId}`;

    // Always try cache first
    const cachedUser = await this.cache.get<User>(cacheKey);
    if (cachedUser) {
      return cachedUser;
    }

    // Cache miss - this shouldn't happen often with write-through
    const user = await this.database.getUserById(userId);
    if (user) {
      await this.cache.set(cacheKey, user, 900);
    }

    return user;
  }
}
```

### Write-Behind Pattern (Eventual Consistency)

```ts
@Injectable()
export class WriteBehindCache {
  constructor(
    private cache: RedisCache,
    private database: DatabaseService,
    private queue: MessageQueue
  ) {}

  async updateUser(userId: number, updates: Partial<User>): Promise<User> {
    // Update cache immediately (fast response)
    const cacheKey = `user:${userId}`;
    const existingUser = await this.cache.get<User>(cacheKey) ||
                        await this.database.getUserById(userId);

    const updatedUser = { ...existingUser, ...updates };
    await this.cache.set(cacheKey, updatedUser, 900);

    // Queue database update (asynchronous)
    await this.queue.publish('user.updates', {
      userId,
      updates,
      timestamp: new Date()
    });

    return updatedUser;
  }

  // Background worker processes the queue
  @Process('user.updates')
  async processUserUpdate(job: Job) {
    const { userId, updates } = job.data;
    await this.database.updateUser(userId, updates);
  }
}
```

---

## ⚡ Advanced Query Optimization

### Query Result Caching with Tags

```ts
@Injectable()
export class TaggedCacheService {
  constructor(private redis: Redis) {}

  async setWithTags(key: string, data: any, tags: string[], ttl: number): Promise<void> {
    // Store the data
    await this.redis.setex(key, ttl, JSON.stringify(data));

    // Add key to tag sets
    for (const tag of tags) {
      await this.redis.sadd(`tag:${tag}`, key);
    }

    // Store tag list for the key
    await this.redis.setex(`${key}:tags`, ttl, JSON.stringify(tags));
  }

  async invalidateTag(tag: string): Promise<void> {
    // Get all keys for this tag
    const keys = await this.redis.smembers(`tag:${tag}`);

    if (keys.length > 0) {
      // Delete all keys
      await this.redis.del([...keys, `tag:${tag}`]);

      // Also delete tag lists for each key
      const tagKeyDeletions = keys.map(key => this.redis.del(`${key}:tags`));
      await Promise.all(tagKeyDeletions);
    }
  }

  async get<T>(key: string): Promise<T | null> {
    const data = await this.redis.get(key);
    return data ? JSON.parse(data) : null;
  }
}

// Usage
await taggedCache.setWithTags(
  'user:123:posts',
  postsData,
  ['user:123', 'posts:recent'],
  3600
);

// Invalidate all user posts when user updates profile
await taggedCache.invalidateTag('user:123');
```

### Intelligent Cache Warming

```ts
@Injectable()
export class IntelligentCacheWarmer {
  constructor(
    private cache: TaggedCacheService,
    private analytics: AnalyticsService
  ) {}

  @Cron('0 */6 * * *') // Every 6 hours
  async warmCache(): Promise<void> {
    console.log('Starting intelligent cache warming...');

    // Get most accessed data from analytics
    const popularUsers = await this.analytics.getPopularUsers(100);
    const trendingPosts = await this.analytics.getTrendingPosts(50);
    const featuredProducts = await this.analytics.getFeaturedProducts(25);

    // Warm user data
    await this.warmUsers(popularUsers);

    // Warm post data
    await this.warmPosts(trendingPosts);

    // Warm product data
    await this.warmProducts(featuredProducts);

    console.log('Cache warming completed');
  }

  private async warmUsers(userIds: number[]): Promise<void> {
    const warmingPromises = userIds.map(async (userId) => {
      try {
        const user = await this.userService.getUserById(userId);
        if (user) {
          await this.cache.setWithTags(
            `user:${userId}`,
            user,
            [`user:${userId}`, 'users:popular'],
            21600 // 6 hours
          );
        }
      } catch (error) {
        console.error(`Failed to warm user ${userId}:`, error);
      }
    });

    await Promise.allSettled(warmingPromises);
  }
}
```

---

## 🏭 Database Query Optimization at Scale

### Advanced Index Strategies

```sql
-- Composite indexes for complex queries
CREATE INDEX idx_orders_user_status_date ON orders(user_id, status, created_at DESC);
CREATE INDEX idx_products_category_price_rating ON products(category_id, price, rating DESC);

-- Partial indexes for filtered data
CREATE INDEX idx_active_orders ON orders(user_id, total_amount) WHERE status IN ('pending', 'confirmed');
CREATE INDEX idx_recent_posts ON posts(user_id, created_at DESC) WHERE created_at > CURRENT_DATE - INTERVAL '30 days';

-- Expression indexes
CREATE INDEX idx_users_lower_email ON users(LOWER(email));
CREATE INDEX idx_products_search_vector ON products USING GIN (to_tsvector('english', name || ' ' || description));

-- BRIN indexes for large time-series data
CREATE INDEX idx_logs_time ON system_logs USING BRIN (created_at);
```

### Query Execution Plan Analysis

```sql
-- Analyze query performance
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT u.name, COUNT(o.id) as order_count, SUM(o.total_amount) as total_spent
FROM users u
LEFT JOIN orders o ON u.id = o.user_id AND o.status = 'completed'
WHERE u.created_at >= '2024-01-01'
GROUP BY u.id, u.name
HAVING COUNT(o.id) > 0
ORDER BY total_spent DESC
LIMIT 100;

-- Key metrics to check:
-- - Total execution time
-- - Planning time vs execution time
-- - Buffer hits vs reads (cache efficiency)
-- - Index usage
-- - Join types (Nested Loop, Hash Join, Merge Join)
```

### Automatic Query Optimization

```ts
@Injectable()
export class QueryOptimizerService {
  constructor(private dataSource: DataSource) {}

  async analyzeAndOptimizeQuery(query: string, params: any[] = []): Promise<OptimizationResult> {
    // Execute EXPLAIN ANALYZE
    const explainResult = await this.dataSource.query(`EXPLAIN (ANALYZE, FORMAT JSON) ${query}`, params);
    const plan = explainResult[0]['EXPLAIN'];

    // Analyze the plan
    const analysis = this.analyzeExecutionPlan(plan);

    // Generate optimization suggestions
    const suggestions = this.generateOptimizationSuggestions(analysis);

    // Apply automatic optimizations if safe
    if (analysis.needsOptimization && this.isSafeToOptimize(analysis)) {
      await this.applyOptimizations(query, suggestions);
    }

    return {
      originalPlan: plan,
      analysis,
      suggestions,
      optimized: analysis.needsOptimization && this.isSafeToOptimize(analysis)
    };
  }

  private analyzeExecutionPlan(plan: any): PlanAnalysis {
    return {
      totalTime: plan['Total Runtime'] || 0,
      planningTime: plan['Planning Time'] || 0,
      executionTime: plan['Execution Time'] || 0,
      usesIndexes: this.checkIndexUsage(plan),
      hasSequentialScans: this.checkSequentialScans(plan),
      needsOptimization: this.determineOptimizationNeed(plan)
    };
  }

  private generateOptimizationSuggestions(analysis: PlanAnalysis): string[] {
    const suggestions: string[] = [];

    if (analysis.hasSequentialScans) {
      suggestions.push('Consider adding indexes on WHERE clause columns');
    }

    if (analysis.executionTime > 1000) { // Over 1 second
      suggestions.push('Query is slow - consider caching results');
    }

    if (!analysis.usesIndexes) {
      suggestions.push('No indexes used - review query structure');
    }

    return suggestions;
  }
}
```

---

## 🧱 CDN Integration for Global Performance

### Edge Caching Strategy

```ts
@Injectable()
export class CDNCachingService {
  constructor(private cdnClient: CDNClient) {}

  async cacheAPIResponse(url: string, response: any, ttl: number = 3600): Promise<void> {
    // Cache at CDN edge locations
    await this.cdnClient.purgeAndSet(url, {
      data: response,
      ttl,
      headers: {
        'Cache-Control': `public, max-age=${ttl}`,
        'Content-Type': 'application/json'
      }
    });
  }

  async invalidateCDNCache(pattern: string): Promise<void> {
    // Invalidate cached content matching pattern
    await this.cdnClient.purgeByPattern(pattern);
  }

  async getCacheHitRate(): Promise<number> {
    // Get CDN cache statistics
    const stats = await this.cdnClient.getStats();
    return stats.cacheHitRate;
  }
}

// API Response Caching
@Injectable()
export class APICacheInterceptor implements NestInterceptor {
  constructor(private cdnCache: CDNCachingService) {}

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const response = context.switchToHttp().getResponse();

    return next.handle().pipe(
      tap(async (data) => {
        // Cache successful GET responses
        if (request.method === 'GET' && response.statusCode === 200) {
          const cacheKey = this.generateCacheKey(request);
          await this.cdnCache.cacheAPIResponse(cacheKey, data);
        }
      })
    );
  }

  private generateCacheKey(request: any): string {
    // Generate unique cache key based on request
    return `${request.method}_${request.url}_${JSON.stringify(request.query)}`;
  }
}
```

---

## 📊 Performance Monitoring & Analytics

### Cache Performance Metrics

```ts
@Injectable()
export class CacheMetricsCollector {
  private metrics = {
    requests: 0,
    hits: 0,
    misses: 0,
    errors: 0,
    latency: {
      p50: 0,
      p95: 0,
      p99: 0
    }
  };

  recordHit(latencyMs: number): void {
    this.metrics.requests++;
    this.metrics.hits++;
    this.updateLatency(latencyMs);
  }

  recordMiss(latencyMs: number): void {
    this.metrics.requests++;
    this.metrics.misses++;
    this.updateLatency(latencyMs);
  }

  recordError(): void {
    this.metrics.requests++;
    this.metrics.errors++;
  }

  getMetrics() {
    const hitRate = this.metrics.requests > 0 ?
      (this.metrics.hits / this.metrics.requests) * 100 : 0;

    return {
      ...this.metrics,
      hitRate: `${hitRate.toFixed(2)}%`,
      totalRequests: this.metrics.requests
    };
  }

  private updateLatency(latencyMs: number): void {
    // Update percentile calculations
    // This is a simplified version - in practice use a proper percentile calculator
    this.metrics.latency.p50 = latencyMs; // Simplified
    this.metrics.latency.p95 = latencyMs;
    this.metrics.latency.p99 = latencyMs;
  }
}
```

### Real-Time Performance Dashboard

```ts
@Controller('performance')
export class PerformanceController {
  constructor(
    private cacheMetrics: CacheMetricsCollector,
    private queryOptimizer: QueryOptimizerService,
    private cdnCache: CDNCachingService
  ) {}

  @Get('metrics')
  async getPerformanceMetrics() {
    const [cacheMetrics, cdnHitRate] = await Promise.all([
      this.cacheMetrics.getMetrics(),
      this.cdnCache.getCacheHitRate()
    ]);

    return {
      cache: cacheMetrics,
      cdn: { hitRate: `${cdnHitRate.toFixed(2)}%` },
      timestamp: new Date()
    };
  }

  @Post('analyze-query')
  async analyzeQuery(@Body() body: { query: string; params?: any[] }) {
    return await this.queryOptimizer.analyzeAndOptimizeQuery(body.query, body.params);
  }

  @Get('slow-queries')
  async getSlowQueries() {
    // Get slow queries from PostgreSQL
    return await this.dataSource.query(`
      SELECT
        query,
        calls,
        total_time,
        mean_time,
        rows
      FROM pg_stat_statements
      WHERE mean_time > 1000 -- Over 1 second average
      ORDER BY mean_time DESC
      LIMIT 20
    `);
  }
}
```

---

## ⚠️ Advanced Caching Challenges

### Cache Stampede (Thundering Herd)

**Problem:** Multiple requests try to populate the same cache entry simultaneously.

```ts
// Problematic implementation
async getExpensiveData(key: string): Promise<any> {
  const cached = await this.cache.get(key);
  if (cached) return cached;

  // Multiple requests get here simultaneously
  const data = await this.expensiveDatabaseCall();
  await this.cache.set(key, data, 3600);
  return data;
}
```

**Solution: Lock-based cache population**

```ts
@Injectable()
export class CacheStampedeProtector {
  private locks = new Map<string, Promise<any>>();

  async getWithProtection<T>(key: string, fetcher: () => Promise<T>): Promise<T> {
    // Check cache first
    const cached = await this.cache.get<T>(key);
    if (cached) return cached;

    // Check if another request is already fetching this data
    if (this.locks.has(key)) {
      return await this.locks.get(key);
    }

    // Create a lock and fetch the data
    const fetchPromise = this.fetchAndCache(key, fetcher);
    this.locks.set(key, fetchPromise);

    try {
      return await fetchPromise;
    } finally {
      this.locks.delete(key);
    }
  }

  private async fetchAndCache<T>(key: string, fetcher: () => Promise<T>): Promise<T> {
    const data = await fetcher();
    await this.cache.set(key, data, 3600);
    return data;
  }
}
```

### Cache Invalidation Cascade

**Problem:** Invalidating one cache entry triggers invalidation of many others.

```ts
// Naive invalidation
async updateUser(userId: number): Promise<void> {
  await this.db.updateUser(userId, updates);

  // Invalidate all related caches
  await this.cache.delete(`user:${userId}`);
  await this.cache.delete(`user:${userId}:posts`);
  await this.cache.delete(`user:${userId}:friends`);
  await this.cache.delete(`user:${userId}:profile`);
  // ... many more
}
```

**Solution: Intelligent invalidation with dependency tracking**

```ts
@Injectable()
export class SmartCacheInvalidator {
  private dependencies = new Map<string, Set<string>>();

  async invalidateWithDependencies(primaryKey: string): Promise<void> {
    const toInvalidate = new Set([primaryKey]);

    // Find all dependent keys
    this.findDependentKeys(primaryKey, toInvalidate);

    // Invalidate all at once
    await this.cache.deleteMultiple([...toInvalidate]);
  }

  private findDependentKeys(key: string, toInvalidate: Set<string>): void {
    const deps = this.dependencies.get(key);
    if (deps) {
      for (const dep of deps) {
        if (!toInvalidate.has(dep)) {
          toInvalidate.add(dep);
          this.findDependentKeys(dep, toInvalidate); // Recursive
        }
      }
    }
  }

  registerDependency(parentKey: string, dependentKey: string): void {
    if (!this.dependencies.has(parentKey)) {
      this.dependencies.set(parentKey, new Set());
    }
    this.dependencies.get(parentKey).add(dependentKey);
  }
}
```

---

## 🚀 Production-Ready Optimizations

### Database Connection Optimization

```ts
// Advanced connection configuration
const dbConfig = {
  type: 'postgres',
  // Connection pool
  extra: {
    max: 20,
    min: 5,
    idleTimeoutMillis: 30000,
    acquireTimeoutMillis: 60000,

    // Prepared statements
    prepare: true,

    // Query logging in development
    query_logging: process.env.NODE_ENV === 'development',

    // Connection health checks
    healthCheck: true,
    healthCheckQuery: 'SELECT 1',
    healthCheckInterval: 30000,
  },

  // Query result caching
  cache: {
    duration: 300000, // 5 minutes
    type: 'redis',
    options: redisConfig
  },

  // Logging
  logging: process.env.NODE_ENV === 'development',
  logger: 'advanced-console'
};
```

### Query Optimization Pipeline

```ts
@Injectable()
export class QueryOptimizationPipeline {
  constructor(
    private queryAnalyzer: QueryAnalyzer,
    private indexRecommender: IndexRecommender,
    private cacheOptimizer: CacheOptimizer
  ) {}

  async optimizeQuery(query: string, params: any[] = []): Promise<OptimizedQuery> {
    // Step 1: Analyze current performance
    const analysis = await this.queryAnalyzer.analyze(query, params);

    // Step 2: Recommend indexes
    const indexRecommendations = await this.indexRecommender.recommend(query);

    // Step 3: Suggest caching strategy
    const cacheStrategy = await this.cacheOptimizer.suggest(query);

    // Step 4: Generate optimized version
    const optimizedQuery = await this.generateOptimizedQuery(query, analysis);

    return {
      originalQuery: query,
      optimizedQuery,
      analysis,
      recommendations: {
        indexes: indexRecommendations,
        caching: cacheStrategy
      },
      estimatedImprovement: this.calculateImprovement(analysis)
    };
  }

  private calculateImprovement(analysis: QueryAnalysis): number {
    let improvement = 1;

    if (analysis.usesSequentialScan) improvement *= 100; // 100x faster with index
    if (analysis.hasNestedLoops) improvement *= 10;   // 10x faster with hash joins
    if (analysis.lacksIndexes) improvement *= 50;     // 50x faster with proper indexing

    return Math.min(improvement, 1000); // Cap at 1000x
  }
}
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Cache Stampede | Multiple requests populate same cache | Use locks or probabilistic expiration |
| Cache Invalidation | Removing stale cache data | Event-driven, TTL-based, manual |
| Query Plan | How database executes query | EXPLAIN output |
| Index Selectivity | Percentage of rows matching condition | Unique index = 100% selective |
| Connection Pooling | Reusing database connections | PgBouncer, built-in pooling |
| CDN Caching | Edge caching for global performance | Cloudflare, Akamai |

---

## 🔧 Monitoring & Alerting

### Automated Performance Monitoring

```ts
@Injectable()
export class PerformanceMonitor {
  constructor(private metrics: MetricsService) {}

  @Cron('0 * * * *') // Every hour
  async collectPerformanceMetrics(): Promise<void> {
    const metrics = await this.gatherMetrics();

    // Check thresholds
    if (metrics.cacheHitRate < 0.8) {
      await this.alert('Low cache hit rate', metrics);
    }

    if (metrics.avgQueryTime > 1000) {
      await this.alert('Slow query performance', metrics);
    }

    if (metrics.connectionPoolUsage > 0.9) {
      await this.alert('High connection pool usage', metrics);
    }

    // Store metrics for trending
    await this.metrics.store('performance', metrics);
  }

  private async gatherMetrics(): Promise<PerformanceMetrics> {
    const [cacheStats, dbStats, appStats] = await Promise.all([
      this.getCacheStats(),
      this.getDatabaseStats(),
      this.getApplicationStats()
    ]);

    return { ...cacheStats, ...dbStats, ...appStats };
  }

  private async alert(message: string, metrics: any): Promise<void> {
    // Send to monitoring system (DataDog, New Relic, etc.)
    console.error(`ALERT: ${message}`, metrics);
  }
}
```

---

## 🧾 Summary

| Optimization Technique | Use Case | Impact | Complexity |
|------------------------|----------|--------|------------|
| **Multi-level Caching** | High-traffic APIs | High | Medium |
| **Query Result Caching** | Expensive aggregations | High | Low |
| **CDN Caching** | Global applications | Very High | Medium |
| **Index Optimization** | Slow queries | High | Low |
| **Connection Pooling** | High concurrency | Medium | Low |
| **Query Plan Analysis** | Performance debugging | High | Medium |

---

## 🧩 Quick Interview Question

> **Q:** How do you handle cache invalidation in a distributed system with multiple cache layers?

**A:** Use a combination of TTL-based expiration, event-driven invalidation with message queues for cross-service communication, cache versioning with version numbers in cache keys, and intelligent cache warming strategies. Implement a cache invalidation service that coordinates invalidation across all layers (L1 memory, L2 Redis, L3 CDN) and use patterns like cache tagging for efficient bulk invalidation.
