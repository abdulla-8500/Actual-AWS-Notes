# 🔐🚀 AWS IAM — Identity and Access Management

<p align="center">

**AWS Identity and Access Management**

![AWS IAM](https://img.shields.io/badge/AWS-IAM-orange?style=for-the-badge&logo=amazon-aws)
![Cloud Security](https://img.shields.io/badge/Cloud-Security-blue?style=for-the-badge)
![DevOps Learning](https://img.shields.io/badge/DevOps-Learning-success?style=for-the-badge)

</p>

---

## 📚 Table of Contents

1. [🔐 What is IAM?](#1--what-is-iam)
2. [🤔 Why Do We Use IAM?](#2--why-do-we-use-iam)
3. [🧰 What Does IAM Provide?](#3--what-does-iam-provide)
4. [🧱 IAM Basic Concepts](#4--iam-basic-concepts)
5. [👑 Root User](#5--root-user)
6. [👤 IAM User](#6--iam-user)
7. [👥 IAM Group](#7--iam-group)
8. [📜 IAM Policy](#8--iam-policy)
9. [⚖️ Policy Evaluation Logic](#9--policy-evaluation-logic)
10. [🎭 IAM Role](#10--iam-role)
11. [📊 IAM User vs Group vs Role](#11--iam-user-vs-group-vs-role)
12. [🔑 Access Keys](#12--access-keys)
13. [📲 MFA](#13--mfa)
14. [🔒 Password Policy](#14--password-policy)
15. [🌐 Identity Federation](#15--identity-federation)
16. [🛡️ Permissions Boundary and SCP](#16--permissions-boundary-and-scp)
17. [📊 IAM Monitoring and Reports](#17--iam-monitoring-and-reports)
18. [✅ IAM Best Practices](#18--iam-best-practices)
19. [🏗️ Real Example: EC2 Accessing S3 Using a Role](#19--real-example-ec2-accessing-s3-using-a-role)
20. [📌 Quick Revision](#-quick-revision)
21. [🧠 One-Line Memory](#-one-line-memory)
22. [🗺️ Learning Map](#-learning-map)
23. [⭐ Final Memory](#-final-memory)

---

# 1. 🔐 What is IAM?

> **IAM = Identity and Access Management**

AWS IAM is a service that helps us **control who can access our AWS account and what they can do**.

IAM answers two main questions:

```text
👤 WHO are you?              → Authentication
🔑 WHAT can you do?          → Authorization
```

### 🧠 Authentication vs Authorization

| 🔍 Authentication        | 🔑 Authorization               |
| ------------------------ | ------------------------------ |
| Who are you?             | What are you allowed to do?    |
| Login with user/password | Permissions given by policies  |
| Example: Sign in         | Example: Can read S3 bucket    |

### 🏗️ IAM Basic Flow

```text
👤 User / Application / Service
            │
            ▼
      🔍 Authentication
      (Who are you?)
            │
            ▼
      📜 Authorization
      (What can you do?)
            │
            ▼
   ☁️ AWS Services (S3, EC2, RDS ...)
```

### 🧠 Easy Memory

> **IAM = Security Guard of our AWS Account**

### ⚠️ Important

> **IAM is a global service.** It is not tied to one Region.

> **IAM is free.** We do not pay for IAM itself.

---

# 2. 🤔 Why Do We Use IAM?

Suppose a company has an AWS account and many people work on it.

## ❌ Without IAM Control

```text
🔑 Everyone Uses the Same Root Login
            ↓
⚠️ Everyone Has Full Access
            ↓
💥 One Mistake Can Delete Everything
```

## ✅ With IAM

```text
☁️ AWS Account
 ↓
👤 Create Separate Users
 ↓
👥 Put Them in Groups
 ↓
📜 Give Only Required Permissions
 ↓
🛡️ Safe and Controlled Access
```

### ⭐ Main Reasons

- 🔑 Do not share one login with everyone
- 📜 Give each person only the permissions they need
- 🛡️ Protect the AWS account from mistakes and misuse
- 🎭 Give AWS services (like EC2) access to other services safely
- 📲 Add extra security using MFA
- 📊 Track who did what in the account

---

# 3. 🧰 What Does IAM Provide?

IAM provides:

- 👤 Users
- 👥 Groups
- 🎭 Roles
- 📜 Policies
- 🔑 Access Keys
- 📲 MFA
- 🔒 Password Policy
- 🌐 Identity Federation
- 📊 Credential Reports and Access Advisor

---

# 4. 🧱 IAM Basic Concepts

```text
🔐 IAM
│
├── 👑 Root User
├── 👤 IAM User
├── 👥 IAM Group
├── 🎭 IAM Role
└── 📜 IAM Policy
```

## 4.1 🧩 Main Parts in Simple Words

| Concept        | Simple Meaning                                      |
| -------------- | --------------------------------------------------- |
| 👑 Root User   | The owner of the AWS account (full access)          |
| 👤 IAM User    | A person or application with its own login          |
| 👥 IAM Group   | A collection of users                               |
| 🎭 IAM Role    | A set of permissions that can be assumed temporarily|
| 📜 IAM Policy  | A document that says Allow or Deny                  |

## 4.2 🔗 How They Connect

```text
        📜 Policy
   (Allow / Deny Rules)
            │
   ┌────────┼────────┐
   ▼        ▼        ▼
 👤 User  👥 Group  🎭 Role
```

### 🧠 Remember

> **Policy = Permissions. User, Group and Role = Who gets the permissions.**

---

# 5. 👑 Root User

The **Root User** is created when we first create the AWS account.

It uses the **email address** we used to sign up.

### ⭐ Key Points

- Has **complete access** to everything in the account
- Cannot be restricted by normal IAM policies
- Some tasks can only be done by the root user (like closing the account)

### ⚠️ Important

> **Do not use the root user for daily work.**

### ✅ Root User Best Practices

```text
1. 📲 Enable MFA on the root user
2. 🔒 Use a strong and unique password
3. 🚫 Do not create access keys for the root user
4. 👤 Create an IAM user (or admin user) for daily work
5. 🗄️ Use root only for tasks that need root
```

### 🧠 Simple Meaning

> **Root User = Owner with unlimited power. Keep it locked.**

---

# 6. 👤 IAM User

An **IAM User** is an identity created inside our AWS account for **one person or one application**.

Each user has its own credentials.

### 🔐 User Credentials

```text
👤 IAM User
│
├── 🌐 Console Access
│     └── Username + Password (+ MFA)
│
└── 💻 Programmatic Access
      └── Access Key ID + Secret Access Key
```

### ⭐ Key Points

- A new IAM user has **no permissions by default**
- We must attach policies (directly or through a group)
- One user should be used by **one person** (do not share)

### 🚫 Default Deny

```text
👤 New IAM User
        ↓
❌ No Permissions
        ↓
📜 Attach Policy
        ↓
✅ User Gets Permissions
```

### 🧠 Simple Meaning

> **IAM User = A person or app with its own login in AWS**

---

# 7. 👥 IAM Group

An **IAM Group** is a **collection of IAM users**.

Instead of giving permissions to each user one by one, we give permissions to the group.

### 🏗️ Example

```text
👥 Developers Group  ──► 📜 Developer Policy
   ├── 👤 Rahul
   ├── 👤 Sara
   └── 👤 Amit

👥 Admins Group      ──► 📜 Admin Policy
   └── 👤 Priya
```

### ⭐ Key Points

- A group contains **only users** (a group cannot contain another group)
- A user can be in **more than one group**
- Policies attached to the group apply to **all users in it**
- A group is **not an identity for login** (we cannot sign in as a group)

### 🧠 Simple Meaning

> **IAM Group = Manage permissions for many users together**

---

# 8. 📜 IAM Policy

An **IAM Policy** is a **JSON document** that defines **permissions**.

It tells AWS **who can do what on which resource**.

### 🧱 Important Elements

| Element     | Meaning                                         |
| ----------- | ----------------------------------------------- |
| `Version`   | Policy language version                         |
| `Statement` | The main permission rules                       |
| `Effect`    | `Allow` or `Deny`                               |
| `Action`    | What can be done (example: `s3:GetObject`)      |
| `Resource`  | On which resource (example: a bucket ARN)       |
| `Principal` | Who gets access (used in resource-based policies)|
| `Condition` | Optional extra conditions (like IP address)     |

### 💻 Example IAM Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

### 📖 Understanding It

```text
Effect   → Allow
Action   → Read and Upload objects
Resource → All objects in my-bucket
```

> This policy allows reading and uploading objects in `my-bucket`.

---

## 8.1 🗂️ Types of Policies

```text
📜 IAM Policies
│
├── 🏢 AWS Managed Policy
├── 🛠️ Customer Managed Policy
└── 📎 Inline Policy
```

### 1️⃣ 🏢 AWS Managed Policy

Created and managed by **AWS**.

**Examples:**

```text
AdministratorAccess
AmazonS3ReadOnlyAccess
AmazonEC2FullAccess
```

- Ready to use
- AWS updates them when needed

---

### 2️⃣ 🛠️ Customer Managed Policy

Created and managed by **us**.

- Can be reused by many users, groups and roles
- Gives more exact control

---

### 3️⃣ 📎 Inline Policy

A policy added **directly inside** one user, group or role.

- Belongs to only that one identity
- Deleted when that identity is deleted

### 📊 Comparison

| 🏢 AWS Managed       | 🛠️ Customer Managed       | 📎 Inline                  |
| -------------------- | ------------------------- | -------------------------- |
| Created by AWS       | Created by us             | Created inside one identity|
| Reusable             | Reusable                  | Not reusable               |
| AWS updates it       | We update it              | We update it               |
| Quick to use         | Exact control             | One-to-one permission      |

---

## 8.2 ⚖️ Identity-Based vs Resource-Based Policy

### 👤 Identity-Based Policy

Attached to an **identity** (User, Group, Role).

It says: **"This identity can do these actions."**

### 🪣 Resource-Based Policy

Attached to a **resource** (like an S3 bucket).

It says: **"These identities can access this resource."**

```text
👤 Identity-Based          🪣 Resource-Based
User ──► Policy             Bucket ──► Policy
"What can I do?"            "Who can access me?"
```

### 🧠 Easy Memory

> **Identity-Based = Attached to who. Resource-Based = Attached to what.**

---

# 9. ⚖️ Policy Evaluation Logic

When someone makes a request, AWS checks all policies and decides **Allow or Deny**.

### 📏 Three Simple Rules

```text
1️⃣ By default, everything is DENIED  (Implicit Deny)

2️⃣ An Allow in a policy gives permission

3️⃣ An explicit Deny ALWAYS wins over Allow
```

### 🔄 Decision Flow

```text
📨 Request
    │
    ▼
❓ Is there an explicit Deny?
    │
    ├── Yes ──► ❌ DENY
    │
    └── No
         │
         ▼
   ❓ Is there an Allow?
         │
         ├── Yes ──► ✅ ALLOW
         │
         └── No  ──► ❌ DENY (Default)
```

### 💻 Example

```text
Policy 1 → Allow s3:*  (all S3 actions)
Policy 2 → Deny  s3:DeleteObject

Result:
✅ User can read and upload
❌ User cannot delete (Explicit Deny wins)
```

### 🧠 Remember

> **Explicit Deny > Allow > Default Deny**

---

# 10. 🎭 IAM Role

An **IAM Role** is an identity with **permissions** that can be **assumed (used) by someone or something** who needs it.

A role does **not** have its own password or permanent access keys.

When someone assumes a role, AWS gives them **temporary security credentials**.

### 🎯 Why Do We Need Roles?

Suppose an **EC2 instance** needs to read files from **S3**.

#### ❌ Wrong Way

```text
🖥️ EC2
 └── 🔑 Access Key stored inside the server
        ⚠️ Risky! Keys can leak.
```

#### ✅ Right Way

```text
🖥️ EC2
 └── 🎭 IAM Role attached
        ↓
   🔑 Temporary credentials (given automatically)
        ↓
   🪣 S3 Access
```

### ⭐ Key Points

- Gives **temporary credentials** that expire automatically
- No need to store access keys in code or servers
- Can be assumed by **AWS services, users, or other AWS accounts**
- Credentials are provided through **AWS STS (Security Token Service)**

### 🧩 A Role Has Two Parts

```text
🎭 IAM Role
│
├── 🤝 Trust Policy
│      └── WHO can assume this role?
│
└── 📜 Permissions Policy
       └── WHAT can this role do?
```

### 🤝 Example Trust Policy (EC2 can assume this role)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

### 📖 Understanding It

```text
Principal → EC2 service
Action    → sts:AssumeRole
Meaning   → "EC2 is allowed to use this role"
```

---

## 10.1 🎯 Common Uses of Roles

```text
🎭 Role Use Cases
│
├── 🖥️ EC2 Role         → EC2 accesses S3, RDS, etc.
├── ⚡ Lambda Role       → Lambda accesses DynamoDB, S3, etc.
├── 🌍 Cross-Account     → Access resources in another AWS account
└── 🌐 Federated Access  → External users sign in and get a role
```

### 💡 Instance Profile

An **Instance Profile** is a container used to pass an IAM Role to an EC2 instance.

When we attach a role to EC2 from the console, AWS handles this for us.

### 🧠 Simple Meaning

> **IAM Role = Temporary permissions given to a service or a person**

---

# 11. 📊 IAM User vs Group vs Role

| Feature           | 👤 User                  | 👥 Group              | 🎭 Role                       |
| ----------------- | ------------------------ | --------------------- | ----------------------------- |
| What is it?       | Person or app identity   | Collection of users   | Temporary permission identity |
| Has login?        | Yes (password / keys)    | No                    | No (uses temporary credentials)|
| Credentials       | Long-term                | None                  | Temporary                     |
| Used by           | One person / one app     | Many users together   | AWS services, users, other accounts|
| Main purpose      | Identify a person        | Manage many users     | Give temporary access         |

### 🧠 Easy Memory

```text
👤 User   = Person with an ID card
👥 Group  = Team of people
🎭 Role   = A temporary uniform anyone allowed can wear
```

---

# 12. 🔑 Access Keys

**Access Keys** are used for **programmatic access** to AWS (using AWS CLI, SDK or API).

### 🔐 Access Key Has Two Parts

```text
🔑 Access Key
│
├── 🆔 Access Key ID       (like a username)
└── 🤫 Secret Access Key   (like a password)
```

### ⭐ Key Points

- The **Secret Access Key is shown only once** when created
- A user can have **maximum 2 access keys**
- We can **deactivate**, **rotate** or **delete** keys

### ⚠️ Important

> **Never hard-code access keys in your code or upload them to GitHub.**

> **Never share the Secret Access Key.**

### ✅ Better Options

```text
🖥️ Running on EC2 / Lambda?  → Use an IAM Role
💻 Using CLI on your laptop? → Use IAM Identity Center or short-term credentials if possible
```

### 🧠 Simple Meaning

> **Access Keys = Login credentials for CLI, SDK and API**

---

# 13. 📲 MFA

**MFA = Multi-Factor Authentication**

MFA adds an **extra layer of security** on top of the password.

### 🔐 How It Works

```text
🔒 Password        (Something you KNOW)
        +
📱 MFA Code        (Something you HAVE)
        ↓
✅ Access Granted
```

Even if someone steals the password, they cannot log in without the MFA code.

### 📱 Types of MFA Devices

- 📱 Authenticator app (virtual MFA) on a phone
- 🔑 Hardware security key (like FIDO security keys)
- 🔢 Hardware TOTP token

### ✅ Where to Enable MFA

- 👑 **Root user** (must do)
- 👤 IAM users with console access, especially admins

### 🧠 Simple Meaning

> **MFA = Password + One more proof**

---

# 14. 🔒 Password Policy

A **Password Policy** sets the rules for IAM user passwords.

### ⚙️ Settings We Can Control

- 📏 Minimum password length
- 🔤 Must include uppercase, lowercase, numbers, symbols
- ⏳ Password expiry (force change after some days)
- 🔁 Prevent reusing old passwords

> **Password Policy = Rules for strong passwords**

---

# 15. 🌐 Identity Federation

**Identity Federation** lets users sign in to AWS using an **existing identity** from outside IAM, instead of creating separate IAM users.

### 🏗️ Example

```text
🏢 Company Login (Active Directory / Google / Okta)
                  ↓
        🌐 Federation / SSO
                  ↓
          🎭 IAM Role Permissions
                  ↓
              ☁️ AWS Access
```

### ⭐ Benefits

- 👤 No need to create IAM users for every employee
- 🔑 Users use one login for many apps (Single Sign-On)
- 🛡️ Easier user management

### 💡 AWS IAM Identity Center

**AWS IAM Identity Center** is the AWS service for managing **SSO access** to multiple AWS accounts and applications from one place.

> **Federation = Use outside login to get AWS access**

---

# 16. 🛡️ Permissions Boundary and SCP

These are advanced features that **limit the maximum permissions**.

## 16.1 🚧 Permissions Boundary

A **Permissions Boundary** sets the **maximum permissions** that a user or role can have.

```text
📜 Policy says  → Allow S3, EC2, RDS
🚧 Boundary says → Only S3 and EC2

✅ Final Permissions = S3 and EC2  (Common part only)
```

> **Permissions Boundary = Upper limit of permissions for a user/role**

---

## 16.2 🏢 SCP (Service Control Policy)

An **SCP** is used in **AWS Organizations** to set permission limits for **whole AWS accounts**.

```text
🏢 AWS Organization
│
├── 🛡️ SCP: Deny use of certain services
│
├── ☁️ Account A  (affected by SCP)
└── ☁️ Account B  (affected by SCP)
```

### ⚠️ Important

> An SCP **does not give permissions**. It only **limits** what permissions can be used.

> **SCP = Guardrails for AWS accounts**

---

# 17. 📊 IAM Monitoring and Reports

IAM gives tools to **review and audit** access.

```text
📊 IAM Reports
│
├── 📄 Credential Report
├── 🔎 Access Advisor
└── 🧭 IAM Access Analyzer
```

## 17.1 📄 Credential Report

A report listing **all IAM users** and the status of their credentials (passwords, access keys, MFA, last used).

## 17.2 🔎 Access Advisor

Shows **which services a user or role can access** and **when they last used them**.

Helps us remove unused permissions.

## 17.3 🧭 IAM Access Analyzer

Helps find **resources shared with outside accounts or the public**, and helps review permissions.

## 17.4 🕵️ AWS CloudTrail (Related Service)

**CloudTrail** records **API calls and actions** made in the account (who did what and when).

> **IAM = Who can do it. CloudTrail = Who actually did it.**

---

# 18. ✅ IAM Best Practices

```text
✅ IAM Best Practices
│
├── 1️⃣ 🔒 Lock away the root user
├── 2️⃣ 📲 Enable MFA
├── 3️⃣ 👤 Create individual IAM users (no sharing)
├── 4️⃣ 👥 Use groups to manage permissions
├── 5️⃣ 🎯 Give least privilege
├── 6️⃣ 🎭 Use roles for AWS services (not access keys)
├── 7️⃣ 🔄 Rotate credentials regularly
├── 8️⃣ 🗑️ Remove unused users, keys and permissions
└── 9️⃣ 📊 Monitor using CloudTrail and reports
```

## 🎯 Least Privilege

> **Give only the permissions that are needed, nothing more.**

### 💻 Example

```text
❌ Bad  → Give AdministratorAccess to a developer who only reads S3
✅ Good → Give only S3 read permission on the required bucket
```

---

# 19. 🏗️ Real Example: EC2 Accessing S3 Using a Role

## 🎯 Requirement

An application running on **EC2** needs to **read files from an S3 bucket**, without storing access keys on the server.

## 🏗️ Architecture

```text
┌──────────────┐        ┌──────────────┐        ┌──────────────┐
│  🖥️ EC2       │        │  🎭 IAM Role  │        │  🪣 S3 Bucket │
│  Application │ ─────► │  (Temporary  │ ─────► │  my-bucket   │
│              │ assumes│  credentials)│ access │              │
└──────────────┘        └──────────────┘        └──────────────┘
```

## 🪜 Steps to Build It

```text
1. Go to IAM → Roles → Create Role
2. Select trusted entity → AWS Service → EC2
3. Attach permission policy (for example: AmazonS3ReadOnlyAccess)
4. Give the role a name (example: EC2-S3-ReadRole)
5. Launch EC2 → Attach the IAM Role to the instance
6. Connect to EC2 and test: aws s3 ls
7. ✅ EC2 can read S3 without any access keys
```

## ✅ Why This Is Better

| ❌ Using Access Keys on EC2   | ✅ Using IAM Role               |
| ----------------------------- | ------------------------------- |
| Keys stored on server         | No keys stored                  |
| Keys can leak                 | Credentials are temporary       |
| Manual rotation needed        | Automatic rotation              |
| Risky                         | Secure and recommended          |

---

# 📌🧠 IAM Quick Revision

```text
🔐 IAM
│
├── 🧱 Identities
│   ├── 👑 Root User
│   ├── 👤 IAM User
│   ├── 👥 IAM Group
│   └── 🎭 IAM Role
│
├── 📜 Policies
│   ├── 🏢 AWS Managed
│   ├── 🛠️ Customer Managed
│   ├── 📎 Inline
│   ├── 👤 Identity-Based
│   └── 🪣 Resource-Based
│
├── 🔑 Credentials
│   ├── 🔒 Password
│   ├── 🔑 Access Keys
│   └── 📲 MFA
│
├── 🌐 Access Types
│   ├── 🎭 Roles (Temporary)
│   └── 🌐 Federation / SSO
│
├── 🛡️ Limits
│   ├── 🚧 Permissions Boundary
│   └── 🏢 SCP
│
└── 📊 Monitoring
    ├── 📄 Credential Report
    ├── 🔎 Access Advisor
    └── 🕵️ CloudTrail
```

---

# 🧠⚡ IAM One-Line Memory

| Concept                    | Easy Memory                                      |
| -------------------------- | ------------------------------------------------ |
| 🔐 **IAM**                 | Controls Who Can Do What in AWS                  |
| 👑 **Root User**           | Owner with Unlimited Power (Keep Locked)         |
| 👤 **IAM User**            | Person or App with Own Login                     |
| 👥 **IAM Group**           | Collection of Users                              |
| 🎭 **IAM Role**            | Temporary Permissions for Services or People     |
| 📜 **IAM Policy**          | JSON Document of Allow / Deny Rules              |
| 🏢 **AWS Managed Policy**  | Policy Created by AWS                            |
| 🛠️ **Customer Managed**    | Policy Created by Us (Reusable)                  |
| 📎 **Inline Policy**       | Policy Inside One Identity Only                  |
| 🤝 **Trust Policy**        | Who Can Assume the Role                          |
| 🔑 **Access Keys**         | Credentials for CLI, SDK and API                 |
| 📲 **MFA**                 | Password + One More Proof                        |
| 🌐 **Federation**          | Use Outside Login to Access AWS                  |
| 🚧 **Permissions Boundary**| Upper Limit for a User or Role                   |
| 🏢 **SCP**                 | Guardrails for Whole AWS Accounts                |
| 🎯 **Least Privilege**     | Give Only What Is Needed                         |

---

# 🗺️ IAM Learning Map

```text
                          🔐 AWS IAM
                               │
      ┌────────────────────────┼────────────────────────┐
      │                        │                        │
      ▼                        ▼                        ▼
  IDENTITIES               PERMISSIONS              CREDENTIALS
      │                        │                        │
      ├── Root User            ├── Policies             ├── Password
      ├── IAM User             │    ├── AWS Managed     ├── Access Keys
      ├── IAM Group            │    ├── Customer Mgd    ├── MFA
      └── IAM Role             │    └── Inline          └── Temporary (STS)
                               └── Policy Evaluation
      │
      ▼
  EXTENDED ACCESS
      │
      ├── Roles (EC2, Lambda, Cross-Account)
      └── Federation / SSO
      │
      ▼
   LIMITS
      │
      ├── Permissions Boundary
      └── SCP
      │
      ▼
   MONITORING
      │
      ├── Credential Report
      ├── Access Advisor
      ├── Access Analyzer
      └── CloudTrail
```

---

# ⭐ Final Memory

```text
IAM
 │
 ├── What is it?
 │      └── Controls Who Can Do What in AWS
 │
 ├── Who is the owner?
 │      └── Root User (Lock it with MFA)
 │
 ├── Who is a person or app?
 │      └── IAM User
 │
 ├── How to manage many users?
 │      └── IAM Group
 │
 ├── How to give temporary access?
 │      └── IAM Role
 │
 ├── Where are permissions written?
 │      └── IAM Policy (JSON)
 │
 ├── What wins in a conflict?
 │      └── Explicit Deny
 │
 ├── How to secure login?
 │      └── MFA
 │
 ├── How should EC2 access S3?
 │      └── IAM Role (not Access Keys)
 │
 ├── How much permission to give?
 │      └── Least Privilege
 │
 └── How to limit permissions?
        └── Permissions Boundary / SCP
```

---

<p align="center">

## 🔐 IAM — The Security Foundation of AWS

**Learn → Practice → Build → Deploy → Automate**

</p>
