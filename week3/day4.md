## 🚀 Caching & Query Performance

Caching is one of the most effective ways to improve application performance. By storing frequently accessed data in fast storage, we can dramatically reduce database load and response times. Today we explore different caching strategies, from application-level caching to database query caching, and how to implement them effectively.

---

## 🧮 Caching Fundamentals

### What is Caching?

**Caching** is the process of storing frequently accessed data in a fast-access storage layer to reduce the time needed to retrieve it.

**Why Cache?**
- ✅ Faster response times
- ✅ Reduced database load
- ✅ Better user experience
- ✅ Cost savings on infrastructure

### Cache Hit vs Cache Miss

- **Cache Hit:** Data found in cache (fast)
- **Cache Miss:** Data not in cache, fetch from source (slower)

**Cache Hit Ratio = Hits / (Hits + Misses)**

---

## 🏗️ Caching Layers

### 1. Application-Level Caching

**Stores data in application memory or external cache.**

```ts
@Injectable()
export class CacheService {
  private cache = new Map<string, { data: any; expiry: number }>();

  get<T>(key: string): T | null {
    const item = this.cache.get(key);
    if (!item) return null;

    if (Date.now() > item.expiry) {
      this.cache.delete(key);
      return null;
    }

    return item.data;
  }

  set<T>(key: string, data: T, ttlMs: number = 300000): void { // 5 minutes
    this.cache.set(key, {
      data,
      expiry: Date.now() + ttlMs
    });
  }

  delete(key: string): void {
    this.cache.delete(key);
  }

  clear(): void {
    this.cache.clear();
  }
}
```

### 2. Database Query Result Caching

**Caches the results of expensive queries.**

```ts
@Injectable()
export class ProductService {
  constructor(
    private productRepo: Repository<Product>,
    private cacheService: CacheService
  ) {}

  async getFeaturedProducts(): Promise<Product[]> {
    const cacheKey = 'featured_products';

    // Try cache first
    const cached = this.cacheService.get<Product[]>(cacheKey);
    if (cached) return cached;

    // Cache miss - fetch from database
    const products = await this.productRepo.find({
      where: { featured: true },
      relations: ['category'],
      order: { rating: 'DESC' },
      take: 10
    });

    // Cache for 10 minutes
    this.cacheService.set(cacheKey, products, 600000);

    return products;
  }

  async updateProduct(id: number, updates: Partial<Product>): Promise<void> {
    await this.productRepo.update(id, updates);

    // Invalidate related caches
    this.cacheService.delete('featured_products');
    this.cacheService.delete(`product_${id}`);
  }
}
```

### 3. HTTP Response Caching

**Caches API responses.**

```ts
@Injectable()
export class CacheInterceptor implements NestInterceptor {
  constructor(private cacheService: CacheService) {}

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const cacheKey = `${request.method}_${request.url}`;

    const cached = this.cacheService.get(cacheKey);
    if (cached) {
      return of(cached);
    }

    return next.handle().pipe(
      tap(response => {
        // Cache GET responses for 5 minutes
        if (request.method === 'GET') {
          this.cacheService.set(cacheKey, response, 300000);
        }
      })
    );
  }
}

// Apply to controller
@Controller('products')
@UseInterceptors(CacheInterceptor)
export class ProductController {
  // All endpoints in this controller will be cached
}
```

---

## 🔧 Redis Integration

### Setting up Redis with TypeORM/NestJS

```ts
// redis.service.ts
@Injectable()
export class RedisService {
  private client: Redis;

  constructor() {
    this.client = new Redis({
      host: process.env.REDIS_HOST || 'localhost',
      port: parseInt(process.env.REDIS_PORT || '6379'),
      password: process.env.REDIS_PASSWORD
    });
  }

  async get<T>(key: string): Promise<T | null> {
    const data = await this.client.get(key);
    return data ? JSON.parse(data) : null;
  }

  async set(key: string, value: any, ttlSeconds?: number): Promise<void> {
    const serialized = JSON.stringify(value);
    if (ttlSeconds) {
      await this.client.setex(key, ttlSeconds, serialized);
    } else {
      await this.client.set(key, serialized);
    }
  }

  async delete(key: string): Promise<void> {
    await this.client.del(key);
  }

  async exists(key: string): Promise<boolean> {
    const result = await this.client.exists(key);
    return result === 1;
  }

  // Advanced operations
  async getMultiple(keys: string[]): Promise<any[]> {
    const values = await this.client.mget(keys);
    return values.map(value => value ? JSON.parse(value) : null);
  }

  async setMultiple(keyValuePairs: Record<string, any>, ttlSeconds?: number): Promise<void> {
    const pipeline = this.client.multi();

    for (const [key, value] of Object.entries(keyValuePairs)) {
      const serialized = JSON.stringify(value);
      if (ttlSeconds) {
        pipeline.setex(key, ttlSeconds, serialized);
      } else {
        pipeline.set(key, serialized);
      }
    }

    await pipeline.exec();
  }
}
```

### Redis Patterns

#### 1. Cache-Aside Pattern

```ts
async getUserWithCache(userId: number): Promise<User> {
  const cacheKey = `user:${userId}`;

  // Try cache first
  const cachedUser = await this.redisService.get<User>(cacheKey);
  if (cachedUser) {
    return cachedUser;
  }

  // Cache miss - fetch from database
  const user = await this.userRepo.findOne({
    where: { id: userId },
    relations: ['posts', 'profile']
  });

  if (user) {
    // Cache for 15 minutes
    await this.redisService.set(cacheKey, user, 900);
  }

  return user;
}
```

#### 2. Write-Through Caching

```ts
async updateUser(userId: number, updates: Partial<User>): Promise<User> {
  // Update database first
  await this.userRepo.update(userId, updates);
  const updatedUser = await this.userRepo.findOneBy({ id: userId });

  // Update cache
  const cacheKey = `user:${userId}`;
  await this.redisService.set(cacheKey, updatedUser, 900);

  return updatedUser;
}
```

#### 3. Cache Invalidation Strategies

```ts
@Injectable()
export class CacheInvalidationService {
  constructor(private redisService: RedisService) {}

  // Pattern 1: Direct key invalidation
  async invalidateUser(userId: number): Promise<void> {
    await this.redisService.delete(`user:${userId}`);
  }

  // Pattern 2: Pattern-based invalidation
  async invalidateUserRelated(userId: number): Promise<void> {
    const keys = await this.redisService.getKeys(`user:${userId}:*`);
    if (keys.length > 0) {
      await this.redisService.deleteMultiple(keys);
    }
  }

  // Pattern 3: Tag-based invalidation
  async invalidateByTag(tag: string): Promise<void> {
    const tagKey = `tag:${tag}`;
    const keys = await this.redisService.getSetMembers(tagKey);

    if (keys.length > 0) {
      await this.redisService.deleteMultiple([...keys, tagKey]);
    }
  }

  // Add tags when caching
  async setWithTags(key: string, data: any, tags: string[], ttlSeconds: number): Promise<void> {
    await this.redisService.set(key, data, ttlSeconds);

    // Add key to tag sets
    for (const tag of tags) {
      await this.redisService.addToSet(`tag:${tag}`, key);
    }
  }
}
```

---

## 🧱 Database-Level Caching

### PostgreSQL Shared Buffers

**PostgreSQL caches frequently accessed data in memory.**

```sql
-- Check cache hit ratio
SELECT
  sum(blks_hit) * 100 / (sum(blks_hit) + sum(blks_read)) as cache_hit_ratio
FROM pg_stat_database;

-- View buffer cache contents
SELECT
  c.relname,
  count(*) as buffers
FROM pg_buffercache b
JOIN pg_class c ON b.relfilenode = c.relfilenode
GROUP BY c.relname
ORDER BY buffers DESC
LIMIT 10;
```

### Query Result Caching

```sql
-- Enable query caching (requires pg_prewarm)
SELECT pg_prewarm('products');

-- Cache specific queries
CREATE MATERIALIZED VIEW product_search_cache AS
SELECT
  p.id,
  p.name,
  p.price,
  c.name as category_name,
  p.created_at
FROM products p
JOIN categories c ON p.category_id = c.id
WHERE p.active = true;

-- Refresh cache periodically
REFRESH MATERIALIZED VIEW product_search_cache;
```

### Prepared Statements

```ts
// TypeORM prepared statements
const getUserById = await dataSource
  .createQueryBuilder(User, 'user')
  .where('user.id = :id', { id: 1 })
  .getQueryAndParameters();

// Reuse the prepared statement
const user1 = await dataSource.query(getUserById[0], getUserById[1]);
const user2 = await dataSource.query(getUserById[0], [2]); // Change parameter
```

---

## ⚡ Advanced Caching Strategies

### 1. Multi-Level Caching

```ts
@Injectable()
export class MultiLevelCacheService {
  constructor(
    private redisService: RedisService,
    private memoryCache: CacheService
  ) {}

  async get<T>(key: string): Promise<T | null> {
    // Check L1 cache (memory)
    const l1Data = this.memoryCache.get<T>(key);
    if (l1Data) return l1Data;

    // Check L2 cache (Redis)
    const l2Data = await this.redisService.get<T>(key);
    if (l2Data) {
      // Populate L1 cache
      this.memoryCache.set(key, l2Data, 300000); // 5 minutes
      return l2Data;
    }

    return null;
  }

  async set<T>(key: string, data: T, ttlSeconds: number = 900): Promise<void> {
    // Set both caches
    this.memoryCache.set(key, data, Math.min(ttlSeconds * 1000, 300000));
    await this.redisService.set(key, data, ttlSeconds);
  }
}
```

### 2. Cache Warming

**Pre-populate cache with frequently accessed data.**

```ts
@Injectable()
export class CacheWarmerService {
  constructor(
    private productService: ProductService,
    private cacheService: CacheService
  ) {}

  @Cron('0 */6 * * *') // Every 6 hours
  async warmProductCache(): Promise<void> {
    console.log('Starting cache warming...');

    // Warm featured products
    await this.productService.getFeaturedProducts();

    // Warm category pages
    const categories = await this.categoryService.getAllCategories();
    for (const category of categories) {
      await this.productService.getProductsByCategory(category.id);
    }

    console.log('Cache warming completed');
  }

  @OnApplicationBootstrap()
  async warmCacheOnStartup(): Promise<void> {
    // Warm critical data on startup
    await this.warmProductCache();
  }
}
```

### 3. Cache Partitioning

**Organize cache keys for better management.**

```ts
export class CacheKeyBuilder {
  static user(id: number): string {
    return `user:${id}`;
  }

  static userPosts(userId: number, page: number = 1): string {
    return `user:${userId}:posts:page:${page}`;
  }

  static product(id: number): string {
    return `product:${id}`;
  }

  static productReviews(productId: number, sort: string = 'recent'): string {
    return `product:${productId}:reviews:sort:${sort}`;
  }

  static categoryProducts(categoryId: number, filters: any): string {
    const filterHash = this.hashFilters(filters);
    return `category:${categoryId}:products:filters:${filterHash}`;
  }

  private static hashFilters(filters: any): string {
    // Create deterministic hash of filter object
    const sortedFilters = Object.keys(filters)
      .sort()
      .reduce((result, key) => {
        result[key] = filters[key];
        return result;
      }, {});

    return require('crypto')
      .createHash('md5')
      .update(JSON.stringify(sortedFilters))
      .digest('hex')
      .substring(0, 8);
  }
}
```

---

## 🧪 Cache Performance Monitoring

### Cache Metrics

```ts
@Injectable()
export class CacheMetricsService {
  private metrics = {
    hits: 0,
    misses: 0,
    sets: 0,
    deletes: 0
  };

  recordHit(): void {
    this.metrics.hits++;
  }

  recordMiss(): void {
    this.metrics.misses++;
  }

  recordSet(): void {
    this.metrics.sets++;
  }

  recordDelete(): void {
    this.metrics.deletes++;
  }

  getMetrics() {
    const totalRequests = this.metrics.hits + this.metrics.misses;
    const hitRate = totalRequests > 0 ? (this.metrics.hits / totalRequests) * 100 : 0;

    return {
      ...this.metrics,
      hitRate: `${hitRate.toFixed(2)}%`,
      totalRequests
    };
  }

  reset(): void {
    this.metrics = { hits: 0, misses: 0, sets: 0, deletes: 0 };
  }
}
```

### Cache Monitoring Endpoint

```ts
@Controller('cache')
export class CacheController {
  constructor(private cacheMetrics: CacheMetricsService) {}

  @Get('metrics')
  getCacheMetrics() {
    return this.cacheMetrics.getMetrics();
  }

  @Post('reset-metrics')
  resetMetrics() {
    this.cacheMetrics.reset();
    return { message: 'Cache metrics reset' };
  }
}
```

---

## ⚠️ Caching Pitfalls & Solutions

### 1. Cache Invalidation Issues

**Problem:** Stale data in cache.

```ts
// Bad: Manual invalidation everywhere
await this.cacheService.delete('user_123');
await this.cacheService.delete('user_posts_123');
await this.cacheService.delete('user_feed_123');
// ... many more
```

**Solution:** Event-driven invalidation.

```ts
@Injectable()
export class CacheInvalidationService {
  constructor(private cacheService: CacheService) {}

  @OnEvent('user.updated')
  async handleUserUpdate(payload: { userId: number }) {
    await this.invalidateUserCache(payload.userId);
  }

  @OnEvent('user.deleted')
  async handleUserDelete(payload: { userId: number }) {
    await this.invalidateUserCache(payload.userId);
  }

  private async invalidateUserCache(userId: number): Promise<void> {
    const keys = [
      `user:${userId}`,
      `user:${userId}:posts`,
      `user:${userId}:profile`
    ];

    await Promise.all(keys.map(key => this.cacheService.delete(key)));
  }
}
```

### 2. Cache Penetration

**Problem:** Non-existent data requests flood the database.

```ts
// Attacker requests non-existent users
GET /users/999999999
// Cache miss -> Database query -> Still not found
// Repeat thousands of times
```

**Solution:** Cache negative results.

```ts
async getUser(userId: number): Promise<User | null> {
  const cacheKey = `user:${userId}`;

  const cached = await this.cacheService.get(cacheKey);
  if (cached !== undefined) { // Check for null explicitly
    return cached;
  }

  const user = await this.userRepo.findOneBy({ id: userId });

  // Cache both positive and negative results
  await this.cacheService.set(cacheKey, user, user ? 900 : 300); // Shorter TTL for negatives

  return user;
}
```

### 3. Cache Avalanche

**Problem:** Mass cache expiration causes database overload.

**Solution:** Staggered expiration times.

```ts
async setStaggered(key: string, data: any, baseTtl: number): Promise<void> {
  // Add random jitter to prevent simultaneous expiration
  const jitter = Math.random() * 0.1 * baseTtl; // ±10% variation
  const ttl = Math.floor(baseTtl + jitter);

  await this.cacheService.set(key, data, ttl);
}
```

---

## 🚀 Performance Optimization

### Cache Compression

```ts
// Compress large objects
import * as zlib from 'zlib';

async setCompressed(key: string, data: any, ttlSeconds: number): Promise<void> {
  const serialized = JSON.stringify(data);
  const compressed = zlib.gzipSync(Buffer.from(serialized));

  // Only compress if it actually saves space
  if (compressed.length < serialized.length) {
    await this.redisService.set(`${key}:compressed`, compressed, ttlSeconds);
    await this.redisService.set(`${key}:metadata`, { compressed: true }, ttlSeconds);
  } else {
    await this.redisService.set(key, data, ttlSeconds);
  }
}

async getCompressed<T>(key: string): Promise<T | null> {
  const metadata = await this.redisService.get(`${key}:metadata`);

  if (metadata?.compressed) {
    const compressed = await this.redisService.get(`${key}:compressed`);
    if (!compressed) return null;

    const decompressed = zlib.gunzipSync(Buffer.from(compressed));
    return JSON.parse(decompressed.toString());
  }

  return await this.redisService.get<T>(key);
}
```

### Database Connection Pooling

```ts
// Optimize database connections for cached applications
{
  type: 'postgres',
  // Reduce connections since many requests will be cached
  extra: {
    max: 10,  // Lower than usual
    min: 2,
    idleTimeoutMillis: 30000,
    acquireTimeoutMillis: 60000,
  }
}
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Cache Hit Ratio | Percentage of requests served from cache | 95% hit rate |
| Cache Invalidation | Removing stale data from cache | Event-driven invalidation |
| Cache Penetration | Requests for non-existent data | Cache negative results |
| Cache Avalanche | Mass cache expiration | Staggered expiration |
| Redis | In-memory data store | Key-value caching |
| Cache-Aside | Application manages cache | Lazy loading pattern |

---

## 🔧 Cache Management

### Cache Warming Scripts

```bash
#!/bin/bash
# cache_warm.sh

echo "Starting cache warming..."

# Warm user data
psql -c "SELECT warm_user_cache();"

# Warm product catalog
psql -c "SELECT warm_product_cache();"

# Warm search indexes
psql -c "SELECT warm_search_cache();"

echo "Cache warming completed"
```

### Monitoring Cache Health

```sql
-- Redis monitoring
redis-cli info stats

-- Cache hit/miss ratios
redis-cli --eval cache_stats.lua

-- Memory usage
redis-cli info memory
```

---

## 🧾 Summary

| Caching Layer | Use Case | TTL | Invalidation |
|---------------|----------|-----|-------------|
| **Memory Cache** | Session data, config | Short (5-15 min) | Manual/Event |
| **Redis Cache** | API responses, DB queries | Medium (15-60 min) | TTL/Event |
| **HTTP Cache** | Static content | Long (1-24 hours) | Manual |
| **DB Cache** | Query results | Varies | On data change |

---

## 🧩 Quick Interview Question

> **Q:** How do you handle cache invalidation in a distributed system?

**A:** Use a combination of TTL-based expiration, event-driven invalidation with message queues, and cache versioning. Implement cache-aside pattern where the application is responsible for both reading from and writing to the cache, and use techniques like cache tagging or key patterns for efficient bulk invalidation.
