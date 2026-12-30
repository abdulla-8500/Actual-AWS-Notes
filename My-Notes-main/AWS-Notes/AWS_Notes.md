<p align="center">
  <img src="https://img.shields.io/badge/AWS-Cloud%20Computing-orange?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS Cloud Computing">
  <img src="https://img.shields.io/badge/Level-Beginner%20to%20Interview%20Ready-blue?style=for-the-badge" alt="Beginner to Interview Ready">
</p>

# ☁️ AWS COMPLETE NOTES
## 📘 Complete Study Notes — Simple English, Practical Understanding & Interview Revision

---

# 📚 TABLE OF CONTENTS

1. [Introduction to AWS](#1-introduction-to-aws)
2. [AWS Global Infrastructure](#2-aws-global-infrastructure)
3. [IAM — Identity and Access Management](#3-iam--identity-and-access-management)
4. [EC2 — Elastic Compute Cloud](#4-ec2--elastic-compute-cloud)
5. [EBS — Elastic Block Store](#5-ebs--elastic-block-store)
6. [VPC — Virtual Private Cloud](#6-vpc--virtual-private-cloud)
7. [S3 — Simple Storage Service](#7-s3--simple-storage-service)
8. [Elastic Load Balancing (ELB)](#8-elastic-load-balancing-elb)
9. [Auto Scaling](#9-auto-scaling)
10. [RDS — Relational Database Service](#10-rds--relational-database-service)
11. [Route 53](#11-route-53)
12. [CloudWatch](#12-cloudwatch)
13. [Lambda](#13-lambda)
14. [SNS — Simple Notification Service](#14-sns--simple-notification-service)
15. [SQS — Simple Queue Service](#15-sqs--simple-queue-service)
16. [CloudFront](#16-cloudfront)
17. [EFS — Elastic File System](#17-efs--elastic-file-system)
18. [DynamoDB](#18-dynamodb)
19. [KMS — Key Management Service](#19-kms--key-management-service)
20. [Secrets Manager](#20-secrets-manager)
21. [AWS Backup](#21-aws-backup)
22. [API Gateway](#22-api-gateway)
23. [ACM — Certificate Manager](#23-acm--certificate-manager)
24. [CloudTrail](#24-cloudtrail)
25. [CloudFormation](#25-cloudformation)
26. [AWS Budgets and Cost Explorer](#26-aws-budgets-and-cost-explorer)
27. [ECR — Elastic Container Registry](#27-ecr--elastic-container-registry)
28. [ECS — Elastic Container Service](#28-ecs--elastic-container-service)
29. [EKS — Elastic Kubernetes Service](#29-eks--elastic-kubernetes-service)
- [AWS Services Working Together — Common Architecture](#aws-services-working-together--common-architecture)
30. [Important AWS Service Comparisons](#30-important-aws-service-comparisons)
31. [Final Revision Notes](#31-final-revision-notes)

---

# 1. ☁️ INTRODUCTION TO AWS

## 📘 What Is AWS?

**AWS (Amazon Web Services)** is a cloud computing platform that provides services for:

- Computing
- Storage
- Networking
- Databases
- Security
- Monitoring
- Application hosting

Instead of purchasing and maintaining all the physical servers ourselves, we can use AWS resources when required.

### 📖 Simple Definition

AWS allows us to use computing resources over the internet without having to own all the physical infrastructure.

## 🎯 Why Do We Use AWS?

- To launch virtual servers.
- To store files and application data.
- To create private networks.
- To host websites and applications.
- To use managed databases.
- To monitor resources and application performance.
- To manage access and protect resources.
- To increase or decrease resources according to demand.

## 📘 What Is Cloud Computing?

Cloud computing means using computing resources over a network on demand, instead of buying and managing all the physical infrastructure ourselves. The provider manages the underlying infrastructure, while the customer remains responsible for the parts of the service they control.

Common resources include:

- Servers
- Storage
- Databases
- Networking

## 🗂️ Types of Cloud Computing

### 1. IaaS — Infrastructure as a Service

Provides infrastructure resources such as virtual servers, storage and networking.

**Example:** Amazon EC2.

### 2. PaaS — Platform as a Service

Provides a platform for developing or running applications while the provider manages much of the underlying infrastructure.

**Example:** AWS Elastic Beanstalk.

### 3. SaaS — Software as a Service

Provides ready-to-use software over the internet.

AWS is primarily known as a cloud platform, but AWS services can also provide SaaS-style experiences.

## Benefits of AWS

- **Scalability:** Resources can be increased or decreased when needed.
- **Flexibility:** Different resource types are available for different workloads.
- **Pay-as-you-go:** Many services charge according to usage.
- **Availability:** Resources can be deployed across multiple Availability Zones.
- **Security:** AWS provides tools to control access and protect data.
- **Global reach:** AWS operates infrastructure in multiple geographic locations.

---

**Remember:** AWS is a collection of services, not one single product. You choose and combine services based on the application requirements.

# 2. 🌍 AWS GLOBAL INFRASTRUCTURE

AWS global infrastructure is the physical foundation on which AWS services run.

## 2.1 Region

An **AWS Region** is a separate geographic area where AWS operates infrastructure. Regions are separate from one another; cross-Region resilience must be designed and configured rather than assumed.

Examples include Mumbai (ap-south-1), Singapore (ap-southeast-1) and Frankfurt (eu-central-1). Check the current AWS Region list before planning a deployment because service availability and Region options can change.

A Region contains multiple Availability Zones.

### 🎯 Why Do We Choose a Region?

- To keep resources closer to users.
- To meet data residency requirements.
- To select the services available in a location.
- To consider cost, latency and disaster recovery requirements.

**Important:** Not every AWS service or feature is available in every Region.

## 2.2 Availability Zone (AZ)

An **Availability Zone (AZ)** is an isolated location within an AWS Region, made up of one or more data centers. AZs are connected through high-bandwidth, low-latency networking but are designed as separate failure boundaries.

Availability Zones are designed to provide independent failure boundaries while remaining connected through high-speed networking.

### 🎯 Why Do We Use Multiple AZs?

If an application runs in only one Availability Zone, an issue affecting that zone may interrupt the application.

Running resources across multiple AZs can improve availability and resilience.

## 2.3 Edge Location

An **Edge Location** is a site used by services such as CloudFront to cache and deliver content closer to users. It is not the same thing as an AWS Region or Availability Zone.

For example, CloudFront uses edge locations to cache and deliver content with lower latency.

### Region Selection Checklist

Before choosing a Region, consider user latency, required services, data residency, disaster-recovery design and cost. Do not choose a Region based on distance alone.

## 🗺️ Simple Diagram

```text
AWS Global Infrastructure
          |
          v
       Region
          |
    +-----+-----+
    |           |
    v           v
   AZ-1        AZ-2
    |           |
 Data Centers  Data Centers

Edge Locations
  |
  +--> Help deliver content closer to users
       through services such as CloudFront
```

### 🧠 Remember the Difference

- **Region:** Geographic area.
- **Availability Zone:** Isolated location within a Region.
- **Edge Location:** Used by services such as CloudFront to bring content closer to users.

---

**Remember:** A multi-AZ design protects against some AZ-level failures; it does not automatically provide cross-Region disaster recovery.

# 3. 🔐 IAM — IDENTITY AND ACCESS MANAGEMENT

## 📘 What Is IAM?

**AWS IAM (Identity and Access Management)** is an AWS service used to manage who can access AWS resources and what actions they are allowed to perform.

IAM helps us control access to AWS resources, including:

- EC2
- S3
- RDS
- Other AWS services

### 📖 Simple Definition

IAM decides **who can access AWS resources and what they can do**.

## 🎯 Why Do We Use IAM?

- To create identities for people and applications.
- To grant permissions to AWS resources.
- To control which actions users can perform.
- To assign permissions to applications running on AWS.
- To strengthen account security using MFA.
- To follow the principle of least privilege.

## 3.1 IAM Users

An **IAM User** is an identity created in an AWS account that can represent a person or workload requiring long-term credentials.

An IAM user can have permissions through attached policies or other applicable policy mechanisms.

### 🧪 Example

Suppose an organization has three team members:

- Developer
- Administrator
- Auditor

We can create IAM users for these people and grant each user appropriate permissions.

For example:

- A developer may need access to specific application resources.
- An administrator may need broader management permissions.
- An auditor may need read-only access to certain resources.

### ⚠️ Important

An IAM user is different from the AWS account root user. The root user is created with the account and has extensive privileges; protect it with MFA and avoid using it for everyday tasks.

## 3.2 IAM Groups

An **IAM Group** is a collection of IAM users used to manage permissions for multiple users together.

### 🧪 Example

```text
IAM Group: Developers
       |
   +---+---+
   |       |
 User A   User B
```

If both developers require the same permissions, we can attach an appropriate policy to their group.

### ⚠️ Important

- A group can contain IAM users.
- A group is not an identity that logs in like a user.
- IAM groups cannot contain other groups.
- Groups help simplify permission management.

## 3.3 IAM Roles

An **IAM Role** is an identity with permissions that a trusted principal—such as an AWS service, federated user or authorized AWS account—can assume. An assumed role provides temporary credentials for that session.

A role provides temporary credentials when it is assumed.

### 🧪 Example

An EC2 application needs to read files from an S3 bucket.

Instead of storing permanent AWS access keys on the EC2 instance, we can assign an IAM role to the instance with permission to read the required bucket.

```text
EC2 Instance
     |
     v
Assumes IAM Role
     |
     v
Receives Temporary Credentials
     |
     v
Accesses Authorized S3 Objects
```

### 🎯 Common Uses of IAM Roles

- Allowing EC2 instances to access AWS services.
- Allowing Lambda functions to access other AWS resources.
- Allowing users to assume roles for specific tasks.
- Enabling cross-account access.
- Providing access to AWS services without storing long-term credentials in applications.

### ⚖️ IAM User vs IAM Role

| IAM User | IAM Role |
|---|---|
| Represents a user or workload identity | Represents an assumable identity |
| Can have long-term credentials | Provides temporary credentials when assumed |
| Often used for identities requiring persistent access | Often used for delegated or workload access |
| Credentials must be protected and managed | Temporary credentials are provided through the role-assumption process |

## 3.4 IAM Policies

An **IAM Policy** is a document that defines permissions by specifying which actions are allowed or denied on which resources, sometimes under particular conditions.

Policies are commonly written in JSON.

### 🧪 Example: Read Objects from a Specific S3 Bucket

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-example-bucket/*"
    }
  ]
}
```

### Understanding the Policy

- **Version:** Specifies the policy language version.
- **Effect:** Defines whether the statement allows or denies an action.
- **Action:** Specifies the AWS operation.
- **Resource:** Specifies the resource to which the statement applies.

This example allows reading objects in the specified bucket. It does not grant `s3:ListBucket`, which uses the bucket ARN without `/*`, or permission to perform other S3 actions.

### 🗂️ Common Policy Types

**1. Identity-based policies**

Attached to IAM users, groups or roles. They define what actions the identity can perform.

**2. Resource-based policies**

Attached to supported resources, such as an S3 bucket policy. They define which principals can access that resource and under what conditions.

**3. AWS-managed policies**

Created and maintained by AWS.

**4. Customer-managed policies**

Created and managed by the customer within an AWS account.

**5. Inline policies**

Policies embedded directly into a single identity.

### Allow and Deny

- `Allow` grants the specified permission when applicable.
- `Deny` explicitly denies the specified permission.

An applicable explicit deny takes precedence over an allow.

A permission is not automatically granted merely because a policy does not explicitly deny it. AWS authorization rules determine the effective permission.

## 3.5 IAM MFA

**MFA (Multi-Factor Authentication)** adds an extra authentication factor beyond a password.

Depending on the supported method, this may involve an authenticator app, security key or another supported authentication device.

### 🎯 Why Do We Use MFA?

If someone obtains a password, MFA can provide an additional barrier against unauthorized access.

**Important:** Enable MFA for the root user and other important identities. Prefer phishing-resistant methods where supported.

## 3.6 IAM Access Keys

Access keys are credentials used for programmatic access to AWS.

An access key consists of:

- Access key ID.
- Secret access key.

### ⚠️ Important Security Rules

- Never publish access keys in GitHub repositories.
- Never put permanent access keys directly into application code.
- Do not share secret access keys.
- Rotate or replace credentials when necessary.
- Prefer IAM roles and temporary credentials for AWS workloads.

## 3.7 Root User

The **AWS account root user** is the original identity associated with creating an AWS account.

It has extensive privileges and should be used only when necessary for tasks that require root-user access.

### ⚠️ Best Practices

- Enable MFA.
- Do not use the root user for routine work.
- Do not create root access keys for normal programmatic tasks.
- Use appropriately permissioned identities for everyday administration.

## 3.8 Principle of Least Privilege

The principle of least privilege means granting only the permissions required to perform a particular task.

### 🧪 Example

If an application only needs to download objects from one S3 bucket, do not grant it unrestricted access to every S3 bucket and action.

### Common IAM Access Pattern

For an application running on EC2, attach a narrowly scoped IAM role to the instance instead of placing long-term access keys in its files. For a human administrator, use an appropriate sign-in method and grant only the permissions required for the job.

### 🧠 IAM Revision

- **IAM:** Controls access to AWS resources.
- **User:** Identity for a person or workload.
- **Group:** Collection of IAM users.
- **Role:** Assumable identity that provides temporary credentials.
- **Policy:** Defines permissions.
- **MFA:** Adds another authentication factor.
- **Least privilege:** Grant only the permissions required.

---

**Remember:** Prefer temporary role credentials for workloads, enable MFA for privileged human access, and grant only the permissions required.

# 4. 💻 EC2 — ELASTIC COMPUTE CLOUD

## 📘 What Is EC2?

**Amazon EC2 (Elastic Compute Cloud)** is an AWS service that provides resizable virtual servers in the cloud.

EC2 allows us to launch, manage and scale virtual servers according to our requirements.

### 📖 Simple Definition

EC2 provides virtual computers that we can use without purchasing and maintaining the physical servers ourselves.

## 🎯 Why Do We Use EC2?

- To host websites and applications.
- To run server-side software.
- To run Linux or Windows workloads.
- To process data.
- To create development and testing environments.
- To run workloads that require control over the operating system.

## 4.1 EC2 Instance

An **EC2 Instance** is a virtual server running in AWS, launched from an AMI. Its behavior and cost depend on the instance type, storage, networking, operating system and purchasing option.

It provides compute resources such as:

- CPU
- Memory (RAM)
- Networking
- Storage through attached or instance-associated storage options

## 4.2 AMI — Amazon Machine Image

An **AMI (Amazon Machine Image)** is a machine image used to launch EC2 instances. It defines the base software image and includes information needed to launch an instance, such as block-device mappings.

### It Is Used To

- Launch new EC2 instances from a prepared image.
- Create consistent server configurations.
- Reuse a configured machine image.
- Support recovery and repeatable deployment workflows.

### 🗂️ Types of AMIs

**1. AWS-provided AMIs**

Images published by AWS.

Examples include Amazon Linux and other AWS-supported images.

**2. AWS Marketplace AMIs**

Images offered through AWS Marketplace by AWS and third-party vendors. Licensing and charges vary.

**3. Custom AMIs**

Images created from a prepared environment to reuse a particular configuration.

### 🧪 Example

```text
Launch EC2 Instance
        |
        v
Install Required Software
        |
        v
Configure the Environment
        |
        v
Create an AMI
        |
        v
Launch Additional Instances
Using the Prepared Image
```

**Important:** An AMI is the image used to launch an instance. A running EC2 instance is not the same thing as an AMI.

## 🗂️ 4.3 EC2 Instance Types

Instance types define the combination of compute, memory, storage and networking capabilities provided by an instance.

### 🗂️ Common Categories

| Category | Main Purpose |
|---|---|
| General purpose | Balanced compute, memory and networking |
| Compute optimized | Compute-intensive workloads |
| Memory optimized | Workloads requiring large amounts of RAM |
| Storage optimized | Workloads requiring high storage performance |
| Accelerated computing | Workloads using specialized hardware accelerators |

The exact capabilities depend on the instance family and size.

## 4.4 EC2 Key Pair

A **key pair** consists of a public key and a private key.

EC2 key pairs can be used for supported operating-system login methods, such as SSH authentication to Linux instances.

### ⚠️ Important

- Keep the private key secure.
- Do not share the private key.
- Restrict access to the private key file.
- The authentication method depends on the operating system and instance configuration.

## 4.5 EC2 Security Group

A **Security Group** acts as a virtual firewall for supported AWS resources, including EC2 instances.

It controls inbound and outbound traffic through rules.

### 🧪 Example

A Linux web server may need:

- SSH access on port 22 from an authorized administrative IP.
- HTTP access on port 80 if it serves HTTP traffic.
- HTTPS access on port 443 if it serves HTTPS traffic.

**Important:** Avoid opening administrative ports to everyone unless there is a specific, justified requirement.

Security Groups are stateful: response traffic for an allowed connection is permitted automatically.

## 4.6 EC2 User Data

**User Data** allows us to provide startup instructions or scripts to an EC2 instance.

Depending on the operating system and configuration, these instructions can help perform initial setup tasks when an instance launches.

### 🧪 Example Use Cases

- Install required packages.
- Create initial configuration files.
- Prepare an application environment.

User Data should not be treated as a secure place for passwords or long-term secrets.

## 4.7 EC2 Instance Lifecycle

An EC2 instance can move through different states during its lifecycle.

Common states include:

- Pending
- Running
- Stopping
- Stopped
- Shutting-down
- Terminated

### ⚠️ Important Differences

**Stop:** Stops a supported instance while retaining the instance itself and its associated resources according to their configuration. Instance-store data is not retained across a stop.

**Reboot:** Restarts the instance.

**Terminate:** Permanently ends the instance. The retention of associated storage depends on its settings.

## 🗂️ 4.8 EC2 Pricing Options

Common EC2 purchasing options include:

- **On-Demand Instances:** Pay for compute capacity without a long-term commitment.
- **Savings Plans:** Commit to a specified level of eligible usage for a term in exchange for discounted rates.
- **Reserved Instances:** A billing discount option for eligible usage based on a reservation commitment.
- **Spot Instances:** Use spare AWS capacity at discounted prices, with the possibility of interruption.

The appropriate option depends on workload flexibility, duration and cost requirements.

### Public and Private Access

An instance is not automatically reachable from the internet just because it is running. Internet access depends on subnet routes, public addressing where needed, security-group rules, network controls and the application listening on the required port.

### 🧠 EC2 Revision

- **EC2:** Virtual servers in AWS.
- **AMI:** Image used to launch instances.
- **Instance type:** Defines compute, memory and related capabilities.
- **Key pair:** Supports authentication methods such as SSH.
- **Security Group:** Stateful virtual firewall.
- **User Data:** Startup instructions.
- **Stop:** Stops the instance.
- **Terminate:** Ends the instance.

---

**Remember:** EC2 is the virtual server; the AMI is the launch template image, the instance type defines compute capacity, and the security group controls network traffic.

# 5. 💾 EBS — ELASTIC BLOCK STORE

## 📘 What Is EBS?

**Amazon EBS (Elastic Block Store)** is a block-storage service designed for use with EC2 instances and other supported AWS integrations.

### 📖 Simple Definition

EBS provides disk-like storage volumes that can hold operating-system files, applications and data.

## 🎯 Why Do We Use EBS?

- To store operating-system data.
- To store application files and databases.
- To provide persistent block storage for EC2 workloads.
- To create point-in-time volume backups using snapshots.
- To encrypt supported storage volumes.

## 5.1 EBS Volume

An **EBS Volume** is a block-storage device that can be attached to an EC2 instance in the same Availability Zone, subject to supported configurations. An EBS volume normally belongs to one AZ; moving its data to another AZ commonly involves a snapshot and a volume created in the destination AZ.

### 🧪 Example

```text
EC2 Instance
     |
     v
EBS Volume
     |
     +--> Operating-System Data
     +--> Application Files
     +--> Database Files
```

EBS volumes are designed to persist independently of the lifetime of an EC2 instance, subject to volume deletion settings and explicit deletion.

## 🗂️ 5.2 EBS Volume Types

| Volume Type | Main Use |
|---|---|
| General Purpose SSD (gp3, gp2) | Common workloads requiring SSD performance |
| Provisioned IOPS SSD (io2, io1) | Workloads requiring high and predictable I/O performance |
| Throughput Optimized HDD (st1) | Throughput-oriented workloads |
| Cold HDD (sc1) | Less frequently accessed, throughput-oriented workloads |

Availability and exact performance characteristics depend on the volume type, Region and configuration.

**Important:** HDD-based volume types are not intended as boot volumes.

## 5.3 EBS Snapshots

An **EBS Snapshot** is a point-in-time backup of an EBS volume.

Snapshots are stored and managed by AWS in its snapshot infrastructure.

### 🎯 Why Do We Use Snapshots?

- To back up volume data.
- To create new volumes from a saved point in time.
- To support recovery and migration workflows.

### 🗺️ Diagram

```text
EBS Volume
    |
    v
Create Snapshot
    |
    v
Saved Point-in-Time Copy
    |
    v
Create a New EBS Volume
When Required
```

Snapshots are incremental after the initial snapshot, meaning subsequent snapshots generally store changed blocks rather than duplicating all unchanged data.

## 5.4 EBS Encryption

EBS encryption helps protect data at rest and supports encryption of relevant data transfers between an EC2 instance and attached EBS storage.

AWS KMS keys can be used to manage encryption keys.

### Important EBS Points

- EBS volumes are AZ-scoped resources.
- Deleting an EC2 instance does not always delete its EBS volumes; the outcome depends on each volume’s delete-on-termination setting.
- A snapshot is a backup point, not a live shared filesystem.

## 🧠 EBS Revision

- **EBS:** Block storage.
- **Volume:** Disk-like storage device.
- **Snapshot:** Point-in-time backup.
- **Encryption:** Protects data using cryptographic mechanisms.

---

**Remember:** A snapshot is a recovery point, not proof that an application can be restored. Test restores and keep recovery requirements in mind.

# 6. 🌐 VPC — VIRTUAL PRIVATE CLOUD

## 📘 What Is VPC?

**Amazon VPC (Virtual Private Cloud)** allows us to create a logically isolated virtual network in AWS.

Inside a VPC, we can configure IP address ranges, subnets, routes and network security controls.

### 📖 Simple Definition

A VPC is a private network environment where we organize and control the networking of AWS resources.

## 🎯 Why Do We Use VPC?

- To define an IP address range for our network.
- To organize resources into subnets.
- To control network traffic.
- To provide internet connectivity where required.
- To separate public-facing resources from private resources.
- To connect AWS networks with other networks through supported connectivity options.

## 6.1 CIDR Block

A **CIDR block** represents a range of IP addresses.

Example:

`10.0.0.0/16`

This specifies an IPv4 address range for a network.

The prefix length indicates how many leading bits identify the network portion of the address.

## 6.2 Subnet

A **Subnet** is a range of IP addresses within a VPC and is created in one Availability Zone. AWS reserves some IP addresses in each subnet, so not every address in the CIDR range is assignable to resources.

Subnets are created in a particular Availability Zone.

### Common Subnet Designs

**Public subnet:** A subnet whose route table has a route to an Internet Gateway for internet-bound traffic. Internet reachability also depends on the resource's addressing and security configuration.

**Private subnet:** A subnet without a direct route to an Internet Gateway for general internet-bound traffic. It may still have outbound connectivity through a NAT device or other configured path.

### 🧪 Example

```text
VPC: 10.0.0.0/16
       |
       +------------------+
       |                  |
       v                  v
 Public Subnet        Private Subnet
 10.0.1.0/24          10.0.2.0/24
       |                  |
 Web Server          Application Server
```

## 6.3 Route Table

A **Route Table** contains rules that determine where network traffic is directed.

A subnet uses an associated route table to determine how traffic is routed.

### 🧪 Example

A route table may include:

- A local route for communication within the VPC.
- A default route to an Internet Gateway for a public subnet.
- A default route to a NAT Gateway for eligible outbound internet traffic from a private subnet.

The actual routes depend on the network design.

## 6.4 Internet Gateway (IGW)

An **Internet Gateway** enables communication between a VPC and the internet when routing and resource addressing permit it.

An Internet Gateway alone does not make every resource publicly accessible. Routing, IP addressing and security rules must also be configured appropriately.

## 6.5 NAT Gateway

A **NAT Gateway** allows resources in a private subnet to initiate supported outbound connections to external networks without allowing unsolicited internet-initiated connections through that NAT path. A NAT Gateway is not a general inbound access method for private instances and incurs charges while provisioned and used.

A public NAT Gateway is commonly used to provide outbound internet access to resources in private subnets.

### 🧪 Example

A private application server needs to download software updates but should not accept direct inbound internet connections.

A NAT Gateway can provide the required outbound path when the routing and other configurations are correct.

## ⚖️ 6.6 Security Group vs Network ACL

| Security Group | Network ACL |
|---|---|
| Applied to supported network interfaces/resources | Applied at the subnet boundary |
| Stateful | Stateless |
| Supports allow rules | Supports allow and deny rules |
| Return traffic for allowed connections is automatically permitted | Return traffic must be allowed by the applicable rules |

Both can be used as part of a layered network-security design.

## 6.7 VPC Peering

**VPC Peering** connects two VPCs so resources can communicate using private IP addresses when routes and security rules allow it.

VPC peering is not transitive. A connection between VPC A and VPC B does not automatically allow VPC A to communicate with VPC C through VPC B.

## 6.8 VPC Endpoints

**VPC Endpoints** allow supported private connectivity between a VPC and certain AWS services or endpoint services.

They can reduce the need to route eligible traffic through a public internet path.

Common endpoint categories include:

- Gateway endpoints for supported services such as S3 and DynamoDB.
- Interface endpoints powered by AWS PrivateLink for supported services.

### Public Access Checklist

For a resource to receive inbound internet traffic, check the route to an Internet Gateway, public addressing, Security Group rules, subnet Network ACL rules and the application listener. A public subnet route by itself does not make a private resource publicly reachable.

## 🧠 VPC Revision

- **VPC:** Virtual network.
- **CIDR:** IP address range.
- **Subnet:** Part of a VPC in an Availability Zone.
- **Route Table:** Determines traffic destinations.
- **IGW:** Internet connectivity for a VPC.
- **NAT Gateway:** Supports outbound connectivity from private subnets.
- **Security Group:** Stateful traffic control.
- **Network ACL:** Stateless subnet-level traffic control.
- **VPC Endpoint:** Private connectivity to supported services.

---

**Remember:** Public/private subnet labels are design conventions. Routes, public IP addressing, gateways and security rules together determine connectivity.

# 7. 🪣 S3 — SIMPLE STORAGE SERVICE

## 📘 What Is S3?

**Amazon S3 (Simple Storage Service)** is an object-storage service used to store and retrieve data through buckets and object keys. It is designed for object workloads rather than acting as a traditional mounted block disk.

### 📖 Simple Definition

S3 stores data as objects inside buckets.

It is commonly used for files, images, backups, logs and other unstructured data.

## 🎯 Why Do We Use S3?

- To store files and images.
- To store backups and archives.
- To retain application logs.
- To host static website assets.
- To store data for analytics.
- To share or retrieve objects through controlled access.

## 7.1 Bucket

A **Bucket** is a container for S3 objects.

Bucket names must follow S3 naming rules and are unique within the applicable AWS partition and namespace.

## 7.2 Object

An **Object** is the data stored in S3, together with associated metadata and a key.

Each object is identified within its bucket by its object key.

### 🧪 Example

```text
Bucket: company-files
       |
       +--> images/logo.png
       +--> documents/report.pdf
       +--> backups/database-backup.zip
```

The slash-separated names shown above are object-key naming conventions; S3 does not require a traditional filesystem directory hierarchy.

## 7.3 S3 Storage Classes

Storage classes help optimize cost and access patterns.

| Storage Class | Common Use |
|---|---|
| S3 Standard | Frequently accessed data |
| S3 Intelligent-Tiering | Data with changing or uncertain access patterns |
| S3 Standard-IA | Infrequently accessed data that needs rapid retrieval |
| S3 One Zone-IA | Infrequently accessed data stored in one Availability Zone |
| S3 Glacier Instant Retrieval | Archive data needing millisecond retrieval |
| S3 Glacier Flexible Retrieval | Archive data retrieved in minutes to hours |
| S3 Glacier Deep Archive | Long-term archive data where retrieval can take many hours |

Minimum storage durations, retrieval charges, availability characteristics and other constraints vary by class.

## 7.4 S3 Versioning

**Versioning** preserves multiple versions of an object in a bucket. When versioning is enabled, a normal delete can add a delete marker rather than immediately removing all stored versions.

### 🎯 Why Do We Use It?

- To recover previous versions of objects.
- To help protect against accidental overwrites.
- To support recovery from certain accidental deletions.

Versioning is not a substitute for every type of backup or access-control protection.

## 7.5 S3 Lifecycle Rules

**Lifecycle Rules** automatically transition eligible objects between storage classes or expire objects according to configured rules.

### 🧪 Example

```text
Object Uploaded
      |
      v
S3 Standard
      |
      v
After a Configured Period
      |
      v
Transition to an Archive Class
```

The transition or expiration behavior depends on the lifecycle configuration and object eligibility.

## 7.6 S3 Replication

S3 replication automatically copies eligible objects between buckets according to replication rules.

Common options include:

- **Same-Region Replication (SRR):** Replication within the same AWS Region.
- **Cross-Region Replication (CRR):** Replication to a bucket in another AWS Region.

Replication requires appropriate configuration and permissions. It is not automatically a replacement for backup, because deletions and changes can have different effects depending on the replication settings.

## 7.7 S3 Security

S3 access can be controlled through mechanisms such as:

- IAM policies.
- Bucket policies.
- Access point policies.
- Block Public Access settings.
- Object ownership and access-control settings.
- Encryption.

### ⚠️ Important

Keep Block Public Access enabled unless public access is specifically required and has been reviewed. Never make sensitive files public.

## 7.8 S3 Encryption

S3 supports encryption at rest, including server-side encryption options.

Depending on requirements, encryption can use S3-managed keys or AWS KMS keys.

Encryption does not replace authorization: a principal must still have appropriate permission to access an object.

## 7.9 S3 Durability and Availability

Durability describes the likelihood of data being retained without loss. Availability describes whether the service or data is accessible when requested.

These are different concepts. S3 storage classes have different availability characteristics and resilience designs.

### Safe S3 Defaults

- Keep Block Public Access enabled unless public access is a deliberate requirement.
- Use least-privilege IAM and bucket policies.
- Enable versioning when recovering from accidental overwrites or deletes is important.
- Use lifecycle rules and storage classes based on real access patterns and retrieval needs.

### 🧠 S3 Revision

- **Bucket:** Container for objects.
- **Object:** Stored data, metadata and key.
- **Storage Class:** Optimizes storage for access patterns.
- **Versioning:** Retains object versions.
- **Lifecycle:** Automates transitions and expiration.
- **Replication:** Copies eligible objects to another bucket.
- **Block Public Access:** Helps prevent unintended public access.

---

**Remember:** Block public access where public access is not required, use least-privilege policies, and choose versioning/replication/backup based on recovery needs.

# 8. ⚖️ ELASTIC LOAD BALANCING (ELB)

## 📘 What Is Elastic Load Balancing?

**Elastic Load Balancing (ELB)** is an AWS service that distributes incoming traffic across registered targets, such as EC2 instances or other supported endpoints.

### 📖 Simple Definition

A load balancer distributes incoming requests across multiple targets so that traffic does not need to go to just one server.

## 🎯 Why Do We Use ELB?

- To distribute incoming traffic.
- To improve application availability.
- To direct requests to healthy targets.
- To support applications running across multiple Availability Zones.
- To use supported routing and traffic-management features.

## 8.1 Application Load Balancer (ALB)

An **ALB** operates at the application layer and supports HTTP/HTTPS traffic.

It can route requests based on information such as hostnames, URL paths and HTTP headers.

### 🧪 Example

```text
Users
  |
  v
Application Load Balancer
  |
  +-------> Website Target
  |
  +-------> API Target
```

An ALB can route requests to different target groups based on configured listener rules.

## 8.2 Network Load Balancer (NLB)

An **NLB** operates primarily at the transport layer and supports TCP, UDP and TLS listener configurations where applicable.

It is designed for high-performance, low-latency network traffic handling.

## 8.3 Gateway Load Balancer (GWLB)

A **GWLB** helps deploy, scale and manage supported virtual network appliances, such as security inspection appliances, using the Gateway Load Balancer architecture.

## 8.4 Listener

A **Listener** checks for connection requests on a configured protocol and port and applies its default action or configured rules.

Example: an HTTPS listener on port 443.

## 8.5 Target Group

A **Target Group** is a logical collection of targets to which a load balancer can direct traffic.

Depending on the target type, targets may include EC2 instances, IP addresses or supported services.

## 8.6 Health Checks

Health checks determine whether targets are considered healthy according to configured criteria.

Unhealthy targets can be excluded from normal traffic routing while they fail health checks, according to the load balancer's behavior and configuration.

### Typical Web Application Flow

A common design places an ALB in public subnets and application instances in appropriate subnets behind target groups. The ALB listener forwards requests according to rules, and health checks help keep unhealthy targets out of normal routing. Exact subnet and exposure choices depend on the application’s security design.

### 🧠 ELB Revision

- **ELB:** Distributes traffic.
- **ALB:** Application-layer routing, commonly HTTP/HTTPS.
- **NLB:** Transport-layer traffic handling.
- **GWLB:** Supports virtual network appliances.
- **Listener:** Accepts configured connections.
- **Target Group:** Collection of targets.
- **Health Check:** Evaluates target health.

---

**Remember:** The load balancer listener receives traffic; listener rules route it to target groups; health checks help determine target eligibility.

# 9. 📈 AUTO SCALING

## 📘 What Is Auto Scaling?

**AWS Auto Scaling** provides capabilities for automatically adjusting the capacity of supported resources based on configured requirements and policies.

For EC2, an **Auto Scaling Group (ASG)** maintains a group of EC2 instances according to its capacity settings and scaling policies.

### 📖 Simple Definition

Auto Scaling can automatically add or remove EC2 instances as demand changes.

## 🎯 Why Do We Use It?

- To respond to changing application demand.
- To maintain a desired number of instances.
- To replace instances that become unhealthy.
- To improve availability when configured across multiple Availability Zones.
- To reduce unnecessary capacity when demand decreases.

## 9.1 Auto Scaling Group

An **Auto Scaling Group** manages a group of EC2 instances.

Important settings include:

- **Minimum capacity:** Lowest configured capacity.
- **Desired capacity:** Target capacity the group tries to maintain.
- **Maximum capacity:** Upper configured capacity limit.

### 🧪 Example

```text
Minimum Capacity: 2
Desired Capacity: 2
Maximum Capacity: 6

Demand Increases
       |
       v
Auto Scaling Adds Instances

Demand Decreases
       |
       v
Auto Scaling Can Remove Instances
```

The actual capacity depends on scaling policies, health and service constraints.

## 9.2 Launch Template

A **Launch Template** defines configuration settings used to launch EC2 instances.

It can include the AMI, instance type, key pair, network settings, storage and other supported launch parameters.

## 9.3 Scaling Policies

Scaling policies define when and how the group adjusts capacity.

Common approaches include:

- **Target tracking:** Adjusts capacity to maintain a target metric value.
- **Step scaling:** Adjusts capacity according to configured metric thresholds and step adjustments.
- **Scheduled scaling:** Changes capacity according to a schedule.
- **Predictive scaling:** Uses forecasts to plan capacity for supported workloads.

## 9.4 Auto Scaling with a Load Balancer

An Auto Scaling Group can be integrated with a load balancer so that launched instances are registered as targets and traffic can be routed to healthy instances.

### Capacity Planning Note

Auto Scaling does not make an application infinitely scalable by itself. Check maximum capacity, service quotas, database limits, startup time, health checks and whether the application can handle multiple instances.

### 🧠 Auto Scaling Revision

- **ASG:** Manages a group of EC2 instances.
- **Minimum:** Lowest configured capacity.
- **Desired:** Target capacity.
- **Maximum:** Upper capacity limit.
- **Launch Template:** Defines instance launch configuration.
- **Scaling Policy:** Determines how capacity changes.

---

**Remember:** Auto Scaling adjusts capacity, but it does not by itself make an application stateless or remove all single points of failure.

# 10. 🗄️ RDS — RELATIONAL DATABASE SERVICE

## 📘 What Is Amazon RDS?

**Amazon RDS (Relational Database Service)** is a managed relational database service that simplifies database setup, operation and maintenance for supported database engines. AWS manages many infrastructure tasks, but customers remain responsible for items such as schema design, query quality, access configuration and application-level data handling.

### 📖 Simple Definition

RDS allows us to run relational databases in AWS while AWS manages many of the underlying database infrastructure tasks.

## 🎯 Why Do We Use RDS?

- To store structured relational data.
- To use managed database engines.
- To automate supported backup and maintenance tasks.
- To configure high availability.
- To create read replicas for supported engines and configurations.
- To monitor database performance.

## 10.1 Relational Database

A relational database organizes data into tables containing rows and columns.

Tables can be related through keys and constraints.

Example:

```text
Customers Table
+------------+----------+
| CustomerID | Name     |
+------------+----------+
| 101        | Sam      |
| 102        | Alex     |
+------------+----------+

Orders Table
+---------+------------+
| OrderID | CustomerID |
+---------+------------+
| 501     | 101        |
| 502     | 102        |
+---------+------------+
```

The `CustomerID` can be used to relate orders to customers.

### Real-Time Example

An e-commerce application stores customer accounts and orders in a relational database. Amazon RDS can run a supported database engine while AWS handles many routine infrastructure tasks. The application team still designs tables, secures access, optimizes queries and plans recovery.

## 10.2 Supported Database Engines

Amazon RDS supports multiple relational database engines, including:

- MySQL
- PostgreSQL
- MariaDB
- Oracle Database
- Microsoft SQL Server
- Amazon Aurora

Engine availability and supported features depend on the Region and configuration.

## 10.3 Automated Backups

RDS automated backups support recovery to a point in time within the configured retention period, subject to engine and configuration constraints.

Automated backups are useful for recovery from accidental data changes or certain failures.

## 10.4 Multi-AZ Deployment

A **Multi-AZ deployment** improves database availability by maintaining a standby or equivalent failover arrangement, depending on the selected RDS deployment type.

### 🗺️ Simple Diagram

```text
Primary Database
       |
       v
Standby in Another AZ
       |
       v
Failover Support
When a Qualifying Failure Occurs
```

The precise architecture and read capabilities depend on whether a Multi-AZ DB instance or a Multi-AZ DB cluster is used.

**Important:** A traditional Multi-AZ standby is intended primarily for high availability, not as a general read-scaling replica.

## 10.5 Read Replicas

A **Read Replica** provides a copy of supported database data that can serve read traffic.

Read replicas can help scale read-heavy workloads.

Replication behavior and lag depend on the database engine and configuration.

## ⚖️ 10.6 RDS vs Self-Managed Database on EC2

| RDS | Database on EC2 |
|---|---|
| AWS manages many database infrastructure tasks | User manages the database software and more of its infrastructure |
| Provides supported managed backup and maintenance features | Backup and maintenance arrangements must be managed by the user |
| Offers supported high-availability configurations | High availability must be designed and maintained |
| Less direct control over the underlying operating system | Greater operating-system and database-level control |

### Multi-AZ vs Read Replica

- **Multi-AZ:** Primarily improves availability through standby/failover capabilities; it is not the same as adding a read-scaling endpoint.
- **Read Replica:** Primarily supports read scaling and reporting workloads; replication behavior and failover options depend on the engine and configuration.

### 🧠 RDS Revision

- **RDS:** Managed relational database service.
- **Automated Backups:** Support point-in-time recovery.
- **Multi-AZ:** Supports high availability and failover.
- **Read Replica:** Helps scale read traffic.
- **Database Engine:** The relational database software used by the database instance or cluster.

---

**Remember:** Multi-AZ is mainly for availability; read replicas are mainly for read scaling. Verify the exact deployment type before relying on either behavior.

# 11. 🧭 ROUTE 53

## 📘 What Is Amazon Route 53?

**Amazon Route 53** is an AWS DNS service that supports domain registration, DNS routing and health-check capabilities.

### 📖 Simple Definition

Route 53 helps translate domain names into the destinations clients use to reach websites and other services.

## 📘 What Is DNS?

**DNS (Domain Name System)** translates domain names, such as `example.com`, into information such as IP addresses.

Users can remember domain names more easily than numerical IP addresses.

## 11.1 Hosted Zone

A **Hosted Zone** is a container for DNS records associated with a domain or subdomain.

### 🗂️ Types

**Public Hosted Zone:** Contains DNS records used to answer queries from the public DNS.

**Private Hosted Zone:** Contains DNS records for use within associated VPCs.

## 11.2 DNS Records

DNS records provide information about a domain.

Common record types include:

- **A:** Maps a name to an IPv4 address.
- **AAAA:** Maps a name to an IPv6 address.
- **CNAME:** Maps one DNS name to another DNS name.
- **MX:** Specifies mail servers for a domain.
- **TXT:** Stores text values used for verification and other purposes.
- **Alias:** A Route 53-specific capability that can point a record to supported AWS resources and certain other targets.

An Alias record is not a standard DNS record type like A or CNAME.

## 11.3 Routing Policies

Route 53 supports routing policies that determine how DNS answers are selected.

Common policies include:

- **Simple routing:** Basic routing to configured record values.
- **Weighted routing:** Distributes DNS responses according to configured weights.
- **Latency-based routing:** Routes users toward supported endpoints with lower measured latency.
- **Failover routing:** Supports primary and secondary routing arrangements.
- **Geolocation routing:** Routes based on the geographic location of the DNS query.
- **Geoproximity routing:** Routes based on the geographic locations of users and resources, with optional bias adjustments.
- **Multivalue answer routing:** Returns multiple eligible values for a DNS query.

## 11.4 Route 53 Health Checks

Health checks can monitor supported endpoints and contribute to DNS failover decisions when configured with compatible routing policies.

DNS caching means that DNS-based changes may not affect every client immediately.

**Important:** Route 53 answers DNS queries; it does not store or serve the website files. The domain’s DNS records must point to the intended endpoint, and that endpoint must be configured separately.

### DNS Resolution Flow

A user enters a domain name, a DNS resolver looks up the relevant records, and the returned response directs the client toward the configured endpoint. Route 53 can answer DNS queries, but it does not host the website content itself.

### 🧠 Route 53 Revision

- **Route 53:** DNS and domain-routing service.
- **Hosted Zone:** Container for DNS records.
- **A Record:** IPv4 address.
- **AAAA Record:** IPv6 address.
- **CNAME:** Alias from one DNS name to another.
- **Routing Policy:** Determines how DNS responses are selected.

---

**Remember:** DNS changes may take time to be observed because resolvers cache records according to TTL; DNS routing is not the same as application load balancing.

# 12. 📊 CLOUDWATCH

## 📘 What Is Amazon CloudWatch?

**Amazon CloudWatch** is an AWS monitoring and observability service used to collect and analyze metrics, logs and other operational data from supported AWS resources and applications.

### 📖 Simple Definition

CloudWatch helps us monitor AWS resources and understand their performance and behavior.

## 🎯 Why Do We Use CloudWatch?

- To monitor resource metrics.
- To collect logs.
- To create alarms.
- To visualize operational information.
- To detect certain conditions and initiate configured actions.

### Real-Time Example

If a website becomes slow, an operator can review EC2 CPU metrics, application logs and relevant alarms in CloudWatch. Metrics can show when the issue began, while logs can help explain what the application reported.

## 12.1 Metrics

A **Metric** is a time-ordered set of measurements.

Examples include:

- EC2 CPU utilization.
- Network traffic.
- Database performance measurements.
- Custom application metrics.

Some metrics are available automatically, while others may require additional configuration or instrumentation.

## 12.2 CloudWatch Alarms

A **CloudWatch Alarm** evaluates a metric or expression against configured conditions.

An alarm can enter states such as:

- OK
- ALARM
- INSUFFICIENT_DATA

### 🧪 Example

If EC2 CPU utilization remains above a configured threshold for a specified evaluation period, an alarm can enter the ALARM state.

That alarm can be configured to trigger supported actions or send notifications.

## 12.3 CloudWatch Logs

**CloudWatch Logs** allows us to collect, store and query log data from supported sources.

Log data is organized into log groups and log streams.

- **Log Group:** A logical container for log streams and related settings.
- **Log Stream:** A sequence of log events from a particular source or instance of a source.
- **Log Event:** A record containing a timestamp and message.

## 12.4 CloudWatch Dashboards

Dashboards provide a visual view of selected metrics and other supported information.

They help users monitor multiple resources in one place.

### CloudWatch vs CloudTrail

- **CloudWatch:** Helps answer, “How is the application or resource performing?” It works with metrics, logs, alarms and dashboards.
- **CloudTrail:** Helps answer, “What recorded AWS action happened, and which identity or service performed it?”

Use both when you need operational monitoring and an audit trail.

## 🧠 CloudWatch Revision

- **Metrics:** Numerical measurements over time.
- **Alarms:** Evaluate conditions.
- **Logs:** Store and analyze log events.
- **Dashboards:** Visualize operational information.

---

**Remember:** An alarm only detects configured conditions. It must be connected to an action or notification path if you want a response.

# 13. ⚡ AWS LAMBDA

## 📘 What Is AWS Lambda?

**AWS Lambda** is a serverless compute service that runs code in response to configured events or direct invocations. AWS manages the execution infrastructure, while the customer manages function code, permissions, configuration and application behavior.

### 📖 Simple Definition

Lambda lets us run code without managing the underlying servers directly.

## 🎯 Why Do We Use Lambda?

- To process events.
- To run scheduled or on-demand tasks.
- To process uploaded files.
- To respond to API requests.
- To automate supported cloud workflows.

### Real-Time Example

When an eligible file is uploaded to an S3 bucket, an event can invoke a Lambda function to process the file and save the result. The event configuration, execution role and destination permissions must all be correct.

## 13.1 Lambda Function

A **Lambda Function** contains the code and configuration AWS Lambda executes.

Function configuration includes details such as:

- Runtime or deployment package.
- Handler where applicable.
- Memory allocation.
- Timeout.
- Execution role.
- Environment variables.

## 13.2 Event Source or Trigger

A function can be invoked through supported mechanisms, including:

- API Gateway requests.
- S3 events.
- EventBridge events or schedules.
- Supported queue integrations such as SQS.
- Direct API invocation.

Each integration has its own invocation and delivery behavior.

## 13.3 Execution Role

A Lambda function uses an IAM execution role to obtain the permissions needed to access other AWS resources.

### 🧪 Example

A Lambda function that reads an object from a specific S3 bucket needs suitable permissions to access that object.

## 13.4 Timeout and Memory

- **Timeout:** Maximum duration allowed for an invocation.
- **Memory:** Memory allocated to the function; it also affects the compute resources available to the function.

The appropriate values depend on the workload.

## 13.5 Concurrency

**Concurrency** describes how many function invocations are executing at the same time.

AWS Lambda provides concurrency controls to help manage execution capacity and workload behavior.

### Lambda Design Notes

- Give the execution role only the permissions the function needs.
- Store credentials in a secret-management service rather than hardcoding them.
- Account for retries, duplicate event delivery, timeouts and concurrency limits when designing event-driven functions.
- Lambda has service quotas, including a maximum execution duration; check current AWS documentation for the limit that applies to your runtime and Region.

### 🧠 Lambda Revision

- **Function:** Code and configuration executed by Lambda.
- **Trigger:** Event or request that invokes a function.
- **Execution Role:** Permissions available to the function.
- **Timeout:** Maximum invocation duration.
- **Concurrency:** Simultaneous executions.

---

**Remember:** Serverless does not mean configuration-free. Set least-privilege permissions, timeout, memory, concurrency and error-handling behavior deliberately.

# 14. 📣 SNS — SIMPLE NOTIFICATION SERVICE

## 📘 What Is Amazon SNS?

**Amazon SNS (Simple Notification Service)** is a managed messaging service that supports publish-subscribe messaging and message delivery to supported subscribers.

### 📖 Simple Definition

SNS sends published messages to subscribers through supported delivery mechanisms.

## ⚠️ Important SNS Concepts

### Topic

A **Topic** is a communication channel to which publishers send messages.

### Publisher

A publisher sends a message to an SNS topic.

### Subscriber

A subscriber receives messages through a supported subscription endpoint or service.

## 🧪 Example

```text
Application
    |
    v
SNS Topic
    |
    +------> Email Subscription
    |
    +------> SQS Queue
    |
    +------> Other Supported Subscribers
```

One published message can be delivered to multiple eligible subscribers.

## 🎯 Common Uses

- Notifications.
- Application alerts.
- Event distribution.
- Sending messages to multiple subscribers.

### SNS Design Note

SNS is useful when one published event should reach multiple subscribers. Each subscriber still needs suitable permissions and delivery configuration; delivery behavior depends on the subscription type.

### 🧠 SNS Revision

SNS is useful when a message needs to be distributed to multiple subscribers through a publish-subscribe model.

---

**Remember:** A topic fans messages out to subscriptions; delivery depends on the endpoint type, subscription confirmation and delivery configuration.

# 15. 📬 SQS — SIMPLE QUEUE SERVICE

## 📘 What Is Amazon SQS?

**Amazon SQS (Simple Queue Service)** is a managed message-queuing service that allows software components to communicate asynchronously through messages in a queue.

### 📖 Simple Definition

SQS stores messages in a queue until consumers retrieve and process them.

## 🎯 Why Do We Use SQS?

- To separate application components.
- To process work asynchronously.
- To absorb temporary increases in message volume.
- To reduce direct dependencies between producers and consumers.
- To support retry and dead-letter queue patterns.

### Real-Time Example

An order API can place a new order message on SQS and return without waiting for every downstream task to finish. A consumer processes the message later, which helps separate request handling from background work. The consumer must safely handle retries and possible duplicate delivery.

## 15.1 Queue

A **Queue** stores messages until consumers receive and process them.

## 15.2 Producer and Consumer

- **Producer:** Sends messages to a queue.
- **Consumer:** Receives and processes messages.

### 🧪 Example

```text
Order Application
       |
       v
     SQS Queue
       |
       v
Order Processing Consumer
```

The producer and consumer do not need to process the same request at exactly the same time.

## 🗂️ 15.3 SQS Queue Types

### Standard Queue

Designed for very high throughput and at-least-once message delivery. Messages may be delivered more than once, and ordering is not guaranteed.

### FIFO Queue

Designed to support ordered message processing within the applicable message group and exactly-once processing features under documented conditions.

Applications should still be designed carefully to handle retries and processing outcomes.

## 15.4 Visibility Timeout

The **Visibility Timeout** temporarily hides a received message from other consumers while a consumer processes it.

If the message is not deleted before the timeout expires, it can become visible again.

## 15.5 Dead-Letter Queue (DLQ)

A **Dead-Letter Queue** receives messages that have failed processing repeatedly according to the configured redrive policy.

It helps isolate problematic messages for investigation.

### SQS Processing Notes

- Consumers should delete a message only after successful processing.
- Processing should be safe to retry because messages can be delivered again.
- Configure visibility timeout and a dead-letter queue according to the expected processing time and retry strategy.

## ⚖️ SNS vs SQS

| SNS | SQS |
|---|---|
| Publish-subscribe messaging | Queue-based messaging |
| Distributes messages to subscribers | Stores messages for consumers to retrieve |
| Commonly used for notifications and event distribution | Commonly used for asynchronous work processing |
| Supports multiple subscribers to a topic | Consumers process messages from a queue |

---

**Remember:** Design consumers to handle retries and possible duplicate messages. Visibility timeout and dead-letter queue settings are part of reliable processing.

# 16. 🚀 CLOUDFRONT

## 📘 What Is Amazon CloudFront?

**Amazon CloudFront** is an AWS content delivery network (CDN) that delivers content to users through a globally distributed network of edge locations.

### 📖 Simple Definition

CloudFront helps deliver website content and other supported data to users from locations closer to them.

## 🎯 Why Do We Use CloudFront?

- To reduce latency for cached content.
- To deliver static and dynamic web content.
- To reduce repeated requests to an origin for cacheable content.
- To use HTTPS and supported access-control features.
- To distribute content globally.

## 16.1 Distribution

A **CloudFront Distribution** defines how CloudFront delivers content and communicates with its origin.

## 16.2 Origin

An **Origin** is the source from which CloudFront obtains content.

Examples include:

- An S3 bucket.
- An Application Load Balancer.
- A supported HTTP server.

## 16.3 Edge Location

An **Edge Location** is a location in CloudFront's network where content may be cached and delivered to users.

## 16.4 Caching

CloudFront caches eligible responses according to cache policies, origin behavior and other settings.

If a requested object is available in the cache, CloudFront may serve it without contacting the origin for that request.

Not all content is cacheable, and cache behavior depends on configuration.

### CloudFront Access and Cache Notes

- Use HTTPS where appropriate and configure the certificate for the connected AWS service.
- For private S3 origins, use a supported origin-access configuration rather than making the bucket public merely to serve content.
- Cache invalidation and cache-policy choices affect how quickly updated content appears.

### 🧠 CloudFront Revision

- **CDN:** Network for delivering content closer to users.
- **Distribution:** Defines delivery behavior.
- **Origin:** Source of content.
- **Edge Location:** Supports content delivery and caching.
- **Cache Policy:** Controls relevant cache behavior.

---

**Remember:** CloudFront caching depends on cache policies, headers, cookies, query strings and TTLs; a new deployment does not guarantee every object is immediately refreshed.

# 17. 📁 EFS — ELASTIC FILE SYSTEM

## 📘 What Is Amazon EFS?

**Amazon EFS (Elastic File System)** is a fully managed, elastic file-storage service that multiple supported clients can mount at the same time using the Network File System (NFS) protocol.

It allows multiple EC2 instances to access the same file at the same time.

## 🎯 Why Do We Use EFS?

- To share files between multiple EC2 instances.
- To provide shared storage for supported applications.
- To use a file system that can grow and shrink with stored data.
- To support workloads requiring shared file access.

## 17.1 Mount Target

A **Mount Target** provides a network endpoint for accessing an EFS file system from a VPC.

Mount-target placement, security groups and network configuration determine which clients can connect.

## 17.2 Real-Time Example

A website runs on two EC2 instances behind a load balancer. If users upload profile pictures, both application instances need access to the same files. Mounting the same EFS file system on both instances allows either instance to read the uploaded pictures, provided network access and file-system permissions are configured correctly.

```text
                 Users
                   |
                   v
             Load Balancer
              /         \
             v           v
          EC2-A         EC2-B
             \           /
              v         v
               Amazon EFS
            Shared file system
```

EFS mount targets provide network access to the file system. Security groups must allow NFS traffic on TCP port 2049 from authorized clients.

## ⚖️ EFS vs EBS vs S3

| Service | Storage Type | Common Use |
|---|---|---|
| EBS | Block storage | Disk-like storage for supported compute workloads |
| EFS | Shared file storage | Shared files and directories |
| S3 | Object storage | Files, backups, archives and objects |

### Advantages and Limitations

**Advantages**
- Multiple supported clients can access shared files concurrently.
- Storage grows and shrinks as data changes, subject to service behavior and configuration.
- AWS manages the underlying file-storage infrastructure.

**Limitations / Things to Plan**
- Clients need network connectivity to an EFS mount target and suitable file-system permissions.
- Cost depends on storage class, stored data, throughput and other applicable usage.
- EFS is shared file storage; it is not a direct replacement for every EBS block-storage or S3 object-storage use case.

### 🧠 EFS Revision

- **EFS:** Managed shared file storage.
- **Protocol:** NFS.
- **Mount target:** Network endpoint used to access the file system.
- **Default NFS port:** TCP 2049.
- **Best fit:** Multiple clients need shared files.

---

**Remember:** Clients need network reachability to an EFS mount target and suitable security-group rules, commonly allowing NFS over TCP port 2049.

# 18. 🧾 DYNAMODB

## 📘 What Is Amazon DynamoDB?

**Amazon DynamoDB** is a managed NoSQL database service that supports key-value and document data models.

### 📖 Simple Definition

DynamoDB stores application data in tables without requiring a traditional relational database schema.

## 🎯 Why Do We Use DynamoDB?

- To store application data at scale.
- To support low-latency data access patterns.
- To build applications using key-value or document data.
- To reduce the operational work involved in managing database infrastructure.

### Real-Time Example

A gaming or shopping application may use DynamoDB for user preferences, session data or product lookups when the access pattern fits a key-value or document model. Choose partition and sort keys around the queries the application actually needs.

## 18.1 Table

A **Table** is a collection of items.

## 18.2 Item

An **Item** is a collection of attributes representing a data record.

## 18.3 Attribute

An **Attribute** is a named data element within an item.

### 🧪 Example

```text
Table: Customers

Item 1:
CustomerID = 101
Name = Sam
City = Hyderabad

Item 2:
CustomerID = 102
Name = Alex
City = Mumbai
```

Items in the same table do not all need to contain exactly the same non-key attributes.

## 18.4 Primary Key

A DynamoDB primary key uniquely identifies an item in a table.

Two common designs are:

**Partition key only:** A single attribute identifies the item.

**Composite primary key:** A partition key and sort key together identify the item.

## 18.5 Secondary Indexes

Secondary indexes allow supported queries using key attributes different from the table's primary key.

Common types include:

- **Global Secondary Index (GSI)**
- **Local Secondary Index (LSI)**

Index design affects supported access patterns, performance and cost.

## 18.6 Capacity Modes

DynamoDB provides capacity options, including:

- **On-demand mode:** Capacity adjusts automatically based on workload, subject to service limits.
- **Provisioned mode:** Read and write capacity are configured, with optional auto scaling.

### DynamoDB Design Note

Design the partition key and any sort key around the queries the application must perform. A poor key design can create uneven traffic or make required queries expensive. Indexes add flexibility but also have storage, write and cost implications.

### 🧠 DynamoDB Revision

- **Table:** Collection of items.
- **Item:** Data record.
- **Attribute:** Data element.
- **Primary Key:** Uniquely identifies an item.
- **GSI/LSI:** Secondary indexes for supported access patterns.
- **Capacity Mode:** Determines how read and write capacity is managed.

---

**Remember:** Model the table around the queries the application needs. Partition key choice affects data distribution and request performance.

# 19. 🔑 KMS — KEY MANAGEMENT SERVICE

## 📘 What Is AWS KMS?

**AWS Key Management Service (KMS)** is a managed service for creating and managing cryptographic keys used by supported AWS services and applications.

### 📖 Simple Definition

KMS helps manage encryption keys used to protect data.

## 🎯 Why Do We Use KMS?

- To create and manage encryption keys.
- To control access to key operations.
- To support encryption workflows in AWS services.
- To audit supported key-management activity.
- To integrate encryption with services such as EBS, S3 and RDS.

## 19.1 KMS Key

A **KMS key** is a logical representation of a cryptographic key used in supported cryptographic operations and key-management workflows.

AWS KMS supports different key types and key-management options.

## 19.2 Key Policy

A **Key Policy** is a resource-based policy that controls access to a KMS key.

IAM policies may also be involved in authorizing KMS operations, depending on the key policy and configuration.

## 19.3 AWS-Managed and Customer-Managed Keys

**AWS-managed keys:** Created and managed by AWS services for supported encryption integrations.

**Customer-managed keys:** Keys that customers can configure and manage in AWS KMS, including their permissions and lifecycle settings.

## ⚠️ Important

Encryption and authorization are separate controls. A user generally needs appropriate permission to use a KMS key as well as permission to access the relevant encrypted resource.

### KMS Design Note

Protect key policies and grants carefully. If a principal cannot use the required KMS key, it may be unable to decrypt the data even when it has permission to access the encrypted resource. Key deletion and rotation settings should be planned deliberately.

### 🧠 KMS Revision

KMS manages cryptographic keys and access to supported key operations; it does not replace IAM or resource-level authorization.

---

**Remember:** Permission to access encrypted data and permission to use the KMS key are separate checks; both may be required.

# 20. 🤫 AWS SECRETS MANAGER

## 📘 What Is AWS Secrets Manager?

**AWS Secrets Manager** is a service for storing, retrieving, managing and, for supported integrations, rotating secrets.

### 📖 Simple Definition

Secrets Manager stores sensitive values such as database passwords and API credentials so applications can retrieve them securely.

## 🎯 Why Do We Use It?

- To store database credentials.
- To store supported API secrets.
- To avoid hardcoding secrets in application code.
- To control access to secrets.
- To support secret rotation where configured and compatible.

## Secret

A **Secret** is sensitive information stored and managed by Secrets Manager.

Examples include:

- Database usernames and passwords.
- API credentials.
- Other application secrets.

## Secret Rotation

Rotation changes a secret's credentials according to a configured rotation workflow.

Rotation support depends on the secret type and integration. It must be configured properly; storing a secret does not automatically rotate every credential.

## ⚠️ Important Security Practices

- Grant access only to authorized identities.
- Avoid exposing secret values in logs.
- Do not commit credentials to source repositories.
- Use supported integrations to retrieve secrets when appropriate.

### Secrets Manager vs Parameter Storage

Secrets Manager is designed for sensitive secrets and supports rotation workflows for compatible integrations. Choose a storage service based on sensitivity, rotation needs, integrations and cost; do not assume every stored value is automatically rotated.

### 🧠 Secrets Manager Revision

Secrets Manager stores and manages sensitive credentials, while IAM controls which identities can access them.

---

**Remember:** Store a secret securely and retrieve it through an authorized identity; do not hard-code credentials into source code or container images.

# 21. 🛡️ AWS BACKUP

## 📘 What Is AWS Backup?

**AWS Backup** is a managed service for centrally configuring and managing backups for supported AWS resources and workloads.

### 📖 Simple Definition

AWS Backup helps organize backup policies and recovery points for supported services from a central place.

## ⚠️ Important Concepts

### Backup Plan

A **Backup Plan** defines how and when backups should be created, including applicable retention settings.

### Backup Rule

A **Backup Rule** specifies settings such as the backup schedule, backup vault and lifecycle options.

### Backup Vault

A **Backup Vault** stores and organizes recovery points for supported resources.

### Recovery Point

A **Recovery Point** represents a backup that can be used for recovery according to the supported resource and restore process.

## 🎯 Why Do We Use AWS Backup?

- To centralize backup management.
- To apply consistent backup policies.
- To manage backup retention.
- To support recovery planning.
- To help protect data against accidental loss.

**Important:** Backup coverage and restore behavior depend on the supported resource, configuration and service-specific limitations. Backups should be tested through recovery exercises.

### Practical Backup Checklist

- Confirm that every required resource type is supported by the backup plan.
- Set retention according to business and compliance requirements.
- Restrict access to backup vaults and restore operations.
- Test restoring data or resources; a successful backup job alone does not prove recovery will meet requirements.

---

**Remember:** A successful backup job is not enough on its own. Confirm retention and periodically test restoration.

# 22. 🔌 API GATEWAY

## 📘 What Is Amazon API Gateway?

**Amazon API Gateway** is a managed service for creating, publishing, securing, monitoring and managing supported APIs.

### 📖 Simple Definition

API Gateway provides an entry point through which clients can call APIs backed by supported services or applications.

## 🎯 Why Do We Use It?

- To expose application functionality through APIs.
- To route requests to supported backends.
- To configure authentication and authorization.
- To apply throttling and related controls.
- To monitor API activity through supported integrations.

## API

An **API (Application Programming Interface)** defines how software components communicate with one another.

For example, an application may expose an API that allows clients to retrieve product information.

### Real-Time Example

A mobile application requests order details through API Gateway. API Gateway routes the request to a configured backend, such as a Lambda function. Authentication, authorization, input validation and backend permissions must be designed explicitly.

## API Gateway with Lambda

```text
Client
  |
  v
API Gateway
  |
  v
Lambda Function
  |
  v
Other AWS Services or Data
```

This is a common architecture, but API Gateway can also work with other supported backends.

### API Design Note

Plan authentication, authorization, request validation, throttling, logging and error responses before exposing an API publicly. API Gateway can manage the API front door, but the backend must still validate inputs and enforce application rules.

### 🧠 API Gateway Revision

API Gateway manages API entry points and request handling; the backend performs the application-specific work.

---

**Remember:** Authentication, authorization, throttling, request validation and logging are separate API design concerns; configure the ones your API requires.

# 23. 🔒 ACM — AWS CERTIFICATE MANAGER

## 📘 What Is AWS Certificate Manager?

**AWS Certificate Manager (ACM)** is a service for managing supported public and private SSL/TLS certificates used to secure communications.

### 📖 Simple Definition

ACM helps manage certificates used to establish encrypted connections, such as HTTPS.

## 📘 What Is SSL/TLS?

TLS (Transport Layer Security) is a protocol used to protect data transmitted over a network. SSL is an older term still commonly used when discussing certificates.

HTTPS uses TLS to protect HTTP communication.

## 🎯 Why Do We Use ACM?

- To request supported certificates.
- To manage certificate renewal for eligible certificates.
- To integrate certificates with supported AWS services.
- To secure supported websites and endpoints using HTTPS.

## 🧪 Example

A website can use a supported ACM certificate with an Application Load Balancer or CloudFront distribution to enable HTTPS.

Certificate eligibility and Region requirements depend on the service integration.

### Certificate Region Note

ACM certificate Region requirements depend on the integrated service. For example, a certificate used with a CloudFront distribution must be requested or imported in the required Region for that integration. Always check the service-specific requirement before creating the certificate.

### 🧠 ACM Revision

ACM manages certificates; the service using the certificate must also be configured correctly to provide HTTPS.

---

**Remember:** A certificate must match the domain and be attached to a supported endpoint; certificate validation and renewal requirements still matter.

# 24. 🕵️ CLOUDTRAIL

## 📘 What Is AWS CloudTrail?

**AWS CloudTrail** records supported activity involving AWS accounts and services, helping users investigate actions and support auditing. CloudTrail is about recorded activity; it is not the same as a metrics-and-logs monitoring service.

### 📖 Simple Definition

CloudTrail helps us find out which AWS actions occurred and, where recorded, who or what performed them.

## 🎯 Why Do We Use CloudTrail?

- To investigate account activity.
- To support security auditing.
- To identify changes made to AWS resources.
- To help with incident investigations.
- To maintain activity records according to configured retention and collection settings.

## 24.1 Events

A **CloudTrail Event** records information about an activity or action captured by CloudTrail.

Events may include details such as the event name, time, identity information and affected resources when those details are available.

## 24.2 Event History

CloudTrail provides an Event History view for recent management events within its supported time window.

For longer-term retention or broader collection requirements, trails or CloudTrail Lake can be configured as appropriate.

## 24.3 Trail

A **Trail** can deliver supported CloudTrail events to configured destinations, such as an S3 bucket, with optional integrations for monitoring and analysis.

## ⚖️ CloudTrail vs CloudWatch

| CloudTrail | CloudWatch |
|---|---|
| Records supported account and API activity | Monitors metrics, logs and operational data |
| Helps investigate who performed an action and when | Helps monitor performance and operational conditions |
| Useful for auditing and security investigations | Useful for monitoring and alerting |

### CloudTrail Event Types

CloudTrail distinguishes management events from data events. Data events can include supported resource-level operations, such as certain S3 object or Lambda function activity, and may require explicit configuration with additional cost implications. Check the event type and collection settings needed for the investigation.

### 🧠 CloudTrail Revision

CloudTrail records activity; CloudWatch monitors operational data. They complement each other.

---

**Remember:** CloudTrail answers who did what and when; CloudWatch focuses on operational metrics, logs and alarms. Configure retention for long-term investigations.

# 25. 🏗️ CLOUDFORMATION

## 📘 What Is AWS CloudFormation?

**AWS CloudFormation** is an infrastructure management service that lets us define and provision supported AWS resources using templates.

### 📖 Simple Definition

CloudFormation allows us to describe AWS infrastructure in a template and use that template to create and manage resources.

## 🎯 Why Do We Use It?

- To create resources consistently.
- To reduce repetitive manual configuration.
- To manage related resources together.
- To reproduce infrastructure across environments.
- To track infrastructure changes through template and stack updates.

### Real-Time Example

A team can keep a CloudFormation template in version control and use it to create the same VPC, subnets and security-related resources in repeatable environments. Review change sets and protect secrets before applying updates.

## 25.1 Template

A **CloudFormation Template** describes the resources and configuration that CloudFormation should manage.

Templates can be written in YAML or JSON.

## 25.2 Stack

A **Stack** is a collection of AWS resources managed together through CloudFormation.

### 🧪 Example

```text
CloudFormation Template
          |
          v
    Create or Update
          |
          v
     CloudFormation Stack
          |
     +----+----+
     |         |
     v         v
    VPC       EC2
```

The actual resources depend on the template.

## 25.3 Change Set

A **Change Set** previews proposed changes to a stack before the changes are executed.

It helps review the likely impact of an update, although it does not guarantee that every change will succeed.

### Infrastructure-as-Code Benefit

CloudFormation templates make infrastructure changes repeatable and reviewable. Review proposed changes carefully before updating a stack, and avoid putting plaintext passwords or other secrets directly into templates.

### 🧠 CloudFormation Revision

- **Template:** Defines desired resources and configuration.
- **Stack:** Managed collection of resources.
- **Change Set:** Previews proposed stack changes.

---

**Remember:** Review changes before updating a stack, and protect critical resources from accidental replacement or deletion where supported.

# 26. 💰 AWS BUDGETS AND COST EXPLORER

## 26.1 AWS Budgets

**AWS Budgets** helps create budgets and monitor actual or forecasted costs, usage or other supported measures against configured thresholds.

### 📖 Simple Definition

AWS Budgets helps us track spending against a target and receive alerts when configured conditions are met.

### 🎯 Why Do We Use It?

- To set cost targets.
- To monitor spending.
- To receive threshold alerts.
- To help teams manage cloud costs.

A budget alert does not automatically stop all spending. Any automated response requires supported configuration and appropriate safeguards.

## 26.2 AWS Cost Explorer

**AWS Cost Explorer** helps visualize, analyze and explore AWS costs and usage over time.

### 📖 Simple Definition

Cost Explorer helps us understand where AWS spending comes from and how it changes over time.

### 🎯 Common Uses

- Reviewing monthly spending.
- Comparing costs across services.
- Analyzing cost trends.
- Filtering costs by supported dimensions.
- Supporting cost optimization decisions.

### Cost-Control Example

A learner can create a monthly AWS Budget and configure alerts at selected forecasted or actual spending thresholds. Cost Explorer can then help identify which services or usage categories contributed to the spend. A budget alert is a notification mechanism; it does not automatically stop every resource or guarantee a spending cap.

## ⚖️ AWS Budgets vs Cost Explorer

| AWS Budgets | Cost Explorer |
|---|---|
| Tracks costs or usage against configured targets | Analyzes and visualizes costs and usage |
| Supports alerts based on configured conditions | Helps investigate spending patterns |
| Useful for monitoring budget thresholds | Useful for understanding cost distribution and trends |

---

**Remember:** Budgets are alerts and controls you configure, not a guarantee that spending will stop at a specific amount.

# 27. 📦 ECR — ELASTIC CONTAINER REGISTRY

## 📘 What Is Amazon ECR?

**Amazon ECR (Elastic Container Registry)** is a managed registry for storing and retrieving container images.

### 📖 Simple Definition

ECR stores container images so supported compute services can retrieve them when required.

## ⚠️ Important Concepts

- **Repository:** A location for storing images.
- **Image:** A packaged application image with its required filesystem layers and metadata.
- **Image Tag:** A label used to identify an image reference.
- **Image Digest:** A content-derived identifier for a specific image manifest.

## 🎯 Why Do We Use ECR?

- To store container images privately or publicly, depending on the registry.
- To manage image access through supported controls.
- To integrate image storage with supported AWS compute services.
- To scan images using supported image-scanning capabilities.

### ECR Image Safety

Use clear image tags, restrict repository access, and configure image scanning and lifecycle policies where appropriate. For repeatable deployments, consider referencing immutable image digests instead of relying only on a mutable tag such as `latest`.

### 🧠 ECR Revision

ECR stores container images. It does not, by itself, run the containers.

---

**Remember:** Registry access controls who can push or pull images; image scanning and lifecycle policies should be configured to match security and retention needs.

# 28. 🐳 ECS — ELASTIC CONTAINER SERVICE

## 📘 What Is Amazon ECS?

**Amazon ECS (Elastic Container Service)** is a managed container orchestration service for deploying and managing containerized applications.

### 📖 Simple Definition

ECS helps run and manage containers on supported AWS compute infrastructure.

## ⚠️ Important Concepts

### Cluster

A **Cluster** is a logical grouping used to organize ECS workloads.

### Task Definition

A **Task Definition** describes how an ECS task or its containers should run, including settings such as images, resources, networking and logging.

### Task

A **Task** is a running instantiation of a task definition.

### Service

An **ECS Service** helps maintain the desired number of task instances and supports deployment and integration features.

### 🗂️ Launch Options

ECS supports launch options including:

- **AWS Fargate:** Serverless compute for supported containers.
- **Amazon EC2:** Run containers on EC2 instances managed as part of the ECS capacity configuration.

### ECS Deployment Note

A task definition describes how a task should run; an ECS service maintains the desired number of tasks. Choose Fargate or EC2 capacity based on control requirements, operational responsibility, workload needs and cost.

### 🧠 ECS Revision

ECS orchestrates containers. ECR can store the images that ECS tasks use.

---

**Remember:** A task definition describes how to run containers; a service helps keep the desired number of tasks running and can integrate with load balancing.

# 29. ☸️ EKS — ELASTIC KUBERNETES SERVICE

## 📘 What Is Amazon EKS?

**Amazon EKS (Elastic Kubernetes Service)** is a managed Kubernetes service that helps users run Kubernetes clusters on AWS.

### 📖 Simple Definition

EKS provides a managed way to run Kubernetes on AWS without requiring the customer to manage every part of the Kubernetes control plane themselves.

## ⚠️ Important Concepts

### Kubernetes Cluster

A Kubernetes cluster consists of a control plane and worker capacity that runs application workloads.

EKS manages the Kubernetes control plane for supported cluster configurations. The customer remains responsible for configuring and managing other parts of the environment according to the chosen compute model and responsibilities.

### Node

A **Node** is a compute resource on which Kubernetes workloads can run.

### Pod

A **Pod** is the smallest deployable unit in Kubernetes and can contain one or more containers.

### 🗂️ EKS Compute Options

EKS supports different compute approaches, including managed node groups and Fargate for supported workloads. Other compute arrangements may be available depending on the configuration.

### EKS Responsibility Note

EKS manages the Kubernetes control plane, but the customer still needs to plan workload security, networking, identity, cluster add-ons, updates and application operations according to the chosen setup. Kubernetes knowledge is required to operate workloads effectively.

### 🧠 EKS Revision

EKS is a managed Kubernetes service; ECS is AWS's own container orchestration service. They use different orchestration models.

---

**Remember:** EKS does not remove the need to manage Kubernetes workloads, permissions, network policies, updates and worker capacity.

# AWS SERVICES WORKING TOGETHER — COMMON ARCHITECTURE

A typical three-tier web application can use several AWS services together:

```text
Users
  |
  v
Route 53 (DNS)
  |
  v
CloudFront (optional content delivery)
  |
  v
Application Load Balancer
  |
  v
EC2 Auto Scaling Group
  |\
  | \----> EFS or S3 for suitable file/object storage
  v
RDS (relational database)

CloudWatch -> Metrics, logs and alarms
CloudTrail -> Recorded AWS account/API activity
IAM / Security Groups / KMS -> Access and security controls
AWS Backup -> Backup policies for supported resources
CloudFormation -> Repeatable infrastructure deployment
```

This is an example architecture, not a requirement to use every service. Select services based on the application’s actual needs, security requirements, traffic, availability goals and budget.

---

# 30. ⚖️ IMPORTANT AWS SERVICE COMPARISONS

## ⚖️ 30.1 EC2 vs Lambda

| EC2 | Lambda |
|---|---|
| Provides virtual servers | Runs code in response to invocations |
| Customer manages the guest operating system and instance configuration | AWS manages the underlying execution infrastructure |
| Suitable for workloads needing server-level control | Suitable for supported event-driven and on-demand workloads |
| Capacity and scaling are configured for instances | Invocation and concurrency behavior are managed through Lambda settings |

## ⚖️ 30.2 EBS vs EFS vs S3

| EBS | EFS | S3 |
|---|---|---|
| Block storage | File storage | Object storage |
| Disk-like volume | Shared file system | Buckets and objects |
| Commonly attached to supported compute resources | Shared access from supported clients | Accessed through S3 APIs and integrations |

## ⚖️ 30.3 RDS vs DynamoDB

| RDS | DynamoDB |
|---|---|
| Managed relational database | Managed NoSQL database |
| Tables with rows and columns and relational capabilities | Tables containing items and attributes |
| Uses a supported relational database engine | Uses key-value and document data models |
| Supports relational queries and database constraints according to its engine | Access patterns commonly depend on key and index design |

## ⚖️ 30.4 Security Group vs Network ACL

| Security Group | Network ACL |
|---|---|
| Resource or network-interface level | Subnet level |
| Stateful | Stateless |
| Supports allow rules | Supports allow and deny rules |

## ⚖️ 30.5 IAM User vs IAM Role

| IAM User | IAM Role |
|---|---|
| Identity for a person or workload | Assumable identity |
| Can use long-term credentials | Provides temporary credentials when assumed |
| Useful for identities requiring persistent access | Useful for delegated access and AWS workloads |

## ⚖️ 30.6 SNS vs SQS

| SNS | SQS |
|---|---|
| Publishes messages to subscribers | Stores messages in a queue |
| Supports message distribution | Supports asynchronous message processing |
| Useful for notifications and event distribution | Useful for decoupling producers and consumers |

## ⚖️ 30.7 CloudTrail vs CloudWatch

| CloudTrail | CloudWatch |
|---|---|
| Records supported account and API activity | Collects and analyzes metrics, logs and operational data |
| Supports auditing and investigation | Supports monitoring and alerting |

## ⚖️ 30.8 CloudFront vs Route 53

| CloudFront | Route 53 |
|---|---|
| Content delivery network | DNS and domain-routing service |
| Helps deliver content through edge locations | Helps resolve domain names and select DNS responses |
| Focuses on content delivery behavior | Focuses on DNS records and routing policies |

## ⚖️ 30.9 AWS Backup vs EBS Snapshots

| AWS Backup | EBS Snapshots |
|---|---|
| Centralized backup management for supported resources | Point-in-time backups of EBS volumes |
| Can organize backup plans and retention across supported services | Focuses on EBS volume snapshot workflows |
| Supports broader backup policy management | Provides EBS-specific recovery points |

---

# 31. 🧠 FINAL REVISION NOTES

## AWS Core Services — One-Line Definitions

| Service | Remember This |
|---|---|
| IAM | Controls who can access AWS resources and what they can do |
| EC2 | Provides resizable virtual servers |
| AMI | Image used to launch EC2 instances |
| EBS | Provides block-storage volumes |
| VPC | Provides a logically isolated virtual network |
| S3 | Stores and retrieves objects |
| ELB | Distributes incoming traffic across targets |
| Auto Scaling | Adjusts supported resource capacity according to configuration and demand |
| RDS | Provides managed relational databases |
| Route 53 | Provides DNS and domain-routing capabilities |
| CloudWatch | Monitors metrics, logs and operational data |
| Lambda | Runs code in response to events or invocations |
| SNS | Distributes messages to subscribers |
| SQS | Stores messages in queues for consumers |
| CloudFront | Delivers content through a CDN |
| EFS | Provides shared file storage |
| DynamoDB | Provides managed NoSQL database capabilities |
| KMS | Manages cryptographic keys |
| Secrets Manager | Stores and manages sensitive credentials |
| AWS Backup | Centrally manages backups for supported resources |
| API Gateway | Creates and manages APIs |
| ACM | Manages supported SSL/TLS certificates |
| CloudTrail | Records supported AWS account and API activity |
| CloudFormation | Defines and manages AWS infrastructure through templates |
| AWS Budgets | Tracks spending or usage against configured targets |
| Cost Explorer | Analyzes AWS costs and usage |
| ECR | Stores container images |
| ECS | Orchestrates containers using Amazon ECS |
| EKS | Provides managed Kubernetes on AWS |

## 🧠 Key Concepts to Remember

- **IAM** is about identity and permissions.
- **EC2** provides virtual servers.
- **AMI** is used to launch EC2 instances.
- **EBS** provides block storage.
- **VPC** defines the virtual network environment.
- **S3** stores objects.
- **ELB** distributes incoming traffic.
- **Auto Scaling** adjusts capacity.
- **RDS** provides managed relational databases.
- **Route 53** manages DNS and routing.
- **CloudWatch** monitors operational data.
- **CloudTrail** records supported account activity.
- **KMS** manages cryptographic keys.
- **Secrets Manager** manages sensitive credentials.
- **CloudFormation** manages infrastructure through templates.
- **AWS Backup** centralizes supported backup workflows.
- **CloudFront** delivers content through a CDN.

---

## Final Study Rule

Learn the purpose and core components of each service first. Then practice a small lab, review access and cost settings, and explain when you would choose that service over a similar one. Service features, quotas, prices and regional availability can change, so verify current AWS documentation before production decisions.

---

# END OF AWS NOTES

**Study approach:** Learn each service's definition first, then its purpose, important components, working, use cases and differences from similar services. Practice explaining each service in your own simple English.
