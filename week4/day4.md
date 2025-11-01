## ⚡ Advanced Query Optimization Techniques

Building on our previous optimization discussions, today we dive into advanced PostgreSQL query optimization techniques used by high-performance systems. We'll explore query planning, execution strategies, parallel processing, and advanced indexing techniques that can dramatically improve performance.

---

## 🧮 Understanding the PostgreSQL Query Planner

### Query Planning Pipeline

1. **Parser** → Converts SQL to parse tree
2. **Analyzer** → Resolves names and types
3. **Rewriter** → Applies rules (views, subqueries)
4. **Planner** → Creates execution plan
5. **Executor** → Runs the plan

### Cost-Based Optimization

PostgreSQL uses **cost estimation** to choose the best execution plan:

```sql
-- View detailed cost information
EXPLAIN (ANALYZE, VERBOSE, COSTS, BUFFERS, TIMING)
SELECT * FROM users WHERE age > 25 ORDER BY created_at DESC LIMIT 10;
```

**Cost Components:**
- **Startup Cost**: Time before first row
- **Total Cost**: Time for complete query
- **Rows**: Estimated result count
- **Width**: Average row width in bytes

### Plan Exploration

```sql
-- See all possible plans (very expensive!)
SET enable_seqscan = off;
SET enable_indexscan = off;
SET enable_bitmapscan = off;
EXPLAIN SELECT * FROM users WHERE age > 25;

-- Reset
RESET enable_seqscan;
RESET enable_indexscan;
RESET enable_bitmapscan;
```

---

## 🚀 Advanced Indexing Strategies

### Partial Indexes with Predicates

```sql
-- Index only active users (smaller, faster)
CREATE INDEX idx_active_users_email ON users(email) WHERE active = true;

-- Index recent orders
CREATE INDEX idx_recent_orders_customer ON orders(customer_id, created_at DESC)
WHERE created_at > CURRENT_DATE - INTERVAL '90 days';

-- Index non-null values
CREATE INDEX idx_users_phone ON users(phone) WHERE phone IS NOT NULL;
```

### Expression Indexes

```sql
-- Index on computed values
CREATE INDEX idx_users_full_name ON users((first_name || ' ' || last_name));

-- Index on JSON paths
CREATE INDEX idx_products_metadata_category ON products((metadata->>'category'));

-- Index on array operations
CREATE INDEX idx_posts_tags ON posts USING GIN (tags);

-- Functional index
CREATE INDEX idx_users_email_lower ON users(LOWER(email));
```

### Multi-Column Indexes with Order

```sql
-- For queries with multiple WHERE conditions
CREATE INDEX idx_orders_compound ON orders(customer_id, status, created_at DESC);

-- Supports queries starting with leftmost columns:
-- ✅ WHERE customer_id = ? AND status = ?
-- ✅ WHERE customer_id = ? AND status = ? ORDER BY created_at DESC
-- ❌ WHERE status = ? (doesn't start with customer_id)
```

### Index-Only Scans Optimization

```sql
-- Ensure index covers all needed columns
CREATE INDEX idx_users_covering ON users(id, name, email, active, created_at);

-- This query can use index-only scan
SELECT id, name, email FROM users WHERE active = true ORDER BY created_at DESC;
```

---

## 🏭 Parallel Query Execution

### Enabling Parallel Processing

```sql
-- Enable parallel queries
SET max_parallel_workers_per_gather = 4;
SET max_parallel_workers = 8;
SET parallel_tuple_cost = 0.1;  -- Encourage parallelism
SET parallel_setup_cost = 1000; -- Discourage for small queries

-- Check if parallel query is used
EXPLAIN (ANALYZE) SELECT COUNT(*) FROM large_table;
```

### Parallel Query Types

#### 1. Parallel Sequential Scan

```sql
-- Large table scan benefits from parallelism
EXPLAIN (ANALYZE) SELECT COUNT(*) FROM events WHERE created_at > '2024-01-01';
-- Output: Gather (parallel workers: 4)
```

#### 2. Parallel Index Scan

```sql
-- Parallel index operations
CREATE INDEX idx_events_created_at ON events(created_at);
EXPLAIN (ANALYZE) SELECT * FROM events WHERE created_at BETWEEN '2024-01-01' AND '2024-01-31';
```

#### 3. Parallel Aggregation

```sql
-- Parallel GROUP BY
EXPLAIN (ANALYZE)
SELECT DATE(created_at), COUNT(*)
FROM events
WHERE created_at >= '2024-01-01'
GROUP BY DATE(created_at);
```

### Optimizing for Parallel Execution

```sql
-- Increase work memory for parallel workers
SET work_mem = '64MB';  -- Per worker
SET maintenance_work_mem = '256MB';

-- Ensure enough parallel workers
SHOW max_worker_processes;  -- Should be > max_parallel_workers

-- Monitor parallel query performance
SELECT
  pid,
  query,
  waiting,
  backend_type
FROM pg_stat_activity
WHERE backend_type = 'parallel worker';
```

---

## 🔍 Advanced Query Analysis

### Query Execution Statistics

```sql
-- Enable query statistics
CREATE EXTENSION pg_stat_statements;

-- View slow queries
SELECT
  query,
  calls,
  total_time,
  mean_time,
  rows,
  shared_blks_hit,
  shared_blks_read,
  temp_blks_written
FROM pg_stat_statements
WHERE mean_time > 1000  -- Over 1 second average
ORDER BY mean_time DESC
LIMIT 10;

-- Reset statistics
SELECT pg_stat_statements_reset();
```

### Buffer Cache Analysis

```sql
-- View buffer cache contents
SELECT
  c.relname as table_name,
  count(*) as buffers,
  pg_size_pretty(count(*) * 8192) as size
FROM pg_buffercache b
JOIN pg_class c ON b.relfilenode = c.relfilenode
GROUP BY c.relname
ORDER BY count(*) DESC
LIMIT 10;

-- Cache hit ratio
SELECT
  sum(blks_hit) * 100 / (sum(blks_hit) + sum(blks_read)) as cache_hit_ratio
FROM pg_stat_database
WHERE datname = current_database();
```

### Index Usage Analysis

```sql
-- Check index usage
SELECT
  schemaname,
  tablename,
  indexname,
  idx_scan,
  idx_tup_read,
  idx_tup_fetch
FROM pg_stat_user_indexes
ORDER BY idx_scan DESC;

-- Unused indexes (potential cleanup)
SELECT
  schemaname,
  tablename,
  indexname,
  idx_scan
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;
```

---

## ⚡ Query Rewriting Techniques

### Subquery Optimization

```sql
-- Inefficient: Correlated subquery
SELECT u.name,
       (SELECT COUNT(*) FROM orders o WHERE o.user_id = u.id) as order_count
FROM users u;

-- Optimized: JOIN
SELECT u.name, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.name;

-- Even better: Window function
SELECT name, COUNT(*) OVER (PARTITION BY user_id) as order_count
FROM users u
JOIN orders o ON u.id = o.user_id;
```

### CTE (Common Table Expression) Optimization

```sql
-- CTE with MATERIALIZED (forces computation)
WITH RECURSIVE category_tree AS (
  SELECT id, name, parent_id, 1 as level
  FROM categories
  WHERE parent_id IS NULL

  UNION ALL

  SELECT c.id, c.name, c.parent_id, ct.level + 1
  FROM categories c
  JOIN category_tree ct ON c.parent_id = ct.id
)
SELECT * FROM category_tree;
```

### LATERAL Joins for Correlated Subqueries

```sql
-- LATERAL allows correlated subqueries in FROM clause
SELECT u.name, latest_order.created_at, latest_order.total
FROM users u
CROSS JOIN LATERAL (
  SELECT created_at, total
  FROM orders o
  WHERE o.user_id = u.id
  ORDER BY created_at DESC
  LIMIT 1
) latest_order;
```

---

## 🧱 Advanced PostgreSQL Features

### Generated Columns

```sql
-- Virtual generated column (computed on read)
CREATE TABLE products (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100),
  price DECIMAL(10,2),
  tax_rate DECIMAL(3,2) DEFAULT 0.08,
  price_with_tax DECIMAL(10,2) GENERATED ALWAYS AS (price * (1 + tax_rate)) STORED
);

-- Use in queries
SELECT name, price, price_with_tax FROM products WHERE price_with_tax > 100;
```

### JSONB Optimization

```sql
-- GIN index for JSONB
CREATE INDEX idx_products_metadata_gin ON products USING GIN (metadata);

-- JSONB path queries
SELECT * FROM products
WHERE metadata @> '{"category": "electronics"}'
  AND metadata -> 'price' > '100';

-- Expression index on JSON path
CREATE INDEX idx_products_category ON products((metadata->>'category'));
CREATE INDEX idx_products_price ON products((metadata->>'price')::numeric);
```

### Array Operations

```sql
-- Array columns
CREATE TABLE posts (
  id SERIAL PRIMARY KEY,
  title VARCHAR(200),
  tags TEXT[]
);

-- GIN index for arrays
CREATE INDEX idx_posts_tags ON posts USING GIN (tags);

-- Array operations
SELECT * FROM posts WHERE tags @> ARRAY['postgresql', 'database'];
SELECT * FROM posts WHERE tags && ARRAY['tutorial', 'guide'];
```

---

## 🚀 Performance Monitoring & Tuning

### Real-Time Query Monitoring

```ts
@Injectable()
export class QueryPerformanceMonitor {
  constructor(private dataSource: DataSource) {}

  @Cron('*/5 * * * *') // Every 5 minutes
  async monitorSlowQueries(): Promise<void> {
    const slowQueries = await this.dataSource.query(`
      SELECT
        query,
        calls,
        total_time / 1000 as total_seconds,
        mean_time / 1000 as avg_seconds,
        rows
      FROM pg_stat_statements
      WHERE mean_time > 5000  -- Over 5 seconds
        AND calls > 10        -- Executed more than 10 times
      ORDER BY mean_time DESC
      LIMIT 5
    `);

    for (const query of slowQueries) {
      await this.alertSlowQuery(query);
      await this.logQueryForAnalysis(query);
    }
  }

  private async alertSlowQuery(query: any): Promise<void> {
    console.warn(`SLOW QUERY DETECTED:
      Query: ${query.query.substring(0, 100)}...
      Avg Time: ${query.avg_seconds.toFixed(2)}s
      Calls: ${query.calls}
      Total Rows: ${query.rows}
    `);
  }

  private async logQueryForAnalysis(query: any): Promise<void> {
    // Store for later analysis
    await this.dataSource.query(`
      INSERT INTO slow_query_log (query_text, avg_time, calls, total_rows, logged_at)
      VALUES ($1, $2, $3, $4, CURRENT_TIMESTAMP)
    `, [query.query, query.avg_seconds, query.calls, query.rows]);
  }
}
```

### Automated Index Recommendations

```ts
@Injectable()
export class IndexRecommenderService {
  constructor(private dataSource: DataSource) {}

  async analyzeMissingIndexes(): Promise<IndexRecommendation[]> {
    const recommendations: IndexRecommendation[] = [];

    // Find queries doing sequential scans on large tables
    const seqScans = await this.dataSource.query(`
      SELECT
        schemaname,
        tablename,
        seq_scan,
        seq_tup_read,
        idx_scan,
        n_tup_ins
      FROM pg_stat_user_tables
      WHERE seq_scan > idx_scan * 10  -- Much more seq scans than index scans
        AND n_tup_ins > 10000         -- Large enough table
      ORDER BY seq_tup_read DESC
    `);

    for (const table of seqScans) {
      const missingIndexes = await this.analyzeTableIndexes(table);
      recommendations.push(...missingIndexes);
    }

    return recommendations;
  }

  private async analyzeTableIndexes(table: any): Promise<IndexRecommendation[]> {
    // Analyze common query patterns for this table
    const recommendations: IndexRecommendation[] = [];

    // Check for missing foreign key indexes
    const fkColumns = await this.dataSource.query(`
      SELECT kcu.column_name
      FROM information_schema.key_column_usage kcu
      JOIN information_schema.table_constraints tc
        ON kcu.constraint_name = tc.constraint_name
      WHERE tc.constraint_type = 'FOREIGN KEY'
        AND kcu.table_name = $1
        AND kcu.table_schema = $2
    `, [table.tablename, table.schemaname]);

    for (const fk of fkColumns) {
      const hasIndex = await this.checkIndexExists(table, fk.column_name);
      if (!hasIndex) {
        recommendations.push({
          table: table.tablename,
          columns: [fk.column_name],
          reason: 'Foreign key column should be indexed',
          impact: 'High'
        });
      }
    }

    return recommendations;
  }

  private async checkIndexExists(table: any, column: string): Promise<boolean> {
    const result = await this.dataSource.query(`
      SELECT 1 FROM pg_indexes
      WHERE schemaname = $1
        AND tablename = $2
        AND indexdef LIKE '%' || $3 || '%'
    `, [table.schemaname, table.tablename, column]);

    return result.length > 0;
  }
}
```

---

## 🧪 Query Optimization Testing

### Performance Regression Testing

```ts
describe('Query Performance Tests', () => {
  let testDataSource: DataSource;

  beforeAll(async () => {
    testDataSource = new DataSource({
      // Test database config
      type: 'postgres',
      database: 'query_perf_test',
      // ... other config
    });
    await testDataSource.initialize();
  });

  afterAll(async () => {
    await testDataSource.destroy();
  });

  it('should maintain query performance under load', async () => {
    const baselineMetrics = await measureQueryPerformance();

    // Simulate load
    await simulateConcurrentLoad(50, 100); // 50 concurrent users, 100 requests each

    const loadMetrics = await measureQueryPerformance();

    // Assert performance degradation is within acceptable limits
    expect(loadMetrics.avgResponseTime).toBeLessThan(baselineMetrics.avgResponseTime * 2);
    expect(loadMetrics.errorRate).toBeLessThan(0.05); // Less than 5% errors
  });

  it('should use optimal execution plans', async () => {
    const plan = await testDataSource.query(`
      EXPLAIN (FORMAT JSON)
      SELECT u.name, COUNT(o.id)
      FROM users u
      LEFT JOIN orders o ON u.id = o.user_id
      WHERE u.created_at > $1
      GROUP BY u.id, u.name
    `, ['2024-01-01']);

    // Assert that index scans are used
    const planJson = plan[0]['EXPLAIN'];
    expect(planJson).toContainIndexScan();
    expect(planJson).not.toContainSeqScan();
  });

  async function measureQueryPerformance(): Promise<PerformanceMetrics> {
    const startTime = Date.now();
    const responseTimes: number[] = [];
    let errorCount = 0;

    // Execute test queries
    for (let i = 0; i < 100; i++) {
      try {
        const queryStart = Date.now();
        await testDataSource.query('SELECT * FROM users WHERE id = $1', [Math.floor(Math.random() * 1000) + 1]);
        responseTimes.push(Date.now() - queryStart);
      } catch (error) {
        errorCount++;
      }
    }

    const totalTime = Date.now() - startTime;
    const avgResponseTime = responseTimes.reduce((a, b) => a + b, 0) / responseTimes.length;

    return {
      totalTime,
      avgResponseTime,
      errorRate: errorCount / 100,
      throughput: 100 / (totalTime / 1000) // queries per second
    };
  }

  async function simulateConcurrentLoad(userCount: number, requestsPerUser: number): Promise<void> {
    const promises = [];

    for (let user = 0; user < userCount; user++) {
      for (let req = 0; req < requestsPerUser; req++) {
        promises.push(
          testDataSource.query('SELECT * FROM users WHERE active = true LIMIT 10')
        );
      }
    }

    await Promise.all(promises);
  }
});
```

---

## 🔧 Advanced Configuration Tuning

### PostgreSQL.conf Optimization

```sql
-- Memory settings
shared_buffers = '256MB'                    # 25% of RAM
effective_cache_size = '1GB'               # 75% of RAM
work_mem = '4MB'                           # Per connection
maintenance_work_mem = '64MB'              # For maintenance operations

-- Parallel processing
max_parallel_workers_per_gather = 4
max_parallel_workers = 8
parallel_tuple_cost = 0.1
parallel_setup_cost = 1000

-- Query planning
random_page_cost = 1.1                     # For SSDs
effective_io_concurrency = 200             # For SSDs

-- Logging
log_min_duration_statement = 1000          # Log queries over 1 second
log_checkpoints = on
log_lock_waits = on
log_temp_files = 0

-- Autovacuum
autovacuum_max_workers = 4
autovacuum_naptime = '20s'
autovacuum_vacuum_threshold = 50
autovacuum_analyze_threshold = 50
```

### Connection Pool Optimization

```ts
// Advanced PgBouncer configuration
const pgbouncerConfig = {
  // Pool settings
  pool_mode: 'transaction',  // Release connection after each transaction
  max_client_conn: 1000,
  default_pool_size: 20,
  reserve_pool_size: 5,

  // Timeouts
  server_idle_timeout: 30,
  client_idle_timeout: 300,
  server_lifetime: 3600,

  // Health checks
  server_health_period: 30,
  server_health_max_age: 60,

  // Load balancing
  load_balance_hosts: true,

  // Monitoring
  stats_period: 60,
  log_stats: true
};
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Query Plan | How PostgreSQL executes a query | EXPLAIN output |
| Cost Estimation | Planner's calculation of execution cost | Lower cost = better plan |
| Index-Only Scan | Data retrieved from index only | Covering indexes |
| Parallel Query | Multiple workers execute query | Gather node in plan |
| Buffer Cache | PostgreSQL's memory cache | shared_buffers |
| Work Mem | Memory per connection for sorts | work_mem setting |

---

## 🔍 Query Optimization Checklist

- [ ] **EXPLAIN ANALYZE** all slow queries (>100ms)
- [ ] **Check index usage** with pg_stat_user_indexes
- [ ] **Verify cache hit ratio** > 95%
- [ ] **Ensure proper index selectivity** (>5% distinct values)
- [ ] **Use covering indexes** to avoid table lookups
- [ ] **Consider partial indexes** for filtered data
- [ ] **Enable parallel queries** for large operations
- [ ] **Monitor buffer cache** usage
- [ ] **Tune work_mem** based on query patterns
- [ ] **Use appropriate data types** (avoid text for short strings)

---

## 🧾 Summary

| Optimization Technique | Use Case | Impact | Complexity |
|------------------------|----------|--------|------------|
| **Index Optimization** | Selective queries | High | Low |
| **Query Rewriting** | Complex queries | Medium-High | Medium |
| **Parallel Processing** | Large datasets | High | Low |
| **Memory Tuning** | All queries | Medium | Low |
| **
