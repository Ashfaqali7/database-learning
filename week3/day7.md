## 🛡️ Week 3 Project: Data Reliability System

Welcome to your Week 3 **capstone project**! You'll build a comprehensive **Data Reliability System** that incorporates everything we've learned about advanced transactions, locks, triggers, caching, partitioning, and backup strategies. This project will challenge your ability to design production-ready, highly reliable database systems.

---

## 🎯 Project Requirements

Build a **Financial Transaction Processing System** with the following advanced features:

### Core Entities & Features
- **Users** with multi-factor authentication and account locking
- **Accounts** with balance management and transaction limits
- **Transactions** with ACID compliance and audit trails
- **Security** features (fraud detection, rate limiting)
- **Reporting** with real-time analytics and historical data
- **Backup & Recovery** with automated failover

### Advanced Requirements
- Complex transaction management with deadlock prevention
- Automated triggers for business rules enforcement
- Multi-level caching for performance
- Table partitioning for large datasets
- Comprehensive backup and migration strategies
- Real-time monitoring and alerting

---

## 📊 System Architecture Design

### Core Tables with Advanced Features

```
Users
├── id (PK)
├── email (UNIQUE)
├── password_hash
├── full_name
├── status (active/locked/suspended)
├── failed_login_attempts
├── locked_until
├── mfa_enabled
├── mfa_secret
├── created_at
└── updated_at

Accounts
├── id (PK)
├── user_id (FK → Users)
├── account_number (UNIQUE)
├── balance (DECIMAL)
├── currency
├── account_type (checking/savings)
├── daily_limit (DECIMAL)
├── monthly_limit (DECIMAL)
├── is_active
├── created_at
└── updated_at

Transactions
├── id (PK)
├── from_account_id (FK → Accounts)
├── to_account_id (FK → Accounts)
├── amount (DECIMAL)
├── currency
├── transaction_type (transfer/payment/withdrawal/deposit)
├── status (pending/processing/completed/failed/cancelled)
├── reference_number (UNIQUE)
├── description
├── processing_fee (DECIMAL)
├── exchange_rate (DECIMAL)
├── created_at
├── processed_at
└── completed_at

Transaction_Log (Partitioned by Month)
├── id (PK)
├── transaction_id (FK → Transactions)
├── action (created/processed/completed/failed)
├── old_status
├── new_status
├── user_id (who performed action)
├── ip_address
├── user_agent
├── created_at
└── metadata (JSONB)

Security_Events
├── id (PK)
├── user_id (FK → Users)
├── event_type (login_failed/suspicious_activity/fraud_alert)
├── severity (low/medium/high/critical)
├── ip_address
├── user_agent
├── location_data (JSONB)
├── details (JSONB)
├── created_at
└── resolved_at

Account_Balances_History (Partitioned by Day)
├── account_id (FK → Accounts)
├── balance (DECIMAL)
├── recorded_at
└── PRIMARY KEY(account_id, recorded_at)
```

---

## 🧱 Advanced Entity Implementation

### User Entity with Security Features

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
    enum: ['active', 'locked', 'suspended'],
    default: 'active'
  })
  status: string;

  @Column({ default: 0 })
  failedLoginAttempts: number;

  @Column({ type: 'timestamp', nullable: true })
  lockedUntil: Date;

  @Column({ default: false })
  mfaEnabled: boolean;

  @Column({ nullable: true })
  mfaSecret: string;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP', onUpdate: 'CURRENT_TIMESTAMP' })
  updatedAt: Date;

  // Relationships
  @OneToMany(() => Account, account => account.user)
  accounts: Account[];

  @OneToMany(() => SecurityEvent, event => event.user)
  securityEvents: SecurityEvent[];
}
```

### Account Entity with Balance Management

```ts
@Entity('accounts')
export class Account {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  userId: number;

  @Column({ unique: true })
  accountNumber: string;

  @Column('decimal', { precision: 15, scale: 2, default: 0 })
  balance: number;

  @Column({ length: 3, default: 'USD' })
  currency: string;

  @Column({
    type: 'enum',
    enum: ['checking', 'savings'],
    default: 'checking'
  })
  accountType: string;

  @Column('decimal', { precision: 12, scale: 2, nullable: true })
  dailyLimit: number;

  @Column('decimal', { precision: 12, scale: 2, nullable: true })
  monthlyLimit: number;

  @Column({ default: true })
  isActive: boolean;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP', onUpdate: 'CURRENT_TIMESTAMP' })
  updatedAt: Date;

  // Relationships
  @ManyToOne(() => User, user => user.accounts)
  @JoinColumn({ name: 'userId' })
  user: User;

  @OneToMany(() => Transaction, transaction => transaction.fromAccount)
  outgoingTransactions: Transaction[];

  @OneToMany(() => Transaction, transaction => transaction.toAccount)
  incomingTransactions: Transaction[];
}
```

### Transaction Entity with Advanced Status Management

```ts
@Entity('transactions')
export class Transaction {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  fromAccountId: number;

  @Column()
  toAccountId: number;

  @Column('decimal', { precision: 12, scale: 2 })
  amount: number;

  @Column({ length: 3, default: 'USD' })
  currency: string;

  @Column({
    type: 'enum',
    enum: ['transfer', 'payment', 'withdrawal', 'deposit'],
    default: 'transfer'
  })
  transactionType: string;

  @Column({
    type: 'enum',
    enum: ['pending', 'processing', 'completed', 'failed', 'cancelled'],
    default: 'pending'
  })
  status: string;

  @Column({ unique: true })
  referenceNumber: string;

  @Column({ type: 'text', nullable: true })
  description: string;

  @Column('decimal', { precision: 8, scale: 2, default: 0 })
  processingFee: number;

  @Column('decimal', { precision: 10, scale: 6, default: 1 })
  exchangeRate: number;

  @Column({ type: 'timestamp', default: () => 'CURRENT_TIMESTAMP' })
  createdAt: Date;

  @Column({ type: 'timestamp', nullable: true })
  processedAt: Date;

  @Column({ type: 'timestamp', nullable: true })
  completedAt: Date;

  // Relationships
  @ManyToOne(() => Account, account => account.outgoingTransactions)
  @JoinColumn({ name: 'fromAccountId' })
  fromAccount: Account;

  @ManyToOne(() => Account, account => account.incomingTransactions)
  @JoinColumn({ name: 'toAccountId' })
  toAccount: Account;

  @OneToMany(() => TransactionLog, log => log.transaction)
  logs: TransactionLog[];
}
```

---

## 🔄 Advanced Database Objects

### Partitioned Tables for Performance

```sql
-- Partition transactions by month for better performance
CREATE TABLE transactions (
  id SERIAL,
  -- ... other columns
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) PARTITION BY RANGE (created_at);

-- Create monthly partitions
CREATE TABLE transactions_2024_01 PARTITION OF transactions
FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE transactions_2024_02 PARTITION OF transactions
FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

-- Partition security events by week
CREATE TABLE security_events (
  id SERIAL,
  -- ... other columns
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) PARTITION BY RANGE (created_at);

-- Create weekly partitions
CREATE TABLE security_events_2024_w01 PARTITION OF security_events
FOR VALUES FROM ('2024-01-01') TO ('2024-01-08');
```

### Materialized View for Real-Time Analytics

```sql
CREATE MATERIALIZED VIEW account_analytics AS
SELECT
  a.id,
  a.account_number,
  a.balance,
  a.currency,
  COUNT(CASE WHEN t.status = 'completed' AND t.created_at >= CURRENT_DATE - INTERVAL '30 days' THEN 1 END) as monthly_transactions,
  SUM(CASE WHEN t.status = 'completed' AND t.created_at >= CURRENT_DATE - INTERVAL '30 days' THEN t.amount END) as monthly_volume,
  AVG(CASE WHEN t.status = 'completed' AND t.created_at >= CURRENT_DATE - INTERVAL '30 days' THEN t.amount END) as avg_transaction_size,
  MAX(t.created_at) as last_transaction_date,
  CASE
    WHEN a.balance < 100 THEN 'low_balance'
    WHEN COUNT(CASE WHEN t.status = 'failed' AND t.created_at >= CURRENT_DATE - INTERVAL '7 days' THEN 1 END) > 3 THEN 'high_failure_rate'
    ELSE 'normal'
  END as risk_status
FROM accounts a
LEFT JOIN transactions t ON (a.id = t.from_account_id OR a.id = t.to_account_id)
WHERE a.is_active = true
GROUP BY a.id, a.account_number, a.balance, a.currency;

-- Refresh every 5 minutes
CREATE OR REPLACE FUNCTION refresh_account_analytics()
RETURNS void AS $$
BEGIN
  REFRESH MATERIALIZED VIEW CONCURRENTLY account_analytics;
END;
$$ LANGUAGE plpgsql;
```

### Stored Procedures for Complex Business Logic

```sql
CREATE OR REPLACE PROCEDURE process_transaction(
  p_from_account_id INT,
  p_to_account_id INT,
  p_amount DECIMAL(12,2),
  p_description TEXT DEFAULT NULL,
  p_user_id INT DEFAULT NULL
)
LANGUAGE plpgsql
AS $$
DECLARE
  from_balance DECIMAL(12,2);
  to_balance DECIMAL(12,2);
  daily_total DECIMAL(12,2);
  monthly_total DECIMAL(12,2);
  transaction_id INT;
  reference_num VARCHAR(20);
BEGIN
  -- Generate unique reference number
  reference_num := 'TXN' || TO_CHAR(CURRENT_TIMESTAMP, 'YYYYMMDDHH24MISS') || LPAD(FLOOR(RANDOM() * 1000)::TEXT, 3, '0');

  -- Check if accounts exist and are active
  IF NOT EXISTS (SELECT 1 FROM accounts WHERE id = p_from_account_id AND is_active = true) THEN
    RAISE EXCEPTION 'Source account does not exist or is inactive';
  END IF;

  IF NOT EXISTS (SELECT 1 FROM accounts WHERE id = p_to_account_id AND is_active = true) THEN
    RAISE EXCEPTION 'Destination account does not exist or is inactive';
  END IF;

  -- Check daily and monthly limits
  SELECT
    COALESCE(SUM(amount), 0) FILTER (WHERE created_at >= CURRENT_DATE),
    COALESCE(SUM(amount), 0) FILTER (WHERE created_at >= DATE_TRUNC('month', CURRENT_DATE))
  INTO daily_total, monthly_total
  FROM transactions
  WHERE from_account_id = p_from_account_id
    AND status = 'completed'
    AND created_at >= DATE_TRUNC('month', CURRENT_DATE);

  IF daily_total + p_amount > (SELECT daily_limit FROM accounts WHERE id = p_from_account_id) THEN
    RAISE EXCEPTION 'Daily transaction limit exceeded';
  END IF;

  IF monthly_total + p_amount > (SELECT monthly_limit FROM accounts WHERE id = p_from_account_id) THEN
    RAISE EXCEPTION 'Monthly transaction limit exceeded';
  END IF;

  -- Get current balances
  SELECT balance INTO from_balance FROM accounts WHERE id = p_from_account_id FOR UPDATE;
  SELECT balance INTO to_balance FROM accounts WHERE id = p_to_account_id FOR UPDATE;

  -- Check sufficient funds
  IF from_balance < p_amount THEN
    RAISE EXCEPTION 'Insufficient funds';
  END IF;

  -- Create transaction record
  INSERT INTO transactions (
    from_account_id, to_account_id, amount, status, reference_number, description, processing_fee
  ) VALUES (
    p_from_account_id, p_to_account_id, p_amount, 'processing', reference_num, p_description, 0.99
  ) RETURNING id INTO transaction_id;

  -- Update balances
  UPDATE accounts SET balance = balance - p_amount WHERE id = p_from_account_id;
  UPDATE accounts SET balance = balance + p_amount WHERE id = p_to_account_id;

  -- Update transaction status
  UPDATE transactions SET
    status = 'completed',
    processed_at = CURRENT_TIMESTAMP,
    completed_at = CURRENT_TIMESTAMP
  WHERE id = transaction_id;

  -- Log the transaction
  INSERT INTO transaction_log (
    transaction_id, action, old_status, new_status, user_id, metadata
  ) VALUES (
    transaction_id, 'completed', 'processing', 'completed', p_user_id,
    jsonb_build_object('from_balance_before', from_balance, 'to_balance_before', to_balance)
  );

  COMMIT;
END;
$$;
```

---

## 🔔 Advanced Triggers for Business Rules

### Account Balance Validation Trigger

```sql
CREATE OR REPLACE FUNCTION validate_account_balance()
RETURNS TRIGGER AS $$
BEGIN
  -- Prevent negative balances
  IF NEW.balance < 0 THEN
    RAISE EXCEPTION 'Account balance cannot be negative';
  END IF;

  -- Check account limits
  IF NEW.balance > 1000000 THEN
    -- Log suspicious activity
    INSERT INTO security_events (
      user_id, event_type, severity, details
    ) VALUES (
      (SELECT user_id FROM accounts WHERE id = NEW.id),
      'large_balance_change',
      'medium',
      jsonb_build_object('account_id', NEW.id, 'new_balance', NEW.balance)
    );
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER account_balance_validation
  BEFORE UPDATE OF balance ON accounts
  FOR EACH ROW
  EXECUTE FUNCTION validate_account_balance();
```

### Fraud Detection Trigger

```sql
CREATE OR REPLACE FUNCTION detect_fraudulent_activity()
RETURNS TRIGGER AS $$
DECLARE
  recent_transactions INT;
  avg_amount DECIMAL(12,2);
  current_amount DECIMAL(12,2);
BEGIN
  -- Count transactions in last hour
  SELECT COUNT(*), AVG(amount)
  INTO recent_transactions, avg_amount
  FROM transactions
  WHERE from_account_id = NEW.from_account_id
    AND created_at >= CURRENT_TIMESTAMP - INTERVAL '1 hour'
    AND status = 'completed';

  current_amount := NEW.amount;

  -- Flag suspicious patterns
  IF recent_transactions > 10 THEN
    INSERT INTO security_events (
      user_id, event_type, severity, details
    ) VALUES (
      (SELECT user_id FROM accounts WHERE id = NEW.from_account_id),
      'high_frequency_transactions',
      'high',
      jsonb_build_object('transaction_count', recent_transactions, 'timeframe', '1_hour')
    );
  END IF;

  IF current_amount > avg_amount * 5 AND avg_amount > 0 THEN
    INSERT INTO security_events (
      user_id, event_type, severity, details
    ) VALUES (
      (SELECT user_id FROM accounts WHERE id = NEW.from_account_id),
      'unusual_amount',
      'medium',
      jsonb_build_object('amount', current_amount, 'avg_amount', avg_amount)
    );
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER fraud_detection
  AFTER INSERT ON transactions
  FOR EACH ROW
  EXECUTE FUNCTION detect_fraudulent_activity();
```

### Automatic Account Locking Trigger

```sql
CREATE OR REPLACE FUNCTION handle_failed_login()
RETURNS TRIGGER AS $$
BEGIN
  -- Increment failed attempts
  UPDATE users SET
    failed_login_attempts = failed_login_attempts + 1,
    updated_at = CURRENT_TIMESTAMP
  WHERE id = NEW.user_id;

  -- Lock account after 5 failed attempts
  IF (SELECT failed_login_attempts FROM users WHERE id = NEW.user_id) >= 5 THEN
    UPDATE users SET
      status = 'locked',
      locked_until = CURRENT_TIMESTAMP + INTERVAL '30 minutes'
    WHERE id = NEW.user_id;
  END IF;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER account_locking
  AFTER INSERT ON security_events
  FOR EACH ROW
  WHEN (NEW.event_type = 'login_failed')
  EXECUTE FUNCTION handle_failed_login();
```

---

## 🧱 Service Layer with Advanced Features

### Transaction Service with Deadlock Prevention

```ts
@Injectable()
export class TransactionService {
  constructor(
    private dataSource: DataSource,
    private cacheService: CacheService,
    private securityService: SecurityService
  ) {}

  async transferFunds(
    fromAccountId: number,
    toAccountId: number,
    amount: number,
    userId: number,
    description?: string
  ): Promise<Transaction> {
    // Sort account IDs to prevent deadlocks
    const [firstId, secondId] = fromAccountId < toAccountId
      ? [fromAccountId, toAccountId]
      : [toAccountId, fromAccountId];

    return await this.dataSource.transaction('REPEATABLE READ', async (manager) => {
      // Lock accounts in consistent order
      const firstAccount = await manager.findOne(Account, {
        where: { id: firstId },
        lock: { mode: 'pessimistic_write' }
      });

      const secondAccount = await manager.findOne(Account, {
        where: { id: secondId },
        lock: { mode: 'pessimistic_write' }
      });

      // Identify which is source and destination
      const fromAccount = firstAccount.id === fromAccountId ? firstAccount : secondAccount;
      const toAccount = firstAccount.id === toAccountId ? firstAccount : secondAccount;

      // Validate transaction
      await this.validateTransaction(fromAccount, toAccount, amount, userId);

      // Generate reference number
      const referenceNumber = await this.generateReferenceNumber();

      // Create transaction record
      const transaction = await manager.save(Transaction, {
        fromAccountId,
        toAccountId,
        amount,
        status: 'processing',
        referenceNumber,
        description,
        processingFee: 0.99
      });

      // Update balances
      await manager.update(Account, fromAccountId, {
        balance: () => `balance - ${amount}`
      });

      await manager.update(Account, toAccountId, {
        balance: () => `balance + ${amount}`
      });

      // Update transaction status
      await manager.update(Transaction, transaction.id, {
        status: 'completed',
        processedAt: new Date(),
        completedAt: new Date()
      });

      // Invalidate caches
      await this.cacheService.delete(`account:${fromAccountId}`);
      await this.cacheService.delete(`account:${toAccountId}`);

      // Log security event
      await this.securityService.logTransaction(userId, transaction.id, 'transfer');

      return transaction;
    });
  }

  private async validateTransaction(
    fromAccount: Account,
    toAccount: Account,
    amount: number,
    userId: number
  ): Promise<void> {
    // Check account ownership
    if (fromAccount.userId !== userId) {
      throw new ForbiddenException('Access denied to source account');
    }

    // Check sufficient funds
    if (fromAccount.balance < amount) {
      throw new BadRequestException('Insufficient funds');
    }

    // Check daily/monthly limits
    const todayTransactions = await this.getTodayTransactionTotal(fromAccount.id);
    const monthTransactions = await this.getMonthTransactionTotal(fromAccount.id);

    if (fromAccount.dailyLimit && todayTransactions + amount > fromAccount.dailyLimit) {
      throw new BadRequestException('Daily transaction limit exceeded');
    }

    if (fromAccount.monthlyLimit && monthTransactions + amount > fromAccount.monthlyLimit) {
      throw new BadRequestException('Monthly transaction limit exceeded');
    }
  }

  private async generateReferenceNumber(): Promise<string> {
    const timestamp = Date.now().toString();
    const random = Math.floor(Math.random() * 1000).toString().padStart(3, '0');
    return `TXN${timestamp}${random}`;
  }
}
```

### Caching Service for Performance

```ts
@Injectable()
export class AccountCacheService {
  constructor(private redisService: RedisService) {}

  async getAccount(accountId: number): Promise<Account | null> {
    const cacheKey = `account:${accountId}`;

    // Try cache first
    const cached = await this.redisService.get<Account>(cacheKey);
    if (cached) return cached;

    // Cache miss - fetch from database
    const account = await this.accountRepo.findOne({
      where: { id: accountId },
      relations: ['user']
    });

    if (account) {
      // Cache for 10 minutes
      await this.redisService.set(cacheKey, account, 600);

      // Cache account number lookup
      await this.redisService.set(`account_num:${account.accountNumber}`, accountId, 3600);
    }

    return account;
  }

  async invalidateAccount(accountId: number): Promise<void> {
    const account = await this.accountRepo.findOneBy({ id: accountId });
    if (account) {
      await this.redisService.delete(`account:${accountId}`);
      await this.redisService.delete(`account_num:${account.accountNumber}`);
    }
  }

  async getAccountIdByNumber(accountNumber: string): Promise<number | null> {
    const cacheKey = `account_num:${accountNumber}`;
    const cached = await this.redisService.get<number>(cacheKey);

    if (cached) return cached;

    // Cache miss
    const account = await this.accountRepo.findOneBy({ accountNumber });
    if (account) {
      await this.redisService.set(cacheKey, account.id, 3600);
      return account.id;
    }

    return null;
  }
}
```

---

## 🧪 Testing the Reliability System

### Setup Test Environment

```sql
-- Create partitioned tables
CREATE TABLE transactions_y2024m01 PARTITION OF transactions
FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');

CREATE TABLE security_events_y2024w01 PARTITION OF security_events
FOR VALUES FROM ('2024-01-01') TO ('2024-01-08');

-- Create indexes
CREATE INDEX idx_transactions_accounts_status ON transactions(from_account_id, to_account_id, status);
CREATE INDEX idx_transactions_created_at ON transactions(created_at DESC);
CREATE INDEX idx_security_events_user_type ON security_events(user_id, event_type);
CREATE INDEX idx_accounts_user_active ON accounts(user_id, is_active);

-- Insert test data
INSERT INTO users (email, password_hash, full_name) VALUES
('alice@example.com', 'hash1', 'Alice Johnson'),
('bob@example.com', 'hash2', 'Bob Smith');

INSERT INTO accounts (user_id, account_number, balance, daily_limit) VALUES
(1, 'ACC001', 5000.00, 1000.00),
(2, 'ACC002', 3000.00, 2000.00);
```

### Test Transaction Processing

```sql
-- Test successful transaction
CALL process_transaction(1, 2, 500.00, 'Test transfer');

-- Check results
SELECT * FROM transactions ORDER BY created_at DESC LIMIT 1;
SELECT * FROM accounts WHERE id IN (1, 2);
SELECT * FROM transaction_log ORDER BY created_at DESC LIMIT 1;

-- Test failed transaction (insufficient funds)
CALL process_transaction(2, 1, 5000.00, 'Should fail');
```

### Test Security Features

```sql
-- Simulate failed logins
INSERT INTO security_events (user_id, event_type, severity, ip_address) VALUES
(1, 'login_failed', 'low', '192.168.1.100'),
(1, 'login_failed', 'low', '192.168.1.100'),
(1, 'login_failed', 'low', '192.168.1.100'),
(1, 'login_failed', 'low', '192.168.1.100'),
(1, 'login_failed', 'low', '192.168.1.100');

-- Check if account is locked
SELECT status, locked_until FROM users WHERE id = 1;
```

### Test Analytics

```sql
-- Refresh materialized view
REFRESH MATERIALIZED VIEW account_analytics;

-- Query analytics
SELECT * FROM account_analytics WHERE risk_status != 'normal';

-- Test partitioning
EXPLAIN SELECT * FROM transactions WHERE created_at >= '2024-01-01' AND created_at < '2024-02-01';
```

---

## 🚀 Performance Optimization

### Advanced Indexing Strategy

```sql
-- Composite indexes for common queries
CREATE INDEX idx_transactions_accounts_date ON transactions(from_account_id, to_account_id, created_at DESC);
CREATE INDEX idx_transactions_status_date ON transactions(status, created_at DESC);

-- Partial indexes for active data
CREATE INDEX idx_active_accounts ON accounts(user_id, balance) WHERE is_active = true;
CREATE INDEX idx_pending_transactions ON transactions(from_account_id, amount) WHERE status = 'pending';

-- Expression indexes
CREATE INDEX idx_accounts_balance_range ON accounts( (balance / 1000) );
CREATE INDEX idx_transactions_amount_log ON transactions( log(amount) );

-- GIN indexes for JSON data
CREATE INDEX idx_security_events_details ON security_events USING GIN(details);
CREATE INDEX idx_transaction_log_metadata ON transaction_log USING GIN(metadata);
```

### Query Optimization

```sql
-- Optimized transaction history query
SELECT
  t.id,
  t.amount,
  t.status,
  t.created_at,
  fa.account_number as from_account,
  ta.account_number as to_account,
  u.full_name as processed_by
FROM transactions t
JOIN accounts fa ON t.from_account_id = fa.id
JOIN accounts ta ON t.to_account_id = ta.id
LEFT JOIN transaction_log tl ON t.id = tl.transaction_id AND tl.action = 'completed'
LEFT JOIN users u ON tl.user_id = u.id
WHERE t.from_account_id = $1
  AND t.created_at >= $2
ORDER BY t.created_at DESC
LIMIT 50;

-- Uses indexes: idx_transactions_accounts_date, idx_accounts_user_active
```

---

## 🧠 Key Learning Points

### Advanced Transaction Management
- ✅ **Serializable isolation** for critical financial operations
- ✅ **Deadlock prevention** through consistent lock ordering
- ✅ **Savepoints** for partial transaction rollbacks
- ✅ **Nested transactions** for complex business logic

### Comprehensive Security
- ✅ **Multi-factor authentication** support
- ✅ **Account locking** after failed attempts
- ✅ **Fraud detection** through transaction pattern analysis
- ✅ **Comprehensive audit trails** with partitioned logging

### High Performance Architecture
- ✅ **Table partitioning** by time ranges for large datasets
- ✅ **Materialized views** for real-time analytics
- ✅ **Multi-level caching** (Redis + in-memory)
- ✅ **Advanced indexing** strategies for query optimization

### Reliability Features
- ✅ **Automated triggers** for business rule enforcement
- ✅ **Stored procedures** for complex transaction processing
- ✅ **Backup and recovery** strategies
- ✅ **Monitoring and alerting** for system health

---

## 🔧 Advanced Features Implemented

### Real-Time Balance Updates

```sql
-- Trigger for balance history
CREATE OR REPLACE FUNCTION record_balance_change()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO account_balances_history (account_id, balance, recorded_at)
  VALUES (NEW.id, NEW.balance, CURRENT_TIMESTAMP);
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER balance_history_trigger
  AFTER UPDATE OF balance ON accounts
  FOR EACH ROW
  EXECUTE FUNCTION record_balance_change();
```

### Automated Backup System

```sql
-- Automated backup procedure
CREATE OR REPLACE PROCEDURE perform_system_backup()
LANGUAGE plpgsql
AS $$
DECLARE
  backup_timestamp TEXT;
BEGIN
  backup_timestamp := TO_CHAR(CURRENT_TIMESTAMP, 'YYYYMMDD_HH24MISS');

  -- Create backup using pg_dump
  EXECUTE format('COPY (
    SELECT * FROM pg_dump_command WHERE dbname = %L
  ) TO %L', 'financial_db', '/backups/financial_' || backup_timestamp || '.sql');

  -- Log backup completion
  INSERT INTO system_logs (event_type, message, created_at)
  VALUES ('backup', 'System backup completed: ' || backup_timestamp, CURRENT_TIMESTAMP);

  -- Cleanup old backups (keep last 30 days)
  EXECUTE format('DELETE FROM backup_history WHERE created_at < CURRENT
