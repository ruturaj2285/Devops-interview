# AWS Databases Complete Guide — Master Index
## From Basic to Advanced | AWS Cloud Databases

---

## FILE INDEX

### [aws_databases_guide_part1.md](aws_databases_guide_part1.md)
**Sections 1–4: Foundations**

**Section 1: Database Basics**
- What is a database, database engine, server
- Key terms: table, row, column, schema, index, query, transaction
- Structured vs semi-structured vs unstructured data
- SQL vs NoSQL comparison
- OLTP vs OLAP comparison
- ACID properties (Atomicity, Consistency, Isolation, Durability) with examples
- Consistency, availability, durability explained
- Backup, replication, failover explained

**Section 2: Schema and Table Basics**
- What is a schema, table, row, column
- Primary key types (surrogate, natural, composite)
- Foreign key with relationship diagram
- Index types: B-Tree, Hash, GIN, BRIN, Partial
- Partitioning: range, list, hash, composite
- Normalization vs denormalization
- Complete e-commerce schema:
  - `users` table
  - `products` table
  - `orders` table
  - `order_items` table
  - `payments` table

**Section 3: How Data is Stored**
- Frontend → API → Database flow (with Python/FastAPI code)
- SQL CRUD operations (INSERT, SELECT, UPDATE, DELETE)
- NoSQL document example (DynamoDB)
- How an order is actually saved end-to-end

**Section 4: Types of Databases**
- 10 database types with internals, use cases, pros/cons:
  1. Relational (SQL)
  2. Key-Value
  3. Document
  4. In-Memory
  5. Graph
  6. Wide-Column
  7. Time-Series
  8. Search / Full-Text
  9. Data Warehouse
  10. Vector / AI
- Comparison table: all 10 types

---

### [aws_databases_guide_part2.md](aws_databases_guide_part2.md)
**Sections 5–8: AWS Services, Selection, Architecture, Operations**

**Section 5: AWS Database Services (Complete Reference)**
- 5.1 Amazon RDS — PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, Db2
- 5.2 Amazon Aurora — architecture, Serverless v2, Global Database, Backtrack
- 5.3 Amazon DynamoDB — data model, GSI, capacity modes, Streams, Global Tables, Transactions, TTL, DAX
- 5.4 Amazon DocumentDB — MongoDB-compatible managed database
- 5.5 Amazon Keyspaces — Apache Cassandra compatible
- 5.6 Amazon ElastiCache — Redis data structures, cluster modes, Memcached
- 5.7 Amazon MemoryDB for Redis — durable Redis as primary database
- 5.8 Amazon Neptune — graph database, Gremlin, openCypher queries
- 5.9 Amazon Timestream — time-series, storage tiers, time-series SQL
- 5.10 Amazon Redshift — columnar storage, distribution styles, Spectrum, Serverless
- 5.11 Amazon OpenSearch Service — full-text search, log analytics
- 5.12 Amazon RDS Proxy — connection pooling for serverless
- 5.13 AWS DMS — database migration, CDC, Schema Conversion Tool

**Section 6: AWS Database Selection Guide**
- Quick decision table (15 use cases → best service)
- Decision flowchart
- Architecture recommendations by workload: e-commerce, fintech, IoT

**Section 7: Practical Architecture Examples**
- 7.1 Scalable e-commerce backend
- 7.2 Multi-layer caching architecture
- 7.3 Event-driven database architecture
- 7.4 High availability RDS architecture
- 7.5 DynamoDB Single-Table Design example
- 7.6 Global database architecture (multi-region)
- 7.7 Data lake + Redshift analytics architecture
- 7.8 Microservices database-per-service pattern

**Section 8: Database Operations**
- 8.1 Backups — automated, manual snapshots, PITR, DynamoDB
- 8.2 Read replicas — when to use, replica lag, routing strategy
- 8.3 Multi-AZ failover — how it works, testing, Python retry logic
- 8.4 Database encryption — at rest, in transit, unencrypted to encrypted
- 8.5 Database authentication — IAM auth, Secrets Manager rotation
- 8.6 Performance Insights — DB load, wait events, SQL visibility
- 8.7 Parameter groups — key PostgreSQL parameters
- 8.8 CloudWatch monitoring — key metrics for RDS, DynamoDB, ElastiCache
- 8.9 Slow query logging — enable, query, CloudWatch Insights
- 8.10 DB Subnet Groups — multi-AZ configuration
- 8.11 VPC security — security group rules for databases
- 8.12 AWS Glue and ETL — RDS → S3 → Redshift pipeline

---

### [aws_databases_guide_part3.md](aws_databases_guide_part3.md)
**Sections 9–11: Cost, Roadmap, Terraform**

**Section 9: AWS Database Costs — Complete Breakdown**
- 9.1 RDS cost components — instance, storage, backup, data transfer, licensing
  - Monthly cost example with Reserved Instance savings
- 9.2 Aurora cost — instance, storage (standard vs I/O Optimized), Serverless v2 savings
- 9.3 DynamoDB cost — On-Demand vs Provisioned, RCU/WCU pricing, storage tiers
  - Break-even analysis: when is each mode cheaper?
- 9.4 ElastiCache cost — node pricing, cluster mode, data tiering
- 9.5 Redshift cost — provisioned cluster, Serverless, Spectrum per-TB cost
- 9.6 Cost optimization strategies — instance right-sizing, Reserved Instances, storage, TTL, tagging
- 9.7 Cost tagging strategy — tags for Cost Explorer and chargeback

**Section 10: 30-Day Learning Roadmap**
- Phase 1 — Foundation (Days 1–7):
  - Day 1: Database fundamentals review, e-commerce schema
  - Day 2: Indexes and query performance (EXPLAIN ANALYZE)
  - Day 3: Create RDS via AWS Console and connect
  - Day 4: Multi-AZ, Read Replicas, Backups hands-on
  - Day 5: RDS Security — private subnet, bastion, IAM auth, SSL
  - Day 6: DynamoDB basics — create table, put/get/query items
  - Day 7: DynamoDB advanced — GSI, Streams, Lambda trigger, TTL, PITR

- Phase 2 — Intermediate (Days 8–16):
  - Day 8: Aurora PostgreSQL cluster, endpoints, failover test
  - Day 9: Aurora Serverless v2 — scale-up/down observation
  - Day 10: ElastiCache Redis setup and all key Redis commands
  - Day 11: Implement caching layer (Python cache-aside pattern)
  - Day 12: OpenSearch — create domain, index docs, full-text search
  - Day 13: Redshift — create, load CSV from S3, analytics queries
  - Day 14: AWS DMS — MySQL to PostgreSQL migration with CDC
  - Day 15: Performance Insights + CloudWatch alarms
  - Day 16: Secrets Manager rotation + application integration

- Phase 3 — Advanced (Days 17–24):
  - Day 17: RDS Proxy — connection pooling for Lambda
  - Day 18: Aurora Global Database design and Terraform
  - Day 19: DynamoDB Single Table Design + Transactions
  - Day 20: Neptune graph database — social graph traversal
  - Day 21: Timestream — IoT data ingestion and time-series queries
  - Day 22: Redshift advanced — EXPLAIN, VACUUM, Spectrum
  - Day 23: Cost optimization lab — right-sizing, Reserved, tags
  - Day 24: Multi-environment database management with Terraform

- Phase 4 — Production-Ready (Days 25–30):
  - Day 25: CI/CD pipeline for database migrations (Flyway/Liquibase)
  - Day 26: DR and backup testing — RTO measurement
  - Day 27: Security hardening checklist
  - Day 28: Monitoring dashboard + CloudWatch alarms + runbooks
  - Day 29: Complete architecture design exercise (payment system)
  - Day 30: Mock interview practice (8 questions, answer out loud)

**Section 11: Terraform Examples (Production-Grade)**
- 11.1 RDS PostgreSQL — full production setup:
  - KMS encryption key
  - DB subnet group
  - Security group (app tier only)
  - Custom parameter group (SSL, slow query logs, pg_stat_statements)
  - Secrets Manager with random password
  - RDS instance with: gp3 storage, Multi-AZ, PITR, Enhanced Monitoring, Performance Insights, IAM auth, deletion protection
  - Read replica (production only)
  - RDS Proxy with connection pooling

- 11.2 Aurora PostgreSQL Serverless v2:
  - Cluster with serverless scaling config (min/max ACU)
  - Writer + Reader instances
  - Outputs for cluster and reader endpoints

- 11.3 DynamoDB Production Table:
  - Composite PK/SK
  - 2 Global Secondary Indexes
  - TTL enabled
  - DynamoDB Streams
  - PITR enabled
  - KMS encryption
  - Auto Scaling for read/write capacity (production)

- 11.4 ElastiCache Redis:
  - Subnet group, security group
  - Custom parameter group (maxmemory-policy, keyspace notifications)
  - Replication group: 3 nodes, Multi-AZ, encryption at rest + in transit
  - Auth token in Secrets Manager

- 11.5 DocumentDB:
  - Cluster with 3 instances (production)
  - TLS enabled, audit logging
  - KMS encryption

- 11.6 OpenSearch Domain:
  - Dedicated master nodes (3)
  - Zone awareness (3 AZs)
  - VPC deployment, security group
  - Encryption at rest + node-to-node
  - Fine-grained access control
  - Slow log and application log exports

- 11.7 CloudWatch Alarms for Databases:
  - RDS CPU, connections, free storage, replica lag
  - DynamoDB throttled requests
  - ElastiCache evictions

- 11.8 Terraform Outputs
- 11.9 Terraform Backend Configuration (S3 + DynamoDB locking)
- 11.10 terraform.tfvars examples (production and staging)

---

## QUICK REFERENCE: AWS DATABASE SELECTION

| Requirement | Service |
|-------------|---------|
| Relational, ACID, SQL | RDS PostgreSQL or Aurora |
| High-scale OLTP | Aurora (Serverless v2) |
| Serverless NoSQL | DynamoDB |
| Cache / session | ElastiCache Redis |
| MongoDB documents | DocumentDB |
| Full-text search | OpenSearch |
| Log analytics | OpenSearch |
| IoT time-series | Timestream |
| Analytics / BI | Redshift |
| Graph traversal | Neptune |
| Cassandra workloads | Keyspaces |
| Redis as primary DB | MemoryDB |
| Global active-active | DynamoDB Global Tables |
| Global relational | Aurora Global Database |

---

## KEY CONCEPTS TO REMEMBER

**ACID:**
- **A**tomicity: All or nothing (transaction commits or fully rolls back)
- **C**onsistency: Data must always be valid (constraints, foreign keys enforced)
- **I**solation: Concurrent transactions don't see each other's intermediate state
- **D**urability: Committed transactions survive crashes (written to disk/WAL)

**OLTP vs OLAP:**
- OLTP: Many small transactions (INSERT/UPDATE), row-based, millisecond latency → RDS, DynamoDB
- OLAP: Few large queries on millions of rows (aggregations), column-based, seconds latency → Redshift

**RDS Multi-AZ vs Read Replica:**
- Multi-AZ: Synchronous replication, NOT readable, for HIGH AVAILABILITY
- Read Replica: Asynchronous, readable, for SCALING READS

**Aurora vs RDS:**
- Aurora: Separate storage layer, 6 copies across 3 AZs, < 30s failover, auto-grows to 128TB
- RDS: Standard storage, 2 copies (primary + standby), 60-120s failover, manual provisioning

**DynamoDB On-Demand vs Provisioned:**
- On-Demand: Pay per request, any traffic, spiky workloads
- Provisioned: Set min/max capacity, cheaper for steady predictable traffic

---

*Total: 3 guide files covering 11 sections | Basic to Production-Grade*
