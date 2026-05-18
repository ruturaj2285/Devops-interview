# AWS Databases Complete Guide — Part 2
## Sections 5–8: AWS Services, Selection Guide, Architecture Examples, Operations

---

# SECTION 5: AWS DATABASE SERVICES (Complete Reference)

This section covers every major AWS database service in depth — what it is, how it works, when to use it, and how to operate it in production.

---

## 5.1 Amazon RDS (Relational Database Service)

### What is RDS?

RDS is a **managed relational database service**. AWS handles all the undifferentiated heavy lifting:
- OS patching
- Database software installation and patching
- Automated backups
- Storage provisioning
- Hardware replacement
- Multi-AZ failover

You still manage: schema design, queries, indexes, application connection strings.

### Supported Database Engines

| Engine | Best For | Version Notes |
|--------|----------|---------------|
| PostgreSQL | Modern apps, JSONB, full-text search | RDS supports up to PostgreSQL 16 |
| MySQL | Web apps, WordPress, Laravel apps | RDS supports up to MySQL 8.0 |
| MariaDB | MySQL-compatible alternative | Drop-in MySQL replacement |
| Oracle | Enterprise apps, legacy systems | Bring Your Own License or License Included |
| SQL Server | .NET apps, Microsoft stack | Express, Standard, Enterprise editions |
| Db2 | IBM enterprise workloads | IBM mainframe migration |

### RDS Architecture

```
Your Application
       |
       | (Connection via endpoint)
       |
  [RDS Endpoint]  mydb.xxxxxxx.us-east-1.rds.amazonaws.com:5432
       |
  +---------+
  | Primary |  ← Handles all reads and writes
  |  DB     |
  +---------+
       |
  Synchronous
  Replication
       |
  +---------+
  | Standby |  ← Multi-AZ: hot standby, no reads allowed
  |  DB     |  ← Different AZ (e.g., us-east-1b)
  +---------+
       |
  Async Replication
       |
  +---------+     +---------+
  | Read    |     | Read    |
  | Replica |     | Replica |
  | (AZ1)  |     | (AZ2)  |
  +---------+     +---------+
  ← Handles read traffic only
```

### Data Format
- Tables with rows and columns
- SQL queries (SELECT, INSERT, UPDATE, DELETE)
- Supports JSONB (PostgreSQL), JSON (MySQL)
- Foreign keys, joins, constraints, transactions

### RDS Instance Types

```
db.t4g.micro    →  2 vCPU,  1 GB RAM   (dev/test)
db.t4g.medium   →  2 vCPU,  4 GB RAM   (small apps)
db.m6g.large    →  2 vCPU,  8 GB RAM   (production)
db.m6g.xlarge   →  4 vCPU, 16 GB RAM   (medium workloads)
db.m6g.4xlarge  → 16 vCPU, 64 GB RAM   (large workloads)
db.r7g.2xlarge  →  8 vCPU, 64 GB RAM   (memory-intensive)
```

### Storage Types

| Storage | IOPS | Best For |
|---------|------|----------|
| gp2 (General Purpose SSD) | 3 IOPS/GB, burst 3000 | Dev/test, general workloads |
| gp3 (General Purpose SSD) | 3000 baseline, up to 16000 | Most production workloads |
| io1 / io2 (Provisioned IOPS) | Up to 64,000 IOPS | High-performance, latency-sensitive |
| Magnetic (deprecated) | Low | Do not use for new databases |

**Recommendation**: Always use gp3 or io2 for production. gp3 allows you to set IOPS independently of storage size.

### Multi-AZ — High Availability

- **Multi-AZ DB Instance**: One primary + one standby in different AZ
  - Standby is NOT readable (not a read replica — it's purely for HA)
  - Automatic failover in 60–120 seconds if primary fails
  - DNS endpoint automatically points to standby after failover
  - Use for production databases

- **Multi-AZ DB Cluster**: One primary + TWO readable standbys (RDS Optimized Reads)
  - PostgreSQL and MySQL only
  - Standbys ARE readable — better read performance + HA
  - Failover is faster (~35 seconds)

### Read Replicas — Scaling Reads

```
Primary DB
    |
    | Async replication (lag possible)
    |
Read Replica 1  ← read-only endpoint
Read Replica 2  ← read-only endpoint
Read Replica 3  ← in another region (Cross-Region Read Replica)
```

- Up to 15 read replicas per MySQL, PostgreSQL
- Use read replicas for: reporting queries, analytics, read-heavy applications
- Read replicas can be promoted to standalone primary (DR use case)
- Cross-region read replicas: disaster recovery across AWS regions

### Backup and Recovery

**Automated Backups:**
- Daily full snapshot + transaction logs throughout the day
- Retention: 1–35 days (0 = disabled)
- Point-in-time recovery (PITR): restore to any second within the retention window
- Stored in S3 (no extra charge for the free tier)

**Manual Snapshots:**
- You trigger these — they persist until you delete them
- Use before schema changes, major updates
- Can copy to another region for DR

**Restore process:**
```
Snapshot/Automated Backup
         |
         | Restore
         |
New RDS Instance (fresh endpoint, different DNS name)
         |
Update application connection string
```

Note: You CANNOT restore in-place. Restoring always creates a NEW RDS instance.

### RDS Encryption

- **At rest**: AWS KMS — enable at creation time (cannot enable after)
  - Encrypts: data, automated backups, read replicas, snapshots
  - Uses AES-256
- **In transit**: SSL/TLS enforced by parameter group (`rds.force_ssl = 1`)
- **Unencrypted to encrypted**: Snapshot → Copy with encryption → Restore

### RDS Authentication

1. **Username/Password** — traditional, store in Secrets Manager
2. **IAM Database Authentication** — no password needed
   - Generate temporary auth token using AWS IAM credentials
   - Token expires in 15 minutes
   - Only PostgreSQL and MySQL
   - Great for Lambda functions, ECS tasks, EC2

```python
# IAM auth example
import boto3
import psycopg2

client = boto3.client('rds')
token = client.generate_db_auth_token(
    DBHostname='mydb.xxx.us-east-1.rds.amazonaws.com',
    Port=5432,
    DBUsername='app_user',
    Region='us-east-1'
)

conn = psycopg2.connect(
    host='mydb.xxx.us-east-1.rds.amazonaws.com',
    database='mydb',
    user='app_user',
    password=token,  # use token as password
    sslmode='require'
)
```

3. **AWS Secrets Manager** — automatic rotation every 30/60/90 days

### RDS Monitoring

- **Amazon CloudWatch**: CPU, memory, storage, IOPS, connections, latency
- **Enhanced Monitoring**: OS-level metrics (per-process CPU, memory) — 1-second granularity
- **Performance Insights**: SQL-level visibility — which queries are slow, which are blocking
  - Shows DB load by SQL, wait events, users, hosts
  - 7 days free, extended retention for cost
- **RDS Events**: failover events, backup completion, parameter group changes
- **Slow Query Log**: Enable via parameter group → ship to CloudWatch Logs

### When to Choose RDS

✅ **Choose RDS when:**
- You need structured data with complex relationships
- ACID transactions are required
- Team knows SQL well
- You want managed HA without deep operational knowledge
- Standard SQL workloads: web apps, APIs, CMS systems

❌ **Do NOT choose RDS when:**
- You need massive horizontal scaling (millions of writes/second) → use Aurora or DynamoDB
- Serverless / no traffic periods → use Aurora Serverless v2
- Graph data → use Neptune
- Document-heavy flexible schema → consider DocumentDB
- Pure key-value with microsecond latency → use ElastiCache or DynamoDB

### Common Mistakes with RDS

1. **No Multi-AZ in production** — single AZ means 20+ minute downtime on hardware failure
2. **Wrong storage type** — using gp2 when gp3 gives better performance at same price
3. **No PITR enabled** — default retention is 7 days; extend to 30 for production
4. **Direct public access** — RDS should NEVER be in public subnet. Always private subnet + bastion host
5. **Hardcoded passwords** — use Secrets Manager rotation
6. **No Performance Insights** — you won't know which queries are killing your database
7. **Under-provisioned IOPS** — app performance degrades under load without proper IOPS

### RDS Pricing Components

```
1. Instance hours       = db.m6g.large × hours running
2. Storage (gp3)        = GB-month provisioned
3. IOPS (gp3)           = extra IOPS above 3000 baseline
4. Backup storage       = above 100% of DB storage
5. Data transfer        = data out to internet or cross-region
6. Multi-AZ             = 2× instance cost (primary + standby)
7. Read replicas        = separate instance cost per replica
```

---

## 5.2 Amazon Aurora

### What is Aurora?

Aurora is AWS's **custom-built relational database engine** — not just managed MySQL/PostgreSQL, but a completely re-architected database built from the ground up for the cloud.

Key innovation: **Storage and compute are separated.**

### Aurora Architecture

```
                    STORAGE LAYER (separate from compute)
                    =====================================
         +--------------------------------------------------+
         |   Distributed storage across 3 AZs, 6 copies     |
         |   of data — 2 copies per AZ                       |
         |   Auto-replication, auto-healing                  |
         +--------------------------------------------------+
                 ↑               ↑               ↑
         +----------+    +----------+    +----------+
         | Writer   |    | Reader   |    | Reader   |
         | Instance |    | Instance |    | Instance |
         | (1 only) |    | (up to   |    |          |
         +----------+    | 15)      |    +----------+
                         +----------+
```

- **Storage**: Automatically grows from 10GB to 128TB — no provisioning needed
- **6 copies of data** across 3 AZs — can lose 2 copies without write failure, 3 copies without read failure
- **Compute**: Writer (1) + Readers (0–15) — separate instances
- **Replication lag**: < 100ms for reads (much faster than RDS)

### Aurora vs RDS — Key Differences

| Feature | RDS PostgreSQL/MySQL | Aurora PostgreSQL/MySQL |
|---------|---------------------|------------------------|
| Availability | 99.95% (Multi-AZ) | 99.99% |
| Storage | Fixed provisioned | Auto-grows to 128TB |
| Failover time | 60–120 seconds | < 30 seconds |
| Read replicas | Up to 15 | Up to 15, much faster replication |
| Replication lag | Seconds | < 100ms |
| IOPS | Up to 64,000 | Up to 200,000+ |
| Compatibility | Standard MySQL/PostgreSQL | MySQL/PostgreSQL compatible (mostly) |
| Cost | Lower for small DBs | ~20% more per instance, but cheaper storage |
| Serverless | No | Yes (Aurora Serverless v2) |

### Aurora Endpoints

Aurora has multiple endpoint types:
```
1. Cluster Endpoint (Writer)   → mydb.cluster-xxx.us-east-1.rds.amazonaws.com
   → Always points to the current writer instance
   → Use for writes, DDL, admin operations

2. Reader Endpoint             → mydb.cluster-ro-xxx.us-east-1.rds.amazonaws.com
   → Load balances across all reader instances
   → Use for read-heavy queries

3. Instance Endpoint           → mydb-instance-1.xxx.us-east-1.rds.amazonaws.com
   → Points to a specific instance
   → Use when you need control over which instance handles a query

4. Custom Endpoint             → mydb.cluster-custom-xxx.us-east-1.rds.amazonaws.com
   → You define which instances are in the group
   → Use for routing specific queries to specific instances
```

### Aurora Serverless v2

Aurora Serverless v2 scales database capacity automatically:

```
Min: 0.5 ACU  →  Max: 128 ACU  (ACU = Aurora Capacity Unit = 2GB RAM + CPU)
```

**Scale-up**: Happens in seconds (fractions of an ACU at a time)
**Scale-down**: Happens gradually when load decreases

```
Traffic pattern:
00:00 - 06:00  → 0.5 ACU  (night, low traffic)
09:00 - 10:00  → 32 ACU   (morning peak)
12:00 - 13:00  → 64 ACU   (lunch peak)
18:00 - 22:00  → 16 ACU   (evening)
```

**Perfect for**: Variable workloads, dev/test environments, SaaS apps with unpredictable traffic

**Cost model**: Pay per ACU-second (no minimum, scales to zero for serverless v2 pause feature)

### Aurora Global Database

```
Primary Region (us-east-1)
[Writer] → [Storage]
               ↓
         Fast replication < 1 second
               ↓
Secondary Region (eu-west-1)
[Reader cluster] ← [Replicated Storage]

Secondary Region (ap-southeast-1)
[Reader cluster] ← [Replicated Storage]
```

- Reads served from local region (low latency for global apps)
- If primary region fails: promote secondary to primary in < 1 minute (RPO ≈ 1 second, RTO ≈ 1 minute)
- Used for: global applications, disaster recovery across regions

### Aurora Machine Learning Integration

Aurora can call ML services directly from SQL:

```sql
-- Sentiment analysis using Comprehend
SELECT user_id, review_text,
    aws_comprehend_detect_sentiment(review_text, 'en') AS sentiment
FROM product_reviews;

-- Fraud detection using SageMaker
SELECT transaction_id,
    aws_sagemaker_invoke_endpoint('fraud-model', transaction_data) AS fraud_score
FROM transactions
WHERE fraud_score > 0.8;
```

### Aurora Backtrack

Unique Aurora feature: **rewind the database without restoring from a snapshot.**

```
Timeline: --- [10:00 AM] --- [10:30 AM BUG] --- [11:00 AM current]

Normal restore: Take 30-60 minutes to restore snapshot
Aurora Backtrack: < 1 minute to backtrack to 10:25 AM
```

- Available for Aurora MySQL only
- Backtrack window: up to 72 hours
- Requires enabling at cluster creation time

### When to Choose Aurora

✅ **Choose Aurora when:**
- You need higher availability than standard RDS (99.99% SLA)
- Large databases (storage auto-scaling is valuable)
- High-throughput workloads (more IOPS than RDS can handle)
- Global applications (Aurora Global Database)
- Variable traffic (Aurora Serverless v2)
- You want MySQL or PostgreSQL compatibility with better performance

❌ **Do NOT choose Aurora when:**
- Small dev/test databases → RDS is cheaper
- You need Oracle or SQL Server → Aurora doesn't support them
- Strict PostgreSQL compatibility required → Aurora has minor behavioral differences
- Lowest cost is priority for tiny workloads → Aurora overhead isn't worth it

---

## 5.3 Amazon DynamoDB

### What is DynamoDB?

DynamoDB is AWS's **fully managed NoSQL key-value and document database**. It is:
- **Serverless**: No servers to manage, no capacity planning required (in On-Demand mode)
- **Horizontally scalable**: Handles millions of requests per second
- **Single-digit millisecond latency** at any scale
- **Multi-Region, Active-Active**: Global Tables

### DynamoDB Data Model

DynamoDB stores **items** (like rows) in **tables**:

```
Table: Orders
+--------------------+------------------+-----------------------------+
| PK (Partition Key) | SK (Sort Key)    | Attributes                  |
+--------------------+------------------+-----------------------------+
| USER#user_001      | ORDER#2024-01-01 | {status: "PAID",            |
|                    |                  |  total: 150.00,             |
|                    |                  |  items: [...]}              |
+--------------------+------------------+-----------------------------+
| USER#user_001      | ORDER#2024-01-15 | {status: "SHIPPED", ...}   |
+--------------------+------------------+-----------------------------+
| USER#user_002      | ORDER#2024-01-02 | {status: "PENDING", ...}   |
+--------------------+------------------+-----------------------------+
| PRODUCT#prod_001   | DETAILS          | {name: "Laptop",            |
|                    |                  |  price: 999.99, ...}        |
+--------------------+------------------+-----------------------------+
```

**Key concepts:**
- **Partition Key (PK)**: Determines which physical partition stores the item. Choose high-cardinality values.
- **Sort Key (SK)**: Optional. Combined with PK, forms the composite primary key. Enables range queries.
- **Attributes**: Schema-less — each item can have different attributes
- **Item**: One record — equivalent to a row (max 400KB per item)

### DynamoDB Access Patterns (Critical Concept)

Unlike relational databases where you design schema first and write queries later, in DynamoDB you **design schema around your access patterns**.

Before designing: list ALL access patterns:
```
1. Get user by user_id
2. Get all orders for a user
3. Get orders by status for a user
4. Get order details
5. Get all items in an order
6. Get product by product_id
```

Then design the table structure to serve these patterns efficiently.

### DynamoDB Indexes

**Local Secondary Index (LSI):**
- Same partition key, different sort key
- Must be created at table creation time
- Max 5 LSIs per table
- Shares throughput with base table

**Global Secondary Index (GSI):**
- Different partition key and/or sort key
- Can be added after table creation
- Has its own throughput capacity
- Max 20 GSIs per table

```
Base Table: PK=USER#id, SK=ORDER#date
GSI 1: PK=ORDER#status, SK=ORDER#date  → "Get all PENDING orders"
GSI 2: PK=PRODUCT#id, SK=ORDER#date   → "Get all orders for a product"
```

### DynamoDB Capacity Modes

**On-Demand Mode:**
- Pay per request (per RCU/WCU used)
- No capacity planning needed
- Can handle any traffic volume, scales instantly
- Higher cost per request but no waste

```
RCU (Read Capacity Unit):  1 strongly consistent read of up to 4KB/second
                           2 eventually consistent reads of up to 4KB/second
WCU (Write Capacity Unit): 1 write of up to 1KB/second
```

**Provisioned Mode (with Auto Scaling):**
- You set minimum and maximum RCU/WCU
- Auto Scaling adjusts between min/max based on utilization
- Cost-effective for predictable, steady traffic
- Lower cost per request than On-Demand

**When to use each:**
| Mode | Use When |
|------|---------|
| On-Demand | New applications, unpredictable traffic, spiky workloads |
| Provisioned + Auto Scaling | Steady traffic, cost optimization at scale |

### DynamoDB Streams

DynamoDB Streams capture item-level changes in real time:

```
DynamoDB Table
     |
     | (every insert/update/delete)
     |
DynamoDB Stream
     |
     | (trigger)
     |
Lambda Function
     |
     ├── Update ElastiCache cache
     ├── Send notification via SNS
     ├── Write to S3 for analytics
     └── Replicate to another service
```

Stream record types:
- `NEW_IMAGE`: Item after the change
- `OLD_IMAGE`: Item before the change
- `NEW_AND_OLD_IMAGES`: Both
- `KEYS_ONLY`: Only primary key values

### DynamoDB Global Tables

```
us-east-1 Table  ←→  eu-west-1 Table  ←→  ap-southeast-1 Table
     ↕                    ↕                      ↕
 Active-Active: reads AND writes in any region
 Data automatically replicated with < 1 second latency
```

- Multi-region, multi-active (any region can handle writes)
- Last-writer-wins conflict resolution
- Use for: global applications, disaster recovery, data sovereignty

### DynamoDB Transactions

DynamoDB supports ACID transactions across multiple items and tables:

```python
dynamodb = boto3.client('dynamodb')

# Atomic transfer: deduct from account A, credit to account B
response = dynamodb.transact_write(
    TransactItems=[
        {
            'Update': {
                'TableName': 'Accounts',
                'Key': {'account_id': {'S': 'A123'}},
                'UpdateExpression': 'SET balance = balance - :amount',
                'ConditionExpression': 'balance >= :amount',
                'ExpressionAttributeValues': {':amount': {'N': '100'}}
            }
        },
        {
            'Update': {
                'TableName': 'Accounts',
                'Key': {'account_id': {'S': 'B456'}},
                'UpdateExpression': 'SET balance = balance + :amount',
                'ExpressionAttributeValues': {':amount': {'N': '100'}}
            }
        }
    ]
)
```

- `TransactWriteItems`: Up to 100 items, atomically
- `TransactGetItems`: Strongly consistent reads across multiple items
- 2× WCU cost compared to non-transactional writes

### DynamoDB TTL (Time to Live)

Automatically delete items after a set expiration time:

```python
import time

# Set TTL to 24 hours from now
ttl_timestamp = int(time.time()) + (24 * 60 * 60)

table.put_item(Item={
    'session_id': 'abc123',
    'user_id': 'user_001',
    'data': '...',
    'ttl': ttl_timestamp  # DynamoDB will delete this item after this timestamp
})
```

Use cases: session storage, temporary data, OTP codes, cache-like patterns

### DAX — DynamoDB Accelerator

DAX is an **in-memory cache** specifically for DynamoDB:

```
Application
     |
     v
   [DAX Cluster]  ← Microsecond latency for cached reads
     |
     v
[DynamoDB Table]  ← Single-digit ms latency
```

- Read latency: microseconds (from cache) vs milliseconds (from DynamoDB)
- Write-through cache: writes go to DynamoDB first, then update cache
- Transparent to application — same DynamoDB API
- Use when: read-heavy workloads, latency below 1ms required

### When to Choose DynamoDB

✅ **Choose DynamoDB when:**
- Key-value or simple document access patterns
- Massive scale: millions of operations per second
- Single-digit millisecond latency required
- Serverless architecture (Lambda + DynamoDB is a natural pair)
- Session management, user profiles, shopping carts
- IoT data ingestion
- Gaming leaderboards, real-time bidding
- Access patterns are well-defined and limited in number

❌ **Do NOT choose DynamoDB when:**
- Complex relationships and joins needed → use RDS/Aurora
- Ad-hoc querying, analytics → use Redshift or Athena
- You don't know your access patterns yet → design with relational first
- Full-text search required → use OpenSearch
- Graph traversal → use Neptune

### DynamoDB Common Mistakes

1. **Hot partition**: Using low-cardinality partition keys (e.g., `status` = PENDING/PAID/CANCELLED) — all traffic goes to 3 partitions. Use high-cardinality keys like user_id.
2. **Scan instead of Query**: `Scan` reads entire table — expensive. Always design for `Query` using PK + SK.
3. **Not using composite keys**: Missing the power of sort key range queries.
4. **One table per entity** (anti-pattern for DynamoDB): Instead, use **Single Table Design** — one table holds all entities with proper PK/SK patterns.
5. **Storing large items**: DynamoDB max is 400KB per item. Store large payloads in S3, store the S3 key in DynamoDB.

---

## 5.4 Amazon DocumentDB

### What is DocumentDB?

DocumentDB is AWS's **managed document database**, compatible with MongoDB API. It stores data as **JSON documents**.

```
Document (JSON format):
{
  "_id": "prod_001",
  "name": "Gaming Laptop",
  "price": 1299.99,
  "specs": {
    "processor": "Intel i9",
    "ram": "32GB",
    "storage": "1TB SSD"
  },
  "tags": ["gaming", "laptop", "high-performance"],
  "reviews": [
    {"user": "john", "rating": 5, "comment": "Excellent!"},
    {"user": "jane", "rating": 4, "comment": "Great value"}
  ]
}
```

### DocumentDB vs MongoDB

| Feature | DocumentDB | MongoDB Atlas |
|---------|-----------|---------------|
| API compatibility | MongoDB 3.6, 4.0 compatible | Full MongoDB |
| Management | Fully managed AWS service | Managed on AWS/GCP/Azure |
| Storage engine | Custom AWS storage layer | WiredTiger |
| Aggregation pipeline | Most operations | Complete |
| Transactions | Multi-document (v4.0 API) | Full ACID |
| Operators | Most common | All |
| Cost | AWS pricing | MongoDB Atlas pricing |

**Important**: DocumentDB is NOT a direct clone of MongoDB. It implements the MongoDB API but with a different underlying storage engine. Some advanced MongoDB features may not work.

### DocumentDB Architecture

```
            DocumentDB Cluster
            ==================
     [Primary Instance]   [Reader Instance × n]
            |
     [Cluster Storage Volume]
     Aurora-like shared storage: 3 AZs, 6 copies
     Auto-grows to 64TB
```

- Same storage architecture as Aurora
- Up to 15 read replicas
- Automatic failover < 30 seconds
- Multi-AZ by default

### When to Choose DocumentDB

✅ **Choose DocumentDB when:**
- Already using MongoDB and want to migrate to managed AWS service
- Flexible document schema (product catalogs, user profiles, content management)
- Hierarchical/nested data structures
- You want MongoDB API without managing MongoDB servers

❌ **Do NOT choose DocumentDB when:**
- You need full MongoDB compatibility → use MongoDB Atlas
- Real-time analytics → use Redshift
- Simple key-value → use DynamoDB (cheaper, more scalable)
- Graph traversal → use Neptune

---

## 5.5 Amazon Keyspaces (for Apache Cassandra)

### What is Keyspaces?

Keyspaces is a **managed Cassandra-compatible database**. It uses the Apache Cassandra Query Language (CQL) but runs on AWS's serverless infrastructure.

### Cassandra Data Model

```
Keyspace (like a database schema):
  └── Table: iot_sensor_data
      ├── Partition Key: device_id
      ├── Clustering Key: timestamp
      └── Columns: temperature, humidity, pressure, location

Example row:
device_id="sensor_001" | timestamp=2024-01-01 10:00:00 | temp=22.5 | humidity=65
device_id="sensor_001" | timestamp=2024-01-01 10:01:00 | temp=22.7 | humidity=64
device_id="sensor_001" | timestamp=2024-01-01 10:02:00 | temp=22.4 | humidity=66
```

### Why Cassandra/Keyspaces?

- **Write-optimized**: Extremely fast writes (append-only storage)
- **Wide-column**: Each row can have millions of columns
- **Time-series friendly**: Natural partition key (device) + sort key (timestamp)
- **Multi-region**: Native multi-datacenter design

### When to Choose Keyspaces

✅ **Choose Keyspaces when:**
- Already using Apache Cassandra and want managed service
- IoT sensor data — massive write volumes, time-series queries
- Messaging systems with high write throughput
- Audit logs, event logs

❌ **Do NOT choose Keyspaces when:**
- No Cassandra experience — learning curve is steep
- Need complex queries / ad-hoc analytics
- Simple workloads → DynamoDB is simpler to manage

---

## 5.6 Amazon ElastiCache

### What is ElastiCache?

ElastiCache is a **managed in-memory caching service**. It runs either Redis or Memcached as managed, fully operated clusters.

**Why caching?**: Reading from a database takes 1–100ms. Reading from an in-memory cache takes < 1ms.

```
Without Cache:
User Request → API → Database → 50ms response

With Cache:
User Request → API → Cache (HIT)  → 0.3ms response
User Request → API → Cache (MISS) → Database → Cache UPDATE → 50ms response
                                    (next request will be cache hit)
```

### ElastiCache Redis

Redis is a **multi-purpose in-memory data structure store** — far more than just a cache.

**Data structures Redis supports:**
```
String:       SET user:1:name "John"     GET user:1:name
Hash:         HSET user:1 name "John" age 30
List:         LPUSH queue job1 job2      RPOP queue
Set:          SADD active_users user1    SMEMBERS active_users
Sorted Set:   ZADD leaderboard 1500 "alice"   ZRANGE leaderboard 0 9 WITHSCORES
Bitmap:       SETBIT daily_active 1001 1
HyperLogLog:  PFADD unique_visitors user1 user2
Streams:      XADD events * event_type "click" user_id "u1"
Pub/Sub:      SUBSCRIBE channel1
```

**Common Redis use cases:**
1. **Session storage**: User sessions (TTL-based expiry)
2. **API response caching**: Cache JSON responses
3. **Rate limiting**: Sliding window counters
4. **Leaderboards**: Sorted sets for real-time rankings
5. **Distributed locking**: SETNX for mutex across multiple servers
6. **Job queue**: List-based task queue (or use Redis Streams)
7. **Real-time analytics**: HyperLogLog for unique counts
8. **Pub/Sub messaging**: Simple message broker

### ElastiCache Redis Architecture

**Cluster Mode Disabled (Replication Group):**
```
          [Primary Node]
               |
        Async replication
               |
    +----------+----------+
    |                     |
[Replica 1]         [Replica 2]
(reads only)        (reads only)
```

- 1 primary (reads + writes) + up to 5 read replicas
- Automatic failover: if primary fails, replica is promoted
- All data fits in ONE node (all cache is one shard)
- Use for: workloads where all data fits in one node's memory

**Cluster Mode Enabled (Sharded Cluster):**
```
Shard 1:  [Primary] + [Replica] — Keyspace 0 to 5461
Shard 2:  [Primary] + [Replica] — Keyspace 5462 to 10922
Shard 3:  [Primary] + [Replica] — Keyspace 10923 to 16383
```

- Data distributed across multiple shards (16,384 hash slots)
- Can scale horizontally — add more shards
- Each shard has its own primary + replicas
- Use for: large datasets that don't fit in a single node

### ElastiCache Memcached

Memcached is a **simpler, pure caching** solution:
- Multi-threaded (Redis is single-threaded per core — Memcached scales better on multi-core)
- No persistence (pure cache, lost on restart)
- No replication, no HA
- Simple key-value only (no advanced data structures)

**When to choose Memcached over Redis:**
- Pure caching only (no queues, sessions, or pub/sub needed)
- You need multi-threaded cache
- Simplest possible setup

**In practice**: Redis is almost always the better choice due to its features.

### ElastiCache for Redis vs MemoryDB for Redis

| Feature | ElastiCache for Redis | MemoryDB for Redis |
|---------|----------------------|---------------------|
| Persistence | Optional (Append-Only File, RDB) | Full durability (like a real database) |
| Data durability | Cache — data can be lost | Database — durable across restarts |
| Purpose | Speed up database reads | Primary database with redis API |
| Consistency | Eventual (async replication) | Strong consistency |
| Recovery | Re-populate from source DB | Full recovery from WAL |
| Cost | Lower | Higher |

---

## 5.7 Amazon MemoryDB for Redis

### What is MemoryDB?

MemoryDB is a **durable, in-memory database** that uses the Redis API. Unlike ElastiCache (which is a cache), MemoryDB is designed to be a **primary database** — data is durably stored in a distributed transaction log.

```
Architecture:
[Redis API] → [In-Memory Layer] → [Distributed Transaction Log (Multi-AZ)]
                                          |
                                  Durable persistence
                                  Even if all nodes fail,
                                  data can be recovered
```

**When to use MemoryDB instead of ElastiCache:**
- You want Redis as your primary datastore (not just a cache)
- Data must survive node failures without re-population from another database
- You need strong consistency (not just eventual)
- Low latency primary database for gaming, fintech microservices

---

## 5.8 Amazon Neptune

### What is Neptune?

Neptune is AWS's **managed graph database**. It stores and queries highly connected data where **relationships are as important as the data itself**.

### Graph Data Model

```
                    [FOLLOWS]
Alice ─────────────────────────────► Bob
  │                                   │
  │ [LIKES]                  [LIKES]  │
  └──────────► Post_123 ◄────────────┘
                  │
                  │ [TAGGED_WITH]
                  ▼
              Tag: "AWS"
```

Entities = **Nodes** (vertices)
Relationships = **Edges**
Both nodes and edges can have **properties**

### Neptune Query Languages

**Gremlin** (traversal language):
```groovy
// Find all friends of Alice who also follow Bob
g.V().has('name', 'Alice')
 .out('FOLLOWS')       // Alice's friends
 .where(out('FOLLOWS').has('name', 'Bob'))  // who also follow Bob
 .values('name')
```

**SPARQL** (for RDF/knowledge graphs):
```sparql
SELECT ?person WHERE {
  ?person foaf:knows :Alice .
  ?person foaf:knows :Bob .
}
```

**openCypher** (Neo4j-compatible):
```cypher
MATCH (alice:Person {name: 'Alice'})-[:FOLLOWS]->(friend)-[:FOLLOWS]->(:Person {name: 'Bob'})
RETURN friend.name
```

### Neptune Use Cases

1. **Social networks**: Friend recommendations, influence analysis
2. **Fraud detection**: Detect patterns in transaction networks (shared accounts, devices, IPs)
3. **Knowledge graphs**: Wikipedia-style entity relationships
4. **Recommendation engines**: Collaborative filtering
5. **Network topology**: IT infrastructure dependencies
6. **Drug discovery**: Molecular relationship modeling
7. **Identity graphs**: Linking customer identities across channels

### When to Choose Neptune

✅ **Choose Neptune when:**
- Data has complex many-to-many relationships
- Queries traverse relationships (find friends of friends of friends)
- Graph traversal would require many JOINs in relational DB
- Fraud detection, recommendation, social network features

❌ **Do NOT choose Neptune when:**
- Simple CRUD operations → use RDS
- Just need to store JSON with some relationships → use DynamoDB
- No graph traversal needed → Neptune overhead not worth it

---

## 5.9 Amazon Timestream

### What is Timestream?

Timestream is AWS's **managed time-series database** — purpose-built for data that is collected at regular time intervals.

### Time-Series Data Model

```
Metric: server_cpu_usage

timestamp            | instance_id  | region    | value
---------------------|--------------|-----------|-------
2024-01-01 10:00:00  | i-0abc123    | us-east-1 | 72.5
2024-01-01 10:01:00  | i-0abc123    | us-east-1 | 74.1
2024-01-01 10:01:00  | i-0def456    | us-east-1 | 45.2
2024-01-01 10:02:00  | i-0abc123    | us-east-1 | 71.8
```

- **Dimensions**: Metadata that describes the series (instance_id, region)
- **Measures**: The numeric value being tracked (cpu_usage = 72.5)
- **Timestamp**: When the measurement was taken

### Timestream Storage Tiers

```
Recent data (hot):
  In-memory store (< few hours to days)
  Fast queries, higher cost

Historical data (cold):
  Magnetic store (weeks to years)
  Slow queries, much lower cost

Automatic migration: data moves from memory → magnetic based on retention policy
```

### Timestream SQL

Timestream supports a SQL-like query language with built-in time-series functions:

```sql
-- Get 5-minute average CPU usage per instance for last hour
SELECT instance_id,
       bin(time, 5m) AS time_bin,
       AVG(measure_value::double) AS avg_cpu
FROM "my-db"."server_metrics"
WHERE measure_name = 'cpu_usage'
  AND time BETWEEN ago(1h) AND now()
GROUP BY instance_id, bin(time, 5m)
ORDER BY instance_id, time_bin

-- Interpolate missing values
SELECT instance_id, INTERPOLATE_LINEAR(CREATE_TIME_SERIES(time, measure_value::double), SEQUENCE(min(time), max(time), 1m)) AS interpolated
FROM "my-db"."server_metrics"
WHERE measure_name = 'cpu_usage'
GROUP BY instance_id
```

### When to Choose Timestream

✅ **Choose Timestream when:**
- Infrastructure metrics (CPU, memory, disk, network)
- IoT sensor data (temperature, pressure, flow rate)
- Application performance metrics
- Financial tick data
- Data arrives as time-stamped events at high volume

❌ **Do NOT choose Timestream when:**
- Relational data with complex joins → use RDS
- Document storage → use DocumentDB
- General-purpose NoSQL → use DynamoDB

---

## 5.10 Amazon Redshift

### What is Redshift?

Redshift is AWS's **managed data warehouse** — built for **analytics (OLAP)** on very large datasets (terabytes to petabytes).

### Redshift Architecture

```
Leader Node:
- Receives queries
- Develops execution plan
- Distributes work to compute nodes
- Assembles results

Compute Nodes (1 to 128):
- Store data (columnar format)
- Execute query fragments in parallel
- Each compute node has its own CPU, memory, storage

     [Leader Node]
          |
    +-----+-----+
    |     |     |
[CN1] [CN2] [CN3]
```

### Why Columnar Storage?

Traditional row-based (OLTP):
```
Row 1: [user_id=1, name="John", email="j@x.com", age=30, city="NYC"]
Row 2: [user_id=2, name="Jane", email="ja@x.com", age=25, city="LA"]
```
Good for: reading/writing specific rows (individual records)

Columnar (OLAP/Redshift):
```
Column: user_id  → [1, 2, 3, 4, ...]
Column: name     → ["John", "Jane", "Bob", ...]
Column: age      → [30, 25, 35, ...]
Column: city     → ["NYC", "LA", "NYC", ...]
```
Good for: reading specific columns across many rows (analytics: `SELECT AVG(age) WHERE city = 'NYC'`)

**Compression**: Columnar data compresses extremely well (e.g., age column values are similar)

### Redshift Distribution Styles

How data is distributed across compute nodes:

| Style | When | How |
|-------|------|-----|
| AUTO | Default — Redshift chooses | Based on table size |
| EVEN | Equal size tables | Round-robin across nodes |
| KEY | JOIN-heavy queries | Rows with same distribution key on same node |
| ALL | Small dimension tables | Copy entire table to each node |

### Redshift Sort Keys

Sort keys define physical sort order on disk — dramatically speeds up range queries:

```sql
-- Compound sort key — good for: WHERE order_date = 'X' AND status = 'Y'
CREATE TABLE orders (
    order_id INT,
    order_date DATE,
    status VARCHAR(20),
    amount DECIMAL
) SORTKEY (order_date, status);

-- Interleaved sort key — equally fast on each column
CREATE TABLE orders (
    ...
) INTERLEAVED SORTKEY (order_date, status, region);
```

### Redshift Spectrum

Query data directly in S3 without loading it into Redshift:

```sql
-- Query S3 data lake alongside Redshift tables
SELECT r.customer_id, r.revenue, s3.behavior_score
FROM redshift_customers r
JOIN spectrum.s3_behavior_data s3 ON r.customer_id = s3.customer_id
WHERE r.region = 'us-east-1';
```

- Great for hot/cold data split: recent data in Redshift, historical in S3
- Use with AWS Glue Data Catalog for schema management

### Redshift Serverless

Redshift Serverless automatically manages capacity:
- Pay per query duration (RPU-seconds: Redshift Processing Units)
- No cluster management
- Scale to zero when idle
- Good for: intermittent analytics workloads, BI dashboards

### When to Choose Redshift

✅ **Choose Redshift when:**
- Analytics and reporting on large datasets (100GB to petabytes)
- BI tools: Tableau, QuickSight, Power BI, Looker
- Historical data aggregation
- Complex multi-table JOINs across large datasets
- ETL workloads: loading from S3, joining, aggregating

❌ **Do NOT choose Redshift when:**
- OLTP (user-facing application database) → use RDS/Aurora
- Real-time single-record lookups → use DynamoDB
- Real-time streaming analytics → use Kinesis + Athena
- Small datasets (< 100GB) → use Athena (query S3 directly, no cluster needed)

---

## 5.11 Amazon OpenSearch Service

### What is OpenSearch?

OpenSearch is AWS's managed **search and analytics engine** — a fork of Elasticsearch. It is:
- Full-text search engine
- Log analytics platform
- Real-time analytics on streaming data

### OpenSearch Data Model

OpenSearch stores data as **JSON documents** in **indexes** (like tables):

```json
// Index: products
{
  "_id": "prod_001",
  "_index": "products",
  "_source": {
    "name": "Gaming Laptop Pro",
    "description": "High-performance laptop for gaming and 3D rendering",
    "tags": ["gaming", "laptop", "RTX-4090"],
    "price": 2499.99,
    "brand": "TechBrand",
    "created_at": "2024-01-01T10:00:00Z"
  }
}
```

### OpenSearch Query

```json
// Full-text search: find products matching "gaming laptop"
POST /products/_search
{
  "query": {
    "multi_match": {
      "query": "gaming laptop",
      "fields": ["name^3", "description", "tags"],
      "fuzziness": "AUTO"
    }
  },
  "aggs": {
    "price_ranges": {
      "range": {
        "field": "price",
        "ranges": [
          {"to": 500},
          {"from": 500, "to": 1500},
          {"from": 1500}
        ]
      }
    }
  }
}
```

### OpenSearch Use Cases

1. **Full-text search**: Search across product names, descriptions, documents
2. **Log analytics**: Ship application logs (with Fluent Bit/Logstash) → analyze/search
3. **Security analytics**: SIEM (security information and event management)
4. **E-commerce search**: Fuzzy search, relevance ranking, faceted navigation
5. **APM (Application Performance Monitoring)**: Trace and span analysis

### OpenSearch Cluster Architecture

```
[OpenSearch Cluster]

Master Nodes (dedicated): Cluster management, index creation
  - Recommended: 3 dedicated master nodes for production

Data Nodes: Store data, execute queries
  - Add more for capacity and throughput

UltraWarm Nodes: Cheaper warm storage for older data (S3-backed)

Cold Storage: Move indices to S3 (read-only, very cheap)

Hot:        Last 7 days  → data nodes (fast SSD)
Warm:       7-90 days    → UltraWarm nodes (cheaper)
Cold:       90+ days     → Cold storage in S3 (cheapest)
```

### OpenSearch vs CloudWatch Logs

| Feature | OpenSearch | CloudWatch Logs |
|---------|-----------|-----------------|
| Full-text search | Excellent | Basic filter patterns |
| Query language | Full Lucene/OpenSearch DSL | CloudWatch Insights (limited) |
| Analytics | Kibana/OpenSearch Dashboards | CloudWatch dashboards |
| Real-time dashboards | Yes | Yes |
| Cost at scale | Lower for high volume | Higher for high log volume |
| Management complexity | Higher | Lower (fully managed) |

**Common pattern**: CloudWatch Logs → Lambda → OpenSearch (for rich search + analytics)

---

## 5.12 Amazon RDS Proxy

### What is RDS Proxy?

RDS Proxy is a **managed database proxy** that sits between your application and RDS/Aurora:

```
Lambda Functions (thousands)
         |
    [RDS Proxy]  ← Manages a pool of 10-20 real connections
         |
    [RDS/Aurora] ← Handles only the pooled connections
```

**Problem it solves**: Lambda functions, serverless workloads, and microservices can create thousands of new database connections simultaneously. RDS can handle a limited number of connections (e.g., db.m6g.large PostgreSQL handles ~570 max connections). Without a proxy, connection exhaustion crashes your database.

**Benefits:**
- Connection pooling (fewer connections to actual DB)
- Failover time reduced by 66% (proxy holds connections during failover)
- IAM authentication
- Secrets Manager integration

**When to use**: Lambda + RDS, ECS + RDS, microservices with many instances

---

## 5.13 AWS Database Migration Service (DMS)

### What is DMS?

DMS is a managed service for **migrating databases** to AWS:

```
Source DB                    DMS                    Target DB
(On-prem MySQL)  →  [Replication Instance]  →  (RDS PostgreSQL)
                    Full Load + CDC
                    (Change Data Capture)
```

**Migration types:**
- **Homogeneous**: MySQL → RDS MySQL (same engine, simple)
- **Heterogeneous**: Oracle → PostgreSQL (different engines, needs Schema Conversion Tool)

**Migration modes:**
- **Full load**: Bulk copy existing data (one-time)
- **Full load + CDC**: Bulk copy + continuously replicate changes during migration (near-zero downtime)
- **CDC only**: Only replicate ongoing changes (already migrated base data)

**Schema Conversion Tool (SCT):**
- Converts schema and code between different database engines
- Converts: Oracle PL/SQL → PostgreSQL, SQL Server T-SQL → PostgreSQL
- Shows "conversion difficulty" for each object

---

## SECTION 6: AWS DATABASE SELECTION GUIDE

### Quick Decision Table

| Your Requirement | Best AWS Service | Why |
|-----------------|-----------------|-----|
| Traditional web app (users, orders, products) | RDS PostgreSQL or Aurora PostgreSQL | ACID, SQL, relations |
| High-traffic OLTP at scale | Aurora (Serverless v2 or standard) | Better than RDS at scale |
| Massive scale NoSQL (millions of ops/sec) | DynamoDB | Serverless, auto-scale |
| Session management, caching | ElastiCache Redis | Sub-millisecond reads |
| Rate limiting, real-time counters | ElastiCache Redis | Atomic operations |
| MongoDB migration | DocumentDB | MongoDB API compatible |
| Full-text product search | OpenSearch Service | Full-text, fuzzy, facets |
| Log analytics, SIEM | OpenSearch Service | Lucene search on logs |
| IoT sensor data | Timestream or DynamoDB | Time-series optimized |
| Analytics / BI on large data | Redshift | Columnar, MPP |
| Social network, fraud detection | Neptune | Graph traversal |
| Apache Cassandra migration | Keyspaces | CQL compatible |
| Redis as primary database | MemoryDB for Redis | Durable Redis |
| Multi-region active-active | DynamoDB Global Tables | Built-in multi-region |
| Global relational database | Aurora Global Database | Low-latency global reads |
| Serverless, pay-per-query analytics | Athena (S3) | No cluster, SQL on S3 |

### Detailed Decision Flowchart

```
START: What type of data and queries?
       |
       +-- Structured data + complex JOINs + ACID?
       |         |
       |         +-- High traffic, large scale?
       |         |         → Aurora (Serverless v2 for variable load)
       |         |
       |         +-- Moderate scale, standard workload?
       |                   → RDS (PostgreSQL recommended)
       |
       +-- Key-value or simple document + massive scale?
       |         → DynamoDB (serverless, auto-scale)
       |
       +-- Full-text search + analytics on documents?
       |         → OpenSearch Service
       |
       +-- Analytics/BI on large historical datasets?
       |         → Redshift (or Athena for S3 data lake)
       |
       +-- Highly connected graph data?
       |         → Neptune
       |
       +-- Caching to speed up database?
       |         → ElastiCache Redis
       |
       +-- Time-series IoT or metrics data?
       |         → Timestream (or DynamoDB with time-based SK)
       |
       +-- MongoDB documents, flexible schema?
       |         → DocumentDB (or DynamoDB if key-value is enough)
       |
       +-- Redis as primary database (durable)?
                 → MemoryDB for Redis
```

### By Workload Pattern

**E-commerce Platform:**
```
Products catalog:        RDS PostgreSQL (+ read replicas for product pages)
                         or DynamoDB (if product data is simple key-value)
Shopping cart:           ElastiCache Redis (fast, TTL-based)
Orders / Payments:       Aurora PostgreSQL (ACID transactions critical)
Search:                  OpenSearch Service (fuzzy search, filters)
Analytics/reporting:     Redshift (load from RDS via DMS or S3)
Sessions:                ElastiCache Redis
Recommendations:         Neptune (graph: "users who bought X also bought Y")
```

**Fintech Application:**
```
Accounts/transactions:   Aurora PostgreSQL Multi-AZ (ACID, HA)
Fraud detection:         Neptune (graph patterns)
Rate limits/OTP:         ElastiCache Redis (atomic ops, TTL)
Audit logs:              OpenSearch (immutable, searchable)
Analytics:               Redshift
```

**IoT Platform:**
```
Device data ingestion:   Timestream or DynamoDB
Device state:            DynamoDB (current state per device)
Analytics:               Timestream SQL or Redshift Spectrum
Alerts:                  CloudWatch Alarms on Timestream metrics
```

---

# SECTION 7: PRACTICAL ARCHITECTURE EXAMPLES

## 7.1 Scalable E-commerce Backend

```
                            USER REQUEST
                                 |
                           [CloudFront CDN]
                                 |
                     [Application Load Balancer]
                                 |
                  +------+-------+-------+------+
                  |                             |
          [ECS/EKS Services]           [Lambda Functions]
                  |                             |
      +-----------+----------+         +--------+--------+
      |           |          |         |                 |
  [Product    [Order      [User      [Search           [Session
   Service]    Service]   Service]   Service]          Service]
      |           |          |         |                 |
      |           |          |         |                 |
  [RDS PG]  [Aurora PG]  [RDS PG]  [OpenSearch]   [ElastiCache]
  [+Read    [Multi-AZ]   [+Read    [for product     [Redis for
   Replica]              Replica]   search]          sessions]
      |           |
      |     [RDS Proxy]
      |           |
      |    [Aurora PG]
      |
  [ElastiCache Redis]  ← Cache frequently read product data
      |
      +--- Cache hit?  → Return cached data (< 1ms)
      +--- Cache miss? → Read from RDS → Update cache
```

**Key Design Decisions:**
1. Separate RDS instances per microservice (database-per-service pattern)
2. RDS Proxy for Order Service (handles connection spikes from Lambda/ECS)
3. ElastiCache Redis for product catalog caching (reduces DB read load by 80%)
4. OpenSearch for search (full-text search, not suited for RDS)
5. Aurora for orders (higher availability + faster failover for critical path)

---

## 7.2 Multi-Layer Caching Architecture

```
Client Request: GET /api/products/123
       |
  [CloudFront]  ← CDN cache (5 min TTL)
       |
       | Cache miss
       v
  [API Gateway / ALB]
       |
  [Application Server]
       |
  [ElastiCache Redis]  ← Application cache (15 min TTL)
  Key: "product:123"
       |
       | Cache miss
       v
  [RDS PostgreSQL]  ← Source of truth
       |
       | Query result
       v
  [Application Server]
       | → Update Redis cache
       | → Return response (also cached by CloudFront)
```

**Cache Invalidation Strategy:**
```
When product is updated:
  1. UPDATE products SET price = 99.99 WHERE product_id = 123 (RDS)
  2. DEL product:123 (Redis — invalidate cache)
  3. CloudFront invalidation: /api/products/123 (optional — TTL expiry is usually enough)
```

---

## 7.3 Event-Driven Database Architecture

```
User Action: Place Order
       |
  [Order Service]
       |
  INSERT into Aurora (orders table)  ← Transactional write
       |
       | DynamoDB Stream / CDC
       v
  [Lambda Function]  ← Triggered by database change
       |
  +----+----+----+
  |         |    |
[Update  [Send  [Update
 Cache]   Email]  Analytics]
  |
[ElastiCache]

Also:
Aurora → DMS → S3 → Glue → Redshift  (async ETL for analytics)
```

---

## 7.4 High Availability RDS Architecture

```
REGION: us-east-1
  |
  +-- AZ: us-east-1a
  |       |
  |   [Primary RDS Instance]
  |   db.m6g.2xlarge, gp3, 500GB
  |       |
  |       | Writes: UPDATE, INSERT, DDL
  |       |
  +-- AZ: us-east-1b
  |       |
  |   [Standby (Multi-AZ)]
  |   Synchronous replication
  |   NOT readable (only HA)
  |
  +-- AZ: us-east-1a/1b/1c
          |
      [Read Replica 1]  ← Read traffic from reporting
      [Read Replica 2]  ← Read traffic from analytics service
      [Read Replica 3]  ← Cross-region (us-west-2) for DR

Failover scenario:
Primary fails → Standby promoted in ~60-120 seconds
DNS endpoint (CNAME) automatically updated to point to standby
Application reconnects automatically (no code change needed)
```

---

## 7.5 DynamoDB Single-Table Design Example

**Scenario**: E-commerce — Users, Orders, Order Items in one DynamoDB table

```
Table: EcommerceDB
+---------------------+-----------------------+--------------------------------+
| PK                  | SK                    | Other Attributes               |
+---------------------+-----------------------+--------------------------------+
| USER#u001           | PROFILE               | name, email, phone, address    |
| USER#u001           | ORDER#2024-01-01-o001 | status, total, created_at      |
| USER#u001           | ORDER#2024-01-15-o002 | status, total, created_at      |
| ORDER#o001          | ITEM#prod_001         | qty, price, product_name       |
| ORDER#o001          | ITEM#prod_002         | qty, price, product_name       |
| ORDER#o001          | PAYMENT               | amount, method, gateway_txn_id |
| PRODUCT#prod_001    | DETAILS               | name, price, stock, category   |
| PRODUCT#prod_001    | REVIEW#r001           | user_id, rating, comment       |
+---------------------+-----------------------+--------------------------------+

GSI 1: PK=SK value, SK=PK value  → "Get order by ID"
GSI 2: PK=PRODUCT#xxx, SK=ORDER date → "Get orders containing product"
```

**Access Patterns Served:**
1. `Get user profile` → `Query PK=USER#u001, SK=PROFILE`
2. `Get all orders for user` → `Query PK=USER#u001, SK begins_with ORDER#`
3. `Get order items` → `Query PK=ORDER#o001, SK begins_with ITEM#`
4. `Get product details` → `Query PK=PRODUCT#prod_001, SK=DETAILS`

---

## 7.6 Global Database Architecture (Multi-Region)

```
ACTIVE REGION: us-east-1
  Aurora Global Database — Primary Cluster
  All writes go here
  Reads can be local
       |
       | < 1 second replication
       v
SECONDARY: eu-west-1
  Aurora Global Database — Secondary Cluster
  Reads served locally → low latency for EU users
  Can be promoted to primary in < 1 min if us-east-1 fails
       |
       v
SECONDARY: ap-southeast-1
  Aurora Global Database — Secondary Cluster
  Reads served locally → low latency for APAC users

DynamoDB Global Tables (alternative for key-value):
  us-east-1 Table ←→ eu-west-1 Table ←→ ap-southeast-1 Table
  Active-Active: can write in any region
```

---

## 7.7 Data Lake + Redshift Analytics Architecture

```
Data Sources:
  [RDS/Aurora]          [DynamoDB]        [Application Logs]
       |                     |                    |
       v                     v                    v
  AWS DMS             DynamoDB Export        Kinesis Firehose
  (Change Data        (Pitr export            (streaming)
   Capture)            to S3)                    |
       |                     |                    |
       +---------------------+--------------------+
                             |
                         [S3 Data Lake]
                             |
                    +--------+--------+
                    |                 |
                [Glue Crawler]   [Athena]  ← Ad-hoc SQL queries
                Creates Catalog         (no cluster, pay per query)
                    |
                    v
               [Redshift Spectrum] ← Join S3 data with Redshift tables
                    |
                    v
                [Redshift]
                [Core Analytics Tables]
                    |
                    v
            [QuickSight / Tableau / PowerBI]
                    |
                [Business Dashboards]
```

---

## 7.8 Microservices Database-Per-Service Pattern

```
Microservices Architecture (each service owns its database):

  [User Service]         [Product Service]      [Order Service]
       |                       |                      |
  [RDS PostgreSQL]     [DynamoDB]             [Aurora PostgreSQL]
  (user accounts,       (product catalog,      (orders, payments)
   auth, profiles)       inventory)

  [Search Service]      [Session Service]      [Analytics Service]
       |                       |                      |
  [OpenSearch]          [ElastiCache Redis]    [Redshift]
  (full-text search)    (user sessions)        (BI, reports)

Communication between services:
- REST API / gRPC (synchronous)
- SNS/SQS events (asynchronous) → each service updates its own DB

Rule: Service A NEVER queries Service B's database directly.
      It calls Service B's API or reads from a shared event stream.
```

---

# SECTION 8: DATABASE OPERATIONS

## 8.1 Backups — Complete Picture

### RDS Automated Backups

```
Configuration (Terraform):
backup_retention_period = 30     # Keep 30 days of automated backups
backup_window          = "03:00-04:00"  # Backup during low-traffic window
maintenance_window     = "Mon:04:00-Mon:05:00"

What happens:
Daily:  Full database snapshot stored in S3
Always: Transaction logs uploaded to S3 every 5 minutes

Point-in-Time Recovery (PITR):
  → Can restore to ANY point in last 30 days (to the nearest second)
  → Creates NEW RDS instance from that point
  → Your current instance is untouched
```

### Manual Snapshots

```
When to take manual snapshots:
  - Before major schema changes (ALTER TABLE)
  - Before major application deployments
  - Before Terraform changes affecting the database
  - Weekly/monthly long-term archival

# AWS CLI: create snapshot
aws rds create-db-snapshot \
  --db-instance-identifier mydb \
  --db-snapshot-identifier mydb-pre-migration-2024-01-15

# Copy to another region for DR
aws rds copy-db-snapshot \
  --source-db-snapshot-identifier arn:aws:rds:us-east-1:123:snapshot:mydb-snapshot \
  --target-db-snapshot-identifier mydb-snapshot-dr \
  --region eu-west-1

# Restore from snapshot (creates NEW instance)
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier mydb-restored \
  --db-snapshot-identifier mydb-pre-migration-2024-01-15
```

### DynamoDB Backups

```
On-demand backup:
  aws dynamodb create-backup \
    --table-name Orders \
    --backup-name Orders-backup-2024-01-15

Point-in-Time Recovery (PITR):
  Enable: set PointInTimeRecoveryEnabled = true
  Restore to any point in last 35 days

  aws dynamodb restore-table-to-point-in-time \
    --source-table-name Orders \
    --target-table-name Orders-restored \
    --restore-date-time 2024-01-15T10:30:00Z
```

---

## 8.2 Read Replicas — Scaling Reads

### When to Use Read Replicas

```
Scenario: Your RDS primary is at 80% CPU during business hours
          Most load is SELECT queries from:
            - Reporting service
            - Analytics dashboard
            - Search feature

Solution: Add 2 read replicas, route SELECT queries there

                   [Primary DB]
                   Write traffic only
                        |
              +---------+---------+
              |                   |
       [Read Replica 1]    [Read Replica 2]
       Reporting service   Analytics dashboard

Application config:
  WRITE_DB_HOST = primary.xxx.rds.amazonaws.com
  READ_DB_HOST  = primary-read.xxx.rds.amazonaws.com  (load balanced)

# SQLAlchemy example (Python)
engine_write = create_engine(f"postgresql://{WRITE_DB_HOST}/mydb")
engine_read  = create_engine(f"postgresql://{READ_DB_HOST}/mydb")

# Use write engine for mutations
with engine_write.connect() as conn:
    conn.execute(text("INSERT INTO orders ..."))

# Use read engine for queries
with engine_read.connect() as conn:
    result = conn.execute(text("SELECT * FROM orders WHERE user_id = :id"), id=user_id)
```

### Read Replica Lag

Read replicas use **asynchronous replication** — slight lag is expected:

```
Primary writes: INSERT order (timestamp 10:00:00.000)
Replica receives: INSERT order (timestamp 10:00:00.050)  ← 50ms lag

# Monitor replication lag (CloudWatch metric: ReplicaLag)
# For orders/payments: don't read from replica immediately after write
# For product catalog: 50ms lag is acceptable

# Python: handle replica lag
def get_order(order_id, use_replica=True):
    if use_replica:
        return db_replica.query("SELECT * FROM orders WHERE id = %s", order_id)
    else:
        return db_primary.query("SELECT * FROM orders WHERE id = %s", order_id)

# After creating an order, read from PRIMARY (not replica) for consistency
order_id = create_order(...)
order = get_order(order_id, use_replica=False)  # Use primary to avoid lag
```

---

## 8.3 Multi-AZ Failover

### How Failover Works (RDS)

```
Normal state:
  AZ-1: [Primary]  → Application connects here (DNS: mydb.xxx.rds.amazonaws.com)
  AZ-2: [Standby]  → Receives synchronous replication, not accessible

Primary failure detected:
  1. RDS detects failure (typically 1-2 minutes)
  2. RDS promotes Standby to Primary
  3. DNS CNAME updated to point to new Primary
  4. Old Primary instance replaced/repaired (becomes new Standby)

Application impact:
  - Connection timeout during failover (~60-120 seconds)
  - Application reconnects to same DNS endpoint (now pointing to new Primary)
  - No IP change needed, no connection string change

Best practices for application:
  1. Use connection retry logic (retry 3 times with exponential backoff)
  2. Don't cache DB connections for too long
  3. Test failover in staging: trigger with "reboot with failover"
```

```python
# Python connection retry example
import psycopg2
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=2, max=10)
)
def execute_query(query, params):
    conn = psycopg2.connect(host=DB_HOST, ...)
    cursor = conn.cursor()
    cursor.execute(query, params)
    return cursor.fetchall()
```

### Testing Failover

```bash
# Trigger failover (reboots with failover to standby)
aws rds reboot-db-instance \
  --db-instance-identifier mydb \
  --force-failover

# Watch failover events
aws rds describe-events \
  --source-identifier mydb \
  --source-type db-instance \
  --duration 60  # last 60 minutes
```

---

## 8.4 Database Encryption

### Encryption at Rest (RDS)

```
Enable at RDS creation:
  storage_encrypted = true
  kms_key_id        = aws_kms_key.rds.arn

What gets encrypted:
  ✓ DB instance storage
  ✓ Automated backups
  ✓ Read replicas
  ✓ Manual snapshots

IMPORTANT: You CANNOT enable encryption on existing unencrypted RDS.
Workaround:
  1. Take snapshot of unencrypted DB
  2. Copy snapshot with encryption enabled
  3. Restore encrypted DB from copied snapshot
  4. Update application to use new endpoint
  5. Delete old unencrypted DB
```

### Encryption in Transit

```sql
-- PostgreSQL: enforce SSL
-- In parameter group: rds.force_ssl = 1

-- Verify SSL is being used
SELECT ssl, version FROM pg_stat_ssl WHERE pid = pg_backend_pid();

-- Connection string with SSL
psql "host=mydb.xxx.rds.amazonaws.com \
      dbname=mydb \
      sslmode=require \
      sslrootcert=rds-ca-cert.pem"
```

### DynamoDB Encryption

```
DynamoDB is always encrypted at rest (no option to disable).
Choose KMS key type:
  - AWS_OWNED: AWS-managed key (free, default)
  - AWS_MANAGED: AWS-managed in your account (free, some audit visibility)
  - CUSTOMER_MANAGED: Your own KMS key (cost per request, full control/audit)
```

---

## 8.5 Database Authentication — IAM Auth

### RDS IAM Authentication

```
1. Enable on RDS instance:
   iam_database_authentication_enabled = true

2. Create DB user with rds_iam attribute:
   CREATE USER app_lambda IDENTIFIED WITH AWSAuthenticationPlugin AS 'RDS';
   GRANT SELECT, INSERT, UPDATE ON mydb.* TO 'app_lambda'@'%';

3. IAM policy for the Lambda/ECS task role:
   {
     "Effect": "Allow",
     "Action": "rds-db:connect",
     "Resource": "arn:aws:rds-db:us-east-1:123:dbuser:db-XXXXX/app_lambda"
   }

4. Generate token in application:
   token = boto3.client('rds').generate_db_auth_token(
       DBHostname=DB_HOST,
       Port=5432,
       DBUsername='app_lambda'
   )
   # Token is valid for 15 minutes — generate fresh token per connection
```

### Secrets Manager Rotation

```
RDS + Secrets Manager automatic rotation:

1. Create secret in Secrets Manager:
   {
     "username": "app_user",
     "password": "initial_password_here",
     "host": "mydb.xxx.rds.amazonaws.com",
     "port": 5432,
     "dbname": "mydb"
   }

2. Enable rotation:
   aws secretsmanager rotate-secret \
     --secret-id /prod/myapp/db-password \
     --rotation-rules AutomaticallyAfterDays=30

3. Rotation process (Lambda-based):
   Phase 1: Create new password on DB (AWSPENDING)
   Phase 2: Test new password
   Phase 3: Update secret to AWSCURRENT
   Phase 4: Delete old password

4. Application code retrieves from Secrets Manager:
   secret = boto3.client('secretsmanager').get_secret_value(
       SecretId='/prod/myapp/db-password'
   )
   db_creds = json.loads(secret['SecretString'])
```

---

## 8.6 Performance Insights

Performance Insights gives you SQL-level visibility into database performance:

```
Dashboard shows:
  DB Load (AAS: Average Active Sessions):
    - If DB Load > number of vCPUs → database is overwhelmed

  Breakdown by:
    - SQL: Which SQL statement is using most resources
    - Wait events: What is the DB waiting for (lock, I/O, CPU)
    - Users: Which app user is the source of load
    - Hosts: Which application server is the source

Common wait events (PostgreSQL):
  io/buffile            → Reading from temp files (insufficient work_mem)
  lock:relation         → Table locks, long-running transactions
  lock:tuple            → Row-level locks
  CPU                   → Query is CPU-bound
  io/relation.read      → Sequential scan (missing index)

Action: Identify top SQL → Explain analyze → Add index or rewrite query
```

---

## 8.7 Parameter Groups and Configuration

### RDS Parameter Groups

```
Parameter groups control database engine settings.
Default parameter group cannot be edited — create custom one.

Important PostgreSQL parameters:
  max_connections          = 100 (default varies by instance size)
  shared_buffers           = 25% of RAM (e.g., 4GB for db.m6g.large with 16GB)
  work_mem                 = 64MB (memory per sort operation)
  maintenance_work_mem     = 1GB (for VACUUM, CREATE INDEX)
  max_wal_size             = 2GB
  rds.force_ssl            = 1 (enforce SSL)
  log_min_duration_statement = 1000  (log queries > 1 second)
  log_connections          = 1
  auto_vacuum              = on (keep this on)

Apply changes:
  static parameter  → requires DB reboot
  dynamic parameter → applies without reboot
```

---

## 8.8 Database Monitoring with CloudWatch

### Key CloudWatch Metrics to Watch

**RDS / Aurora:**
```
CPUUtilization          → Alert at > 80% sustained
DatabaseConnections     → Alert when approaching max_connections
FreeStorageSpace        → Alert at < 20% free
ReadLatency             → Alert at > 5ms (I/O bottleneck)
WriteLatency            → Alert at > 5ms
ReplicaLag              → Alert at > 1 second (for read replicas)
FreeableMemory          → Alert when dropping (memory pressure)
SwapUsage               → Alert at > 0 (means DB is out of RAM)
DiskQueueDepth          → Alert at > 1 (I/O saturation)
```

**DynamoDB:**
```
SystemErrors            → Alert at > 0 (500-level errors)
UserErrors              → Alert at > 0 (400-level errors, check app)
ConsumedReadCapacityUnits  → Alert near provisioned limit (throttling risk)
ConsumedWriteCapacityUnits → Alert near provisioned limit
ThrottledRequests       → Alert at > 0 (requests being rejected)
SuccessfulRequestLatency  → Alert at > 20ms (degraded performance)
```

**ElastiCache Redis:**
```
CPUUtilization          → Alert at > 90% (Redis is single-threaded)
EngineCPUUtilization    → More accurate CPU for Redis threads
Evictions               → Alert at > 0 (cache is full, evicting keys)
CurrConnections         → Monitor connection count
ReplicationLag          → Alert at > 100ms (replica lag)
```

### CloudWatch Alarms + SNS Pattern

```terraform
resource "aws_cloudwatch_metric_alarm" "rds_cpu_high" {
  alarm_name          = "rds-cpu-high-${var.environment}"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/RDS"
  period              = 300
  statistic           = "Average"
  threshold           = 80
  alarm_description   = "RDS CPU above 80% for 10 minutes"
  
  dimensions = {
    DBInstanceIdentifier = aws_db_instance.main.id
  }
  
  alarm_actions = [aws_sns_topic.alerts.arn]
}
```

---

## 8.9 Slow Query Logging

### Enable Slow Query Logs (PostgreSQL on RDS)

```
1. In parameter group:
   log_min_duration_statement = 1000    # Log queries > 1000ms
   log_connections = 1
   log_disconnections = 1
   log_lock_waits = 1

2. Enable CloudWatch Logs export:
   enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]

3. View logs:
   aws logs get-log-events \
     --log-group-name /aws/rds/instance/mydb/postgresql \
     --log-stream-name mydb.0

4. Find slow queries in CloudWatch Insights:
   fields @timestamp, @message
   | filter @message like /duration:/
   | parse @message "duration: * ms  statement: *" as duration, query
   | filter duration > 1000
   | sort duration desc
   | limit 20
```

---

## 8.10 Database Subnet Groups

Every RDS/Aurora instance must be in a **DB Subnet Group**:

```
DB Subnet Group: myapp-db-subnet-group
  Subnet IDs:
    - subnet-aaaa (us-east-1a, private)
    - subnet-bbbb (us-east-1b, private)
    - subnet-cccc (us-east-1c, private)

RDS will choose which subnet to place instances in.
Multi-AZ: primary in one subnet, standby in another.

IMPORTANT:
  - Always include at least 2 AZs for Multi-AZ support
  - Always use PRIVATE subnets (no public subnet for databases)
  - Security group: only allow traffic from application subnets/SGs
```

---

## 8.11 VPC Security for Databases

### Database Security Group Rules

```
Security Group: rds-security-group

Inbound Rules:
  Port 5432 (PostgreSQL)  Source: app-security-group    (application servers)
  Port 5432 (PostgreSQL)  Source: bastion-security-group (bastion host for DBA access)

Outbound Rules:
  None (databases don't initiate outbound connections)

Never:
  ✗ Port 5432 from 0.0.0.0/0 (never open DB to internet)
  ✗ Place RDS in public subnet (always private)
  ✗ Use broad IP ranges (use security group references)
```

---

## 8.12 AWS Glue and ETL for Databases

```
ETL Pipeline: RDS PostgreSQL → S3 → Redshift

1. DMS or Glue ETL: Extract data from RDS
   - DMS: Real-time CDC (Change Data Capture)
   - Glue: Scheduled batch extract

2. Transform in Glue:
   - Clean data
   - Join tables
   - Aggregate

3. Load to Redshift or S3:
   - COPY command from S3 to Redshift (fastest way to load)
   - Glue writes Parquet to S3 → Redshift Spectrum queries it

Glue Crawler:
  - Scans S3 buckets
  - Infers schema
  - Registers tables in Glue Data Catalog
  - Athena can then query using the catalog
```

---

*End of Part 2 — Sections 5–8*

**Continue in Part 3:** Section 9 (Cost), Section 10 (30-Day Roadmap), Section 11 (Terraform Examples)
