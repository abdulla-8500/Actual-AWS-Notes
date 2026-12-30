# ☁️🚀 Terraform in DevOps

<p align="center">

**Infrastructure as Code (IaC) with Terraform**

![**Terraform**](https://img.shields.io/badge/**Terraform**-IaC-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![**HashiCorp**](https://img.shields.io/badge/**HashiCorp**-**Terraform**-844FBA?style=for-the-badge&logo=hashicorp&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?style=for-the-badge&logo=amazon-aws&logoColor=white)
![DevOps](https://img.shields.io/badge/DevOps-Learning-2496ED?style=for-the-badge)

</p>

> **🎯 Goal:** Learn Terraform from basics to practical AWS usage and DevOps interviews.
>
> **🧠 Memory Rule:** `Terraform = Infrastructure as Code (IaC)`

---

## 📚 Table of Contents

- [1. What is Terraform?](#1-what-is-terraform)
- [2. Why Do We Use Terraform?](#2-why-do-we-use-terraform)
- [3. What is Infrastructure as Code
(IaC)?](#3-what-is-infrastructure-as-code-iac)
- [4. What Does Terraform Do?](#4-what-does-terraform-do)
- [5. How Terraform Works](#5-how-terraform-works)
- [6. What is HCL?](#6-what-is-hcl)
- [7. Terraform Configuration Files](#7-terraform-configuration-files)
- [8. Terraform Provider](#8-terraform-provider)
- [9. Terraform Resource](#9-terraform-resource)
- [10. Terraform Variable](#10-terraform-variable)
- [11. Terraform Output](#11-terraform-output)
- [12. Terraform State](#12-terraform-state)
- [13. Terraform Remote State](#13-terraform-remote-state)
- [14. Terraform Backend](#14-terraform-backend)
- [15. State Locking](#15-state-locking)
- [16. Terraform State Commands](#16-terraform-state-commands)
- [17. Terraform Data Source](#17-terraform-data-source)
- [18. Terraform Module](#18-terraform-module)
- [19. Terraform Registry](#19-terraform-registry)
- [20. Terraform Functions](#20-terraform-functions)
- [21. Conditional Expressions](#21-conditional-expressions)
- [22. Terraform count](#22-terraform-count)
- [23. Terraform for_each](#23-terraform-for_each)
- [24. Terraform Dependency](#24-terraform-dependency)
- [25. depends_on](#25-depends_on)
- [26. Terraform Idempotency](#26-terraform-idempotency)
- [27. Terraform Drift](#27-terraform-drift)
- [28. Terraform Locals](#28-terraform-locals)
- [29. Terraform Lifecycle Rules](#29-terraform-lifecycle-rules)
- [30. Terraform Dynamic Block](#30-terraform-dynamic-block)
- [31. Terraform Workspace](#31-terraform-workspace)
- [32. Terraform Import](#32-terraform-import)
- [33. Terraform Provisioner](#33-terraform-provisioner)
- [34. Terraform with AWS](#34-terraform-with-aws)
- [35. Terraform with Git/GitHub](#35-terraform-with-gitgithub)
- [36. Terraform with Jenkins](#36-terraform-with-jenkins)
- [37. Terraform with Docker](#37-terraform-with-docker)
- [38. Terraform with Kubernetes](#38-terraform-with-kubernetes)
- [39. Important Terraform Commands](#39-important-terraform-commands)
- [40. Basic Terraform Practical — Create
EC2](#40-basic-terraform-practical--create-ec2)
- [41. Real-World DevOps Example](#41-real-world-devops-example)
- [42. Terraform vs AWS Console](#42-terraform-vs-aws-console)
- [43. Terraform vs Ansible](#43-terraform-vs-ansible)
- [44. Terraform vs Jenkins](#44-terraform-vs-jenkins)
- [45. Terraform vs CloudFormation](#45-terraform-vs-cloudformation)
- [46. Important Interview Questions](#46-important-interview-questions)
- [47. 30–60 Second Interview
Explanation](#47-3060-second-interview-explanation)
- [48. Quick Revision](#48-quick-revision)

---

## 1. What is Terraform?

### 🔹 Technical Definition

**Terraform** is an open-source **Infrastructure as Code
(IaC)** tool created by **HashiCorp**.

It is used to:

- 🏗️ **Create infrastructure**
- 🔄 **Modify infrastructure**
- 🛠️ **Manage infrastructure**
- 🗑️ **Delete infrastructure**

**using configuration files.**

Terraform is commonly used with cloud platforms such as:

- ☁️ **AWS**
- ☁️ **Azure**
- ☁️ **Google Cloud**

Terraform can manage resources such as:

- **EC2**
- **VPC**
- **Subnet**
- **Security Group**
- **S3**
- **RDS**
- **Load Balancer**

### 💡 Simple Meaning

**Terraform lets us create and manage infrastructure using
code instead of creating everything manually from the cloud
console.**

### 🧪 Example

Instead of manually creating an EC2 instance from the **AWS
Console**, we can write **Terraform** code:

```text
Terraform Code
      ↓
Terraform
      ↓
AWS
      ↓
EC2 Instance
```

---
## 2. Why Do We Use Terraform?


### ❌ Without Terraform


### 🖥️ AWS Console

```text
   ↓
```

Manually create EC2
```text
   ↓
```

Manually create VPC
```text
   ↓
```

Manually create Security Group
```text
   ↓
```

Manually create S3

This can take time and can cause configuration mistakes.

### ✅ With Terraform


**Terraform** Code
```text
      ↓
```

**Terraform**
```text
      ↓
```

AWS Infrastructure

### 🚀 Main Benefits of Terraform


**1. Automation**


**Terraform** reduces manual infrastructure work.

**2. Repeatability**


The same **Terraform** configuration can be used again.

**3. Consistency**


The infrastructure can be created using the same configuration
each time.

**4. Version Control**


**Terraform** code can be stored in **Git**/**GitHub**.

**Terraform** Code
```text
      ↓
```

**Git**
```text
      ↓
```

**GitHub**

We can track changes made to infrastructure code.

**5. Easy Management**


Instead of manually managing many resources, we can manage
them through code.

**6. Multi-Cloud Support**


**Terraform** can work with different platforms using
providers.

---



### Advantages of Terraform

**1. Infrastructure as Code**


Infrastructure is defined using code.

**2. Automation**


Reduces manual infrastructure creation.

**3. Repeatable**


The same configuration can be used again.

**4. Version Control**


**Terraform** files can be stored in **Git**.

**5. Multi-Cloud**


**Terraform** supports many providers and platforms.

**6. Plan Before Apply**


We can preview changes before making them.

**7. Reusable**


Modules and variables make configurations reusable.

---

### Disadvantages of Terraform

**1. State Management**


**Terraform** state must be managed carefully, especially in
teams.

**2. Learning Curve**


Beginners need to understand **HCL**, providers, resources,
state, and modules.

**3. Manual Changes Can Cause Drift**


Changing infrastructure directly outside **Terraform** can
create differences.

**4. Provider Differences**


Different cloud providers have different resource types and
configurations.

**5. Sensitive Data**


**State** files may contain sensitive information, so they
must be protected.

---

---

## 3. What is Infrastructure as Code (IaC)?


**Infrastructure as Code** means managing infrastructure using
code or configuration files instead of manually creating
resources.

### 💡 Simple Meaning


Instead of clicking:

**AWS Console** → EC2 → Create Instance

We write:

**Terraform** Code → terraform apply → EC2 Created

Example:

### 🖱️ Traditional

**AWS Console** → Create EC2 manually

### 💻 IaC

**Terraform** Code → Create EC2 automatically

Simple Meaning

```text
IaC = Infrastructure managed using code.

```

**Terraform** is an IaC tool.

---

## 4. What Does Terraform Do?

Terraform is used to **create, manage, modify, and delete
infrastructure** using configuration files.

Terraform provides features such as:

- Configuration files
- Automation
- Resource management
- Dependency management
- State management
- Planning before applying changes
- Reusable configurations
- Modules
- Provider integrations

### What Terraform Can Do

- **Create** infrastructure
- **Modify** existing infrastructure
- **Delete** infrastructure
- **Manage** existing infrastructure
- **Track** infrastructure using Terraform State
- **Show** what changes will happen before applying them

For example, Terraform can manage:

EC2

VPC

Subnet

Security Group

S3

RDS

Load Balancer

So, Terraform helps us **manage infrastructure using code
instead of doing everything manually.**

---

## 5. How Terraform Works


**Terraform** has a basic workflow:

Write **Terraform** Code
```text
        ↓
terraform init
        ↓
terraform validate
        ↓
terraform plan
        ↓
terraform apply
        ↓
```

Infrastructure

And when we want to remove managed infrastructure:

```text
terraform destroy
        ↓
```

Infrastructure Removed

The core workflow in the reference notes is init → plan →
apply, with destroy for removal.

### 1️⃣ Step 1 — Write Terraform Code


We create **Terraform** configuration files.

Common file:

main.tf

Example:

```text
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"
}

```

This tells **Terraform** about an AWS EC2 resource.

### 2️⃣ Step 2 — `terraform init`


Command:

```text
terraform init
```

What does it do?

It initializes the **Terraform** working directory.

It also downloads the required providers and prepares the
project for **Terraform** operations.

### 🧠 Remember


```text
init = Initialize the Terraform project

```

### 3️⃣ Step 3 — `terraform validate`


Command:

```text
terraform validate

```

It checks whether the **Terraform** configuration is valid.

### 🧠 Remember


```text
validate = Check Terraform code

```

### 4️⃣ Step 4 — `terraform plan`


Command:

```text
terraform plan

```

**Terraform** shows what changes it plans to make.

For example:

**+** Create EC2

**+** Create Security Group

**~** Change **Resource**

**-** Destroy **Resource**

Important symbols:

**+**  Create

**~**  Change

**-**  Destroy

### 🧠 Remember


```text
Plan = Preview the changes

```

### 5️⃣ Step 5 — `terraform apply`


Command:

```text
terraform apply

```

This applies the configuration and creates or changes the
infrastructure.

**Terraform** Code
```text
      ↓
terraform apply
      ↓
```

AWS
```text
      ↓
```

EC2 Created
### 🧠 Remember


```text
Apply = Make the changes

```

### 6️⃣ Step 6 — `terraform destroy`


Command:

```text
terraform destroy

```

It removes infrastructure managed by **Terraform**.

### 🧠 Remember


```text
Destroy = Remove managed infrastructure

```

---

## 6. What is HCL?

### 🔹 Definition


**HCL** stands for **HashiCorp** Configuration Language.

**Terraform** uses **HCL** to define infrastructure.

### 🧪 Example

```text
resource "aws_instance" "web" {
  instance_type = "t2.micro"
}

```

Here we are writing **Terraform** configuration using **HCL**.

Simple Meaning

```text
HCL = Language used to write Terraform configuration.

```

---

## 7. Terraform Configuration Files


**Terraform** configuration files contain the code that
describes our infrastructure.

**Terraform** files normally use:

.tf

extension.

Example:

main.tf

**Terraform** configuration is generally written using **HCL**
— **HashiCorp** Configuration Language.

A basic project can look like:

```text
terraform-project/
│
├── main.tf
├── variables.tf
├── outputs.tf
└── terraform.tfvars

```

---

"main.tf"

Contains the main infrastructure configuration.

"variables.tf"

Contains variable definitions.

"outputs.tf"

Contains output definitions.

"terraform.tfvars"

Contains variable values.

"terraform.tfstate"

Contains **Terraform** state information.

".terraform/"

Directory created by **Terraform** during initialization and
used for **Terraform**-related working data.

---

---

## 8. Terraform Provider


### 🔹 Definition


A **Provider** is a plugin that allows **Terraform** to
communicate with a external platform.

### 💡 Simple Meaning


```text
Provider = Connection between Terraform and the platform.

```

### 📚 Examples


- AWS **Provider**
- Azure **Provider**
- Google Cloud **Provider**
- **Kubernetes** **Provider**
- **GitHub** **Provider**

Example:

**Terraform**
```text
    ↓
```

AWS **Provider**
```text
    ↓
```

AWS API
```text
    ↓
```

AWS Resources

Simple Meaning

**Provider** connects **Terraform** to the platform we want to
manage.

### ❓ Why do we need a Provider?


**Terraform** itself doesn't know how to create an AWS EC2 or
Azure VM directly.

The provider gives **Terraform** the required connection and
resource definitions for that platform.

---

## 9. Terraform Resource


A **Resource** represents an infrastructure component that
**Terraform** creates or manages.

Such as:

- EC2 instance
- S3 bucket
- VPC
- Security Group
- RDS database

Example:

```text
resource "aws_instance" "web" {
  instance_type = "t2.micro"
}

```

Here:

- "aws_instance" → **Resource** type
- "web" → **Resource** name

### 💡 Simple Meaning


```text
Resource = Infrastructure we want Terraform to create/manage.

```

---

## 10. Terraform Variable


A variable is used to store a value that we can change later.

A **Variable** allows us to pass values into **Terraform**
configurations instead of hardcoding them.

Example:

```text
variable "instance_type" {
  default = "t2.micro"
}

```

Then:

```text
instance_type = var.instance_type

```

### ❓ Why use variables?


They make **Terraform** code:

- Reusable
- Flexible
- Easier to maintain

### 🛠️ How to Use a Variable?


We use:

var.variable_name

Example:

var.instance_type

Complete example:

variables.tf

```text
variable "instance_type" {
  type    = string
  default = "t2.micro"
}

```

main.tf

```text
resource "aws_instance" "web" {
  ami           = "ami-xxxxxxxx"
  instance_type = var.instance_type
}

```

**Terraform** gets the value from the variable.

```text
terraform.tfvars

terraform.tfvars is used to provide values to variables.

```

Example:

variables.tf

```text
variable "instance_type" {
  type = string
}
```

terraform.tfvars

```text
instance_type = "t2.micro"
```

main.tf
```text
resource "aws_instance" "web" {
  instance_type = var.instance_type
}

```

---

## 11. Terraform Output


An **Output** displays useful information after **Terraform**
creates infrastructure.

Example:

```text
output "instance_ip" {
  value = aws_instance.web.public_ip
}

```

After applying **Terraform**, it can show the EC2 public IP.

Simple Meaning

```text
Output = Information Terraform gives us after execution.

```

---

## 12. Terraform State


**Terraform State** is a file used by Terraform to store
information about the infrastructure resources it manages.

**Terraform** use this file to keep track of the
infrastructure it manages.

It helps to compare the current infrastructure with the
**Terraform configuration**.

The default state file is:

```text
terraform.tfstate

```

It helps **Terraform** understand:

- What resources it manages
- Current resource information
- What has changed
- What needs to be created, updated, or destroyed

### 🧪 Simple Example


**Terraform** Code
```text
      ↓
```

**State** File
```text
      ↓
```

Real Infrastructure

**Terraform** compares the configuration and state to
determine required changes.

### 📌 Terraform State Commands


List resources

```text
terraform state list

```

Shows resources tracked in state.

Show resource

```text
terraform state show aws_instance.web

```

Shows information about a specific resource in state.

Move resource

```text
terraform state mv

```

Moves a resource from one state address to another.

Remove resource from state

```text
terraform state rm

```

Removes a resource from **Terraform** state without
necessarily destroying the real infrastructure.

---

## 13. Terraform Remote State

**Remote State** means storing the Terraform state file in a
remote location instead of keeping it only on the local
machine.

For example, Terraform state can be stored in an **S3
bucket**.

### Why Do We Use Remote State?

- Team members can access the same state
- State can be stored centrally
- It is useful for team workflows
- It helps avoid keeping the only state copy on one developer machine

### Simple Flow

```text
Terraform
    ↓
Remote Backend
    ↓
S3
    ↓
terraform.tfstate
```

**Simple Definition:** Remote State stores Terraform state in
a shared remote location.

---

## 14. Terraform Backend


A **Backend** determines where **Terraform** stores its state
data.

By default, **Terraform** uses local state.

**Terraform** state can be stored remotely in an S3 bucket.

Remote state is useful when multiple team members work on the
same infrastructure.

Example:

Developer 1
```text
     \
      → Terraform → Remote State
     /
```

Developer 2

**Terraform** **Backend** = Place where **Terraform** stores
the terraform.tfstate file.

---

## 15. State Locking

**State Locking** prevents multiple Terraform operations from
modifying the same state at the same time.

### Why Do We Use State Locking?

Imagine two team members run `terraform apply` at the same
time.

Both operations may try to change the same state.

State locking helps prevent conflicting changes.

### Simple Example

```text
Developer A
     ↓
terraform apply
     ↓
State Locked

Developer B
     ↓
terraform apply
     ↓
Waits until the state is available
```

**Simple Definition:** State locking prevents conflicting
Terraform operations on the same state.

---

## 16. Terraform State Commands

Terraform provides commands to inspect and manage the
resources tracked in state.

### Common Commands

```bash
terraform state list
terraform state show <resource>
terraform state mv <source> <destination>
terraform state rm <resource>
```

### terraform state list

Lists resources currently tracked in Terraform state.

### terraform state show

Shows information about a resource stored in state.

### terraform state mv

Moves a resource from one Terraform state address to another.

### terraform state rm

Removes a resource from Terraform state without directly
destroying the real infrastructure.

---

## 17. Terraform Data Source


A **Data Source** allows **Terraform** to read information
about existing infrastructure or external data without
creating that resource through the data block.

### 💡 Simple Definition


**Data Source** = Reads existing information of resource.

### 🔄 Resource vs Data Source

### 📦 Resource

```text
   ↓
```

Create / Manage **Resource**

### 🔎 Data Source

```text
   ↓
```

Read Existing Information
### 🧪 Example


Suppose an AMI already exists in AWS.

**Terraform** can read information about it using a data
source.

```text
data "aws_ami" "amazon_linux" {
  most_recent = true

  owners = ["amazon"]

  filter {
    name   = "name"
    values = ["al2023-ami-*"]
  }
}

```

Then:

```text
resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t2.micro"
}

```

### 🧠 Remember

**Resource**    → Create/Manage
**Data Source** → Read

---

## 18. Terraform Module


A **Module** is a reusable collection of **Terraform**
configuration files.

Instead of writing the same infrastructure code again and
again, we can create a module and reuse it.

A module can receive values through variables.

Example:

**Module**
```text
   ↓
```

VPC Configuration
```text
   ↓
```

Reuse in Multiple Projects

Simple Meaning

```text
Module = Reusable Terraform code.

```

---

## 19. Terraform Registry


**Terraform** Registry is a place where **Terraform** users
can find, share, and reuse **Terraform modules**,
**providers**, and **configurations**.

### 📚 Examples


AWS modules

**Kubernetes** modules

VPC modules

Networking modules

Instead of writing everything from scratch, we can use
existing modules when needed.

---

## 20. Terraform Functions


**Terraform** provides built-in functions for manipulating
values.

### 📚 Examples


lookup()

length()

join()

split()

merge()

concat()

contains()

replace()


Example:

```text
locals {
  name = join("-", ["web", "server", "01"])
}

```

Result:

web-server-01

---

## 21. Conditional Expressions


Conditional expressions allow **Terraform** to select a value
based on a condition.

Syntax:

condition ? true_value : false_value

Example:

```text
instance_type = var.environment == "prod" ? "t3.medium" : "t2.micro"

```

Meaning:

If production → t3.medium
Otherwise     → t2.micro

---

## 22. Terraform count


**count** is a meta-argument used to create multiple instances
of a resource.

Example:

```text
resource "aws_instance" "web" {
  count         = 3
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"
}

```

This creates:

aws_instance.web[0]

aws_instance.web[1]

aws_instance.web[2]

Simple Meaning

```text
count = Same resource ko multiple times create karna.

```

---

## 23. Terraform for_each


**for_each** is used to create multiple resource instances
using a map or set.

Example:

```text
variable "instances" {
  default = {
    web = "t2.micro"
    app = "t3.micro"
  }
}

```

**Resource**:

```text
resource "aws_instance" "server" {
  for_each = var.instances

  ami           = "ami-xxxxxxxx"
  instance_type = each.value
}

```

Resources can be referenced using keys:

aws_instance.server["web"]
aws_instance.server["app"]

### 🔢 count vs for_each


**count**
```text
  ↓
```

Index-based

**for_each**
```text
  ↓
```

Key-based

**for_each** is useful when resources have meaningful unique
keys.

---

## 24. Terraform Dependency


**Terraform** understands resource dependencies and creates
resources in the correct order.

Example:

VPC
```text
 ↓
```

Subnet
```text
 ↓
```

EC2

The EC2 instance needs the required network resources first.

**Terraform** can use these dependencies to create resources
in the correct order.

---

## 25. depends_on

`depends_on` is used to explicitly tell Terraform that one
resource or module depends on another resource or module.

Normally, Terraform automatically understands dependencies
when one resource uses another resource's attributes.

Use `depends_on` when the dependency is not clear from the
configuration.

### Example

```hcl
resource "aws_instance" "server" {
  ami           = "ami-xxxxxxxx"
  instance_type = "t2.micro"

  depends_on = [aws_iam_role.example]
}
```

Here, Terraform creates the IAM role before creating the EC2
instance.

**Simple Definition:** `depends_on` explicitly defines a
resource dependency.

---

## 26. Terraform Idempotency


**Terraform** is designed to make infrastructure match the
desired configuration.

If the infrastructure already matches the configuration,
running **Terraform** again should normally result in no
unnecessary changes.

Example:

**Terraform** Apply
```text
      ↓
```

Infrastructure Created

Run Again
```text
      ↓
```

No Changes Needed

Simple Meaning

Same configuration → No unnecessary changes.

---

## 27. Terraform Drift


**Drift** happens when the real infrastructure is changed
outside **Terraform** and no longer matches the **Terraform**
configuration/state.

Example:

**Terraform**
```text
   ↓
```

Creates EC2
```text
   ↓
```

Someone manually changes it in AWS
```text
   ↓
```

Infrastructure ≠ **Terraform** Configuration

**Terraform** can detect differences during planning.

---

## 28. Terraform Locals

**Locals** are named values used to simplify and reuse
expressions inside a Terraform module.

### Example

```hcl
locals {
  environment = "dev"
}
```

We can use the local value with:

```hcl
local.environment
```

### Why Do We Use Locals?

- To avoid repeating the same expression
- To make configuration easier to read
- To reuse calculated or fixed values

**Simple Definition:** Locals are reusable named values inside
Terraform configuration.

---

## 29. Terraform Lifecycle Rules

**Lifecycle rules** control how Terraform creates, updates,
replaces, or destroys resources.

### Common Lifecycle Rules

#### create_before_destroy

Creates the new resource before destroying the old resource.

```hcl
lifecycle {
  create_before_destroy = true
}
```

#### prevent_destroy

Prevents Terraform from destroying a resource.

```hcl
lifecycle {
  prevent_destroy = true
}
```

#### ignore_changes

Tells Terraform to ignore changes to selected resource
attributes.

```hcl
lifecycle {
  ignore_changes = [tags]
}
```

**Simple Definition:** Lifecycle rules control how Terraform
handles resource changes and deletion.

---

## 30. Terraform Dynamic Block

A **dynamic block** is used to generate repeated nested
configuration blocks dynamically.

It is useful when the number of nested blocks depends on a
variable, list, or map.

### Simple Definition

**A dynamic block creates repeated nested blocks from dynamic
values.**

---

## 31. Terraform Workspace

A **Terraform Workspace** provides a separate state instance
for the same Terraform configuration.

For example, we can have separate workspaces such as:

```text
dev
test
prod
```

Each workspace has its own state.

### Simple Definition

**A workspace allows the same Terraform configuration to use
separate state instances.**

---

## 32. Terraform Import

**Terraform Import** is used to bring an existing
infrastructure resource under Terraform management.

For example, if an EC2 instance was created manually in AWS,
we can associate it with a Terraform resource address using
import.

### Example

```bash
terraform import aws_instance.server i-1234567890abcdef0
```

Import updates Terraform state so Terraform knows about the
existing resource.

**Important:** Import does not automatically write the
complete Terraform configuration for the resource.

We still need the appropriate Terraform configuration.

### Simple Definition

**Terraform import associates an existing resource with
Terraform state so Terraform can manage it.**

---

## 33. Terraform Provisioner

A **Provisioner** runs a command or action on a local or
remote machine during resource provisioning.

### Types of Provisioners

- **local-exec** → runs a command on the local machine
- **remote-exec** → runs commands on a remote machine
- **file** → copies files to a remote machine

### Example

```hcl
provisioner "local-exec" {
  command = "echo EC2 created"
}
```

### Important

Provisioners should generally be used only when a better
purpose-built solution is not available.

**Simple Definition:** A provisioner runs a command or action
during resource provisioning.

---

## 34. Terraform with AWS


**Terraform** can manage many AWS services.

### 📚 Examples


EC2

VPC

Subnet

Route Table

Internet Gateway

NAT Gateway

Security Group

S3

IAM

RDS

EFS

Load Balancer

Auto Scaling

Route 53

CloudWatch

Example:

**Terraform**
```text
    ↓
```

AWS **Provider**
```text
    ↓
```

AWS
```text
 ┌──┼────┬──────┐
 ↓  ↓    ↓      ↓
```

EC2 VPC   S3    RDS

---

## 35. Terraform with Git/GitHub


**Terraform** files can be stored in **Git**/**GitHub**.

Example:

**Terraform** Code
```text
      ↓
```

**Git**
```text
      ↓
```

**GitHub**
```text
      ↓
```

Version History

This allows teams to:

- Track changes
- Review code
- Collaborate
- Roll back code changes

---

## 36. Terraform with Jenkins


**Terraform** can be integrated with **Jenkins** to automate
infrastructure deployment.

Example:

Developer
```text
    ↓
```

**GitHub**
```text
    ↓
```

### 🔧 Jenkins

```text
    ↓
```

**Terraform** Init
```text
    ↓
```

**Terraform** Plan
```text
    ↓
```

**Terraform** Apply
```text
    ↓
```

AWS Infrastructure

### ⚠️ Important


**Jenkins** → Automates the pipeline

**Terraform** → Creates/manages infrastructure

---

## 37. Terraform with Docker


**Terraform** can manage some **Docker** resources through a
**Docker** provider.

In DevOps, **Terraform** is more commonly used for
infrastructure provisioning, while **Docker** is used for
containerizing applications.

---

## 38. Terraform with Kubernetes


**Terraform** can also manage **Kubernetes** resources using
the **Kubernetes** provider.

Example:

**Terraform**
```text
    ↓
```

**Kubernetes** **Provider**
```text
    ↓
```

### ☸️ Kubernetes

```text
    ↓
```

Resources

---

## 39. Important Terraform Commands


Initialize

```text
terraform init

```

Purpose: Initializes the **Terraform** working directory and
downloads required providers.

Validate

```text
terraform validate

```

Purpose: Checks whether the **Terraform** configuration is
valid.

Format

```text
terraform fmt

```

Purpose: Formats **Terraform** configuration files.

Plan

```text
terraform plan

```

Purpose: Shows planned infrastructure changes.

Apply

```text
terraform apply

```

Purpose: Creates or updates infrastructure.

Destroy

```text
terraform destroy

```

Purpose: Removes infrastructure managed by **Terraform**.

Show **State**

```text
terraform show

```

Purpose: Displays information about the current **Terraform**
state.

---

## 40. Basic Terraform Practical — Create EC2


### 🎯 Goal


Create an EC2 instance using **Terraform**.

### 1️⃣ Step 1 — Install Terraform


Install **Terraform** on your Linux machine.

### 2️⃣ Step 2 — Create a Directory


```text
mkdir terraform-ec2
cd terraform-ec2

```

### 3️⃣ Step 3 — Create `main.tf`


Example:

```text
provider "aws" {
  region = "ap-south-1"
}

resource "aws_instance" "web" {
  ami           = "YOUR_AMI_ID"
  instance_type = "t2.micro"
}

```

Replace the AMI ID with a valid AMI for the selected AWS
region.

### 4️⃣ Step 4 — Initialize


```text
terraform init

```

### 5️⃣ Step 5 — Validate


```text
terraform validate

```

### 6️⃣ Step 6 — Plan


```text
terraform plan

```

Check what **Terraform** plans to create.

### 7️⃣ Step 7 — Apply


```text
terraform apply

```

Confirm when **Terraform** asks.

### ✅ Result


**Terraform** creates the EC2 instance in AWS.

### 8️⃣ Step 8 — Destroy


When the practical is finished:

```text
terraform destroy

```

This removes the EC2 resource managed by **Terraform**.

---

## 41. Real-World DevOps Example


Suppose a company needs the same infrastructure for:

- Development
- Testing
- Production

Creating everything manually can take a lot of time.

**Terraform** can define the infrastructure as code.

**Terraform** Code
```text
      ↓
        ┌──────────────┐
        ↓              ↓
      Dev             Test
        ↓              ↓
   AWS Resources   AWS Resources
        │              │
        └──────┬───────┘
               ↓
          Production

```

The same **Terraform** approach can be reused with different
configurations.

---

## 42. Terraform vs AWS Console


| **AWS Console** | **Terraform** |
|---|---|
| **Manual** | Code-based |
| **Harder to repeat** | Easy to repeat |
| **More manual work** | Automated |
| **Difficult to track changes** | Can use Git |
| **Good for quick/manual tasks** | Good for repeatable infrastructure |

### 🧠 Remember


**AWS Console** → Manual Infrastructure

**Terraform** → **Infrastructure as Code**

---

## 43. Terraform vs Ansible


### 🟣 Terraform


- **Mainly used to provision and manage infrastructure.**

Example:

Create EC2
Create VPC
Create RDS

### ⚙️ Ansible


- **Mainly used to configure and manage systems after they exist.**

Example:

Install Apache
Configure application
Copy files
Start service

### ⚡ Easy Difference


**Terraform** → Create Infrastructure
**Ansible**   → Configure Infrastructure

---

## 44. Terraform vs Jenkins


### 🟣 Terraform


- **Creates and manages infrastructure.**

### 🔧 Jenkins


- **Automates CI/CD pipelines.**

They can work together:

**GitHub**
```text
   ↓
```

### 🔧 Jenkins

```text
   ↓
```

**Terraform**
```text
   ↓
```

AWS Infrastructure

### ⚡ Easy Difference


**Jenkins** → Automation of workflow

**Terraform** → Automation of infrastructure

---

## 45. Terraform vs CloudFormation


Both can be used for **Infrastructure as Code**.

### 🟣 Terraform


**HashiCorp** tool

- **Multi-cloud support**

- **Uses providers**

Uses **HCL**

### 🟠 AWS CloudFormation


- **AWS-native IaC service**

- **Mainly focused on AWS**

- **Uses AWS-supported template formats**

### 🔍 Simple Difference


**Terraform**       → Multi-provider IaC
**CloudFormation**  → AWS-native IaC

---

## 46. Important Interview Questions


### 🎤 Q1. What is Terraform?


**Terraform** is an open-source **Infrastructure as Code**
tool created by **HashiCorp**.

It allows us to create and manage infrastructure using
configuration files instead of manually creating resources
through the cloud console.

### 🎤 Q2. What is Infrastructure as Code?


**Infrastructure as Code** means managing infrastructure using
code or configuration files instead of manually creating
infrastructure.

### 🎤 Q3. What is HCL?


**HCL** stands for **HashiCorp** Configuration Language.

**Terraform** uses **HCL** to define infrastructure
configuration.

### 🎤 Q4. What is a Terraform Provider?


A **Provider** is a plugin that allows **Terraform** to
communicate with a platform or service such as AWS, Azure,
**Kubernetes**, or **GitHub**.

### 🎤 Q5. What is a Terraform Resource?


A **Resource** represents an infrastructure component managed
by **Terraform**, such as EC2, S3, VPC, or RDS.

### 🎤 Q6. What is terraform init?


```text
terraform init initializes the Terraform working directory and downloads required providers and initializes backend-related configuration.

```

### 🎤 Q7. What is terraform plan?


```text
terraform plan shows the changes Terraform intends to make before applying them.

```

### 🎤 Q8. What is terraform apply?


```text
terraform apply applies the Terraform configuration and creates or updates infrastructure.

```

### 🎤 Q9. What is terraform destroy?


```text
terraform destroy removes infrastructure managed by Terraform.

```

### 🎤 Q10. What is Terraform State?


**Terraform** **State** contains information **Terraform**
uses to track infrastructure resources it manages.

### 🎤 Q11. Why is Terraform State important?


**Terraform** uses state to map **Terraform** configuration to
real infrastructure and determine what changes are required.

### 🎤 Q12. What is a Terraform Backend?


A **Backend** determines where **Terraform** stores its state.

### 🎤 Q13. What is a Remote Backend?


A **Remote Backend** stores **Terraform** state in a remote
location so it can be centrally managed and shared by team
workflows.

### 🎤 Q14. What is State Locking?


**State** locking prevents conflicting **Terraform**
operations from modifying the same state simultaneously.

### 🎤 Q15. What is a Terraform Module?


A **Module** is a reusable collection of **Terraform**
configuration files.

### 🎤 Q16. What is a Terraform Variable?


A **Variable** allows us to pass values into **Terraform**
configurations without hardcoding them.

### 🎤 Q17. What is Terraform Output?


**Output** displays useful information from **Terraform**,
such as an EC2 instance ID or IP address.

### 🎤 Q18. What is a Data Source?


A **Data Source** allows **Terraform** to read information
about an existing resource or external data without creating
that resource through the data block.

### 🎤 Q19. Resource vs Data Source?


### 📦 Resource

```text
→ Create/manage infrastructure

```

### 🔎 Data Source

```text
→ Read existing information

```

### 🎤 Q20. What is Terraform Drift?


**Drift** occurs when real infrastructure changes outside
**Terraform** and no longer matches the desired **Terraform**
configuration.

### 🎤 Q21. What is Terraform Import?


**Terraform** Import associates an existing infrastructure
resource with a **Terraform** resource address so
**Terraform** can manage it through state and configuration.

### 🎤 Q22. What is count?


**count** is a meta-argument used to create multiple instances
of a resource using an index.

### 🎤 Q23. What is for_each?


**for_each** is a meta-argument used to create multiple
resource instances using keys from a map or set.

### 🎤 Q24. Difference between count and for_each?


**count**
```text
→ Index-based

```

**for_each**
```text
→ Key-based

```

### 🎤 Q25. What is depends_on?


**depends_on** is used to explicitly define a dependency
between **Terraform** resources or modules.

### 🎤 Q26. What are Terraform lifecycle rules?


Lifecycle rules control how **Terraform** creates, updates,
replaces, or destroys resources.

### 🔧 Common Rules


**create_before_destroy**
**prevent_destroy**
**ignore_changes**

### 🎤 Q27. What are Terraform Locals?


Locals are named values used to simplify and reuse expressions
within a **Terraform** module.

### 🎤 Q28. What are Terraform Functions?


Functions are built-in operations used to manipulate values in
**Terraform**.

### 📚 Examples


lookup()
length()
join()
split()
merge()

### 🎤 Q29. What is Terraform Workspace?


A workspace provides a separate state instance for a
**Terraform** configuration.

### 🎤 Q30. What is .terraform.lock.hcl?


It is **Terraform**'s dependency lock file that records
selected provider versions and checksums.

### 🎤 Q31. What is terraform fmt?


It formats **Terraform** configuration files into standard
**Terraform** formatting.

### 🎤 Q32. What is terraform validate?


It checks whether **Terraform** configuration is valid.

### 🎤 Q33. What is terraform state list?


It lists resources currently tracked in **Terraform** state.

### 🎤 Q34. What is terraform state rm?


It removes a resource from **Terraform** state without
directly destroying the real infrastructure.

### 🎤 Q35. What is Terraform Provisioner?


A provisioner executes a command or action on a local or
remote machine during resource provisioning.

### 🎤 Q36. What is Terraform Dynamic Block?


A dynamic block generates repeated nested configuration blocks
dynamically.

### 🎤 Q37. Terraform vs Ansible?


**Terraform**
```text
→ Provision and manage infrastructure

```

### ⚙️ Ansible

```text
→ Configure and automate systems

```

### 🎤 Q38. Terraform vs Jenkins?


**Terraform**
```text
→ Infrastructure automation

```

### 🔧 Jenkins

```text
→ CI/CD workflow automation

```

### 🎤 Q39. Terraform vs AWS Console?


### 🖥️ AWS Console

```text
→ Manual infrastructure management

```

**Terraform**
```text
→ Infrastructure as Code

```

### 🎤 Q40. Terraform vs CloudFormation?


**Terraform**
```text
→ Multi-provider IaC

```

**CloudFormation**
```text
→ AWS-native IaC

```

---

## 47. 30–60 Second Interview Explanation


«**Terraform** is an open-source **Infrastructure as Code**
tool created by **HashiCorp**.

It is used to create and manage infrastructure using
configuration files instead of doing it manually through the
cloud console.

For example, we can use **Terraform** to create AWS resources
like EC2, VPC, S3, and RDS.

The basic workflow is "terraform init", "terraform plan", and
"terraform apply".

**Terraform** also maintains a state file to keep track of the
infrastructure it manages.

In DevOps, **Terraform** can be integrated with **Git**,
**GitHub**, and **Jenkins** to automate infrastructure
provisioning.»

---

## 48. Quick Revision


**Terraform**

```text
Terraform = Infrastructure as Code tool

```

### 🎯 Main Purpose


**Terraform** Code
```text
      ↓
```

**Terraform**
```text
      ↓
```

Cloud Infrastructure

### 🔄 Basic Workflow


Write Code
```text
   ↓
terraform init
   ↓
terraform validate
   ↓
terraform plan
   ↓
terraform apply

```

### 🔑 Important Concepts


- **HCL** → Language used to write **Terraform** configuration
- **Provider** → Connects **Terraform** to a platform
- **Resource** → Infrastructure component
- **Variable** → Input value
- **Output** → Displays useful information
- **State** → Tracks managed infrastructure
- **Module** → Reusable **Terraform** code
- **Backend** → Stores **Terraform** state

### 📁 Important Files


main.tf
variables.tf
outputs.tf
```text
terraform.tfvars
terraform.tfstate

```

### 🔗 Terraform + DevOps


Developer
```text
    ↓
```

**GitHub**
```text
    ↓
```

### 🔧 Jenkins

```text
    ↓
```

**Terraform**
```text
    ↓
```

AWS
```text
    ↓
```

Infrastructure

### ⭐ Final Memory Line


**Terraform** allows us to create and manage infrastructure as
code instead of creating everything manually.

---

## ⚡ Terraform Core Workflow

```text
Write Terraform Code
        ↓
terraform init
        ↓
terraform validate
        ↓
terraform plan
        ↓
terraform apply
        ↓
Infrastructure
```

> **🧠 Easy Memory:** `init → validate → plan → apply`

---

## 📌 Final Revision

| **Concept** | **Easy Meaning** |
|---|---|
| **Terraform** | Infrastructure as Code tool |
| **HCL** | Language used to write Terraform configuration |
| **Provider** | Connects Terraform to a platform |
| **Resource** | Infrastructure component Terraform manages |
| **Variable** | Input value |
| **Output** | Displays useful information |
| **State** | Tracks managed infrastructure |
| **Module** | Reusable Terraform code |
| **Backend** | Stores Terraform state |
| **Data Source** | Reads existing information |

### ⭐ Final Memory Line

> **Terraform allows us to create and manage infrastructure as code instead of creating everything manually.**

---

<p align="center">

**☁️ Learn • 🛠️ Practice • 🚀 Automate • 🎯 Get Job Ready**

</p>
