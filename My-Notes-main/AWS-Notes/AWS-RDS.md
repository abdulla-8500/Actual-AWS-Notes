# 🗄️🚀 AWS RDS — Amazon Relational Database Service

<p align="center">

**Amazon Relational Database Service**

![AWS RDS](https://img.shields.io/badge/AWS-RDS-orange?style=for-the-badge&logo=amazon-aws)
![Cloud Database](https://img.shields.io/badge/Cloud-Database-blue?style=for-the-badge)
![DevOps Learning](https://img.shields.io/badge/DevOps-Learning-success?style=for-the-badge)

</p>

---

## 📚 Table of Contents

1. [🗄️ What is RDS?](#1--what-is-rds)
2. [🤔 Why Do We Use RDS?](#2--why-do-we-use-rds)
3. [🧰 What Does RDS Provide?](#3--what-does-rds-provide)
4. [🧱 RDS Basic Concepts](#4--rds-basic-concepts)
5. [🛢️ Supported Database Engines](#5--supported-database-engines)
6. [⚙️ DB Instance Classes](#6--db-instance-classes)
7. [💾 RDS Storage](#7--rds-storage)
8. [🛡️ Multi-AZ Deployment](#8--multi-az-deployment)
9. [📖 Read Replicas](#9--read-replicas)
10. [⚖️ Multi-AZ vs Read Replica](#10--multi-az-vs-read-replica)
11. [📸 Backups and Snapshots](#11--backups-and-snapshots)
12. [🔐 RDS Security](#12--rds-security)
13. [🔒 Encryption](#13--encryption)
14. [📊 Monitoring](#14--monitoring)
15. [🔌 RDS Proxy](#15--rds-proxy)
16. [🌟 Amazon Aurora](#16--amazon-aurora)
17. [💰 RDS Pricing](#17--rds-pricing)
18. [🏗️ Real Example: EC2 + RDS Architecture](#18--real-example-ec2--rds-architecture)
19. [📌 Quick Revision](#-quick-revision)
20. [🧠 One-Line Memory](#-one-line-memory)
21. [🗺️ Learning Map](#-learning-map)
22. [⭐ Final Memory](#-final-memory)

---

# 1. 🗄️ What is RDS?

> **RDS = Relational Database Service**

Amazon RDS is an AWS service that makes it easy to **set up, run and scale a relational database in the cloud**.

AWS manages the routine database work for us, such as:

- 🖥️ Hardware setup
- 💿 Operating system patching
- 📸 Backups
- 🔄 Software updates
- 🛡️ Failover (with Multi-AZ)

We only focus on our **data and application**.

### 📋 What is a Relational Database?

A relational database stores data in **tables (rows and columns)**.

```text
📋 Students Table
┌────┬─────────┬────────┐
│ ID │ Name    │ City   │
├────┼─────────┼────────┤
│ 1  │ Rahul   │ Pune   │
│ 2  │ Sara    │ Delhi  │
└────┴─────────┴────────┘
```

We use **SQL** to work with this data.

### 🏗️ RDS Basic Architecture

```text
👤 User / Application
        │
        ▼
    🗄️ RDS Endpoint
        │
        ▼
  🖥️ DB Instance
        │
        ▼
   💾 EBS Storage
```

### 🧠 Easy Memory

> **RDS = Managed Relational Database in AWS**

---

# 2. 🤔 Why Do We Use RDS?

Suppose a company needs a database for its application.

## ❌ Traditionally (Self-Managed Database)

```text
🖥️ Buy Physical Server
        ↓
💿 Install Operating System
        ↓
🛢️ Install Database Software
        ↓
🔧 Configure and Tune Database
        ↓
📸 Setup Backups Manually
        ↓
🔄 Do Patching and Updates
        ↓
📦 Store Data
```

## ✅ With RDS

```text
☁️ AWS
 ↓
🗄️ Create RDS Database
 ↓
⚙️ Select Engine and Instance Class
 ↓
🔐 Configure Security
 ↓
📦 Connect Application and Store Data
```

### ⭐ Main Reasons

- ❌ No need to install and manage database software on servers
- 📸 Automated backups
- 🔄 Easy software patching
- 🛡️ High availability with Multi-AZ
- 📈 Easy to scale (instance size and storage)
- 📖 Read Replicas for better read performance
- 🔒 Encryption support
- 📊 Monitoring with CloudWatch

---

# 3. 🧰 What Does RDS Provide?

RDS provides:

- 🖥️ DB Instances
- 🛢️ Multiple Database Engines
- ⚙️ Different Instance Classes
- 💾 Storage Options
- 🛡️ Multi-AZ High Availability
- 📖 Read Replicas
- 📸 Automated Backups and Snapshots
- 🔒 Encryption
- 🔐 Network Security (VPC, Security Groups)
- 📊 Monitoring (CloudWatch, Performance Insights)
- 🔄 Automatic Maintenance and Patching

### ⚠️ Important

> **In RDS, we cannot SSH into the database server or access its operating system.**

AWS manages the OS. We only access the **database** using its endpoint.

---

# 4. 🧱 RDS Basic Concepts

## 4.1 🖥️ DB Instance

A **DB Instance** is the **database server running in AWS**.

It runs a database engine and has its own CPU, memory and storage.

```text
🗄️ DB Instance
├── 🛢️ Database Engine (MySQL, PostgreSQL ...)
├── 🧠 CPU and Memory (Instance Class)
├── 💾 Storage
└── 🌐 Network
```

> **DB Instance = Database Server in RDS**

---

## 4.2 🛢️ DB Engine

A **DB Engine** is the **database software** that runs on the DB Instance.

Examples: MySQL, PostgreSQL, MariaDB, Oracle, SQL Server.

> **DB Engine = Database Software**

---

## 4.3 ⚙️ DB Instance Class

The **DB Instance Class** decides the **compute power** (CPU and RAM) of the DB Instance.

Examples:

```text
db.t3.micro
db.m5.large
db.r5.large
```

> **DB Instance Class = Power of the Database Server**

---

## 4.4 🌐 Endpoint

An **Endpoint** is the **address (DNS name)** used by our application to connect to the database.

### Example

```text
mydb.abc123xyz.ap-south-1.rds.amazonaws.com
```

Our application connects to this endpoint with a port (for example, MySQL uses `3306`).

### 💡 Important

Always connect using the **endpoint name**, not an IP address. During failover, AWS changes the target behind the endpoint automatically.

> **Endpoint = Connection Address of the Database**

---

## 4.5 🧩 DB Subnet Group

A **DB Subnet Group** is a collection of **subnets** in a VPC where RDS can place the DB Instance.

```text
🌐 VPC
│
└── 🧩 DB Subnet Group
      ├── 🔒 Private Subnet (AZ-a)
      └── 🔒 Private Subnet (AZ-b)
```

### ⚠️ Important

> A DB Subnet Group must have subnets in **at least 2 Availability Zones**.

> **DB Subnet Group = Subnets where RDS can run**

---

## 4.6 🔧 Parameter Group

A **Parameter Group** is a collection of **database engine settings** (configuration values).

Instead of editing a config file on a server, we change settings using a Parameter Group.

### Example Settings

- Maximum connections
- Character set
- Time zone

> **Parameter Group = Database Configuration Settings**

---

## 4.7 🧰 Option Group

An **Option Group** is used to enable **extra features** for some database engines (for example, Oracle and SQL Server).

> **Option Group = Extra Database Features**

---

# 5. 🛢️ Supported Database Engines

RDS supports multiple database engines.

```text
🛢️ RDS Engines
│
├── 🌟 Amazon Aurora (MySQL and PostgreSQL compatible)
├── 🐬 MySQL
├── 🐘 PostgreSQL
├── 🦭 MariaDB
├── 🔶 Oracle
├── 🪟 Microsoft SQL Server
└── 🏢 IBM Db2
```

### 📊 Quick Idea

| Engine         | Type                                  |
| -------------- | ------------------------------------- |
| Aurora         | AWS-built, MySQL/PostgreSQL compatible|
| MySQL          | Popular open source                   |
| PostgreSQL     | Open source, advanced features        |
| MariaDB        | Open source, MySQL-like               |
| Oracle         | Commercial (license needed)           |
| SQL Server     | Commercial (Microsoft)                |
| Db2            | Commercial (IBM)                      |

### 🧠 Remember

> **Open Source Engines = No license fee** (MySQL, PostgreSQL, MariaDB)

> **Commercial Engines = License needed** (Oracle, SQL Server, Db2)

---

# 6. ⚙️ DB Instance Classes

Different applications need different power.

RDS provides different **Instance Class families**.

```text
⚙️ DB Instance Classes
│
├── 🟢 Standard (m)
├── 🧠 Memory Optimized (r, x)
└── 💡 Burstable (t)
```

## 6.1 🟢 Standard Classes (m)

Balanced CPU and memory.

**Used for:** General database workloads.

**Examples:**

```text
db.m5.large
db.m6g.large
```

> **Standard = Balanced CPU + RAM**

---

## 6.2 🧠 Memory Optimized Classes (r, x)

More memory for each CPU.

**Used for:** Large databases and memory-heavy workloads.

**Examples:**

```text
db.r5.large
db.r6g.large
```

> **Memory Optimized = More RAM**

---

## 6.3 💡 Burstable Classes (t)

Gives a **baseline CPU performance** and can **burst** to higher performance when needed.

**Used for:** Development, testing, small websites and low-traffic apps.

**Examples:**

```text
db.t3.micro
db.t3.medium
```

> **Burstable = Low cost, good for dev/test**

---

# 7. 💾 RDS Storage

RDS uses **EBS volumes** to store database data.

### 📊 Storage Types

```text
💾 RDS Storage
│
├── 🟢 General Purpose SSD (gp2 / gp3)
├── ⚡ Provisioned IOPS SSD (io1 / io2)
└── 🕰️ Magnetic (Old / legacy)
```

## 7.1 🟢 General Purpose SSD (gp2 / gp3)

Good for most workloads.

**Used for:** Small and medium databases, dev/test, general applications.

> **General Purpose SSD = Default choice for most databases**

---

## 7.2 ⚡ Provisioned IOPS SSD (io1 / io2)

For applications needing **fast and consistent I/O performance**.

**Used for:** Production databases, I/O-heavy applications.

> **Provisioned IOPS = High and consistent performance**

---

## 7.3 🕰️ Magnetic Storage

An **older** storage type kept for backward compatibility.

AWS recommends using SSD storage for new databases.

---

## 7.4 📈 Storage Auto Scaling

**Storage Auto Scaling** automatically increases the storage when the database is running out of space.

```text
💾 Storage Almost Full
        ↓
📈 RDS Increases Storage Automatically
        ↓
✅ No Downtime for Storage Increase
```

We set a **maximum storage limit**, and RDS will not grow beyond it.

> **Storage Auto Scaling = Storage grows automatically**

---

# 8. 🛡️ Multi-AZ Deployment

**Multi-AZ** is a feature that gives **high availability** to our database.

RDS keeps a **standby copy** of our database in a **different Availability Zone**.

### 🏗️ Multi-AZ Architecture

```text
              📱 Application
                    │
                    ▼
            🌐 RDS Endpoint
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
┌────────────────┐     ┌────────────────┐
│ 🖥️ Primary DB  │ ──► │ 💤 Standby DB  │
│   (AZ-a)       │ Sync│   (AZ-b)       │
└────────────────┘     └────────────────┘
```

### ⭐ How It Works

- Data is copied **synchronously** from Primary to Standby
- If the Primary fails, RDS **automatically fails over** to the Standby
- The **same endpoint** is used, so the application does not need changes

### 🔄 Failover Example

```text
❌ Primary DB Fails
        ↓
🔄 RDS Detects Failure
        ↓
✅ Standby Becomes New Primary
        ↓
📱 Application Keeps Using Same Endpoint
```

### ❓ When Does Failover Happen?

- Primary DB instance fails
- Availability Zone has an issue
- Instance type is changed
- Software patching (maintenance)

### ⚠️ Important

> **In a normal Multi-AZ DB Instance deployment, the standby is NOT used for reading or traffic.** It is only for failover.

> Multi-AZ is for **High Availability**, not for **performance**.

### 🧠 Simple Meaning

> **Multi-AZ = Standby copy in another AZ for automatic failover**

### 💡 Extra Note

RDS also has **Multi-AZ DB Cluster** deployment (for MySQL and PostgreSQL), where the standby instances can also be used to **read data**. For basic learning, remember the Multi-AZ DB Instance concept first.

---

# 9. 📖 Read Replicas

A **Read Replica** is a **read-only copy** of our main database.

It is used to **reduce the load** on the main database by sending read queries to the replica.

### 🏗️ Read Replica Architecture

```text
              📱 Application
              │            │
         ✏️ Write      📖 Read
              │            │
              ▼            ▼
     ┌──────────────┐   ┌────────────────┐
     │ 🖥️ Primary DB │──►│ 📖 Read Replica│
     └──────────────┘   └────────────────┘
                Async Replication
```

### ⭐ Key Points

- Data is copied **asynchronously** from the Primary to the Replica
- Replicas are **read-only** (SELECT queries)
- A Read Replica has its **own endpoint**
- We can create **multiple Read Replicas**
- Replicas can be in the **same Region or a different Region**
- A Read Replica can be **promoted** to become a standalone database

### 🎯 Used For

- 📈 Improving read performance
- 📊 Reports and analytics queries
- 🌍 Serving users in another Region
- 🛡️ Disaster recovery (by promoting a replica)

### ⚠️ Important

> Because replication is **asynchronous**, a Read Replica may be **slightly behind** the Primary (called **replica lag**).

### 🧠 Simple Meaning

> **Read Replica = Read-only copy to improve read performance**

---

# 10. ⚖️ Multi-AZ vs Read Replica

This is a very common confusion.

| 🛡️ Multi-AZ                      | 📖 Read Replica                     |
| -------------------------------- | ----------------------------------- |
| Used for **High Availability**   | Used for **Read Performance**       |
| **Synchronous** replication      | **Asynchronous** replication        |
| Standby is not used for reading (in Multi-AZ DB Instance) | Can be used for reading |
| **Automatic failover**           | Manual promotion needed             |
| Same endpoint after failover     | Has its own separate endpoint       |
| Within the same Region (different AZ) | Same Region or different Region |

### 🧠 Easy Memory

```text
🛡️ Multi-AZ
     ↓
Failure protection (Backup server ready)

📖 Read Replica
     ↓
Speed (More servers to read from)
```

---

# 11. 📸 Backups and Snapshots

RDS gives two ways to back up our database.

```text
📸 RDS Backups
│
├── 🤖 Automated Backups
└── 🖐️ Manual Snapshots
```

## 11.1 🤖 Automated Backups

RDS automatically takes **daily backups** and stores **transaction logs**.

### ⭐ Key Points

- Retention period can be set from **1 to 35 days**
- Allows **Point-in-Time Recovery (PITR)**
- Taken during a **backup window**
- Automated backups are **deleted when the DB instance is deleted** (unless we choose otherwise)

### ⏪ Point-in-Time Recovery

We can restore the database to **any specific time** within the retention period.

```text
🕐 10:00 AM  → Database OK
🕑 11:30 AM  → Someone deletes important data ❌
🕒 11:35 AM  → Restore to 11:29 AM ✅
```

> **PITR = Restore database to a specific time**

---

## 11.2 🖐️ Manual Snapshots

A **Manual Snapshot** is a backup that **we create ourselves**.

### ⭐ Key Points

- We take it whenever we want
- It is **kept until we delete it**
- It stays even after the DB instance is deleted
- Can be **copied** to another Region
- Can be **shared** with other AWS accounts

> **Manual Snapshot = Backup we take and keep as long as we want**

---

## 📊 Automated Backup vs Manual Snapshot

| 🤖 Automated Backup             | 🖐️ Manual Snapshot             |
| ------------------------------- | ------------------------------ |
| Taken automatically by RDS      | Taken by us                    |
| Retention: 1 to 35 days         | Kept until we delete it        |
| Supports Point-in-Time Recovery | Restores to snapshot time only |
| Deleted with the DB instance (by default) | Stays after DB deletion |

---

## 11.3 🔁 Restoring a Database

### ⚠️ Important

> **Restoring a backup or snapshot always creates a NEW DB instance** (with a new endpoint). It does not overwrite the existing one.

```text
📸 Snapshot / Backup
        ↓
🔁 Restore
        ↓
🆕 New DB Instance (New Endpoint)
```

---

# 12. 🔐 RDS Security

RDS security has many layers.

```text
🔐 RDS Security
│
├── 🌐 VPC (Network Isolation)
├── 🧩 Private Subnets
├── 🛡️ Security Groups
├── 👤 Database Users and Passwords
├── 📜 IAM
├── 🗝️ AWS Secrets Manager
└── 🔒 Encryption
```

## 12.1 🌐 VPC and Private Subnet

RDS runs inside a **VPC**.

For safety, we place the database in a **Private Subnet** so the internet cannot reach it directly.

> **Best Practice: Keep databases in private subnets.**

---

## 12.2 🛡️ Security Group

A Security Group controls **who can connect** to the database.

### 🔐 Example Inbound Rule

| Type          | Port | Source        | Purpose                     |
| ------------- | ---: | ------------- | --------------------------- |
| MySQL/Aurora  | 3306 | Web Server SG | Only web servers can connect|

### 📌 Common Database Ports

| Engine      | Default Port |
| ----------- | -----------: |
| MySQL       |         3306 |
| MariaDB     |         3306 |
| PostgreSQL  |         5432 |
| Oracle      |         1521 |
| SQL Server  |         1433 |

### ⚠️ Important

> Do **not** open the database port to `0.0.0.0/0` (the entire internet).

---

## 12.3 🌍 Public Accessibility

RDS has a setting called **Publicly Accessible**.

```text
Publicly Accessible = No   → Only reachable from inside the VPC (Recommended)
Publicly Accessible = Yes  → Gets a public IP and can be reached from the internet
```

### 💡 Tip

Keep it **No** for production databases.

---

## 12.4 📜 IAM

IAM controls **who can manage RDS** (create, delete, modify databases).

IAM can also be used for **IAM Database Authentication**, so users can log in with a temporary token instead of a password (supported for some engines).

---

## 12.5 🗝️ AWS Secrets Manager

Instead of storing the database password inside application code, we can store it in **AWS Secrets Manager**.

It can also **rotate passwords automatically**.

> **Never hard-code database passwords in your code.**

---

# 13. 🔒 Encryption

RDS supports encryption to protect data.

```text
🔒 RDS Encryption
│
├── 💾 Encryption at Rest
└── 🌐 Encryption in Transit
```

## 13.1 💾 Encryption at Rest

Protects data **stored on disk**, including:

- Database storage
- Automated backups
- Snapshots
- Read Replicas

RDS uses **AWS KMS** keys for this.

### ⚠️ Important

> **Encryption at rest is selected when the DB instance is created.** We cannot directly turn it on for an existing unencrypted DB instance.

### 🔁 How to Encrypt an Existing Unencrypted Database

```text
🗄️ Unencrypted DB
        ↓
📸 Take Snapshot
        ↓
📋 Copy Snapshot with Encryption Enabled
        ↓
🔁 Restore from Encrypted Snapshot
        ↓
🔒 New Encrypted DB
```

---

## 13.2 🌐 Encryption in Transit

Protects data **while it travels** between the application and the database.

It uses **SSL/TLS**.

### 🧠 Easy Memory

```text
💾 At Rest     → Data stored on disk is protected
🌐 In Transit  → Data moving on the network is protected
```

---

# 14. 📊 Monitoring

RDS provides different tools to monitor database health and performance.

```text
📊 RDS Monitoring
│
├── 📈 CloudWatch Metrics
├── 🔬 Enhanced Monitoring
├── 🚀 Performance Insights
└── 🔔 RDS Events
```

## 14.1 📈 CloudWatch Metrics

Basic metrics collected automatically.

**Examples:**

- CPU Utilization
- Database Connections
- Free Storage Space
- Read/Write IOPS
- Replica Lag

---

## 14.2 🔬 Enhanced Monitoring

Gives **detailed operating system level metrics** (like memory and process information) of the DB instance.

---

## 14.3 🚀 Performance Insights

Helps us **find performance problems** in the database, such as slow queries.

> **Performance Insights = Find what is slowing the database**

---

## 14.4 🔔 RDS Events

RDS sends notifications for events such as:

- Failover
- Backup completed
- Low storage
- Maintenance

These can be sent using **Amazon SNS**.

---

# 15. 🔌 RDS Proxy

**RDS Proxy** is a managed service that sits **between the application and the database**.

It **pools and shares database connections**.

### 🏗️ Architecture

```text
📱 Application (Many Connections)
          │
          ▼
    🔌 RDS Proxy
   (Connection Pool)
          │
          ▼
    🗄️ RDS Database
   (Fewer Connections)
```

### ⭐ Benefits

- 🔌 Reduces load caused by many connections
- ⚡ Faster and smoother failover handling
- 🔐 Can use IAM authentication and Secrets Manager
- 📈 Useful for applications such as **AWS Lambda** that open many short connections

> **RDS Proxy = Connection pool in front of RDS**

---

# 16. 🌟 Amazon Aurora

**Amazon Aurora** is a database engine **built by AWS** and available through RDS.

It is **compatible with MySQL and PostgreSQL**.

### ⭐ Key Points

- Designed for **high performance and availability**
- Data is stored in a **cluster volume** that is automatically copied across **3 Availability Zones** (6 copies of data)
- Storage **grows automatically**
- Supports up to **15 Aurora Replicas**
- Faster failover than normal RDS engines

### 🏗️ Aurora Architecture

```text
              📱 Application
              │            │
         ✏️ Writer       📖 Reader
          Endpoint       Endpoint
              │            │
              ▼            ▼
      ┌──────────┐   ┌──────────────────┐
      │ ✏️ Writer │   │ 📖 Aurora Replicas│
      │ Instance │   │ (up to 15)       │
      └────┬─────┘   └────────┬─────────┘
           └────────┬─────────┘
                    ▼
        💾 Shared Cluster Storage
      (6 copies across 3 AZs)
```

### 🌩️ Aurora Serverless

**Aurora Serverless** automatically **adjusts database capacity** based on application demand.

Useful for **unpredictable or changing workloads**.

### 📊 RDS (MySQL) vs Aurora

| 🐬 RDS MySQL / PostgreSQL        | 🌟 Aurora                              |
| -------------------------------- | -------------------------------------- |
| Standard open source engine on RDS | AWS-built, MySQL/PostgreSQL compatible |
| Uses EBS storage for each instance | Shared cluster storage                 |
| Up to 15 Read Replicas (supported engines) | Up to 15 Aurora Replicas       |
| Normal cost                      | Usually higher cost, higher performance|

### 🧠 Simple Meaning

> **Aurora = AWS-built high-performance database, compatible with MySQL/PostgreSQL**

---

# 17. 💰 RDS Pricing

RDS charges mainly depend on:

```text
💰 RDS Cost
│
├── 🖥️ DB Instance (per hour, depends on instance class)
├── 💾 Storage (per GB per month)
├── ⚡ Provisioned IOPS (if used)
├── 📸 Backup Storage (beyond free amount)
├── 🌐 Data Transfer Out
└── 🛡️ Multi-AZ (extra standby cost)
```

## 💳 Pricing Options

### 1️⃣ On-Demand

Pay per hour for the DB instance with no long-term commitment.

> **On-Demand = Pay as You Use**

### 2️⃣ Reserved Instances

Commit for **1 or 3 years** and get a **discount** compared to On-Demand.

Best for databases that run **continuously** (like production databases).

> **Reserved = Commit for long time, pay less**

### 💡 Cost Tips

- Use **small burstable instances** for dev/test
- **Stop** (or delete) test databases when not needed
- Use **Reserved Instances** for production databases
- Delete **old manual snapshots** that are not needed

### ⚠️ Important

> A **stopped** RDS instance is automatically started again after **7 days**.

> **Multi-AZ increases cost**, because we pay for the standby too.

---

# 18. 🏗️ Real Example: EC2 + RDS Architecture

This is the most common real-world use of RDS.

## 🎯 Requirement

- Website should be reachable from the internet
- Database should be **private and safe**
- Database should be **highly available**

## 🏗️ Architecture

```text
                        🌍 Internet
                           │
                           ▼
                  🚪 Internet Gateway
                           │
┌──────────────────────── 🌐 VPC ──────────────────────────────┐
│                          │                                    │
│   ┌──────────── 🌍 Public Subnet ──────────────────────┐      │
│   │            🖥️ Web Server (EC2)                      │      │
│   └─────────────────────┬──────────────────────────────┘      │
│                         │ Port 3306                           │
│                         ▼                                     │
│   ┌──────────── 🔒 Private Subnets ────────────────────┐      │
│   │                                                    │      │
│   │   AZ-a: 🗄️ RDS Primary ───► AZ-b: 💤 RDS Standby   │      │
│   │                                                    │      │
│   └────────────────────────────────────────────────────┘      │
└───────────────────────────────────────────────────────────────┘
```

## 🪜 Steps to Build It

```text
1. Create VPC with Public and Private Subnets (2 AZs)
2. Create Security Group for Web Server (Web SG)
3. Create Security Group for Database (DB SG)
     → Allow port 3306 only from Web SG
4. Create DB Subnet Group using Private Subnets
5. Create RDS Database
     → Choose Engine and Instance Class
     → Enable Multi-AZ
     → Publicly Accessible = No
     → Select DB Subnet Group and DB SG
     → Enable Automated Backups and Encryption
6. Launch EC2 Web Server in Public Subnet
7. Connect EC2 to RDS using the RDS Endpoint
```

## 🔐 Security Group Setup

```text
Web SG
├── Allow HTTP  80  from 0.0.0.0/0
├── Allow HTTPS 443 from 0.0.0.0/0
└── Allow SSH   22  from My IP

DB SG
└── Allow MySQL 3306 from Web SG only
```

---

## ⚖️ RDS vs Database on EC2

| 🗄️ RDS (Managed)                   | 🖥️ Database on EC2 (Self-Managed)  |
| ---------------------------------- | ---------------------------------- |
| AWS manages OS and patching        | We manage OS and patching          |
| Automated backups                  | We set up backups ourselves        |
| Easy Multi-AZ and Read Replicas    | We set up replication ourselves    |
| No OS access                       | Full OS access                     |
| Less work                          | More control, more work            |

### 🧠 Easy Memory

```text
🗄️ RDS          = Less work, AWS manages it
🖥️ DB on EC2    = More control, we manage everything
```

---

# 📌🧠 RDS Quick Revision

```text
🗄️ RDS
│
├── 🧱 Basics
│   ├── 🖥️ DB Instance
│   ├── 🛢️ DB Engine
│   ├── ⚙️ Instance Class
│   ├── 🌐 Endpoint
│   ├── 🧩 DB Subnet Group
│   └── 🔧 Parameter Group
│
├── 🛢️ Engines
│   ├── 🌟 Aurora
│   ├── 🐬 MySQL
│   ├── 🐘 PostgreSQL
│   ├── 🦭 MariaDB
│   ├── 🔶 Oracle
│   └── 🪟 SQL Server
│
├── 💾 Storage
│   ├── 🟢 General Purpose SSD
│   ├── ⚡ Provisioned IOPS
│   └── 📈 Storage Auto Scaling
│
├── 🛡️ High Availability and Scaling
│   ├── 🛡️ Multi-AZ
│   └── 📖 Read Replicas
│
├── 📸 Backup
│   ├── 🤖 Automated Backups
│   └── 🖐️ Manual Snapshots
│
├── 🔐 Security
│   ├── 🌐 VPC / Private Subnet
│   ├── 🛡️ Security Group
│   ├── 🗝️ Secrets Manager
│   └── 🔒 Encryption
│
├── 📊 Monitoring
│   ├── 📈 CloudWatch
│   └── 🚀 Performance Insights
│
└── 🔌 Extra
    └── RDS Proxy
```

---

# 🧠⚡ RDS One-Line Memory

| Concept                    | Easy Memory                                   |
| -------------------------- | --------------------------------------------- |
| 🗄️ **RDS**                | Managed Relational Database                   |
| 🖥️ **DB Instance**        | Database Server in RDS                        |
| 🛢️ **DB Engine**          | Database Software                             |
| ⚙️ **Instance Class**      | Power of the Database Server                  |
| 🌐 **Endpoint**            | Connection Address of the Database            |
| 🧩 **DB Subnet Group**     | Subnets where RDS can run                     |
| 🔧 **Parameter Group**     | Database Configuration Settings               |
| 🟢 **gp2 / gp3**           | General Purpose SSD                           |
| ⚡ **Provisioned IOPS**    | High and Consistent Performance               |
| 📈 **Storage Auto Scaling**| Storage Grows Automatically                   |
| 🛡️ **Multi-AZ**           | Standby in Another AZ for Failover            |
| 📖 **Read Replica**        | Read-Only Copy for Better Read Performance    |
| 🤖 **Automated Backup**    | Daily Backup, 1 to 35 Days, PITR              |
| 🖐️ **Manual Snapshot**    | Backup Kept Until We Delete It                |
| 🔐 **Security Group**      | Controls Who Can Connect                      |
| 🔒 **Encryption**          | Protects Stored and Moving Data               |
| 🔌 **RDS Proxy**           | Connection Pool in Front of RDS               |
| 🌟 **Aurora**              | AWS-Built High-Performance Database           |

---

# 🗺️ RDS Learning Map

```text
                          ☁️ AWS RDS
                               │
      ┌────────────────────────┼────────────────────────┐
      │                        │                        │
      ▼                        ▼                        ▼
   DATABASE                 AVAILABILITY             SECURITY
      │                        │                        │
      ├── DB Instance          ├── Multi-AZ             ├── VPC
      ├── DB Engine            ├── Read Replica         ├── Security Group
      ├── Instance Class       └── Backups              ├── Encryption
      └── Storage                  ├── Automated        └── Secrets Manager
                                   └── Snapshots
      │
      ▼
  PERFORMANCE
      │
      ├── Read Replicas
      ├── RDS Proxy
      ├── Performance Insights
      └── Aurora
      │
      ▼
   MONITORING
      │
      ├── CloudWatch
      ├── Enhanced Monitoring
      └── RDS Events
      │
      ▼
    PRICING
      │
      ├── On-Demand
      └── Reserved Instances
```

---

# ⭐ Final Memory

```text
RDS
 │
 ├── What is it?
 │      └── Managed Relational Database
 │
 ├── What runs the database?
 │      └── DB Instance
 │
 ├── Which database software?
 │      └── DB Engine
 │
 ├── How powerful?
 │      └── Instance Class
 │
 ├── How to connect?
 │      └── Endpoint
 │
 ├── Where does it run?
 │      └── DB Subnet Group (Private Subnets)
 │
 ├── How to avoid downtime?
 │      └── Multi-AZ
 │
 ├── How to improve read speed?
 │      └── Read Replica
 │
 ├── How to take backups?
 │      └── Automated Backups + Manual Snapshots
 │
 ├── How to secure it?
 │      └── Security Group + Encryption + Secrets Manager
 │
 ├── How to reduce connection load?
 │      └── RDS Proxy
 │
 └── Which AWS-built engine?
        └── Aurora
```

---

<p align="center">

## 🗄️ RDS — The Managed Database Service of AWS

**Learn → Practice → Build → Deploy → Automate**

</p>
