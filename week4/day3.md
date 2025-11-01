## 🏗️ Database Replication & High Availability

Today we explore database replication and high availability strategies used by production systems. We'll cover PostgreSQL streaming replication, failover mechanisms, and architectures that ensure your database stays online even during failures. These concepts are crucial for building resilient, enterprise-grade applications.

---

## 🧮 PostgreSQL Replication Fundamentals

### What is Database Replication?

**Replication** is the process of copying and maintaining database objects across multiple database servers. It ensures data consistency and provides redundancy for high availability.

### Replication Types

#### 1. Streaming Replication (Physical)

**Real-time replication of WAL (Write-Ahead Log) files.**

```sql
-- On primary server (postgresql.conf)
wal_level = replica
max_wal_senders = 3
wal_keep_segments = 64

-- Create replication user
CREATE USER replicator REPLICATION LOGIN ENCRYPTED PASSWORD 'replication_password';

-- Grant replication permissions
GRANT pg_read_all_data TO replicator;
```

**Setup replica:**

```bash
# On replica server
pg_basebackup -h primary_host -U replicator -D /var/lib/postgresql/data -P --wal-method=stream

# Create standby.signal file
touch /var/lib/postgresql/data/standby.signal

# Configure recovery.conf
echo "primary_conninfo = 'host=primary_host port=5432 user=replicator password=replication_password'" > /var/lib/postgresql/data/postgresql.auto.conf

# Start replica
sudo systemctl start postgresql
```

#### 2. Logical Replication

**Replicates specific tables/changes at the logical level.**

```sql
-- Create publication on primary
CREATE PUBLICATION sales_pub FOR TABLE sales, customers;

-- Create subscription on replica
CREATE SUBSCRIPTION sales_sub
CONNECTION 'host=primary_host port=5432 user=replicator password=password dbname=sales_db'
PUBLICATION sales_pub;
```

---

## 🏢 High Availability Architectures

### Master-Slave Replication

```ts
@Injectable()
export class MasterSlaveDatabaseService {
  private masterConnection: DataSource;
  private slaveConnections: DataSource[] = [];

  constructor() {
    this.initializeConnections();
  }

  private initializeConnections(): void {
    // Master connection
    this.masterConnection = new DataSource({
      type: 'postgres',
      host: 'master.db.internal',
      // ... master config
    });

    // Slave connections
    this.slaveConnections = [
      new DataSource({ /* slave 1 config */ }),
      new DataSource({ /* slave 2 config */ }),
      new DataSource({ /* slave 3 config */ }),
    ];
  }

  // Route writes to master
  async executeWriteOperation<T>(operation: (conn: DataSource) => Promise<T>): Promise<T> {
    return await operation(this.masterConnection);
  }

  // Route reads to slaves (load balanced)
  async executeReadOperation<T>(operation: (conn: DataSource) => Promise<T>): Promise<T> {
    const slave = this.getRandomSlave();
    return await operation(slave);
  }

  private getRandomSlave(): DataSource {
    const randomIndex = Math.floor(Math.random() * this.slaveConnections.length);
    return this.slaveConnections[randomIndex];
  }

  // Smart routing based on operation type
  async executeQuery<T>(
    query: string,
    params: any[],
    isWriteOperation: boolean = false
  ): Promise<T> {
    if (isWriteOperation) {
      return await this.masterConnection.query(query, params);
    } else {
      const slave = this.getRandomSlave();
      return await slave.query(query, params);
    }
  }
}
```

### Auto-Failover with Patroni

**Patroni provides automated failover for PostgreSQL clusters.**

```yaml
# patroni.yml
scope: postgres-cluster
namespace: /db/
name: postgresql-0

restapi:
  listen: 0.0.0.0:8008
  connect_address: 10.0.0.1:8008

etcd:
  host: 127.0.0.1:2379

bootstrap:
  dcs:
    ttl: 30
    loop_wait: 10
    retry_timeout: 10
    maximum_lag_on_failover: 1048576
    postgresql:
      use_pg_rewind: true
      use_slots: true
      parameters:
        wal_level: replica
        hot_standby: on
        wal_keep_segments: 8
        max_wal_senders: 10
        max_replication_slots: 10
        checkpoint_completion_target: 0.9

  initdb:
    - encoding: UTF8
    - data-checksums

  pg_hba:
    - host replication replicator 0.0.0.0/0 md5
    - host all all 0.0.0.0/0 md5

postgresql:
  listen: 0.0.0.0:5432
  connect_address: 10.0.0.1:5432
  data_dir: /var/lib/postgresql/data
  bin_dir: /usr/lib/postgresql/13/bin
  pgpass: /tmp/pgpass
  authentication:
    replication:
      username: replicator
      password: replication_password
    superuser:
      username: postgres
      password: postgres_password
  parameters:
    unix_socket_directories: /var/run/postgresql
```

---

## 🔄 Replication Monitoring & Management

### Replication Lag Monitoring

```sql
-- Check replication lag on primary
SELECT
  client_addr,
  usename,
  application_name,
  state,
  sync_state,
  pg_wal_lsn_diff(pg_current_wal_lsn(), sent_lsn) as sent_lag,
  pg_wal_lsn_diff(pg_current_wal_lsn(), write_lsn) as write_lag,
  pg_wal_lsn_diff(pg_current_wal_lsn(), flush_lsn) as flush_lag,
  pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) as replay_lag
FROM pg_stat_replication;

-- Check replication lag on replica
SELECT
  now() - pg_last_xact_replay_timestamp() as replication_lag,
  pg_is_in_recovery() as is_replica,
  pg_last_wal_receive_lsn() as last_received_lsn,
  pg_last_wal_replay_lsn() as last_replayed_lsn
FROM pg_stat_wal_receiver;
```

### Automated Failover Detection

```ts
@Injectable()
export class ReplicationMonitor {
  constructor(
    private dataSource: DataSource,
    private alertingService: AlertingService
  ) {}

  @Cron('*/30 * * * * *') // Every 30 seconds
  async checkReplicationHealth(): Promise<void> {
    try {
      const replicationStatus = await this.getReplicationStatus();

      for (const replica of replicationStatus) {
        if (replica.replay_lag > 300000) { // 300MB lag
          await this.alertingService.alert(
            'High Replication Lag',
            `Replica ${replica.application_name} has ${replica.replay_lag} bytes of lag`
          );
        }

        if (replica.state !== 'streaming') {
          await this.alertingService.alert(
            'Replication Not Streaming',
            `Replica ${replica.application_name} is in ${replica.state} state`
          );
        }
      }
    } catch (error) {
      console.error('Replication monitoring failed:', error);
    }
  }

  private async getReplicationStatus(): Promise<ReplicationStatus[]> {
    const result = await this.dataSource.query(`
      SELECT
        application_name,
        state,
        pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) as replay_lag
      FROM pg_stat_replication
    `);

    return result;
  }
}
```

---

## 🛡️ Disaster Recovery Strategies

### Point-in-Time Recovery (PITR)

```bash
#!/bin/bash
# pitr_recovery.sh

RECOVERY_TIME=$1
BACKUP_DIR="/backups"
DATA_DIR="/var/lib/postgresql/data"

# Stop PostgreSQL
sudo systemctl stop postgresql

# Remove old data
sudo rm -rf $DATA_DIR/*

# Restore base backup
sudo tar -xzf $BACKUP_DIR/base_backup.tar.gz -C $DATA_DIR

# Create recovery.conf
cat > $DATA_DIR/recovery.conf << EOF
restore_command = 'cp $BACKUP_DIR/wal/%f %p'
recovery_target_time = '$RECOVERY_TIME'
recovery_target_action = 'promote'
EOF

# Start PostgreSQL (will enter recovery mode)
sudo systemctl start postgresql

# Monitor recovery
tail -f /var/log/postgresql/postgresql.log
```

### Multi-Region Replication

```ts
@Injectable()
export class MultiRegionReplicationManager {
  constructor(
    private primaryRegionDb: DataSource,
    private secondaryRegionDb: DataSource,
    private replicationQueue: MessageQueue
  ) {}

  async setupCrossRegionReplication(): Promise<void> {
    // Setup logical replication between regions
    await this.createPublication('user_changes', ['users', 'profiles']);
    await this.createSubscription('user_changes_sync');

    // Setup conflict resolution
    await this.setupConflictResolution();
  }

  async handleRegionalFailover(failedRegion: string): Promise<void> {
    console.log(`Handling failover for region: ${failedRegion}`);

    // Promote secondary region to primary
    await this.promoteSecondaryRegion();

    // Update DNS/application config
    await this.updateRoutingConfiguration();

    // Notify monitoring systems
    await this.alertingService.alert('Regional Failover', `Switched to secondary region`);
  }

  private async promoteSecondaryRegion(): Promise<void> {
    // Execute pg_ctl promote or similar
    await this.secondaryRegionDb.query('SELECT pg_promote()');
  }

  private async updateRoutingConfiguration(): Promise<void> {
    // Update load balancer, DNS, etc.
    await this.loadBalancerService.updatePrimaryRegion('secondary-region');
    await this.dnsService.updateDatabaseEndpoint('secondary-region-db.internal');
  }
}
```

---

## ⚡ Load Balancing & Connection Routing

### Intelligent Connection Router

```ts
@Injectable()
export class IntelligentConnectionRouter {
  private connections: Map<string, ConnectionPool> = new Map();

  constructor(private healthChecker: DatabaseHealthChecker) {}

  async getConnection(operationType: 'read' | 'write', tableName?: string): Promise<DataSource> {
    if (operationType === 'write') {
      return this.getMasterConnection();
    }

    // For reads, use intelligent routing
    return await this.getOptimalReadConnection(tableName);
  }

  private async getOptimalReadConnection(tableName?: string): Promise<DataSource> {
    const healthyReplicas = await this.getHealthyReplicas();

    if (!tableName) {
      // Simple round-robin for general reads
      return this.roundRobinSelect(healthyReplicas);
    }

    // Route based on data locality
    return await this.routeByDataLocality(tableName, healthyReplicas);
  }

  private async routeByDataLocality(tableName: string, replicas: DataSource[]): Promise<DataSource> {
    // Check which replica has the most recent data for this table
    const replicaFreshness = await Promise.all(
      replicas.map(async (replica, index) => {
        const freshness = await this.checkDataFreshness(replica, tableName);
        return { replica, index, freshness };
      })
    );

    // Return replica with most recent data
    const freshest = replicaFreshness.reduce((prev, current) =>
      current.freshness > prev.freshness ? current : prev
    );

    return freshest.replica;
  }

  private async checkDataFreshness(connection: DataSource, tableName: string): Promise<number> {
    // Check last modification timestamp or LSN
    const result = await connection.query(`
      SELECT pg_current_wal_lsn()::text as current_lsn
    `);

    return parseInt(result[0].current_lsn, 16); // Convert LSN to number
  }

  private roundRobinSelect(replicas: DataSource[]): DataSource {
    const index = Math.floor(Math.random() * replicas.length);
    return replicas[index];
  }
}
```

---

## 🧪 Testing High Availability

### Chaos Engineering for Databases

```ts
@Injectable()
export class DatabaseChaosTester {
  constructor(
    private dbManager: DatabaseManager,
    private monitoring: MonitoringService
  ) {}

  async simulateNetworkPartition(durationSeconds: number = 30): Promise<void> {
    console.log('Starting network partition simulation...');

    // Isolate a replica
    await this.isolateReplica('replica-2');

    // Wait for partition duration
    await this.delay(durationSeconds * 1000);

    // Restore connectivity
    await this.restoreReplica('replica-2');

    // Check data consistency
    await this.verifyDataConsistency();

    console.log('Network partition simulation completed');
  }

  async simulatePrimaryFailure(): Promise<void> {
    console.log('Simulating primary database failure...');

    // Stop primary database
    await this.stopPrimaryDatabase();

    // Wait for failover
    await this.waitForFailover();

    // Verify secondary became primary
    await this.verifyFailoverSuccess();

    // Test application connectivity
    await this.testApplicationConnectivity();

    console.log('Primary failure simulation completed');
  }

  async simulateHighLoad(): Promise<void> {
    console.log('Starting high load simulation...');

    const promises = [];
    for (let i = 0; i < 1000; i++) {
      promises.push(this.simulateUserRequest());
    }

    const startTime = Date.now();
    await Promise.all(promises);
    const endTime = Date.now();

    const rps = 1000 / ((endTime - startTime) / 1000);
    console.log(`Achieved ${rps.toFixed(2)} requests per second`);

    // Check system stability
    await this.checkSystemStability();
  }

  private async simulateUserRequest(): Promise<void> {
    // Simulate a typical user request pattern
    await this.dbManager.executeReadOperation(async (conn) => {
      return await conn.query('SELECT * FROM users WHERE id = $1', [Math.floor(Math.random() * 10000)]);
    });
  }

  private async checkSystemStability(): Promise<void> {
    const metrics = await this.monitoring.getCurrentMetrics();

    if (metrics.errorRate > 0.05) { // 5% error rate
      throw new Error('System became unstable under load');
    }

    if (metrics.avgResponseTime > 2000) { // 2 second average
      throw new Error('Response times degraded significantly');
    }
  }
}
```

---

## 🚀 Advanced Replication Features

### Logical Replication with Filtering

```sql
-- Create publication with row filtering
CREATE PUBLICATION user_public_data FOR TABLE users
WHERE (active = true);

-- Create publication with column filtering
CREATE PUBLICATION product_catalog (product_id, name, price, category_id)
FOR TABLE products;

-- Subscribe with transformation
CREATE SUBSCRIPTION catalog_sync
CONNECTION 'host=primary dbname=store'
PUBLICATION product_catalog
WITH (copy_data = false); -- Don't copy existing data
```

### Bi-Directional Replication

```sql
-- Setup logical replication in both directions
-- Publication on server A
CREATE PUBLICATION server_a_pub FOR TABLE regional_sales;

-- Publication on server B
CREATE PUBLICATION server_b_pub FOR TABLE regional_sales;

-- Subscriptions
CREATE SUBSCRIPTION server_a_sub CONNECTION 'host=server_a' PUBLICATION server_a_pub;
CREATE SUBSCRIPTION server_b_sub CONNECTION 'host=server_b' PUBLICATION server_b_pub;
```

### Conflict Resolution

```sql
-- Custom conflict resolution function
CREATE OR REPLACE FUNCTION resolve_sales_conflict()
RETURNS TRIGGER AS $$
BEGIN
  -- Last write wins
  IF OLD.updated_at < NEW.updated_at THEN
    RETURN NEW;
  ELSE
    RETURN OLD;
  END IF;
END;
$$ LANGUAGE plpgsql;

-- Apply to subscription
ALTER SUBSCRIPTION sales_sync SET (conflict_resolution = 'apply_resolution_function');
```

---

## 📊 Monitoring & Alerting

### Comprehensive HA Dashboard

```ts
@Controller('health')
export class HealthController {
  constructor(
    private replicationMonitor: ReplicationMonitor,
    private failoverManager: FailoverManager,
    private loadBalancer: LoadBalancerService
  ) {}

  @Get()
  async getSystemHealth(): Promise<SystemHealth> {
    const [
      replicationHealth,
      failoverStatus,
      loadBalancerHealth,
      databaseMetrics
    ] = await Promise.all([
      this.replicationMonitor.getStatus(),
      this.failoverManager.getStatus(),
      this.loadBalancer.getHealth(),
      this.getDatabaseMetrics()
    ]);

    const overallHealth = this.calculateOverallHealth({
      replicationHealth,
      failoverStatus,
      loadBalancerHealth,
      databaseMetrics
    });

    return {
      status: overallHealth.status,
      uptime: overallHealth.uptime,
      components: {
        replication: replicationHealth,
        failover: failoverStatus,
        loadBalancer: loadBalancerHealth,
        database: databaseMetrics
      },
      timestamp: new Date()
    };
  }

  @Get('replication')
  async getReplicationDetails(): Promise<ReplicationDetails> {
    return await this.replicationMonitor.getDetailedStatus();
  }

  @Post('failover/test')
  async testFailover(): Promise<void> {
    // Trigger controlled failover test
    await this.failoverManager.initiateTestFailover();
  }

  private calculateOverallHealth(components: any): HealthStatus {
    const allHealthy = Object.values(components).every(
      (component: any) => component.status === 'healthy'
    );

    return {
      status: allHealthy ? 'healthy' : 'degraded',
      uptime: this.calculateUptime()
    };
  }

  private async getDatabaseMetrics(): Promise<DatabaseMetrics> {
    const connectionCount = await this.getActiveConnections();
    const replicationLag = await this.getReplicationLag();
    const cacheHitRate = await this.getCacheHitRate();

    return {
      connectionCount,
      replicationLag,
      cacheHitRate,
      status: this.determineDatabaseStatus({ connectionCount, replicationLag, cacheHitRate })
    };
  }
}
```

---

## 🛟 Backup & Recovery Automation

### Automated Backup Strategy

```ts
@Injectable()
export class AutomatedBackupService {
  constructor(
    private dbManager: DatabaseManager,
    private storageService: CloudStorageService,
    private alertingService: AlertingService
  ) {}

  @Cron('0 2 * * *') // Daily at 2 AM
  async performDailyBackup(): Promise<void> {
    try {
      console.log('Starting daily backup...');

      // Create backup
      const backupPath = await this.createBackup();

      // Validate backup
      await this.validateBackup(backupPath);

      // Upload to cloud storage
      await this.storageService.upload(backupPath, 'daily-backups/');

      // Cleanup old backups
      await this.cleanupOldBackups();

      // Log success
      await this.logBackupSuccess(backupPath);

      console.log('Daily backup completed successfully');
    } catch (error) {
      await this.alertingService.alert('Backup Failed', error.message);
      throw error;
    }
  }

  @Cron('0 3 * * 0') // Weekly on Sunday at 3 AM
  async performWeeklyBackup(): Promise<void> {
    // Similar to daily but keep longer retention
    const backupPath = await this.createBackup();
    await this.storageService.upload(backupPath, 'weekly-backups/');
  }

  private async createBackup(): Promise<string> {
    const timestamp = new Date().toISOString().slice(0, 19).replace(/:/g, '');
    const filename = `backup_${timestamp}.dump`;

    // Use pg_dump for logical backup
    const dumpCommand = `pg_dump -Fc -h ${process.env.DB_HOST} -U ${process.env.DB_USER} -d ${process.env.DB_NAME} > /tmp/${filename}`;

    await this.executeCommand(dumpCommand);

    return `/tmp/${filename}`;
  }

  private async validateBackup(backupPath: string): Promise<void> {
    // Test backup integrity
    const testCommand = `pg_restore --list ${backupPath} > /dev/null`;
    await this.executeCommand(testCommand);
  }

  private async executeCommand(command: string): Promise<void> {
    const { exec } = require('child_process');
    return new Promise((resolve, reject) => {
      exec(command, (error: any) => {
        if (error) reject(error);
        else resolve();
      });
    });
  }
}
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| Replication Lag | Delay between primary and replica | Check with pg_stat_replication |
| Failover | Automatic switch to standby server | Patroni, repmgr |
| Split-Brain | Multiple primaries in cluster | Use STONITH, quorum |
| RTO/RPO | Recovery objectives | RTO: 5 min, RPO: 1 min |
| Logical Replication | Table-level replication | Publications and subscriptions |
| Streaming Replication | WAL-level replication | Primary-standby setup |

---

## 🔧 Best Practices for High Availability

### Database Configuration

```sql
-- Optimized postgresql.conf for HA
# Replication settings
wal_level = replica
max_wal_senders = 10
wal_keep_segments = 100
max_replication_slots = 10

# Performance settings
shared_buffers = '256MB'
effective_cache_size = '1GB'
work_mem = '4MB'
maintenance_work_mem = '64MB'

# Monitoring
shared_preload_libraries = 'pg_stat_statements'
pg_stat_statements.track = 'all'
pg_stat_statements.max = 10000

# Logging
log_line_prefix = '%t [%p]: [%l-1] user=%u,db=%d,app=%a,client=%h '
log_statement = 'ddl'
log_checkpoints = on
log_lock_waits = on
```

### Application Configuration

```ts
// High availability connection configuration
const haDataSourceOptions = {
  type: 'postgres',
  replication: {
    master: {
      host: process.env.DB_MASTER_HOST,
      port: parseInt(process.env.DB_MASTER_PORT),
      username: process.env.DB_USER,
      password: process.env.DB_PASSWORD,
      database: process.env.DB_NAME
    },
    slaves: [
      {
        host: process.env.DB_SLAVE1_HOST,
        port: parseInt(process.env.DB_SLAVE1_PORT),
        username: process.env.DB_USER,
        password: process.env.DB_PASSWORD,
        database: process.env.DB_NAME
      },
      {
        host: process.env.DB_SLAVE2_HOST,
        port: parseInt(process.env.DB_SLAVE2_PORT),
        username: process.env.DB_USER,
        password: process.env.DB_PASSWORD,
        database: process.env.DB_NAME
      }
    ]
  },

  // Connection pool settings
  extra: {
    max: 20,
    min: 5,
    idleTimeoutMillis: 30000,
    acquireTimeoutMillis: 60000,
    // Retry failed connections
    retry: {
      max: 3,
      timeout: 5000
    }
  },

  // Health checks
  healthCheck: true,
  healthCheckQuery: 'SELECT 1',
  healthCheckInterval: 30000
};
```

---

## 🧾 Summary

| HA Strategy | Use Case | Complexity | Cost | RTO |
|-------------|----------|------------|------|-----|
| **Basic Replication** | Read scaling | Low | Low | Hours |
| **Streaming Replication** | HA + read scaling | Medium | Medium | Minutes |
| **Patroni Cluster** | Auto-failover | High | Medium | Seconds |
| **Multi-Region** | Disaster recovery | Very High | High | Minutes |

---

## 🧩 Quick Interview Question

> **Q:** How would you design a highly available PostgreSQL system for a global e-commerce platform?

**A:** Implement streaming replication with Patroni for automatic failover, use read replicas for global distribution, implement logical replication for cross-region data sync, set up comprehensive monitoring with automated alerting, and design the application layer to handle connection routing, retry logic, and graceful degradation. Include regular backup testing, chaos engineering practices, and a clear disaster recovery plan with defined RTO/RPO objectives.
