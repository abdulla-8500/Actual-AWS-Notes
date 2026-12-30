# 🚀 VPC IN AWS

<p align="center">

**Amazon Virtual Private Cloud**

<img src="https://img.shields.io/badge/AWS-VPC-orange?style=for-the-badge&logo=amazon-aws" />
<img src="https://img.shields.io/badge/Cloud-Networking-blue?style=for-the-badge" />
<img src="https://img.shields.io/badge/DevOps-Learning-success?style=for-the-badge" />

</p>

---

# 📚 Table of Contents

1. [What is VPC?](#1-what-is-vpc)
2. [Why Do We Use VPC?](#2-why-do-we-use-vpc)
3. [What Does VPC Provide?](#3-what-does-vpc-provide)
4. [Default VPC vs Custom VPC](#4-default-vpc-vs-custom-vpc)
5. [CIDR Block](#5-cidr-block)
6. [Subnet](#6-subnet)
7. [Route Table](#7-route-table)
8. [Internet Gateway](#8-internet-gateway-igw)
9. [NAT Gateway](#9-nat-gateway)
10. [Security Group](#10-security-group)
11. [Network ACL](#11-network-acl-nacl)
12. [Security Group vs NACL](#12-security-group-vs-nacl)
13. [VPC Peering](#13-vpc-peering)
14. [VPC Endpoints](#14-vpc-endpoints)
15. [Transit Gateway](#15-transit-gateway)
16. [VPN and Direct Connect](#16-vpn-and-direct-connect)
17. [VPC Flow Logs](#17-vpc-flow-logs)
18. [Real Example: Public + Private Architecture](#18-real-example-public--private-architecture)

---

# 1. What is VPC?

**VPC = Virtual Private Cloud**

## 📖 Technical Definition

Amazon VPC is an AWS service that lets us create our own **logically isolated private network inside the AWS Cloud**.

We control the network, such as:

* 🌐 IP address range
* 🧩 Subnets
* 🛣️ Route tables
* 🚪 Gateways
* 🛡️ Security rules

We launch AWS resources like **EC2, RDS and Load Balancers** inside our VPC.

## 🧠 Easy Memory

```text
VPC = Our Own Private Network in AWS
```

### 🏠 Simple Example

```text
AWS Cloud = A Big City

VPC       = Our Own Gated Society in that City

Subnet    = Different Blocks inside the Society

Gate      = Internet Gateway
```

---

# 2. Why Do We Use VPC?

If a company wants to run applications on AWS, it needs a **secure and controlled network**.

## 🏢 Traditionally

```text
Buy Routers and Switches
         ↓
Setup Cables
         ↓
Configure IP Addresses
         ↓
Setup Firewall
         ↓
Connect Servers
```

## ☁️ With AWS VPC

```text
AWS
 ↓
Create VPC
 ↓
Create Subnets
 ↓
Attach Gateway
 ↓
Configure Routes and Security
 ↓
Launch Resources
```

## ⭐ Main Reasons

* No need to buy physical network devices
* Our network is isolated from other AWS customers
* Full control over IP range, subnets and routing
* Keep important resources (like databases) private
* Control incoming and outgoing traffic

---

# 3. What Does VPC Provide?

VPC provides:

* 🌐 Private IP address range (CIDR)
* 🧩 Subnets
* 🛣️ Route Tables
* 🚪 Internet Gateway
* 🔁 NAT Gateway
* 🛡️ Security Groups
* 🚧 Network ACLs
* 🔗 VPC Peering
* 🔌 VPC Endpoints
* 📊 Flow Logs for traffic monitoring

### ⚠️ Important

> **A VPC belongs to one AWS Region, but it spans all Availability Zones in that Region.**

> **A Subnet belongs to only one Availability Zone.**

```text
Region
│
└── VPC
     │
     ├── Availability Zone A
     │       └── Subnet 1
     │
     └── Availability Zone B
             └── Subnet 2
```

---

# 4. Default VPC vs Custom VPC

## 4.1 Default VPC

AWS automatically creates a **Default VPC** in every Region for our account.

* Comes ready to use
* Has default subnets (one in each AZ)
* Has an Internet Gateway already attached
* Default CIDR is `172.31.0.0/16`
* Good for quick testing

## 4.2 Custom VPC

A VPC that **we create ourselves**.

* We choose the CIDR block
* We create our own subnets
* We control routing and security
* Best for real projects and production

## 📊 Comparison

| Feature         | Default VPC       | Custom VPC           |
| --------------- | ----------------- | -------------------- |
| Created by      | AWS automatically | Us                   |
| CIDR            | 172.31.0.0/16     | We choose            |
| Subnets         | Already created   | We create            |
| Internet access | Ready to use      | We must configure    |
| Best for        | Quick testing     | Production / Projects|

---

# 5. CIDR Block

**CIDR = Classless Inter-Domain Routing**

A **CIDR Block** is the **range of IP addresses** of our VPC.

When we create a VPC, we must give it a CIDR block.

### 💻 Example

```text
10.0.0.0/16
```

This has two parts:

```text
10.0.0.0   → Starting IP address
/16        → Size of the network
```

## 📏 Allowed VPC Size

```text
Largest  VPC → /16  (65,536 IPs)
Smallest VPC → /28  (16 IPs)
```

## 🔢 Quick Idea of Sizes

| CIDR  | Total IPs |
| ----- | --------: |
| /16   |    65,536 |
| /20   |     4,096 |
| /24   |       256 |
| /28   |        16 |

### 🧠 Easy Memory

```text
Smaller number after /  = Bigger network
Bigger number after /   = Smaller network
```

## 🏠 Private IP Ranges Used in VPC

AWS recommends using these private ranges:

```text
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

### ⚠️ Important

> Do not use **overlapping CIDR ranges** if you want to connect two VPCs later (VPC Peering will not work).

---

# 6. Subnet

A **Subnet** is a **smaller part (range of IPs) of a VPC**.

We divide our VPC into subnets to organize and secure our resources.

```text
VPC  10.0.0.0/16
│
├── Subnet 1  10.0.1.0/24
├── Subnet 2  10.0.2.0/24
└── Subnet 3  10.0.3.0/24
```

### 🧠 Simple Meaning

> **Subnet = A small section of the VPC network**

### ⚠️ Important

> **One Subnet = One Availability Zone only.**

A subnet cannot stretch across multiple AZs.

## 6.1 Public Subnet

A subnet whose **Route Table has a route to an Internet Gateway**.

Resources here can be reached from the internet (if they have a public IP).

**Used for:**

* Web Servers
* Load Balancers
* NAT Gateway
* Bastion Host

## 6.2 Private Subnet

A subnet that **does NOT have a direct route to an Internet Gateway**.

Resources here are not directly reachable from the internet.

**Used for:**

* Databases
* Backend Servers
* Internal Applications

## 🧠 Remember

```text
Public Subnet  = Route to Internet Gateway
Private Subnet = No route to Internet Gateway
```

### ⚠️ Important

> A subnet is called **public or private only because of its Route Table**, not because of its name.

## 6.3 Reserved IP Addresses

AWS reserves **5 IP addresses** in every subnet. We cannot use them.

Example for subnet `10.0.1.0/24`:

| IP Address   | Use                                  |
| ------------ | ------------------------------------ |
| 10.0.1.0     | Network address                      |
| 10.0.1.1     | VPC Router                           |
| 10.0.1.2     | DNS server                           |
| 10.0.1.3     | Reserved for future use              |
| 10.0.1.255   | Network broadcast address (reserved) |

So a `/24` subnet has 256 IPs, but only **251 usable** IPs.

---

# 7. Route Table

A **Route Table** is a set of rules (called **routes**) that decides **where network traffic goes**.

It works like a **GPS / Road Map** for the network.

### 💻 Example Route Table

| Destination | Target   |
| ----------- | -------- |
| 10.0.0.0/16 | local    |
| 0.0.0.0/0   | igw-xxxx |

## 📖 Understanding It

```text
10.0.0.0/16  → local
(Traffic inside the VPC stays inside the VPC)

0.0.0.0/0    → Internet Gateway
(All other traffic goes to the internet)
```

### 🧠 Easy Memory

```text
0.0.0.0/0 = All IP addresses (Anywhere)
```

## 📌 Important Points

* Every VPC has a **Main Route Table**
* Every route table has a **local route** by default (cannot be deleted)
* Every subnet must be associated with a route table
* One route table can be used by many subnets
* A subnet can be associated with only one route table at a time

## 🧩 Public vs Private Route Table

```text
Public Route Table
├── 10.0.0.0/16 → local
└── 0.0.0.0/0   → Internet Gateway

Private Route Table
├── 10.0.0.0/16 → local
└── 0.0.0.0/0   → NAT Gateway   (if internet access is needed)
```

---

# 8. Internet Gateway (IGW)

An **Internet Gateway** is an AWS component that **connects our VPC to the internet**.

It allows:

* Resources in the VPC to reach the internet
* Internet users to reach our public resources

### 🧠 Simple Meaning

> **IGW = The main gate of our VPC to the internet**

## ⭐ Key Points

* One VPC can have **only one** Internet Gateway attached
* It is **highly available and scalable** (managed by AWS)
* There is **no extra charge** for the IGW itself

### Example

```text
Internet
   ↓
Internet Gateway
   ↓
Route Table
   ↓
Public Subnet
   ↓
EC2
```

## ✅ What Is Needed for Internet Access?

For an EC2 instance to be reachable from the internet, we need **all of these**:

```text
1. Internet Gateway attached to VPC
2. Route to IGW in the subnet's Route Table
3. Public IP / Elastic IP on the instance
4. Security Group (and NACL) allowing the traffic
```

### ⚠️ Important

> If even one of these is missing, internet access will not work.

## 🌍 Egress-Only Internet Gateway

Used for **IPv6** traffic. It allows **outbound only** connections to the internet and blocks incoming connections.

---

# 9. NAT Gateway

**NAT = Network Address Translation**

A **NAT Gateway** allows resources in a **private subnet** to **access the internet**, but the internet **cannot start a connection** to them.

### 🧠 Simple Meaning

> **NAT Gateway = Private servers can go out, but nobody can come in**

## 🎯 Why Do We Need It?

Private servers (like a backend or database) sometimes need internet access for:

* Software updates
* Downloading packages
* Calling external APIs

But we do not want the internet to reach them directly.

### Example

```text
Private EC2
     ↓
Private Route Table
     ↓
NAT Gateway  (in Public Subnet)
     ↓
Internet Gateway
     ↓
Internet
```

## ⭐ Key Points

* NAT Gateway is created in a **Public Subnet**
* It needs an **Elastic IP** (for a public NAT Gateway)
* The Private Route Table points `0.0.0.0/0` to the NAT Gateway
* It is **outbound only** (allows outgoing, blocks new incoming connections)
* It is created in **one AZ** — for high availability, create one NAT Gateway in each AZ
* It is **a paid service** (charged per hour and per GB of data)

### ⚠️ Important

> **NAT Gateway must be in a Public Subnet**, otherwise it cannot reach the Internet Gateway.

## 🧠 IGW vs NAT Gateway

| Feature          | Internet Gateway          | NAT Gateway                   |
| ---------------- | ------------------------- | ----------------------------- |
| Used for         | Public subnets            | Private subnets               |
| Traffic          | Inbound + Outbound        | Outbound only                 |
| Placed in        | Attached to VPC           | Inside a Public Subnet        |
| Needs Elastic IP | No                        | Yes (public NAT Gateway)      |
| Cost             | No extra charge           | Paid                          |

---

# 10. Security Group

A **Security Group** is a virtual firewall that controls **inbound and outbound traffic** for resources like **EC2 Instances**.

It works at the **instance level** (network interface level).

## ⭐ Key Points

* **Stateful** — if inbound traffic is allowed, the response is automatically allowed
* Only **Allow rules** (we cannot write Deny rules)
* All traffic is **denied by default** (inbound)
* By default, all **outbound** traffic is allowed
* Rules are based on Protocol, Port and Source/Destination
* All rules are checked together before deciding

### 🔐 Example Inbound Rules

| Protocol   | Port | Source    | Purpose                  |
| ---------- | ---: | --------- | ------------------------ |
| SSH        |   22 | My IP     | Admin access             |
| HTTP       |   80 | 0.0.0.0/0 | Web traffic              |
| HTTPS      |  443 | 0.0.0.0/0 | Secure web traffic       |
| MySQL      | 3306 | Web SG    | Database from web server |

### 💡 Tip

A Security Group can use **another Security Group as the source**.

```text
Database SG
→ Allow 3306 only from Web Server SG
```

This means only our web servers can talk to the database.

### 🧠 Simple Meaning

> **Security Group = Firewall for the instance**

---

# 11. Network ACL (NACL)

**NACL = Network Access Control List**

A **NACL** is a firewall that controls **inbound and outbound traffic at the subnet level**.

## ⭐ Key Points

* Works at the **Subnet level**
* **Stateless** — return traffic must be allowed separately
* Supports both **Allow and Deny** rules
* Rules have **rule numbers** and are checked **in order (lowest number first)**
* The first matching rule is applied
* Every subnet must be associated with one NACL
* One NACL can be used for many subnets

## 📋 Default vs Custom NACL

```text
Default NACL
→ Allows all inbound and outbound traffic

Custom NACL
→ Denies all traffic until we add Allow rules
```

### 💻 Example Rules

| Rule # | Type | Port | Source        | Action |
| -----: | ---- | ---: | ------------- | ------ |
|    100 | HTTP |   80 | 0.0.0.0/0     | ALLOW  |
|    110 | SSH  |   22 | 203.0.113.5/32| ALLOW  |
|    120 | All  |  All | 198.51.100.7/32| DENY  |
|      * | All  |  All | 0.0.0.0/0     | DENY   |

The last rule `*` is the default rule that denies everything not matched.

### ⚠️ Important

> NACL is **stateless**. If we allow inbound traffic, we must also allow the **outbound response** (usually using ephemeral ports `1024–65535`).

### 🧠 Simple Meaning

> **NACL = Firewall for the subnet**

---

# 12. Security Group vs NACL

| Feature          | Security Group                  | NACL                          |
| ---------------- | ------------------------------- | ----------------------------- |
| Works at         | Instance level                  | Subnet level                  |
| State            | **Stateful**                    | **Stateless**                 |
| Rule types       | Allow only                      | Allow and Deny                |
| Rule evaluation  | All rules checked together      | Rules checked in number order |
| Default behavior | Deny all inbound, allow outbound| Default NACL allows all       |
| Applies to       | Only instances using that SG    | All resources in the subnet   |

## 🧠 Easy Memory

```text
Security Group = Guard at the Room Door  (instance)

NACL           = Guard at the Building Gate  (subnet)
```

## 🔄 Traffic Flow

```text
Internet
   ↓
Internet Gateway
   ↓
Route Table
   ↓
NACL           (Subnet level)
   ↓
Security Group (Instance level)
   ↓
EC2
```

---

# 13. VPC Peering

**VPC Peering** is a **private network connection between two VPCs**, so resources can communicate using **private IP addresses**.

### 🧠 Simple Meaning

> **VPC Peering = Direct private link between two VPCs**

### Example

```text
VPC A  ◄──── Peering Connection ────►  VPC B
10.0.0.0/16                           10.1.0.0/16
```

## ⭐ Key Points

* Traffic stays on the **AWS private network** (not on the public internet)
* Works between VPCs in the **same Region, different Regions, or different AWS accounts**
* CIDR blocks of the two VPCs **must NOT overlap**
* We must **update Route Tables** on both sides
* We must allow the traffic in **Security Groups / NACLs**

## ⚠️ Peering Is NOT Transitive

```text
VPC A ◄────► VPC B ◄────► VPC C

A can talk to B   ✅
B can talk to C   ✅
A can talk to C   ❌  (Not automatically)
```

If A needs to talk to C, we need to create a **separate peering between A and C**.

### 🧠 Remember

> **VPC Peering = One-to-one connection, Not Transitive**

When there are many VPCs, peering becomes difficult to manage. We then use **Transit Gateway**.

---

# 14. VPC Endpoints

A **VPC Endpoint** allows our VPC to connect to **AWS services privately**, without using the Internet Gateway, NAT Gateway or public internet.

### 🧠 Simple Meaning

> **VPC Endpoint = Private path from our VPC to AWS services**

### 🎯 Why Use It?

Suppose a private EC2 wants to access **S3**.

```text
Without Endpoint
Private EC2 → NAT Gateway → Internet Gateway → S3
(Costs money and goes through internet path)

With Endpoint
Private EC2 → VPC Endpoint → S3
(Private, secure, and no NAT needed)
```

## 🗂️ Types of VPC Endpoints

```text
VPC Endpoints
│
├── Gateway Endpoint
└── Interface Endpoint
```

### 1️⃣ Gateway Endpoint

* Supports only **S3** and **DynamoDB**
* Added as a **route in the Route Table**
* **No extra charge**

### 2️⃣ Interface Endpoint (AWS PrivateLink)

* Creates a **network interface (ENI) with a private IP** in our subnet
* Supports many AWS services (such as SQS, SNS, CloudWatch, etc.) and other PrivateLink services
* **Paid service** (charged per hour and per GB)

## 📊 Comparison

| Feature       | Gateway Endpoint     | Interface Endpoint        |
| ------------- | -------------------- | ------------------------- |
| Supported     | S3, DynamoDB         | Many AWS services         |
| How it works  | Route in Route Table | ENI with private IP       |
| Cost          | Free                 | Paid                      |

---

# 15. Transit Gateway

A **Transit Gateway (TGW)** is a **central hub** that connects **many VPCs and on-premises networks** together.

Instead of creating many peering connections, every network connects to the Transit Gateway.

### 🧠 Simple Meaning

> **Transit Gateway = Central Hub connecting many networks**

## ❌ Without Transit Gateway (Peering)

```text
VPC A ──── VPC B
  │ ╲      ╱ │
  │   ╲  ╱   │
  │   ╱  ╲   │
  │ ╱      ╲ │
VPC C ──── VPC D

(Many connections — hard to manage)
```

## ✅ With Transit Gateway

```text
        VPC A
          │
VPC D ── Transit ── VPC B
         Gateway
          │
        VPC C
```

## ⭐ Key Points

* Works as a **Hub-and-Spoke** model
* Reduces the number of connections
* Easier to manage when we have many VPCs
* Can also connect **VPN** and **Direct Connect** to AWS

---

# 16. VPN and Direct Connect

These services connect our **on-premises network (office / data center)** to **AWS VPC**.

## 16.1 Site-to-Site VPN

A **secure, encrypted connection** between our office network and our VPC **over the public internet**.

* Quick to setup
* Encrypted traffic
* Cost is lower
* Speed depends on the internet

## 16.2 AWS Direct Connect

A **dedicated private network connection** from our office/data center to AWS.

* Does **not** use the public internet
* More stable and consistent network performance
* Higher speed
* Takes more time and cost to setup

## 📊 Comparison

| Feature        | Site-to-Site VPN    | Direct Connect            |
| -------------- | ------------------- | ------------------------- |
| Connection     | Over the internet   | Dedicated private line    |
| Setup          | Quick               | Takes longer              |
| Cost           | Lower               | Higher                    |
| Performance    | Depends on internet | Stable and consistent     |

### 🧠 Easy Memory

```text
VPN            = Secure tunnel over the internet
Direct Connect = Own private cable to AWS
```

---

# 17. VPC Flow Logs

**VPC Flow Logs** capture **information about the IP traffic going to and from network interfaces** in our VPC.

### 🎯 Used For

* Troubleshooting connectivity issues
* Security monitoring
* Finding who is accessing our resources
* Checking whether traffic is accepted or rejected

## 📍 Flow Logs Can Be Created At

* VPC level
* Subnet level
* Network Interface (ENI) level

## 📤 Flow Logs Can Be Sent To

* Amazon CloudWatch Logs
* Amazon S3
* Amazon Data Firehose

### 💻 A Flow Log Record Shows

* Source IP and Destination IP
* Source Port and Destination Port
* Protocol
* Action — **ACCEPT** or **REJECT**

### ⚠️ Important

> Flow Logs do **NOT** capture the actual content (data) of the packets. They only record **traffic information**.

---

# 18. Real Example: Public + Private Architecture

This is the most common VPC design.

## 🎯 Requirement

* Website should be reachable from the internet
* Database should be **private** and safe

## 🏗️ Architecture

```text
                        Internet
                           │
                           ▼
                  Internet Gateway
                           │
┌──────────────────────── VPC 10.0.0.0/16 ─────────────────────────┐
│                          │                                       │
│   ┌──────────────── Public Subnet 10.0.1.0/24 ───────────────┐   │
│   │   Web Server (EC2)             NAT Gateway               │   │
│   └──────────────────────────────────────────────────────────┘   │
│                          │                                       │
│                          ▼                                       │
│   ┌──────────────── Private Subnet 10.0.2.0/24 ──────────────┐   │
│   │   Database (RDS / EC2)                                   │   │
│   └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

## 🪜 Steps to Build It

```text
1. Create VPC            → 10.0.0.0/16
2. Create Public Subnet  → 10.0.1.0/24
3. Create Private Subnet → 10.0.2.0/24
4. Create Internet Gateway and attach to VPC
5. Create Public Route Table  → 0.0.0.0/0 → IGW
6. Associate Public Route Table with Public Subnet
7. Create NAT Gateway in Public Subnet (with Elastic IP)
8. Create Private Route Table → 0.0.0.0/0 → NAT Gateway
9. Associate Private Route Table with Private Subnet
10. Create Security Groups (Web SG, DB SG)
11. Launch EC2 / RDS in the correct subnets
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

# 📌 VPC Quick Revision

```text
VPC
│
├── IP Addressing
│   └── CIDR Block
│
├── Network Layout
│   ├── Subnet
│   │   ├── Public Subnet
│   │   └── Private Subnet
│   └── Route Table
│
├── Gateways
│   ├── Internet Gateway
│   └── NAT Gateway
│
├── Security
│   ├── Security Group
│   └── Network ACL
│
├── Connectivity
│   ├── VPC Peering
│   ├── VPC Endpoints
│   ├── Transit Gateway
│   ├── Site-to-Site VPN
│   └── Direct Connect
│
└── Monitoring
    └── VPC Flow Logs
```

---

# 🧠 VPC One-Line Memory

| Concept                  | Easy Memory                           |
| ------------------------ | ------------------------------------- |
| 🌐 **VPC**               | Our Own Private Network in AWS        |
| 📏 **CIDR Block**        | IP Address Range of the VPC           |
| 🧩 **Subnet**            | Small Section of the VPC (One AZ)     |
| 🌍 **Public Subnet**     | Has Route to Internet Gateway         |
| 🔒 **Private Subnet**    | No Direct Route to Internet           |
| 🛣️ **Route Table**       | Decides Where Traffic Goes            |
| 🚪 **Internet Gateway**  | Gate of VPC to the Internet           |
| 🔁 **NAT Gateway**       | Private Servers Go Out, No One Comes In |
| 🛡️ **Security Group**    | Firewall for Instance (Stateful)      |
| 🚧 **NACL**              | Firewall for Subnet (Stateless)       |
| 🔗 **VPC Peering**       | Private Link Between 2 VPCs           |
| 🔌 **VPC Endpoint**      | Private Path to AWS Services          |
| 🏢 **Transit Gateway**   | Central Hub for Many Networks         |
| 🔐 **VPN**               | Secure Tunnel Over Internet           |
| ⚡ **Direct Connect**    | Private Dedicated Line to AWS         |
| 📊 **Flow Logs**         | Records of Network Traffic            |

---

# 🎯 VPC Learning Map

```text
                          ☁️ AWS VPC
                               │
        ┌──────────────────────┼──────────────────────┐
        │                      │                      │
        ▼                      ▼                      ▼
    ADDRESSING              ROUTING                SECURITY
        │                      │                      │
        └── CIDR Block         ├── Route Table        ├── Security Group
                               ├── Internet Gateway   └── NACL
                               └── NAT Gateway
                               │
                               ▼
                           SUBNETS
                               │
                               ├── Public Subnet
                               └── Private Subnet
                               │
                               ▼
                         CONNECTIVITY
                               │
                               ├── VPC Peering
                               ├── VPC Endpoints
                               ├── Transit Gateway
                               ├── VPN
                               └── Direct Connect
                               │
                               ▼
                          MONITORING
                               │
                               └── VPC Flow Logs
```

---

# ⭐ Final Memory

```text
VPC
 │
 ├── What is it?
 │      └── Our Private Network in AWS
 │
 ├── How big is the network?
 │      └── CIDR Block
 │
 ├── How to divide it?
 │      └── Subnets
 │
 ├── How does traffic find its way?
 │      └── Route Table
 │
 ├── How to connect to the internet?
 │      └── Internet Gateway
 │
 ├── How can private servers go online?
 │      └── NAT Gateway
 │
 ├── How to secure the instance?
 │      └── Security Group
 │
 ├── How to secure the subnet?
 │      └── NACL
 │
 ├── How to connect two VPCs?
 │      └── VPC Peering
 │
 ├── How to reach AWS services privately?
 │      └── VPC Endpoints
 │
 ├── How to connect many VPCs?
 │      └── Transit Gateway
 │
 ├── How to connect office to AWS?
 │      └── VPN / Direct Connect
 │
 └── How to monitor traffic?
        └── VPC Flow Logs
```

---

<p align="center">

## ☁️ VPC — The Networking Foundation of AWS

**Learn → Practice → Build → Deploy → Automate**

</p>
