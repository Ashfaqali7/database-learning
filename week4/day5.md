## 🔐 Database Security, Roles & Permissions

Database security is critical for protecting sensitive data and preventing unauthorized access. Today we explore PostgreSQL's comprehensive security model, including roles, permissions, encryption, auditing, and best practices for securing production databases.

---

## 🧮 PostgreSQL Security Model

### Authentication Methods

#### 1. Password Authentication

```sql
-- Create user with password
CREATE USER app_user WITH PASSWORD 'secure_password_123';

-- Change password
ALTER USER app_user PASSWORD 'new_secure_password_456';

-- Force password change on next login
ALTER USER app_user PASSWORD NULL;
```

#### 2. Certificate-Based Authentication

```sql
-- Enable SSL in postgresql.conf
ssl = on
ssl_cert_file = 'server.crt'
ssl_key_file = 'server.key'

-- Configure pg_hba.conf for certificate auth
# TYPE  DATABASE  USER  ADDRESS  METHOD
hostssl mydb      all   192.168.1.0/24  cert clientcert=1
```

#### 3. LDAP Authentication

```sql
-- Configure LDAP in pg_hba.conf
# TYPE  DATABASE  USER  ADDRESS  METHOD
host   mydb      all   192.168.1.0/24  ldap ldapserver=ldap.example.com ldapprefix="cn=" ldapsuffix=",dc=example,dc=com"

-- LDAP settings in postgresql.conf
ldapserver = ldap.example.com
ldapport = 389
ldapprefix = "cn="
ldapsuffix = ",dc=example,dc=com"
```

---

## 👥 Role-Based Access Control (RBAC)

### Creating Roles and Users

```sql
-- Create roles
CREATE ROLE readonly;
CREATE ROLE readwrite;
CREATE ROLE admin;

-- Create users and assign roles
CREATE USER analyst WITH PASSWORD 'password' IN ROLE readonly;
CREATE USER developer WITH PASSWORD 'password' IN ROLE readwrite;
CREATE USER dba WITH PASSWORD 'password' IN ROLE admin;

-- Create group roles
CREATE ROLE sales_team;
CREATE ROLE marketing_team;

-- Add users to groups
GRANT sales_team TO sales_user1, sales_user2;
GRANT marketing_team TO marketing_user1;
```

### Permission Hierarchy

```sql
-- Grant permissions to roles
GRANT CONNECT ON DATABASE mydb TO readonly;
GRANT USAGE ON SCHEMA public TO readonly;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly;

GRANT INSERT, UPDATE, DELETE ON TABLE orders TO readwrite;
GRANT USAGE ON ALL SEQUENCES IN SCHEMA public TO readwrite;

GRANT ALL PRIVILEGES ON DATABASE mydb TO admin;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO admin;

-- Grant role to another role (inheritance)
GRANT readonly TO readwrite;
GRANT readwrite TO admin;
```

### Row-Level Security (RLS)

```sql
-- Enable RLS on table
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- Create security policies
CREATE POLICY user_orders ON orders
  FOR ALL
  USING (user_id = current_user_id());

CREATE POLICY sales_team_orders ON orders
  FOR SELECT
  USING (department = 'sales');

-- For multi-tenant applications
CREATE POLICY tenant_data ON user_data
  FOR ALL
  USING (tenant_id = current_tenant_id());
```

### Column-Level Security

```sql
-- Grant column-level permissions
GRANT SELECT (id, name, email) ON TABLE users TO analyst;
GRANT SELECT (id, name, salary) ON TABLE employees TO hr_user;
GRANT UPDATE (status) ON TABLE orders TO customer_service;

-- Hide sensitive columns
CREATE VIEW public_user_data AS
SELECT id, name, email, created_at
FROM users;
```

---

## 🔒 Data Encryption

### Transparent Data Encryption (TDE)

```sql
-- Enable encryption in postgresql.conf
ssl = on
ssl_cert_file = '/etc/ssl/certs/postgresql.crt'
ssl_key_file = '/etc/ssl/private/postgresql.key'

-- Encrypt specific columns
CREATE EXTENSION pgcrypto;

-- Store encrypted data
CREATE TABLE sensitive_data (
  id SERIAL PRIMARY KEY,
  user_id INT,
  credit_card pgp_sym_encrypt('4111111111111111', 'encryption_key'),
  ssn pgp_sym_encrypt('123-45-6789', 'encryption_key')
);

-- Decrypt data for authorized users
SELECT id,
       pgp_sym_decrypt(credit_card, 'encryption_key') as credit_card,
       pgp_sym_decrypt(ssn, 'encryption_key') as ssn
FROM sensitive_data
WHERE user_id = 123;
```

### Encrypting Connections

```sql
-- Force SSL connections
-- pg_hba.conf
# TYPE  DATABASE  USER  ADDRESS  METHOD
hostssl mydb      all   0.0.0.0/0  md5

-- Application connection string
const connectionString = 'postgresql://user:password@host:5432/db?sslmode=require&sslcert=/path/to/client.crt&sslkey=/path/to/client.key';
```

---

## 📊 Audit Logging

### Database-Level Auditing

```sql
-- Enable audit logging
CREATE EXTENSION pgaudit;

-- Configure audit in postgresql.conf
shared_preload_libraries = 'pgaudit'
pgaudit.log = 'ddl,role,read,write'
pgaudit.log_catalog = off
pgaudit.log_level = log
pgaudit.log_parameter = on

-- Audit specific tables
ALTER TABLE sensitive_table SET (audit.enabled = true);

-- View audit logs
SELECT * FROM pg_audit_log
WHERE timestamp > CURRENT_TIMESTAMP - INTERVAL '1 hour'
ORDER BY timestamp DESC;
```

### Application-Level Auditing

```ts
@Injectable()
export class AuditService {
  constructor(private dataSource: DataSource) {}

  async logAccess(
    userId: number,
    action: string,
    resource: string,
    resourceId: number,
    details?: any
  ): Promise<void> {
    await this.dataSource.query(`
      INSERT INTO audit_log (
        user_id, action, resource, resource_id, details,
        ip_address, user_agent, created_at
      ) VALUES ($1, $2, $3, $4, $5, $6, $7, CURRENT_TIMESTAMP)
    `, [
      userId,
      action,
      resource,
      resourceId,
      JSON.stringify(details),
      this.getClientIP(),
      this.getUserAgent()
    ]);
  }

  async logDataChange(
    tableName: string,
    operation: 'INSERT' | 'UPDATE' | 'DELETE',
    oldData?: any,
    newData?: any
  ): Promise<void> {
    await this.dataSource.query(`
      INSERT INTO data_change_log (
        table_name, operation, old_data, new_data,
        changed_by, changed_at
      ) VALUES ($1, $2, $3, $4, $5, CURRENT_TIMESTAMP)
    `, [
      tableName,
      operation,
      JSON.stringify(oldData),
      JSON.stringify(newData),
      this.getCurrentUser()
    ]);
  }
}
```

### Trigger-Based Auditing

```sql
-- Create audit table
CREATE TABLE audit_log (
  id SERIAL PRIMARY KEY,
  table_name VARCHAR(50),
  record_id INT,
  action VARCHAR(10),
  old_values JSONB,
  new_values JSONB,
  user_id INT,
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Generic audit trigger function
CREATE OR REPLACE FUNCTION audit_trigger()
RETURNS TRIGGER AS $$
DECLARE
  audit_row audit_log;
BEGIN
  audit_row = ROW(
    NEXTVAL('audit_log_id_seq'),
    TG_TABLE_NAME,
    CASE
      WHEN TG_OP = 'DELETE' THEN OLD.id
      ELSE NEW.id
    END,
    TG_OP,
    CASE WHEN TG_OP != 'INSERT' THEN row_to_json(OLD) ELSE NULL END,
    CASE WHEN TG_OP != 'DELETE' THEN row_to_json(NEW) ELSE NULL END,
    current_user_id(),
    inet_client_addr(),
    current_user_agent(),
    CURRENT_TIMESTAMP
  );

  INSERT INTO audit_log VALUES (audit_row.*);
  RETURN COALESCE(NEW, OLD);
END;
$$ LANGUAGE plpgsql;

-- Apply to sensitive tables
CREATE TRIGGER users_audit
  AFTER INSERT OR UPDATE OR DELETE ON users
  FOR EACH ROW EXECUTE FUNCTION audit_trigger();
```

---

## 🛡️ Security Best Practices

### Password Policies

```sql
-- Install password quality extension
CREATE EXTENSION passwordquality;

-- Configure password policy
ALTER SYSTEM SET passwordquality.max_length = 128;
ALTER SYSTEM SET passwordquality.min_length = 12;
ALTER SYSTEM SET passwordquality.digit = 1;
ALTER SYSTEM SET passwordquality.lowercase = 1;
ALTER SYSTEM SET passwordquality.uppercase = 1;
ALTER SYSTEM SET passwordquality.symbol = 1;

-- Enforce password history
CREATE EXTENSION password_history;
ALTER SYSTEM SET password_history.num_old_passwords = 5;
```

### Connection Security

```sql
-- Configure pg_hba.conf for secure connections
# Allow local connections
local   all             postgres                                peer
local   all             all                                     md5

# Allow SSL connections from specific networks
hostssl mydb            app_user        192.168.1.0/24          md5
hostssl mydb            readonly        10.0.0.0/8              md5

# Reject all other connections
host    all             all             0.0.0.0/0               reject
```

### Network Security

```sql
-- Configure postgresql.conf for network security
listen_addresses = 'localhost,192.168.1.100'  # Only listen on specific interfaces
port = 5432

# Connection limits
max_connections = 100
superuser_reserved_connections = 3

# Timeouts
authentication_timeout = 60
tcp_keepalives_idle = 300
tcp_keepalives_interval = 60
tcp_keepalives_count = 10
```

---

## 🔍 Security Monitoring

### Failed Login Monitoring

```ts
@Injectable()
export class SecurityMonitor {
  constructor(private dataSource: DataSource) {}

  @Cron('*/10 * * * *') // Every 10 minutes
  async checkFailedLogins(): Promise<void> {
    const failedLogins = await this.dataSource.query(`
      SELECT user_id, COUNT(*) as failed_attempts,
             MAX(created_at) as last_attempt
      FROM security_events
      WHERE event_type = 'login_failed'
        AND created_at > CURRENT_TIMESTAMP - INTERVAL '1 hour'
      GROUP BY user_id
      HAVING COUNT(*) >= 3
    `);

    for (const login of failedLogins) {
      await this.handleSuspiciousActivity(login);
    }
  }

  private async handleSuspiciousActivity(loginData: any): Promise<void> {
    // Lock account temporarily
    await this.dataSource.query(`
      UPDATE users
      SET status = 'locked',
          locked_until = CURRENT_TIMESTAMP + INTERVAL '30 minutes'
      WHERE id = $1
    `, [loginData.user_id]);

    // Log security event
    await this.dataSource.query(`
      INSERT INTO security_events (
        user_id, event_type, severity, details, created_at
      ) VALUES ($1, $2, $3, $4, CURRENT_TIMESTAMP)
    `, [
      loginData.user_id,
      'account_locked',
      'medium',
      { reason: 'multiple_failed_logins', attempts: loginData.failed_attempts }
    ]);

    // Send alert
    await this.alertingService.alert(
      'Account Locked',
      `User ${loginData.user_id} locked due to ${loginData.failed_attempts} failed login attempts`
    );
  }
}
```

### SQL Injection Prevention

```ts
@Injectable()
export class SecureQueryBuilder {
  constructor(private dataSource: DataSource) {}

  // Safe parameterized query
  async getUserById(userId: number): Promise<User> {
    const result = await this.dataSource.query(`
      SELECT id, name, email, active
      FROM users
      WHERE id = $1 AND active = true
    `, [userId]);

    return result[0];
  }

  // Safe dynamic query building
  async searchUsers(criteria: UserSearchCriteria): Promise<User[]> {
    const conditions: string[] = [];
    const params: any[] = [];
    let paramIndex = 1;

    if (criteria.name) {
      conditions.push(`name ILIKE $${paramIndex}`);
      params.push(`%${criteria.name}%`);
      paramIndex++;
    }

    if (criteria.email) {
      conditions.push(`email = $${paramIndex}`);
      params.push(criteria.email);
      paramIndex++;
    }

    if (criteria.active !== undefined) {
      conditions.push(`active = $${paramIndex}`);
      params.push(criteria.active);
      paramIndex++;
    }

    const whereClause = conditions.length > 0 ? `WHERE ${conditions.join(' AND ')}` : '';

    const query = `
      SELECT id, name, email, active, created_at
      FROM users
      ${whereClause}
      ORDER BY created_at DESC
      LIMIT $${paramIndex} OFFSET $${paramIndex + 1}
    `;

    params.push(criteria.limit || 50, criteria.offset || 0);

    return await this.dataSource.query(query, params);
  }

  // Validate input data
  validateUserData(userData: Partial<User>): void {
    if (userData.email && !this.isValidEmail(userData.email)) {
      throw new BadRequestException('Invalid email format');
    }

    if (userData.name && userData.name.length > 100) {
      throw new BadRequestException('Name too long');
    }

    // Additional validation...
  }

  private isValidEmail(email: string): boolean {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
  }
}
```

---

## 🧪 Security Testing

### Penetration Testing

```ts
describe('Database Security Tests', () => {
  let testDataSource: DataSource;

  beforeAll(async () => {
    testDataSource = new DataSource({
      type: 'postgres',
      database: 'security_test',
      // Test configuration
    });
    await testDataSource.initialize();
  });

  it('should prevent SQL injection', async () => {
    const maliciousInput = "'; DROP TABLE users; --";

    // This should not execute the DROP statement
    const result = await testDataSource.query(`
      SELECT * FROM users WHERE name = $1
    `, [maliciousInput]);

    // Verify users table still exists
    const tableExists = await testDataSource.query(`
      SELECT EXISTS (
        SELECT 1 FROM information_schema.tables
        WHERE table_name = 'users'
      )
    `);

    expect(tableExists[0].exists).toBe(true);
  });

  it('should enforce row-level security', async () => {
    // Test with different user contexts
    const user1Data = await testDataSource.query(`
      SELECT * FROM user_sensitive_data
    `); // Should only return user1's data

    const user2Data = await testDataSource.query(`
      SELECT * FROM user_sensitive_data
    `); // Should only return user2's data

    expect(user1Data).not.toEqual(user2Data);
  });

  it('should encrypt sensitive data', async () => {
    const result = await testDataSource.query(`
      SELECT credit_card FROM sensitive_data LIMIT 1
    `);

    // Data should be encrypted (not plain text)
    expect(result[0].credit_card).not.toBe('4111111111111111');
    expect(result[0].credit_card).toMatch(/^\\x/); // PostgreSQL encrypted format
  });

  it('should audit sensitive operations', async () => {
    // Perform sensitive operation
    await testDataSource.query(`
      UPDATE users SET salary = 100000 WHERE id = 1
    `);

    // Check audit log
    const auditLog = await testDataSource.query(`
      SELECT * FROM audit_log
      WHERE table_name = 'users' AND action = 'UPDATE'
      ORDER BY created_at DESC LIMIT 1
    `);

    expect(auditLog.length).toBe(1);
    expect(auditLog[0].old_values).toBeDefined();
    expect(auditLog[0].new_values).toBeDefined();
  });
});
```

### Vulnerability Scanning

```bash
#!/bin/bash
# security_scan.sh

echo "Running database security scan..."

# Check for weak passwords
psql -c "SELECT usename, passwd FROM pg_shadow WHERE passwd IS NULL OR length(passwd) < 10;"

# Check for public permissions
psql -c "SELECT * FROM information_schema.role_table_grants WHERE grantee = 'PUBLIC';"

# Check for unsecured functions
psql -c "SELECT * FROM information_schema.routines WHERE security_type = 'INVOKER';"

# Check SSL configuration
psql -c "SHOW ssl;"

# Check for sensitive data in logs
grep -r "password\|credit_card\|ssn" /var/log/postgresql/

echo "Security scan completed"
```

---

## 🚀 Advanced Security Features

### Database Firewall

```sql
-- Install and configure database firewall
CREATE EXTENSION pg_dbms_lock;

-- Create security policies
CREATE OR REPLACE FUNCTION security_policy()
RETURNS event_trigger AS $$
BEGIN
  -- Block dangerous operations
  IF tg_tag IN ('DROP TABLE', 'DROP DATABASE', 'ALTER SYSTEM') THEN
    IF current_user NOT IN ('postgres', 'admin') THEN
      RAISE EXCEPTION 'Operation not allowed for user %', current_user;
    END IF;
  END IF;
END;
$$ LANGUAGE plpgsql;

CREATE EVENT TRIGGER security_trigger
  ON ddl_command_end
  EXECUTE FUNCTION security_policy();
```

### Data Masking

```sql
-- Create masked views for different user roles
CREATE VIEW masked_users AS
SELECT
  id,
  CASE
    WHEN current_user IN ('admin', 'analyst') THEN name
    ELSE CONCAT(LEFT(name, 1), '***')
  END as name,
  CASE
    WHEN current_user = 'admin' THEN email
    ELSE CONCAT(LEFT(email, 3), '***@***.com')
  END as email,
  active,
  created_at
FROM users;

-- Grant appropriate permissions
GRANT SELECT ON masked_users TO analyst, readonly_user;
```

### Multi-Factor Authentication Integration

```ts
@Injectable()
export class MFAService {
  constructor(private dataSource: DataSource) {}

  async setupMFA(userId: number): Promise<{ secret: string; qrCode: string }> {
    const secret = this.generateSecret();

    // Store MFA secret (encrypted)
    await this.dataSource.query(`
      UPDATE users
      SET mfa_secret = pgp_sym_encrypt($1, $2),
          mfa_enabled = false
      WHERE id = $3
    `, [secret, process.env.MFA_ENCRYPTION_KEY, userId]);

    const qrCode = await this.generateQRCode(userId, secret);

    return { secret, qrCode };
  }

  async verifyMFA(userId: number, token: string): Promise<boolean> {
    const result = await this.dataSource.query(`
      SELECT pgp_sym_decrypt(mfa_secret, $1) as secret
      FROM users WHERE id = $2
    `, [process.env.MFA_ENCRYPTION_KEY, userId]);

    if (!result[0]?.secret) return false;

    return this.verifyTOTP(result[0].secret, token);
  }

  async enableMFA(userId: number, token: string): Promise<boolean> {
    const isValid = await this.verifyMFA(userId, token);

    if (isValid) {
      await this.dataSource.query(`
        UPDATE users SET mfa_enabled = true WHERE id = $1
      `, [userId]);
    }

    return isValid;
  }

  private generateSecret(): string {
    // Generate TOTP secret
    return require('speakeasy').generateSecret().base32;
  }

  private async generateQRCode(userId: number, secret: string): Promise<string> {
    const user = await this.dataSource.query('SELECT email FROM users WHERE id = $1', [userId]);
    const qrData = `otpauth://totp/DatabaseApp:${user[0].email}?secret=${secret}&issuer=DatabaseApp`;

    return require('qrcode').toDataURL(qrData);
  }

  private verifyTOTP(secret: string, token: string): boolean {
    return require('speakeasy').totp.verify({
      secret,
      encoding: 'base32',
      token,
      window: 2 // Allow 30-second window
    });
  }
}
```

---

## 🧠 Key Interview Concepts

| Concept | Description | Example |
|---------|-------------|---------|
| RBAC | Role-Based Access Control | Users inherit permissions from roles |
| RLS | Row-Level Security | Users only see their own data |
| TDE | Transparent Data Encryption | Data encrypted at rest |
| Audit Logging | Tracking all database changes | Who, what, when, where |
| SQL Injection | Code injection attack | Prevent with parameterized queries |
| Least Privilege | Minimum permissions needed | Grant only necessary access |

---

## 🔧 Security Checklist

- [ ] **Use strong passwords** and password policies
- [ ] **Enable SSL/TLS** for all connections
- [ ] **Implement RBAC** with principle of least privilege
- [ ] **Enable RLS** for multi-tenant applications
- [ ] **Encrypt sensitive data** both at rest and in transit
- [ ] **Implement comprehensive auditing** and monitoring
- [ ] **Regular security updates** and patches
- [ ] **Network security** with firewalls and VPNs
- [ ] **Backup encryption** and secure storage
- [ ] **Incident response plan** for security breaches

---

## 🧾 Summary

| Security Layer | Purpose | Implementation |
|----------------|---------|----------------|
| **Network** | Prevent unauthorized access | SSL, firewalls, VPNs |
| **Authentication** | Verify user identity | Passwords, certificates, MFA |
| **Authorization** | Control permissions | RBAC, RLS, permissions |
| **Encryption** | Protect data | TDE, SSL, column encryption |
| **Auditing** | Monitor activity | Audit logs, triggers, monitoring |
| **Application** | Secure coding | Parameterized queries, input validation |

---

## 🧩 Quick Interview Question

> **Q:** How would you secure a PostgreSQL database for a financial application handling sensitive customer data?

**A:** Implement comprehensive security including SSL/TLS encryption for all connections, strong authentication with MFA, RBAC with principle of least privilege, row-level security for data isolation, transparent data encryption for sensitive columns, comprehensive audit logging, regular security updates, network security with firewalls, encrypted backups, and regular security assessments with automated monitoring and alerting for suspicious activities.
