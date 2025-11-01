## 💾 Advanced Backup, Restore & Migration Strategies

Building on Week 3's backup basics, today we explore enterprise-grade backup strategies, disaster recovery planning, and advanced migration techniques used by large-scale production systems. We'll cover automated backup systems, cross-region replication, zero-downtime migrations, and comprehensive disaster recovery.

---

## 🏗️ Enterprise Backup Architecture

### Multi-Tier Backup Strategy

```ts
@Injectable()
export class EnterpriseBackupManager {
  constructor(
    private localStorage: LocalBackupStorage,
    private cloudStorage: CloudBackupStorage,
    private offsiteStorage: OffsiteBackupStorage,
    private monitoring: BackupMonitoringService
  ) {}

  @Cron('0 */4 * * *') // Every 4 hours
  async performIncrementalBackup(): Promise<void> {
    const backupId = `incr_${Date.now()}`;

    try {
      console.log(`Starting incremental backup: ${backupId}`);

      // Create incremental backup
      const backupPath = await this.createIncrementalBackup();

      // Validate backup integrity
      await this.validateBackup(backupPath);

      // Store in multiple locations
      await Promise.allSettled([
        this.localStorage.store(backupPath, backupId),
        this.cloudStorage.store(backupPath, backupId),
        this.offsiteStorage.store(backupPath, backupId)
      ]);

      // Update backup catalog
      await this.updateBackupCatalog(backupId, 'incremental');

      // Cleanup old backups
      await this.cleanupOldBackups('incremental');

      // Send success notification
      await this.monitoring.recordBackupSuccess(backupId, 'incremental');

      console.log(`Incremental backup completed: ${backupId}`);
    } catch (error) {
      await this.monitoring.recordBackupFailure(backupId, 'incremental', error);
      throw error;
    }
  }

  @Cron('0 2 * * 0') // Weekly full backup
  async performFullBackup(): Promise<void> {
    const backupId = `full_${Date.now()}`;

    try {
      console.log(`Starting full backup: ${backupId}`);

      // Create full backup
      const backupPath = await this.createFullBackup();

      // Validate and store
      await this.validateBackup(backupPath);
      await this.distributeBackup(backupPath, backupId);

      // Update catalog
      await this.updateBackupCatalog(backupId, 'full');

      // Cleanup old full backups (keep last 4 weeks)
      await this.cleanupOldBackups('full');

      await this.monitoring.recordBackupSuccess(backupId, 'full');

      console.log(`Full backup completed: ${backupId}`);
    } catch (error) {
      await this.monitoring.recordBackupFailure(backupId, 'full', error);
      throw error;
    }
  }

  private async createIncrementalBackup(): Promise<string> {
    // Use pg_basebackup with WAL archiving for incremental
    const backupCommand = `
      pg_basebackup -D /tmp/backup_incr -Ft -z -P -U backup_user
      --wal-method=stream --write-recovery-conf
    `;

    await this.executeCommand(backupCommand);
    return '/tmp/backup_incr.tar.gz';
  }

  private async createFullBackup(): Promise<string> {
    // Use pg_dump for logical full backup
    const backupCommand = `
      pg_dump -Fc -Z 9 -U backup_user -h localhost mydb > /tmp/backup_full.dump
    `;

    await this.executeCommand(backupCommand);
    return '/tmp/backup_full.dump';
  }

  private async distributeBackup(backupPath: string, backupId: string): Promise<void> {
    const distributionPromises = [
      this.localStorage.store(backupPath, backupId),
      this.cloudStorage.store(backupPath, backupId),
      this.offsiteStorage.store(backupPath, backupId)
    ];

    // Use Promise.allSettled to continue even if one storage fails
    const results = await Promise.allSettled(distributionPromises);

    // Log any failures but don't fail the entire backup
    results.forEach((result, index) => {
      if (result.status === 'rejected') {
        console.error(`Backup storage ${index} failed:`, result.reason);
      }
    });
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

### Backup Encryption & Compression

```ts
@Injectable()
export class EncryptedBackupService {
  constructor(private encryption: EncryptionService) {}

  async createEncryptedBackup(databaseName: string): Promise<string> {
    const timestamp = new Date().toISOString().slice(0, 19).replace(/:/g, '');
    const backupFile = `/tmp/${databaseName}_${timestamp}.backup`;

    // Create compressed backup
    const dumpCommand = `pg_dump -Fc -Z 9 ${databaseName} > ${backupFile}`;
    await this.executeCommand(dumpCommand);

    // Encrypt the backup
    const encryptedFile = `${backupFile}.enc`;
    await this.encryption.encryptFile(backupFile, encryptedFile);

    // Remove unencrypted backup
    await this.executeCommand(`rm ${backupFile}`);

    // Generate checksum
    const checksum = await this.generateChecksum(encryptedFile);
    await this.storeChecksum(encryptedFile, checksum);

    return encryptedFile;
  }

  async restoreEncryptedBackup(encryptedFile: string, targetDb: string): Promise<void> {
    // Verify checksum
    const storedChecksum = await this.getStoredChecksum(encryptedFile);
    const currentChecksum = await this.generateChecksum(encryptedFile);

    if (storedChecksum !== currentChecksum) {
      throw new Error('Backup file integrity check failed');
    }

    // Decrypt backup
    const decryptedFile = encryptedFile.replace('.enc', '');
    await this.encryption.decryptFile(encryptedFile, decryptedFile);

    try {
      // Restore from decrypted backup
      const restoreCommand = `pg_restore -d ${targetDb} ${decryptedFile}`;
      await this.executeCommand(restoreCommand);
    } finally {
      // Clean up decrypted file
      await this.executeCommand(`rm ${decryptedFile}`);
    }
  }

  private async generateChecksum(filePath: string): Promise<string> {
    const command = `sha256sum ${filePath} | cut -d' ' -f1`;
    const result = await this.executeCommand(command);
    return result.trim();
  }

  private async storeChecksum(filePath: string, checksum: string): Promise<void> {
    const checksumFile = `${filePath}.sha256`;
    await this.executeCommand(`echo "${checksum}  ${filePath}" > ${checksumFile}`);
  }
}
```

---

## 🔄 Advanced Migration Strategies

### Zero-Downtime Migrations

```ts
@Injectable()
export class ZeroDowntimeMigrationService {
  constructor(
    private oldDb: DataSource,
    private newDb: DataSource,
    private migrationTracker: MigrationTracker
  ) {}

  async performZeroDowntimeMigration(migration: MigrationSpec): Promise<void> {
    const migrationId = `migration_${Date.now()}`;

    try {
      // Phase 1: Schema migration
      await this.migrateSchema(migration);

      // Phase 2: Dual-write setup
      await this.setupDualWrites(migration);

      // Phase 3: Data synchronization
      await this.synchronizeData(migration);

      // Phase 4: Switch read traffic
      await this.switchReadTraffic(migration);

      // Phase 5: Switch write traffic
      await this.switchWriteTraffic(migration);

      // Phase 6: Cleanup
      await this.cleanupOldResources(migration);

      await this.migrationTracker.markCompleted(migrationId);
    } catch (error) {
      await this.rollbackMigration(migration, migrationId);
      throw error;
    }
  }

  private async migrateSchema(migration: MigrationSpec): Promise<void> {
    // Create new schema in target database
    for (const table of migration.tables) {
      const createTableSQL = this.generateCreateTableSQL(table);
      await this.newDb.query(createTableSQL);
    }

    // Create indexes
    for (const index of migration.indexes) {
      await this.newDb.query(index.sql);
    }
  }

  private async setupDualWrites(migration: MigrationSpec): Promise<void> {
    // Enable dual-write mode in application
    await this.applicationConfig.enableDualWrites(migration.tables);

    // Start writing to both databases
    console.log('Dual-write mode enabled');
  }

  private async synchronizeData(migration: MigrationSpec): Promise<void> {
    // Use change data capture or periodic sync
    for (const table of migration.tables) {
      await this.synchronizeTable(table);
    }
  }

  private async synchronizeTable(tableName: string): Promise<void> {
    const batchSize = 1000;
    let offset = 0;

    while (true) {
      // Get batch from old database
      const rows = await this.oldDb.query(
        `SELECT * FROM ${tableName} ORDER BY id LIMIT $1 OFFSET $2`,
        [batchSize, offset]
      );

      if (rows.length === 0) break;

      // Insert into new database
      await this.bulkInsert(this.newDb, tableName, rows);

      offset += batchSize;
    }
  }

  private async switchReadTraffic(migration: MigrationSpec): Promise<void> {
    // Gradually switch read traffic to new database
    await this.loadBalancer.setReadTrafficDistribution({
      oldDb: 0.2,  // 20% still to old
      newDb: 0.8   // 80% to new
    });

    // Monitor for issues
    await this.monitorTrafficSwitch();

    // Complete switch
    await this.loadBalancer.setReadTrafficDistribution({
      oldDb: 0.0,
      newDb: 1.0
    });
  }

  private async switchWriteTraffic(migration: MigrationSpec): Promise<void> {
    // Switch all writes to new database
    await this.applicationConfig.disableDualWrites();
    await this.applicationConfig.setPrimaryDatabase('newDb');

    // Verify no writes going to old database
    await this.verifyWriteTrafficSwitched();
  }

  private async rollbackMigration(migration: MigrationSpec, migrationId: string): Promise<void> {
    console.log(`Rolling back migration ${migrationId}`);

    // Switch traffic back to old database
    await this.loadBalancer.setReadTrafficDistribution({ oldDb: 1.0, newDb: 0.0 });
    await this.applicationConfig.setPrimaryDatabase('oldDb');

    // Clean up new database resources
    await this.cleanupNewResources(migration);

    await this.migrationTracker.markRolledBack(migrationId);
  }
}
```

### Blue-Green Deployment for Databases

```ts
@Injectable()
export class BlueGreenDatabaseDeployment {
  constructor(
    private blueDb: DataSource,  // Current production
    private greenDb: DataSource, // New version
    private router: DatabaseRouter
  ) {}

  async performBlueGreenDeployment(newSchemaVersion: string): Promise<void> {
    try {
      // Phase 1: Prepare green environment
      await this.prepareGreenEnvironment(newSchemaVersion);

      // Phase 2: Run tests against green
      await this.runTestsAgainstGreen();

      // Phase 3: Synchronize data
      await this.synchronizeDataToGreen();

      // Phase 4: Switch traffic to green
      await this.switchTrafficToGreen();

      // Phase 5: Monitor and validate
      await this.monitorGreenEnvironment();

      // Phase 6: Keep blue as rollback option
      await this.keepBlueAsRollback();

    } catch (error) {
      // Rollback to blue
      await this.rollbackToBlue();
      throw error;
    }
  }

  private async prepareGreenEnvironment(version: string): Promise<void> {
    // Apply new schema to green database
    await this.applySchemaChanges(this.greenDb, version);

    // Setup replication from blue to green
    await this.setupReplication(this.blueDb, this.greenDb);
  }

  private async runTestsAgainstGreen(): Promise<void> {
    // Run comprehensive tests
    await this.runSchemaTests(this.greenDb);
    await this.runDataIntegrityTests(this.greenDb);
    await this.runPerformanceTests(this.greenDb);
  }

  private async switchTrafficToGreen(): Promise<void> {
    // Update router to point to green
    await this.router.switchToDatabase(this.greenDb);

    // Blue becomes standby
    console.log('Traffic switched to green environment');
  }

  private async monitorGreenEnvironment(): Promise<void> {
    // Monitor for 24 hours
    const monitoringPeriod = 24 * 60 * 60 * 1000; // 24 hours
    const startTime = Date.now();

    while (Date.now() - startTime < monitoringPeriod) {
      await this.checkSystemHealth();
      await this.delay(5 * 60 * 1000); // Check every 5 minutes
    }
  }

  private async rollbackToBlue(): Promise<void> {
    console.log('Rolling back to blue environment');
    await this.router.switchToDatabase(this.blueDb);
  }

  private async checkSystemHealth(): Promise<void> {
    const metrics = await this.getSystemMetrics();

    if (metrics.errorRate > 0.01) { // 1% error rate
      throw new Error('High error rate detected in green environment');
    }

    if (metrics.avgResponseTime > 200) { // 200ms average
      throw new Error('Slow response times in green environment');
    }
  }
}
```

---

## 🛟 Disaster Recovery Planning

### Multi-Region Backup Strategy

```ts
@Injectable()
export class MultiRegionDisasterRecovery {
  constructor(
    private primaryRegion: DatabaseRegion,
    private secondaryRegion: DatabaseRegion,
    private tertiaryRegion: DatabaseRegion,
    private monitoring: DRMonitoringService
  ) {}

  async setupMultiRegionDR(): Promise<void> {
    // Setup cross-region replication
    await this.setupCrossRegionReplication();

    // Configure automated failover
    await this.configureAutomatedFailover();

    // Setup backup replication
    await this.setupBackupReplication();

    // Configure monitoring and alerting
    await this.setupDRMonitoring();
  }

  async handleRegionalFailure(failedRegion: string): Promise<void> {
    console.log(`Handling failure in region: ${failedRegion}`);

    // Determine best failover target
    const targetRegion = await this.selectFailoverTarget(failedRegion);

    // Promote secondary region
    await this.promoteSecondaryRegion(targetRegion);

    // Update DNS and routing
    await this.updateGlobalRouting(targetRegion);

    // Notify stakeholders
    await this.notifyStakeholders(failedRegion, targetRegion);

    // Start recovery of failed region
    await this.initiateRegionRecovery(failedRegion);
  }

  private async selectFailoverTarget(failedRegion: string): Promise<string> {
    const regions = ['us-east', 'us-west', 'eu-central'];

    // Remove failed region
    const availableRegions = regions.filter(r => r !== failedRegion);

    // Select based on capacity, latency, and data freshness
    const regionScores = await Promise.all(
      availableRegions.map(async (region) => ({
        region,
        score: await this.calculateRegionScore(region)
      }))
    );

    return regionScores.sort((a, b) => b.score - a.score)[0].region;
  }

  private async calculateRegionScore(region: string): Promise<number> {
    const metrics = await this.monitoring.getRegionMetrics(region);

    let score = 100;

    // Deduct points for high latency
    score -= metrics.avgLatency / 10;

    // Deduct points for low capacity
    score -= (100 - metrics.capacityPercent);

    // Deduct points for stale data
    score -= metrics.dataLagSeconds / 60;

    return Math.max(0, score);
  }

  private async promoteSecondaryRegion(targetRegion: string): Promise<void> {
    // Execute failover procedure
    await this.executeFailover(targetRegion);

    // Verify promotion success
    await this.verifyPromotion(targetRegion);

    // Update replication topology
    await this.updateReplicationTopology(targetRegion);
  }

  private async updateGlobalRouting(primaryRegion: string): Promise<void> {
    // Update DNS records
    await this.dnsService.updatePrimaryRegion(primaryRegion);

    // Update CDN configuration
    await this.cdnService.updateOriginRegion(primaryRegion);

    // Update load balancer configuration
    await this.loadBalancerService.updatePrimaryRegion(primaryRegion);
  }
}
```

### Recovery Time Objective (RTO) & Recovery Point Objective (RPO)

```ts
export interface DRObjectives {
  rto: {
    critical: number;    // 15 minutes for critical systems
    important: number;   // 1 hour for important systems
    standard: number;    // 4 hours for standard systems
  };
  rpo: {
    critical: number;    // 1 minute data loss max
    important: number;   // 15 minutes data loss max
    standard: number;    // 1 hour data loss max
  };
}

@Injectable()
export class DROrchestrator {
  private objectives: DRObjectives = {
    rto: { critical: 15 * 60, important: 60 * 60, standard: 4 * 60 * 60 },
    rpo: { critical: 60, important: 15 * 60, standard: 60 * 60 }
  };

  async executeDRDrill(drillType: 'full' | 'partial' | 'component'): Promise<DrillResult> {
    const drillId = `dr_drill_${Date.now()}`;

    console.log(`Starting DR drill: ${drillId} (${drillType})`);

    const startTime = Date.now();

    try {
      // Execute drill based on type
      switch (drillType) {
        case 'full':
          await this.executeFullDRDrill();
          break;
        case 'partial':
          await this.executePartialDRDrill();
          break;
        case 'component':
          await this.executeComponentDRDrill();
          break;
      }

      const duration = Date.now() - startTime;

      // Validate objectives met
      const objectivesMet = await this.validateDRObjectives(duration);

      const result: DrillResult = {
        drillId,
        type: drillType,
        duration,
        objectivesMet,
        success: true
      };

      await this.recordDrillResult(result);
      return result;

    } catch (error) {
      const result: DrillResult = {
        drillId,
        type: drillType,
        duration: Date.now() - startTime,
        objectivesMet: false,
        success: false,
        error: error.message
      };

      await this.recordDrillResult(result);
      throw error;
    }
  }

  private async validateDRObjectives(actualDuration: number): Promise<boolean> {
    // Check if actual recovery time meets RTO
    const rtoMet = actualDuration <= this.objectives.rto.critical;

    // Check data loss (RPO)
    const dataLoss = await this.calculateDataLoss();
    const rpoMet = dataLoss <= this.objectives.rpo.critical;

    return rtoMet && rpoMet;
  }

  private async calculateDataLoss(): Promise<number> {
    // Calculate actual data loss in seconds
    const lastTransaction = await this.getLastTransactionTimestamp();
    const recoveryPoint = await this.getRecoveryPointTimestamp();

    return Math.abs(recoveryPoint.getTime() - lastTransaction.getTime()) / 1000;
  }
}
```

---

## 📊 Advanced Monitoring & Alerting

### Predictive Backup Failure Detection

```ts
@Injectable()
export class PredictiveBackupMonitoring {
  constructor(
    private metricsCollector: MetricsCollector,
    private alertingService: AlertingService,
    private mlPredictor: MLPredictor
  ) {}

  @Cron('0 */6 * * *') // Every 6 hours
  async predictBackupFailures(): Promise<void> {
    // Collect historical backup metrics
    const historicalData = await this.getHistoricalBackupMetrics(30); // Last 30 days

    // Predict future backup success probability
    const predictions = await this.mlPredictor.predictBackupSuccess(historicalData);

    // Alert if high failure probability
    for (const prediction of predictions) {
      if (prediction.failureProbability > 0.7) { // 70% chance of failure
        await this.alertingService.alert(
          'High Backup Failure Risk',
          `Backup ${prediction.backupType} has ${prediction.failureProbability * 100}% chance of failure`,
          'warning'
        );
      }
    }
  }

  @Cron('0 8 * * *') // Daily at 8 AM
  async analyzeBackupTrends(): Promise<void> {
    const trends = await this.analyzeBackupTrends(90); // Last 90 days

    // Detect concerning trends
    if (trends.backupSizeGrowth > 0.5) { // 50% growth
      await this.alertingService.alert(
        'Rapid Backup Size Growth',
        `Backup size growing ${trends.backupSizeGrowth * 100}% per month`,
        'info'
      );
    }

    if (trends.backupDurationIncrease > 0.3) { // 30% slower
      await this.alertingService.alert(
        'Increasing Backup Duration',
        `Backup duration increasing ${trends.backupDurationIncrease * 100}% per month`,
        'warning'
      );
    }
  }

  private async getHistoricalBackupMetrics(days: number): Promise<BackupMetrics[]> {
    const startDate = new Date();
    startDate.setDate(startDate.getDate() - days);

    return await this.metricsCollector.getBackupMetrics(startDate);
  }

  private async analyzeBackupTrends(days: number): Promise<BackupTrends> {
    const metrics = await this.getHistoricalBackupMetrics(days);

    // Calculate trends using linear regression
    const sizeTrend = this.calculateTrend(metrics.map(m => m.size));
    const durationTrend = this.calculateTrend(metrics.map(m => m.duration));

    return {
      backupSizeGrowth: sizeTrend.slope,
      backupDurationIncrease: durationTrend.slope
    };
  }

  private calculateTrend(values: number[]): { slope: number; intercept: number } {
    // Simple linear regression
    const n = values.length;
    const sumX = (n * (n - 1)) / 2;
    const sumY = values.reduce((a, b) => a + b, 0);
    const sumXY = values.reduce((sum, y, x) => sum + x * y, 0);
    const sumXX = (n * (n - 1) * (2 * n - 1)) / 6;

    const slope = (n * sumXY - sumX * sumY) / (n * sumXX - sumX * sumX);
    const intercept = (sumY - slope * sumX) / n;

    return { slope, intercept };
  }
}
```

### Automated Recovery Testing

```ts
@Injectable()
export class AutomatedRecoveryTester {
  constructor(
    private backupService: BackupService,
    private testEnvironment: TestEnvironmentService,
    private reportingService: ReportingService
  ) {}

  @Cron('0 3 * * 1') // Weekly on Monday at 3 AM
  async performRecoveryTest(): Promise<void> {
    const testId = `recovery_test_${Date.now()}`;

    console.log(`Starting automated recovery test: ${testId}`);

    try {
      // Setup test environment
      const testDb = await this.testEnvironment.createTestDatabase();

      // Select random backup
      const backupToTest = await this.selectRandomBackup();

      // Perform recovery
      const recoveryStart = Date.now();
      await this.backupService.restoreBackup(backupToTest, testDb);
      const recoveryTime = Date.now() - recoveryStart;

      // Validate recovery
      await this.validateRecovery(testDb);

      // Measure performance
      const performanceMetrics = await this.measurePostRecoveryPerformance(testDb);

      // Generate report
      const report = {
        testId,
        backupId: backupToTest.id,
        recoveryTime,
        validationPassed: true,
        performanceMetrics,
        timestamp: new Date()
      };

      await this.reportingService.generateRecoveryTestReport(report);

      // Cleanup
      await this.testEnvironment.destroyTestDatabase(testDb);

      console.log(`Recovery test completed successfully: ${testId}`);

    } catch (error) {
      await this.reportingService.reportRecoveryTestFailure(testId, error);
      throw error;
    }
  }

  private async selectRandomBackup(): Promise<BackupInfo> {
    const backups = await this.backupService.listBackups();
    const randomIndex = Math.floor(Math.random() * backups.length);
    return backups[randomIndex];
  }

  private async validateRecovery(testDb: DataSource): Promise<void> {
    // Check table existence
    const tables = await testDb.query(`
      SELECT table_name FROM information_schema.tables
      WHERE table_schema = 'public'
    `);

    if (tables.length === 0) {
      throw new Error('No tables found after recovery');
    }

    // Check data integrity
    for (const table of tables) {
      const count = await testDb.query(`SELECT COUNT(*) FROM ${table.table_name}`);
      if (count[0].count === 0) {
        console.warn(`Table ${table.table_name} is empty after recovery`);
      }
    }

    // Check foreign key constraints
    const constraintViolations = await testDb.query(`
      SELECT conname, conrelid::regclass, confrelid::regclass
      FROM pg_constraint
      WHERE contype = 'f' AND convalidated = false
    `);

    if (constraintViolations.length > 0) {
      throw new Error('Foreign key constraints not validated after recovery');
    }
  }

  private async measurePostRecoveryPerformance(testDb: DataSource): Promise<PerformanceMetrics> {
    const queryTimes: number[] = [];

    // Run sample queries
    for (let i = 0; i < 10; i++) {
      const startTime = Date.now();
      await testDb.query('SELECT COUNT(*) FROM users');
      queryTimes.push(Date.now() - startTime);
    }

    const avgQueryTime = queryTimes.reduce((a, b) => a + b, 0) / queryTimes.length;

    return {
      avgQueryTime,
      minQueryTime: Math.min(...queryTimes),
      maxQueryTime: Math.max(...queryTimes)
    };
  }
}
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| RTO/RPO | Recovery objectives | RTO: 4 hours, RPO: 15 minutes |
| Zero-Downtime Migration | Schema changes without downtime | Dual-write, blue-green |
| Point-in-Time Recovery | Restore to specific timestamp | WAL archiving |
| Multi-Region DR | Cross-region failover | Active-active replication |
| Backup Encryption | Secure backup storage | AES-256 encryption |
| Automated Testing | Regular recovery validation | Weekly restore tests |

---

## 🔧 Advanced Migration Patterns

### Expand-Contract Pattern

```sql
-- Phase 1: Expand - Add new structure alongside old
ALTER TABLE users ADD COLUMN email_new VARCHAR(255);
UPDATE users SET email_new = LOWER(TRIM(email)); -- Migrate data
ALTER TABLE users ADD CONSTRAINT check_email_new CHECK (email_new ~ '^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$');

-- Phase 2: Migrate - Update application to use new column
-- Application code changes here

-- Phase 3: Contract - Remove old structure
ALTER TABLE users DROP COLUMN email;
ALTER TABLE users R
