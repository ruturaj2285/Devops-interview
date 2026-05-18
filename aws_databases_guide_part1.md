# AWS Databases — Complete Guide (Beginner to Advanced)
## Part 1: Fundamentals, Schema, Data Storage, Database Types

---

# SECTION 1: DATABASE BASICS

---

## 1.1 What is a Database?

A **database** is an organized collection of data stored on a computer so that it can be easily accessed, managed, and updated.

Think of it like this:

```
Without database:
  Data lives in Excel files, text files, paper notebooks
  → Hard to search, easy to lose, cannot share with multiple people

With database:
  Data lives in a structured, organized system
  → Fast search, never lost, 1000 users can access at the same time
```

**Simple analogy:** A database is like a library. The library has books (data), organized in shelves (tables), with a catalog system (index) so you can find any book quickly.

---

## 1.2 Why Do We Need a Database?

| Problem | Without Database | With Database |
|---------|-----------------|---------------|
| Store 1 million users | Impossible in a file | Easy |
| Find user by email | Read entire file | Milliseconds with index |
| 1000 users at once | File gets corrupted | Concurrent access supported |
| Data loss prevention | File can be deleted | Backups, replication |
| Complex queries | Write code manually | SQL does it |
| Data relationships | Manual join in code | Foreign keys + JOIN |

**Real example:** Amazon has 300 million customers. Their database stores every order, every click, every address. Without a database, this is impossible.

---

## 1.3 Key Terms Explained

### Database
The entire organized collection of all your data. Example: "our production database" holds all customer data.

### Database Engine
The software that manages the database — handles how data is stored on disk, how queries run, how transactions work. Examples: PostgreSQL engine, MySQL engine, InnoDB (MySQL's engine).

### Database Server
The machine (physical or virtual/EC2) where the database engine runs. The database server listens on a port (PostgreSQL: 5432, MySQL: 3306) for incoming connections.

### Table
A structured set of data organized in rows and columns — like a spreadsheet sheet. Example: `users` table, `orders` table.

### Row (Record)
One entry in a table. In a `users` table, one row = one user's data.

### Column (Field / Attribute)
A category of data in a table. Every row has the same columns. Example: `user_id`, `email`, `created_at`.

### Schema
The blueprint of your database — defines what tables exist, what columns each table has, what data types each column holds. Think of it as the structure/design.

```
Schema = Table definitions + Column definitions + Data types + Constraints + Relationships
```

### Index
A data structure that makes data lookups fast. Like the index at the back of a textbook — instead of reading every page to find "PostgreSQL", you look it up in the index and jump directly to page 247.

Without index: database scans every row (slow for large tables).
With index: database jumps directly to matching rows (fast).

### Query
A request to the database — "Give me all users who signed up in January 2024" or "Insert this new order."

```sql
SELECT * FROM users WHERE created_at >= '2024-01-01';  -- this is a query
```

### Transaction
A group of operations that must ALL succeed or ALL fail together. Never partial success.

Example: Transfer ₹1000 from Account A to Account B:
1. Debit ₹1000 from Account A
2. Credit ₹1000 to Account B

If step 2 fails, step 1 must be undone. This is a transaction. Money cannot disappear.

---

## 1.4 Structured, Semi-Structured, and Unstructured Data

### Structured Data
Data that fits neatly into rows and columns with a fixed schema.
```
users table:
user_id | email              | phone      | created_at
--------|--------------------| -----------|-----------
1       | john@example.com   | 9876543210 | 2024-01-15
2       | jane@example.com   | 9123456789 | 2024-01-16
```
→ Stored in: Relational databases (PostgreSQL, MySQL, RDS)

### Semi-Structured Data
Data that has some structure but is flexible — not a fixed schema. Uses tags or markers.
```json
{
  "user_id": 1,
  "name": "John",
  "address": {
    "city": "Mumbai",
    "state": "Maharashtra"
  },
  "phone_numbers": ["9876543210", "9123456789"],
  "preferences": { "theme": "dark", "language": "en" }
}
```
→ Stored in: Document databases (MongoDB, DynamoDB, DocumentDB)

### Unstructured Data
Data with no specific format or structure.
```
Examples:
- Images (JPEG, PNG)
- Videos (MP4)
- Audio files
- PDF documents
- Email bodies
- Sensor raw binary data
```
→ Stored in: Object storage (S3), search engines with AI parsing

---

## 1.5 SQL vs NoSQL

### SQL (Relational / Structured Query Language)
Data is stored in tables with rows and columns. Schema is fixed. Tables are related using foreign keys.

```sql
-- SQL query example
SELECT u.name, o.total_amount
FROM users u
JOIN orders o ON u.user_id = o.user_id
WHERE o.status = 'completed'
ORDER BY o.created_at DESC;
```

**Features:**
- Fixed schema (columns defined upfront)
- ACID transactions
- Complex queries with JOIN
- Scales vertically (bigger machine)
- Examples: PostgreSQL, MySQL, Oracle

### NoSQL (Not Only SQL)
Data stored in flexible formats — documents, key-value pairs, graphs, or wide columns. Schema can be flexible.

```json
// DynamoDB / MongoDB document example
{
  "user_id": "u123",
  "orders": [
    { "order_id": "o001", "amount": 500, "status": "completed" },
    { "order_id": "o002", "amount": 1200, "status": "pending" }
  ],
  "preferences": { "newsletter": true }
}
```

**Features:**
- Flexible schema (add fields anytime)
- Horizontally scalable (add more servers)
- Not always ACID (eventual consistency possible)
- Optimized for specific access patterns
- Examples: DynamoDB, MongoDB, Cassandra, Redis

### SQL vs NoSQL Comparison

| Feature | SQL | NoSQL |
|---------|-----|-------|
| Schema | Fixed (defined upfront) | Flexible |
| Relationships | Foreign keys + JOIN | Usually embedded or application-level |
| Scaling | Vertical (bigger machine) | Horizontal (more machines) |
| Transactions | Full ACID | Varies (some support ACID now) |
| Query language | SQL | Varies per database |
| Best for | Complex queries, reports | High scale, flexible data |
| Examples | PostgreSQL, MySQL | DynamoDB, MongoDB, Redis |

---

## 1.6 OLTP vs OLAP

### OLTP — Online Transaction Processing
Handles day-to-day operations. Many small, fast transactions.

```
Use case: User buys a product
- INSERT new order row
- UPDATE inventory
- INSERT payment record
All in milliseconds, thousands per second
```

**Characteristics:**
- High write + read throughput
- Small queries touching few rows
- Optimized for response time
- Normalized tables (no duplication)
- Examples: RDS, Aurora, DynamoDB

### OLAP — Online Analytical Processing
Handles analysis and reporting. Few large queries scanning huge data.

```
Use case: "Total revenue per state for last 6 months"
- Query scans 10 million rows
- Groups by state
- Calculates sums
Takes seconds to minutes, done by a few analysts
```

**Characteristics:**
- High read throughput, mostly reads
- Large queries scanning many rows
- Optimized for query performance
- Denormalized (pre-aggregated) tables
- Examples: Redshift, BigQuery, Snowflake

### OLTP vs OLAP

| Feature | OLTP | OLAP |
|---------|------|------|
| Purpose | Daily transactions | Analysis and reporting |
| Users | End users (thousands) | Analysts (few) |
| Operations | INSERT/UPDATE/DELETE | SELECT with aggregations |
| Data volume | Current data | Historical data (TB/PB) |
| Query size | Small (few rows) | Large (millions of rows) |
| Response time | Milliseconds | Seconds to minutes |
| AWS service | RDS, Aurora, DynamoDB | Redshift |

---

## 1.7 ACID Properties

ACID = the four guarantees a reliable transaction system must provide.

### A — Atomicity
"All or nothing." Every operation in a transaction either completely succeeds or completely fails. No partial state.

```
Bank transfer ₹500: A→B
  Step 1: Debit A by ₹500
  Step 2: Credit B by ₹500

If Step 2 fails → Step 1 is rolled back automatically
Result: A's balance is restored. No money lost.
```

### C — Consistency
The database moves from one valid state to another valid state. All data rules (constraints) are maintained.

```
Rule: order.total must equal sum of order_items.price
Transaction inserts order + order_items
If total doesn't match → transaction rejected
Database always stays consistent with this rule
```

### I — Isolation
Concurrent transactions do not interfere with each other. Each transaction sees a consistent view of the data.

```
User A reads order #123 (status: pending)
User B updates order #123 to "shipped"
User A's read should not see the partial update
They are isolated from each other
```

### D — Durability
Once a transaction is committed, it stays committed even if the server crashes.

```
User pays for order. "Payment successful" shown.
Server crashes 1 second later.
When server restarts → the payment is still there.
Durability: committed data survives crashes (written to disk/WAL)
```

---

## 1.8 Key Concepts: Consistency, Availability, Durability, Backup, Replication, Failover

### Consistency
All nodes in a distributed database return the same data at the same time. If you write to Node A, reading from Node B immediately returns the new value.

```
Strong consistency:   Write → immediately visible everywhere
Eventual consistency: Write → visible "eventually" (seconds later) everywhere
```

### Availability
System is operational and responds to requests. 99.99% availability = 52.5 minutes downtime/year.

```
AWS RDS Multi-AZ: if primary fails → standby takes over in 60 seconds
Target: 99.95% availability = 4.38 hours downtime/year
```

### Durability
Data does not get lost even in failures. AWS RDS stores data on EBS with 11 nines (99.999999999%) durability.

### Backup
A copy of your database at a specific point in time. Used to restore data if something goes wrong.

```
Types:
- Full backup: complete copy of entire database
- Incremental: only changes since last backup
- Continuous: every transaction logged (WAL)
```

### Replication
Copying data from one database server (primary) to one or more other servers (replicas/standbys).

```
Primary DB ──writes──> Replica 1 (read replica in same region)
           ──writes──> Replica 2 (read replica in another AZ)
           ──writes──> Replica 3 (Multi-AZ standby for failover)
```

### Failover
Automatic switch from a failed primary database to a healthy standby. In AWS RDS Multi-AZ, failover takes 60-120 seconds.

```
Normal:      App → Primary DB (us-east-1a)
             Standby DB in us-east-1b (synced, waiting)

Failure:     Primary DB crashes
             RDS detects failure within 60 seconds
             DNS endpoint automatically points to Standby
             Standby becomes new Primary
             App reconnects → working again
```

---

## KEY POINTS — Section 1

- Database = organized data storage system
- Table = rows + columns (like spreadsheet)
- Index = makes queries fast (like book index)
- Transaction = group of operations that succeed or fail together
- ACID = Atomicity, Consistency, Isolation, Durability
- SQL = structured, fixed schema, ACID, good for complex queries
- NoSQL = flexible schema, horizontal scale, various types
- OLTP = transactions (write-heavy, fast) → RDS, Aurora
- OLAP = analytics (read-heavy, slow/big queries) → Redshift
- Replication = copy of data on another server
- Failover = automatic switch to backup server

## COMMON MISTAKES — Section 1

- Thinking NoSQL is "better than SQL" — they solve different problems
- Using OLTP database for analytics (will be very slow)
- Not understanding ACID — can lead to money bugs in fintech
- Confusing backup and replication — backup restores, replica is for HA/read scaling
- Not knowing eventual consistency risks — reading stale data

## INTERVIEW QUESTIONS — Section 1

1. What is the difference between SQL and NoSQL?
2. What does ACID stand for? Explain each property.
3. What is the difference between OLTP and OLAP?
4. What is a transaction? Give an example.
5. What is the difference between replication and backup?
6. What is eventual consistency? When is it acceptable?

## HANDS-ON TASK — Section 1

1. Install PostgreSQL locally or use AWS RDS Free Tier
2. Create a database called `ecommerce`
3. Run: `SELECT version();`
4. Explore: `\dt` (list tables), `\d tablename` (describe table)
5. Research: What makes PostgreSQL ACID compliant?

---

# SECTION 2: SCHEMA AND TABLE BASICS

---

## 2.1 Schema

A schema is the **structure definition** of your database. It defines:
- What tables exist
- What columns each table has
- What data type each column is (`INTEGER`, `VARCHAR`, `TIMESTAMP`, `BOOLEAN`)
- What constraints apply (`NOT NULL`, `UNIQUE`, `CHECK`)
- What relationships exist between tables (foreign keys)

```sql
-- This IS the schema definition
CREATE TABLE users (
    user_id    SERIAL PRIMARY KEY,
    email      VARCHAR(255) NOT NULL UNIQUE,
    name       VARCHAR(100) NOT NULL,
    phone      VARCHAR(20),
    created_at TIMESTAMP DEFAULT NOW()
);
```

Schema = the blueprint. Data = what goes inside the blueprint.

In PostgreSQL/RDS, "schema" also means a **namespace** inside a database that groups related tables (like `public.users`, `analytics.events`).

---

## 2.2 Table

A table stores data in rows and columns.

```
Table: users
┌─────────┬──────────────────────┬────────────┬────────────────────────────┐
│ user_id │ email                │ name       │ created_at                 │
├─────────┼──────────────────────┼────────────┼────────────────────────────┤
│ 1       │ john@example.com     │ John Doe   │ 2024-01-15 10:00:00        │
│ 2       │ jane@example.com     │ Jane Smith │ 2024-01-16 14:30:00        │
│ 3       │ raj@example.com      │ Raj Kumar  │ 2024-01-17 09:15:00        │
└─────────┴──────────────────────┴────────────┴────────────────────────────┘
```

- Table has a **name**: `users`
- Table has **columns** (vertical): `user_id`, `email`, `name`, `created_at`
- Table has **rows** (horizontal): each row is one user

---

## 2.3 Row and Column

**Column (field):** Defines a specific attribute. All rows share the same columns.
- `email` column: every user has exactly one email stored here
- Data type defines what can be stored: `VARCHAR(255)` = string up to 255 characters

**Row (record):** One complete entry of data across all columns.
- Row 1: `{user_id:1, email:"john@example.com", name:"John Doe"}`
- Row 2: `{user_id:2, email:"jane@example.com", name:"Jane Smith"}`

---

## 2.4 Primary Key

A **primary key** uniquely identifies each row in a table. Rules:
- Must be UNIQUE (no two rows have the same primary key)
- Must NOT be NULL
- Should never change

```sql
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,  -- auto-incrementing integer, unique, not null
    email   VARCHAR(255) NOT NULL
);
```

Types:
- **Natural key:** Uses real data (email, Aadhaar number) — risky if it changes
- **Surrogate key:** Generated ID (1, 2, 3 or UUID) — preferred in most cases
- **Composite key:** Two columns together form the primary key (e.g., `order_id + product_id`)

```sql
-- Composite primary key example
CREATE TABLE order_items (
    order_id   INTEGER REFERENCES orders(order_id),
    product_id INTEGER REFERENCES products(product_id),
    quantity   INTEGER,
    PRIMARY KEY (order_id, product_id)  -- combination is unique
);
```

---

## 2.5 Foreign Key

A **foreign key** creates a relationship between two tables. It references the primary key of another table.

```sql
CREATE TABLE orders (
    order_id   SERIAL PRIMARY KEY,
    user_id    INTEGER REFERENCES users(user_id),  -- foreign key → users table
    created_at TIMESTAMP DEFAULT NOW()
);
```

```
users table                orders table
┌─────────┬──────────┐     ┌──────────┬─────────┐
│ user_id │ email    │     │ order_id │ user_id │
├─────────┼──────────┤     ├──────────┼─────────┤
│ 1       │ john@... │◄────│ 101      │ 1       │
│ 2       │ jane@... │◄────│ 102      │ 2       │
│         │          │ ◄───│ 103      │ 1       │
└─────────┴──────────┘     └──────────┴─────────┘
```

Foreign key enforces **referential integrity** — you cannot insert `order.user_id = 999` if user 999 does not exist.

---

## 2.6 Index

An index makes queries faster. Without an index, the database does a **full table scan** — reads every row.

```sql
-- Without index: slow for large tables
SELECT * FROM users WHERE email = 'john@example.com';
-- Database reads ALL 1 million rows to find the match

-- Create index on email
CREATE INDEX idx_users_email ON users(email);

-- Now same query: database jumps directly to the row (microseconds)
SELECT * FROM users WHERE email = 'john@example.com';
```

**How it works internally:**
The index is a separate data structure (B-Tree by default in PostgreSQL) that stores the indexed column values in sorted order with pointers to the actual rows.

```
B-Tree Index on email:
aaa@example.com → row 45
bbb@example.com → row 12
john@example.com → row 1   ← found!
...sorted alphabetically...
```

**Types of indexes:**
- **B-Tree:** Default, works for =, <, >, BETWEEN, LIKE 'abc%'
- **Hash:** Only for = comparisons (very fast for exact match)
- **GIN (Generalized Inverted):** For JSONB, full-text search, arrays
- **BRIN:** For large tables with naturally ordered data (timestamps)
- **Partial index:** Index only rows meeting a condition

```sql
-- Partial index: only index active users (small index, fast queries)
CREATE INDEX idx_active_users ON users(email) WHERE status = 'active';
```

**Tradeoffs:**
- Index makes SELECT faster
- Index makes INSERT/UPDATE/DELETE slower (must update the index too)
- Index uses disk space
- Over-indexing: too many indexes = slow writes

---

## 2.7 Partition

Partitioning splits a large table into smaller physical pieces (partitions) while appearing as one table to the application.

```
orders table (500 million rows, slow queries)
         ↓ partition by year
orders_2022 (50M rows)
orders_2023 (80M rows)
orders_2024 (120M rows)

Query: SELECT * FROM orders WHERE created_at >= '2024-01-01'
→ Only scans orders_2024 (120M rows), not all 500M
→ Much faster!
```

**Types:**
- **Range partitioning:** By date ranges (month, year)
- **List partitioning:** By specific values (country, region)
- **Hash partitioning:** By hash of a column value (even distribution)

```sql
-- Range partitioning by year in PostgreSQL
CREATE TABLE orders (
    order_id   BIGINT,
    user_id    INTEGER,
    created_at TIMESTAMP,
    total      DECIMAL
) PARTITION BY RANGE (created_at);

CREATE TABLE orders_2023 PARTITION OF orders
    FOR VALUES FROM ('2023-01-01') TO ('2024-01-01');

CREATE TABLE orders_2024 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2025-01-01');
```

---

## 2.8 Normalization and Denormalization

### Normalization
Organizing data to **reduce redundancy** and improve data integrity. Data is split into multiple related tables.

```
❌ Unnormalized (order table with everything):
┌──────────┬──────────┬──────────────────┬──────────────┬──────────────────┐
│ order_id │ user_name│ user_email       │ product_name │ product_price    │
├──────────┼──────────┼──────────────────┼──────────────┼──────────────────┤
│ 101      │ John     │ john@example.com │ Phone        │ 15000            │
│ 102      │ John     │ john@example.com │ Laptop       │ 55000            │
│ 103      │ Jane     │ jane@example.com │ Phone        │ 15000            │
└──────────┴──────────┴──────────────────┴──────────────┴──────────────────┘
Problems: John's email stored twice. If email changes, update 2 rows. Phone price stored twice.
```

```
✅ Normalized (separate tables):
users: user_id, name, email
products: product_id, name, price
orders: order_id, user_id (FK), created_at
order_items: order_id (FK), product_id (FK), quantity

No duplication. Update email in one place. Update price in one place.
```

**Normal Forms:**
- **1NF:** No repeating groups, atomic values
- **2NF:** No partial dependencies (all columns depend on full primary key)
- **3NF:** No transitive dependencies (columns depend only on primary key)

### Denormalization
Intentionally adding **redundancy** for performance. Combine data from multiple tables into one to avoid expensive JOINs.

```
Normalized: Query needs JOIN of users + orders + products (slow at scale)
Denormalized: order_summary table has user_name, product_name, total all pre-joined

Use case: analytics, reporting dashboards, read-heavy workloads
Cost: data duplication, more complex updates
```

**Rule of thumb:**
- OLTP systems: normalize (write-heavy, complex transactions)
- OLAP systems: denormalize (read-heavy, complex queries)
- NoSQL: often denormalized by design

---

## 2.9 Ecommerce Database Example

A complete ecommerce database schema showing all concepts together.

### users Table
```sql
CREATE TABLE users (
    user_id    SERIAL PRIMARY KEY,
    email      VARCHAR(255) NOT NULL UNIQUE,
    name       VARCHAR(100) NOT NULL,
    phone      VARCHAR(20),
    address    JSONB,                          -- semi-structured address
    status     VARCHAR(20) DEFAULT 'active'
                CHECK (status IN ('active', 'inactive', 'banned')),
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_status ON users(status) WHERE status = 'active';

-- Sample data:
INSERT INTO users (email, name, phone) VALUES
    ('john@example.com', 'John Doe', '9876543210'),
    ('jane@example.com', 'Jane Smith', '9123456789');
```

### products Table
```sql
CREATE TABLE products (
    product_id   SERIAL PRIMARY KEY,
    name         VARCHAR(255) NOT NULL,
    description  TEXT,
    price        DECIMAL(10, 2) NOT NULL CHECK (price > 0),
    stock_qty    INTEGER NOT NULL DEFAULT 0 CHECK (stock_qty >= 0),
    category     VARCHAR(100),
    images       JSONB,                         -- array of image URLs
    is_active    BOOLEAN DEFAULT true,
    created_at   TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_products_category ON products(category);
CREATE INDEX idx_products_active ON products(is_active) WHERE is_active = true;

-- Sample data:
INSERT INTO products (name, price, stock_qty, category) VALUES
    ('iPhone 15',    79999.00, 50, 'Electronics'),
    ('Samsung TV',   45000.00, 20, 'Electronics'),
    ('Nike Shoes',    5999.00, 100, 'Footwear');
```

### orders Table
```sql
CREATE TABLE orders (
    order_id     SERIAL PRIMARY KEY,
    user_id      INTEGER NOT NULL REFERENCES users(user_id),
    status       VARCHAR(30) DEFAULT 'pending'
                 CHECK (status IN ('pending', 'confirmed', 'shipped', 'delivered', 'cancelled')),
    total_amount DECIMAL(12, 2) NOT NULL,
    shipping_address JSONB,
    notes        TEXT,
    created_at   TIMESTAMP DEFAULT NOW(),
    updated_at   TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);

-- Sample data:
INSERT INTO orders (user_id, total_amount, status) VALUES
    (1, 79999.00, 'confirmed'),
    (2, 51999.00, 'pending');
```

### order_items Table
```sql
CREATE TABLE order_items (
    order_item_id SERIAL PRIMARY KEY,
    order_id      INTEGER NOT NULL REFERENCES orders(order_id),
    product_id    INTEGER NOT NULL REFERENCES products(product_id),
    quantity      INTEGER NOT NULL CHECK (quantity > 0),
    unit_price    DECIMAL(10, 2) NOT NULL,     -- price at time of order (snapshot)
    total_price   DECIMAL(10, 2) GENERATED ALWAYS AS (quantity * unit_price) STORED,
    UNIQUE (order_id, product_id)              -- same product once per order
);

CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_order_items_product_id ON order_items(product_id);

-- Sample data:
INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
    (1, 1, 1, 79999.00),   -- order 1: 1x iPhone 15
    (2, 2, 1, 45000.00),   -- order 2: 1x Samsung TV
    (2, 3, 1,  5999.00);   -- order 2: 1x Nike Shoes (total 51999)
```

### payments Table
```sql
CREATE TABLE payments (
    payment_id     SERIAL PRIMARY KEY,
    order_id       INTEGER NOT NULL REFERENCES orders(order_id),
    amount         DECIMAL(12, 2) NOT NULL,
    method         VARCHAR(50) NOT NULL
                   CHECK (method IN ('upi', 'card', 'netbanking', 'cod', 'wallet')),
    status         VARCHAR(30) DEFAULT 'pending'
                   CHECK (status IN ('pending', 'processing', 'success', 'failed', 'refunded')),
    gateway_txn_id VARCHAR(255),               -- ID from payment gateway (Razorpay, etc.)
    metadata       JSONB,                       -- gateway response, card last4, etc.
    paid_at        TIMESTAMP,
    created_at     TIMESTAMP DEFAULT NOW()
);

CREATE UNIQUE INDEX idx_payments_gateway_txn ON payments(gateway_txn_id)
    WHERE gateway_txn_id IS NOT NULL;           -- unique only when not null
CREATE INDEX idx_payments_order_id ON payments(order_id);
CREATE INDEX idx_payments_status ON payments(status);
```

### Entity Relationship Diagram (Text)

```
users (1) ────────── (N) orders (1) ──── (N) order_items (N) ──── (1) products
                          │
                          └─── (N) payments
```

### Full Table Relationship Overview

```
users
  ↓ user_id (1 user has many orders)
orders
  ↓ order_id (1 order has many items)     ↓ order_id (1 order has 1+ payments)
order_items                               payments
  ↓ product_id (1 item links to 1 product)
products
```

---

## KEY POINTS — Section 2

- Schema = structure blueprint (tables, columns, types, constraints)
- Primary key = unique identifier for each row, never null, never changes
- Foreign key = creates relationship between tables, enforces integrity
- Index = speeds up reads, slows down writes
- Composite primary key = two columns together are unique (order_items)
- Normalization = split into multiple tables, no redundancy
- Denormalization = combine tables for read performance
- Always capture `unit_price` in order_items (product price can change)
- Always use `created_at` and `updated_at` timestamps
- Use JSONB for flexible/nested data within PostgreSQL

## COMMON MISTAKES — Section 2

- Using email as primary key — email can change (use surrogate ID)
- Not adding indexes on foreign keys and frequently-queried columns
- Storing price dynamically in order_items (should snapshot at order time)
- Over-normalizing to the point where every query needs 8 JOINs
- Not adding CHECK constraints — garbage data enters the database
- Using VARCHAR everywhere — choose correct types (DECIMAL for money, not FLOAT)

## INTERVIEW QUESTIONS — Section 2

1. What is the difference between primary key and foreign key?
2. What is normalization? Give an example.
3. Why do we use indexes? What is the tradeoff?
4. What is a composite primary key? When do you use it?
5. What is the difference between normalization and denormalization?

## HANDS-ON TASK — Section 2

1. Create the ecommerce schema above in PostgreSQL (RDS Free Tier)
2. Insert sample data into all 5 tables
3. Run: `SELECT * FROM orders JOIN users ON orders.user_id = users.user_id;`
4. Run: `EXPLAIN SELECT * FROM users WHERE email = 'john@example.com';` (before and after index)
5. Add more products and orders, explore the data

---

# SECTION 3: HOW DATA IS STORED

---

## 3.1 The Full Journey: Frontend → Backend → Database

```
User (Browser / Mobile App)
          │
          │ HTTP Request (HTTPS)
          ▼
    Load Balancer (ALB)
          │
          ▼
    Backend API Server (Node.js / Python / Java)
          │
          │ SQL Query / DB SDK Call
          ▼
    Database (PostgreSQL / MySQL / DynamoDB)
          │
          │ Result
          ▼
    Backend API Server
          │
          │ HTTP Response (JSON)
          ▼
User sees the result
```

---

## 3.2 Detailed Flow: User Places an Order

### Step 1: Frontend sends request
```
POST /api/orders
Headers: { Authorization: Bearer <JWT_TOKEN> }
Body:
{
  "items": [
    { "product_id": 1, "quantity": 2 },
    { "product_id": 3, "quantity": 1 }
  ],
  "payment_method": "upi",
  "shipping_address": {
    "house": "123, MG Road",
    "city": "Bengaluru",
    "pincode": "560001"
  }
}
```

### Step 2: Backend receives and validates
```python
# Python / FastAPI example
@app.post("/api/orders")
async def create_order(request: OrderRequest, user=Depends(get_current_user)):
    # 1. Validate user is authenticated (JWT)
    if not user:
        raise HTTPException(status_code=401, detail="Unauthorized")
    
    # 2. Validate request data
    if not request.items:
        raise HTTPException(status_code=400, detail="No items in order")
    
    # 3. Check product availability
    for item in request.items:
        product = await db.get_product(item.product_id)
        if not product:
            raise HTTPException(status_code=404, detail=f"Product {item.product_id} not found")
        if product.stock_qty < item.quantity:
            raise HTTPException(status_code=400, detail=f"Insufficient stock for {product.name}")
```

### Step 3: Backend stores data in database (Transaction)
```python
    # 4. Create order in a TRANSACTION (all or nothing)
    async with db.transaction():
        # Calculate total
        total = sum(
            item.quantity * await db.get_product_price(item.product_id)
            for item in request.items
        )
        
        # Insert order
        order_id = await db.execute("""
            INSERT INTO orders (user_id, total_amount, status, shipping_address)
            VALUES ($1, $2, 'pending', $3)
            RETURNING order_id
        """, user.user_id, total, request.shipping_address)
        
        # Insert order items
        for item in request.items:
            price = await db.get_product_price(item.product_id)
            await db.execute("""
                INSERT INTO order_items (order_id, product_id, quantity, unit_price)
                VALUES ($1, $2, $3, $4)
            """, order_id, item.product_id, item.quantity, price)
        
        # Reduce stock
        for item in request.items:
            await db.execute("""
                UPDATE products
                SET stock_qty = stock_qty - $1
                WHERE product_id = $2
            """, item.quantity, item.product_id)
```

### Step 4: Backend returns response
```python
    # 5. Return success response
    return {
        "success": True,
        "order_id": order_id,
        "total_amount": total,
        "status": "pending",
        "message": "Order placed successfully"
    }

# Response to frontend:
{
  "success": true,
  "order_id": 1045,
  "total_amount": 165998.00,
  "status": "pending",
  "message": "Order placed successfully"
}
```

---

## 3.3 SQL Examples: INSERT, UPDATE, SELECT, DELETE

### INSERT — Add new data
```sql
-- Insert a new user
INSERT INTO users (email, name, phone)
VALUES ('priya@example.com', 'Priya Sharma', '9988776655');

-- Insert multiple rows at once
INSERT INTO products (name, price, stock_qty, category)
VALUES
    ('Apple Watch', 39999, 30, 'Electronics'),
    ('Sony Headphones', 8999, 75, 'Electronics'),
    ('Adidas T-Shirt', 1499, 200, 'Clothing');

-- Insert and get the generated ID back
INSERT INTO orders (user_id, total_amount, status)
VALUES (3, 39999, 'pending')
RETURNING order_id;  -- returns: 1045
```

### SELECT — Read data
```sql
-- Get all users
SELECT * FROM users;

-- Get specific columns
SELECT user_id, email, name FROM users;

-- Filter with WHERE
SELECT * FROM users WHERE status = 'active';

-- Join users and orders
SELECT
    u.name,
    u.email,
    o.order_id,
    o.total_amount,
    o.status
FROM users u
JOIN orders o ON u.user_id = o.user_id
WHERE o.status = 'pending';

-- Aggregate: total revenue per month
SELECT
    DATE_TRUNC('month', created_at) AS month,
    COUNT(*)                        AS order_count,
    SUM(total_amount)               AS total_revenue
FROM orders
WHERE status = 'delivered'
GROUP BY DATE_TRUNC('month', created_at)
ORDER BY month DESC;

-- Subquery: users who placed orders in last 7 days
SELECT * FROM users
WHERE user_id IN (
    SELECT DISTINCT user_id FROM orders
    WHERE created_at >= NOW() - INTERVAL '7 days'
);
```

### UPDATE — Modify existing data
```sql
-- Update single row
UPDATE users
SET phone = '9111222333', updated_at = NOW()
WHERE user_id = 1;

-- Update with condition
UPDATE orders
SET status = 'confirmed', updated_at = NOW()
WHERE order_id = 1045
  AND status = 'pending';      -- safety: only update if still pending

-- Bulk update: deactivate users who haven't logged in for a year
UPDATE users
SET status = 'inactive', updated_at = NOW()
WHERE last_login_at < NOW() - INTERVAL '1 year'
  AND status = 'active';
```

### DELETE — Remove data
```sql
-- Delete a specific record (careful!)
DELETE FROM order_items WHERE order_item_id = 55;

-- Delete with condition
DELETE FROM products
WHERE is_active = false
  AND created_at < NOW() - INTERVAL '1 year';

-- TRUNCATE: remove all rows very fast (no WHERE)
TRUNCATE TABLE temp_analytics_cache;

-- Soft delete (preferred in production): don't actually delete, just mark
ALTER TABLE users ADD COLUMN deleted_at TIMESTAMP;
UPDATE users SET deleted_at = NOW() WHERE user_id = 5;
-- Now filter: WHERE deleted_at IS NULL (active users only)
```

---

## 3.4 NoSQL Document Example (DynamoDB / DocumentDB)

In a document database, each "row" is a JSON document. Documents can have different fields.

### DynamoDB Table: orders
```json
// Document 1: Complete order with all info embedded
{
  "order_id": "ORD-2024-001",        // Partition Key
  "user_id": "USR-123",
  "user_name": "John Doe",            // denormalized for fast reads
  "status": "confirmed",
  "total_amount": 79999,
  "items": [                          // array embedded in document
    {
      "product_id": "PROD-001",
      "name": "iPhone 15",
      "quantity": 1,
      "unit_price": 79999
    }
  ],
  "payment": {
    "method": "upi",
    "status": "success",
    "txn_id": "UPI-ABC123"
  },
  "shipping_address": {
    "house": "123 MG Road",
    "city": "Bengaluru",
    "pincode": "560001"
  },
  "created_at": "2024-01-15T10:00:00Z",
  "ttl": 1767225600                   // auto-delete after 2 years
}
```

**Key difference from SQL:**
- SQL: Order data spread across 4 tables (orders, order_items, payments, users)
- NoSQL: All order data in ONE document — one read gets everything
- Trade-off: Faster reads for this specific access pattern; harder to query across users or products

---

## KEY POINTS — Section 3

- Backend validates before inserting into database — never trust user input
- Always use transactions when multiple tables must be updated together
- Snapshot prices at time of order (unit_price in order_items)
- Soft delete is safer than hard delete in production
- In SQL: spread data across normalized tables, use JOINs
- In NoSQL: embed related data in documents for fast single-read access
- INSERT/UPDATE/DELETE all return affected rows or generated IDs

## COMMON MISTAKES — Section 3

- Not using transactions for multi-table operations (e.g., order + inventory)
- Using DELETE instead of soft delete — cannot recover data
- Not validating data before insert — garbage in, garbage out
- Using SELECT * in production — fetches unnecessary data, slow
- Not using parameterized queries — SQL injection vulnerability
- Over-fetching in NoSQL (loading huge documents when you need 2 fields)

## INTERVIEW QUESTIONS — Section 3

1. What is a database transaction? Why do we need it for order placement?
2. What is the difference between soft delete and hard delete?
3. What is parameterized query? Why is it important for security?
4. How does a backend API interact with a database?
5. What is the difference between SQL JOIN and embedding documents in NoSQL?

## HANDS-ON TASK — Section 3

1. Build a simple REST API (Python FastAPI or Node.js) with:
   - POST /users → INSERT into users table
   - GET /users/:id → SELECT from users table
   - POST /orders → INSERT order + order_items in a transaction
2. Test using curl or Postman
3. Add input validation before INSERT

---

# SECTION 4: TYPES OF DATABASES

---

## 4.1 Relational Database (RDBMS)

**Simple meaning:** Data stored in tables (rows and columns) with relationships between tables. Uses SQL.

**How data is stored:**
```
Physically stored on disk as pages (8KB in PostgreSQL)
B-Tree indexes for fast lookups
WAL (Write-Ahead Log) for durability
Rows are stored in heap files
```

**Example data structure:**
```sql
users:   (user_id, email, name, created_at)
orders:  (order_id, user_id, total, status, created_at)
→ Linked via foreign key: orders.user_id → users.user_id
```

**Real-world use case:**
- Banking transactions, ecommerce orders, hospital patient records, HR systems
- Any system where data has clear relationships and ACID is required

**Advantages:**
- ACID transactions (guaranteed data integrity)
- Complex queries with JOINs
- Rich ecosystem (tools, ORMs, docs)
- Standardized SQL across databases
- Best for complex relationships and reporting

**Disadvantages:**
- Schema changes are hard (ALTER TABLE can lock table)
- Scaling horizontally is complex
- Not great for unstructured/flexible data
- Can be slow for very large datasets with complex joins

**When to use:**
- Financial applications (banking, payments, fintech)
- E-commerce order management
- User management systems
- Any system with complex relationships
- When ACID compliance is required

**When NOT to use:**
- Social media news feed (millions of users, unstructured content)
- IoT sensor data (millions of writes per second)
- Caching (relational DB is too heavy)
- When data has no relationships

**AWS Service:** Amazon RDS, Amazon Aurora

---

## 4.2 Key-Value Database

**Simple meaning:** Stores data as simple key → value pairs. Like a dictionary or hashmap.

**How data is stored:**
```
In memory (fast) or on disk
Hash table / sorted hash structure
Key: string | Value: string, number, JSON, binary, list, set
```

**Example data structure:**
```
Key                            | Value
-------------------------------|------------------------
user:session:abc123           | {"user_id":1, "email":"john@...", "role":"admin"}
cart:user:456                 | [{"product_id":1, "qty":2}, {"product_id":3, "qty":1}]
rate_limit:ip:192.168.1.1     | 47
product:price:1               | 79999
cache:dashboard:user:1        | {"orders":12, "total":150000}
```

**Real-world use case:**
- User sessions (login state)
- Shopping cart (temporary data)
- Caching (store API responses)
- Rate limiting (count requests per IP)
- Feature flags, config values
- OTP / temporary tokens

**Advantages:**
- Extremely fast (microsecond reads/writes)
- Simple data model
- Horizontally scalable
- TTL support (auto-expiry — perfect for sessions, OTPs)

**Disadvantages:**
- Cannot do complex queries (no JOIN, no WHERE on value fields)
- Not suitable for relational data
- Limited query patterns — must know the exact key

**When to use:**
- Session management
- Caching layer in front of a slower database
- Real-time leaderboards and counters
- Rate limiting and throttling
- Pub/Sub messaging

**When NOT to use:**
- Storing user profiles with relationships
- Financial transactions
- When you need to query by multiple attributes

**AWS Service:** Amazon ElastiCache (Redis), Amazon MemoryDB

---

## 4.3 Document Database

**Simple meaning:** Stores data as JSON documents. Each document can have different fields. Like key-value but the value is a structured JSON object that you can query.

**How data is stored:**
```
JSON or BSON (Binary JSON) documents
Stored in collections (like tables, but schema-less)
Index on any field within the document
Can store nested objects and arrays
```

**Example data structure:**
```json
Collection: products
{
  "_id": "prod-001",
  "name": "iPhone 15",
  "price": 79999,
  "specs": {
    "storage": "256GB",
    "color": ["Space Black", "Blue", "Pink"],
    "weight": "171g",
    "display": "6.1 inch OLED"
  },
  "reviews": [
    {"user": "John", "rating": 5, "comment": "Excellent!"},
    {"user": "Jane", "rating": 4, "comment": "Great camera"}
  ],
  "tags": ["smartphone", "apple", "5G"],
  "in_stock": true
}
```

**Real-world use case:**
- Product catalogs (each product has different attributes)
- Content management systems
- User profiles (different users have different preferences)
- Event/activity logging

**Advantages:**
- Flexible schema — add fields without migration
- Good for hierarchical data (nested objects)
- Can query on nested fields
- Natural fit for JSON-based APIs
- Horizontal scaling

**Disadvantages:**
- No native JOINs (application-level joins)
- Data duplication (denormalized)
- No strong ACID across documents (DocumentDB has transactions, MongoDB too)
- Harder to maintain data consistency

**When to use:**
- Product catalogs with varying attributes
- Content management (articles, pages, media)
- User profiles and preferences
- Event sourcing

**When NOT to use:**
- When strong relational data integrity is needed
- Financial transactions across multiple collections
- When data is highly normalized

**AWS Service:** Amazon DocumentDB (MongoDB-compatible), DynamoDB (also document)

---

## 4.4 In-Memory Database

**Simple meaning:** Data lives entirely in RAM. Extremely fast because disk I/O is eliminated.

**How data is stored:**
```
All data in RAM (not disk)
Optional persistence: periodic snapshot to disk (RDB) or log-based (AOF)
Data structures: strings, lists, sets, sorted sets, hashes, streams
```

**Example data structure:**
```
Redis data types:
String:      GET user:session:abc123          → "eyJhbGciOiJIUzI1NiJ9..."
List:        LRANGE notifications:user:1 0 9  → ["New order #101", "Sale 50% off"]
Set:         SMEMBERS products:category:phones → {"iPhone15", "SamsungS24"}
Sorted Set:  ZRANGE leaderboard 0 9 WITHSCORES → [("Player1",9500), ("Player2",8200)]
Hash:        HGETALL user:profile:1           → {name:"John", email:"john@...", score:100}
```

**Real-world use case:**
- Session storage (10ms vs 100ms from DB)
- Leaderboards and rankings
- Real-time analytics counters
- Pub/Sub for real-time notifications
- Rate limiting
- Distributed locks

**Advantages:**
- Microsecond response time
- Rich data structures (lists, sets, sorted sets, streams)
- Pub/Sub capabilities
- Atomic operations
- TTL (auto-expire data)

**Disadvantages:**
- Data loss risk if server fails (memory is volatile)
- Limited by RAM size (expensive at scale)
- Not suitable for large datasets
- Not ACID

**When to use:**
- Caching layer (reduce DB load by 80%)
- Sessions and authentication tokens
- Real-time features (notifications, counters, leaderboards)
- Message queue (Redis Streams)

**When NOT to use:**
- Primary database for persistent business data
- When dataset exceeds available RAM cost budget
- When you need complex queries

**AWS Service:** Amazon ElastiCache (Redis / Memcached), Amazon MemoryDB for Redis

---

## 4.5 Graph Database

**Simple meaning:** Data stored as nodes (entities) and edges (relationships). Excellent for highly connected data where relationships are as important as the data itself.

**How data is stored:**
```
Node:  An entity (person, product, place)
Edge:  A relationship between two nodes (directed/undirected, with properties)
Property: Metadata on nodes and edges

node: {id: "u1", type: "User", name: "John"}
edge: {from: "u1", to: "u2", type: "FOLLOWS", since: "2024-01"}
```

**Example data structure:**
```
Social Network Graph:
(John) ──FOLLOWS──> (Jane)
(John) ──FOLLOWS──> (Raj)
(Jane) ──LIKES────> [Post: "AWS Guide"]
(Raj)  ──LIKES────> [Post: "AWS Guide"]
(John) ──PURCHASED─> [Product: iPhone15]
(Jane) ──PURCHASED─> [Product: iPhone15]

Query: "Friends of John who bought iPhone15 that John also bought"
→ Find: MATCH (John)-[:FOLLOWS]->(friend)-[:PURCHASED]->(p:Product {name:"iPhone15"})
        WHERE (John)-[:PURCHASED]->(p)
→ Result: [Jane]  (friend recommendations based on shared purchase!)
```

**Real-world use case:**
- Social networks (friend suggestions, follower graphs)
- Fraud detection (money flow networks, suspicious transaction patterns)
- Recommendation engines (bought this → bought that)
- Knowledge graphs
- Network topology management
- Identity graphs

**Advantages:**
- Natural for relationship-heavy queries
- Very fast for traversing relationships (no JOINs needed)
- Flexible schema
- Powerful query language (Cypher, Gremlin)

**Disadvantages:**
- Not good for tabular/relational data
- Less mature ecosystem
- Harder to scale horizontally
- Not suitable for simple CRUD applications

**When to use:**
- Fraud detection (money flow graphs)
- Social networks
- Recommendation systems
- Knowledge bases and ontologies

**When NOT to use:**
- Simple CRUD operations
- Reporting and analytics
- When data has no real graph relationships

**AWS Service:** Amazon Neptune

---

## 4.6 Wide-Column Database

**Simple meaning:** Stores data in tables with rows and columns, but unlike RDBMS, each row can have different columns. Columns are grouped into "column families." Designed for massive horizontal scale.

**How data is stored:**
```
Row Key: unique identifier for each row
Column Family: group of related columns
Each row can have different columns (sparse data OK)

RowKey          | personal_info          | contact              | orders
----------------|------------------------|----------------------|---------
user:john       | name:John, age:30      | email:john@..        | o1:101, o2:102
user:jane       | name:Jane              | email:jane@..., ph:xx| o1:103
user:anonymous  | (no personal info)     | ip:192.168.1.1       |
```

**Real-world use case:**
- Time-series data at massive scale (IoT, metrics)
- Event logging (write millions of events per second)
- User activity tracking
- Cassandra is used by Netflix, Twitter, Discord

**Advantages:**
- Massive write throughput (millions per second)
- Horizontal scaling across many nodes
- No single point of failure
- Flexible columns
- Great for time-series and write-heavy workloads

**Disadvantages:**
- Limited query flexibility (must design around access patterns)
- No JOINs
- Eventual consistency (tunable)
- Complex to operate

**When to use:**
- IoT data ingestion at massive scale
- Time-series metrics
- Event logging and audit trails
- Write-heavy workloads requiring horizontal scale

**When NOT to use:**
- Complex relational queries
- Small datasets (overkill)
- When you need strong consistency everywhere

**AWS Service:** Amazon Keyspaces (Apache Cassandra-compatible)

---

## 4.7 Time-Series Database

**Simple meaning:** Optimized for storing and querying data points indexed by timestamp. Data arrives in time order. Queries usually ask "what was the value at time X?" or "what is the trend over the last hour?"

**How data is stored:**
```
Each record: timestamp + dimensions (tags) + measures (values)

{
  "timestamp": "2024-01-15T10:00:00.123Z",
  "device_id": "sensor-001",        // dimension (metadata, indexed)
  "location": "factory-floor-A",    // dimension
  "temperature": 72.5,              // measure (value)
  "humidity": 65.2,                 // measure
  "pressure": 1013.2                // measure
}
```

**Data compression:** Time-series databases use columnar storage and delta encoding. Instead of storing `1000000, 1000001, 1000002...` they store the start value and the deltas (`+1, +1...`). This achieves 10-100x compression.

**Real-world use case:**
- IoT sensor data (temperature, pressure, GPS, vibration)
- Infrastructure metrics (CPU%, memory, network I/O over time)
- Financial market prices (stock prices every millisecond)
- Application performance monitoring (APM)
- Smart home devices

**Advantages:**
- Extremely efficient storage (compression for time-series patterns)
- Fast time-range queries
- Built-in functions: avg, min, max, interpolation, downsampling
- Automatic data retention policies (auto-delete old data)

**Disadvantages:**
- Purpose-built — not good for general data
- No complex JOINs
- Not suitable for relational data

**When to use:**
- Any data that is naturally ordered by time
- Metrics, monitoring, IoT, sensor data
- When you need to query "last 24 hours" or "aggregated by hour"

**When NOT to use:**
- Business data with relationships
- User management
- E-commerce orders

**AWS Service:** Amazon Timestream

---

## 4.8 Search Database (Search Engine Database)

**Simple meaning:** Optimized for full-text search and complex search queries across large amounts of text. Inverted index allows searching documents by any word.

**How data is stored:**
```
Inverted index:
Word "payment" → [doc_id:1, doc_id:5, doc_id:12]
Word "failed"  → [doc_id:1, doc_id:8, doc_id:15]

Search: "payment failed"
→ Find docs containing both "payment" AND "failed"
→ Intersect: [doc_id:1]
→ Return: document 1 (ranked by relevance score)
```

**Example documents:**
```json
{
  "_id": "log-001",
  "timestamp": "2024-01-15T10:00:00Z",
  "service": "payment-service",
  "level": "ERROR",
  "message": "Payment failed for order 12345: connection timeout to bank API",
  "trace_id": "abc-123",
  "user_id": 456
}
```

**Real-world use case:**
- Application log search (find all errors in production logs)
- Website search (Amazon's product search)
- E-commerce product search with filters
- Security analytics (SIEM)
- Log management and analytics (ELK Stack)

**Advantages:**
- Full-text search with relevance ranking
- Complex query language (boolean, fuzzy, phrase)
- Aggregations and analytics
- Near-real-time indexing
- Horizontal scaling

**Disadvantages:**
- Not ACID, not for transactional data
- Eventually consistent
- Duplicate data (search DB + primary DB)
- Expensive storage (index can be 3-5x data size)

**When to use:**
- Product/content search functionality
- Log aggregation and analysis
- Application monitoring
- Any full-text search requirement

**When NOT to use:**
- Primary data store for business entities
- Transactional data
- Simple exact-match queries (use regular DB index)

**AWS Service:** Amazon OpenSearch Service

---

## 4.9 Data Warehouse

**Simple meaning:** A database optimized for analytics and reporting. Stores historical data from multiple sources. Optimized for large-scale aggregations and complex queries (OLAP).

**How data is stored:**
```
Columnar storage (not row-based):

Row-based (OLTP):    Reads entire row to get one column value
| user_id | name  | email       | city     |
| 1       | John  | john@...    | Mumbai   |
| 2       | Jane  | jane@...    | Delhi    |

Columnar (OLAP):     Reads only the columns needed
city column: [Mumbai, Delhi, Mumbai, Chennai...]
→ Count by city: scan just this one column (much faster!)
```

**Data pipeline:**
```
Source Systems (RDS, DynamoDB, S3, APIs)
    ↓ ETL / ELT (Extract, Transform, Load)
    ↓ AWS Glue, DMS, Firehose
Data Warehouse (Redshift)
    ↓ Queries by analysts
Business Intelligence Tools (QuickSight, Tableau, Grafana)
```

**Real-world use case:**
- Monthly revenue reports
- Customer behavior analysis
- Marketing campaign performance
- Fraud pattern analysis
- Business intelligence dashboards

**Advantages:**
- Extremely fast for aggregate queries on large datasets
- Columnar storage = high compression + fast analytical reads
- Can query terabytes/petabytes of data
- Integrates with BI tools

**Disadvantages:**
- Not for real-time transactional data (latency in loading new data)
- Expensive for small datasets
- Not designed for updates (primarily append)
- Not suitable for OLTP workloads

**When to use:**
- Business intelligence and reporting
- Historical data analysis
- Cross-system data analysis
- When business teams need SQL access to all company data

**When NOT to use:**
- Real-time operational data
- OLTP workloads
- Low-latency queries for end-user applications

**AWS Service:** Amazon Redshift

---

## 4.10 Vector Database

**Simple meaning:** Stores data as high-dimensional vectors (arrays of numbers) that represent the "meaning" or "embedding" of text, images, or audio. Used for AI applications that need to find semantically similar content.

**How data is stored:**
```
Text "Customer is angry about payment failure" 
→ AI embedding model (e.g., OpenAI text-embedding-3, Amazon Titan)
→ Vector: [0.023, -0.156, 0.892, ..., 0.034]  (1536 dimensions)

Vector stored with metadata:
{
  "id": "doc-001",
  "vector": [0.023, -0.156, 0.892, ...1536 numbers...],
  "metadata": {
    "text": "Customer is angry about payment failure",
    "category": "complaint",
    "date": "2024-01-15"
  }
}
```

**Similarity search:**
```
Query: "user is upset about transaction issue"
→ Convert to vector: [0.019, -0.148, 0.881, ...]
→ Find nearest vectors (cosine similarity)
→ Returns: "Customer is angry about payment failure" (semantically similar!)
Even though the words are different, the MEANING is similar
```

**Real-world use case:**
- AI chatbots with memory (RAG - Retrieval Augmented Generation)
- Semantic document search
- Product recommendation by description similarity
- Image similarity search
- Fraud detection by behavioral patterns

**Advantages:**
- Find semantically similar content (not just keyword match)
- Powers AI/LLM applications with knowledge base
- Works with any type of data (text, images, audio)

**Disadvantages:**
- Requires AI embedding model to convert data
- Approximate nearest neighbor search (not exact)
- High storage for large vector dimensions
- Relatively new — tooling still maturing

**When to use:**
- Building AI chatbots with company-specific knowledge (RAG)
- Semantic search applications
- Recommendation systems
- Image/video search

**When NOT to use:**
- Simple keyword search (use OpenSearch/Elasticsearch)
- Transactional data
- When you don't need semantic similarity

**AWS Services:** Aurora PostgreSQL with pgvector extension, OpenSearch vector search, Amazon Bedrock Knowledge Bases

---

## TYPES OF DATABASES — COMPARISON TABLE

| Type | Storage Format | Query Language | Scaling | ACID | Best Use Case | AWS Service |
|------|---------------|----------------|---------|------|---------------|-------------|
| Relational | Tables (rows+cols) | SQL | Vertical | Full | Transactions, OLTP | RDS, Aurora |
| Key-Value | Key → Value | Get/Put/Delete | Horizontal | No | Cache, sessions | ElastiCache |
| Document | JSON documents | API, MongoDB QL | Horizontal | Partial | Catalogs, profiles | DocumentDB |
| In-memory | RAM data structures | Commands | Horizontal | No | Cache, real-time | ElastiCache, MemoryDB |
| Graph | Nodes + Edges | Cypher, Gremlin | Moderate | Yes | Social, fraud | Neptune |
| Wide-column | Column families | CQL (Cassandra) | Horizontal | Tunable | IoT, metrics | Keyspaces |
| Time-series | Timestamp + measures | SQL-like | Horizontal | No | IoT, monitoring | Timestream |
| Search | Inverted index | Query DSL | Horizontal | No | Full-text search | OpenSearch |
| Data Warehouse | Columnar | SQL | MPP scale-out | No | Analytics | Redshift |
| Vector | Embeddings | Similarity API | Horizontal | No | AI/ML, semantic | pgvector, OpenSearch |

---

## KEY POINTS — Section 4

- Each database type solves a specific problem — no one-size-fits-all
- Relational: ACID, relationships, complex queries → financial systems
- Key-Value: speed, simplicity → cache, sessions
- Document: flexible schema, nested data → product catalog
- In-memory: microsecond speed → Redis for everything real-time
- Graph: relationships ARE the data → fraud, social networks
- Time-series: compressed timestamp data → IoT, metrics
- Search: inverted index for text search → logs, product search
- Data Warehouse: columnar, OLAP, analytics → business reporting
- Vector: AI embeddings for semantic similarity → RAG, recommendations

## COMMON MISTAKES — Section 4

- Using relational DB for caching (too slow/heavy — use Redis)
- Using Redis as primary database (data loss on restart without persistence)
- Using relational DB for analytics at scale (use Redshift)
- Using a single database for everything (polyglot persistence is normal!)
- Ignoring eventual consistency in distributed NoSQL databases
- Not understanding that most production systems use 3-5 types of databases

## INTERVIEW QUESTIONS — Section 4

1. What is the difference between SQL and NoSQL? When would you use each?
2. What is a vector database? What is it used for?
3. Why do we use Redis in front of a PostgreSQL database?
4. What is the difference between a data warehouse and a regular database?
5. When would you use a graph database?
6. What type of database would you use for IoT sensor data?

## HANDS-ON TASK — Section 4

1. Set up Redis locally and run: SET user:session:abc "eyJhbGc..." | GET user:session:abc
2. Explore DynamoDB Free Tier: create a table, insert items, query by key
3. Look at Amazon OpenSearch console — explore what index mapping looks like
4. Read: AWS Database Selection Guide (https://aws.amazon.com/products/databases/)
