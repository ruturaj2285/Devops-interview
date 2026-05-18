# AWS Databases Complete Guide — Part 3
## Sections 9–11: Cost, 30-Day Learning Roadmap, Terraform Examples

---

# SECTION 9: AWS DATABASE COSTS — COMPLETE BREAKDOWN

Understanding AWS database costs is critical for interviews and for managing production systems. This section breaks down every cost component.

---

## 9.1 RDS Cost Components

### 1. Instance (Compute) Cost

You pay per hour (or per second for most instances) for the DB instance running:

```
Example: RDS PostgreSQL, db.m6g.large, us-east-1
  On-Demand: $0.148/hour = ~$107/month
  Reserved 1-year (no upfront): $0.088/hour = ~$63/month (42% savings)
  Reserved 3-year (all upfront): ~$35/month (67% savings)

Multi-AZ doubles the compute cost:
  Single-AZ: $0.148/hour
  Multi-AZ:  $0.296/hour (primary + standby)
```

### 2. Storage Cost

```
gp2:  $0.115/GB-month
gp3:  $0.115/GB-month (same price, but better IOPS)
io1:  $0.125/GB-month + $0.10/IOPS-month (provisioned IOPS)
io2:  $0.125/GB-month + $0.10/IOPS-month (up to 64,000 IOPS)

Example:
  100GB gp3 storage: 100 × $0.115 = $11.50/month
  1TB io2 storage with 10,000 IOPS:
    Storage: 1000 × $0.125 = $125/month
    IOPS:    10,000 × $0.10 = $1,000/month  ← Dominant cost!
```

### 3. Backup Storage Cost

```
Free tier: 100% of the DB storage size is free for backups
Beyond free tier: $0.095/GB-month

Example:
  DB size: 500GB
  Free backup storage: 500GB
  If backups use 700GB total: You pay for 200GB extra
  Cost: 200 × $0.095 = $19/month

Snapshot copy to another region: $0.020/GB
```

### 4. Data Transfer Cost

```
Within same AZ:     FREE
Cross-AZ:           $0.01/GB (primary → standby Multi-AZ)
Cross-Region:       $0.02–$0.09/GB (read replica to another region)
To Internet (out):  $0.09/GB (first 10TB/month)
```

### 5. Licensing Cost (Oracle/SQL Server)

```
License Included model:
  SQL Server Standard: db.m6g.large = $0.562/hour (includes license)
  Oracle Standard Two:  db.m6g.large = $0.466/hour (includes license)

Bring Your Own License (BYOL):
  Uses your existing Oracle/SQL Server license
  Lower instance cost, but you manage license compliance
```

### RDS Monthly Cost Example (Production)

```
Setup: RDS PostgreSQL, db.m6g.xlarge, Multi-AZ, 500GB gp3, us-east-1

Instance (Multi-AZ):  $0.576/hour × 730h = $420.48/month
Storage:              500GB × $0.115     =  $57.50/month
Backup (extra):       100GB × $0.095     =   $9.50/month
Read replica:         $0.288/hour × 730h = $210.24/month
                                          ──────────────
Total:                                    $697.72/month

Savings with 1-year reserved (44%):
  Instance only: $420.48 × 0.56 = $235.47
  Total with savings: ~$512/month
```

---

## 9.2 Aurora Cost Components

Aurora has a different pricing model:

### 1. Instance Cost

```
Aurora PostgreSQL, db.r7g.large:
  On-Demand: $0.285/hour = ~$208/month

Writer + 1 Reader:
  $0.285 × 2 × 730 = $416/month

Aurora Serverless v2:
  ACU pricing: $0.12/ACU-hour
  1 ACU = 2GB RAM

Example: Average 2 ACU for 720 hours/month
  Cost: 2 × $0.12 × 720 = $172.80/month
```

### 2. Storage Cost (Aurora — Different from RDS)

```
Aurora storage: $0.10/GB-month
I/O: $0.20 per million requests (I/O optimized mode: higher storage, no I/O cost)

Standard mode:
  100GB storage: $10/month
  + 10 million I/Os: $2/month

Aurora I/O Optimized mode:
  Storage: $0.225/GB-month (higher)
  I/O: FREE

When to use I/O Optimized:
  Rule: If I/O cost > 25% of storage cost → switch to I/O Optimized
```

### 3. Aurora Serverless v2 Pause Feature

```
When cluster is paused (0 ACU): $0/hour for compute
You only pay for storage.

Use for: dev/test environments that are idle nights and weekends
Monthly savings: 8 hours/day of actual use vs 24 hours on-demand
  On-Demand (24h): 4 ACU × $0.12 × 720 = $345.60/month
  Serverless pause (8h): 4 ACU × $0.12 × 240 = $115.20/month
  Savings: 67%
```

---

## 9.3 DynamoDB Cost Components

### On-Demand Pricing

```
Read: $0.25 per million Read Request Units (RRUs)
  1 RRU = 1 strongly consistent read of up to 4KB
  1 RRU = 2 eventually consistent reads of up to 4KB

Write: $1.25 per million Write Request Units (WRUs)
  1 WRU = 1 write of up to 1KB

DynamoDB Streams: $0.02 per 100,000 stream reads
DynamoDB Global Tables: 2× write cost per replica region

Example: 1 million writes + 5 million reads per day
  Writes: 1M × $1.25/1M × 30 days = $37.50/month
  Reads:  5M × $0.25/1M × 30 days = $37.50/month
  Total: $75/month
```

### Provisioned Capacity Pricing

```
RCU (Read Capacity Unit): $0.00013/hour per RCU
WCU (Write Capacity Unit): $0.00065/hour per WCU

100 RCU + 50 WCU provisioned:
  Read:  100 × $0.00013 × 730 = $9.49/month
  Write:  50 × $0.00065 × 730 = $23.73/month
  Total: $33.22/month

With DynamoDB Auto Scaling:
  Set min/max, target utilization (e.g., 70%)
  Auto Scaling adjusts within min/max range
  Saves cost compared to over-provisioning
```

### When On-Demand vs Provisioned is Cheaper

```
On-Demand is better when:
  - Traffic is spiky or unpredictable
  - New tables where traffic is unknown
  - Traffic peaks are 2× or more of average

Provisioned is better when:
  - Traffic is steady and predictable
  - You can predict within 20-30% of actual usage
  - Running 24/7 at consistent load

Rule of thumb:
  If average utilization < 50% on provisioned → On-Demand may be cheaper
  If average utilization > 70% consistently → Provisioned is cheaper
```

### DynamoDB Storage Cost

```
$0.25 per GB-month (standard storage)
$0.10 per GB-month (standard infrequent access tier — for rarely accessed data)

DynamoDB Table Classes:
  Standard:     $0.25/GB-month + standard read/write costs
  Standard-IA:  $0.10/GB-month + higher read/write costs (25% more)

Use Standard-IA for: audit logs, historical data accessed rarely
```

---

## 9.4 ElastiCache Cost Components

```
ElastiCache for Redis pricing (cache.r7g.large):
  On-Demand: $0.226/hour per node
  Reserved (1-year no upfront): ~$0.138/hour (39% savings)

Cluster mode disabled (3 nodes: 1 primary + 2 replicas):
  3 × $0.226 × 730 = $495/month

Cluster mode enabled (3 shards × 2 nodes = 6 nodes):
  6 × $0.226 × 730 = $990/month

Data tiering (eviction to SSD):
  +$0.04/GB-month for SSD storage
  Allows larger datasets at lower cost than pure in-memory
```

### ElastiCache vs MemoryDB Cost Comparison

```
cache.r7g.large:
  ElastiCache Redis: $0.226/hour per node
  MemoryDB for Redis: $0.344/hour per node  (52% more expensive)

MemoryDB justification:
  You pay extra for: durability (transaction log), strong consistency
  If you need Redis as primary database → MemoryDB is worth it
  If you need Redis as cache only → ElastiCache is sufficient
```

---

## 9.5 Redshift Cost Components

### Provisioned Cluster

```
Node types:
  ra3.xlplus:   4 vCPU, 32 GB RAM,  32 TB managed storage  → $1.086/hour
  ra3.4xlarge: 12 vCPU, 96 GB RAM,  128 TB managed storage → $3.260/hour
  ra3.16xlarge: 48 vCPU, 384 GB RAM, 512 TB managed storage → $13.04/hour

2-node ra3.xlplus cluster:
  2 × $1.086 × 730 = $1,585/month

Managed storage: $0.024/GB-month (separate from node cost for ra3 nodes)
```

### Redshift Serverless

```
Pricing: $0.375 per RPU-hour (Redshift Processing Unit)
  1 RPU-hour = 1 RPU running for 1 hour

Base RPU: 32–512 RPU (auto-scaling between min/max)
  At 32 RPU base: $0.375 × 32 × hours_used

Only pay when queries are running (no idle cost)

Break-even analysis:
  If running < 15 hours/day on average → Serverless likely cheaper
  If running 20+ hours/day continuously → Provisioned cluster cheaper
```

### Redshift Spectrum Cost

```
$5 per TB of data scanned from S3

Optimization tips to reduce Redshift Spectrum cost:
  1. Use Parquet format (columnar → less data scanned)
  2. Use partitioning in S3 (partition by date → scan only relevant partitions)
  3. Use column projection (select only needed columns)

Example:
  Query scans 10TB CSV → $50 cost
  Same query on Parquet partitioned → scans 100GB → $0.50 cost (100× cheaper)
```

---

## 9.6 Cost Optimization Strategies

### RDS Cost Optimization

```
1. Right-size instances:
   - Use Performance Insights to check actual CPU/memory utilization
   - If CPU < 20% average → downsize instance
   - Use Graviton (r/m/t with 'g' suffix — e.g., m6g, r7g): 20-35% cheaper

2. Reserved Instances:
   - Commit to 1-year → 40-45% savings
   - Commit to 3-year → 60-65% savings
   - Only for stable production workloads

3. Storage:
   - Use gp3 instead of gp2 (same price, better IOPS)
   - Don't over-provision IOPS — only provision what you need
   - Monitor FreeStorageSpace — right-size storage

4. Multi-AZ:
   - Use only in production (not dev/test)
   - Dev/test: single AZ to cut cost in half

5. Read replicas:
   - Delete read replicas that aren't being used
   - Use smaller instance for replicas if they handle lighter traffic

6. Backup retention:
   - Dev/test: 1-3 days retention
   - Production: 7-30 days retention (don't go lower than 7)

7. Automated start/stop:
   - Use RDS scheduled start/stop for dev environments
   - Stop dev RDS during nights and weekends (instances are free when stopped, storage still charged)
```

### DynamoDB Cost Optimization

```
1. Switch table class:
   - Standard → Standard-IA for tables with low access frequency
   - Check CloudWatch: ConsumedReadCapacityUnits / total items ratio

2. On-Demand vs Provisioned:
   - Run on On-Demand for 1-2 weeks to understand traffic
   - Switch to Provisioned Auto Scaling once pattern is known

3. TTL:
   - Set TTL on temporary data to auto-delete
   - TTL deletion is FREE (no WCU cost)
   - Saves storage cost on expired data

4. DAX:
   - If read costs are high and data is frequently read
   - DAX reduces DynamoDB reads (cache hit = no DynamoDB charge)

5. Global Tables:
   - Only enable in regions that actually need it
   - Each additional region = 2× write cost per replicated region
```

### ElastiCache Cost Optimization

```
1. Right-size nodes:
   - Monitor: used_memory vs maxmemory
   - If used_memory < 50% → downsize
   - If evictions > 0 → upsize (evictions = cache too small)

2. Reserved nodes:
   - Commit to 1-year for 35-45% savings
   - Production cache is always running → good candidate for reserved

3. Use data tiering (available on r6gd instances):
   - Hot data in memory, warm data on NVMe SSD
   - 60-70% cheaper for large datasets that have access patterns

4. Cluster mode:
   - Start with cluster mode disabled (simpler, cheaper for small datasets)
   - Migrate to cluster mode only when dataset exceeds single-node memory
```

---

## 9.7 Cost Tagging Strategy

```
All database resources should be tagged for cost allocation:

Tags:
  Environment:  production / staging / development
  Team:         backend / data / platform
  Project:      ecommerce / payments / analytics
  Owner:        team-email@company.com
  CostCenter:   CC-1234

This allows:
  - AWS Cost Explorer breakdown by tag
  - Budget alerts per team/project
  - Chargeback to business units
```

---

# SECTION 10: 30-DAY AWS DATABASES LEARNING ROADMAP

This roadmap takes you from zero to production-ready AWS database skills in 30 days.

---

## Phase 1: Foundation (Days 1–7)

### Day 1: Database Fundamentals Review
**Theory (1 hour):**
- Review: ACID properties (write your own example for each)
- Review: OLTP vs OLAP difference and when to use each
- Review: Normalization rules (1NF, 2NF, 3NF with example)

**Hands-on (2 hours):**
- Install PostgreSQL locally (or use AWS Free Tier RDS)
- Create the e-commerce schema from Section 2
- Practice: INSERT 10 users, 20 products, 5 orders with order items

```sql
-- Practice these queries:
-- 1. Find top 5 users by total spend
-- 2. Find orders placed in last 7 days
-- 3. Find products with stock < 10
-- 4. Calculate revenue per product category
```

### Day 2: Indexes and Query Performance
**Theory (1 hour):**
- B-Tree index internals
- When indexes help vs hurt (SELECT vs INSERT/UPDATE trade-off)
- EXPLAIN and EXPLAIN ANALYZE output

**Hands-on (2 hours):**
```sql
-- Insert 100,000 products (use generate_series)
INSERT INTO products (name, price, category)
SELECT 'Product ' || i, random() * 1000, 'cat_' || (i % 10)
FROM generate_series(1, 100000) i;

-- Run EXPLAIN ANALYZE without index:
EXPLAIN ANALYZE SELECT * FROM products WHERE category = 'cat_5';
-- Observe: Seq Scan (full table scan)

-- Create index:
CREATE INDEX idx_products_category ON products(category);

-- Run EXPLAIN ANALYZE again:
EXPLAIN ANALYZE SELECT * FROM products WHERE category = 'cat_5';
-- Observe: Index Scan

-- Try partial index:
CREATE INDEX idx_active_products ON products(category) WHERE is_active = true;
```

### Day 3: Create RDS Instance (AWS Console)
**Hands-on (3 hours):**
1. Go to AWS Console → RDS → Create Database
2. Choose: PostgreSQL, Free Tier (db.t4g.micro)
3. Set: username, password, DB name
4. VPC: Use default VPC for practice
5. Public access: YES (only for learning — never in production)
6. Create database, wait 5 minutes

```bash
# Connect using psql
psql -h your-rds-endpoint.rds.amazonaws.com -U postgres -d postgres

# Create table, insert data, run queries
# Practice: create same e-commerce schema on RDS
```

### Day 4: RDS Multi-AZ, Read Replicas, Backups
**Theory (1 hour):**
- Multi-AZ vs Read Replica — difference and use case

**Hands-on (2 hours):**
1. Modify your RDS to enable Multi-AZ (this costs money — enable briefly or read documentation)
2. Create a Read Replica of your RDS
3. Connect to the read replica endpoint (read-only)
4. Take a manual snapshot
5. Restore the snapshot to a new instance
6. **Clean up**: Delete read replica and restored instance after practice

### Day 5: RDS Security
**Hands-on (3 hours):**
1. Create a new RDS in a **private subnet** (create a proper VPC with private subnets)
2. Create a Bastion host in public subnet
3. Connect: Your laptop → SSH to Bastion → psql to RDS
4. Enable IAM authentication on RDS
5. Test IAM auth from EC2 instance with correct IAM role
6. Enable SSL: Verify SSL connection is working

### Day 6: Amazon DynamoDB Basics
**Theory (1 hour):**
- DynamoDB data model: items, tables, PK, SK
- Access patterns approach — think before designing

**Hands-on (2 hours):**
```python
import boto3

dynamodb = boto3.resource('dynamodb')

# Create table
table = dynamodb.create_table(
    TableName='EcommerceDB',
    KeySchema=[
        {'AttributeName': 'PK', 'KeyType': 'HASH'},
        {'AttributeName': 'SK', 'KeyType': 'RANGE'}
    ],
    AttributeDefinitions=[
        {'AttributeName': 'PK', 'AttributeType': 'S'},
        {'AttributeName': 'SK', 'AttributeType': 'S'}
    ],
    BillingMode='PAY_PER_REQUEST'
)

# Put items (user profile)
table.put_item(Item={
    'PK': 'USER#u001',
    'SK': 'PROFILE',
    'name': 'John Doe',
    'email': 'john@example.com',
    'created_at': '2024-01-01T10:00:00Z'
})

# Put order for user
table.put_item(Item={
    'PK': 'USER#u001',
    'SK': 'ORDER#2024-01-15-o001',
    'status': 'PAID',
    'total': '150.00',
    'items_count': 3
})

# Query all orders for user
response = table.query(
    KeyConditionExpression='PK = :pk AND begins_with(SK, :prefix)',
    ExpressionAttributeValues={
        ':pk': 'USER#u001',
        ':prefix': 'ORDER#'
    }
)
```

### Day 7: DynamoDB Advanced + GSI
**Hands-on (3 hours):**
1. Add a GSI to your EcommerceDB table (e.g., GSI on status field)
2. Practice querying by GSI
3. Enable DynamoDB Streams
4. Create a Lambda triggered by DynamoDB Stream
5. Enable TTL on a test field
6. Enable DynamoDB PITR
7. Try restoring to a point in time

---

## Phase 2: Intermediate (Days 8–16)

### Day 8: Amazon Aurora
**Theory (1 hour):**
- Aurora vs RDS: storage layer, replication, failover

**Hands-on (2 hours):**
1. Create Aurora PostgreSQL cluster (db.t4g.medium)
2. Note the cluster endpoint vs reader endpoint
3. Connect to cluster endpoint — write some data
4. Connect to reader endpoint — verify you can read
5. Add an Aurora Replica
6. Test failover: reboot with failover

### Day 9: Aurora Serverless v2
**Hands-on (3 hours):**
1. Create Aurora Serverless v2 (min 0.5 ACU, max 4 ACU)
2. Connect and run queries
3. Watch ACU scale up when you run heavy queries:
   ```sql
   -- Heavy query to trigger scale-up
   SELECT * FROM generate_series(1, 10000000) t1
   CROSS JOIN generate_series(1, 1000) t2;
   ```
4. Watch ACU scale back down when idle
5. Monitor CloudWatch: ServerlessDatabaseCapacity metric

### Day 10: ElastiCache Redis Setup
**Hands-on (3 hours):**
1. Create ElastiCache Redis cluster (cache.t4g.micro)
2. Create EC2 in same VPC
3. Connect from EC2: `redis-cli -h your-cluster.xxxx.cache.amazonaws.com`
4. Practice Redis commands:
   ```bash
   SET user:1:session "token_abc123" EX 3600
   GET user:1:session
   HSET user:1 name "John" email "john@x.com"
   HGETALL user:1
   LPUSH job_queue "job1" "job2" "job3"
   RPOP job_queue
   ZADD leaderboard 1500 "alice" 1200 "bob"
   ZRANGE leaderboard 0 -1 WITHSCORES
   ```

### Day 11: Implement Caching Layer
**Hands-on (3 hours):**
Build a Python API that caches RDS query results in ElastiCache:

```python
import redis
import psycopg2
import json

r = redis.Redis(host='your-elasticache-endpoint', port=6379)

def get_product(product_id):
    # Try cache first
    cache_key = f"product:{product_id}"
    cached = r.get(cache_key)
    
    if cached:
        return json.loads(cached)  # Cache hit
    
    # Cache miss - query database
    conn = psycopg2.connect(host=RDS_HOST, dbname='mydb', user='app')
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM products WHERE product_id = %s", (product_id,))
    product = cursor.fetchone()
    
    # Store in cache with 15-minute TTL
    r.setex(cache_key, 900, json.dumps(product))
    
    return product

def update_product(product_id, price):
    # Update database
    conn = psycopg2.connect(...)
    cursor.execute("UPDATE products SET price = %s WHERE product_id = %s", (price, product_id))
    conn.commit()
    
    # Invalidate cache
    r.delete(f"product:{product_id}")
```

### Day 12: OpenSearch Service
**Theory (1 hour):**
- Inverted index, full-text search concepts
- OpenSearch architecture: master, data, UltraWarm nodes

**Hands-on (2 hours):**
1. Create OpenSearch domain (single-AZ, t3.small.search for practice)
2. Enable fine-grained access control
3. Index some documents via REST API:
   ```bash
   curl -X POST "https://your-opensearch.us-east-1.es.amazonaws.com/products/_doc" \
     -H 'Content-Type: application/json' \
     -d '{"name": "Gaming Laptop", "description": "High performance", "price": 1299}'
   
   # Search
   curl -X POST "https://your-opensearch.../products/_search" \
     -H 'Content-Type: application/json' \
     -d '{"query": {"match": {"name": "gaming"}}}'
   ```
4. Explore OpenSearch Dashboards (Kibana-like UI)

### Day 13: Redshift Basics
**Hands-on (3 hours):**
1. Create Redshift Serverless (free trial available)
2. Connect via Query Editor v2 in AWS Console
3. Create tables with proper distribution and sort keys:
   ```sql
   CREATE TABLE sales (
       sale_id INTEGER,
       sale_date DATE,
       product_id INTEGER,
       customer_id INTEGER,
       amount DECIMAL(10,2),
       region VARCHAR(50)
   )
   SORTKEY (sale_date)
   DISTKEY (product_id);
   ```
4. Load CSV data from S3 using COPY command
5. Run analytics queries, compare with PostgreSQL

### Day 14: AWS DMS — Database Migration
**Hands-on (3 hours):**
1. Setup: MySQL (source) → PostgreSQL RDS (target)
2. Create DMS Replication Instance
3. Create Source and Target Endpoints
4. Test endpoint connectivity
5. Create Migration Task: Full Load + CDC
6. Run migration, monitor progress
7. Verify data on target PostgreSQL

### Day 15: Performance Insights + CloudWatch
**Hands-on (3 hours):**
1. Enable Performance Insights on your RDS
2. Generate load:
   ```python
   import threading
   
   def heavy_query():
       conn = psycopg2.connect(...)
       for _ in range(100):
           cursor.execute("SELECT * FROM orders JOIN order_items USING(order_id) WHERE orders.user_id = %s", (random_id,))
   
   threads = [threading.Thread(target=heavy_query) for _ in range(20)]
   [t.start() for t in threads]
   ```
3. Open Performance Insights → observe DB Load
4. Find which SQL queries are causing high load
5. Create CloudWatch Alarm for CPUUtilization > 70%
6. Test the alarm

### Day 16: Secrets Manager Integration
**Hands-on (2 hours):**
1. Store RDS credentials in Secrets Manager
2. Enable automatic rotation (30-day rotation)
3. Update application to fetch credentials from Secrets Manager:
   ```python
   import boto3
   import json
   
   def get_db_connection():
       client = boto3.client('secretsmanager')
       secret = client.get_secret_value(SecretId='/prod/myapp/db-creds')
       creds = json.loads(secret['SecretString'])
       
       return psycopg2.connect(
           host=creds['host'],
           dbname=creds['dbname'],
           user=creds['username'],
           password=creds['password'],
           sslmode='require'
       )
   ```
4. Test rotation: manually rotate secret, verify app still works

---

## Phase 3: Advanced (Days 17–24)

### Day 17: RDS Proxy
**Hands-on (3 hours):**
1. Create RDS Proxy in front of your Aurora/RDS
2. Configure secrets (RDS Proxy uses Secrets Manager)
3. Update Lambda connection to use Proxy endpoint instead of RDS endpoint
4. Test: invoke Lambda rapidly (simulate 100 concurrent calls)
5. Observe: RDS Proxy handles pooling, DB sees fewer connections

### Day 18: Aurora Global Database (Theory + Architecture)
**Theory + Design (3 hours):**
Since Aurora Global Database costs money, focus on design:
1. Draw the global architecture (primary + 2 secondary regions)
2. Plan the Route 53 failover routing (Geolocation + Health Checks)
3. Write the Terraform code for Aurora Global Database (see Section 11)
4. Document: RTO/RPO numbers, promotion procedure

### Day 19: DynamoDB Advanced Patterns
**Hands-on (3 hours):**
1. Implement Single Table Design:
   - Create one table for: Users, Products, Orders, OrderItems
   - All in one table with composite PK/SK
2. Add GSI for secondary access patterns
3. Implement DynamoDB Transactions:
   ```python
   # Atomic inventory deduction + order creation
   dynamodb.transact_write(TransactItems=[
       {
           'ConditionCheck': {  # Verify stock available
               'TableName': 'EcommerceDB',
               'Key': {'PK': 'PRODUCT#p001', 'SK': 'DETAILS'},
               'ConditionExpression': 'stock_qty >= :qty',
               'ExpressionAttributeValues': {':qty': {'N': '1'}}
           }
       },
       {
           'Update': {  # Reduce stock
               'TableName': 'EcommerceDB',
               'Key': {'PK': 'PRODUCT#p001', 'SK': 'DETAILS'},
               'UpdateExpression': 'SET stock_qty = stock_qty - :qty',
               'ExpressionAttributeValues': {':qty': {'N': '1'}}
           }
       },
       {
           'Put': {  # Create order
               'TableName': 'EcommerceDB',
               'Item': {'PK': 'USER#u001', 'SK': 'ORDER#2024-01-20', 'status': 'PENDING'}
           }
       }
   ])
   ```

### Day 20: Neptune (Graph Database)
**Theory + Hands-on (3 hours):**
1. Create Neptune cluster (db.t4g.medium)
2. Connect using Gremlin console or Neptune Workbench
3. Create a social graph:
   ```groovy
   // Add users
   g.addV('Person').property('name','Alice')
   g.addV('Person').property('name','Bob')
   g.addV('Person').property('name','Charlie')
   
   // Add relationships
   g.V().has('name','Alice').addE('FOLLOWS').to(g.V().has('name','Bob'))
   g.V().has('name','Bob').addE('FOLLOWS').to(g.V().has('name','Charlie'))
   
   // Query: Who does Alice indirectly follow?
   g.V().has('name','Alice').out('FOLLOWS').out('FOLLOWS').values('name')
   // Result: ['Charlie']
   ```

### Day 21: Timestream
**Hands-on (3 hours):**
1. Create Timestream database and table
2. Write IoT-like data:
   ```python
   import boto3
   import time
   
   client = boto3.client('timestream-write')
   
   for i in range(100):
       client.write_records(
           DatabaseName='monitoring',
           TableName='server_metrics',
           Records=[{
               'Dimensions': [
                   {'Name': 'instance_id', 'Value': 'i-0abc123'},
                   {'Name': 'region', 'Value': 'us-east-1'}
               ],
               'MeasureName': 'cpu_usage',
               'MeasureValue': str(50 + (i % 30)),
               'MeasureValueType': 'DOUBLE',
               'Time': str(int(time.time() * 1000)),
               'TimeUnit': 'MILLISECONDS'
           }]
       )
       time.sleep(1)
   ```
3. Query with time-series SQL functions
4. Build a CloudWatch dashboard to visualize Timestream data

### Day 22: Redshift Advanced
**Hands-on (3 hours):**
1. Load 1 million rows into Redshift
2. Run EXPLAIN on queries — understand query plans
3. Try VACUUM and ANALYZE commands
4. Experiment with Redshift Spectrum:
   - Export data from RDS to S3 as Parquet
   - Create external schema in Redshift pointing to S3
   - Query S3 data from Redshift

### Day 23: Cost Optimization Lab
**Hands-on (3 hours):**
1. Review AWS Cost Explorer — find your most expensive database resources
2. Use AWS Trusted Advisor for database recommendations
3. Implement:
   - Schedule RDS stop/start for dev databases
   - Switch DynamoDB table to Standard-IA class
   - Right-size ElastiCache based on used_memory metric
4. Estimate monthly savings from each optimization

### Day 24: Multi-Environment Database Management
**Hands-on (3 hours):**
1. Create 3 Terraform modules: dev, staging, production configs
2. Dev:     db.t4g.micro, single-AZ, 1-day backup retention
3. Staging: db.t4g.medium, single-AZ, 7-day backup retention
4. Production: db.m6g.large, Multi-AZ, 30-day backup retention
5. Practice promoting staging database to production
6. Practice restoring production database to staging

---

## Phase 4: Production-Ready (Days 25–30)

### Day 25: Full CI/CD Pipeline for Database
**Hands-on (3 hours):**
1. Set up Flyway or Liquibase for database migrations
2. Create GitHub Actions workflow:
   - On PR: run migration on staging, run integration tests
   - On merge to main: run migration on production with approval gate
3. Practice rollback: write down/revert migration

### Day 26: DR and Backup Testing
**Hands-on (3 hours):**
Simulate a real disaster recovery scenario:
1. Take snapshot of production-like RDS
2. Start timer
3. Restore snapshot to new region (us-west-2)
4. Update connection string in a test application
5. Verify application works
6. Record your actual RTO (Recovery Time Objective achieved)
7. Document the runbook

### Day 27: Security Hardening
**Checklist for each database:**
```
RDS PostgreSQL:
  ✓ In private subnet only
  ✓ No public access (publicly_accessible = false)
  ✓ Encrypted at rest (storage_encrypted = true)
  ✓ Encrypted in transit (rds.force_ssl = 1)
  ✓ IAM authentication enabled
  ✓ Credentials in Secrets Manager with rotation
  ✓ Security group: only from app security group
  ✓ Enhanced Monitoring enabled
  ✓ Performance Insights enabled
  ✓ Slow query logging enabled
  ✓ Multi-AZ for production

DynamoDB:
  ✓ Encryption at rest: customer-managed KMS key
  ✓ VPC Endpoint (access without internet)
  ✓ PITR enabled
  ✓ DynamoDB Streams for audit trail
  ✓ IAM policy: least privilege per service
  ✓ No wildcard actions (dynamodb:* is bad practice)
```

### Day 28: Monitoring Dashboard Build
**Hands-on (3 hours):**
1. Create a comprehensive CloudWatch dashboard:
   - RDS: CPU, connections, latency, storage, replication lag
   - DynamoDB: consumed capacity, throttles, latency
   - ElastiCache: CPU, memory, evictions, connections
2. Create CloudWatch Alarms for all critical metrics
3. Set up SNS → Email/Slack notifications
4. Build a Runbook for each alarm:
   - What does this alarm mean?
   - What is the first step to investigate?
   - What are possible root causes?
   - How to resolve each cause?

### Day 29: Complete Architecture Design
**Exercise (3 hours):**
Design a complete database architecture for a payment processing system:

Requirements:
- Handle 1,000 transactions per second
- 99.99% availability
- Data must survive region failure
- Audit trail of all transactions
- Reports for finance team
- < 100ms transaction latency
- PCI-DSS compliance requirements

Draw the architecture, choose services, justify each choice.

### Day 30: Mock Interview Practice
**Practice (3 hours):**

Answer these questions out loud without looking at notes:
1. "Walk me through how you would design the database layer for a high-traffic e-commerce site"
2. "Our RDS database is at 90% CPU. What do you do?"
3. "Explain the difference between DynamoDB On-Demand and Provisioned mode"
4. "How do you migrate from an on-prem Oracle database to Aurora PostgreSQL with minimal downtime?"
5. "Our DynamoDB table is getting throttled. How do you diagnose and fix it?"
6. "Explain Aurora's storage architecture and why it's better than RDS"
7. "How do you handle secrets rotation without application downtime?"
8. "Design a global database for a social media app with users in 3 continents"

---

# SECTION 11: TERRAFORM EXAMPLES (PRODUCTION-GRADE)

## 11.1 RDS PostgreSQL — Production Setup

```hcl
# variables.tf
variable "environment" {
  description = "Deployment environment"
  type        = string
}

variable "project" {
  description = "Project name"
  type        = string
}

variable "db_instance_class" {
  description = "RDS instance class"
  type        = string
  default     = "db.m6g.large"
}

variable "db_allocated_storage" {
  description = "Initial storage in GB"
  type        = number
  default     = 100
}

variable "db_max_allocated_storage" {
  description = "Max storage for autoscaling"
  type        = number
  default     = 500
}

variable "vpc_id" {
  description = "VPC ID"
  type        = string
}

variable "private_subnet_ids" {
  description = "Private subnet IDs for DB"
  type        = list(string)
}

variable "app_security_group_id" {
  description = "Security group ID of application tier"
  type        = string
}
```

```hcl
# main.tf — RDS PostgreSQL

# KMS key for RDS encryption
resource "aws_kms_key" "rds" {
  description             = "${var.project}-${var.environment}-rds-encryption"
  deletion_window_in_days = 7
  enable_key_rotation     = true

  tags = {
    Name        = "${var.project}-${var.environment}-rds-key"
    Environment = var.environment
    Project     = var.project
  }
}

resource "aws_kms_alias" "rds" {
  name          = "alias/${var.project}-${var.environment}-rds"
  target_key_id = aws_kms_key.rds.key_id
}

# DB Subnet Group (private subnets only)
resource "aws_db_subnet_group" "main" {
  name       = "${var.project}-${var.environment}-db-subnet-group"
  subnet_ids = var.private_subnet_ids

  tags = {
    Name        = "${var.project}-${var.environment}-db-subnet-group"
    Environment = var.environment
    Project     = var.project
  }
}

# Security Group — only allow from application tier
resource "aws_security_group" "rds" {
  name        = "${var.project}-${var.environment}-rds-sg"
  description = "Allow PostgreSQL from application tier"
  vpc_id      = var.vpc_id

  ingress {
    from_port       = 5432
    to_port         = 5432
    protocol        = "tcp"
    security_groups = [var.app_security_group_id]
    description     = "PostgreSQL from application tier"
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "${var.project}-${var.environment}-rds-sg"
    Environment = var.environment
    Project     = var.project
  }
}

# Custom Parameter Group
resource "aws_db_parameter_group" "postgres15" {
  name   = "${var.project}-${var.environment}-postgres15"
  family = "postgres15"

  parameter {
    name  = "rds.force_ssl"
    value = "1"
  }

  parameter {
    name  = "log_min_duration_statement"
    value = "1000"  # Log queries > 1000ms
  }

  parameter {
    name  = "log_connections"
    value = "1"
  }

  parameter {
    name  = "log_disconnections"
    value = "1"
  }

  parameter {
    name  = "log_lock_waits"
    value = "1"
  }

  parameter {
    name  = "shared_preload_libraries"
    value = "pg_stat_statements"
  }

  tags = {
    Environment = var.environment
    Project     = var.project
  }
}

# Secrets Manager — store DB credentials
resource "random_password" "db_password" {
  length           = 32
  special          = true
  override_special = "!#$%&*()-_=+[]{}<>:?"
}

resource "aws_secretsmanager_secret" "db_credentials" {
  name                    = "/${var.environment}/${var.project}/db-credentials"
  description             = "RDS PostgreSQL credentials for ${var.project} ${var.environment}"
  recovery_window_in_days = 7

  tags = {
    Environment = var.environment
    Project     = var.project
  }
}

resource "aws_secretsmanager_secret_version" "db_credentials" {
  secret_id = aws_secretsmanager_secret.db_credentials.id
  secret_string = jsonencode({
    username = "app_user"
    password = random_password.db_password.result
    host     = aws_db_instance.main.address
    port     = aws_db_instance.main.port
    dbname   = aws_db_instance.main.db_name
    engine   = "postgres"
  })
}

# RDS Instance
resource "aws_db_instance" "main" {
  identifier = "${var.project}-${var.environment}-postgres"

  # Engine
  engine               = "postgres"
  engine_version       = "15.4"
  instance_class       = var.db_instance_class
  parameter_group_name = aws_db_parameter_group.postgres15.name

  # Storage
  storage_type              = "gp3"
  allocated_storage         = var.db_allocated_storage
  max_allocated_storage     = var.db_max_allocated_storage  # Auto-scaling
  storage_encrypted         = true
  kms_key_id                = aws_kms_key.rds.arn

  # Database
  db_name  = replace("${var.project}_${var.environment}", "-", "_")
  username = "app_user"
  password = random_password.db_password.result

  # Network
  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.rds.id]
  publicly_accessible    = false  # NEVER true in production

  # High Availability
  multi_az = var.environment == "production" ? true : false

  # Backup
  backup_retention_period   = var.environment == "production" ? 30 : 7
  backup_window             = "03:00-04:00"
  copy_tags_to_snapshot     = true
  delete_automated_backups  = false

  # Maintenance
  maintenance_window         = "Mon:04:00-Mon:05:00"
  auto_minor_version_upgrade = true
  apply_immediately          = var.environment != "production"

  # Monitoring
  monitoring_interval          = 60  # Enhanced Monitoring every 60s
  monitoring_role_arn          = aws_iam_role.rds_monitoring.arn
  performance_insights_enabled = true
  performance_insights_kms_key_id = aws_kms_key.rds.arn
  performance_insights_retention_period = 7  # 7 days free; 731 days = paid

  # Logging
  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]

  # IAM Auth
  iam_database_authentication_enabled = true

  # Deletion Protection (always true in production)
  deletion_protection = var.environment == "production" ? true : false
  skip_final_snapshot = var.environment != "production"
  final_snapshot_identifier = var.environment == "production" ? "${var.project}-${var.environment}-final-snapshot" : null

  tags = {
    Name        = "${var.project}-${var.environment}-postgres"
    Environment = var.environment
    Project     = var.project
  }

  lifecycle {
    prevent_destroy = true  # Uncomment for production
    ignore_changes  = [password]  # Managed by Secrets Manager rotation
  }
}

# Enhanced Monitoring IAM Role
resource "aws_iam_role" "rds_monitoring" {
  name = "${var.project}-${var.environment}-rds-monitoring"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "monitoring.rds.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "rds_monitoring" {
  role       = aws_iam_role.rds_monitoring.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonRDSEnhancedMonitoringRole"
}

# Read Replica (production only)
resource "aws_db_instance" "read_replica" {
  count = var.environment == "production" ? 1 : 0

  identifier             = "${var.project}-${var.environment}-postgres-replica-1"
  replicate_source_db    = aws_db_instance.main.identifier
  instance_class         = var.db_instance_class
  vpc_security_group_ids = [aws_security_group.rds.id]
  publicly_accessible    = false

  parameter_group_name             = aws_db_parameter_group.postgres15.name
  performance_insights_enabled     = true
  monitoring_interval              = 60
  monitoring_role_arn              = aws_iam_role.rds_monitoring.arn
  auto_minor_version_upgrade       = true

  skip_final_snapshot = true

  tags = {
    Name        = "${var.project}-${var.environment}-postgres-replica-1"
    Environment = var.environment
    Project     = var.project
    Role        = "read-replica"
  }
}

# RDS Proxy
resource "aws_db_proxy" "main" {
  count = var.environment == "production" ? 1 : 0

  name                   = "${var.project}-${var.environment}-rds-proxy"
  debug_logging          = false
  engine_family          = "POSTGRESQL"
  idle_client_timeout    = 1800
  require_tls            = true
  role_arn               = aws_iam_role.rds_proxy.arn
  vpc_security_group_ids = [aws_security_group.rds.id]
  vpc_subnet_ids         = var.private_subnet_ids

  auth {
    auth_scheme = "SECRETS"
    iam_auth    = "REQUIRED"
    secret_arn  = aws_secretsmanager_secret.db_credentials.arn
  }

  tags = {
    Name        = "${var.project}-${var.environment}-rds-proxy"
    Environment = var.environment
    Project     = var.project
  }
}

resource "aws_db_proxy_default_target_group" "main" {
  count    = var.environment == "production" ? 1 : 0
  db_proxy_name = aws_db_proxy.main[0].name

  connection_pool_config {
    connection_borrow_timeout    = 120
    max_connections_percent      = 100
    max_idle_connections_percent = 50
  }
}

resource "aws_db_proxy_target" "main" {
  count                 = var.environment == "production" ? 1 : 0
  db_instance_identifier = aws_db_instance.main.identifier
  db_proxy_name          = aws_db_proxy.main[0].name
  target_group_name      = aws_db_proxy_default_target_group.main[0].name
}
```

---

## 11.2 Aurora PostgreSQL — Serverless v2

```hcl
# Aurora PostgreSQL Serverless v2

resource "aws_rds_cluster" "aurora" {
  cluster_identifier = "${var.project}-${var.environment}-aurora"

  # Engine
  engine         = "aurora-postgresql"
  engine_version = "15.4"
  engine_mode    = "provisioned"  # Serverless v2 uses "provisioned" mode

  # Storage
  storage_encrypted = true
  kms_key_id        = aws_kms_key.rds.arn

  # Database
  database_name   = replace("${var.project}_${var.environment}", "-", "_")
  master_username = "app_user"
  master_password = random_password.db_password.result

  # Network
  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.rds.id]

  # Backup
  backup_retention_period      = var.environment == "production" ? 30 : 7
  preferred_backup_window      = "03:00-04:00"
  preferred_maintenance_window = "Mon:04:00-Mon:05:00"
  copy_tags_to_snapshot        = true

  # Logging
  enabled_cloudwatch_logs_exports = ["postgresql"]

  # IAM
  iam_database_authentication_enabled = true

  # Serverless v2 scaling configuration
  serverlessv2_scaling_configuration {
    min_capacity = var.environment == "production" ? 1.0 : 0.5
    max_capacity = var.environment == "production" ? 64.0 : 4.0
  }

  deletion_protection = var.environment == "production" ? true : false
  skip_final_snapshot = var.environment != "production"
  final_snapshot_identifier = var.environment == "production" ? "${var.project}-${var.environment}-aurora-final" : null

  tags = {
    Name        = "${var.project}-${var.environment}-aurora"
    Environment = var.environment
    Project     = var.project
  }
}

# Writer instance
resource "aws_rds_cluster_instance" "writer" {
  identifier         = "${var.project}-${var.environment}-aurora-writer"
  cluster_identifier = aws_rds_cluster.aurora.id
  instance_class     = "db.serverless"  # Serverless v2 instance class
  engine             = aws_rds_cluster.aurora.engine
  engine_version     = aws_rds_cluster.aurora.engine_version

  publicly_accessible          = false
  performance_insights_enabled = true
  monitoring_interval          = 60
  monitoring_role_arn          = aws_iam_role.rds_monitoring.arn
  auto_minor_version_upgrade   = true

  tags = {
    Name        = "${var.project}-${var.environment}-aurora-writer"
    Environment = var.environment
    Role        = "writer"
    Project     = var.project
  }
}

# Reader instance (production only)
resource "aws_rds_cluster_instance" "reader" {
  count = var.environment == "production" ? 1 : 0

  identifier         = "${var.project}-${var.environment}-aurora-reader-1"
  cluster_identifier = aws_rds_cluster.aurora.id
  instance_class     = "db.serverless"
  engine             = aws_rds_cluster.aurora.engine
  engine_version     = aws_rds_cluster.aurora.engine_version

  publicly_accessible        = false
  performance_insights_enabled = true
  monitoring_interval        = 60
  monitoring_role_arn        = aws_iam_role.rds_monitoring.arn

  tags = {
    Name        = "${var.project}-${var.environment}-aurora-reader-1"
    Environment = var.environment
    Role        = "reader"
    Project     = var.project
  }
}

# Outputs
output "aurora_cluster_endpoint" {
  value       = aws_rds_cluster.aurora.endpoint
  description = "Aurora writer endpoint"
}

output "aurora_reader_endpoint" {
  value       = aws_rds_cluster.aurora.reader_endpoint
  description = "Aurora reader endpoint (load-balanced across readers)"
}
```

---

## 11.3 Amazon DynamoDB — Production Table

```hcl
# DynamoDB Table with all production features

resource "aws_dynamodb_table" "ecommerce" {
  name         = "${var.project}-${var.environment}-ecommerce"
  billing_mode = var.environment == "production" ? "PROVISIONED" : "PAY_PER_REQUEST"

  # Primary key (composite)
  hash_key  = "PK"
  range_key = "SK"

  # Provisioned capacity (production only — managed by Auto Scaling)
  read_capacity  = var.environment == "production" ? 100 : null
  write_capacity = var.environment == "production" ? 50 : null

  # Key attributes
  attribute {
    name = "PK"
    type = "S"
  }

  attribute {
    name = "SK"
    type = "S"
  }

  # GSI attributes
  attribute {
    name = "GSI1PK"
    type = "S"
  }

  attribute {
    name = "GSI1SK"
    type = "S"
  }

  attribute {
    name = "status"
    type = "S"
  }

  attribute {
    name = "created_at"
    type = "S"
  }

  # Global Secondary Indexes
  global_secondary_index {
    name               = "GSI1"
    hash_key           = "GSI1PK"
    range_key          = "GSI1SK"
    projection_type    = "ALL"
    read_capacity      = var.environment == "production" ? 50 : null
    write_capacity     = var.environment == "production" ? 25 : null
  }

  global_secondary_index {
    name               = "StatusIndex"
    hash_key           = "status"
    range_key          = "created_at"
    projection_type    = "INCLUDE"
    non_key_attributes = ["PK", "SK", "user_id", "total_amount"]
    read_capacity      = var.environment == "production" ? 25 : null
    write_capacity     = var.environment == "production" ? 10 : null
  }

  # TTL
  ttl {
    attribute_name = "ttl"
    enabled        = true
  }

  # DynamoDB Streams (for Lambda triggers)
  stream_enabled   = true
  stream_view_type = "NEW_AND_OLD_IMAGES"

  # Point-in-time recovery
  point_in_time_recovery {
    enabled = true
  }

  # Encryption
  server_side_encryption {
    enabled     = true
    kms_key_arn = aws_kms_key.dynamodb.arn
  }

  # Table class
  table_class = "STANDARD"

  tags = {
    Name        = "${var.project}-${var.environment}-ecommerce"
    Environment = var.environment
    Project     = var.project
  }

  lifecycle {
    prevent_destroy = true
  }
}

# Auto Scaling for DynamoDB (production only)
resource "aws_appautoscaling_target" "dynamodb_read" {
  count = var.environment == "production" ? 1 : 0

  max_capacity       = 1000
  min_capacity       = 50
  resource_id        = "table/${aws_dynamodb_table.ecommerce.name}"
  scalable_dimension = "dynamodb:table:ReadCapacityUnits"
  service_namespace  = "dynamodb"
}

resource "aws_appautoscaling_policy" "dynamodb_read" {
  count = var.environment == "production" ? 1 : 0

  name               = "${var.project}-${var.environment}-dynamodb-read-autoscaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.dynamodb_read[0].resource_id
  scalable_dimension = aws_appautoscaling_target.dynamodb_read[0].scalable_dimension
  service_namespace  = aws_appautoscaling_target.dynamodb_read[0].service_namespace

  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "DynamoDBReadCapacityUtilization"
    }
    target_value = 70  # Scale when utilization > 70%
  }
}

resource "aws_appautoscaling_target" "dynamodb_write" {
  count = var.environment == "production" ? 1 : 0

  max_capacity       = 500
  min_capacity       = 25
  resource_id        = "table/${aws_dynamodb_table.ecommerce.name}"
  scalable_dimension = "dynamodb:table:WriteCapacityUnits"
  service_namespace  = "dynamodb"
}

resource "aws_appautoscaling_policy" "dynamodb_write" {
  count = var.environment == "production" ? 1 : 0

  name               = "${var.project}-${var.environment}-dynamodb-write-autoscaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.dynamodb_write[0].resource_id
  scalable_dimension = aws_appautoscaling_target.dynamodb_write[0].scalable_dimension
  service_namespace  = aws_appautoscaling_target.dynamodb_write[0].service_namespace

  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "DynamoDBWriteCapacityUtilization"
    }
    target_value = 70
  }
}

# KMS key for DynamoDB
resource "aws_kms_key" "dynamodb" {
  description             = "${var.project}-${var.environment}-dynamodb-encryption"
  deletion_window_in_days = 7
  enable_key_rotation     = true

  tags = {
    Name        = "${var.project}-${var.environment}-dynamodb-key"
    Environment = var.environment
    Project     = var.project
  }
}
```

---

## 11.4 Amazon ElastiCache Redis — Production Cluster

```hcl
# ElastiCache Redis Replication Group

resource "aws_elasticache_subnet_group" "main" {
  name       = "${var.project}-${var.environment}-redis-subnet-group"
  subnet_ids = var.private_subnet_ids

  tags = {
    Name        = "${var.project}-${var.environment}-redis-subnet-group"
    Environment = var.environment
    Project     = var.project
  }
}

resource "aws_security_group" "redis" {
  name        = "${var.project}-${var.environment}-redis-sg"
  description = "Allow Redis from application tier"
  vpc_id      = var.vpc_id

  ingress {
    from_port       = 6379
    to_port         = 6379
    protocol        = "tcp"
    security_groups = [var.app_security_group_id]
    description     = "Redis from application tier"
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "${var.project}-${var.environment}-redis-sg"
    Environment = var.environment
    Project     = var.project
  }
}

resource "aws_elasticache_parameter_group" "redis7" {
  name   = "${var.project}-${var.environment}-redis7"
  family = "redis7"

  parameter {
    name  = "maxmemory-policy"
    value = "allkeys-lru"  # Evict least recently used keys when memory full
  }

  parameter {
    name  = "notify-keyspace-events"
    value = "Ex"  # Notify on key expiry events
  }
}

resource "aws_elasticache_replication_group" "main" {
  replication_group_id = "${var.project}-${var.environment}-redis"
  description          = "${var.project} ${var.environment} Redis cluster"

  # Node configuration
  node_type            = var.environment == "production" ? "cache.r7g.large" : "cache.t4g.micro"
  num_cache_clusters   = var.environment == "production" ? 3 : 1  # 1 primary + 2 replicas

  # Engine
  engine               = "redis"
  engine_version       = "7.1"
  parameter_group_name = aws_elasticache_parameter_group.redis7.name
  port                 = 6379

  # Network
  subnet_group_name  = aws_elasticache_subnet_group.main.name
  security_group_ids = [aws_security_group.redis.id]

  # High Availability
  automatic_failover_enabled = var.environment == "production" ? true : false
  multi_az_enabled           = var.environment == "production" ? true : false

  # Encryption
  at_rest_encryption_enabled  = true
  transit_encryption_enabled  = true
  kms_key_id                  = aws_kms_key.redis.arn

  # Maintenance
  maintenance_window    = "Mon:05:00-Mon:06:00"
  snapshot_window       = "04:00-05:00"
  snapshot_retention_limit = var.environment == "production" ? 7 : 1

  # Auth token (password)
  auth_token = random_password.redis_auth_token.result

  apply_immediately = var.environment != "production"

  tags = {
    Name        = "${var.project}-${var.environment}-redis"
    Environment = var.environment
    Project     = var.project
  }
}

resource "random_password" "redis_auth_token" {
  length  = 32
  special = false  # Redis auth token cannot have special characters
}

resource "aws_kms_key" "redis" {
  description         = "${var.project}-${var.environment}-redis-encryption"
  enable_key_rotation = true

  tags = {
    Name        = "${var.project}-${var.environment}-redis-key"
    Environment = var.environment
    Project     = var.project
  }
}

# Store Redis auth token in Secrets Manager
resource "aws_secretsmanager_secret" "redis_auth" {
  name = "/${var.environment}/${var.project}/redis-auth"

  tags = {
    Environment = var.environment
    Project     = var.project
  }
}

resource "aws_secretsmanager_secret_version" "redis_auth" {
  secret_id = aws_secretsmanager_secret.redis_auth.id
  secret_string = jsonencode({
    host       = aws_elasticache_replication_group.main.primary_endpoint_address
    port       = 6379
    auth_token = random_password.redis_auth_token.result
  })
}
```

---

## 11.5 Amazon DocumentDB — Production Cluster

```hcl
resource "aws_docdb_subnet_group" "main" {
  name       = "${var.project}-${var.environment}-docdb-subnet-group"
  subnet_ids = var.private_subnet_ids

  tags = {
    Name        = "${var.project}-${var.environment}-docdb-subnet-group"
    Environment = var.environment
    Project     = var.project
  }
}

resource "aws_security_group" "docdb" {
  name        = "${var.project}-${var.environment}-docdb-sg"
  description = "Allow DocumentDB from application tier"
  vpc_id      = var.vpc_id

  ingress {
    from_port       = 27017
    to_port         = 27017
    protocol        = "tcp"
    security_groups = [var.app_security_group_id]
    description     = "DocumentDB from application tier"
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "${var.project}-${var.environment}-docdb-sg"
    Environment = var.environment
    Project     = var.project
  }
}

resource "aws_docdb_cluster_parameter_group" "main" {
  name   = "${var.project}-${var.environment}-docdb-params"
  family = "docdb5.0"

  parameter {
    name  = "tls"
    value = "enabled"
  }

  parameter {
    name  = "audit_logs"
    value = "all"
  }
}

resource "aws_docdb_cluster" "main" {
  cluster_identifier      = "${var.project}-${var.environment}-docdb"
  engine                  = "docdb"
  engine_version          = "5.0.0"
  master_username         = "app_user"
  master_password         = random_password.docdb_password.result
  db_subnet_group_name    = aws_docdb_subnet_group.main.name
  vpc_security_group_ids  = [aws_security_group.docdb.id]
  db_cluster_parameter_group_name = aws_docdb_cluster_parameter_group.main.name

  # Storage
  storage_encrypted = true
  kms_key_id        = aws_kms_key.docdb.arn

  # Backup
  backup_retention_period      = var.environment == "production" ? 30 : 7
  preferred_backup_window      = "03:00-04:00"
  preferred_maintenance_window = "Mon:04:00-Mon:05:00"

  # Logging
  enabled_cloudwatch_logs_exports = ["audit", "profiler"]

  deletion_protection = var.environment == "production" ? true : false
  skip_final_snapshot = var.environment != "production"
  final_snapshot_identifier = var.environment == "production" ? "${var.project}-${var.environment}-docdb-final" : null

  tags = {
    Name        = "${var.project}-${var.environment}-docdb"
    Environment = var.environment
    Project     = var.project
  }
}

resource "aws_docdb_cluster_instance" "instances" {
  count              = var.environment == "production" ? 3 : 1
  identifier         = "${var.project}-${var.environment}-docdb-${count.index}"
  cluster_identifier = aws_docdb_cluster.main.id
  instance_class     = var.environment == "production" ? "db.r6g.large" : "db.t4g.medium"

  auto_minor_version_upgrade = true

  tags = {
    Name        = "${var.project}-${var.environment}-docdb-${count.index}"
    Environment = var.environment
    Project     = var.project
  }
}

resource "random_password" "docdb_password" {
  length  = 32
  special = false  # DocumentDB password cannot have certain special chars
}

resource "aws_kms_key" "docdb" {
  description         = "${var.project}-${var.environment}-docdb-encryption"
  enable_key_rotation = true

  tags = {
    Name        = "${var.project}-${var.environment}-docdb-key"
    Environment = var.environment
    Project     = var.project
  }
}
```

---

## 11.6 Amazon OpenSearch — Production Domain

```hcl
resource "aws_opensearch_domain" "main" {
  domain_name    = "${var.project}-${var.environment}"
  engine_version = "OpenSearch_2.11"

  # Cluster configuration
  cluster_config {
    instance_type            = var.environment == "production" ? "r6g.large.search" : "t3.small.search"
    instance_count           = var.environment == "production" ? 3 : 1

    dedicated_master_enabled = var.environment == "production" ? true : false
    dedicated_master_type    = var.environment == "production" ? "r6g.large.search" : null
    dedicated_master_count   = var.environment == "production" ? 3 : null

    zone_awareness_enabled = var.environment == "production" ? true : false
    zone_awareness_config {
      availability_zone_count = var.environment == "production" ? 3 : null
    }
  }

  # Storage
  ebs_options {
    ebs_enabled = true
    volume_type = "gp3"
    volume_size = var.environment == "production" ? 100 : 10
    throughput  = 125
    iops        = 3000
  }

  # Network (VPC deployment for production)
  vpc_options {
    subnet_ids         = var.environment == "production" ? var.private_subnet_ids : [var.private_subnet_ids[0]]
    security_group_ids = [aws_security_group.opensearch.id]
  }

  # Encryption
  encrypt_at_rest {
    enabled    = true
    kms_key_id = aws_kms_key.opensearch.arn
  }

  node_to_node_encryption {
    enabled = true
  }

  domain_endpoint_options {
    enforce_https       = true
    tls_security_policy = "Policy-Min-TLS-1-2-2019-07"
  }

  # Access control
  advanced_security_options {
    enabled                        = true
    anonymous_auth_enabled         = false
    internal_user_database_enabled = true
    master_user_options {
      master_user_name     = "admin"
      master_user_password = random_password.opensearch_admin.result
    }
  }

  # Snapshots
  snapshot_options {
    automated_snapshot_start_hour = 3
  }

  # Logging
  log_publishing_options {
    cloudwatch_log_group_arn = aws_cloudwatch_log_group.opensearch_search_slow.arn
    log_type                 = "SEARCH_SLOW_LOGS"
  }

  log_publishing_options {
    cloudwatch_log_group_arn = aws_cloudwatch_log_group.opensearch_index_slow.arn
    log_type                 = "INDEX_SLOW_LOGS"
  }

  log_publishing_options {
    cloudwatch_log_group_arn = aws_cloudwatch_log_group.opensearch_application.arn
    log_type                 = "ES_APPLICATION_LOGS"
  }

  tags = {
    Name        = "${var.project}-${var.environment}-opensearch"
    Environment = var.environment
    Project     = var.project
  }
}

resource "aws_security_group" "opensearch" {
  name        = "${var.project}-${var.environment}-opensearch-sg"
  description = "Allow OpenSearch from application tier"
  vpc_id      = var.vpc_id

  ingress {
    from_port       = 443
    to_port         = 443
    protocol        = "tcp"
    security_groups = [var.app_security_group_id]
    description     = "HTTPS from application tier"
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name        = "${var.project}-${var.environment}-opensearch-sg"
    Environment = var.environment
    Project     = var.project
  }
}

resource "aws_cloudwatch_log_group" "opensearch_search_slow" {
  name              = "/aws/opensearch/domains/${var.project}-${var.environment}/search-slow-logs"
  retention_in_days = 30
}

resource "aws_cloudwatch_log_group" "opensearch_index_slow" {
  name              = "/aws/opensearch/domains/${var.project}-${var.environment}/index-slow-logs"
  retention_in_days = 30
}

resource "aws_cloudwatch_log_group" "opensearch_application" {
  name              = "/aws/opensearch/domains/${var.project}-${var.environment}/application-logs"
  retention_in_days = 30
}

resource "random_password" "opensearch_admin" {
  length      = 32
  special     = true
  min_upper   = 1
  min_lower   = 1
  min_numeric = 1
  min_special = 1
}

resource "aws_kms_key" "opensearch" {
  description         = "${var.project}-${var.environment}-opensearch-encryption"
  enable_key_rotation = true

  tags = {
    Name        = "${var.project}-${var.environment}-opensearch-key"
    Environment = var.environment
    Project     = var.project
  }
}

# Outputs
output "opensearch_endpoint" {
  value       = aws_opensearch_domain.main.endpoint
  description = "OpenSearch domain endpoint"
}
```

---

## 11.7 CloudWatch Alarms for Databases

```hcl
# locals.tf — Database alarms configuration
locals {
  rds_alarms = {
    cpu_high = {
      metric_name = "CPUUtilization"
      threshold   = 80
      description = "RDS CPU above 80% for 10 minutes"
    }
    connections_high = {
      metric_name = "DatabaseConnections"
      threshold   = 200
      description = "RDS connections approaching limit"
    }
    free_storage_low = {
      metric_name         = "FreeStorageSpace"
      threshold           = 10737418240  # 10GB in bytes
      comparison_operator = "LessThanThreshold"
      description         = "RDS free storage below 10GB"
    }
    replica_lag_high = {
      metric_name = "ReplicaLag"
      threshold   = 30
      description = "RDS replica lag above 30 seconds"
    }
  }
}

resource "aws_cloudwatch_metric_alarm" "rds_cpu" {
  alarm_name          = "${var.project}-${var.environment}-rds-cpu-high"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/RDS"
  period              = 300
  statistic           = "Average"
  threshold           = 80
  alarm_description   = "RDS CPU above 80% for 10 minutes"
  treat_missing_data  = "notBreaching"

  dimensions = {
    DBInstanceIdentifier = aws_db_instance.main.id
  }

  alarm_actions = [var.sns_alert_topic_arn]
  ok_actions    = [var.sns_alert_topic_arn]
}

resource "aws_cloudwatch_metric_alarm" "dynamodb_throttles" {
  alarm_name          = "${var.project}-${var.environment}-dynamodb-throttles"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = "ThrottledRequests"
  namespace           = "AWS/DynamoDB"
  period              = 60
  statistic           = "Sum"
  threshold           = 0
  alarm_description   = "DynamoDB requests being throttled"
  treat_missing_data  = "notBreaching"

  dimensions = {
    TableName = aws_dynamodb_table.ecommerce.name
  }

  alarm_actions = [var.sns_alert_topic_arn]
}

resource "aws_cloudwatch_metric_alarm" "redis_evictions" {
  alarm_name          = "${var.project}-${var.environment}-redis-evictions"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 1
  metric_name         = "Evictions"
  namespace           = "AWS/ElastiCache"
  period              = 300
  statistic           = "Sum"
  threshold           = 0
  alarm_description   = "Redis cache evictions detected — cache may be undersized"
  treat_missing_data  = "notBreaching"

  dimensions = {
    ReplicationGroupId = aws_elasticache_replication_group.main.id
  }

  alarm_actions = [var.sns_alert_topic_arn]
}
```

---

## 11.8 Terraform Outputs

```hcl
# outputs.tf

output "rds_endpoint" {
  value       = aws_db_instance.main.address
  description = "RDS PostgreSQL endpoint (write)"
  sensitive   = false
}

output "rds_read_replica_endpoint" {
  value       = length(aws_db_instance.read_replica) > 0 ? aws_db_instance.read_replica[0].address : null
  description = "RDS read replica endpoint"
}

output "rds_proxy_endpoint" {
  value       = length(aws_db_proxy.main) > 0 ? aws_db_proxy.main[0].endpoint : null
  description = "RDS Proxy endpoint (for Lambda/serverless)"
}

output "db_secret_arn" {
  value       = aws_secretsmanager_secret.db_credentials.arn
  description = "ARN of the database credentials secret"
}

output "redis_endpoint" {
  value       = aws_elasticache_replication_group.main.primary_endpoint_address
  description = "Redis primary endpoint"
}

output "redis_reader_endpoint" {
  value       = aws_elasticache_replication_group.main.reader_endpoint_address
  description = "Redis reader endpoint (load-balanced)"
}

output "dynamodb_table_name" {
  value       = aws_dynamodb_table.ecommerce.name
  description = "DynamoDB table name"
}

output "dynamodb_table_arn" {
  value       = aws_dynamodb_table.ecommerce.arn
  description = "DynamoDB table ARN"
}

output "dynamodb_stream_arn" {
  value       = aws_dynamodb_table.ecommerce.stream_arn
  description = "DynamoDB stream ARN (for Lambda trigger)"
}
```

---

## 11.9 Terraform Backend Configuration

```hcl
# backend.tf — Remote state with locking

terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.5"
    }
  }

  backend "s3" {
    bucket         = "your-company-terraform-state"
    key            = "databases/production/terraform.tfstate"
    region         = "us-east-1"
    encrypt        = true
    kms_key_id     = "arn:aws:kms:us-east-1:123456789:key/your-kms-key-id"
    dynamodb_table = "terraform-state-lock"
  }
}

provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      ManagedBy   = "Terraform"
      Project     = var.project
      Environment = var.environment
      Repository  = "https://github.com/yourcompany/infrastructure"
    }
  }
}
```

---

## 11.10 terraform.tfvars Examples

```hcl
# environments/production/terraform.tfvars
environment           = "production"
project               = "ecommerce"
aws_region            = "us-east-1"
vpc_id                = "vpc-0abc12345"
private_subnet_ids    = ["subnet-0aaa1111", "subnet-0bbb2222", "subnet-0ccc3333"]
app_security_group_id = "sg-0app12345"
db_instance_class     = "db.m6g.xlarge"
db_allocated_storage  = 500
db_max_allocated_storage = 2000
sns_alert_topic_arn   = "arn:aws:sns:us-east-1:123:prod-alerts"
```

```hcl
# environments/staging/terraform.tfvars
environment           = "staging"
project               = "ecommerce"
aws_region            = "us-east-1"
vpc_id                = "vpc-0staging12"
private_subnet_ids    = ["subnet-0sss1111", "subnet-0ttt2222"]
app_security_group_id = "sg-0staging45"
db_instance_class     = "db.t4g.medium"
db_allocated_storage  = 50
db_max_allocated_storage = 200
sns_alert_topic_arn   = "arn:aws:sns:us-east-1:123:staging-alerts"
```

---

*End of Part 3 — Sections 9–11*

**All sections of the AWS Databases Complete Guide are now covered:**
- Part 1: Sections 1–4 (Fundamentals, Schema, How Data is Stored, Database Types)
- Part 2: Sections 5–8 (AWS Services, Selection Guide, Architecture Examples, Operations)
- Part 3: Sections 9–11 (Cost, 30-Day Roadmap, Terraform Examples)
