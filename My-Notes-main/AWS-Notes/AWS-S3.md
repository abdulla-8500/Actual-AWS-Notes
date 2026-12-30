# ☁️🚀 AWS S3 — Amazon Simple Storage Service

<p align="center">

**Amazon Simple Storage Service**

![AWS S3](https://img.shields.io/badge/AWS-S3-orange?style=for-the-badge&logo=amazon-aws)
![Cloud Storage](https://img.shields.io/badge/Cloud-Storage-blue?style=for-the-badge)
![DevOps Learning](https://img.shields.io/badge/DevOps-Learning-success?style=for-the-badge)

</p>

---

## 📚 Table of Contents

1. [☁️ What is S3?](#1-️-what-is-s3)
2. [🤔 Why Do We Use S3?](#2-why-do-we-use-s3)
3. [🧰 What Does S3 Provide?](#3-what-does-s3-provide)
4. [🧱 S3 Basic Concepts](#4-s3-basic-concepts)
5. [💾 S3 Storage Classes](#5-s3-storage-classes)
6. [🔄 Versioning](#6-versioning)
7. [🔐 S3 Permissions and Security](#7-s3-permissions-and-security)
8. [🔒 Encryption](#8-encryption)
9. [🛡️ S3 Security vs Encryption](#9-s3-security-vs-encryption)
10. [🌐 S3 Static Website Hosting](#10-s3-static-website-hosting)
11. [♻️ S3 Lifecycle Management](#11-s3-lifecycle-management)
12. [🔄 S3 Replication](#12-s3-replication)
13. [🚀 S3 Transfer Acceleration](#13-s3-transfer-acceleration)
14. [🧩 Multipart Upload](#14-multipart-upload)
15. [📌 Quick Revision](#-quick-revision)
16. [🧠 One-Line Memory](#-one-line-memory)
17. [🗺️ Learning Map](#-learning-map)
18. [⭐ Final Memory](#-final-memory)

---

# 1. ☁️ What is S3?

> **S3 = Simple Storage Service**

Amazon S3 is a secure object storage service provided by AWS.

It is used to **store and retrieve any amount of data from anywhere over the internet**.

S3 stores data as **Objects inside Buckets**.

### 📦 S3 Can Store

- 🖼️ Images
- 🎥 Videos
- 📄 Documents
- 💾 Backup files
- 🌐 Static website files
- 📝 Log files
- 📦 Application files

### ⚙️ It Provides

- 📈 Scalable Storage
- 🛡️ High Durability
- 🔐 Security Features
- 💰 Different Storage Classes

</br>
<p align="center">

![Amazon S3](https://github.com/samir-shaikh7/My-Notes/blob/main/AWS-Notes/Images/S3-def.png?raw=true)

</p>
---

### 🏗️ S3 Basic Architecture

```text
👤 User / Application
        │
        ▼
    ☁️ AWS S3
        │
        ▼
    🪣 Bucket
        │
        ▼
    📦 Object
```

### 🧠 Easy Memory

> **S3 = Object Storage in AWS**

---

# 2. 🤔 Why Do We Use S3?

Suppose a company has files that need to be stored.

## ❌ Traditional Storage

```text
🖥️ Buy Storage Server
        ↓
⚙️ Install Storage
        ↓
🔧 Manage Hardware
        ↓
📦 Store Files
```

## ✅ With S3

```text
☁️ AWS
 ↓
🪣 Create S3 Bucket
 ↓
📦 Upload Objects
 ↓
💾 Store Data
```

### ⭐ Main Reasons

- ❌ No need to manage physical storage hardware
- 📈 Highly scalable storage
- 📦 Store large amounts of data
- 🛡️ High durability
- 🌍 Access data from anywhere
- 💾 Different storage classes for different needs
- 🔄 Backup and disaster recovery
- 🌐 Static website hosting

---

# 3. 🧰 What Does S3 Provide?

S3 provides:

- 🪣 Buckets
- 📦 Objects
- 🔑 Object Keys
- 💾 Storage Classes
- 🔄 Versioning
- ♻️ Lifecycle Rules
- 🔒 Encryption
- 🛡️ Access Control
- 🔄 Replication
- 🔔 Event Notifications
- 🌐 Static Website Hosting

---

# 4. 🧱 S3 Basic Concepts

## 4.1 🪣 S3 Bucket

A **Bucket** is a container used to store objects in S3.

> **Bucket = Container for S3 Objects**

### 🧩 Core Relationship

```text
☁️ S3
 │
 └── 🪣 Bucket
       │
       ├── 📄 Object
       ├── 🖼️ Object
       └── 📦 Object
```

### Example

```text
my-website-bucket
│
├── 📄 index.html
├── 🎨 style.css
├── 🖼️ logo.png
└── 📁 images/
    ├── 🖼️ image1.jpg
    └── 🖼️ image2.jpg
```

### 🧠 Simple Meaning

> **Bucket = Container for S3 Objects**

### 💡 Important

Before uploading an object to S3, we normally create a bucket.

---

## 4.2 📦 S3 Object

An **Object** is the actual data stored inside an S3 bucket.

Every file stored in S3 is called an **Object**.

### Examples

```text
🖼️ photo.jpg
🎥 video.mp4
📄 resume.pdf
🌐 index.html
📦 backup.zip
```

An object consists mainly of:

```text
📦 Object
│
├── 📄 Data
├── 🔑 Key
└── 📝 Metadata
```

### 🧠 Simple Meaning

> **Object = File stored in S3**

---

## 4.3 🔑 Object Key

An **Object Key** is the name of the Object.

It is used to identify an object inside an S3 bucket.

### Example

```text
🪣 Bucket
│
├── 📄 index.html
├── 📁 images/logo.png
└── 📁 documents/resume.pdf
```

### 🧠 Important

S3 does not have traditional folders like a normal file system.

What looks like a folder is actually part of the **object key**.

### Example

```text
images/logo.png
│      │
│      └── 📄 Object name
│
└── 📁 Prefix
```

---

# 5. 💾 S3 Storage Classes

Different data has different access requirements.

For example:

- 🔥 Some data is accessed frequently.
- 💤 Some data is rarely accessed.
- 🧊 Some data is only kept for backup/archive.

S3 provides different **Storage Classes**.

### 📊 Storage Classes

```text
💾 S3 Storage Classes
│
├── 🟢 S3 Standard
├── 🧠 S3 Intelligent-Tiering
├── 🟡 S3 Standard-IA
├── 🟠 S3 One Zone-IA
├── ⚡ S3 Glacier Instant Retrieval
├── 🧊 S3 Glacier Flexible Retrieval
└── ❄️ S3 Glacier Deep Archive
```

## 5.1 🟢 S3 Standard

Used for data that is accessed frequently.

### Examples

- 🌐 Websites
- 💻 Applications
- 📄 Frequently accessed files

> **Standard = Frequently accessed data**

---

## 5.2 🧠 S3 Intelligent-Tiering

Used when the access pattern is unknown or changes over time.

AWS automatically moves objects between access tiers based on how often they are accessed.

```text
🔄 Changing Access Pattern
          ↓
🧠 Intelligent-Tiering
          ↓
🤖 AWS Automatically Changes Tier
          ↓
💰 Helps Reduce Storage Cost
```

> **Intelligent-Tiering = Changing or unknown access**

---

## 5.3 🟡 S3 Standard-IA

**IA = Infrequent Access**

Used for data that is accessed less frequently but needs quick access when required.

### Examples

- 📊 Old reports
- 💾 Backups
- 📄 Important files that are rarely accessed

> **Standard-IA = Infrequent access + Quick retrieval**

---

## 5.4 🟠 S3 One Zone-IA

Used for infrequently accessed data in a **single Availability Zone**.

### Examples

- 💾 Re-creatable backups
- 📄 Old data
- 🔄 Secondary copies of data
- 🗂️ Temporary data that is rarely accessed

> **One Zone-IA = Infrequent access + Quick retrieval + Stored in one Availability Zone**

---

## 5.5 ⚡ S3 Glacier Instant Retrieval

Used for archive data that still needs fast retrieval when required.

### Examples

- 🏥 Medical records
- 📄 Old documents
- 🗃️ Long-term archives
- 📊 Historical data

> **Glacier Instant Retrieval = Rarely accessed + Instant retrieval**

---

## 5.6 🧊 S3 Glacier Flexible Retrieval

Used for archive data where retrieval can take more time.

### Examples

- 💾 Old backups
- 🗃️ Archived files
- 📦 Long-term data
- 🛡️ Disaster recovery data

> **Glacier Flexible Retrieval = Rarely accessed + Retrieval in minutes to hours**

---

## 5.7 ❄️ S3 Glacier Deep Archive

Used for data that is very rarely accessed and needs to be stored for a long time at very low cost.

### Examples

- 💾 Long-term backups
- 🗃️ Old archives
- 📜 Historical records

> **Glacier Deep Archive = Very rarely accessed + Lowest storage cost + Long retrieval time**

---

## 🧠 Easy Storage Class Memory

```text
🔥 Frequently Used
       ↓
🟢 S3 Standard

🤔 Unknown / Changing Access
       ↓
🧠 Intelligent-Tiering

💤 Infrequent Access
       ↓
🟡 Standard-IA
🟠 One Zone-IA

🧊 Archive
       ↓
⚡ Glacier Instant Retrieval
🧊 Glacier Flexible Retrieval
❄️ Glacier Deep Archive
```

---

# 6. 🔄 Versioning

**S3 Versioning** is a feature that keeps multiple versions of an object.

It helps protect data from accidental deletion or overwriting.

### 🎯 Used To

- ♻️ Recover accidentally deleted objects
- ⏪ Recover previous versions
- 🛡️ Protect against accidental overwrites
- 📚 Maintain multiple versions of data

### Example

```text
📄 File
│
├── 🕐 Version 1
├── 🕑 Version 2
└── 🕒 Version 3
```

Suppose:

```text
website.zip
```

is uploaded.

Later, another `website.zip` is uploaded.

With versioning enabled:

```text
📦 website.zip
│
├── 🕐 Version 1
└── 🕑 Version 2
```

### 🧠 Simple Meaning

> **Versioning = Keep previous versions of objects**

---

# 7. 🔐 S3 Permissions and Security

S3 security controls **who can access which bucket or object and what they can do**.

### 🛡️ Common Security Mechanisms

```text
🔐 S3 Security
│
├── 📜 IAM Policy
├── 🪣 Bucket Policy
├── 📋 ACLs
└── 🚫 Block Public Access
```

### 🛡️ S3 Access Control Flow

```text
👤 Identity / Service
        │
        ▼
   📜 IAM Policy
        │
        ▼
    🪣 S3 Bucket
        │
        ▼
 📦 Bucket / Object
        │
        ▼
  ✅ Allow / ❌ Deny
```

## 7.1 📜 IAM Policy

An **IAM Policy** gives permissions to an IAM User, Group, or Role to access S3.

### Important Elements

| Element | Meaning |
|---|---|
| `Effect` | Says Allow or Deny |
| `Action` | Says what you can do |
| `Resource` | Says where you can do it |

### Example IAM Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

### Permission Examples

```text
📖 s3:GetObject      → Read Object
⬆️ s3:PutObject      → Upload Object
🗑️ s3:DeleteObject   → Delete Object
```

### Flow

```text
👤 IAM User / Role
        ↓
📜 IAM Policy
        ↓
🪣 S3 Permissions
        ↓
📖 Read / ✏️ Write / 🗑️ Delete
```

---

## 7.2 🪣 Bucket Policy

A **Bucket Policy** is a resource-based policy attached directly to an S3 bucket.

It controls who can access the S3 bucket and what actions they can perform.

Bucket policies are written in **JSON format**.

### Example Bucket Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:user/John"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

### Bucket Policy Controls

- 👤 Who can access?
- ⚙️ What actions are allowed?
- 📦 Which resources?

### Common Uses

- 🪣 Control access to a specific S3 bucket
- 👤 Give S3 access to specific AWS users or services
- 🌍 Allow users from another AWS account to access the bucket
- 📦 Control who can access objects in the bucket

---

## ⚖️ IAM Policy vs Bucket Policy

| 📜 IAM Policy | 🪣 Bucket Policy |
|---|---|
| Attached to User, Role, or Group | Attached to S3 Bucket |
| Identity-based policy | Resource-based policy |
| Controls what an identity can do | Controls access to an S3 resource |

### 🧠 Simple Difference

> **IAM Policy → What an identity can do**

> **Bucket Policy → Who can access an S3 resource**

---

## 7.3 📋 ACLs

**ACL = Access Control List**

S3 ACL is used to control access to S3 buckets and objects.

It controls:

- 👤 Who can access
- ⚙️ What they can do

ACL is an **older access control mechanism** in S3.

ACLs can control access to:

- 🪣 Buckets
- 📦 Objects

> 💡 For most modern S3 use cases, IAM policies and bucket policies are preferred.

---

## 7.4 🚫 Block Public Access

**Block Public Access** is used to prevent public access to S3 buckets and objects.

It helps protect data from accidental public exposure.

### 🔐 For Private Data

Keep **Block Public Access enabled**, unless there is a specific requirement to make data public.

```text
🚫 Block Public Access
        ↓
🛡️ Helps Prevent Public Access
        ↓
🔒 Protects Data From Accidental Exposure
```

---

# 8. 🔒 Encryption

S3 supports encryption to protect data.

### 🔐 Encryption Flow

```text
📄 Data
   │
   ▼
🔒 Encryption
   │
   ▼
☁️ S3
   │
   ├── 🔑 SSE-S3
   ├── 🔐 SSE-KMS
   └── 🗝️ SSE-C
```

### Main Server-Side Encryption Options

```text
🔒 S3 Encryption
│
├── 🔑 SSE-S3
├── 🔐 SSE-KMS
└── 🗝️ SSE-C
```

> **SSE = Server-Side Encryption**

## 8.1 🔑 SSE-S3

AWS manages the encryption keys.

S3 automatically encrypts objects when stored.

It is a simple option for most use cases.

```text
👤 You
 ↓
⬆️ Upload File
 ↓
☁️ S3
 ↓
🔒 AWS Encrypts File
```

### 🧠 Remember

> **SSE-S3 → S3 manages encryption keys**

---

## 8.2 🔐 SSE-KMS

Encryption uses **AWS KMS keys**.

It gives us more control over encryption keys.

```text
☁️ S3
 ↓
🔐 AWS KMS
 ↓
🔑 Encryption Key
```

Useful when we need more control over encryption keys and auditing.

### 🧠 Remember

> **SSE-KMS → KMS manages the encryption key**

---

## 8.3 🗝️ SSE-C

**SSE-C = Server-Side Encryption with Customer-Provided Keys**

We provide the encryption key.

S3 performs the encryption/decryption.

We are responsible for managing the key.

```text
👤 Customer
    ↓
🔑 Encryption Key
    ↓
☁️ S3
```

### 🧠 Remember

> **SSE-C → Customer provides the key**

---

# 9. 🛡️ S3 Security vs Encryption

| 🛡️ Security | 🔒 Encryption |
|---|---|
| Controls access | Protects data |
| IAM Policy | SSE-S3 |
| Bucket Policy | SSE-KMS |
| ACL | DSSE-KMS |
| Block Public Access | SSE-C |
| Answers **"Who can access?"** | Answers **"Can someone read the stored data?"** |

### 🧠 Easy Memory

```text
🛡️ Security
     ↓
👤 WHO can access?

🔒 Encryption
     ↓
📄 Protects stored data
```

---

# 10. 🌐 S3 Static Website Hosting

S3 can host **static websites**.

A static website mainly contains:

- 📄 HTML
- 🎨 CSS
- ⚙️ JavaScript
- 🖼️ Images

These files can be uploaded to an S3 bucket and served as a website.

### 🌐 Static Website Examples

- 👨‍💻 Portfolio
- 🏢 Company landing page
- 📚 Documentation
- 🛍️ Product landing page
- 🏪 Simple business website

### 🏗️ Static Website Architecture

```text
👤 Visitor
    │
    ▼
🌐 Website Request
    │
    ▼
🪣 S3 Bucket
    │
    ├── 📄 index.html
    ├── 🎨 style.css
    ├── ⚙️ script.js
    └── 🖼️ images/
```

### ⚙️ Basic Steps

1. 🪣 Create an S3 bucket
2. 📤 Upload website files
3. ⚙️ Enable Static Website Hosting
4. 🔧 Configure required website settings
5. 🌐 Access the website using the S3 website endpoint

> **Static Website Hosting = Hosting static website files using S3**

---

# 11. ♻️ S3 Lifecycle Management

**S3 Lifecycle Management** is used to automatically move or delete objects based on rules.

Instead of manually managing old files, S3 does it automatically.

## ♻️ Lifecycle Rule

A Lifecycle Rule tells S3 what to do with objects when certain conditions are met.

### Two Main Lifecycle Actions

```text
♻️ Lifecycle
│
├── 🔄 Transition
│
└── 🗑️ Expiration
```

### 🔄 Transition

Moves an object to another storage class.

### 🗑️ Expiration

Deletes objects automatically after a specified period.

### ♻️ Lifecycle Flow

```text
📦 Object Uploaded
        │
        ▼
      ⏳ Time
        │
        ▼
🔄 Transition
        │
        ▼
💾 Cheaper Storage Class
        │
        ▼
      ⏳ More Time
        │
        ▼
🗑️ Expiration
```

### Example

```text
📦 Object Uploaded
       ↓
    ⏳ 30 Days
       ↓
💾 Move to Standard-IA
       ↓
    ⏳ 90 Days
       ↓
🧊 Move to Glacier
       ↓
   ⏳ 365 Days
       ↓
🗑️ Delete
```

### Lifecycle Can Be Used To

- 💰 Move objects to cheaper storage classes
- 🗑️ Delete old objects
- 💵 Manage storage costs
- 🧊 Automatically archive data

### 🧠 Simple Meaning

> **Lifecycle = Automatically manage object storage over time**

---

# 12. 🔄 S3 Replication

**S3 Replication** automatically copies objects from one S3 bucket to another S3 bucket.

### 🔄 Replication Architecture

```text
🪣 Source Bucket
       │
       │ 🔄 Replication Rule
       ▼
🪣 Destination Bucket
```

### 🎯 Useful For

- 🌍 Keeping data closer to users
- 💾 Backup
- 🛡️ Disaster recovery
- 🔁 Data redundancy
- 📋 Compliance

## 🔄 Types of S3 Replication

```text
🔄 S3 Replication
│
├── 🏠 SRR
│   └── Same-Region Replication
│
└── 🌍 CRR
    └── Cross-Region Replication
```

## 12.1 🏠 SRR — Same-Region Replication

> **SRR = Same-Region Replication**

Objects are replicated/copied between S3 buckets in the **same AWS Region**.

```text
🇮🇳 Mumbai Region
│
├── 🪣 Source Bucket
│        │
│        │ 🔄 SRR
│        ▼
└── 🪣 Destination Bucket
```

### Use Cases

- 💾 Backup
- 🔬 Separating production and test data

### 🧠 Remember

> **SRR = Same Region**

---

## 12.2 🌍 CRR — Cross-Region Replication

> **CRR = Cross-Region Replication**

Copies objects from a bucket in one AWS Region to another AWS Region.

```text
🇮🇳 Mumbai Region
      │
      ▼
🪣 Source S3 Bucket
      │
      │ 🔄 CRR
      ▼
🇸🇬 Singapore Region
      │
      ▼
🪣 Destination S3 Bucket
```

### Use Cases

- 🛡️ Disaster recovery
- 🌍 Reduce latency for users in another Region

### 🧠 Remember

> **CRR = Different Regions**

---

## 🔧 Replication Rules

A Replication Rule defines:

- 📦 Which objects should be replicated
- 📍 Where they should be replicated
- 🪣 What destination bucket should be used

Replication can be applied to:

- 📦 All objects
- 📁 Specific objects using prefixes
- 🏷️ Objects with specific tags

---

## 🕒 Versioning Requirement

S3 Versioning must be enabled on **both the source and destination buckets** for S3 live replication.

```text
🪣 Source Bucket
Versioning → ✅ ON
       ↓
🔄 Replication
       ↓
🪣 Destination Bucket
Versioning → ✅ ON
```

---

## 📦 Existing Objects vs New Objects

By default, S3 live replication is designed for **new and updated objects** after replication is configured.

For objects that already exist, you can use **S3 Batch Replication**.

```text
🆕 New Objects
     ↓
🔄 Live Replication

📦 Existing Objects
     ↓
⚙️ Batch Replication
```

---

## ⚖️ CRR vs SRR

| 🌍 CRR | 🏠 SRR |
|---|---|
| Cross-Region Replication | Same-Region Replication |
| Different AWS Regions | Same AWS Region |
| 🛡️ Disaster recovery | 💾 Backup / data processing |
| Example: Mumbai → Singapore | Example: Mumbai → Mumbai |

---

# 13. 🚀 S3 Transfer Acceleration

**S3 Transfer Acceleration** helps speed up uploads and downloads to S3 by using AWS edge locations.

### 🚀 Transfer Flow

```text
👤 User
   │
   ▼
📍 Nearest AWS Edge Location
   │
   ▼
🌐 AWS Network
   │
   ▼
🪣 S3 Bucket
```

It is useful when users are geographically far from the S3 bucket's Region.

### 🧠 Simple Meaning

> **Transfer Acceleration = Faster long-distance S3 transfers**

---

# 14. 🧩 Multipart Upload

**Multipart Upload** allows a large object to be uploaded in multiple parts.

### 🧩 Multipart Upload Flow

```text
📦 Large File
     │
     ▼
┌────────┬────────┬────────┬────────┐
│ Part 1 │ Part 2 │ Part 3 │ Part 4 │
└────────┴────────┴────────┴────────┘
     │
     ▼
☁️ S3
     │
     ▼
📦 Complete Object
```

### ⭐ Benefits

- ⚡ Faster uploads
- 🔀 Upload parts in parallel
- 🔁 Retry only failed parts
- 📦 Useful for large files

### 🧠 Simple Meaning

> **Multipart Upload = Upload large file in smaller parts**

---

# 📌🧠 S3 Quick Revision

```text
☁️ S3
│
├── 🧱 Basics
│   ├── 🪣 Bucket
│   ├── 📦 Object
│   └── 🔑 Object Key
│
├── 💾 Storage
│   └── Storage Classes
│       ├── 🟢 Standard
│       ├── 🧠 Intelligent-Tiering
│       ├── 🟡 Standard-IA
│       ├── 🟠 One Zone-IA
│       └── 🧊 Glacier
│
├── 🔐 Security
│   ├── 📜 IAM Policy
│   ├── 🪣 Bucket Policy
│   ├── 📋 ACL
│   └── 🚫 Block Public Access
│
├── 🔒 Encryption
│   ├── 🔑 SSE-S3
│   ├── 🔐 SSE-KMS
│   └── 🗝️ SSE-C
│
├── 🛠️ Management
│   ├── 🔄 Versioning
│   └── ♻️ Lifecycle
│
├── 🔄 Replication
│   ├── 🏠 SRR
│   └── 🌍 CRR
│
└── 🚀 Performance
    ├── ⚡ Transfer Acceleration
    └── 🧩 Multipart Upload
```

---

# 🧠⚡ S3 One-Line Memory

| Concept | Easy Memory |
|---|---|
| ☁️ **S3** | Object Storage |
| 🪣 **Bucket** | Container for Objects |
| 📦 **Object** | File stored in S3 |
| 🔑 **Object Key** | Object Name / Identifier |
| 💾 **Storage Class** | Storage based on access needs |
| 🔄 **Versioning** | Keeps previous object versions |
| 📜 **IAM Policy** | Identity permissions |
| 🪣 **Bucket Policy** | Bucket resource permissions |
| 📋 **ACL** | Older access control |
| 🚫 **Block Public Access** | Helps prevent public access |
| 🔒 **Encryption** | Protects stored data |
| 🌐 **Static Website** | Hosts static website files |
| ♻️ **Lifecycle** | Automatically manages objects over time |
| 🔄 **Replication** | Copies objects to another bucket |
| 🚀 *
Traditionally:

Buy Storage Server
```text
       ↓
```

Install Storage
```text
       ↓
```

Manage Hardware
```text
       ↓
```

Store Files

With S3:

AWS
```text
 ↓
```

Create S3 Bucket
```text
 ↓
```

Upload Objects
```text
 ↓
```

Store Data

**Main Reasons**


- No need to manage physical storage hardware
- Highly scalable storage
- Store large amounts of data
- High durability
- Access data from anywhere
- Different storage classes for different needs
- Backup and disaster recovery
- Static website hosting


## 3. What Does S3 Provide?


S3 provides:

- Buckets
- Objects
- Object keys
- Storage classes
- Versioning
- Lifecycle rules
- Encryption
- Access control
- Replication
- Event notifications
- Static website hosting


## 4. S3 Basic Concepts


### 1) S3 Bucket


A Bucket is a container used to store objects in S3.

bucket is like a folder/container in the cloud.

S3
```text
 ↓
```

Bucket
```text
 ↓
```

Objects

**Example:**


my-website-bucket
```text
│
├── index.html
├── style.css
├── logo.png
└── images/
    ├── image1.jpg
    └── image2.jpg
```


**Simple Meaning**


Bucket = Container for S3 objects

**Important**


Before uploading an object to S3, we normally create a bucket.


### 2) S3 Object


An Object is the actual data stored inside an S3 bucket.

Every file stored in S3 is called an Object.

**Examples:**


photo.jpg
video.mp4
resume.pdf
index.html
backup.zip

An object consists mainly of:

Object
```text
│
├── Data
├── Key
└── Metadata
```


**Example:**


Bucket
```text
   ↓
```

Object
```text
   ↓
```

resume.pdf

**Simple Meaning**


Object = File stored in S3


### 3) Object Key


Object Key is the name of the Object.

It used to identify an object inside S3 bucket.

**Example:**


Bucket
```text
│
├── index.html
├── images/logo.png
└── documents/resume.pdf
```


**Important**


S3 does not have traditional folders like a normal file system.

What looks like a folder is actually part of the object key.

**Example:**


images/logo.png

images/     → Prefix
logo.png    → Object name


## 5. S3 Storage Classes


Different data has different access requirements.

For example:

- Some data is accessed frequently.
- Some data is rarely accessed.
- Some data is only kept for backup/archive.

S3 provides different Storage Classes.

S3 Storage Classes
```text
│
├── S3 Standard
├── S3 Intelligent-Tiering
├── S3 Standard-IA
├── S3 One Zone-IA
├── S3 Glacier Instant Retrieval
├── S3 Glacier Flexible Retrieval
└── S3 Glacier Deep Archive
```



### 1) S3 Standard


Used for data that is accessed frequently.

**Examples:**


- Websites
- Applications
- Frequently accessed files

Standard = Frequently accessed data


### 2) S3 Intelligent-Tiering


Used when the access pattern is unknown or changes over time.

AWS automatically moves objects between access tiers based on how often they are accessed.

Changing access pattern
```text
        ↓
```

Intelligent-Tiering
```text
        ↓
```

AWS automatically changes the tier
```text
        ↓
```

Helps reduce storage cost

Intelligent-Tiering = Changing or unknown access


### 3) S3 Standard-IA


IA = Infrequent Access

Used for data that is accessed less frequently but needs quick access when required.

**Examples:**


Old reports
Backups
Important files that are rarely accessed

Standard-IA = Infrequent access + Quick retrieval


### 4) S3 One Zone-IA


Used for infrequently accessed data in sigle Availability Zones.

**Examples:**


Re-creatable backups
Old data
Secondary copies of data
Temporary data that is rarely accessed

One Zone-IA = Infrequent access + Quick retrieval + Stored in one Availability Zone


### 5) S3 Glacier Instant Retrieval


Used for archive data that still needs fast retrieval when required.

**Examples:**


Medical records
Old documents
Long-term archives
Historical data

Glacier Instant Retrieval = Rarely accessed + Instant retrieval


### 6) S3 Glacier Flexible Retrieval


Used for archive data where retrieval can take more time.

**Examples:**


Old backups
Archived files
Long-term data
Disaster recovery data

Glacier Flexible Retrieval = Rarely accessed + Retrieval in minutes to hours


### 7) S3 Glacier Deep Archive


Used for data that is very rarely accessed and needs to be stored for a long time at very low cost.

**Examples:**


- Long-term backups
- Old archives
- Historical records

Glacier Deep Archive = Very rarely accessed + Lowest storage cost + Long retrieval time


**Easy Memory**


Frequently used
```text
      ↓
```

S3 Standard

Unknown/changing access
```text
      ↓
```

Intelligent-Tiering

Infrequent access
```text
      ↓
```

Standard-IA / One Zone-IA

Archive
```text
      ↓
```

Glacier


## 6. Versioning


S3 Versioning is a feature that keeps multiple versions of an object.

It helps to protect data from accidental deletion or overwriting.

It is used to:

- Recover accidentally deleted objects
- Recover previous versions
- Protect against accidental overwrites
- Maintain multiple versions of data

**Example:**


File
```text
 │
 ├── Version 1
 ├── Version 2
 └── Version 3
```


Suppose:

website.zip

is uploaded.

Later you upload another website.zip.

With versioning enabled:

website.zip
```text
   │
   ├── Version 1
   └── Version 2
```




**Simple Meaning**


Versioning = Keep previous versions of objects


## 7. S3 Permissions and Security


S3 security controls who can access which bucket or object and what they can do.

Common security mechanisms include:

S3 Security
```text
│
├── IAM Policy
├── Bucket Policy
├── ACLs
└── Block Public Access
```


### 1) IAM Policy


IAM Policy is a policy that gives permissions to an IAM User, Group, or Role to access S3.

Effect: Says Allow or Deny.
Action: Says what you can do.
Resource: Says where you can do it (bucket or object).

Example IAM Policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
```

]
}

**Example:**


IAM User/Role
```text
      ↓
```

IAM Policy
```text
      ↓
```

S3 Permissions
```text
      ↓
```

Read / Write / Delete

Example permissions:

s3:GetObject
s3:PutObject
s3:DeleteObject

### 2) Bucket Policy


A bucket policy is a resource-based policy attached directly to S3 bucket.

It controls who can access the S3 bucket and what actions they can perform.

Bucket policies are written in JSON format.

Example Bucket Policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:user/John"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
```

]
}

**Example:**


Bucket
```text
  ↓
```

Bucket Policy
```text
  ↓
```

Who can access?
What actions are allowed?
Which resources?

Bucket policies are commonly used for:

Control access to a specific S3 bucket.
Give S3 access to specific AWS users or services.
Allows users from another AWS account to access the bucket.
Controls who can access objects in the bucket.
Controls who can access objects in the bucket.

IAM Policy vs Bucket Policy:-

IAM Policy

Attached to:

User
Role
Group

Bucket Policy

Attached to:

S3 Bucket

Simple difference:

IAM policy controls what an identity can do.

Bucket policy controls access to an S3 resource.

### 3) ACLs


ACL = Access Control List.

S3 ACL is used to control access to S3 buckets and objects.

It controls who can access the S3 bucket and what they can do.

ACL is an older access control mechanism in S3.

They can control access to:

Buckets
Objects

For most modern S3 use cases, IAM policies and bucket policies are preferred.

### 4) Block Public Access


Block Public Access is used to Prevent public access to S3 buckets and objects.

It Helps protect data from accidental public exposure.

For private data: Keep Block Public Access enabled, unless there is a specific requirement to make data public.

Block Public Access
```text
        ↓
```

Helps prevent public access
```text
        ↓
```

Protects data from accidental exposure


## 8. Encryption


S3 supports encryption to protect data.

Data
```text
 ↓
```

Encryption
```text
 ↓
```

S3

**Main server-side encryption options include:**


S3 Encryption
```text
│
├── SSE-S3
├── SSE-KMS
└── SSE-C
```


SSE = Server-Side Encryption

### 1) SSE-S3


AWS manages the encryption keys.
S3 automatically encrypts objects when stored.
Simple option for most use cases.

You
```text
 ↓
```

Upload File
```text
 ↓
```

S3
```text
 ↓
```

AWS encrypts the file

**Remember:**

SSE-S3 → S3 manages encryption keys

### 2) SSE-KMS


Encryption uses AWS KMS keys.
Gives us more control over encryption keys.

S3
```text
 ↓
```

AWS KMS
```text
 ↓
```

Encryption Key

Useful when we need more control over encryption keys and auditing.

**Remember:**

SSE-KMS → KMS manages the encryption key

### 3) SSE-C


SSE-C = Server-Side Encryption with Customer-Provided Keys

We provide the encryption key.
S3 performs the encryption/decryption.
We are responsible for managing the key.

Customer
```text
   ↓
```

Encryption Key
```text
   ↓
```

S3

**Remember:**

SSE-C → Customer provides the key


## 9. S3 Security vs Encryption


| Security                      | Encryption                                      |
| ----------------------------- | ----------------------------------------------- |
| Controls access               | Protects data                                   |
| IAM Policy                    | SSE-S3                                          |
| Bucket Policy                 | SSE-KMS                                         |
| ACL                           | DSSE-KMS                                        |
| Block Public Access           | SSE-C                                           |
| Answers **"Who can access?"** | Answers **"Can someone read the stored data?"** |



## 10. S3 Static Website Hosting


S3 can host static websites.

Static website means the website mainly contains:

HTML
CSS
JavaScript
Images

These files can be uploaded to an S3 bucket and served as a website.

**Static Website Examples:**


Portfolio
Company landing page
Documentation
Product landing page
Simple business website

AWS
```text
               │
               ▼
        ┌──────────────┐
        │ S3 Bucket    │
        │              │
        │ index.html   │
        │ style.css    │
        │ script.js    │
        │ images/      │
        └──────────────┘
               │
               ▼
            Website
```


We need to Enable Static Website Hosting.

After enabling website hosting, S3 provides a website endpoint.

We can use this endpoint to access the website.


## 11. S3 Lifecycle Management


S3 Lifecycle Management is used to automatically move or delete objects based on rules.

Instead of manually managing old files, S3 does it automatically.

**Lifecycle Rule:**

A Lifecycle Rule tells S3 what to do with objects when certain conditions are met.

**Two Main Lifecycle Actions:**


Lifecycle
```text
│
├── Transition
│
└── Expiration
```


Transition:

Moves an object to another storage class.

Expiration

Deletes objects automatically after a specified period.

**Example:**


Object uploaded
```text
       ↓
```

30 days
```text
       ↓
```

Move to Standard-IA
```text
       ↓
```

90 days
```text
       ↓
```

Move to Glacier
```text
       ↓
```

365 days
```text
       ↓
```

Delete

Lifecycle can be used to:

- Move objects to cheaper storage classes
- Delete old objects
- Manage storage costs
- Automatically archive data

**Simple Meaning**


Lifecycle = Automatically manage object storage over time


## 12. S3 Replication


Replication automatically copies objects from one S3 bucket to another S3 bucket.

Source Bucket
```text
      ↓
```

Replication
```text
      ↓
```

Destination Bucket

Replication is useful for:

Keeping data closer to users
Backup
Disaster recovery
Data redundancy
Compliance

**Types of S3 Replication**


S3 Replication
```text
│
├── SRR
│   └── Same-Region Replication
│
└── CRR
    └── Cross-Region Replication
```


### 1) Same-Region Replication (SRR)


SRR = Same-Region Replication

Objects are replicate/copy between S3 buckets in the same AWS Region.

Mumbai Region
```text
│
├── Source Bucket
│        │
│        │ SRR
│        ▼
└── Destination Bucket
```


Use Cases:
Backup
Separating production and test data

**Remember:**

SRR = Same Region

### 2) Cross-Region Replication (CRR)


CRR = Cross-Region Replication

Copies objects from a bucket in one AWS Region to another AWS Region.

Mumbai Region
```text
     │
     ▼
```

Source S3 Bucket
```text
     │
     │ CRR
     ▼
```

Singapore Region
```text
     │
     ▼
```

Destination S3 Bucket

Use Cases:
Disaster recovery
Reduce latency for users in another Region

**Remember:**

CRR = Different Regions

**S3 Replication Works:**

**Example:**


User
```text
 ↓
```

Upload file
```text
 ↓
```

Source Bucket
```text
 ↓
```

Replication Rule
```text
 ↓
```

Destination Bucket

If User upload:
photo.jpg = to the source bucket

S3 can automatically replicate it to the destination bucket.

**Replication Rules:**


A Replication Rule defines:

Which objects should be replicated
Where they should be replicated
What destination bucket should be used

You can apply replication to:

All objects
Specific objects using prefixes
Objects with specific tags

**Versioning Requirement:**


S3 Versioning must be enabled on both the source and destination buckets for S3 live replication.

Source Bucket
Versioning → ON
```text
       ↓
```

Replication
```text
       ↓
```

Destination Bucket
Versioning → ON

**Does Replication Copy Existing Objects?:**


By default, S3 live replication is designed for new and updated objects after replication is configured.

For objects that already exist, you can use S3 Batch Replication.

**Remember:**


New objects → Live replication
Existing objects → Batch Replication

CRR vs SRR:

| CRR                         | SRR                      |
| --------------------------- | ------------------------ |
| Cross-Region Replication    | Same-Region Replication  |
| Different AWS Regions       | Same AWS Region          |
| Disaster recovery           | Backup/data processing   |
| Example: Mumbai → Singapore | Example: Mumbai → Mumbai |



## 13. S3 Transfer Acceleration


S3 Transfer Acceleration helps speed up uploads and downloads to S3 by using AWS edge locations.

User
```text
 ↓
```

Nearest AWS Edge Location
```text
 ↓
```

AWS Network
```text
 ↓
```

S3 Bucket

Useful when users are geographically far from the S3 bucket's Region.

**Simple Meaning**


Transfer Acceleration = Faster long-distance S3 transfers


## 14. Multipart Upload


Multipart Upload allows a large object to be uploaded in multiple parts.

Large File
```text
    ↓
┌──────┬──────┬──────┬──────┐
│Part 1│Part 2│Part 3│Part 4│
└──────┴──────┴──────┴──────┘
    ↓
   S3
    ↓
```

Complete Object

**Benefits:**


- Faster uploads
- Upload parts in parallel
- Retry only failed parts
- Useful for large files

**Simple Meaning**


Multipart Upload = Upload large file in smaller parts

---

## 🧠 Quick Revision

- **S3 = Object Storage in AWS**
- **Bucket = Container for S3 objects**
- **Object = File stored in S3**
- **Object Key = Name/identifier of an object**
- **Versioning = Keep previous versions of objects**
- **Lifecycle = Automatically manage object storage over time**
- **SRR = Same Region | CRR = Different Regions**
- **Transfer Acceleration = Faster long-distance S3 transfers**
- **Multipart Upload = Upload large file in smaller parts**

>
