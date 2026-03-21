---
title: "Unit I: Introduction to NoSQL Databases"
published: 2025-04-20
description: "Simple study notes on NoSQL databases."
tags: ["Database", "NoSQL", "DBS302"]
category: Database
draft: false
---

# Unit I: NoSQL Databases

## **0. Quick RDBMS Review**

NoSQL is easier to understand when you compare it to **RDBMS** (traditional SQL databases).

### Basic RDBMS Ideas:

- **Tables:** rows and columns
- **Keys:** primary key, foreign key
- **SQL:** CREATE, INSERT, SELECT, UPDATE, DELETE
- **ACID:** Atomicity, Consistency, Isolation, Durability (strong guarantees)
- **Design:** tables must be planned upfront

---

## **1. What is NoSQL?**

### **1.1 Simple Definition**

**NoSQL** = databases that don't use tables and SQL. They store data flexibly and scale horizontally across many computers.

### 🔸 Main Features:

- **Flexible schema:** data doesn't need fixed structure; different records can have different fields
- **No rigid tables:** uses documents, key-value pairs, or graphs instead
- **Easy scaling:** add more computers instead of buying bigger servers
- **High availability:** copies data across multiple computers for safety
- **Looser rules:** allows eventual consistency instead of strict ACID

---

### **1.2 BASE vs ACID**

| Feature | ACID (SQL) | BASE (NoSQL) |
| --- | --- | --- |
| **Consistency** | Strong/always correct | **Eventual** (correct later) |
| **Availability** | May fail if problem | **Always responds** |
| **Scaling** | Grow server size | Add more servers |
| **Best for** | Banking, money | Social media, feeds |

---

### **1.3 NoSQL vs SQL Databases**

| Aspect | SQL | NoSQL |
| --- | --- | --- |
| **Structure** | Fixed tables | Flexible data shapes |
| **Schema** | Strict plan needed | Can change anytime |
| **Queries** | SQL language | Special APIs |
| **Joining data** | Native | Harder, needs code |
| **Scaling** | Vertical (bigger) | Horizontal (more) |

---

### **1.4 CAP Theorem (Simple Version)**

In distributed systems, pick TWO of these three:

- **C – Consistency:** all data is correct and same everywhere
- **A – Availability:** system always responds
- **P – Partition:** system works if network breaks

Most NoSQL picks **AP** (availability + works when broken) and allows eventual consistency.

---

## **2. Types of NoSQL Databases**

### **2.1 Key-Value Stores**

Stores pairs: (key, value) — like a dictionary.

- **Use:** caching, sessions, fast lookups
- **Examples:** Redis, DynamoDB
- **Limit:** can't search inside values

---

### **2.2 Document Databases**

Stores whole documents (JSON-like) with nested data.

- **Use:** user profiles, articles, product info
- **Examples:** MongoDB, CouchDB
- **Strength:** can query any field, supports nested data

---

### **2.3 Column-Family Stores**

Rows with different columns. Good for logging and metrics.

- **Use:** time-series data, sensor readings, logs
- **Examples:** Cassandra, HBase
- **Strength:** handles huge amounts of writes

---

### **2.4 Graph Databases**

Stores nodes (things) and edges (relationships between things).

- **Use:** social networks, recommendations, finding paths
- **Examples:** Neo4j, Neptune
- **Strength:** fast at finding connections

---

### **2.5 Time-Series Databases**

Stores data with timestamps (like a timeline).

- **Use:** monitoring, IoT sensors, metrics, financial data
- **Examples:** InfluxDB, Prometheus
- **Strength:** optimized for time-based queries

---

### **2.6 Vector Databases**

Stores numbers that represent data (embeddings for AI).

- **Use:** AI search, image similarity, recommendations
- **Examples:** Pinecone, Milvus
- **Strength:** finds similar items very fast

---

## **3. When to Use NoSQL**

### **3.1 Big Data**

- Large amounts of data (Volume)
- Data comes very fast (Velocity)
- Different data types (Variety)
- Example: Millions of logs per day

### **3.2 Real-Time Web Apps**

- Need fast response (low latency)
- Many users at same time
- Updates constantly
- Example: social media feeds, chats

### **3.3 Content Management**

- Many different types of content
- Schemas change often
- Easy to add new fields
- Example: news website, blogs

### **3.4 IoT & Sensors**

- Continuous data stream
- Large spike in writes
- Flexible metadata
- Example: smart city sensors, weather data

---

## **4. How to Choose a NoSQL Database**

### **4.1 Data Type & Queries**

- Simple lookups by key → Key-Value
- Flexible JSON documents → Document DB
- Time-based data → Time-Series DB
- Connected data (relationships) → Graph DB
- AI embeddings → Vector DB

### **4.2 Scaling & Load**

- How much data? (GB, TB, PB?)
- More reads or writes?
- One region or worldwide?

### **4.3 Consistency Needs**

- Money/banking? → Need strong consistency (SQL or CP)
- Social media likes? → Can wait a bit (eventual OK)

### **4.4 Tools & Support**

- Which language drivers available?
- Managed service (AWS, GCP, Azure)?
- Good documentation?

---

## **5. Real Example: Ride-Share App**

Different databases for different needs:

- **User profiles:** Document DB (MongoDB) - flexible fields
- **Live locations:** Key-Value DB (Redis) - fast updates
- **Trip history:** Document or Column DB - append-heavy
- **Payments:** SQL database - needs ACID transactions
- **Lesson:** use multiple database types together (polyglot persistence)

---

## **6. Common Mistakes**

| Mistake | Fix |
| --- | --- |
| Column-family = RDBMS tables | No, rows can have different columns |
| NoSQL is just "better SQL" | No, it's a trade-off (flexible vs strong consistency) |
| NoSQL can't be consistent | Wrong, some are very consistent |
| Design NoSQL like SQL | Wrong, design around how you'll query data |
| Use eventual consistency for money | Wrong, use SQL or strong consistency for critical data |

---

## **7. Key Points to Remember**

- **NoSQL** = flexible, scalable, distributed
- **6 types:** key-value, document, column, graph, time-series, vector
- **CAP Theorem:** pick 2 of 3 (Consistency, Availability, Partition tolerance)
- **AP is common:** availability + works when broken (eventual consistency)
- **CP is safer:** consistency + partition (but may fail)
- **Choose based on:** data shape, load, consistency needs, tools
- **Mix databases:** use multiple types in one system (polyglot)

---

## **8. Summary**

**NoSQL databases:** non-relational systems built for flexibility, scale, and distributed operation. They trade strict consistency for availability (BASE instead of ACID).

**CAP Theorem:** you must choose 2 of 3 things in distributed systems. Most NoSQL picks availability + partition tolerance (AP), meaning eventual consistency.

**6 main types:** key-value (fast lookups), document (JSON), column (time-series), graph (connections), time-series (timestamps), vector (AI).

**Pick based on:** what data looks like, how fast you need answers, how consistent data must be, and available tools.

**Real world:** use multiple databases together for different parts of your app (polyglot persistence).
