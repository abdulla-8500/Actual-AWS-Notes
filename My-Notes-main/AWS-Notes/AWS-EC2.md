# 🚀 EC2 IN AWS

<p align="center">

**Amazon Elastic Compute Cloud**

<img src="https://img.shields.io/badge/AWS-EC2-orange?style=for-the-badge&logo=amazon-aws" />
<img src="https://img.shields.io/badge/Cloud-Computing-blue?style=for-the-badge" />
<img src="https://img.shields.io/badge/DevOps-Learning-success?style=for-the-badge" />

</p>

---

# 📚 Table of Contents

1. [What is EC2?](#1-what-is-ec2)
2. [Why Do We Use EC2?](#2-why-do-we-use-ec2)
3. [What Does EC2 Provide?](#3-what-does-ec2-provide)
4. [EC2 Instance](#4-ec2-instance)
5. [AMI](#5-ami)
6. [Instance Type](#6-instance-type)
7. [Launch Template](#7-launch-template)
8. [Key Pair](#8-key-pair)
9. [Security Group](#9-security-group)
10. [EBS](#10-ebs)
11. [Elastic IP](#11-elastic-ip)
12. [Load Balancer](#12-load-balancer)
13. [Target Group](#13-target-group)
14. [Auto Scaling Group](#14-auto-scaling-group-asg)
15. [Placement Groups](#15-placement-groups)
16. [EC2 Pricing Models](#16-ec2-pricing-models)

---

# 1. What is EC2?

**EC2 = Elastic Compute Cloud**

Amazon EC2 is an AWS service that provides **resizable virtual servers in the cloud**.

EC2 allows us to **launch, manage and scale servers on AWS**.

These virtual servers are called **EC2 Instances**.

We can use these **EC2 Instances** to:

* 🌐 Host websites
* ⚙️ Run applications
* 🗄️ Run databases
* 📦 Install software
* 🐳 Run Docker
* 🔧 Run Jenkins

### ⚙️ It Provides

- 💻 Different Instance Types
- 🧠 CPU and Memory Resources
- 💾 Storage Options
- 🌐 Networking Resources

We can select these resources according to our needs.

</br>
<p align="center">

![Amazon S3](https://github.com/samir-shaikh7/My-Notes/blob/main/AWS-Notes/Images/EC2-def.png?raw=true)

</p>

## 🧠 Easy Memory

```text
EC2 = Virtual Server in AWS
```

---

# 2. Why Do We Use EC2?

If a company wants to run an application, it needs **computing resources**.

## 🏢 Traditionally

```text
Buy Physical Server
       ↓
Install OS
       ↓
Configure Hardware
       ↓
Deploy Application
```

## ☁️ With AWS EC2

```text
AWS
 ↓
Create EC2 Instance
 ↓
Select OS
 ↓
Configure Resources
 ↓
Deploy Application
```

## ⭐ Main Reasons

* No need to buy physical servers
* Quickly create servers
* Choose different CPU and memory configurations
* Scale infrastructure when required
* Pay for the resources used according to the pricing model

---

# 3. What Does EC2 Provide?

EC2 provides:

* 🖥️ Virtual servers (instances)
* ⚙️ Different instance types
* 💿 Operating system choices through AMIs
* 🧠 CPU and memory resources
* 💾 Storage options
* 🌐 Networking
* 🛡️ Security Groups
* 🔑 Key pairs
* 📍 Elastic IP options
* 📈 Auto Scaling integration
* 📊 Monitoring through CloudWatch

---

# 4. EC2 Instance

An **EC2 Instance** is a **virtual server running in AWS, created from an AMI**.

It provides compute resources such as:

* CPU
* RAM
* Storage
* Networking

## 🎯 Simple Definition

> **EC2 Instance = A Virtual Server in the AWS Cloud**

It is used to:

* Host websites
* Run applications

## 🖥️ EC2 Instance Structure

```text
EC2 Instance
├── CPU
├── Memory
├── Operating System
├── Storage
└── Network
```

We can connect to the instance and install software just like on a physical server.

---

# 5. AMI

**AMI = Amazon Machine Image**

An **AMI** is a **pre-configured template** that contains everything required to create an EC2 Instance.

## 📦 It Contains

* Operating System
* Installed Software
* Settings and Configurations

## 🎯 It Is Used To

* Launch new EC2 Instance quickly
* Backup a configured server

### ⚠️ Important

> **Without AMI, we cannot launch an EC2 Instance.**

## 🗂️ Types of AMIs

### 1️⃣ AWS-Provided AMIs

Created and maintained by AWS.

**Examples:**

* Amazon Linux
* Ubuntu
* Windows Server

### 2️⃣ AWS Marketplace AMI

Created by third-party vendors.

**Examples:**

* Jenkins Server
* MongoDB
* WordPress
* Red Hat Enterprise Linux

Some are free, while others require payment.

### 3️⃣ Custom AMI

Created by User.

**Example:**

```text
Ubuntu
   ↓
Nginx installed
   ↓
Java installed
   ↓
Our application deployed
   ↓
Save this setup as an AMI
```

We save this setup as an AMI and reuse it whenever needed.

## 🚀 Example

```text
AMI
 ↓
Launch
 ↓
EC2 Instance
```

## 🧠 Simple Meaning

> **AMI = Template for an EC2 server**

---

# 6. Instance Type

**Instance Type** is used to give the **Compute Power/Resources** to an EC2 Instance, such as:

* CPU
* RAM
* Network performance

It helps us choose the right amount of power for our workload.

## Instance Type Defines

* CPU
* Memory
* Network performance
* Other hardware capabilities

## 💻 Examples

```text
t3.micro
m5.large
```

---

## 🏷️ Instance Families

Different instance families are designed for different workloads.

### 1️⃣ General Purpose (T, M)

Used for:

* Websites
* Small/medium applications
* General-purpose servers

**Examples:**

```text
t3
t4g
m7i
```

### 🧠 Remember

> **General Purpose = Balanced CPU + RAM**

---

### 2️⃣ Compute Optimized (C)

It is best for:

* Gaming
* High-performance web servers

**Examples:**

```text
c5.large
c7i
```

### 🧠 Remember

> **Compute Optimized = More CPU Power**

---

### 3️⃣ Memory Optimized (R, X)

Used when applications require **large amounts of RAM**.

Best for:

* Large databases
* MySQL
* Data processing

**Examples:**

```text
r5.large
r5i.large
```

### 🧠 Remember

> **Memory Optimized = More RAM**

---

### 4️⃣ Storage Optimized (I, D)

Used for applications requiring:

* High storage performance
* Large local storage

Best for:

* Big Data
* Data Warehouses

**Examples:**

```text
i3.large
d2.large
```

### 🧠 Remember

> **Storage Optimized = High storage performance/capacity**

---

### 5️⃣ Accelerated Computing (P, G)

Best for:

* AI
* Machine Learning
* Deep Learning
* Graphics
* Video Rendering

### 🧠 Remember

> **Storage Optimized = High storage performance/capacity**

---

# 7. Launch Template

A **Launch Template** is a saved **Blueprint** that contains all the configurations required to launch an EC2 Instance.

Instead of entering the same EC2 setting every time, we can create a **Launch Template** and reuse it.

Launch Templates are commonly used with **EC2 Auto Scaling Groups**.

A Launch Template is a **Reusable Template** that contains EC2 Launch Settings such as:

* AMI
* Instance Type
* Key Pair
* Security Group
* Storage
* User Data

---

# 8. Key Pair

A **Key Pair** is used to securely connect to EC2 Instances.

It allows secure login without using a password.

A Key Pair is a combination of:

* Public Key
* Private Key

### 🔐 How It Works

```text
Public Key
    ↓
Stored by AWS on EC2 Instance

Private Key
    ↓
Downloaded and kept securely by User
```

### 🧠 Easy Memory

```text
Public Key  = Lock
Private Key = Key of that Lock
```

For Linux EC2 Instances, SSH commonly uses a private key.

### Example

```text
Private Key
     ↓
    SSH
     ↓
Linux EC2
```

### ⚠️ Important

> The private key should be protected and should not be shared publicly.

---

# 9. Security Group

A **Security Group** is a virtual firewall that controls **inbound and outbound network traffic** for an EC2 Instance.

## Security Group Provides Two Types of Rules

### 1️⃣ Inbound Rules

Inbound Rules control **incoming traffic**.

### 2️⃣ Outbound Rules

Outbound Rules control **outgoing traffic**.

Security Groups use rules based on:

* Protocols
* Ports
* Source/Destination

## 🔄 Security Groups Are Stateful

Security Groups are **stateful**.

This means if an **Inbound Request** is allowed, the response is automatically allowed.

We don't need to create a separate outbound rule for the response.

### Example

```text
Internet
   ↓
Security Group
   ↓
EC2
```

## 🔐 Example Inbound Rules

| Protocol   | Port | Purpose                    |
| ---------- | ---: | -------------------------- |
| SSH        |   22 | Linux administration       |
| HTTP       |   80 | Web traffic                |
| HTTPS      |  443 | Secure web traffic         |
| Custom TCP | 8080 | Application such as Tomcat |

### ⚠️ Important

> Do not open unnecessary ports to the entire internet.

For example, SSH port **22** should generally be restricted to trusted source IPs or managed through safer access methods where possible.

---

# 10. EBS

**EBS = Elastic Block Storage**

EBS is a **block-level storage service provided by AWS for EC2 Instances**.

EBS is like a **hard disk** that we attach to an EC2 Instance to store data, such as:

* Operating system
* Applications
* Files

It provides **persistent storage** for EC2 Instances, which means it can remain available even when an EC2 Instance is stopped.

### Example

```text
EC2
 ↓
EBS Volume
 ↓
Data
```

## EBS Can Be Used For

* Operating system 
* Application data
* Database storage
* Persistent files

### 🧠 Simple Meaning

> **EBS = Persistent disk storage for EC2**

---

## 10.1 EBS Volume

An **EBS Volume** is like a **Hard Disk/SSD for EC2 Instance**.

```text
EC2 is a Computer
        +
EBS Volume is the Hard Disk of that Computer
```

---

## 10.2 EBS Volume Types

EBS Volumes are mainly divided into **2 categories: SSD and HDD**.

```text
EBS Volume Types
│
├── SSD
│   ├── gp3
│   ├── gp2
│   ├── io2
│   └── io1
│
└── HDD
    ├── st1
    └── sc1
```

### 1️⃣ gp3 — General Purpose SSD

gp3 is an SSD volume used for most general workloads.

**Used for:**

* Web servers
* Application servers
* General applications

---

### 2️⃣ gp2 — General Purpose SSD

gp2 is an older-generation SSD volume.

* Good for general workloads
* Performance depends partly on volume size
* gp3 is generally preferred for new workloads

---

### 3️⃣ io2 — Provisioned IOPS SSD

io2 is an SSD volume for applications that need **high and consistent I/O performance**.

**Used for:**

* Databases
* I/O-intensive applications
* Critical applications

---

### 4️⃣ io1 — Provisioned IOPS SSD

io1 is an older SSD volume designed for applications that need provisioned IOPS.

**Used for:**

* High-performance databases
* I/O-intensive applications

---

### 5️⃣ st1 — Throughput Optimized HDD

st1 is an HDD volume designed for **high-throughput workloads**.

It is better for large amounts of data processed sequentially.

**Used for:**

* Big Data
* Data warehouses
* Log processing
* Large sequential workloads

---

### 6️⃣ sc1 — Cold HDD

sc1 is a low-cost HDD volume for data that is accessed less frequently.

**Used for:**

* Large datasets that are rarely accessed
* Archives
* Infrequently accessed data

---

## 10.3 EBS Volume Roles

### 1️⃣ Root Volume

Root Volume contains the **Operating System** of the EC2 Instance.

### 2️⃣ Additional Volume

We can attach extra volumes to our EC2 Instance for **extra storage**.

### Example

```text
EC2
│
├── Root Volume
│    └── OS
│
├── Additional Volume 1
│    └── Application Data
│
└── Additional Volume 2
     └── Database / Logs / Files
```

---

## 10.4 EBS Snapshot

An **EBS Snapshot** is a **backup/copy of an EBS Volume**.

It can be used to:

* Restore data
* Create a new EBS Volume

### Used For

* Backup EBS data
* Recover data if something goes wrong
* Create a new EBS Volume from a snapshot
* Keep a copy of your data for future use

### 🧠 Simple Meaning

> **EBS Snapshot = Backup of an EBS Volume**

---

# 11. Elastic IP

An **Elastic IP Address** is a **static public IPv4 address** that can be associated with AWS resources such as an EC2 Instance.

A normal public IPv4 address may change when an instance is stopped and started, depending on how it is configured.

Elastic IP is useful when a **stable public IPv4 address** is required.

### 🧠 Simple Meaning

> **Elastic IP = Static Public IPv4 Address**

---

# 12. Load Balancer

A **Load Balancer** is an AWS service that automatically distributes incoming traffic across multiple EC2 Instances and IP addresses.

## ⭐ Load Balancer Improves

* Availability
* Scalability
* Fault Tolerance
* Traffic Distribution

A Load Balancer is like a **Traffic Controller**.

Instead of sending all users to one EC2 Instance, it distributes users to multiple EC2 Instances.

This prevents one server from becoming overloaded.

### Example

```text
Users
  ↓
Load Balancer
  ↓
 ┌──────┼──────┐
 ↓      ↓      ↓
EC2    EC2    EC2
```

This helps improve availability and distribute traffic.

### Used For

* Websites
* Web Applications
* High Traffic Applications

---

## 12.1 Types of Load Balancers

AWS has **4 main types** of Load Balancers.

### 1️⃣ Application Load Balancer (ALB)

Works at the **Application Layer (Layer 7)**.

Used for:

* HTTP
* HTTPS

Can send traffic based on:

* URL Path
* Host Name
* Other application-level rules

Commonly used for:

* Web Applications
* Websites

---

### 2️⃣ Network Load Balancer (NLB)

Works at the **Transport Layer (Layer 4)**.

Used for:

* TCP
* UDP
* TLS

Provides:

* Very high performance
* Low latency

Used when applications need fast network connections.

Can provide **static IP addresses**.

---

### 3️⃣ Gateway Load Balancer (GWLB)

Works mainly at **Layer 3**.

It is used for **network security**.

It works with:

* Firewall
* IDS
* IPS

Used to deploy and manage network security appliances.

Helps distribute traffic to devices such as:

* Firewalls
* Intrusion detection systems

---

### 4️⃣ Classic Load Balancer (CLB)

The **older generation** of AWS Load Balancer.

Supports basic:

* HTTP
* HTTPS
* TCP

AWS generally recommends using **ALB or NLB** for new applications.

---

## 📊 Load Balancer Comparison

| Load Balancer | Main Use                        |
| ------------- | ------------------------------- |
| **ALB**       | Web applications                |
| **NLB**       | Fast network traffic            |
| **GWLB**      | Firewalls & security appliances |
| **CLB**       | Older/basic applications        |

---

# 13. Target Group in EC2

A **Target Group** is a collection of EC2 Instances where a Load Balancer sends incoming user requests.

It also checks whether the servers are:

* ✅ Healthy
* ❌ Unhealthy

Target Group is used to run applications across multiple Availability Zones.

It supports **Blue-Green deployments**.

It improves application availability.

## 📊 Target Group Components

| Component         | Description                      |
| ----------------- | -------------------------------- |
| Target            | Resource receiving traffic       |
| Target Type       | Instance, IP, Lambda, etc.       |
| Protocol          | HTTP, HTTPS, TCP, etc.           |
| Port              | Port on which application runs   |
| Health Check      | Checks whether target is healthy |
| Health Check Path | Endpoint such as `/health`       |

### Example

```text
                 Users
                   ↓
             Application
             Load Balancer
                   ↓
              Target Group
           ┌────────┼────────┐
           ↓        ↓        ↓
        EC2-1     EC2-2     EC2-3
        Healthy   Healthy   Unhealthy
```

---

# 14. Auto Scaling Group (ASG) in EC2

**Auto Scaling** is an AWS service that automatically launches or terminates EC2 Instances based on:

* Defined policies
* Workload demand
* Health conditions

It helps our application:

* Handle more users
* Save cost when traffic is low
* Maintain availability

AWS automatically **increases or decreases EC2 Instances**.

Auto Scaling can automatically adjust the number of EC2 Instances according to defined conditions.

## 🧩 Main Components of ASG

### 1️⃣ Launch Template

A Launch Template contains the configuration that AWS uses to launch new EC2 Instances.

It can contain:

* AMI
* Instance Type
* Key Pair
* Security Group
* Storage
* Network Settings
* IAM Role
* User Data

---

### 2️⃣ Minimum Capacity

Minimum number of EC2 Instances that should run.

**Example:**

```text
Minimum Capacity = 2
```

ASG will try to keep at least **2 EC2 Instances** running.

---

### 3️⃣ Desired Capacity

Number of EC2 Instances we normally want to run.

**Example:**

```text
Desired Capacity = 3
```

ASG will normally try to keep **3 EC2 Instances** running.

If one instance becomes unhealthy, ASG can launch a replacement to return to 3.

---

### 4️⃣ Maximum Capacity

Maximum number of EC2 Instances that can run.

**Example:**

```text
Maximum Capacity = 5
```

ASG will not increase the number of instances above **5**, even when scaling is triggered.

---

## 📈 Scaling Policies

A **Scaling Policy** tells the Auto Scaling Group when to add or remove EC2 Instances.

### 1️⃣ Dynamic Scaling

Automatically increases or decreases instances based on metrics like CPU utilization.

**Example:**

```text
CPU > 70%
    ↓
Add 2 Instances

CPU < 30%
    ↓
Remove 1 Instance
```

---

### 2️⃣ Scheduled Scaling

Scale at a fixed time.

**Example:**

```text
Every Day

9 AM  → Launch 5 Instances
10 PM → Reduce to 2 Instances
```

---

### 3️⃣ Predictive Scaling

Predictive Scaling uses **past data** to predict future traffic and starts EC2 Instances before the traffic increases.

**Example:**

```text
Every day at 8:00 PM
        ↓
Shopping Website receives heavy traffic
        ↓
AWS learns this pattern
        ↓
Starts launching additional EC2 Instances
        ↓
Application is ready before 8:00 PM
```

### Another Example

```text
Low Traffic
    ↓
2 EC2 Instances

High Traffic
    ↓
5 EC2 Instances
```

This helps with:

* Availability
* Scalability
* Cost Management

### ASG Structure

```text
                 Auto Scaling Group
                        │
           ┌────────────┼────────────┐
           ▼            ▼            ▼
         EC2-1        EC2-2        EC2-3
```

---

# 15. Placement Groups in EC2

An **EC2 Placement Group** is an AWS feature that allows you to control the **physical placement of EC2 Instances within AWS infrastructure**.

A Placement Group is a way of telling AWS:

> **"How should I physically place my EC2 servers so that they communicate better or remain isolated from each other?"**

It helps optimize instances for specific requirements such as:

* Low Network Latency
* High Network Throughput
* High Availability

AWS provides **3 main types** of Placement Groups:

```text
Placement Groups
│
├── Cluster
├── Spread
└── Partition
```

---

## 15.1 Cluster Placement Group

Instances are placed **close together in the same Availability Zone**.

### 🎯 Main Purpose

* High Performance Computing
* Low Latency Communication

### Diagram

```text
             Availability Zone
        ┌─────────────────────────┐
        │                         │
        │   EC2-1  EC2-2  EC2-3   │
        │    ●──────●──────●      │
        │                         │
        │   EC2-4  EC2-5  EC2-6   │
        │    ●──────●──────●      │
        │                         │
        └─────────────────────────┘
```

### Use When

* Applications need very low latency
* Big Data processing
* Instances need high network throughput

### Example

We have **10 EC2 Instances** processing a large scientific calculation.

They continuously communicate with each other.

We want them to communicate as fast as possible.

```text
→ We Use Cluster Placement Group
```

---

## 15.2 Spread Placement Group

Each EC2 Instance is placed on **different physical hardware**.

### 🎯 Main Purpose

* High Availability
* Failure Isolation

### Example

```text
              Availability Zone
     ┌─────────────────────────────────┐
     │                                 │
     │  Hardware 1    Hardware 2       │
     │  ┌─────────┐   ┌─────────┐      │
     │  │  EC2-1  │   │  EC2-2  │      │
     │  └─────────┘   └─────────┘      │
     │                                 │
     │  Hardware 3    Hardware 4       │
     │  ┌─────────┐   ┌─────────┐      │
     │  │  EC2-3  │   │  EC2-4  │      │
     │  └─────────┘   └─────────┘      │
     │                                 │
     └─────────────────────────────────┘
```

### If Hardware 1 Fails

```text
EC2-1 → ✗
EC2-2 → ✓
EC2-3 → ✓
EC2-4 → ✓
```

Application can continue running.

### ⚠️ Important

> Spread Placement Group has a limit of **7 running instances per Availability Zone**.

### 🧠 Remember

> **Spread = Keep Instances Separate**

---

## 15.3 Partition Placement Group

Instances are divided into **different partitions**.

Each partition has its own hardware.

### 🎯 Main Purpose

* Large Distributed Applications
* Failure Isolation

### Example

```text
                 Availability Zone
┌─────────────────────────────────────────────────────┐
│                                                     │
│  Partition 1       Partition 2       Partition 3    │
│ ┌──────────────┐  ┌──────────────┐  ┌──────────────┐│
│ │  Hardware 1  │  │  Hardware 2  │  │  Hardware 3  ││
│ │              │  │              │  │              ││
│ │    EC2-1     │  │    EC2-3     │  │    EC2-5     ││
│ │    EC2-2     │  │    EC2-4     │  │    EC2-6     ││
│ └──────────────┘  └──────────────┘  └──────────────┘│
│                                                     │
└─────────────────────────────────────────────────────┘
```

If Hardware 1 fails:

> **Only Partition 1 is affected.**

Partition 2 and 3 can continue running.

### Use Partition Placement Group When

* We have many EC2 Instances
* We want to separate instances into groups
* We want hardware failure to affect only one partition

---

## 📊 Placement Groups — Quick Summary

```text
Cluster
→ Instances close together
→ Low latency + High throughput

Spread
→ Instances separated
→ High availability + Failure isolation

Partition
→ Instances divided into partitions
→ Large distributed applications + Failure isolation
```

---

# 16. EC2 Pricing Models

An **EC2 Pricing Model** means the different ways AWS charges you for using EC2 Instances.

## 💰 Main EC2 Pricing Models

```text
EC2 Pricing Models
│
├── 1. On-Demand Instances
├── 2. Reserved Instances
├── 3. Savings Plans
├── 4. Spot Instances
├── 5. Dedicated Hosts
└── 6. Dedicated Instances
```

---

## 16.1 On-Demand Instances

On-Demand means we pay for EC2 compute capacity as we use it, without making a long-term commitment.

### How It Works

```text
Launch EC2
    ↓
Use EC2
    ↓
Pay for Usage
    ↓
Stop / Terminate
    ↓
Stop Paying for Compute
```

### Example

Suppose:

```text
EC2 Price = $0.10/hour
You run it for = 10 hours

Cost = $1
```

### 🧠 Simple Meaning

> **On-Demand = Pay as You Use**

---

## 16.2 Reserved Instances (RI)

Reserved Instance (RI) is a pricing option in AWS where we commit to using an EC2 Instance for a long time, usually **1 year or 3 years**.

In return, AWS gives a **discount compared to On-Demand pricing**.

### How It Works

```text
Commit for 1 or 3 Years
          ↓
     Get a Discount
          ↓
Use EC2 at Lower Cost
```

### Example

```text
On-Demand
$100/month

Reserved Instance
$60/month
```

We save money because we agree to use the EC2 Instance for a longer period.

### Best For

Applications that run continuously for a long time, such as:

* Production Web Server
* Database Server
* Backend Server

### ⚠️ Important

> Reserved Instance does **NOT** mean you reserve a physical EC2 server.

It means you commit to using EC2 for a long time and get a discount.

---

## 16.3 Savings Plans

Savings Plans are a way to get a discount on AWS compute costs when you commit to using a certain amount of compute for **1 year or 3 years**.

Instead of committing to one specific EC2 Instance, you commit to a certain **amount of usage per hour**.

### How It Works

```text
Commit to $5/hour for 1 Year
             ↓
       Use AWS Compute
             ↓
         Get Discount
```

### Example

Suppose you commit to:

```text
$5/hour for 1 year
```

You can use eligible compute resources, and AWS gives you discounted prices for the usage covered by your commitment.

## Main Types

```text
Savings Plans
│
├── Compute Savings Plans
└── EC2 Instance Savings Plans
```

### I. Compute Savings Plans

More flexible.

Your commitment can be used for eligible compute services, such as:

* EC2
* Lambda
* Fargate

You have more freedom to change your compute resources.

### II. EC2 Instance Savings Plans

Less flexible, but usually gives a bigger discount.

It applies to a specific EC2 Instance family in a specific AWS Region.

You can still change the size of the instance within that family.

### Best For

Savings Plans are best for:

* Long-term workloads
* Production applications
* Applications with predictable compute usage

### ⚠️ Important

> Savings Plans do not reserve a physical EC2 server.

You make a long-term spending commitment and get a discount on eligible compute usage.

---

## 16.4 Spot Instances

Spot Instances allow you to use unused EC2 capacity from AWS at a **very low price**.

When AWS has extra EC2 capacity available, you can use it at a much cheaper price than On-Demand.

### How It Works

```text
AWS has unused EC2 capacity
          ↓
     Spot Instance
          ↓
      Very low price
```

### Example

Suppose an EC2 Instance costs:

```text
On-Demand → $100
Spot       → $30
```

The Spot price can be much lower than On-Demand.

The exact price can change depending on:

* Instance Type
* Region
* Available AWS Capacity

### ⚠️ Important

The main disadvantage of Spot Instances is that AWS can **stop or interrupt your instance** when AWS needs the capacity back.

So, you should use Spot Instances only for workloads that can handle interruptions.

### Interruption

```text
Spot Instance Running
        ↓
AWS Needs the Capacity
        ↓
Instance May Be Interrupted
```

### ✅ Best For

Spot Instances are good for workloads that can be stopped and started again, such as:

* Batch processing
* Big Data processing
* Data analysis
* CI/CD workloads
* Testing
* Stateless applications

### ❌ Not Ideal For

Spot Instances are not a good choice for workloads that cannot be interrupted, such as:

* Critical production servers
* Long-running databases
* Important applications that cannot tolerate downtime

### 🧠 Simple Way to Remember

> **Spot Instance = Very cheap EC2, but AWS can interrupt it.**

---

## 16.5 Dedicated Hosts

A **Dedicated Host** is a **complete physical server dedicated to your AWS account**.

This means the physical server is **not shared with other AWS customers**.

### How It Works

```text
AWS Physical Server
┌─────────────────────────────┐
│                             │
│       YOUR AWS ACCOUNT      │
│                             │
│    EC2   EC2   EC2   EC2    │
│                             │
└─────────────────────────────┘
```

All the EC2 Instances running on this host belong to your AWS account.

### Why Use Dedicated Hosts?

Dedicated Hosts are mainly used when you need:

* Dedicated physical hardware
* Compliance requirements
* Existing software licenses tied to a physical server
* More control and visibility over the physical host

### 💰 Cost

Dedicated Hosts are generally more expensive than normal EC2 Instances that use shared hardware.

### 🧠 Simple Way to Remember

> **Dedicated Host = A complete physical server dedicated to your AWS account.**

---

## 16.6 Dedicated Instances

Dedicated Instances are EC2 Instances that run on **physical hardware dedicated to your AWS account**.

This means your EC2 Instance's physical hardware is **not shared with other AWS customers**.

### How It Works

```text
Dedicated Instance
        ↓
Dedicated Hardware for Your Account
        ↓
AWS Manages the Physical Server
```

---

## 🔍 Dedicated Instance vs Dedicated Host

The main difference is **control**.

### Dedicated Instance

> You get dedicated hardware, but AWS manages the physical host. You don't get control or detailed visibility of that host.

### Dedicated Host

> You get a whole physical server and have more visibility and control over the host.

### 🧠 Simple Way to Remember

```text
Dedicated Instance
        ↓
Dedicated Hardware
        ↓
AWS Manages Physical Host


Dedicated Host
        ↓
Entire Physical Server
        ↓
More Visibility + Control
```

---

# 📌 EC2 Quick Revision

```text
EC2
│
├── Instance
│   ├── AMI
│   ├── Instance Type
│   ├── Key Pair
│   └── Security Group
│
├── Storage
│   └── EBS
│       ├── Root Volume
│       ├── Additional Volume
│       └── Snapshot
│
├── Networking
│   ├── Elastic IP
│   ├── Load Balancer
│   └── Target Group
│
├── Scaling
│   ├── Launch Template
│   └── Auto Scaling Group
│
├── Placement Groups
│   ├── Cluster
│   ├── Spread
│   └── Partition
│
└── Pricing Models
    ├── On-Demand
    ├── Reserved Instances
    ├── Savings Plans
    ├── Spot Instances
    ├── Dedicated Hosts
    └── Dedicated Instances
```

---

# 🧠 EC2 One-Line Memory

| Concept                | Easy Memory                     |
| ---------------------- | ------------------------------- |
| 🖥️ **EC2**            | Virtual Server                  |
| 📦 **AMI**             | Server Template                 |
| ⚙️ **Instance Type**   | Compute Power                   |
| 📋 **Launch Template** | Reusable Launch Configuration   |
| 🔑 **Key Pair**        | Secure Login                    |
| 🛡️ **Security Group** | Virtual Firewall                |
| 💾 **EBS**             | Persistent Disk                 |
| 📸 **Snapshot**        | EBS Backup                      |
| 📍 **Elastic IP**      | Static Public IPv4              |
| ⚖️ **Load Balancer**   | Distributes Traffic             |
| 🎯 **Target Group**    | Group of Targets                |
| 📈 **ASG**             | Automatically Adjusts Instances |
| 📌 **Placement Group** | Controls Physical Placement     |
| 💰 **Pricing Models**  | Different Ways to Pay           |

---

# 🎯 EC2 Learning Map

```text
                         ☁️ AWS EC2
                              │
       ┌──────────────────────┼──────────────────────┐
       │                      │                      │
       ▼                      ▼                      ▼
    COMPUTE                STORAGE               NETWORKING
       │                      │                      │
       │                      │                      ├── Security Group
       │                      ├── EBS                ├── Elastic IP
       │                      │   ├── Volume         ├── Load Balancer
       │                      │   └── Snapshot        └── Target Group
       │                      │
       └── Instance Type      │
                              │
                              ▼
                           LAUNCH
                              │
                              ├── AMI
                              ├── Key Pair
                              └── Launch Template
                              │
                              ▼
                           SCALING
                              │
                              └── Auto Scaling Group
                              │
                              ▼
                          PLACEMENT
                              │
                              ├── Cluster
                              ├── Spread
                              └── Partition
                              │
                              ▼
                           PRICING
                              │
                              ├── On-Demand
                              ├── Reserved Instances
                              ├── Savings Plans
                              ├── Spot
                              ├── Dedicated Host
                              └── Dedicated Instance
```

---

# ⭐ Final Memory

```text
EC2
 │
 ├── What is it?
 │      └── Virtual Server
 │
 ├── What creates it?
 │      └── AMI
 │
 ├── How powerful?
 │      └── Instance Type
 │
 ├── How to launch repeatedly?
 │      └── Launch Template
 │
 ├── How to connect?
 │      └── Key Pair
 │
 ├── How to secure?
 │      └── Security Group
 │
 ├── Where to store data?
 │      └── EBS
 │
 ├── How to distribute traffic?
 │      └── Load Balancer
 │
 ├── Which servers receive traffic?
 │      └── Target Group
 │
 ├── How to scale?
 │      └── Auto Scaling Group
 │
 ├── How to place instances?
 │      └── Placement Groups
 │
 └── How to pay?
        └── Pricing Models
```

---

<p align="center">

## ☁️ EC2 — The Core Compute Service of AWS

**Learn → Practice → Build → Deploy → Automate**

</p>
