<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Python Databases — Part 6: Production Databases and Expert Topics

> **Note:** This guide assumes you've completed Parts 1–5. If you haven't, start with Part 1 on database fundamentals before diving into production-level topics.

## Table of Contents

- [PostgreSQL Architecture](#postgresql-architecture)
- [MySQL Architecture](#mysql-architecture)
- [Database Internals](#database-internals)
- [Query Planner](#query-planner)
- [Storage Engines](#storage-engines)
- [Replication](#replication)
- [Sharding](#sharding)
- [Partitioning](#partitioning)
- [High Availability](#high-availability)
- [Backup Strategies](#backup-strategies)
- [Disaster Recovery](#disaster-recovery)
- [Connection Pooling](#connection-pooling)
- [Database Monitoring](#database-monitoring)
- [Observability](#observability)
- [Performance Tuning](#performance-tuning)
- [Caching Strategies](#caching-strategies)
- [Distributed Databases](#distributed-databases)
- [CAP Theorem](#cap-theorem)
- [Event Sourcing](#event-sourcing)
- [CQRS](#cqrs)
- [Data Warehousing](#data-warehousing)
- [ETL Pipelines](#etl-pipelines)
- [Security Best Practices](#security-best-practices)
- [Database Design for Scale](#database-design-for-scale)
- [Real-World Architectures](#real-world-architectures)
- [Advanced Debugging](#advanced-debugging)
- [Expert Exercises](#expert-exercises)
- [Expert Interview Questions](#expert-interview-questions)
- [Complete Database Cheat Sheet](#complete-database-cheat-sheet)
- [Summary](#summary)

***

## PostgreSQL Architecture

PostgreSQL uses a **process-based architecture** where each client connection spawns a new backend process.

### Core Components

| Component | Purpose |
| :-- | :-- |
| **Postmaster** | Parent process that manages all backend processes |
| **Backend Process** | Handles individual client connections |
| **Shared Buffers** | In-memory cache for data pages (default 2GB) |
| **WAL (Write-Ahead Log)** | Ensures durability by logging changes before writing to disk |
| **Checkpointer** | Writes dirty pages from shared buffers to disk |
| **Writer Processes** | Background workers for cleanup, vacuum, and statistics |

### Memory Architecture

```python
# PostgreSQL memory configuration example
postgresql_conf = {
    "shared_buffers": "2GB",        # 25% of RAM recommended
    "effective_cache_size": "6GB",  # 75% of RAM for query planner
    "wal_buffers": "64MB",          # WAL buffer size
    "max_connections": 100,         # Connection limit
}
```


### Key Architecture Features

- **MVCC (Multi-Version Concurrency Control)**: Each transaction sees a snapshot of data
- **No read locks**: Readers don't block writers, writers don't block readers
- **Vacuum process**: Removes dead tuples (old row versions) automatically
- **Tablespaces**: Allow data to be stored on different disk volumes

***

## MySQL Architecture

MySQL uses a **thread-based architecture** with a plugin-based storage engine system.

### Core Components

| Component | Purpose |
| :-- | :-- |
| **Server Layer** | SQL parser, optimizer, and query cache |
| **Connection Handler** | Manages client connections and authentication |
| **Storage Engine API** | Plugin interface for different engines (InnoDB, MyISAM) |
| **InnoDB** | Default engine with MVCC, row-level locking, crash recovery |
| **Thread Pool** | Manages thread creation and connection pooling |

### InnoDB Storage Engine Architecture

```python
# InnoDB memory components
innodb_conf = {
    "innodb_buffer_pool_size": "6GB",    # Main data cache (70-80% RAM)
    "innodb_log_file_size": "512MB",     # Transaction log size
    "innodb_flush_log_at_trx_commit": 1, # Durability setting
    "innodb_file_per_table": 1,          # Separate .ibd files
}
```


### Key Architecture Differences

| Aspect | PostgreSQL | MySQL (InnoDB) |
| :-- | :-- | :-- |
| **Architecture** | Process-based | Thread-based |
| **Locking** | MVCC with no read locks | MVCC with row-level locks |
| **Replication** | Logical + physical | Primarily physical |
| **ACID Compliance** | Full by default | Full with InnoDB |
| **Extensibility** | Custom types, functions | Plugin storage engines |


***

## Database Internals

Understanding how databases work internally is crucial for performance optimization.

### Data Storage Basics

1. **Pages/Blocks**: Fixed-size chunks (typically 8KB) where data is stored
2. **Segments**: Collection of pages (table, index, or tablespace)
3. **Extents**: Group of contiguous pages (typically 8 pages = 64KB)
4. **Rows**: Actual data stored within pages with overhead for metadata

### Write Process Flow

```
Transaction → WAL Write → Buffer Cache → Async Disk Write → Checkpoint
```

1. **Write-Ahead Logging (WAL)**: Changes logged before disk write
2. **Buffer Cache**: Data cached in memory for fast access
3. **Async Write**: Dirty pages written to disk asynchronously
4. **Checkpoint**: Periodic flush of all dirty pages to disk

### Read Process Flow

```
Query → Page Check → Buffer Cache (if present) → Disk Read (if missing) → Return Data
```


### Transaction Internals

| Component | Purpose |
| :-- | :-- |
| **Transaction ID (XID)** | Unique identifier for each transaction |
| **Commit Sequence Number (CSN)** | Ordering mechanism for commits |
| **Undo Log** | Rollback data for transaction abort |
| **Redo Log** | Recovery data for crash restart |


***

## Query Planner

The query planner (optimizer) determines the most efficient way to execute a query.

### Planning Steps

1. **Parsing**: SQL → parse tree
2. **Normalization**: Convert to canonical form
3. **Optimization**: Generate execution plans
4. **Cost Estimation**: Calculate cost for each plan
5. **Plan Selection**: Choose lowest-cost plan

### Cost Model Components

```python
query_cost = (
    table_scan_cost +      # Sequential page reads
    index_scan_cost +      # Index lookups
    join_cost +            # Join operations
    sort_cost +            # Sorting operations
    cpu_cost               # CPU processing
)
```


### Common Plan Types

| Plan Type | When Used | Cost |
| :-- | :-- | :-- |
| **Sequential Scan** | Small tables, no index | High for large tables |
| **Index Scan** | Indexed columns, specific values | Low |
| **Index Only Scan** | Query needs only indexed columns | Lowest |
| **Bitmap Scan** | Multiple index conditions | Medium |
| **Nested Loop** | Small result sets | Variable |
| **Hash Join** | Large result sets, no index | Medium-high |
| **Merge Join** | Sorted data, large results | Medium |

### Analyzing Query Plans

```sql
-- PostgreSQL
EXPLAIN (ANALYZE, FORMAT JSON) SELECT * FROM users WHERE id = 1;

-- MySQL
EXPLAIN FORMAT=JSON SELECT * FROM users WHERE id = 1;
```


### Optimization Hints

```sql
-- Force index usage
SELECT * FROM users FORCE INDEX (idx_email) WHERE email = 'test@example.com';

-- Disable sequential scan (PostgreSQL)
SET enable_seqscan = off;
SELECT * FROM users WHERE id = 1;
```


***

## Storage Engines

Storage engines determine how data is stored, indexed, and retrieved.

### PostgreSQL Storage Engines

PostgreSQL uses a **single storage engine** with extensible features:


| Feature | Description |
| :-- | :-- |
| **Heap Storage** | Default table storage with MVCC |
| **TOAST** | Handles large objects (>1KB) |
| **Tablespaces** | Custom storage locations |
| **Extensions** | `pg_partman` for partitioning, `timescaledb` for time-series |

### MySQL Storage Engines

| Engine | Features | Best For |
| :-- | :-- | :-- |
| **InnoDB** | MVCC, row-level locking, crash recovery | General purpose, transactions |
| **MyISAM** | Table-level locking, fast reads | Read-heavy, no transactions |
| **Archive** | Compressed, append-only | Logging, audit data |
| **CSV** | CSV file format | Data exchange |
| **Memory** | In-memory storage | Temporary data, caching |

### Choosing Storage Engines

```python
# Storage engine selection criteria
def choose_engine(read_write_ratio, transaction_required, data_size):
    if transaction_required:
        return "InnoDB"  # MySQL default
    elif read_write_ratio > 10:
        return "MyISAM"  # Read-heavy
    elif data_size > 100_000_000:
        return "InnoDB"  # Large datasets
    else:
        return "InnoDB"  # General purpose
```


### Engine Configuration Tips

```sql
-- InnoDB optimization
SET innodb_buffer_pool_size = '6GB';
SET innodb_log_file_size = '512MB';
SET innodb_flush_method = 'O_DIRECT';

-- PostgreSQL optimization
ALTER SYSTEM SET shared_buffers = '2GB';
ALTER SYSTEM SET effective_cache_size = '6GB';
ALTER SYSTEM SET wal_buffers = '64MB';
```


***

## Replication

Replication copies data from one database (primary) to others (replicas) for availability and performance.

### Replication Types

| Type | Description | Pros | Cons |
| :-- | :-- | :-- | :-- |
| **Synchronous** | Replica confirms before commit | Strong consistency | Higher latency |
| **Asynchronous** | Primary continues without wait | Lower latency | Possible data loss |
| **Semisynchronous** | Hybrid approach | Balance | Complex setup |

### PostgreSQL Replication

```sql
-- Enable replication on primary
ALTER SYSTEM SET wal_level = 'replica';
ALTER SYSTEM SET max_wal_senders = 10;
ALTER SYSTEM SET max_replication_slots = 10;

-- Create replication user
CREATE USER replicator WITH REPLICATION PASSWORD 'secure_password';

-- Configure replica
# postgresql.conf on replica
primary_conninfo = 'host=primary port=5432 user=replicator password=secure_password'
```


### MySQL Replication

```sql
-- Configure primary
CHANGE MASTER TO 
  MASTER_HOST='primary',
  MASTER_USER='replicator',
  MASTER_PASSWORD='secure_password';

-- Start replication
START SLAVE;

-- Check replication status
SHOW SLAVE STATUS\G
```


### Replication Modes

| Mode | PostgreSQL | MySQL |
| :-- | :-- | :-- |
| **Statement-based** | Logical replication | Legacy (problematic) |
| **Row-based** | Physical replication | Default (WAL-based) |
| **Mixed** | Not supported | Automatic selection |

### Common Replication Issues

```python
replication_issues = {
    "lag": "Replica behind primary (check seconds_behind_master)",
    "duplicate_keys": "Conflicting writes on multi-master",
    "schema_mismatch": "Different table structures between nodes",
    "network_partition": "Connection lost between primary and replica",
}
```


### Monitoring Replication

```sql
-- PostgreSQL
SELECT pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS lag_bytes
FROM pg_stat_replication;

-- MySQL
SHOW SLAVE STATUS\G
-- Check Seconds_Behind_Master field
```


***

## Sharding

Sharding horizontally partitions data across multiple databases based on a shard key.

### Sharding Strategies

| Strategy | Description | Example |
| :-- | :-- | :-- |
| **Range-based** | Partition by value ranges | Users 1-10000, 10001-20000 |
| **Hash-based** | Partition by hash of key | `hash(user_id) % 4` |
| **Directory-based** | Lookup table maps keys to shards | Central service routes queries |
| **Geo-based** | Partition by geographic location | Users by country/region |

### Implementing Sharding in Python

```python
import hashlib
import redis

class ShardedDatabase:
    def __init__(self, shards):
        self.shards = shards
        self.num_shards = len(shards)
    
    def _get_shard(self, key):
        """Hash-based sharding"""
        hash_value = int(hashlib.md5(key.encode()).hexdigest(), 16)
        shard_index = hash_value % self.num_shards
        return self.shards[shard_index]
    
    def insert(self, user_id, data):
        shard = self._get_shard(str(user_id))
        shard.execute("INSERT INTO users VALUES (?, ?)", (user_id, data))
    
    def query(self, user_id):
        shard = self._get_shard(str(user_id))
        return shard.execute("SELECT * FROM users WHERE id = ?", (user_id))
```


### Sharding Challenges

| Challenge | Solution |
| :-- | :-- |
| **Cross-shard queries** | Use application-level aggregation or federated queries |
| **Rebalancing** | Implement consistent hashing or virtual buckets |
| **Joins** | Avoid cross-shard joins, use denormalization |
| **Transactions** | Use distributed transactions (2PC) or application-level consistency |
| **Skew** | Monitor shard sizes, use hash functions with good distribution |

### Consistent Hashing

```python
class ConsistentHashing:
    def __init__(self, nodes, virtual_nodes=160):
        self.nodes = {}
        self.ring = {}
        self.size = virtual_nodes * len(nodes)
        
        for node in nodes:
            for i in range(virtual_nodes):
                key = f"{node}:{i}"
                hash_val = int(hashlib.md5(key.encode()).hexdigest(), 16)
                self.ring[hash_val] = node
                self.nodes[node] = True
    
    def get_node(self, key):
        hash_val = int(hashlib.md5(key.encode()).hexdigest(), 16)
        sorted_keys = sorted(self.ring.keys())
        
        for k in sorted_keys:
            if hash_val <= k:
                return self.ring[k]
        return self.ring[sorted_keys[0]]
```


***

## Partitioning

Partitioning splits a large table into smaller, more manageable pieces within the same database.

### Partition Types

| Type | Description | Use Case |
| :-- | :-- | :-- |
| **Range** | Partition by value ranges | Date-based data (logs, events) |
| **List** | Partition by explicit values | Geographic regions, categories |
| **Hash** | Partition by hash function | Even distribution without natural ranges |
| **Composite** | Multiple partition keys | Complex partitioning needs |

### PostgreSQL Partitioning

```sql
-- Create partitioned table
CREATE TABLE events (
    event_id BIGINT,
    event_date DATE,
    user_id BIGINT,
    data JSONB
) PARTITION BY RANGE (event_date);

-- Create partitions
CREATE TABLE events_2024_q1 PARTITION OF events
    FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');

CREATE TABLE events_2024_q2 PARTITION OF events
    FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');

-- Automatic partitioning with pg_partman
CREATE EXTENSION pg_partman;
SELECT partman_create_partition('events');
```


### MySQL Partitioning

```sql
-- Range partitioning
CREATE TABLE orders (
    order_id INT,
    order_date DATE,
    customer_id INT
) PARTITION BY RANGE (YEAR(order_date)) (
    PARTITION p2022 VALUES LESS THAN (2023),
    PARTITION p2023 VALUES LESS THAN (2024),
    PARTITION p2024 VALUES LESS THAN (2025),
    PARTITION pmax VALUES LESS THAN MAXVALUE
);

-- Hash partitioning
CREATE TABLE users (
    user_id INT,
    email VARCHAR(100)
) PARTITION BY HASH(user_id) PARTITIONS 4;
```


### Partitioning Best Practices

```python
partition_strategy = {
    "time_based_data": "Use RANGE partitioning by date",
    "even_distribution": "Use HASH partitioning",
    "categorical_data": "Use LIST partitioning",
    "large_tables": "Partition when > 100M rows",
    "query_patterns": "Partition by columns in WHERE clauses",
}
```


### Maintenance

```sql
-- PostgreSQL: Drop old partition
DROP TABLE events_2023_q1;

-- MySQL: Reorganize partition
ALTER TABLE orders REORGANIZE PARTITION p2022 TO (
    PARTITION p2022 VALUES LESS THAN (2023)
);

-- Add new partition
ALTER TABLE orders ADD PARTITION (
    PARTITION p2025 VALUES LESS THAN (2026)
);
```


***

## High Availability

High Availability (HA) ensures database accessibility during failures.

### HA Architecture Patterns

| Pattern | Description | Availability | Complexity |
| :-- | :-- | :-- | :-- |
| **Primary-Replica** | One primary, multiple replicas | 99.9% | Low |
| **Primary-Primary** | Multi-master setup | 99.95% | Medium |
| **Cluster** | Automated failover cluster | 99.99% | High |
| **Distributed** | Multi-region distributed DB | 99.999% | Very High |

### PostgreSQL HA Solutions

1. **PostgreSQL with Patroni**
```yaml
# Patroni configuration
patroni_config:
  namespace: /database/
  name: postgres1
  restapi:
    host: 192.168.1.10
    port: 5000
  postgresql:
    name: postgres1
    listen: 192.168.1.10:5432
    data_dir: /var/lib/postgresql/data
    pg_hba:
      - host replication replicator 192.168.1.0/24 md5
```

2. **Stolon** (Kubernetes HA)
3. **Replicator** (Logical replication HA)

### MySQL HA Solutions

1. **MySQL Group Replication**
```sql
-- Enable group replication
INSTALL PLUGIN group_replication;
SET GLOBAL group_replication_bootstrap_group = ON;
CREATE GROUP REPLICATION GROUP 'MyGroup' AS
  MEMBERS ('mysql://node1:11000', 'mysql://node2:11000');
```

2. **Percona XtraDB Cluster**
3. **MariaDB Cluster**

### HA Metrics

| Metric | Target | Measurement |
| :-- | :-- | :-- |
| **Availability** | 99.9%+ | (uptime / total_time) × 100 |
| **MTTR** (Mean Time To Recovery) | < 5 minutes | Average failover time |
| **MTBF** (Mean Time Between Failures) | > 1 year | Average time between failures |
| **Data Loss** | 0 (synchronous) | Bytes lost during failover |

### Failover Testing

```python
import subprocess

def test_failover(primary, replica):
    """Test automatic failover"""
    # Stop primary
    subprocess.run(["systemctl", "stop", "postgresql"], cwd=primary)
    
    # Wait for failover
    time.sleep(10)
    
    # Check replica is primary
    status = subprocess.run(
        ["psql", "-h", replica, "-c", "SELECT pg_is_in_recovery()"],
        capture_output=True
    )
    
    assert status.returncode == 0
    print(f"Failover successful: {status.stdout}")
```


***

## Backup Strategies

Proper backups prevent data loss and enable recovery.

### Backup Types

| Type | Description | Pros | Cons |
| :-- | :-- | :-- | :-- |
| **Full** | Complete database copy | Simple recovery | Large size, slow |
| **Incremental** | Only changed data since last backup | Small size, fast | Complex recovery |
| **Differential** | Changed data since last full backup | Medium size | Recovery needs 2 backups |
| **Logical** | SQL dumps (text) | Portable, readable | Slow, large |
| **Physical** | Binary file copy | Fast, compact | Not portable |

### PostgreSQL Backup Methods

```bash
# Logical backup (pg_dump)
pg_dump -h localhost -U user -d database > backup.sql

# Physical backup (pg_basebackup)
pg_basebackup -h localhost -D /backup/data -Ft -z -P

# Continuous backup (WAL archiving)
# postgresql.conf
archive_mode = on
archive_command = 'cp %p /backup/wal/%f'
```


### MySQL Backup Methods

```bash
# Logical backup (mysqldump)
mysqldump -u user -p database > backup.sql

# Physical backup (XtraBackup)
xtrabackup --prepare --target-dir=/backup/data

# Binary backup (file copy)
cp -r /var/lib/mysql /backup/mysql
```


### Backup Strategy Template

```python
backup_strategy = {
    "frequency": {
        "full_backup": "Weekly (Sunday 2 AM)",
        "incremental": "Daily (every 6 hours)",
        "wal_binlog": "Continuous (real-time)",
    },
    "retention": {
        "full_backup": "4 weeks",
        "incremental": "1 week",
        "wal_binlog": "7 days",
    },
    "storage": {
        "primary": "/backup/local",
        "secondary": "s3://backup-bucket/database/",
        "encryption": "AES-256",
    },
    "verification": {
        "checksum": "SHA-256 on all backups",
        "test_restore": "Monthly on separate server",
    },
}
```


### Backup Verification

```sql
-- PostgreSQL: Verify backup integrity
SELECT pg_verifybackup('/backup/data');

-- MySQL: Verify dump
mysqlcheck -u user -p --check-backup backup.sql
```


***

## Disaster Recovery

Disaster Recovery (DR) ensures business continuity after catastrophic failures.

### DR Planning Steps

1. **Risk Assessment**: Identify potential disasters (hardware failure, natural disaster, cyberattack)
2. **RPO Definition**: Recovery Point Objective (max acceptable data loss)
3. **RTO Definition**: Recovery Time Objective (max acceptable downtime)
4. **Strategy Selection**: Choose appropriate DR strategy
5. **Implementation**: Set up DR infrastructure
6. **Testing**: Regular DR drills
7. **Documentation**: Maintain DR procedures

### DR Metrics

| Metric | Definition | Target |
| :-- | :-- | :-- |
| **RPO** | Maximum data loss acceptable | 0-15 minutes |
| **RTO** | Maximum downtime acceptable | 15-60 minutes |
| **MTTD** | Mean Time To Detect | < 5 minutes |
| **MTTR** | Mean Time To Recover | < 30 minutes |

### DR Strategies

| Strategy | RPO | RTO | Cost | Complexity |
| :-- | :-- | :-- | :-- | :-- |
| **Backup Only** | Hours | Hours | Low | Low |
| **Cold Standby** | Hours | Hours | Medium | Low |
| **Warm Standby** | Minutes | Minutes | Medium | Medium |
| **Hot Standby** | Seconds | Seconds | High | High |
| **Multi-Active** | 0 | 0 | Very High | Very High |

### PostgreSQL DR Implementation

```bash
# Create DR replica in different region
pg_basebackup -h primary-region -D /dr/data -Ft -z -P

# Configure WAL shipping to DR
archive_command = 'cp %p dr-server:/backup/wal/%f'

# Test recovery
pg_restore -h dr-server -U user -d database backup.sql
```


### MySQL DR Implementation

```bash
# Setup cross-region replication
CHANGE MASTER TO 
  MASTER_HOST='dr-primary-region',
  MASTER_USER='replicator',
  MASTER_PASSWORD='password',
  MASTER_PORT=3306;

START SLAVE;

# Test failover
STOP SLAVE;
RESET MASTER;
-- Promote to primary
```


### DR Testing Checklist

```python
dr_test_checklist = [
    "Verify backup integrity",
    "Test restore procedure",
    "Measure RTO and RPO",
    "Test network connectivity",
    "Validate application connectivity",
    "Check data consistency",
    "Document issues found",
    "Update procedures based on findings",
]
```


***

## Connection Pooling

Connection pooling manages database connections efficiently to reduce overhead.

### Why Connection Pooling?

- **Reduced overhead**: Avoids repeated connection establishment
- **Resource management**: Limits concurrent connections
- **Performance**: Faster query execution with cached connections
- **Scalability**: Handles more requests with fewer resources


### Connection Pool Implementation (Python)

```python
from sqlalchemy import create_engine
from sqlalchemy.pool import QueuePool

# SQLAlchemy connection pool
engine = create_engine(
    "postgresql://user:pass@localhost/dbname",
    poolclass=QueuePool,
    pool_size=10,          # Connections to keep open
    max_overflow=20,       # Extra connections when pool exhausted
    pool_timeout=30,       # Seconds to wait for connection
    pool_recycle=3600,     # Recycle connections after 1 hour
    pool_pre_ping=True,    # Verify connection before use
)
```


### PgBouncer (PostgreSQL)

```ini
# pgbouncer.ini
[databases]
dbname = host=localhost port=5432 dbname=dbname

[pgbouncer]
listen_addr = 192.168.1.10
listen_port = 6432
auth_type = password
auth_file = userlist.txt
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 20
min_pool_size = 5
reserve_pool_size = 5
reserve_pool_timeout = 5
```


### MySQL Connection Pool (mysql-connector)

```python
import mysql.connector
from mysql.connector import pooling

# Connection pool
connection_pool = pooling.Pool(
    host='localhost',
    user='user',
    password='password',
    database='dbname',
    pool_size=10,
    pool_reset_session=True,
)

# Get connection from pool
connection = connection_pool.get_connection()
cursor = connection.cursor()
cursor.execute("SELECT * FROM users")
results = cursor.fetchall()
cursor.close()
connection.close()
```


### Pool Configuration Guidelines

| Scenario | Pool Size | Max Overflow | Pool Mode |
| :-- | :-- | :-- | :-- |
| **Low traffic** | 5-10 | 5 | session |
| **Medium traffic** | 10-20 | 10-20 | transaction |
| **High traffic** | 20-50 | 20-50 | transaction |
| **Burst traffic** | 50-100 | 50-100 | statement |

### Monitoring Connection Pool

```sql
-- PostgreSQL (PgBouncer)
SHOW POOLS;
SHOW CLIENTS;

-- MySQL
SHOW PROCESSLIST;
SELECT * FROM information_schema.PROCESSLIST;
```


***

## Database Monitoring

Continuous monitoring ensures database health and performance.

### Key Metrics to Monitor

| Metric Category | Key Metrics | Alert Threshold |
| :-- | :-- | :-- |
| **Performance** | Query time, CPU usage, I/O | > 100ms query time |
| **Capacity** | Disk usage, memory usage | > 80% disk usage |
| **Availability** | Connection count, error rate | > 5% error rate |
| **Replication** | Lag, status | > 1 second lag |
| **Security** | Failed auth, suspicious queries | > 10 failed auth |

### Monitoring Tools

| Tool | Type | Features | Cost |
| :-- | :-- | :-- | :-- |
| **pg_stat_statements** | PostgreSQL extension | Query statistics | Free |
| **MySQL Performance Schema** | MySQL built-in | Query + system metrics | Free |
| **Prometheus + Grafana** | Open-source stack | Real-time dashboards | Free |
| **DataDog** | SaaS | Comprehensive monitoring | Paid |
| **New Relic** | SaaS | Full-stack observability | Paid |
| **Percona Monitoring** | Open-source | MySQL specific | Free |

### PostgreSQL Monitoring Query

```sql
-- Top 10 slowest queries
SELECT 
    query,
    calls,
    total_time,
    avg_time,
    rows,
    100.0 * shared_blks_hit / NULLIF(shared_blks_hit + shared_blks_read, 0) AS hit_percent
FROM pg_stat_statements
ORDER BY avg_time DESC
LIMIT 10;

-- Connection statistics
SELECT 
    state,
    count(*) as count,
    round(avg(extract(epoch from now() - query_start)), 2) as avg_age
FROM pg_stat_activity
GROUP BY state;

-- Table statistics
SELECT 
    schemaname,
    relname,
    n_live_tup,
    n_dead_tup,
    last_vacuum,
    last_autovacuum
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC;
```


### MySQL Monitoring Query

```sql
-- Top 10 slow queries
SELECT 
    DIGEST_TEXT,
    COUNT_STAR,
    SUM_TIMER_WAIT / 1000000000 AS total_time_sec,
    AVG_TIMER_WAIT / 1000000 AS avg_time_ms
FROM performance_schema.events_statements_summary_by_digest
ORDER BY SUM_TIMER_WAIT DESC
LIMIT 10;

-- Connection statistics
SELECT 
    state,
    count(*) as count,
    avg(timer_wait) / 1000000000 AS avg_wait_sec
FROM performance_schema.processlist
GROUP BY state;

-- Buffer pool statistics
SELECT 
    page_type,
    count(*) as count,
    round(count(*) * 16384 / 1024 / 1024, 2) as size_mb
FROM information_schema.innodb_buffer_pool_pages
GROUP BY page_type;
```


### Alert Configuration (Prometheus)

```yaml
# alerts.yml
groups:
  - name: database
    rules:
      - alert: HighQueryLatency
        expr: avg(rate(http_request_duration_seconds{db="postgres"}[5m])) > 0.1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High query latency detected"
          
      - alert: DiskSpaceLow
        expr: node_filesystem_avail_bytes{mountpoint="/var/lib/postgresql"} / node_filesystem_size_bytes < 0.2
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "Disk space below 20%"
```


***

## Observability

Observability goes beyond monitoring to understand system behavior through logs, metrics, and traces.

### Three Pillars of Observability

| Pillar | Purpose | Tools |
| :-- | :-- | :-- |
| **Logs** | Discrete events with timestamps | Logstash, ELK, Datadog Logs |
| **Metrics** | Numeric measurements over time | Prometheus, Grafana, CloudWatch |
| **Traces** | Request flow through system | Jaeger, Zipkin, OpenTelemetry |

### Database Observability Implementation

```python
from opentelemetry import trace
from opentelemetry.instrumentation.psycopg2 import Psycopg2Instrumentor
import logging

# Initialize observability
trace.set_tracer_provider(trace.get_tracer_provider())
tracer = trace.get_tracer(__name__)

# Instrument database
Psycopg2Instrumentor().instrument()

# Structured logging
logging.basicConfig(
    format='{"timestamp": "%(asctime)s", "level": "%(levelname)s", "message": "%(message)s"}',
    level=logging.INFO
)

# Database query with tracing
def get_user(user_id):
    with tracer.start_as_current_span("get_user") as span:
        span.set_attribute("user.id", user_id)
        span.set_attribute("db.system", "postgresql")
        
        logging.info(f"Querying user {user_id}")
        
        with conn.cursor() as cur:
            cur.execute("SELECT * FROM users WHERE id = %s", (user_id,))
            user = cur.fetchone()
            
        span.set_attribute("db.rows_returned", len(user) if user else 0)
        return user
```


### Log Format Standard

```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "INFO",
  "service": "database",
  "trace_id": "abc123",
  "span_id": "xyz789",
  "event": "query_executed",
  "query": "SELECT * FROM users WHERE id = ?",
  "duration_ms": 45.2,
  "rows_affected": 1,
  "connection_id": "conn-12345",
  "client_ip": "192.168.1.100"
}
```


### Metric Collection

```python
from prometheus_client import Counter, Histogram, Gauge

# Define metrics
query_counter = Counter('db_queries_total', 'Total database queries', ['query_type'])
query_duration = Histogram('db_query_duration_seconds', 'Query duration', ['query_type'])
connection_gauge = Gauge('db_connections_active', 'Active connections')

# Record metrics
def execute_query(query_type, query):
    query_counter.labels(query_type=query_type).inc()
    with query_duration.labels(query_type=query_type).time():
        result = conn.execute(query)
    return result
```


### Observability Dashboard (Grafana)

```yaml
# grafana-dashboard.yml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    url: http://prometheus:9090
    access: proxy
    
dashboards:
  - name: Database Overview
    groups:
      - name: Performance
        panels:
          - title: Query Latency
            type: graph
            metrics:
              - db_query_duration_seconds
          - title: Active Connections
            type: graph
            metrics:
              - db_connections_active
      - name: Capacity
        panels:
          - title: Disk Usage
            type: graph
            metrics:
              - node_filesystem_size_bytes
```


***

## Performance Tuning

Performance tuning optimizes database speed and efficiency.

### Tuning Workflow

```
1. Baseline → 2. Identify → 3. Hypothesize → 4. Test → 5. Measure → 6. Iterate
```


### Common Performance Issues

| Issue | Cause | Solution |
| :-- | :-- | :-- |
| **Slow queries** | Missing indexes, poor plans | Add indexes, rewrite queries |
| **High CPU** | Complex queries, no caching | Optimize queries, add cache |
| **High I/O** | Large scans, no indexes | Add indexes, partition data |
| **Connection exhaustion** | No pooling, long transactions | Use pooling, shorten transactions |
| **Lock contention** | Long transactions, high concurrency | Optimize transactions, use MVCC |

### PostgreSQL Performance Tuning

```sql
-- Analyze table statistics
ANALYZE users;

-- Check query plan
EXPLAIN (ANALYZE, FORMAT JSON) SELECT * FROM users WHERE email = 'test@example.com';

-- Find missing indexes
SELECT 
    schemaname,
    relname,
    n_live_tup,
    idx_scan
FROM pg_stat_user_tables
WHERE idx_scan = 0 AND n_live_tup > 1000;

-- Create index on frequently queried column
CREATE INDEX CONCURRENTLY idx_users_email ON users (email);

-- Adjust configuration
ALTER SYSTEM SET shared_buffers = '2GB';
ALTER SYSTEM SET effective_cache_size = '6GB';
ALTER SYSTEM SET random_page_cost = 1.1;
ALTER SYSTEM SET seq_page_cost = 1.0;
```


### MySQL Performance Tuning

```sql
-- Analyze query performance
ANALYZE TABLE users;

-- Check query plan
EXPLAIN FORMAT=JSON SELECT * FROM users WHERE email = 'test@example.com';

-- Find missing indexes
SELECT 
    TABLE_NAME,
    INDEX_NAME,
    CARDINALITY
FROM information_schema.STATISTICS
WHERE TABLE_SCHEMA = 'your_db'
ORDER BY CARDINALITY DESC;

-- Create index
CREATE INDEX idx_users_email ON users (email);

-- Adjust configuration
SET innodb_buffer_pool_size = '6GB';
SET innodb_log_file_size = '512MB';
SET query_cache_size = '0';  -- Disable query cache (deprecated)
```


### Index Optimization

```python
index_strategies = {
    "single_column": "CREATE INDEX idx_column ON table(column)",
    "composite": "CREATE INDEX idx_composite ON table(col1, col2, col3)",
    "partial": "CREATE INDEX idx_partial ON table(col) WHERE col IS NOT NULL",
    "covering": "CREATE INDEX idx_covering ON table(col1, col2) INCLUDE (col3, col4)",
    "hash": "CREATE INDEX idx_hash ON table USING HASH (col)",
    "fulltext": "CREATE INDEX idx_fulltext ON table USING FULLTEXT (col)",
}
```


### Query Optimization Techniques

```sql
-- Use EXISTS instead of COUNT for existence check
SELECT * FROM users WHERE EXISTS (SELECT 1 FROM orders WHERE orders.user_id = users.id);

-- Avoid SELECT *
SELECT id, name, email FROM users WHERE id = 1;

-- Use LIMIT for large result sets
SELECT * FROM users ORDER BY created_at DESC LIMIT 100;

-- Batch operations
INSERT INTO users (name, email) VALUES 
    ('Alice', 'alice@example.com'),
    ('Bob', 'bob@example.com'),
    ('Charlie', 'charlie@example.com');

-- Use UNION instead of OR for different columns
SELECT * FROM users WHERE email = 'test@example.com'
UNION
SELECT * FROM users WHERE name = 'Test User';
```


***

## Caching Strategies

Caching reduces database load by storing frequently accessed data in memory.

### Cache Types

| Type | Location | Pros | Cons |
| :-- | :-- | :-- | :-- |
| **Application Cache** | In-memory (Python dict, Redis) | Fast, simple | Limited size, not shared |
| **Database Cache** | Built-in (query cache) | No extra infrastructure | Less flexible |
| **Distributed Cache** | Redis, Memcached | Shared, scalable | Network latency |
| **CDN Cache** | Edge servers | Global, fast | HTTP-only, cost |

### Cache Implementation Patterns

```python
from functools import wraps
import redis

# Redis client
redis_client = redis.Redis(host='localhost', port=6379, db=0)

# Cache decorator
def cache(timeout=300):
    @wraps(cache)
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            key = f"{func.__name__}:{args}:{kwargs}"
            
            # Try cache first
            cached = redis_client.get(key)
            if cached:
                return json.loads(cached)
            
            # Execute function
            result = func(*args, **kwargs)
            
            # Store in cache
            redis_client.setex(key, timeout, json.dumps(result))
            return result
        return wrapper
    return decorator

# Usage
@cache(timeout=600)
def get_user(user_id):
    return db.execute("SELECT * FROM users WHERE id = %s", (user_id,))
```


### Cache Strategies

| Strategy | Description | Use Case |
| :-- | :-- | :-- |
| **Cache-Aside** | App loads data, then caches | Read-heavy data |
| **Write-Through** | Write to cache + DB simultaneously | Critical data |
| **Write-Behind** | Write to cache, async to DB | High write volume |
| **Cache-Invalidate** | Delete cache on write | Frequently updated data |

### Cache-Aside Pattern

```python
def get_user_cached(user_id):
    key = f"user:{user_id}"
    
    # Step 1: Try cache
    user = redis_client.get(key)
    if user:
        return json.loads(user)
    
    # Step 2: Load from DB
    user = db.execute("SELECT * FROM users WHERE id = %s", (user_id,))
    
    # Step 3: Cache result
    redis_client.setex(key, 300, json.dumps(user))
    
    return user
```


### Cache Invalidation

```python
def update_user(user_id, data):
    # Update database
    db.execute("UPDATE users SET name = %s, email = %s WHERE id = %s", 
               (data['name'], data['email'], user_id))
    
    # Invalidate cache
    redis_client.delete(f"user:{user_id}")
```


### Cache Metrics

```python
cache_metrics = {
    "hit_rate": "cached_requests / total_requests (target: > 80%)",
    "miss_rate": "missed_requests / total_requests (target: < 20%)",
    "eviction_rate": "evicted_items / total_items (target: < 5%)",
    "latency": "cache_access_time (target: < 1ms)",
    "memory_usage": "used_memory / max_memory (target: < 80%)",
}
```


***

## Distributed Databases

Distributed databases store data across multiple nodes for scalability and availability.

### Distributed Database Types

| Type | Architecture | Example | Best For |
| :-- | :-- | :-- | :-- |
| **Sharded** | Horizontal partitioning | MongoDB, Cassandra | Large datasets |
| **Replicated** | Data copies across nodes | MySQL Cluster, PostgreSQL | High availability |
| **Multi-Master** | Multiple write nodes | Aurora, CockroachDB | Global writes |
| **Columnar** | Column-based storage | BigQuery, Snowflake | Analytics |

### MongoDB Distributed Setup

```javascript
// MongoDB sharding configuration
// Enable sharding
use admin
db.adminCommand({ enableSharding: "myDatabase" })

// Create shard key
db.myCollection.createIndex({ user_id: 1 })
db.adminCommand({
  shardCollection: "myDatabase.myCollection",
  key: { user_id: 1 }
})

// Add shards
db.adminCommand({ addShard: "mongodb1:27017" })
db.adminCommand({ addShard: "mongodb2:27017" })
db.adminCommand({ addShard: "mongodb3:27017" })
```


### Cassandra Distributed Setup

```yaml
# cassandra.yaml
cluster_name: 'MyCluster'
num_tokens: 256
listen_address: 192.168.1.10
rpc_address: 0.0.0.0
seed_provider:
  - class_name: org.apache.cassandra.locator.SimpleSeedProvider
    parameters:
      - seeds: "192.168.1.10,192.168.1.11,192.168.1.12"
data_file_directories:
  - /var/lib/cassandra/data
commitlog_directory: /var/lib/cassandra/commitlog
saved_caches_directory: /var/lib/cassandra/saved_caches
```


### Distributed Query Patterns

```python
# Parallel query execution
from concurrent.futures import ThreadPoolExecutor

def query_shards(shards, query):
    with ThreadPoolExecutor(max_workers=len(shards)) as executor:
        results = executor.map(lambda shard: shard.execute(query), shards)
    return list(results)

# Aggregate results
def aggregate_results(results):
    return {
        "total": sum(len(r) for r in results),
        "merged": [item for result in results for item in result],
    }
```


***

## CAP Theorem

CAP theorem states that distributed systems can only guarantee 2 of 3 properties simultaneously.

### CAP Properties

| Property | Definition | Example |
| :-- | :-- | :-- |
| **Consistency (C)** | All nodes see same data at same time | Linearizable reads |
| **Availability (A)** | Every request gets response | No timeouts |
| **Partition Tolerance (P)** | System works despite network splits | Handles network failures |

### CAP Trade-offs

| Choice | Properties | Use Case | Example |
| :-- | :-- | :-- | :-- |
| **CA** | Consistency + Availability | Single-node, no partitions | Traditional RDBMS |
| **CP** | Consistency + Partition Tolerance | Critical data, no inconsistency | MongoDB, Cassandra (configurable) |
| **AP** | Availability + Partition Tolerance | High availability, occasional inconsistency | DynamoDB, Cassandra (default) |

### CAP in Practice

```python
cap_choices = {
    "financial_system": "CP - Consistency is critical (MongoDB)",
    "social_media": "AP - Availability is critical (Cassandra)",
    "inventory_system": "CA - Single node, no partitions (PostgreSQL)",
    "cdn_cache": "AP - High availability, stale data acceptable",
    "user_profile": "AP - Availability > consistency (DynamoDB)",
}
```


### Beyond CAP: PACELC

| Model | Properties | Description |
| :-- | :-- | :-- |
| **PACELC** | Partition Tolerance, Availability, Consistency, Latency, Efficiency | Extends CAP with latency considerations |


***

## Event Sourcing

Event sourcing stores state changes as immutable events rather than current state.

### Event Sourcing Principles

1. **Events are immutable**: Once recorded, events never change
2. **State is derived**: Current state = sum of all events
3. **Complete history**: All state changes are preserved
4. **Temporal queries**: Query state at any point in time

### Event Sourcing Implementation

```python
from dataclasses import dataclass
from typing import List
from datetime import datetime
import json

@dataclass
class Event:
    event_id: str
    event_type: str
    data: dict
    timestamp: datetime
    
    def to_json(self):
        return json.dumps({
            "event_id": self.event_id,
            "event_type": self.event_type,
            "data": self.data,
            "timestamp": self.timestamp.isoformat(),
        })

class EventStore:
    def __init__(self):
        self.events = []
    
    def append(self, event_type: str, data: dict):
        event = Event(
            event_id=f"evt-{datetime.now().timestamp()}",
            event_type=event_type,
            data=data,
            timestamp=datetime.now(),
        )
        self.events.append(event)
        return event
    
    def get_events(self, entity_id: str):
        return [e for e in self.events if e.data.get("entity_id") == entity_id]
    
    def get_state(self, entity_id: str):
        events = self.get_events(entity_id)
        state = {}
        for event in events:
            if event.event_type == "UserCreated":
                state = event.data
            elif event.event_type == "UserNameUpdated":
                state["name"] = event.data["name"]
            elif event.event_type == "UserEmailUpdated":
                state["email"] = event.data["email"]
        return state

# Usage
store = EventStore()

# Create user
store.append("UserCreated", {
    "entity_id": "user-123",
    "name": "Alice",
    "email": "alice@example.com",
})

# Update name
store.append("UserNameUpdated", {
    "entity_id": "user-123",
    "name": "Alice Smith",
})

# Get current state
state = store.get_state("user-123")
print(state)  # {'entity_id': 'user-123', 'name': 'Alice Smith', 'email': 'alice@example.com'}
```


### Event Sourcing vs Traditional

| Aspect | Event Sourcing | Traditional |
| :-- | :-- | :-- |
| **Storage** | Events (immutable) | Current state |
| **History** | Complete | Limited (needs audit table) |
| **Queries** | Temporal + current | Current only |
| **Complexity** | Higher | Lower |
| **Flexibility** | Rebuild state any time | Limited |


***

## CQRS

CQRS (Command Query Responsibility Segregation) separates read and write operations.

### CQRS Architecture

```
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│   Commands  │ →    │ Write Model  │ →    │ Write DB    │
│   (Writes)  │      │ (Domain)     │      │ (Normalized)|
└─────────────┘      └──────────────┘      └─────────────┘
                            │
                            │ Event
                            ↓
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│   Queries   │ ←    │ Read Model   │ ←    │ Read DB     │
│   (Reads)   │      │ (View)       │      │ (Denormal.) │
└─────────────┘      └──────────────┘      └─────────────┘
```


### CQRS Implementation (Python)

```python
from dataclasses import dataclass
from typing import List, Dict
import asyncio

# Commands (writes)
@dataclass
class CreateUserCommand:
    user_id: str
    name: str
    email: str

@dataclass
class UpdateUserCommand:
    user_id: str
    name: str = None
    email: str = None

# Queries (reads)
@dataclass
class GetUserQuery:
    user_id: str

@dataclass
class GetAllUsersQuery:
    pass

# Write Model
class WriteModel:
    def __init__(self):
        self.users = {}
    
    async def create_user(self, command: CreateUserCommand):
        if command.user_id in self.users:
            raise Exception("User already exists")
        self.users[command.user_id] = {
            "user_id": command.user_id,
            "name": command.name,
            "email": command.email,
        }
    
    async def update_user(self, command: UpdateUserCommand):
        if command.user_id not in self.users:
            raise Exception("User not found")
        user = self.users[command.user_id]
        if command.name:
            user["name"] = command.name
        if command.email:
            user["email"] = command.email

# Read Model
class ReadModel:
    def __init__(self):
        self.users = []
    
    async def get_user(self, query: GetUserQuery):
        return next((u for u in self.users if u["user_id"] == query.user_id), None)
    
    async def get_all_users(self, query: GetAllUsersQuery):
        return self.users

# Event Handler (syncs write → read)
class EventHandler:
    def __init__(self, write_model: WriteModel, read_model: ReadModel):
        self.write_model = write_model
        self.read_model = read_model
    
    async def handle_user_created(self, event: dict):
        self.read_model.users.append(event["data"])
    
    async def handle_user_updated(self, event: dict):
        user = next((u for u in self.read_model.users if u["user_id"] == event["data"]["user_id"]), None)
        if user:
            user.update(event["data"])

# Usage
write_model = WriteModel()
read_model = ReadModel()
event_handler = EventHandler(write_model, read_model)

# Command
await write_model.create_user(CreateUserCommand("user-1", "Alice", "alice@example.com"))
await event_handler.handle_user_created({
    "event_type": "UserCreated",
    "data": {"user_id": "user-1", "name": "Alice", "email": "alice@example.com"}
})

# Query
user = await read_model.get_user(GetUserQuery("user-1"))
print(user)  # {'user_id': 'user-1', 'name': 'Alice', 'email': 'alice@example.com'}
```


### CQRS Benefits

| Benefit | Description |
| :-- | :-- |
| **Performance** | Optimize read and write models separately |
| **Scalability** | Scale reads and writes independently |
| **Flexibility** | Different schemas for reads vs writes |
| **Complexity Management** | Separate concerns clearly |

### CQRS Challenges

| Challenge | Solution |
| :-- | :-- |
| **Event latency** | Use async events, accept temporary inconsistency |
| **Complexity** | Start simple, add CQRS only when needed |
| **Data sync** | Use reliable event bus, handle failures |
| **Testing** | Test commands and queries separately |


***

## Data Warehousing

Data warehouses optimize for analytics and large-scale queries.

### Data Warehouse Characteristics

| Characteristic | Description |
| :-- | :-- |
| **Denormalized** | Star/snowflake schemas for fast joins |
| **Read-optimized** | Columnar storage, parallel queries |
| **Historical** | Time-series data, trend analysis |
| **ETL-driven** | Batch loads from multiple sources |

### Popular Data Warehouses

| Warehouse | Type | Best For | Cost Model |
| :-- | :-- | :-- | :-- |
| **Google BigQuery** | Cloud | Massive analytics | Per-query |
| **Snowflake** | Cloud | Multi-workload | Per-second |
| **Amazon Redshift** | Cloud | AWS ecosystem | Per-hour |
| **PostgreSQL + Timescale** | Open-source | Time-series | Free + hardware |
| **ClickHouse** | Open-source | Real-time analytics | Free + hardware |

### Data Warehouse Schema Design

```sql
-- Star schema
CREATE TABLE sales (
    sale_id BIGINT,
    date_id INT,
    product_id INT,
    customer_id INT,
    store_id INT,
    quantity INT,
    amount DECIMAL(10, 2)
);

CREATE TABLE dates (
    date_id INT,
    date DATE,
    year INT,
    month INT,
    day INT,
    weekday INT
);

CREATE TABLE products (
    product_id INT,
    name VARCHAR(100),
    category VARCHAR(50),
    price DECIMAL(10, 2)
);

CREATE TABLE customers (
    customer_id INT,
    name VARCHAR(100),
    region VARCHAR(50)
);

CREATE TABLE stores (
    store_id INT,
    name VARCHAR(100),
    city VARCHAR(50)
);
```


### BigQuery Example

```sql
-- Analyze sales by category
SELECT 
    p.category,
    SUM(s.quantity) as total_quantity,
    SUM(s.amount) as total_amount,
    AVG(s.amount) as avg_amount
FROM sales s
JOIN products p ON s.product_id = p.product_id
WHERE s.date_id >= 20240101
GROUP BY p.category
ORDER BY total_amount DESC;

-- Time-series analysis
SELECT 
    DATE_TRUNC(date, MONTH) as month,
    SUM(amount) as monthly_revenue
FROM sales s
JOIN dates d ON s.date_id = d.date_id
GROUP BY month
ORDER BY month;
```


### Snowflake Example

```sql
-- Create table with clustering
CREATE TABLE sales_clumped (
    sale_id BIGINT,
    date_id INT,
    product_id INT,
    customer_id INT,
    store_id INT,
    quantity INT,
    amount DECIMAL(10, 2)
) CLUSTER BY (date_id, product_id);

-- Materialized view for performance
CREATE MATERIALIZED VIEW monthly_sales AS
SELECT 
    DATE_TRUNC(date, MONTH) as month,
    SUM(amount) as revenue
FROM sales
GROUP BY month;
```


***

## ETL Pipelines

ETL (Extract, Transform, Load) moves data from sources to destinations.

### ETL Pipeline Components

```
Source → Extract → Transform → Load → Destination
```

| Component | Purpose | Tools |
| :-- | :-- | :-- |
| **Extract** | Read from source | SQLAlchemy, pandas, APIs |
| **Transform** | Clean, aggregate, enrich | pandas, Spark, SQL |
| **Load** | Write to destination | SQLAlchemy, bulk insert, APIs |

### ETL Pipeline (Python)

```python
import pandas as pd
from sqlalchemy import create_engine
import requests

class ETLPipeline:
    def __init__(self, source_url, destination_db):
        self.source_url = source_url
        self.destination_db = destination_db
    
    def extract(self):
        """Extract data from source"""
        response = requests.get(self.source_url)
        data = response.json()
        return pd.DataFrame(data)
    
    def transform(self, df):
        """Transform data"""
        # Clean data
        df = df.dropna()
        
        # Transform columns
        df['email'] = df['email'].str.lower()
        df['name'] = df['name'].str.title()
        
        # Aggregate
        df['created_date'] = pd.to_datetime(df['created_at'])
        df['year'] = df['created_date'].dt.year
        
        return df
    
    def load(self, df):
        """Load data to destination"""
        engine = create_engine(self.destination_db)
        df.to_sql('users_cleaned', engine, if_exists='append', index=False)
    
    def run(self):
        """Run full ETL pipeline"""
        df_extracted = self.extract()
        df_transformed = self.transform(df_extracted)
        self.load(df_transformed)
        return df_transformed

# Usage
pipeline = ETLPipeline(
    source_url='https://api.example.com/users',
    destination_db='postgresql://user:pass@localhost/dbname'
)
result = pipeline.run()
print(f"Processed {len(result)} records")
```


### Airflow ETL Pipeline

```python
from airflow import DAG
from airflow.operators.python_operator import PythonOperator
from datetime import datetime

def extract_task():
    # Extract data
    return pd.read_json('https://api.example.com/data')

def transform_task(df):
    # Transform data
    df['cleaned'] = df['value'].fillna(0)
    return df

def load_task(df):
    # Load data
    df.to_sql('target_table', engine, if_exists='append')

dag = DAG(
    'etl_pipeline',
    start_date=datetime(2024, 1, 1),
    schedule_interval='daily'
)

extract = PythonOperator(
    task_id='extract',
    python_callable=extract_task,
    dag=dag
)

transform = PythonOperator(
    task_id='transform',
    python_callable=transform_task,
    dag=dag
)

load = PythonOperator(
    task_id='load',
    python_callable=load_task,
    dag=dag
)

extract >> transform >> load
```


### ETL Best Practices

```python
etl_best_practices = {
    "validation": "Validate data at each stage (schema, types, ranges)",
    "error_handling": "Log errors, retry failed tasks, alert on failures",
    "monitoring": "Track pipeline duration, record counts, data quality",
    "versioning": "Version ETL code, track data lineage",
    "testing": "Test with sample data, validate output",
    "parallelization": "Process data in parallel for large datasets",
    "incremental": "Load only new/changed data, not full refresh",
}
```


***

## Security Best Practices

Database security protects against unauthorized access and data breaches.

### Security Layers

| Layer | Protection | Implementation |
| :-- | :-- | :-- |
| **Network** | Prevent unauthorized access | Firewall, VPC, SSL/TLS |
| **Authentication** | Verify identity | Passwords, OAuth, MFA |
| **Authorization** | Control access | Roles, permissions, ACLs |
| **Encryption** | Protect data | TLS, AES-256, column encryption |
| **Audit** | Monitor activity | Logs, audit trails, alerts |

### PostgreSQL Security

```sql
-- Create role with limited permissions
CREATE ROLE app_user WITH PASSWORD 'secure_password';
GRANT SELECT ON users TO app_user;
GRANT INSERT, UPDATE ON orders TO app_user;

-- Enable SSL
ALTER SYSTEM SET ssl = on;
ALTER SYSTEM SET ssl_cert_file = '/etc/ssl/postgresql/server.crt';
ALTER SYSTEM SET ssl_key_file = '/etc/ssl/postgresql/server.key';

-- Row-level security
CREATE POLICY user_policy ON users
    FOR SELECT
    USING (user_id = current_setting('app.current_user_id'));

-- Audit logging
CREATE EXTENSION pgaudit;
ALTER SYSTEM SET pgaudit.log = 'all';
```


### MySQL Security

```sql
-- Create role with limited permissions
CREATE ROLE 'app_role';
GRANT SELECT ON users TO 'app_role';
GRANT INSERT, UPDATE ON orders TO 'app_role';
CREATE USER 'app_user' IDENTIFIED BY 'secure_password';
GRANT 'app_role' TO 'app_user';

-- Enable SSL
INSTALL SSL;
SET SSL_MODE = REQUIRED;

-- Audit logging
INSTALL PLUGIN audit_log;
SET audit_log_flush = ON;
```


### Security Checklist

```python
security_checklist = [
    "Use strong passwords (16+ characters, random)",
    "Enable MFA for all database access",
    "Use SSL/TLS for all connections",
    "Implement role-based access control (RBAC)",
    "Grant minimal permissions (principle of least privilege)",
    "Encrypt sensitive data (PII, financial)",
    "Enable audit logging for all queries",
    "Regular security audits and penetration testing",
    "Keep database software updated (patch management)",
    "Use network segmentation (VPC, firewalls)",
    "Implement IP whitelisting",
    "Rotate credentials regularly (30-90 days)",
    "Monitor for suspicious activity (anomaly detection)",
    "Backup encrypted and stored securely",
]
```


### Application Security

```python
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
import secrets

# Connection with SSL
engine = create_engine(
    "postgresql+psycopg2://user:pass@localhost/dbname",
    connect_args={
        "ssl": {
            "ca": "/etc/ssl/ca-cert.pem",
            "cert": "/etc/ssl/client-cert.pem",
            "key": "/etc/ssl/client-key.pem",
        }
    }
)

# Parameterized queries (prevent SQL injection)
def get_user(user_id):
    return db.execute(
        "SELECT * FROM users WHERE id = :user_id",
        {"user_id": user_id}
    )

# Never do this (SQL injection vulnerability)
def get_user_vulnerable(user_id):
    return db.execute(f"SELECT * FROM users WHERE id = {user_id}")
```


***

## Database Design for Scale

Designing databases that scale horizontally and vertically.

### Scaling Strategies

| Strategy | Description | When to Use |
| :-- | :-- | :-- |
| **Vertical Scaling** | Add more resources to single node | Small datasets, simple queries |
| **Horizontal Scaling** | Add more nodes (sharding) | Large datasets, high concurrency |
| **Read Replication** | Read from replicas | Read-heavy workloads |
| **Write Sharding** | Partition writes across nodes | High write volume |

### Scale Design Principles

```python
scale_principles = {
    "denormalization": "Reduce joins by storing related data together",
    "partitioning": "Split large tables by date, region, or category",
    "indexing": "Index all query columns, but avoid over-indexing",
    "caching": "Cache frequently accessed data at application level",
    "async_processing": "Use queues for non-critical operations",
    "batch_operations": "Batch inserts/updates to reduce transactions",
    "connection_pooling": "Pool connections to avoid overhead",
    "read_replicas": "Route reads to replicas, writes to primary",
}
```


### Schema Design for Scale

```sql
-- Denormalized schema (better for reads)
CREATE TABLE orders_denormalized (
    order_id BIGINT,
    user_id BIGINT,
    user_name VARCHAR(100),
    user_email VARCHAR(100),
    product_id BIGINT,
    product_name VARCHAR(100),
    quantity INT,
    amount DECIMAL(10, 2),
    created_at TIMESTAMP
);

-- Partitioned by date
CREATE TABLE orders_partitioned (
    order_id BIGINT,
    user_id BIGINT,
    product_id BIGINT,
    quantity INT,
    amount DECIMAL(10, 2),
    created_at TIMESTAMP
) PARTITION BY RANGE (YEAR(created_at));

-- Indexing strategy
CREATE INDEX idx_orders_user ON orders_partitioned (user_id);
CREATE INDEX idx_orders_date ON orders_partitioned (created_at);
CREATE INDEX idx_orders_composite ON orders_partitioned (user_id, created_at);
```


### Capacity Planning

```python
def calculate_capacity(
    requests_per_second,
    avg_query_size_bytes,
    retention_days,
    growth_rate
):
    """Calculate required storage and compute"""
    
    # Daily data volume
    daily_records = requests_per_second * 86400
    daily_bytes = daily_records * avg_query_size_bytes
    
    # Total storage (with growth)
    total_days = retention_days
    total_bytes = sum(
        daily_bytes * (1 + growth_rate) ** i
        for i in range(total_days)
    )
    
    # Required RAM (20% of data)
    required_ram = total_bytes * 0.2
    
    # Required CPU (queries per second / 100)
    required_cpu = requests_per_second / 100
    
    return {
        "storage_gb": total_bytes / 1024**3,
        "ram_gb": required_ram / 1024**3,
        "cpu_cores": required_cpu,
    }

# Example
capacity = calculate_capacity(
    requests_per_second=1000,
    avg_query_size_bytes=1000,
    retention_days=365,
    growth_rate=0.1
)
print(capacity)
```


***

## Real-World Architectures

Case studies of production database architectures.

### Architecture 1: E-Commerce Platform

```
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│   Web App   │ →    │  API Gateway │ →    │  Load Bal   │
└─────────────┘      └──────────────┘      └─────────────┘
                            │
           ┌────────────────┼────────────────┐
           ↓                ↓                ↓
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│  PostgreSQL │      │   Redis      │      │  MongoDB    │
│ (Orders)    │      │  (Cache)     │      │ (Products)  │
└─────────────┘      └──────────────┘      └─────────────┘
           │                │                │
           ↓                ↓                ↓
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│  Read Rep   │      │  Read Rep    │      │  Read Rep   │
└─────────────┘      └──────────────┘      └─────────────┘
```

**Key Decisions:**

- PostgreSQL for transactions (orders, payments)
- Redis for caching (session, product catalog)
- MongoDB for flexible product data
- Read replicas for scaling reads


### Architecture 2: Social Media Platform

```
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│   Mobile    │ →    │   CDN        │ →    │  API GW     │
└─────────────┘      └──────────────┘      └─────────────┘
                            │
           ┌────────────────┼────────────────┐
           ↓                ↓                ↓
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│  Cassandra  │      │  Kafka       │      │  Redis      │
│ (Posts)     │      │  (Events)    │      │ (Feeds)     │
└─────────────┘      └──────────────┘      └─────────────┘
           │               ```

