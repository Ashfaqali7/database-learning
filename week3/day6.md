## 💾 Database Backup, Restore & Migrations

Data is the lifeblood of any application, and protecting it through proper backup strategies is crucial. Database migrations ensure smooth schema evolution without data loss. Today we explore comprehensive backup solutions, disaster recovery, and migration strategies for PostgreSQL databases.

---

## 🛡️ Database Backup Strategies

### Types of Backups

#### 1. Logical Backups (SQL Dump)

**Exports database structure and data as SQL statements.**

```bash
# Full database backup
pg_dump mydb > mydb_backup.sql

# Specific table backup
pg_dump -t users mydb > users_backup.sql

# Schema-only backup (no data)
pg_dump --schema-only mydb > schema_backup.sql

# Data-only backup (no schema)
pg_dump --data-only mydb > data_backup.sql

# Compressed backup
pg_dump mydb | gzip > mydb_backup.sql.gz
```

**Restore from logical backup:**
```bash
# Create new database
createdb mydb_restore

# Restore from backup
psql mydb_restore < mydb_backup.sql

# Or from compressed backup
gunzip -c mydb_backup.sql.gz | psql mydb_restore
```

#### 2. Physical Backups (File System Copy)

**Copies database files directly from disk.**

```bash
# Stop PostgreSQL (for consistent backup)
sudo systemctl stop postgresql

# Create backup
tar -czf pg_backup.tar.gz /var/lib/postgresql/data/

# Start PostgreSQL
sudo systemctl start postgresql
```

**Restore physical backup:**
```bash
# Stop PostgreSQL
sudo systemctl stop postgresql

# Remove old data directory
sudo rm -rf /var/lib/postgresql/data/*

# Extract backup
sudo tar -xzf pg_backup.tar.gz -C /var/lib/postgresql/data/

# Fix permissions
sudo chown -R postgres:postgres /var/lib/postgresql/data/

# Start PostgreSQL
sudo systemctl start postgresql
```

#### 3. Continuous Archiving (WAL Archiving)

**Point-in-time recovery using Write-Ahead Logs.**

```sql
-- Enable WAL archiving in postgresql.conf
wal_level = replica
archive_mode = on
archive_command = 'cp %p /var/lib/postgresql/archive/%f'

-- Create base backup
pg_basebackup -D /var/lib/postgresql/backup/ -Ft -z -P

-- Restore to specific point in time
pg_restore -d mydb /var/lib/postgresql/backup/base.tar.gz
```

---

## 🔄 Point-in-Time Recovery (PITR)

### Setup WAL Archiving

```sql
-- postgresql.conf settings
wal_level = replica
archive_mode = on
archive_command = 'cp %p /archive/%f'
max_wal_senders = 3
wal_keep_segments = 64

-- Create archive directory
mkdir -p /archive
chown postgres:postgres /archive
```

### Create Base Backup

```bash
# Create backup directory
mkdir -p /backups/base

# Take base backup
pg_basebackup -D /backups/base -Ft -z -P -U postgres

# Or using pg_dump for logical backup
pg_dump -Fc mydb > /backups/base/mydb_base.dump
```

### Restore to Point in Time

```sql
-- Create recovery.conf in data directory
restore_command = 'cp /archive/%f %p'
recovery_target_time = '2024-01-15 14:30:00'
recovery_target_action = 'promote'

-- Start PostgreSQL (will enter recovery mode)
sudo systemctl start postgresql

-- Monitor recovery
tail -f /var/log/postgresql/postgresql.log
```

---

## 🏗️ Database Migrations

### What are Migrations?

**Migrations are scripts that modify database schema safely, allowing version control of database changes.**

### TypeORM Migration Structure

```ts
export class CreateUsersTable1640000000000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    // Create table
    await queryRunner.query(`
      CREATE TABLE users (
        id SERIAL PRIMARY KEY,
        email VARCHAR(150) UNIQUE NOT NULL,
        password_hash VARCHAR(255) NOT NULL,
        full_name VARCHAR(100),
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
        updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
      );
    `);

    // Create indexes
    await queryRunner.query(`
      CREATE INDEX idx_users_email ON users(email);
      CREATE INDEX idx_users_created_at ON users(created_at);
    `);
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    // Reverse the changes
    await queryRunner.query(`DROP TABLE IF EXISTS users;`);
  }
}
```

### Migration Best Practices

#### 1. Idempotent Migrations

```ts
export class AddUserStatusColumn1640000000001 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    // Check if column exists before adding
    const hasColumn = await queryRunner.hasColumn('users', 'status');
    if (!hasColumn) {
      await queryRunner.query(`
        ALTER TABLE users ADD COLUMN status VARCHAR(20) DEFAULT 'active';
      `);
    }
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    const hasColumn = await queryRunner.hasColumn('users', 'status');
    if (hasColumn) {
      await queryRunner.query(`ALTER TABLE users DROP COLUMN IF EXISTS status;`);
    }
  }
}
```

#### 2. Data Migrations

```ts
export class MigrateUserPasswords1640000000002 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    // Migrate existing password hashes to new format
    await queryRunner.query(`
      UPDATE users
      SET password_hash = CONCAT('bcrypt$', password_hash)
      WHERE password_hash NOT LIKE 'bcrypt%';
    `);
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    // Reverse the migration
    await queryRunner.query(`
      UPDATE users
      SET password_hash = SUBSTRING(password_hash FROM 8)
      WHERE password_hash LIKE 'bcrypt%';
    `);
  }
}
```

#### 3. Large Table Migrations

```ts
export class AddIndexToLargeTable1640000000003 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    // Create index concurrently (doesn't lock table)
    await queryRunner.query(`
      CREATE INDEX CONCURRENTLY idx_orders_customer_id ON orders(customer_id);
    `);
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    await queryRunner.query(`DROP INDEX IF EXISTS idx_orders_customer_id;`);
  }
}
```

---

## 🔧 Migration Management

### Running Migrations

```bash
# Generate new migration
npm run typeorm migration:generate src/migrations/AddUserRole

# Run pending migrations
npm run typeorm migration:run

# Revert last migration
npm run typeorm migration:revert

# Show migration status
npm run typeorm migration:show
```

### Custom Migration Runner

```ts
@Injectable()
export class MigrationService {
  constructor(private dataSource: DataSource) {}

  async runMigrations(): Promise<void> {
    const queryRunner = this.dataSource.createQueryRunner();

    try {
      // Get pending migrations
      const migrations = await queryRunner.query(`
        SELECT migration FROM migrations
        ORDER BY id DESC LIMIT 1
      `);

      // Run custom migration logic
      await this.runCustomMigrations(queryRunner);

      // Mark migrations as complete
      await queryRunner.query(`
        INSERT INTO migrations (migration, executed_at)
        VALUES ('custom_migration_001', CURRENT_TIMESTAMP)
      `);

    } finally {
      await queryRunner.release();
    }
  }

  private async runCustomMigrations(queryRunner: QueryRunner): Promise<void> {
    // Custom migration logic here
    await queryRunner.query(`ALTER TABLE users ADD COLUMN IF NOT EXISTS role VARCHAR(20) DEFAULT 'user';`);
  }
}
```

---

## 🛟 Disaster Recovery Planning

### Recovery Time Objective (RTO) & Recovery Point Objective (RPO)

- **RTO**: Maximum acceptable downtime
- **RPO**: Maximum acceptable data loss

### Multi-Region Backup Strategy

```bash
#!/bin/bash
# multi_region_backup.sh

# Primary backup
pg_dump -Fc mydb > /backups/primary/$(date +%Y%m%d_%H%M%S)_mydb.dump

# Sync to secondary region
aws s3 cp /backups/primary/ s3://my-backups-secondary/ --recursive

# Validate backup
pg_restore --list /backups/primary/latest_mydb.dump > /dev/null

# Cleanup old backups (keep last 30 days)
find /backups/primary -name "*.dump" -mtime +30 -delete
```

### Automated Backup System

```ts
@Injectable()
export class BackupService {
  constructor(private dataSource: DataSource) {}

  @Cron('0 2 * * *') // Daily at 2 AM
  async createDailyBackup(): Promise<void> {
    const timestamp = new Date().toISOString().slice(0, 19).replace(/:/g, '');
    const filename = `backup_${timestamp}.sql`;

    try {
      // Create backup directory if it doesn't exist
      await this.ensureBackupDirectory();

      // Run pg_dump
      const { exec } = require('child_process');
      const dumpCommand = `pg_dump -U ${process.env.DB_USER} -h ${process.env.DB_HOST} ${process.env.DB_NAME} > /backups/${filename}`;

      await new Promise((resolve, reject) => {
        exec(dumpCommand, (error: any) => {
          if (error) reject(error);
          else resolve(true);
        });
      });

      // Upload to cloud storage
      await this.uploadToCloud(filename);

      // Clean old backups
      await this.cleanupOldBackups();

      console.log(`Backup completed: ${filename}`);
    } catch (error) {
      console.error('Backup failed:', error);
      // Send alert notification
      await this.sendAlert(`Backup failed: ${error.message}`);
    }
  }

  private async uploadToCloud(filename: string): Promise<void> {
    // Upload to S3, GCS, etc.
    const { S3Client, PutObjectCommand } = require('@aws-sdk/client-s3');
    const s3 = new S3Client({ region: process.env.AWS_REGION });

    const fileStream = require('fs').createReadStream(`/backups/${filename}`);

    await s3.send(new PutObjectCommand({
      Bucket: process.env.BACKUP_BUCKET,
      Key: `database/${filename}`,
      Body: fileStream
    }));
  }

  private async cleanupOldBackups(): Promise<void> {
    const fs = require('fs').promises;
    const path = require('path');

    const backupDir = '/backups';
    const files = await fs.readdir(backupDir);

    // Keep only last 7 days
    const cutoffDate = new Date();
    cutoffDate.setDate(cutoffDate.getDate() - 7);

    for (const file of files) {
      const filePath = path.join(backupDir, file);
      const stats = await fs.stat(filePath);

      if (stats.mtime < cutoffDate) {
        await fs.unlink(filePath);
      }
    }
  }
}
```

---

## 🧪 Testing Backup & Recovery

### Backup Verification

```bash
#!/bin/bash
# verify_backup.sh

BACKUP_FILE=$1

# Check if backup file exists and is not empty
if [ ! -f "$BACKUP_FILE" ] || [ ! -s "$BACKUP_FILE" ]; then
  echo "Backup file does not exist or is empty"
  exit 1
fi

# Test backup integrity
pg_restore --list "$BACKUP_FILE" > /dev/null 2>&1
if [ $? -ne 0 ]; then
  echo "Backup file is corrupted"
  exit 1
fi

# Test restore to temporary database
TEMP_DB="test_restore_$(date +%s)"
createdb "$TEMP_DB"
pg_restore -d "$TEMP_DB" "$BACKUP_FILE"

# Run basic queries to verify data
psql -d "$TEMP_DB" -c "SELECT COUNT(*) FROM users;" > /dev/null
if [ $? -ne 0 ]; then
  echo "Data verification failed"
  exit 1
fi

# Cleanup
dropdb "$TEMP_DB"

echo "Backup verification successful"
```

### Migration Testing

```ts
describe('Database Migrations', () => {
  let testDataSource: DataSource;

  beforeEach(async () => {
    // Create test database
    testDataSource = new DataSource({
      type: 'postgres',
      host: 'localhost',
      port: 5432,
      database: 'test_migrations',
      username: 'test',
      password: 'test',
      synchronize: false,
      migrations: ['src/migrations/*.ts'],
    });

    await testDataSource.initialize();
  });

  afterEach(async () => {
    await testDataSource.destroy();
  });

  it('should run migrations successfully', async () => {
    // Run migrations
    await testDataSource.runMigrations();

    // Verify schema
    const tables = await testDataSource.query(`
      SELECT table_name FROM information_schema.tables
      WHERE table_schema = 'public'
    `);

    expect(tables.some((t: any) => t.table_name === 'users')).toBe(true);
    expect(tables.some((t: any) => t.table_name === 'migrations')).toBe(true);
  });

  it('should rollback migrations', async () => {
    // Run and then revert migrations
    await testDataSource.runMigrations();
    await testDataSource.undoLastMigration();

    // Verify rollback
    const tables = await testDataSource.query(`
      SELECT table_name FROM information_schema.tables
      WHERE table_schema = 'public'
    `);

    expect(tables.some((t: any) => t.table_name === 'users')).toBe(false);
  });
});
```

---

## 🚀 Advanced Backup Techniques

### Incremental Backups

```bash
# Using rsync for incremental file system backups
rsync -av --delete /var/lib/postgresql/data/ /backups/incremental/

# Or using pgBackRest for PostgreSQL-specific incremental backups
pgbackrest backup --type=incr
```

### Encrypted Backups

```bash
# Encrypt backup with GPG
pg_dump mydb | gpg -c --passphrase "$BACKUP_PASSPHRASE" > mydb_backup.sql.gpg

# Decrypt and restore
gpg -d --passphrase "$BACKUP_PASSPHRASE" mydb_backup.sql.gpg | psql mydb_restore
```

### Offsite Backup Replication

```bash
# Replicate backups to multiple locations
#!/bin/bash
BACKUP_FILE=$1

# Upload to primary cloud storage
aws s3 cp "$BACKUP_FILE" "s3://primary-backups/database/"

# Upload to secondary cloud storage
az storage blob upload --account-name myaccount --container-name backups --name "$BACKUP_FILE" --file "$BACKUP_FILE"

# Upload to local NAS (if available)
rsync "$BACKUP_FILE" nas-server:/backups/database/
```

---

## 📊 Monitoring & Alerting

### Backup Monitoring Dashboard

```sql
-- Create backup monitoring view
CREATE VIEW backup_status AS
SELECT
  'daily' as backup_type,
  MAX(backup_date) as last_backup,
  EXTRACT(EPOCH FROM (CURRENT_TIMESTAMP - MAX(backup_date)))/3600 as hours_since_backup,
  CASE
    WHEN EXTRACT(EPOCH FROM (CURRENT_TIMESTAMP - MAX(backup_date)))/3600 > 25 THEN 'CRITICAL'
    WHEN EXTRACT(EPOCH FROM (CURRENT_TIMESTAMP - MAX(backup_date)))/3600 > 49 THEN 'WARNING'
    ELSE 'OK'
  END as status
FROM backup_history
WHERE backup_type = 'daily'

UNION ALL

SELECT
  'weekly' as backup_type,
  MAX(backup_date) as last_backup,
  EXTRACT(EPOCH FROM (CURRENT_TIMESTAMP - MAX(backup_date)))/86400 as days_since_backup,
  CASE
    WHEN EXTRACT(EPOCH FROM (CURRENT_TIMESTAMP - MAX(backup_date)))/86400 > 8 THEN 'CRITICAL'
    WHEN EXTRACT(EPOCH FROM (CURRENT_TIMESTAMP - MAX(backup_date)))/86400 > 15 THEN 'WARNING'
    ELSE 'OK'
  END as status
FROM backup_history
WHERE backup_type = 'weekly';
```

### Automated Alerting

```ts
@Injectable()
export class BackupMonitoringService {
  constructor(private dataSource: DataSource) {}

  @Cron('0 */4 * * *') // Every 4 hours
  async checkBackupStatus(): Promise<void> {
    const status = await this.dataSource.query('SELECT * FROM backup_status');

    for (const backup of status) {
      if (backup.status === 'CRITICAL') {
        await this.sendCriticalAlert(`Critical: ${backup.backup_type} backup is overdue`);
      } else if (backup.status === 'WARNING') {
        await this.sendWarningAlert(`Warning: ${backup.backup_type} backup is delayed`);
      }
    }
  }

  private async sendCriticalAlert(message: string): Promise<void> {
    // Send SMS, Slack notification, etc.
    console.error('CRITICAL:', message);
  }

  private async sendWarningAlert(message: string): Promise<void> {
    // Send email, Slack notification, etc.
    console.warn('WARNING:', message);
  }
}
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| RTO/RPO | Recovery objectives | RTO: 4 hours, RPO: 1 hour |
| PITR | Point-in-time recovery | Restore to specific timestamp |
| Logical Backup | SQL dump | pg_dump |
| Physical Backup | File copy | pg_basebackup |
| Migration | Schema versioning | TypeORM migrations |
| WAL | Write-ahead logging | Transaction durability |

---

## 🔧 Migration Rollback Strategies

### Safe Rollback Procedures

```ts
export class SafeMigration1640000000000 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    // Create temporary backup
    await queryRunner.query(`
      CREATE TABLE users_backup AS
      SELECT * FROM users;
    `);

    // Perform migration
    await queryRunner.query(`
      ALTER TABLE users ADD COLUMN phone VARCHAR(20);
    `);
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    // Restore from backup if needed
    const hasBackup = await queryRunner.query(`
      SELECT EXISTS (
        SELECT 1 FROM information_schema.tables
        WHERE table_name = 'users_backup'
      );
    `);

    if (hasBackup[0].exists) {
      await queryRunner.query(`
        DROP TABLE users;
        ALTER TABLE users_backup RENAME TO users;
      `);
    } else {
      // Normal rollback
      await queryRunner.query(`ALTER TABLE users DROP COLUMN IF EXISTS phone;`);
    }
  }
}
```

### Zero-Downtime Migrations

```ts
export class ZeroDowntimeMigration1640000000001 implements MigrationInterface {
  public async up(queryRunner: QueryRunner): Promise<void> {
    // Add new column with default
    await queryRunner.query(`
      ALTER TABLE orders ADD COLUMN processed_at TIMESTAMP;
    `);

    // Backfill in batches (non-blocking)
    await queryRunner.query(`
      UPDATE orders
      SET processed_at = created_at
      WHERE processed_at IS NULL
      AND id > $1 AND id <= $2;
    `, [lastProcessedId, lastProcessedId + 1000]);
  }

  public async down(queryRunner: QueryRunner): Promise<void> {
    // Remove column (safe if no dependencies)
    await queryRunner.query(`ALTER TABLE orders DROP COLUMN IF EXISTS processed_at;`);
  }
}
```

---

## 🧾 Summary

| Backup Type | Speed | Size | Recovery Flexibility |
|-------------|-------|------|---------------------|
| **Logical** | Medium | Large | High (can restore to different DB) |
| **Physical** | Fast | Small | Low (same PostgreSQL version) |
| **WAL** | Fast | Minimal | Very High (point-in-time) |

| Migration Type | Risk Level | Rollback Ease | Use Case |
|----------------|------------|---------------|----------|
| **Schema Only** | Low | Easy | Adding columns, indexes |
| **Data Migration** | High | Medium | Transforming existing data |
| **Destructive** | Very High | Hard | Dropping columns, tables |

---

## 🧩 Quick Interview Question

> **Q:** How would you implement a backup strategy for a production PostgreSQL database?

**A:** Use a combination of daily logical backups (pg_dump) for portability, continuous WAL archiving for point-in-time recovery, and regular physical backups for fast restoration. Store backups in multiple geographic regions with encryption, implement automated testing of backup integrity, and define clear RTO/RPO objectives. Use tools like pgBackRest for advanced backup management and monitoring.
