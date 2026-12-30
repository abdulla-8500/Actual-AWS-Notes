# ☁️🚀 Microsoft Azure — Complete Notes

<p align="center">

**Entra ID • Resource Manager • Virtual Network • NSG • NAT Gateway • Virtual Machines • VM Scale Sets • Storage Account • Azure Files • SQL Database • Load Balancer • Application Gateway • DNS • Firewall • VPN Gateway • Private Link • Key Vault • App Service • Functions • Container Registry • AKS • Monitor • Backup • Azure DevOps**

![Azure](https://img.shields.io/badge/Microsoft-Azure-0078D4?style=for-the-badge&logo=microsoft-azure&logoColor=white)
![Cloud Computing](https://img.shields.io/badge/Cloud-Computing-blue?style=for-the-badge)
![DevOps Learning](https://img.shields.io/badge/DevOps-Learning-success?style=for-the-badge)

</p>

---

## 📖 About These Notes

This single file covers **25 core Azure services** in simple English, in a **logical learning order**, written **for people who already know AWS**. Every service has a section **"Azure X vs AWS Y"**, and PART 1 gives the full **AWS → Azure map**.

```text
🔄 Start Here        → AWS → Azure Bridge (names, differences, traps)
🔑 Identity          → Microsoft Entra ID
🛠️ Management        → Azure Resource Manager
🌐 Networking        → Virtual Network → NSG → NAT Gateway
🖥️ Compute           → Virtual Machines → VM Scale Sets
🪣 Storage           → Storage Account → Azure Files
🗄️ Database          → Azure SQL Database
🚦 Traffic           → Load Balancer → Application Gateway → DNS → Firewall → VPN Gateway → Private Link
🔐 Security          → Key Vault
🌍 Apps              → App Service → Functions
🐳 Containers        → Container Registry → Kubernetes Service
📊 Operations        → Monitor → Backup
🚀 DevOps            → Azure DevOps
🧩 Everything        → Putting It All Together
```

Every service follows the same flow:

```text
1. 📖 Definition and Simple Meaning
2. 🤔 Why do we use it?
3. 🧰 What it provides
4. 🔄 Azure vs AWS (names and key differences)
5. 🧱 Concepts, 💻 Azure CLI commands and diagrams
6. 🏗️ Real example
7. 📌 Quick Revision + 🧠 One-Line Memory + 🗺️ Learning Map + ⭐ Final Memory
```

## 📚 Table of Contents

> Click a part to open its list of topics.

**⚡ Quick Jump:** [🔄 AWS → AZURE BRIDGE](#part-1) • [☁️ AZURE BASICS](#part-2) • [🔑 Entra ID](#part-3) • [⚙️ Resource Manager](#part-4) • [🌐 Virtual Network](#part-5) • [🛡️ Network Security Group](#part-6) • [🚪 NAT Gateway](#part-7) • [🖥️ Virtual Machines](#part-8) • [📈 Virtual Machine Scale Sets](#part-9) • [🪣 Storage Account](#part-10) • [📁 Files](#part-11) • [🗄️ SQL Database](#part-12) • [⚖️ Load Balancer](#part-13) • [🛣️ Application Gateway](#part-14) • [🧭 DNS](#part-15) • [🔥 Firewall](#part-16) • [🔌 VPN Gateway](#part-17) • [🔗 Private Link](#part-18) • [🔐 Key Vault](#part-19) • [🌍 App Service](#part-20) • [⚡ Functions](#part-21) • [📦 Container Registry](#part-22) • [☸️ Kubernetes Service](#part-23) • [📊 Monitor](#part-24) • [💾 Backup](#part-25) • [🚀 DevOps](#part-26) • [🧩 Putting It All Together](#part-27)

<details>
<summary><b>🔄 PART 1 — AWS → AZURE BRIDGE — Learn Azure Using Your AWS Knowledge</b></summary>

- [⬆️ Open PART 1](#part-1)
- [1.1 🎯 How to Use These Notes if You Already Know AWS](#sec-1-1)
- [1.2 🧭 Big Mindset Differences (AWS → Azure)](#sec-1-2)
- [1.3 🗂️ AWS → Azure Service Map (From Your AWS Notes)](#sec-1-3)
- [1.4 🔤 Terminology Map](#sec-1-4)
- [1.5 ⌨️ CLI Command Map](#sec-1-5)
- [1.6 🏗️ Same Architecture on AWS and Azure](#sec-1-6)
- [1.7 ⚠ 10 Traps for AWS Engineers in Azure](#sec-1-7)
- [1.8 ➕ Azure Services You Will Meet That Are Not in These Notes](#sec-1-8)
- [1.9 📌 AWS → Azure Quick Revision](#sec-1-9)
- [1.10 🧠⚡ AWS → Azure One-Line Memory](#sec-1-10)
- [1.11 🗺️ AWS → Azure Learning Map](#sec-1-11)
- [1.12 ⭐ AWS → Azure Final Memory](#sec-1-12)

</details>

<details>
<summary><b>☁️ PART 2 — AZURE BASICS — Cloud and Azure Introduction</b></summary>

- [⬆️ Open PART 2](#part-2)
- [2.1 ☁️ What is Microsoft Azure?](#sec-2-1)
- [2.2 🤔 Why Do We Use Azure?](#sec-2-2)
- [2.3 🧩 Cloud Service Models](#sec-2-3)
- [2.4 🌍 Azure Global Infrastructure](#sec-2-4)
- [2.5 🖥️ Ways to Access Azure](#sec-2-5)
- [2.6 🏢 Azure Hierarchy: Management Group → Subscription → Resource Group → Resource](#sec-2-6)
- [2.7 🔑 Identity Basics: Microsoft Entra ID and RBAC](#sec-2-7)
- [2.8 🤝 Shared Responsibility Model](#sec-2-8)
- [2.9 💰 Azure Pricing Basics](#sec-2-9)
- [2.10 📚 Services Covered in These Notes](#sec-2-10)
- [2.11 📌 Azure Basics Quick Revision](#sec-2-11)
- [2.12 🧠⚡ Azure Basics One-Line Memory](#sec-2-12)
- [2.13 🗺️ Azure Basics Learning Map](#sec-2-13)
- [2.14 ⭐ Azure Basics Final Memory](#sec-2-14)

</details>

<details>
<summary><b>🔑 PART 3 — Microsoft Entra ID — Identity and Access Management</b></summary>

- [⬆️ Open PART 3](#part-3)
- [3.1 🔑 What is Microsoft Entra ID?](#sec-3-1)
- [3.2 🤔 Why Do We Use Entra ID?](#sec-3-2)
- [3.3 🧰 What Does Entra ID Provide?](#sec-3-3)
- [3.4 🔄 Entra ID vs AWS IAM (Know It From AWS)](#sec-3-4)
- [3.5 🏢 Tenant, Directory and Subscription](#sec-3-5)
- [3.6 👤 Identity Types](#sec-3-6)
- [3.7 🪪 Managed Identity (Very Important)](#sec-3-7)
- [3.8 ⚙️ Basic Management (CLI)](#sec-3-8)
- [3.9 🛡️ MFA, Passwordless and Conditional Access](#sec-3-9)
- [3.10 🧑‍⚖️ Roles: Entra Roles vs Azure RBAC](#sec-3-10)
- [3.11 🏷️ Licensing Levels](#sec-3-11)
- [3.12 🔁 Hybrid Identity and Other Services](#sec-3-12)
- [3.13 🧯 Troubleshooting](#sec-3-13)
- [3.14 🏗️ Real Example: Secure Access for a DevOps Team](#sec-3-14)
- [3.15 📌 Entra ID Quick Revision](#sec-3-15)
- [3.16 🧠⚡ Entra ID One-Line Memory](#sec-3-16)
- [3.17 🗺️ Entra ID Learning Map](#sec-3-17)
- [3.18 ⭐ Entra ID Final Memory](#sec-3-18)

</details>

<details>
<summary><b>⚙️ PART 4 — Azure Resource Manager — Deployment and Management Layer</b></summary>

- [⬆️ Open PART 4](#part-4)
- [4.1 ⚙️ What is Azure Resource Manager (ARM)?](#sec-4-1)
- [4.2 🤔 Why Do We Use ARM?](#sec-4-2)
- [4.3 🧰 What Does ARM Provide?](#sec-4-3)
- [4.4 🔄 ARM / Bicep vs AWS CloudFormation (Know It From AWS)](#sec-4-4)
- [4.5 🗂️ Resource Groups](#sec-4-5)
- [4.6 📜 ARM Template Structure (JSON)](#sec-4-6)
- [4.7 ✨ Bicep (Simpler Language)](#sec-4-7)
- [4.8 🚀 Deploying a Template](#sec-4-8)
- [4.9 🏷️ Tags, 🔒 Locks and 📏 Policy](#sec-4-9)
- [4.10 🧩 Resource Providers](#sec-4-10)
- [4.11 🧯 Troubleshooting](#sec-4-11)
- [4.12 🏗️ Real Example: Same Environment for Dev and Prod](#sec-4-12)
- [4.13 📌 ARM Quick Revision](#sec-4-13)
- [4.14 🧠⚡ ARM One-Line Memory](#sec-4-14)
- [4.15 🗺️ ARM Learning Map](#sec-4-15)
- [4.16 ⭐ ARM Final Memory](#sec-4-16)

</details>

<details>
<summary><b>🌐 PART 5 — Azure Virtual Network — Your Private Network in Azure</b></summary>

- [⬆️ Open PART 5](#part-5)
- [5.1 🌐 What is Azure Virtual Network (VNet)?](#sec-5-1)
- [5.2 🤔 Why Do We Use VNet?](#sec-5-2)
- [5.3 🧰 What Does VNet Provide?](#sec-5-3)
- [5.4 🔄 Azure VNet vs AWS VPC (Know It From AWS)](#sec-5-4)
- [5.5 📐 IP Addressing and CIDR](#sec-5-5)
- [5.6 🧩 Subnets and Special Subnets](#sec-5-6)
- [5.7 ⚙️ Creating a VNet (CLI)](#sec-5-7)
- [5.8 🔗 VNet Peering](#sec-5-8)
- [5.9 🛣️ Routing](#sec-5-9)
- [5.10 🚪 Outbound Internet Access](#sec-5-10)
- [5.11 🔒 Connecting VNets to Services](#sec-5-11)
- [5.12 🧭 DNS in a VNet](#sec-5-12)
- [5.13 🧯 Troubleshooting](#sec-5-13)
- [5.14 🏗️ Real Example: Three-Tier Network](#sec-5-14)
- [5.15 📌 VNet Quick Revision](#sec-5-15)
- [5.16 🧠⚡ VNet One-Line Memory](#sec-5-16)
- [5.17 🗺️ VNet Learning Map](#sec-5-17)
- [5.18 ⭐ VNet Final Memory](#sec-5-18)

</details>

<details>
<summary><b>🛡️ PART 6 — Network Security Group (NSG) — Network Traffic Rules</b></summary>

- [⬆️ Open PART 6](#part-6)
- [6.1 🛡️ What is Azure Network Security Group (NSG)?](#sec-6-1)
- [6.2 🤔 Why Do We Use NSG?](#sec-6-2)
- [6.3 🧰 What Does NSG Provide?](#sec-6-3)
- [6.4 🔄 NSG vs AWS Security Group and NACL (Know It From AWS)](#sec-6-4)
- [6.5 📏 Security Rule Fields](#sec-6-5)
- [6.6 🧱 Default Rules (Cannot Be Deleted)](#sec-6-6)
- [6.7 🔗 Where to Attach an NSG](#sec-6-7)
- [6.8 ⚙️ Creating an NSG and Rules (CLI)](#sec-6-8)
- [6.9 🏷️ Service Tags and 👥 Application Security Groups](#sec-6-9)
- [6.10 📜 Flow Logs and Diagnostics](#sec-6-10)
- [6.11 🆚 NSG vs Azure Firewall vs WAF](#sec-6-11)
- [6.12 🧯 Troubleshooting](#sec-6-12)
- [6.13 🏗️ Real Example: Three-Tier Rules](#sec-6-13)
- [6.14 📌 NSG Quick Revision](#sec-6-14)
- [6.15 🧠⚡ NSG One-Line Memory](#sec-6-15)
- [6.16 🗺️ NSG Learning Map](#sec-6-16)
- [6.17 ⭐ NSG Final Memory](#sec-6-17)

</details>

<details>
<summary><b>🚪 PART 7 — Azure NAT Gateway — Outbound Internet Access</b></summary>

- [⬆️ Open PART 7](#part-7)
- [7.1 🚪 What is Azure NAT Gateway?](#sec-7-1)
- [7.2 🤔 Why Do We Use NAT Gateway?](#sec-7-2)
- [7.3 🧰 What Does NAT Gateway Provide?](#sec-7-3)
- [7.4 🔄 Azure NAT Gateway vs AWS NAT Gateway (Know It From AWS)](#sec-7-4)
- [7.5 🧮 SNAT Ports Explained](#sec-7-5)
- [7.6 🧭 How NAT Gateway Compares with Other Outbound Options](#sec-7-6)
- [7.7 ⚙️ Creating a NAT Gateway (CLI)](#sec-7-7)
- [7.8 📏 Rules and Limits to Remember](#sec-7-8)
- [7.9 🛡️ Security and Design Tips](#sec-7-9)
- [7.10 🧯 Troubleshooting](#sec-7-10)
- [7.11 🏗️ Real Example: Private Servers That Download Updates](#sec-7-11)
- [7.12 📌 NAT Gateway Quick Revision](#sec-7-12)
- [7.13 🧠⚡ NAT Gateway One-Line Memory](#sec-7-13)
- [7.14 🗺️ NAT Gateway Learning Map](#sec-7-14)
- [7.15 ⭐ NAT Gateway Final Memory](#sec-7-15)

</details>

<details>
<summary><b>🖥️ PART 8 — Azure Virtual Machines — Virtual Servers (IaaS)</b></summary>

- [⬆️ Open PART 8](#part-8)
- [8.1 🖥️ What is Azure Virtual Machines?](#sec-8-1)
- [8.2 🤔 Why Do We Use Azure VMs?](#sec-8-2)
- [8.3 🧰 What Does Azure VM Provide?](#sec-8-3)
- [8.4 🔄 Azure VM vs AWS EC2 (Know It From AWS)](#sec-8-4)
- [8.5 📏 VM Size Families](#sec-8-5)
- [8.6 💽 Disks](#sec-8-6)
- [8.7 ⚙️ Creating a Linux VM (CLI)](#sec-8-7)
- [8.8 🔁 VM Power States and Billing](#sec-8-8)
- [8.9 🛡️ Availability Options](#sec-8-9)
- [8.10 🧩 Extensions, cloud-init and Run Command](#sec-8-10)
- [8.11 🔐 Secure Access and Security](#sec-8-11)
- [8.12 💰 Pricing Options](#sec-8-12)
- [8.13 🧯 Troubleshooting](#sec-8-13)
- [8.14 🏗️ Real Example: Secure Web Server](#sec-8-14)
- [8.15 📌 Azure VM Quick Revision](#sec-8-15)
- [8.16 🧠⚡ Azure VM One-Line Memory](#sec-8-16)
- [8.17 🗺️ Azure VM Learning Map](#sec-8-17)
- [8.18 ⭐ Azure VM Final Memory](#sec-8-18)

</details>

<details>
<summary><b>📈 PART 9 — Virtual Machine Scale Sets — Auto-Scaling Groups of VMs</b></summary>

- [⬆️ Open PART 9](#part-9)
- [9.1 🖥️ What is Azure Virtual Machine Scale Sets (VMSS)?](#sec-9-1)
- [9.2 🤔 Why Do We Use VMSS?](#sec-9-2)
- [9.3 🧰 What Does VMSS Provide?](#sec-9-3)
- [9.4 🔄 VMSS vs AWS Auto Scaling Group (Know It From AWS)](#sec-9-4)
- [9.5 🧱 Orchestration Modes: Flexible vs Uniform](#sec-9-5)
- [9.6 ⚙️ Creating a Scale Set](#sec-9-6)
- [9.7 📈 Autoscale](#sec-9-7)
- [9.8 🚀 Installing the App on New VMs](#sec-9-8)
- [9.9 🔄 Upgrade Policy](#sec-9-9)
- [9.10 🛡️ Availability: Zones and Fault Domains](#sec-9-10)
- [9.11 💸 Spot Instances and Scale-In Policy](#sec-9-11)
- [9.12 🧯 Troubleshooting](#sec-9-12)
- [9.13 🏗️ Real Example: Auto-Scaling Web Servers](#sec-9-13)
- [9.14 📌 VMSS Quick Revision](#sec-9-14)
- [9.15 🧠⚡ VMSS One-Line Memory](#sec-9-15)
- [9.16 🗺️ VMSS Learning Map](#sec-9-16)
- [9.17 ⭐ VMSS Final Memory](#sec-9-17)

</details>

<details>
<summary><b>🪣 PART 10 — Azure Storage Account — Blob, File, Queue and Table Storage</b></summary>

- [⬆️ Open PART 10](#part-10)
- [10.1 🪣 What is Azure Storage Account?](#sec-10-1)
- [10.2 🤔 Why Do We Use Storage Account?](#sec-10-2)
- [10.3 🧰 What Does Storage Account Provide?](#sec-10-3)
- [10.4 🔄 Storage Account vs AWS S3 (Know It From AWS)](#sec-10-4)
- [10.5 🏷️ Account Types and Performance](#sec-10-5)
- [10.6 🔁 Redundancy Options](#sec-10-6)
- [10.7 🔥 Blob Access Tiers](#sec-10-7)
- [10.8 ⚙️ Creating and Using Storage (CLI)](#sec-10-8)
- [10.9 🔐 Security and Access Control](#sec-10-9)
- [10.10 🛡️ Data Protection Features](#sec-10-10)
- [10.11 🌐 Other Capabilities](#sec-10-11)
- [10.12 🧯 Troubleshooting](#sec-10-12)
- [10.13 🏗️ Real Example: Store Images and Control Cost](#sec-10-13)
- [10.14 📌 Storage Account Quick Revision](#sec-10-14)
- [10.15 🧠⚡ Storage Account One-Line Memory](#sec-10-15)
- [10.16 🗺️ Storage Account Learning Map](#sec-10-16)
- [10.17 ⭐ Storage Account Final Memory](#sec-10-17)

</details>

<details>
<summary><b>📁 PART 11 — Azure Files — Managed File Shares</b></summary>

- [⬆️ Open PART 11](#part-11)
- [11.1 📁 What is Azure Files?](#sec-11-1)
- [11.2 🤔 Why Do We Use Azure Files?](#sec-11-2)
- [11.3 🧰 What Does Azure Files Provide?](#sec-11-3)
- [11.4 🔄 Azure Files vs AWS EFS and FSx (Know It From AWS)](#sec-11-4)
- [11.5 🏷️ Performance Tiers (Media Types)](#sec-11-5)
- [11.6 🔁 Redundancy Options](#sec-11-6)
- [11.7 ⚙️ Creating a File Share (CLI)](#sec-11-7)
- [11.8 🔌 Mounting the Share](#sec-11-8)
- [11.9 🔐 Authentication and Access](#sec-11-9)
- [11.10 📸 Snapshots and Soft Delete](#sec-11-10)
- [11.11 🔄 Azure File Sync](#sec-11-11)
- [11.12 🆚 Azure Files vs Blob Storage vs Managed Disks](#sec-11-12)
- [11.13 🧯 Troubleshooting](#sec-11-13)
- [11.14 🏗️ Real Example: Shared Folder for Web Servers](#sec-11-14)
- [11.15 📌 Azure Files Quick Revision](#sec-11-15)
- [11.16 🧠⚡ Azure Files One-Line Memory](#sec-11-16)
- [11.17 🗺️ Azure Files Learning Map](#sec-11-17)
- [11.18 ⭐ Azure Files Final Memory](#sec-11-18)

</details>

<details>
<summary><b>🗄️ PART 12 — Azure SQL Database — Managed Relational Database</b></summary>

- [⬆️ Open PART 12](#part-12)
- [12.1 🗄️ What is Azure SQL Database?](#sec-12-1)
- [12.2 🤔 Why Do We Use Azure SQL Database?](#sec-12-2)
- [12.3 🧰 What Does Azure SQL Database Provide?](#sec-12-3)
- [12.4 🔄 Azure SQL Database vs AWS RDS (Know It From AWS)](#sec-12-4)
- [12.5 🧩 Deployment Options](#sec-12-5)
- [12.6 💰 Purchasing and Service Tiers](#sec-12-6)
- [12.7 ⚙️ Creating a Server and Database (CLI)](#sec-12-7)
- [12.8 🔐 Networking and Access Control](#sec-12-8)
- [12.9 🛡️ Security Features](#sec-12-9)
- [12.10 💾 Backups and Restore](#sec-12-10)
- [12.11 🌍 High Availability and Disaster Recovery](#sec-12-11)
- [12.12 🧯 Troubleshooting](#sec-12-12)
- [12.13 🏗️ Real Example: Web App with Private Database](#sec-12-13)
- [12.14 📌 Azure SQL Database Quick Revision](#sec-12-14)
- [12.15 🧠⚡ Azure SQL Database One-Line Memory](#sec-12-15)
- [12.16 🗺️ Azure SQL Database Learning Map](#sec-12-16)
- [12.17 ⭐ Azure SQL Database Final Memory](#sec-12-17)

</details>

<details>
<summary><b>⚖️ PART 13 — Azure Load Balancer — Layer 4 Traffic Distribution</b></summary>

- [⬆️ Open PART 13](#part-13)
- [13.1 ⚖️ What is Azure Load Balancer?](#sec-13-1)
- [13.2 🤔 Why Do We Use Load Balancer?](#sec-13-2)
- [13.3 🧰 What Does Load Balancer Provide?](#sec-13-3)
- [13.4 🔄 Azure Load Balancer vs AWS ELB (Know It From AWS)](#sec-13-4)
- [13.5 🌐 Public vs Internal Load Balancer](#sec-13-5)
- [13.6 🏷️ SKUs and Tiers](#sec-13-6)
- [13.7 ❤️ Health Probes](#sec-13-7)
- [13.8 📏 Load Balancing Rules and Distribution](#sec-13-8)
- [13.9 ⚙️ Creating a Load Balancer (CLI)](#sec-13-9)
- [13.10 🚪 Inbound NAT and Outbound Rules](#sec-13-10)
- [13.11 ⚖️ Load Balancer vs Application Gateway vs Front Door vs Traffic Manager](#sec-13-11)
- [13.12 🧯 Troubleshooting](#sec-13-12)
- [13.13 🏗️ Real Example: Highly Available Web App](#sec-13-13)
- [13.14 📌 Load Balancer Quick Revision](#sec-13-14)
- [13.15 🧠⚡ Load Balancer One-Line Memory](#sec-13-15)
- [13.16 🗺️ Load Balancer Learning Map](#sec-13-16)
- [13.17 ⭐ Load Balancer Final Memory](#sec-13-17)

</details>

<details>
<summary><b>🛣️ PART 14 — Azure Application Gateway — Layer 7 Load Balancer and WAF</b></summary>

- [⬆️ Open PART 14](#part-14)
- [14.1 🌐 What is Azure Application Gateway?](#sec-14-1)
- [14.2 🤔 Why Do We Use Application Gateway?](#sec-14-2)
- [14.3 🧰 What Does Application Gateway Provide?](#sec-14-3)
- [14.4 🔄 Application Gateway vs AWS ALB (Know It From AWS)](#sec-14-4)
- [14.5 🧩 Application Gateway Components](#sec-14-5)
- [14.6 🧭 Routing Types](#sec-14-6)
- [14.7 🔐 SSL / TLS Termination](#sec-14-7)
- [14.8 🛡️ Web Application Firewall (WAF)](#sec-14-8)
- [14.9 ⚙️ Creating an Application Gateway (CLI)](#sec-14-9)
- [14.10 🔁 Redirects and Rewrites](#sec-14-10)
- [14.11 ☸️ Application Gateway for AKS (AGIC)](#sec-14-11)
- [14.12 ⚖️ Application Gateway vs Load Balancer](#sec-14-12)
- [14.13 🧯 Troubleshooting](#sec-14-13)
- [14.14 🏗️ Real Example: Secure Web App with WAF](#sec-14-14)
- [14.15 📌 Application Gateway Quick Revision](#sec-14-15)
- [14.16 🧠⚡ Application Gateway One-Line Memory](#sec-14-16)
- [14.17 🗺️ Application Gateway Learning Map](#sec-14-17)
- [14.18 ⭐ Application Gateway Final Memory](#sec-14-18)

</details>

<details>
<summary><b>🧭 PART 15 — Azure DNS — Domain Name Hosting</b></summary>

- [⬆️ Open PART 15](#part-15)
- [15.1 🧭 What is Azure DNS?](#sec-15-1)
- [15.2 🤔 Why Do We Use Azure DNS?](#sec-15-2)
- [15.3 🧰 What Does Azure DNS Provide?](#sec-15-3)
- [15.4 🔄 Azure DNS vs AWS Route 53 (Know It From AWS)](#sec-15-4)
- [15.5 📋 DNS Record Types](#sec-15-5)
- [15.6 🌍 Public DNS Zone and Delegation](#sec-15-6)
- [15.7 🔗 Alias Records](#sec-15-7)
- [15.8 🔒 Private DNS Zones](#sec-15-8)
- [15.9 🔁 DNS Private Resolver (Hybrid DNS)](#sec-15-9)
- [15.10 ⏱️ TTL (Time To Live)](#sec-15-10)
- [15.11 🧯 Troubleshooting](#sec-15-11)
- [15.12 🏗️ Real Example: Custom Domain for a Web App](#sec-15-12)
- [15.13 📌 Azure DNS Quick Revision](#sec-15-13)
- [15.14 🧠⚡ Azure DNS One-Line Memory](#sec-15-14)
- [15.15 🗺️ Azure DNS Learning Map](#sec-15-15)
- [15.16 ⭐ Azure DNS Final Memory](#sec-15-16)

</details>

<details>
<summary><b>🔥 PART 16 — Azure Firewall — Managed Network Firewall</b></summary>

- [⬆️ Open PART 16](#part-16)
- [16.1 🔥 What is Azure Firewall?](#sec-16-1)
- [16.2 🤔 Why Do We Use Azure Firewall?](#sec-16-2)
- [16.3 🧰 What Does Azure Firewall Provide?](#sec-16-3)
- [16.4 🔄 Azure Firewall vs AWS Network Firewall (Know It From AWS)](#sec-16-4)
- [16.5 🏷️ SKUs](#sec-16-5)
- [16.6 📏 Rule Types and Processing Order](#sec-16-6)
- [16.7 📚 Firewall Policy](#sec-16-7)
- [16.8 🏗️ Typical Design: Hub and Spoke](#sec-16-8)
- [16.9 ⚙️ Creating Azure Firewall (CLI)](#sec-16-9)
- [16.10 🆚 Azure Firewall vs NSG vs WAF](#sec-16-10)
- [16.11 📜 Logging and Monitoring](#sec-16-11)
- [16.12 🧯 Troubleshooting](#sec-16-12)
- [16.13 🏗️ Real Example: Control Outbound Internet](#sec-16-13)
- [16.14 📌 Azure Firewall Quick Revision](#sec-16-14)
- [16.15 🧠⚡ Azure Firewall One-Line Memory](#sec-16-15)
- [16.16 🗺️ Azure Firewall Learning Map](#sec-16-16)
- [16.17 ⭐ Azure Firewall Final Memory](#sec-16-17)

</details>

<details>
<summary><b>🔌 PART 17 — Azure VPN Gateway — Secure Hybrid Connectivity</b></summary>

- [⬆️ Open PART 17](#part-17)
- [17.1 🔌 What is Azure VPN Gateway?](#sec-17-1)
- [17.2 🤔 Why Do We Use VPN Gateway?](#sec-17-2)
- [17.3 🧰 What Does VPN Gateway Provide?](#sec-17-3)
- [17.4 🔄 VPN Gateway vs AWS VPN (Know It From AWS)](#sec-17-4)
- [17.5 🔗 Connection Types](#sec-17-5)
- [17.6 🧩 Components for Site-to-Site](#sec-17-6)
- [17.7 🏷️ Gateway SKUs and VPN Type](#sec-17-7)
- [17.8 ⚙️ Creating a Site-to-Site VPN (CLI)](#sec-17-8)
- [17.9 💻 Point-to-Site Basics](#sec-17-9)
- [17.10 🧭 BGP and Active-Active](#sec-17-10)
- [17.11 ⚖️ VPN Gateway vs ExpressRoute](#sec-17-11)
- [17.12 🧯 Troubleshooting](#sec-17-12)
- [17.13 🏗️ Real Example: Connect Office to Azure](#sec-17-13)
- [17.14 📌 VPN Gateway Quick Revision](#sec-17-14)
- [17.15 🧠⚡ VPN Gateway One-Line Memory](#sec-17-15)
- [17.16 🗺️ VPN Gateway Learning Map](#sec-17-16)
- [17.17 ⭐ VPN Gateway Final Memory](#sec-17-17)

</details>

<details>
<summary><b>🔗 PART 18 — Azure Private Link — Private Access to Azure Services</b></summary>

- [⬆️ Open PART 18](#part-18)
- [18.1 🔗 What is Azure Private Link?](#sec-18-1)
- [18.2 🤔 Why Do We Use Private Link?](#sec-18-2)
- [18.3 🧰 What Does Private Link Provide?](#sec-18-3)
- [18.4 🔄 Azure Private Link vs AWS PrivateLink (Know It From AWS)](#sec-18-4)
- [18.5 🔌 Private Endpoint](#sec-18-5)
- [18.6 🧭 Private DNS Zones (Very Important)](#sec-18-6)
- [18.7 ⚙️ Creating a Private Endpoint (CLI)](#sec-18-7)
- [18.8 🆚 Private Endpoint vs Service Endpoint](#sec-18-8)
- [18.9 🚪 Private Link Service (Expose Your Own Service)](#sec-18-9)
- [18.10 🔐 Network Policies and Access Control](#sec-18-10)
- [18.11 🧯 Troubleshooting](#sec-18-11)
- [18.12 🏗️ Real Example: Private SQL Database for an App](#sec-18-12)
- [18.13 📌 Private Link Quick Revision](#sec-18-13)
- [18.14 🧠⚡ Private Link One-Line Memory](#sec-18-14)
- [18.15 🗺️ Private Link Learning Map](#sec-18-15)
- [18.16 ⭐ Private Link Final Memory](#sec-18-16)

</details>

<details>
<summary><b>🔐 PART 19 — Azure Key Vault — Secrets, Keys and Certificates</b></summary>

- [⬆️ Open PART 19](#part-19)
- [19.1 🔐 What is Azure Key Vault?](#sec-19-1)
- [19.2 🤔 Why Do We Use Key Vault?](#sec-19-2)
- [19.3 🧰 What Does Key Vault Provide?](#sec-19-3)
- [19.4 🔄 Key Vault vs AWS Secrets Manager, KMS and ACM (Know It From AWS)](#sec-19-4)
- [19.5 🏷️ Standard vs Premium vs Managed HSM](#sec-19-5)
- [19.6 🛡️ Access Control: RBAC vs Access Policies](#sec-19-6)
- [19.7 ⚙️ Creating a Vault and Working with Secrets](#sec-19-7)
- [19.8 🪪 Managed Identity and Apps](#sec-19-8)
- [19.9 🧹 Soft Delete and Purge Protection](#sec-19-9)
- [19.10 🔒 Network Security and Logging](#sec-19-10)
- [19.11 🔁 Rotation and Certificates](#sec-19-11)
- [19.12 🧯 Troubleshooting](#sec-19-12)
- [19.13 🏗️ Real Example: Secure Database Password for a Web App](#sec-19-13)
- [19.14 📌 Key Vault Quick Revision](#sec-19-14)
- [19.15 🧠⚡ Key Vault One-Line Memory](#sec-19-15)
- [19.16 🗺️ Key Vault Learning Map](#sec-19-16)
- [19.17 ⭐ Key Vault Final Memory](#sec-19-17)

</details>

<details>
<summary><b>🌍 PART 20 — Azure App Service — Web App and API Hosting</b></summary>

- [⬆️ Open PART 20](#part-20)
- [20.1 🌐 What is Azure App Service?](#sec-20-1)
- [20.2 🤔 Why Do We Use App Service?](#sec-20-2)
- [20.3 🧰 What Does App Service Provide?](#sec-20-3)
- [20.4 🔄 App Service vs AWS Elastic Beanstalk (Know It From AWS)](#sec-20-4)
- [20.5 📋 App Service Plan](#sec-20-5)
- [20.6 ⚙️ Creating and Deploying a Web App (CLI)](#sec-20-6)
- [20.7 🚀 Deployment Methods](#sec-20-7)
- [20.8 🔑 App Settings and Configuration](#sec-20-8)
- [20.9 🔀 Deployment Slots](#sec-20-9)
- [20.10 📈 Scaling](#sec-20-10)
- [20.11 🔒 Networking and Security](#sec-20-11)
- [20.12 🧯 Troubleshooting](#sec-20-12)
- [20.13 🏗️ Real Example: Production Web App with Safe Releases](#sec-20-13)
- [20.14 📌 App Service Quick Revision](#sec-20-14)
- [20.15 🧠⚡ App Service One-Line Memory](#sec-20-15)
- [20.16 🗺️ App Service Learning Map](#sec-20-16)
- [20.17 ⭐ App Service Final Memory](#sec-20-17)

</details>

<details>
<summary><b>⚡ PART 21 — Azure Functions — Serverless Compute</b></summary>

- [⬆️ Open PART 21](#part-21)
- [21.1 ⚡ What is Azure Functions?](#sec-21-1)
- [21.2 🤔 Why Do We Use Azure Functions?](#sec-21-2)
- [21.3 🧰 What Does Azure Functions Provide?](#sec-21-3)
- [21.4 🔄 Azure Functions vs AWS Lambda (Know It From AWS)](#sec-21-4)
- [21.5 🔔 Triggers and 🔌 Bindings](#sec-21-5)
- [21.6 📋 Hosting Plans](#sec-21-6)
- [21.7 🧪 Creating a Function Locally (Core Tools)](#sec-21-7)
- [21.8 ☁️ Creating and Publishing in Azure (CLI)](#sec-21-8)
- [21.9 ⏰ Timer Trigger Example (CRON)](#sec-21-9)
- [21.10 🔁 Durable Functions](#sec-21-10)
- [21.11 🔐 Security and Networking](#sec-21-11)
- [21.12 🧯 Troubleshooting](#sec-21-12)
- [21.13 🏗️ Real Example: Process Uploaded Images](#sec-21-13)
- [21.14 📌 Azure Functions Quick Revision](#sec-21-14)
- [21.15 🧠⚡ Azure Functions One-Line Memory](#sec-21-15)
- [21.16 🗺️ Azure Functions Learning Map](#sec-21-16)
- [21.17 ⭐ Azure Functions Final Memory](#sec-21-17)

</details>

<details>
<summary><b>📦 PART 22 — Azure Container Registry — Private Container Image Registry</b></summary>

- [⬆️ Open PART 22](#part-22)
- [22.1 📦 What is Azure Container Registry (ACR)?](#sec-22-1)
- [22.2 🤔 Why Do We Use ACR?](#sec-22-2)
- [22.3 🧰 What Does ACR Provide?](#sec-22-3)
- [22.4 🔄 ACR vs AWS ECR (Know It From AWS)](#sec-22-4)
- [22.5 🏷️ SKUs](#sec-22-5)
- [22.6 📚 Registry, Repository, Image, Tag](#sec-22-6)
- [22.7 ⚙️ Creating a Registry and Pushing an Image (CLI)](#sec-22-7)
- [22.8 🔨 ACR Tasks (Build in the Cloud)](#sec-22-8)
- [22.9 🔐 Authentication and Authorization](#sec-22-9)
- [22.10 🌍 Geo-Replication and Private Access (Premium)](#sec-22-10)
- [22.11 🧹 Image Management](#sec-22-11)
- [22.12 🧯 Troubleshooting](#sec-22-12)
- [22.13 🏗️ Real Example: Push from Pipeline, Pull from AKS](#sec-22-13)
- [22.14 📌 ACR Quick Revision](#sec-22-14)
- [22.15 🧠⚡ ACR One-Line Memory](#sec-22-15)
- [22.16 🗺️ ACR Learning Map](#sec-22-16)
- [22.17 ⭐ ACR Final Memory](#sec-22-17)

</details>

<details>
<summary><b>☸️ PART 23 — Azure Kubernetes Service — Managed Kubernetes</b></summary>

- [⬆️ Open PART 23](#part-23)
- [23.1 ☸️ What is Azure Kubernetes Service (AKS)?](#sec-23-1)
- [23.2 🤔 Why Do We Use AKS?](#sec-23-2)
- [23.3 🧰 What Does AKS Provide?](#sec-23-3)
- [23.4 🔄 AKS vs AWS EKS (Know It From AWS)](#sec-23-4)
- [23.5 🧱 Architecture: Control Plane and Node Pools](#sec-23-5)
- [23.6 ⚙️ Creating a Cluster (CLI)](#sec-23-6)
- [23.7 🚀 Deploying an Application](#sec-23-7)
- [23.8 🌐 Networking Models](#sec-23-8)
- [23.9 🔐 Identity and Security](#sec-23-9)
- [23.10 📈 Scaling](#sec-23-10)
- [23.11 📊 Monitoring](#sec-23-11)
- [23.12 🧯 Troubleshooting](#sec-23-12)
- [23.13 🏗️ Real Example: Containerized App on AKS](#sec-23-13)
- [23.14 📌 AKS Quick Revision](#sec-23-14)
- [23.15 🧠⚡ AKS One-Line Memory](#sec-23-15)
- [23.16 🗺️ AKS Learning Map](#sec-23-16)
- [23.17 ⭐ AKS Final Memory](#sec-23-17)

</details>

<details>
<summary><b>📊 PART 24 — Azure Monitor — Metrics, Logs and Alerts</b></summary>

- [⬆️ Open PART 24](#part-24)
- [24.1 📊 What is Azure Monitor?](#sec-24-1)
- [24.2 🤔 Why Do We Use Azure Monitor?](#sec-24-2)
- [24.3 🧰 What Does Azure Monitor Provide?](#sec-24-3)
- [24.4 🔄 Azure Monitor vs AWS CloudWatch (Know It From AWS)](#sec-24-4)
- [24.5 📈 Metrics vs 📜 Logs vs 🗂️ Activity Log](#sec-24-5)
- [24.6 🔧 Diagnostic Settings](#sec-24-6)
- [24.7 🔎 Log Analytics and KQL](#sec-24-7)
- [24.8 🚨 Alerts and Action Groups](#sec-24-8)
- [24.9 🧪 Application Insights](#sec-24-9)
- [24.10 🔍 Insights (Ready-Made Monitoring)](#sec-24-10)
- [24.11 💰 Cost and Good Practices](#sec-24-11)
- [24.12 🧯 Troubleshooting](#sec-24-12)
- [24.13 🏗️ Real Example: Monitor a Web App and Alert the Team](#sec-24-13)
- [24.14 📌 Azure Monitor Quick Revision](#sec-24-14)
- [24.15 🧠⚡ Azure Monitor One-Line Memory](#sec-24-15)
- [24.16 🗺️ Azure Monitor Learning Map](#sec-24-16)
- [24.17 ⭐ Azure Monitor Final Memory](#sec-24-17)

</details>

<details>
<summary><b>💾 PART 25 — Azure Backup — Data Protection and Restore</b></summary>

- [⬆️ Open PART 25](#part-25)
- [25.1 💾 What is Azure Backup?](#sec-25-1)
- [25.2 🤔 Why Do We Use Azure Backup?](#sec-25-2)
- [25.3 🧰 What Does Azure Backup Provide?](#sec-25-3)
- [25.4 🔄 Azure Backup vs AWS Backup (Know It From AWS)](#sec-25-4)
- [25.5 🏦 Vault Types](#sec-25-5)
- [25.6 📅 Backup Policy](#sec-25-6)
- [25.7 ⚙️ Backing Up a VM (CLI)](#sec-25-7)
- [25.8 ♻️ Restore Options](#sec-25-8)
- [25.9 ⚡ Instant Restore and Snapshots](#sec-25-9)
- [25.10 🔐 Security Features](#sec-25-10)
- [25.11 🆚 Azure Backup vs Azure Site Recovery](#sec-25-11)
- [25.12 🧯 Troubleshooting](#sec-25-12)
- [25.13 🏗️ Real Example: Daily Backup for Production VMs and File Share](#sec-25-13)
- [25.14 📌 Azure Backup Quick Revision](#sec-25-14)
- [25.15 🧠⚡ Azure Backup One-Line Memory](#sec-25-15)
- [25.16 🗺️ Azure Backup Learning Map](#sec-25-16)
- [25.17 ⭐ Azure Backup Final Memory](#sec-25-17)

</details>

<details>
<summary><b>🚀 PART 26 — Azure DevOps — CI/CD and Software Delivery</b></summary>

- [⬆️ Open PART 26](#part-26)
- [26.1 🚀 What is Azure DevOps?](#sec-26-1)
- [26.2 🤔 Why Do We Use Azure DevOps?](#sec-26-2)
- [26.3 🧰 What Does Azure DevOps Provide?](#sec-26-3)
- [26.4 🔄 Azure DevOps vs AWS Developer Tools (Know It From AWS)](#sec-26-4)
- [26.5 🏢 Organization → Project](#sec-26-5)
- [26.6 ⚙️ Azure Pipelines: Key Concepts](#sec-26-6)
- [26.7 🤖 Agents](#sec-26-7)
- [26.8 📜 YAML Pipeline Example (Build and Test)](#sec-26-8)
- [26.9 🚢 Multi-Stage Pipeline: Build → Push to ACR → Deploy](#sec-26-9)
- [26.10 🔌 Service Connections and 🔐 Secrets](#sec-26-10)
- [26.11 🌿 Azure Repos and 📋 Boards](#sec-26-11)
- [26.12 📦 Azure Artifacts and 🧪 Test Plans](#sec-26-12)
- [26.13 🆚 Azure DevOps vs GitHub Actions](#sec-26-13)
- [26.14 🧯 Troubleshooting](#sec-26-14)
- [26.15 🏗️ Real Example: CI/CD from Commit to AKS](#sec-26-15)
- [26.16 📌 Azure DevOps Quick Revision](#sec-26-16)
- [26.17 🧠⚡ Azure DevOps One-Line Memory](#sec-26-17)
- [26.18 🗺️ Azure DevOps Learning Map](#sec-26-18)
- [26.19 ⭐ Azure DevOps Final Memory](#sec-26-19)

</details>

<details>
<summary><b>🧩 PART 27 — Putting It All Together — A Complete Azure Application</b></summary>

- [⬆️ Open PART 27](#part-27)
- [27.1 🧩 The Big Picture: How Azure Services Work Together](#sec-27-1)
- [27.2 🗂️ Which Service Do I Use For What?](#sec-27-2)
- [27.3 🔄 The Same Project on AWS vs Azure](#sec-27-3)
- [27.4 🏗️ Project: Secure Three-Tier Web Application](#sec-27-4)
- [27.5 🌍 Request Journey (Step by Step)](#sec-27-5)
- [27.6 🔐 Security Layers (Defense in Depth)](#sec-27-6)
- [27.7 📈 Scaling and High Availability Choices](#sec-27-7)
- [27.8 🆚 Choosing a Compute Service](#sec-27-8)
- [27.9 💰 Cost Control Checklist](#sec-27-9)
- [27.10 🧯 Common Problems Across Services](#sec-27-10)
- [27.11 📌 Putting It All Together: Quick Revision](#sec-27-11)
- [27.12 🧠⚡ Putting It All Together: One-Line Memory](#sec-27-12)
- [27.13 🗺️ Putting It All Together: Learning Map](#sec-27-13)
- [27.14 ⭐ Putting It All Together: Final Memory](#sec-27-14)

</details>

<details>
<summary><b>📌🧠 Complete Azure Revision, Memory and Learning Map</b></summary>

- [📌🧠 Complete Azure Quick Revision](#complete-quick-revision)
- [🧠⚡ Complete Azure One-Line Memory](#complete-one-line-memory)
- [🗺️ Complete Azure Learning Map](#complete-learning-map)
- [⭐ Complete Azure Final Memory](#complete-final-memory)

</details>

---

<a name="part-1"></a>
# 🔄 PART 1 — AWS → AZURE BRIDGE — Learn Azure Using Your AWS Knowledge

> **AWS to Azure = Same Cloud Ideas, New Names, a Few New Rules**

---

<a name="sec-1-1"></a>
## 1.1 🎯 How to Use These Notes if You Already Know AWS

You already understand cloud ideas: **regions, availability zones, networks, servers, storage, IAM, load balancers, monitoring and Infrastructure as Code**. Azure uses the **same ideas with different names and a few different rules**.

```text
🧠 Your AWS Knowledge  ──►  🔄 Map the Name  ──►  ⚠ Learn the Differences  ──►  ✅ Use Azure
```

### 🪜 Best Way to Study

```text
1. Read this PART first (maps, names, traps)
2. In every service PART, read the section "🔄 Azure X vs AWS Y" right after the intro
3. Then read the Azure-only details (commands, real example)
4. Finish with PART 27 (Putting It All Together)
```

#### 🧠 Easy Memory

> **Azure = Same Cloud Ideas, New Names, a Few New Rules**

#### ⚠ Important

> **Most mistakes of AWS engineers in Azure come from the 10 traps in this PART. Read them once carefully.**

---

<a name="sec-1-2"></a>
## 1.2 🧭 Big Mindset Differences (AWS → Azure)

| # | 🟠 In AWS | 🔵 In Azure |
| --- | --- | --- |
| 1 | **Account** is the main boundary | **Tenant → Subscription → Resource Group → Resource** |
| 2 | Resources live directly in an account and region | Every resource must be inside a **Resource Group** |
| 3 | **IAM** is inside each account | **Entra ID** is a tenant-wide directory; **Azure RBAC** gives access at a **scope** |
| 4 | IAM **policies** (JSON) attached to users and roles | **Role assignment** = who + role + scope (no JSON per user) |
| 5 | **IAM Role** for services (EC2, Lambda) | **Managed Identity** (system or user assigned) |
| 6 | **VPC** with **Internet Gateway** | **VNet** without Internet Gateway (routing to internet is automatic; outbound needs NAT Gateway / public IP) |
| 7 | A **subnet lives in one AZ** | A **subnet spans all AZs** of the region |
| 8 | **Security Group** (instance level) + **NACL** (subnet level, stateless) | **NSG** (stateful) on subnet and / or NIC |
| 9 | Stopped EC2 does **not** charge compute | Stopped (not deallocated) VM **still charges compute** |
| 10 | **CloudFormation** stacks | **ARM / Bicep** deployments to a Resource Group |

---

<a name="sec-1-3"></a>
## 1.3 🗂️ AWS → Azure Service Map (From Your AWS Notes)

| 🟠 AWS Service | 🔵 Azure Service | 📖 In These Notes |
| --- | --- | --- |
| **IAM** | Microsoft Entra ID + Azure RBAC | [PART 3](#part-3) |
| **CloudFormation** | Azure Resource Manager (ARM / Bicep) | [PART 4](#part-4) |
| **VPC** | Virtual Network (VNet) | [PART 5](#part-5) |
| **Security Group / NACL** | Network Security Group (NSG) | [PART 6](#part-6) |
| **NAT Gateway** | NAT Gateway | [PART 7](#part-7) |
| **EC2** | Virtual Machines | [PART 8](#part-8) |
| **Auto Scaling Group** | VM Scale Sets (VMSS) | [PART 9](#part-9) |
| **S3** | Storage Account (Blob Storage) | [PART 10](#part-10) |
| **EFS / FSx** | Azure Files | [PART 11](#part-11) |
| **RDS** | Azure SQL Database (and Azure Database for MySQL / PostgreSQL) | [PART 12](#part-12) |
| **ELB – NLB** | Azure Load Balancer | [PART 13](#part-13) |
| **ELB – ALB + WAF** | Application Gateway (+ WAF) | [PART 14](#part-14) |
| **Route 53** | Azure DNS (+ Traffic Manager for routing policies) | [PART 15](#part-15) |
| **AWS Network Firewall** | Azure Firewall | [PART 16](#part-16) |
| **Site-to-Site VPN / Client VPN** | VPN Gateway | [PART 17](#part-17) |
| **PrivateLink / VPC Endpoints** | Private Link (Private Endpoint) | [PART 18](#part-18) |
| **Secrets Manager / KMS / ACM** | Key Vault | [PART 19](#part-19) |
| **Elastic Beanstalk** | App Service | [PART 20](#part-20) |
| **Lambda** | Azure Functions | [PART 21](#part-21) |
| **ECR** | Container Registry (ACR) | [PART 22](#part-22) |
| **EKS** | Kubernetes Service (AKS) | [PART 23](#part-23) |
| **CloudWatch / CloudTrail / X-Ray** | Azure Monitor (Metrics, Logs, Activity Log, Application Insights) | [PART 24](#part-24) |
| **AWS Backup** | Azure Backup | [PART 25](#part-25) |
| **CodePipeline / CodeBuild / CodeDeploy** | Azure DevOps (Pipelines, Repos) | [PART 26](#part-26) |
| **DynamoDB** | Cosmos DB (also Table Storage for simple cases) | ➕ Not covered (see section 1.8) |
| **CloudFront** | Front Door / Azure CDN | ➕ Not covered (see section 1.8) |
| **API Gateway** | API Management | ➕ Not covered (see section 1.8) |
| **SQS** | Queue Storage / Service Bus | ➕ Queue Storage in PART 10 |
| **SNS** | Event Grid / Service Bus Topics / Action Groups | ➕ Action Groups in PART 24 |
| **Direct Connect** | ExpressRoute | ➕ Compared in PART 17 |

---

<a name="sec-1-4"></a>
## 1.4 🔤 Terminology Map

| 🟠 AWS Word | 🔵 Azure Word |
| --- | --- |
| Account | Subscription (inside a Tenant) |
| AWS Organizations / OU | Management Group |
| Region / Availability Zone | Region / Availability Zone |
| ARN | Resource ID |
| IAM User / Group | Entra User / Group |
| IAM Role (for services) | Managed Identity / Service Principal |
| IAM Policy | Azure RBAC Role (+ Azure Policy for rules) |
| Tags | Tags |
| AMI | Image (Marketplace / Compute Gallery) |
| Instance type (`t3.micro`) | VM size (`Standard_B2s`) |
| EBS volume | Managed Disk |
| Instance store | Temporary disk |
| Key pair | SSH key |
| User data | Custom data / cloud-init |
| ENI | NIC |
| Elastic IP | Static Public IP |
| Launch Template | VMSS model |
| Target Group | Backend Pool |
| Health check | Health probe |
| S3 bucket | Blob container (inside a Storage Account) |
| Presigned URL | SAS token |
| Security Group | NSG (+ Application Security Group) |
| CloudWatch Alarm | Alert rule + Action Group |
| CloudTrail | Activity Log |
| Systems Manager Session Manager | Azure Bastion / Run Command |

---

<a name="sec-1-5"></a>
## 1.5 ⌨️ CLI Command Map

| 🟠 AWS CLI | 🔵 Azure CLI |
| --- | --- |
| `aws configure` | `az login` |
| `aws sts get-caller-identity` | `az account show` |
| `aws ec2 run-instances` | `az vm create` |
| `aws ec2 stop-instances` | `az vm deallocate` (to stop compute billing) |
| `aws ec2 describe-instances` | `az vm list -d -o table` |
| `aws s3 cp file s3://bucket/` | `az storage blob upload` or `azcopy copy` |
| `aws s3 ls` | `az storage blob list` |
| `aws iam create-user` | `az ad user create` |
| `aws iam attach-user-policy` | `az role assignment create` |
| `aws cloudformation deploy` | `az deployment group create` |
| `aws ecr get-login-password` | `az acr login` |
| `aws eks update-kubeconfig` | `az aks get-credentials` |
| `aws rds create-db-instance` | `az sql server create` + `az sql db create` |
| `aws logs filter-log-events` | `az monitor log-analytics query` |
| `aws lambda invoke` | `func start` locally / HTTP call to the Function App |
| `--region ap-south-1` | `--location centralindia` |
| (no equivalent) | `az group create` (Resource Group first!) |

---

<a name="sec-1-6"></a>
## 1.6 🏗️ Same Architecture on AWS and Azure

```text
🟠 AWS                                   🔵 Azure
Route 53                          →      Azure DNS
ALB + WAF                         →      Application Gateway (WAF)
Auto Scaling Group + EC2          →      VM Scale Set  (or App Service / AKS)
RDS (private subnet)              →      Azure SQL + Private Endpoint
S3 + VPC Gateway Endpoint         →      Storage Account + Private Endpoint
Secrets Manager                   →      Key Vault
IAM Role on EC2                   →      Managed Identity
VPC + Subnets + SG + NACL         →      VNet + Subnets + NSG
NAT Gateway                       →      NAT Gateway
CloudWatch + CloudTrail           →      Azure Monitor + Activity Log
AWS Backup                        →      Azure Backup
CloudFormation                    →      ARM / Bicep
CodePipeline + ECR + EKS          →      Azure DevOps + ACR + AKS
```

---

<a name="sec-1-7"></a>
## 1.7 ⚠ 10 Traps for AWS Engineers in Azure

| # | ⚠ Trap | ✅ What to Remember |
| --- | --- | --- |
| 1 | Creating resources without a Resource Group | Create the **Resource Group first**; deleting it deletes everything inside |
| 2 | Stopping a VM to save money | Use **Deallocate**, not only Stop |
| 3 | Looking for an Internet Gateway | There is none; use **public IP / NAT Gateway** for internet |
| 4 | Thinking a subnet belongs to one AZ | Subnets span **all AZs**; AZ is chosen on the resource |
| 5 | Expecting NACL + SG | Use **NSG** (stateful); attach to subnet or NIC |
| 6 | Looking for IAM policy JSON | Azure uses **RBAC role assignments** at a scope |
| 7 | Confusing Entra roles with Azure roles | **Entra roles** = directory; **Azure RBAC** = resources |
| 8 | Owner role can read blob data | Data needs **data-plane roles** (e.g. Storage Blob Data Reader) |
| 9 | Using the same bucket name idea | Storage Account names are **global, 3–24 lowercase letters and numbers** |
| 10 | Peering expecting transit | VNet peering is **not transitive** (same as VPC peering) |

---

<a name="sec-1-8"></a>
## 1.8 ➕ Azure Services You Will Meet That Are Not in These Notes

| 🔵 Azure Service | 🟠 Like AWS | 💡 Use |
| --- | --- | --- |
| Cosmos DB | DynamoDB | Global NoSQL database |
| Front Door / CDN | CloudFront | Global entry, CDN, WAF |
| API Management | API Gateway | Publish and secure APIs |
| Service Bus / Event Grid / Event Hubs | SQS, SNS / EventBridge / Kinesis | Messaging and events |
| ExpressRoute | Direct Connect | Private dedicated line |
| Virtual WAN | Transit Gateway | Large hub-and-spoke networks |
| Azure Bastion | Session Manager | Secure VM access |
| Container Apps / Container Instances | App Runner / Fargate | Serverless containers |
| Logic Apps | Step Functions | Workflow automation |
| Microsoft Defender for Cloud | Security Hub / GuardDuty | Security posture and threat detection |

---

<a name="sec-1-9"></a>
## 1.9 📌 AWS → Azure Quick Revision

- **Account → Subscription**, plus a **Tenant** (Entra ID) above it and **Resource Groups** below it
- **IAM → Entra ID + Azure RBAC**, **IAM Role → Managed Identity**
- **VPC → VNet**, **SG / NACL → NSG**, **no IGW**, **subnets span AZs**
- **EC2 → VM**, **ASG → VMSS**, **EBS → Managed Disk**, **S3 → Blob in a Storage Account**
- **RDS → Azure SQL**, **Lambda → Functions**, **Beanstalk → App Service**
- **ELB → Load Balancer (L4) + Application Gateway (L7)**, **Route 53 → DNS + Traffic Manager**
- **CloudWatch → Azure Monitor**, **CloudFormation → ARM / Bicep**
- **Stop → Deallocate** to stop compute billing

---

<a name="sec-1-10"></a>
## 1.10 🧠⚡ AWS → Azure One-Line Memory

| 🟠 AWS | 🔵 Azure | 🧠 Easy Memory |
| --- | --- | --- |
| Account | Subscription | Billing and access box |
| IAM Role | Managed Identity | Password-free identity |
| VPC | VNet | Your private network |
| Security Group | NSG | Rule list on a subnet / NIC |
| EC2 | VM | Rented server |
| S3 bucket | Blob container | Object folder |
| CloudFormation | ARM / Bicep | Infrastructure as Code |
| CloudWatch | Azure Monitor | Health check center |

---

<a name="sec-1-11"></a>
## 1.11 🗺️ AWS → Azure Learning Map

```text
Your AWS Knowledge
 ├── Identity    → IAM → Entra ID + RBAC
 ├── Network     → VPC, SG, NACL, NAT → VNet, NSG, NAT Gateway
 ├── Compute     → EC2, ASG, Lambda, Beanstalk → VM, VMSS, Functions, App Service
 ├── Storage/DB  → S3, EFS, RDS → Storage Account, Azure Files, SQL
 ├── Traffic     → ELB, Route 53 → Load Balancer, App Gateway, DNS
 └── Operations  → CloudWatch, CloudFormation → Monitor, ARM / Bicep
```

---

<a name="sec-1-12"></a>
## 1.12 ⭐ AWS → Azure Final Memory

```text
Where is my AWS "account" in Azure?          → Subscription (+ Tenant)
Where is my IAM Role for EC2 in Azure?       → Managed Identity
Where is my Internet Gateway in Azure?       → There is none (public IP / NAT Gateway)
How do I stop a VM and stop paying?          → Deallocate
```

> **Same cloud ideas, new names: map the name first, then learn the Azure difference.**

---

<a name="part-2"></a>
# ☁️ PART 2 — AZURE BASICS — Cloud and Azure Introduction

> **Azure = Microsoft's Cloud Platform: Rent IT Services Instead of Buying Hardware**

---

<a name="sec-2-1"></a>
## 2.1 ☁️ What is Microsoft Azure?

> **Azure = Microsoft's Cloud Computing Platform**

Microsoft Azure is a **cloud platform** that gives us **computing, storage, networking, database, security and DevOps services over the internet**, on **pay-as-you-go** pricing.

Instead of buying servers and keeping them in our own office, we **rent them from Microsoft's data centers** around the world.

### 🔹 We can use Azure to:

- 🖥️ Run virtual machines, web apps and containers.
- 🗄️ Store files and databases.
- 🌐 Build private networks and connect them to our office.
- 🔐 Protect secrets and control who can access what.
- 🚀 Build, test and deploy applications automatically.

### ⚙️ It Provides components such as:

- 🏢 Subscriptions and Resource Groups
- 🌍 Regions and Availability Zones
- 🧰 200+ services (Compute, Storage, Networking, Database, Security, DevOps ...)
- 🔑 Microsoft Entra ID (identity)

to build and run applications without owning hardware.

#### 🏗 Azure Basic Flow

```text
👩‍💻 User / Admin
      │  Portal / CLI / PowerShell
      ▼
🔑 Microsoft Entra ID (who are you?)
      │
      ▼
⚙️ Azure Resource Manager (deploy and manage)
      │
      ▼
☁️ Azure Services in a Region
   (VM • App Service • SQL • Storage ...)
```

#### 🧠 Easy Memory

> **Azure = Rent IT Infrastructure from Microsoft Instead of Buying It**

#### ⚠ Important

> **You pay only for what you use, so always delete unused resources.**

---

<a name="sec-2-2"></a>
## 2.2 🤔 Why Do We Use Azure?

Suppose a company wants to launch a web application.

### ❌ Without Cloud

```text
💸 Buy Servers, Storage and Network Devices
            ↓
⏳ Wait Weeks for Setup
            ↓
🔧 Maintain Hardware, Power, Cooling
            ↓
📉 Servers Idle Most of the Time
```

### ✅ With Azure

```text
🖱️ Create Resources in Minutes
 ↓
📈 Scale Up or Down When Needed
 ↓
💰 Pay Only for Usage
 ↓
🌍 Deploy Near Your Users
```

#### ⭐ Main Reasons

- ⚡ Fast: resources ready in minutes
- 📈 Scalable: grow or shrink on demand
- 💰 Cost-effective: no upfront hardware cost
- 🔐 Secure: built-in security and compliance tools
- 🌍 Global: many regions worldwide
- 🏢 Hybrid-friendly: works well with on-premises Windows and Microsoft tools

---

<a name="sec-2-3"></a>
## 2.3 🧩 Cloud Service Models

| 🧩 Model | 💡 Meaning | 🛠️ You Manage | 📌 Azure Example |
| --- | --- | --- | --- |
| **IaaS** | Infrastructure as a Service | OS, runtime, app, data | Virtual Machines |
| **PaaS** | Platform as a Service | App and data only | App Service, SQL Database |
| **SaaS** | Software as a Service | Only use the software | Microsoft 365 |
| **FaaS / Serverless** | Run code without servers | Only code | Azure Functions |

```text
More Control  ◄──────────────────────────────►  Less Work
   IaaS                  PaaS                  SaaS
(Virtual Machine)   (App Service)          (Microsoft 365)
```

#### 🧠 Easy Memory

> **IaaS = Rent the Kitchen, PaaS = Rent the Kitchen and Chef's Tools, SaaS = Order Ready Food**

---

<a name="sec-2-4"></a>
## 2.4 🌍 Azure Global Infrastructure

| 🌍 Term | 💡 Meaning |
| --- | --- |
| **Geography** | Area of the world with data rules (e.g. India, Europe, United States) |
| **Region** | A set of data centers in one area (e.g. Central India, East US) |
| **Region Pair** | Two regions in the same geography used for disaster recovery |
| **Availability Zone (AZ)** | Separate data center inside a region with its own power, cooling and network |

```text
🌍 Geography
   └── 📍 Region (e.g. Central India)
         ├── 🏢 Availability Zone 1
         ├── 🏢 Availability Zone 2
         └── 🏢 Availability Zone 3
```

#### ✅ How to Choose a Region

- 📍 Close to your users (low latency)
- 📜 Meets data rules (data stays in the country)
- 💰 Price of services
- 🧰 Needed service is available there

---

<a name="sec-2-5"></a>
## 2.5 🖥️ Ways to Access Azure

| 🖥️ Method | 💡 Use |
| --- | --- |
| 🌐 **Azure Portal** | Web console, easy for beginners (`portal.azure.com`) |
| ⌨️ **Azure CLI** | Commands: `az ...` |
| 🪟 **Azure PowerShell** | PowerShell commands |
| ☁️ **Cloud Shell** | CLI / PowerShell inside the browser, no install |
| 📜 **ARM Template / Bicep** | Infrastructure as Code |
| 🔌 **REST API / SDKs** | Use from programs |

First commands with Azure CLI:

```bash
az login                       # sign in
az account show                # current subscription
az account list -o table       # all subscriptions
az account set --subscription "<name-or-id>"
az group list -o table         # resource groups
```

---

<a name="sec-2-6"></a>
## 2.6 🏢 Azure Hierarchy: Management Group → Subscription → Resource Group → Resource

```text
🏛️ Management Group  (group many subscriptions, apply policy)
   └── 💳 Subscription  (billing and access boundary)
         └── 🗂️ Resource Group  (folder for related resources)
               └── 🧩 Resource  (VM, SQL Database, Storage ...)
```

| Level | Meaning |
| --- | --- |
| 🏛️ Management Group | Organize many subscriptions together |
| 💳 Subscription | Unit of billing and limits |
| 🗂️ Resource Group | Logical container; delete the group to delete everything inside |
| 🧩 Resource | A single service instance |

#### ⚠ Important

> **Every resource must be in exactly one resource group.**

> **Access (RBAC) and policy given at a higher level flows down to lower levels.**

---

<a name="sec-2-7"></a>
## 2.7 🔑 Identity Basics: Microsoft Entra ID and RBAC

- 🔑 **Microsoft Entra ID** (earlier called Azure Active Directory) = cloud identity service for users, groups and apps
- 👤 **User / Group / Service Principal / Managed Identity** = who can get access
- 🛡️ **RBAC (Role-Based Access Control)** = what they can do on which scope

```text
Who?  (user / group / managed identity)
  +
What? (role: Owner / Contributor / Reader)
  +
Where? (scope: subscription / resource group / resource)
  =
🔐 Role Assignment
```

| Role | Meaning |
| --- | --- |
| **Owner** | Full access + can give access to others |
| **Contributor** | Create and manage resources, cannot give access |
| **Reader** | View only |

```bash
az role assignment create --assignee user@example.com \
  --role "Reader" --resource-group my-rg
```

> 🧠 Best practice: give the **least privilege** and use **groups** instead of single users.

---

<a name="sec-2-8"></a>
## 2.8 🤝 Shared Responsibility Model

```text
┌───────────────────────────────────────────────┐
│ 👤 Customer: Data, Accounts, Access, App       │
├───────────────────────────────────────────────┤
│ 🤝 Shared: OS patches (IaaS), Network controls │
├───────────────────────────────────────────────┤
│ ☁️ Microsoft: Data centers, Hardware, Network, │
│    Host and Physical Security                  │
└───────────────────────────────────────────────┘
```

| Service Type | Customer Responsible For |
| --- | --- |
| IaaS (VM) | OS, patches, firewall, app, data |
| PaaS (App Service, SQL) | App code, data, access |
| SaaS | Data and user access |

---

<a name="sec-2-9"></a>
## 2.9 💰 Azure Pricing Basics

| 💰 Option | Meaning |
| --- | --- |
| **Pay-as-you-go** | Pay per use, no commitment |
| **Reserved Instances** | 1 or 3 year commitment for lower price |
| **Savings Plan** | Commit to hourly spend for a discount |
| **Spot** | Very cheap, but Azure can take the capacity back |
| **Azure Hybrid Benefit** | Use your existing Windows / SQL licenses for a lower price |
| **Free Account** | Free credits and some free services for learning |

#### ✅ Cost Saving Tips

- 🗑️ Delete unused resources and resource groups
- ⏸️ Stop (deallocate) VMs when not needed
- 📏 Choose the right size
- 🏷️ Use **tags** and **Cost Management + Billing** budgets and alerts

---

<a name="sec-2-10"></a>
## 2.10 📚 Services Covered in These Notes

| 🏷️ Group | 🧰 Services |
| --- | --- |
| 🛠️ Management | Azure Resource Manager |
| 🖥️ Compute | Virtual Machine Scale Sets, App Service, Functions |
| 🌐 Networking | Load Balancer, Application Gateway, DNS, Firewall, VPN Gateway, Private Link |
| 🔐 Security | Key Vault |
| 🗄️ Storage and Database | Azure Files, SQL Database |
| 🐳 Containers | Container Registry, Kubernetes Service |
| 📊 Operations | Monitor, Backup |
| 🚀 DevOps | Azure DevOps |

---

<a name="sec-2-11"></a>
## 2.11 📌 Azure Basics Quick Revision

- Azure = Microsoft's cloud, **pay-as-you-go**
- Models: **IaaS, PaaS, SaaS** (+ Serverless)
- Geography → **Region** → **Availability Zone**
- Hierarchy: **Management Group → Subscription → Resource Group → Resource**
- **Entra ID** = identity, **RBAC** = permissions (Who + What + Where)
- Access: Portal, CLI, PowerShell, Cloud Shell, ARM / Bicep
- Customer secures **data and access**, Microsoft secures **data centers**

---

<a name="sec-2-12"></a>
## 2.12 🧠⚡ Azure Basics One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| ☁️ **Azure** | Microsoft's rented cloud |
| 📍 **Region** | City-level group of data centers |
| 🏢 **Availability Zone** | Separate data center inside a region |
| 💳 **Subscription** | Billing and access boundary |
| 🗂️ **Resource Group** | Folder for related resources |
| 🔑 **Entra ID** | Identity service |
| 🛡️ **RBAC** | Who can do what, where |

---

<a name="sec-2-13"></a>
## 2.13 🗺️ Azure Basics Learning Map

```text
Azure Basics
 ├── Cloud       → IaaS, PaaS, SaaS
 ├── Infra       → Geography, Region, Availability Zone
 ├── Structure   → Management Group, Subscription, Resource Group
 ├── Identity    → Entra ID, RBAC
 ├── Access      → Portal, CLI, Cloud Shell
 └── Cost        → Pay-as-you-go, Reserved, Spot
```

---

<a name="sec-2-14"></a>
## 2.14 ⭐ Azure Basics Final Memory

```text
Where do resources live?               → In a Resource Group inside a Subscription
Where do they run?                     → In a Region (optionally across Availability Zones)
Who can access them?                   → Decided by Entra ID + RBAC
How are they billed?                   → Per subscription, pay-as-you-go
```

> **Azure gives us ready cloud services in many regions, and we pay only for what we use.**

---

<a name="part-3"></a>
# 🔑 PART 3 — Microsoft Entra ID — Identity and Access Management

> **Entra ID = Who You Are. RBAC = What You Can Do.**

---

<a name="sec-3-1"></a>
## 3.1 🔑 What is Microsoft Entra ID?

> **Entra ID = Microsoft's Cloud Identity and Access Management Service**

Microsoft Entra ID (earlier called **Azure Active Directory / Azure AD**) is the **identity service** of Microsoft cloud. It **stores users, groups and applications, and decides who can sign in and what they can reach**.

### 🔹 We can use Entra ID to:

- 👤 Create and manage **users and groups**.
- 🔐 Let people **sign in** to Azure, Microsoft 365 and thousands of apps (**SSO**).
- 🛡️ Add **MFA** and **Conditional Access** rules.
- 🪪 Give apps and Azure resources an identity (**Service Principal / Managed Identity**).
- 🤝 Invite **external guests** (partners, vendors).

### ⚙️ It Provides components such as:

- 🏢 Tenant (Directory)
- 👤 Users and 👥 Groups
- 📱 App Registrations and Enterprise Applications
- 🪪 Managed Identities
- 🛡️ MFA, Conditional Access, PIM

to control identity and access for people and applications.

#### 🏗 Entra ID Basic Flow

```text
👤 User  ──sign in──►  🔑 Microsoft Entra ID
                          │  ✅ password + 🛡️ MFA + 📏 Conditional Access
                          ▼
                    🎟️ Token (proof of identity)
                          │
        ┌─────────────────┼──────────────────┐
        ▼                 ▼                  ▼
   ☁️ Azure Portal    📧 Microsoft 365    🧩 Your App / SaaS
        (then 🛡️ RBAC decides what the user can do)
```

#### 🧠 Easy Memory

> **Entra ID = The ID Card Office of Microsoft Cloud**

#### ⚠ Important

> **Entra ID roles and Azure RBAC roles are different. Entra roles manage the directory (users, apps). Azure RBAC roles manage Azure resources (VMs, storage).**

---

<a name="sec-3-2"></a>
## 3.2 🤔 Why Do We Use Entra ID?

### ❌ Without Central Identity

```text
🔑 Separate Username and Password for Every App
            ↓
📝 Passwords Reused and Forgotten
            ↓
🕳️ Hard to Remove Access When Someone Leaves
```

### ✅ With Entra ID

```text
👤 One Identity for All Apps (SSO)
 ↓
🛡️ MFA and Conditional Access Protect Sign-ins
 ↓
🗑️ Disable One Account = Access Removed Everywhere
 ↓
📜 Sign-in and Audit Logs
```

#### ⭐ Main Reasons

- 🔐 Strong, central security (MFA, passwordless)
- 🔁 Single Sign-On to cloud and on-premises apps
- 🪪 Password-free identity for Azure services (Managed Identity)
- 🏢 Hybrid support with on-premises Active Directory
- 📜 Audit and sign-in logs
- 🤝 Easy external collaboration

---

<a name="sec-3-3"></a>
## 3.3 🧰 What Does Entra ID Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 👤 Identities | Users, groups, guests, devices |
| 🔁 SSO | One sign-in for many apps |
| 🛡️ MFA | Second proof (app, SMS, FIDO2 key) |
| 📏 Conditional Access | Rules: "require MFA outside office network" |
| 🔑 Passwordless | Authenticator app, Windows Hello, FIDO2 |
| 🪪 App identities | Service principals, managed identities |
| 🧑‍⚖️ PIM | Just-in-time privileged roles |
| 🔁 Hybrid | Sync from on-premises AD |

---

<a name="sec-3-4"></a>
## 3.4 🔄 Entra ID vs AWS IAM (Know It From AWS)

| 🟠 AWS IAM | 🔵 Azure |
| --- | --- |
| Account root user | Global Administrator (tenant admin) |
| IAM User / Group | Entra User / Group |
| IAM Role (assumed by EC2 / Lambda) | **Managed Identity** / Service Principal |
| IAM Policy (JSON, attached to identity) | **Azure RBAC role assignment** (Who + Role + Scope) |
| AWS Organizations SCP | Azure Policy + Management Groups |
| IAM Identity Center (SSO) | Entra ID SSO |
| STS temporary credentials | Access tokens |
| MFA | MFA + Conditional Access |

### ⚡ Key Differences

- 🏢 IAM lives **inside each AWS account**. Entra ID is **one directory for the whole tenant**, shared by many subscriptions.
- 🎯 AWS policies list allowed actions in JSON. Azure uses **ready roles** (Owner, Contributor, Reader) assigned at a **scope** (management group → subscription → resource group → resource).
- 🚫 AWS IAM supports explicit **Deny**. Azure RBAC is **allow-based**; guardrails come from **Azure Policy**.
- 🪪 AWS "instance profile" ≈ Azure **managed identity** on the VM.

#### 🧠 Easy Memory

> **IAM = Entra ID (who) + Azure RBAC (what and where)**

---

<a name="sec-3-5"></a>
## 3.5 🏢 Tenant, Directory and Subscription

```text
🏢 Entra ID Tenant (contoso.onmicrosoft.com)  ← the identity directory
        │ trusts
        ├── 💳 Subscription A
        └── 💳 Subscription B       ← resources and billing
```

| Term | Meaning |
| --- | --- |
| 🏢 **Tenant** | One dedicated Entra ID instance for an organization |
| 📁 **Directory** | The users, groups and apps inside a tenant |
| 💳 **Subscription** | Billing and resource boundary; **trusts one tenant** |
| 🌐 **Domain** | `contoso.onmicrosoft.com` or your custom domain |

---

<a name="sec-3-6"></a>
## 3.6 👤 Identity Types

| Identity | Meaning | Example |
| --- | --- | --- |
| 👤 **User** | A person | `ravi@contoso.com` |
| 👥 **Group** | Set of users (assign access to groups) | `DevOps-Team` |
| 🤝 **Guest (B2B)** | External person invited to your tenant | Vendor staff |
| 📱 **App registration** | App definition in the tenant | Your web app |
| 🤖 **Service principal** | The app's identity inside a tenant | CI pipeline identity |
| 🪪 **Managed identity** | Auto-managed service principal for an Azure resource | A web app reading Key Vault |

### 🔹 Group Types

| Group | Use |
| --- | --- |
| **Security group** | Give access to resources |
| **Microsoft 365 group** | Teams, mailbox, shared files |
| **Dynamic group** | Membership by rule, e.g. `department = IT` |

---

<a name="sec-3-7"></a>
## 3.7 🪪 Managed Identity (Very Important)

A **managed identity** gives an Azure resource an Entra identity **without any password or secret to manage**.

| Type | Meaning |
| --- | --- |
| **System-assigned** | Tied to one resource; deleted with it |
| **User-assigned** | Separate resource; reusable by many resources |

```text
🌐 Web App (managed identity)  ──►  🔐 Key Vault / 🗄️ SQL / 🪣 Storage
                 no password in code ✅
```

```bash
az webapp identity assign -g my-rg -n my-webapp
az identity create -g my-rg -n my-user-identity     # user-assigned
```

---

<a name="sec-3-8"></a>
## 3.8 ⚙️ Basic Management (CLI)

```bash
# Users
az ad user create --display-name "Ravi Kumar" \
  --user-principal-name ravi@contoso.onmicrosoft.com --password '<TempP@ss1>'
az ad user list --query "[].{Name:displayName, UPN:userPrincipalName}" -o table

# Groups
az ad group create --display-name DevOps-Team --mail-nickname devops-team
az ad group member add --group DevOps-Team --member-id <user-object-id>

# Give the group access to a resource group (Azure RBAC)
az role assignment create --assignee <group-object-id> \
  --role Contributor --resource-group my-rg

# App / service principal for automation
az ad sp create-for-rbac --name my-pipeline-sp \
  --role Contributor --scopes /subscriptions/<sub-id>/resourceGroups/my-rg
```

> 💡 For pipelines, prefer **workload identity federation** or **managed identity** over client secrets.

---

<a name="sec-3-9"></a>
## 3.9 🛡️ MFA, Passwordless and Conditional Access

| Feature | Meaning |
| --- | --- |
| 🛡️ **MFA** | Password + second factor |
| 🔑 **Passwordless** | Microsoft Authenticator, Windows Hello, FIDO2 security key |
| 🔁 **SSPR** | Users reset their own passwords |
| 📏 **Conditional Access** | If (user, app, location, device, risk) then (allow / block / require MFA) |
| ⚙️ **Security defaults** | Basic free protections for small tenants |

```text
Rule example:
IF   user = Admins  AND  app = Azure Portal
THEN require MFA  AND  compliant device
```

---

<a name="sec-3-10"></a>
## 3.10 🧑‍⚖️ Roles: Entra Roles vs Azure RBAC

| Point | 🔑 Entra ID Roles | 🛡️ Azure RBAC Roles |
| --- | --- | --- |
| Controls | The directory (users, groups, apps) | Azure resources (VMs, storage, ...) |
| Examples | Global Administrator, User Administrator | Owner, Contributor, Reader |
| Scope | Tenant | Management group / subscription / resource group / resource |

- 🧑‍⚖️ **PIM (Privileged Identity Management)**: give admin roles **only when needed**, with approval and time limit.
- 🎯 Always follow **least privilege**.

---

<a name="sec-3-11"></a>
## 3.11 🏷️ Licensing Levels

| Edition | Highlights |
| --- | --- |
| **Free** | Users, groups, SSO, basic security reports |
| **P1** | Conditional Access, dynamic groups, hybrid features |
| **P2** | Identity Protection, PIM |

> 🧠 Some features (like Conditional Access and PIM) need paid licenses.

---

<a name="sec-3-12"></a>
## 3.12 🔁 Hybrid Identity and Other Services

| Service | Use |
| --- | --- |
| 🔁 **Entra Connect** | Sync users from on-premises Active Directory |
| 🖥️ **Entra Domain Services** | Managed AD domain (LDAP, Kerberos) for legacy apps in Azure |
| 🤝 **B2B** | Invite external users |
| 🛍️ **External ID (customer identities)** | Sign-in for customers of your apps |

---

<a name="sec-3-13"></a>
## 3.13 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| User cannot sign in | Check sign-in logs for the exact error and Conditional Access result |
| `AuthorizationFailed` in Azure | No Azure RBAC role on that scope (Entra role is not enough) |
| Cannot see subscription | Wrong tenant / directory selected |
| MFA prompt loop / blocked | Conditional Access policy conditions |
| App cannot get a token | Wrong permissions / admin consent missing |
| Secret expired | Rotate it, or use managed identity / federation |

Use **Entra admin center → Sign-in logs / Audit logs**.

---

<a name="sec-3-14"></a>
## 3.14 🏗️ Real Example: Secure Access for a DevOps Team

### 🎯 Requirement

A DevOps team needs **access to one resource group**, with **MFA**, and a pipeline must deploy **without stored passwords**.

### 🏗 Architecture

```text
👥 Group "DevOps-Team" ──RBAC: Contributor──► 🗂️ rg-app-prod
🛡️ Conditional Access: MFA required for Azure Portal
🚀 Pipeline ──(workload identity federation / service principal)──► 🗂️ rg-app-prod
🌐 App Service ──(managed identity)──► 🔐 Key Vault
```

### 🪜 Steps to Build It

```text
1. Create group DevOps-Team and add the engineers
2. Assign Contributor on rg-app-prod to the group (not to individuals)
3. Create a Conditional Access policy requiring MFA for admins
4. Create a service principal / federated identity for the pipeline
5. Enable managed identity on the web app and grant Key Vault access
6. ✅ No shared passwords; access is by group and can be removed in one place
```

### ✅ Why This Is Better

| ❌ Shared Accounts and Passwords | ✅ Entra ID |
| --- | --- |
| Shared logins | Individual identities |
| Passwords in config | Managed identity |
| Manual access removal | Remove from group |
| No sign-in visibility | Sign-in logs |

---

<a name="sec-3-15"></a>
## 3.15 📌 Entra ID Quick Revision

- Entra ID = **cloud identity service** (formerly Azure AD)
- **Tenant** = directory; **Subscription** trusts one tenant
- Identities: **user, group, guest, app registration, service principal, managed identity**
- **Managed identity** = password-free identity for Azure resources
- **MFA, Conditional Access, passwordless** protect sign-ins
- **Entra roles** (directory) ≠ **Azure RBAC roles** (resources)
- **PIM** = just-in-time admin access
- **Entra Connect** syncs on-premises AD

---

<a name="sec-3-16"></a>
## 3.16 🧠⚡ Entra ID One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🔑 **Entra ID** | Microsoft cloud ID card office |
| 🏢 **Tenant** | Your organization's directory |
| 🪪 **Managed Identity** | Password-free ID for Azure resources |
| 🤖 **Service Principal** | App's identity |
| 🛡️ **MFA** | Second lock on sign-in |
| 📏 **Conditional Access** | If-then sign-in rules |
| 🧑‍⚖️ **PIM** | Admin rights only when needed |

---

<a name="sec-3-17"></a>
## 3.17 🗺️ Entra ID Learning Map

```text
Microsoft Entra ID
 ├── Basics      → What, Why, Tenant, Directory
 ├── Identities  → Users, Groups, Guests, Apps, Managed Identity
 ├── Sign-in     → SSO, MFA, Passwordless, SSPR
 ├── Control     → Conditional Access, Roles, PIM
 ├── Azure       → Azure RBAC (who + role + scope)
 └── Hybrid      → Entra Connect, Domain Services, B2B
```

---

<a name="sec-3-18"></a>
## 3.18 ⭐ Entra ID Final Memory

```text
Who signs in to Azure and Microsoft 365?      → Microsoft Entra ID
Give an Azure resource a password-free ID?    → Managed Identity
Control what a user can do on resources?      → Azure RBAC
Require MFA in some situations?               → Conditional Access
```

> **Entra ID proves who you are, and RBAC decides what you can do in Azure.**

---

<a name="part-4"></a>
# ⚙️ PART 4 — Azure Resource Manager — Deployment and Management Layer

> **ARM = The Control Layer Behind Every Azure Request (Templates and Bicep)**

---

<a name="sec-4-1"></a>
## 4.1 ⚙️ What is Azure Resource Manager (ARM)?

> **ARM = The Deployment and Management Layer of Azure**

Azure Resource Manager is the **service behind every Azure request**. Whether we use the Portal, CLI, PowerShell or an SDK, the request goes to ARM, which **checks identity and permissions and then creates, updates or deletes resources**.

### 🔹 We can use ARM to:

- 🗂️ Group resources in **Resource Groups**.
- 📜 Deploy resources using **ARM templates or Bicep** (Infrastructure as Code).
- 🛡️ Apply **RBAC, tags, locks and policies** in one place.
- 🔁 Deploy the same environment many times in the same way.

### ⚙️ It Provides components such as:

- 🗂️ Resource Groups
- 📜 Templates (JSON) and Bicep
- 🏷️ Tags
- 🔒 Resource Locks
- 📏 Azure Policy (rules) and RBAC (access)

to manage Azure in a **consistent and repeatable** way.

#### 🏗 ARM Basic Flow

```text
🌐 Portal   ⌨️ CLI   🪟 PowerShell   📜 Template / Bicep   🔌 SDK / REST
        \      |       |        |          /
         ▼     ▼       ▼        ▼         ▼
            ⚙️ Azure Resource Manager (ARM)
         ┌── 🔑 Authentication (Entra ID)
         ├── 🛡️ Authorization (RBAC)
         └── 📏 Policy, Locks, Tags
                       │
                       ▼
        🧩 Resource Providers (Microsoft.Compute, Microsoft.Network ...)
```

#### 🧠 Easy Memory

> **ARM = Manager Who Receives Every Request and Passes It to the Right Service**

#### ⚠ Important

> **Portal, CLI and templates all use ARM, so the result is the same.**

---

<a name="sec-4-2"></a>
## 4.2 🤔 Why Do We Use ARM?

Suppose a team needs the same environment for Dev, Test and Prod.

### ❌ Without ARM Templates / Bicep

```text
🖱️ Click Resources Manually in the Portal
            ↓
🧩 Each Environment Is Slightly Different
            ↓
😵 Hard to Repeat, Hard to Review
```

### ✅ With ARM Templates / Bicep

```text
📜 Write the Infrastructure Once
 ↓
🔁 Deploy Many Times with Different Parameters
 ↓
🗃️ Keep the File in Git
 ↓
✅ Same Result Every Time
```

#### ⭐ Main Reasons

- 🔁 Repeatable deployments (Dev, Test, Prod)
- 📜 Infrastructure as Code, stored in Git
- 🧩 Dependencies handled automatically (VNet before VM)
- 🛡️ One place for access, tags and locks
- 🧹 Delete a Resource Group to delete everything inside

---

<a name="sec-4-3"></a>
## 4.3 🧰 What Does ARM Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🗂️ Resource Groups | Logical containers for resources |
| 📜 ARM Templates / Bicep | Declarative infrastructure code |
| 🛡️ RBAC | Who can do what at each scope |
| 🏷️ Tags | Labels like `env=prod`, `owner=team-a` |
| 🔒 Locks | Prevent delete (`CanNotDelete`) or change (`ReadOnly`) |
| 📏 Azure Policy | Rules, e.g. "only allow Central India" |
| 🔎 What-If | Preview changes before deployment |

---

<a name="sec-4-4"></a>
## 4.4 🔄 ARM / Bicep vs AWS CloudFormation (Know It From AWS)

| 🟠 CloudFormation | 🔵 ARM / Bicep |
| --- | --- |
| Template (YAML / JSON) | ARM template (JSON) or **Bicep** |
| Stack | **Deployment** to a Resource Group |
| Parameters / Outputs | Parameters / Outputs |
| Change Set | **What-If** |
| Stack deletion | Delete the **Resource Group** |
| Stack Policy / termination protection | **Resource Locks** |
| AWS Config rules / SCP | **Azure Policy** |

### ⚡ Key Differences

- 🗂️ In Azure, the **Resource Group** is a required container, and it is also the common unit for deploy and delete.
- ✨ **Bicep** is easier than raw JSON (similar feel to CloudFormation YAML, but cleaner).
- ⚠ Deployment mode **Complete** can delete resources not in the template. Use **Incremental** (default) normally.

#### 🧠 Easy Memory

> **CloudFormation Stack ≈ Azure Deployment + Resource Group**

---

<a name="sec-4-5"></a>
## 4.5 🗂️ Resource Groups

A **Resource Group** is a container that holds related resources (same lifecycle).

```bash
az group create --name my-rg --location centralindia
az group list -o table
az group show --name my-rg
az resource list --resource-group my-rg -o table
az group delete --name my-rg --yes      # ⚠ deletes everything inside
```

#### ✅ Good Practices

- 🧩 Put resources with the **same lifecycle** in the same group
- 🏷️ Use clear names like `rg-myapp-prod-ci`
- 🌍 Group location only stores metadata; resources can be in other regions

---

<a name="sec-4-6"></a>
## 4.6 📜 ARM Template Structure (JSON)

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "storageName": { "type": "string" }
  },
  "variables": {},
  "resources": [
    {
      "type": "Microsoft.Storage/storageAccounts",
      "apiVersion": "2023-01-01",
      "name": "[parameters('storageName')]",
      "location": "[resourceGroup().location]",
      "sku": { "name": "Standard_LRS" },
      "kind": "StorageV2"
    }
  ],
  "outputs": {}
}
```

| Section | Meaning |
| --- | --- |
| `parameters` | Values given at deployment time |
| `variables` | Values reused inside the template |
| `resources` | What to create |
| `outputs` | Values returned after deployment |

---

<a name="sec-4-7"></a>
## 4.7 ✨ Bicep (Simpler Language)

**Bicep** is a cleaner language that compiles into an ARM template. It is easier to read and write.

```bicep
param storageName string
param location string = resourceGroup().location

resource sa 'Microsoft.Storage/storageAccounts@2023-01-01' = {
  name: storageName
  location: location
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
}

output storageId string = sa.id
```

| 📜 ARM JSON | ✨ Bicep |
| --- | --- |
| Long and noisy | Short and readable |
| Hard to write by hand | Easier with modules and variables |
| Native format | Compiles to JSON |

---

<a name="sec-4-8"></a>
## 4.8 🚀 Deploying a Template

```bash
# Deploy to a resource group
az deployment group create \
  --resource-group my-rg \
  --template-file main.bicep \
  --parameters storageName=mystorage12345

# Preview changes first
az deployment group what-if \
  --resource-group my-rg \
  --template-file main.bicep \
  --parameters storageName=mystorage12345

# Convert Bicep to ARM JSON
az bicep build --file main.bicep
```

| Deployment Mode | Meaning |
| --- | --- |
| **Incremental** (default) | Adds or updates resources, keeps other existing resources |
| **Complete** | Deletes resources in the group that are not in the template ⚠ |

#### 🔹 Deployment Scopes

`Resource Group` • `Subscription` • `Management Group` • `Tenant`

---

<a name="sec-4-9"></a>
## 4.9 🏷️ Tags, 🔒 Locks and 📏 Policy

```bash
# Tag
az group update --name my-rg --tags env=prod owner=team-a

# Lock (prevent accidental delete)
az lock create --name no-delete --lock-type CanNotDelete --resource-group my-rg
```

| Tool | Purpose |
| --- | --- |
| 🏷️ **Tags** | Organize and track cost |
| 🔒 **Lock** | Stop accidental delete / change |
| 📏 **Azure Policy** | Enforce rules (allowed regions, required tags) |
| 🛡️ **RBAC** | Control who can act |

> 🧠 **Policy** checks **what resources may look like**. **RBAC** checks **who can act**.

---

<a name="sec-4-10"></a>
## 4.10 🧩 Resource Providers

Every Azure service belongs to a **resource provider** (a namespace).

| Provider | Services |
| --- | --- |
| `Microsoft.Compute` | Virtual Machines, VM Scale Sets |
| `Microsoft.Network` | Virtual Network, Load Balancer, Firewall |
| `Microsoft.Storage` | Storage Accounts, Azure Files |
| `Microsoft.Web` | App Service, Functions |

```bash
az provider list --query "[?registrationState=='Registered'].namespace" -o tsv
az provider register --namespace Microsoft.ContainerService
```

> If a service does not work in a new subscription, its provider may need to be **registered**.

---

<a name="sec-4-11"></a>
## 4.11 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| `AuthorizationFailed` | No RBAC permission at that scope |
| `ResourceGroupNotFound` | Wrong name or wrong subscription |
| `NoRegisteredProviderFound` | Register the provider |
| Deployment fails midway | Check `az deployment group show` and the Activity Log |
| Name already taken | Some names (storage, web apps) must be globally unique |
| Resources deleted unexpectedly | `Complete` mode was used |

---

<a name="sec-4-12"></a>
## 4.12 🏗️ Real Example: Same Environment for Dev and Prod

### 🎯 Requirement

A team wants **identical Dev and Prod environments** that can be created in minutes.

### 🏗 Architecture

```text
┌────────────┐   ┌────────────┐   ┌──────────────────┐
│ 📜 main.bicep│──►│ ⚙️ ARM       │──►│ 🗂️ rg-app-dev      │
│ (in Git)   │   │            │──►│ 🗂️ rg-app-prod     │
└────────────┘   └────────────┘   └──────────────────┘
      parameters: dev.json / prod.json
```

### 🪜 Steps to Build It

```text
1. Write main.bicep (VNet, App Service, SQL, Key Vault)
2. Create dev.json and prod.json parameter files
3. az deployment group what-if   → check the changes
4. az deployment group create    → deploy
5. Add tags and a CanNotDelete lock on prod
6. ✅ Same code, same result, different parameters
```

### ✅ Why This Is Better

| ❌ Manual Portal Clicks | ✅ ARM / Bicep |
| --- | --- |
| Slow and error-prone | Fast and repeatable |
| Environments drift apart | Environments stay identical |
| No history | Changes are in Git |
| Hard to review | What-if shows the change |

---

<a name="sec-4-13"></a>
## 4.13 📌 ARM Quick Revision

- ARM = **management layer** used by Portal, CLI, PowerShell, SDK and templates
- **Resource Group** = container with the same lifecycle
- **ARM template** (JSON) or **Bicep** = Infrastructure as Code
- Template parts: `parameters`, `variables`, `resources`, `outputs`
- Modes: **Incremental** (safe default) and **Complete** (can delete)
- `what-if` previews a deployment
- **Tags** organize, **Locks** protect, **Policy** enforces rules, **RBAC** controls access

---

<a name="sec-4-14"></a>
## 4.14 🧠⚡ ARM One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| ⚙️ **ARM** | Manager behind every Azure request |
| 🗂️ **Resource Group** | Folder for related resources |
| 📜 **Template** | Blueprint of infrastructure |
| ✨ **Bicep** | Easy way to write templates |
| 🔎 **What-If** | Preview before you deploy |
| 🔒 **Lock** | Stops accidental delete |
| 📏 **Policy** | Rule for what is allowed |

---

<a name="sec-4-15"></a>
## 4.15 🗺️ ARM Learning Map

```text
Azure Resource Manager
 ├── Basics      → What, Why, Flow
 ├── Structure   → Subscription, Resource Group, Resource Providers
 ├── IaC         → ARM Template, Bicep, Parameters, Modules
 ├── Deploy      → az deployment, What-If, Modes, Scopes
 └── Governance  → RBAC, Tags, Locks, Policy
```

---

<a name="sec-4-16"></a>
## 4.16 ⭐ ARM Final Memory

```text
How to create the same environment again?  → ARM template / Bicep
How to preview a deployment?               → what-if
How to stop accidental delete?             → Resource Lock
How to enforce company rules?              → Azure Policy
```

> **ARM is the single control layer of Azure, and templates let us deploy the same infrastructure again and again.**

---

<a name="part-5"></a>
# 🌐 PART 5 — Azure Virtual Network — Your Private Network in Azure

> **VNet = Your Own Private, Isolated Network in the Cloud**

---

<a name="sec-5-1"></a>
## 5.1 🌐 What is Azure Virtual Network (VNet)?

> **VNet = Your Private Network in Azure**

An Azure Virtual Network is a **logically isolated private network in Azure**. Our VMs, AKS nodes and other resources are placed inside a VNet so they can **talk to each other, to the internet and to on-premises networks** securely.

### 🔹 We can use VNet to:

- 🏠 Create a **private network** with our own IP address range.
- 🧩 Split it into **subnets** (web, app, database).
- 🔗 Connect **VNets together** (peering) and connect to **on-premises** (VPN / ExpressRoute).
- 🛡️ Control traffic with **NSGs, route tables and firewalls**.

### ⚙️ It Provides components such as:

- 📐 Address Space (CIDR)
- 🧩 Subnets
- 🔌 Network Interfaces (NIC) and Public IPs
- 🔗 VNet Peering
- 🧭 Route Tables and DNS settings

to build secure, isolated networks.

#### 🏗 VNet Basic Flow

```text
🌍 Internet
     │
┌────▼──────────────────────────────────────────────┐
│ 🌐 VNet  10.0.0.0/16   (one region)               │
│  ┌───────────────┐ ┌───────────────┐ ┌──────────┐ │
│  │ 🧩 web-subnet │ │ 🧩 app-subnet │ │ 🧩 db-   │ │
│  │ 10.0.1.0/24   │ │ 10.0.2.0/24   │ │ subnet   │ │
│  │ 🖥️ VMs        │ │ 🖥️ VMs        │ │10.0.3.0/24│ │
│  └───────────────┘ └───────────────┘ └──────────┘ │
│      🛡️ NSG per subnet      🧭 Route tables       │
└───────────────────────────────────────────────────┘
```

#### 🧠 Easy Memory

> **VNet = Your Own Private Office Building in Microsoft's City, Subnets = Floors**

#### ⚠ Important

> **A VNet belongs to one region and one subscription, but it can span all Availability Zones of that region.**

> **Plan IP ranges carefully. Overlapping ranges cannot be peered or connected by VPN.**

---

<a name="sec-5-2"></a>
## 5.2 🤔 Why Do We Use VNet?

### ❌ Without a VNet

```text
🖥️ Resources Reachable Only via Public IPs
            ↓
🌍 Everything Exposed to the Internet
            ↓
🕳️ No Network Segmentation or Control
```

### ✅ With a VNet

```text
🌐 Private Network with Your Own IPs
 ↓
🧩 Subnets Separate Tiers (web / app / db)
 ↓
🛡️ NSG and Firewall Control Traffic
 ↓
🔗 Private Links to Other Networks
```

#### ⭐ Main Reasons

- 🔒 Isolation and security
- 🧩 Segmentation with subnets
- 🏢 Hybrid connectivity to on-premises
- 🔗 Private communication between Azure services
- 🎛️ Control of IPs, DNS and routing

---

<a name="sec-5-3"></a>
## 5.3 🧰 What Does VNet Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 📐 Address space | Private IP ranges (10.x, 172.16–31.x, 192.168.x) |
| 🧩 Subnets | Smaller network segments |
| 🛣️ Routing | Automatic system routes + your own UDRs |
| 🔗 Peering | Connect VNets privately |
| 🧭 DNS | Azure-provided or custom DNS servers |
| 🛡️ Filtering | NSG, Azure Firewall |
| 🔌 Service/Private access | Service endpoints, Private Link |
| 🌍 Connectivity | VPN Gateway, ExpressRoute |

---

<a name="sec-5-4"></a>
## 5.4 🔄 Azure VNet vs AWS VPC (Know It From AWS)

| 🟠 AWS VPC | 🔵 Azure VNet |
| --- | --- |
| VPC (regional) | VNet (regional) |
| Subnet (**one AZ**) | Subnet (**spans all AZs**) |
| Internet Gateway | **Not needed** (system route to internet; outbound needs NAT GW / public IP) |
| Route Table | Route Table (UDR) |
| Security Group + NACL | NSG |
| VPC Peering (not transitive) | VNet Peering (not transitive; create both ways) |
| Transit Gateway | Virtual WAN / hub-and-spoke |
| NAT Gateway (in public subnet) | NAT Gateway (attached to the subnet) |
| Gateway / Interface Endpoint | Service Endpoint / Private Endpoint |
| Elastic IP | Static Public IP |
| 5 reserved IPs per subnet | 5 reserved IPs per subnet |

### ⚡ Key Differences

- 🧩 In AWS you choose the **AZ when creating a subnet**. In Azure you choose the **zone when creating the resource** (VM, etc.).
- 🚪 There is **no "public subnet" concept**: a resource is public only if it has a public IP (or a public load balancer) and the NSG allows it.
- 🛡️ Filtering is done with **NSG**, not a separate subnet-level stateless NACL.

#### 🧠 Easy Memory

> **VPC = VNet, but no IGW and subnets are not tied to an AZ**

---

<a name="sec-5-5"></a>
## 5.5 📐 IP Addressing and CIDR

Use **private ranges** (RFC 1918):

| Range | Size |
| --- | --- |
| `10.0.0.0/8` | Very large |
| `172.16.0.0/12` | Medium |
| `192.168.0.0/16` | Small |

```text
VNet:     10.0.0.0/16   → 65,536 addresses
Subnet:   10.0.1.0/24   → 256 addresses (251 usable)
```

> ⚠ Azure **reserves 5 IP addresses in each subnet**: network address, default gateway, 2 for Azure DNS, and the broadcast address.

---

<a name="sec-5-6"></a>
## 5.6 🧩 Subnets and Special Subnets

| Subnet Name | Used For |
| --- | --- |
| `GatewaySubnet` | VPN / ExpressRoute gateway |
| `AzureFirewallSubnet` | Azure Firewall (min /26) |
| `AzureBastionSubnet` | Azure Bastion (min /26) |
| `AzureApplicationGatewaySubnet` (any name) | Application Gateway (dedicated subnet) |

> 🧠 These special subnets must follow naming and size rules.

---

<a name="sec-5-7"></a>
## 5.7 ⚙️ Creating a VNet (CLI)

```bash
# VNet with first subnet
az network vnet create -g my-rg -n my-vnet \
  --address-prefixes 10.0.0.0/16 \
  --subnet-name web-subnet --subnet-prefixes 10.0.1.0/24

# More subnets
az network vnet subnet create -g my-rg --vnet-name my-vnet \
  -n app-subnet --address-prefixes 10.0.2.0/24
az network vnet subnet create -g my-rg --vnet-name my-vnet \
  -n db-subnet --address-prefixes 10.0.3.0/24

az network vnet list -o table
az network vnet subnet list -g my-rg --vnet-name my-vnet -o table
```

---

<a name="sec-5-8"></a>
## 5.8 🔗 VNet Peering

**Peering** connects two VNets so they communicate **privately over the Microsoft backbone** (low latency, no gateway needed).

| Type | Meaning |
| --- | --- |
| **VNet peering** | Same region |
| **Global VNet peering** | Different regions |

```bash
az network vnet peering create -g my-rg -n vnetA-to-vnetB \
  --vnet-name vnetA --remote-vnet vnetB --allow-vnet-access
az network vnet peering create -g my-rg -n vnetB-to-vnetA \
  --vnet-name vnetB --remote-vnet vnetA --allow-vnet-access
```

#### ⚠ Important

> **Peering is not transitive. If A↔B and B↔C, then A cannot reach C automatically.**

> **Peering must be created in both directions.**

```text
VNet A ◄──► VNet B ◄──► VNet C      A ✖ C  (need A↔C peering or a hub with firewall / gateway)
```

---

<a name="sec-5-9"></a>
## 5.9 🛣️ Routing

| Route Type | Meaning |
| --- | --- |
| **System routes** | Automatic: within VNet, to internet, peered VNets |
| **User Defined Routes (UDR)** | Your own route table, e.g. `0.0.0.0/0 → Firewall` |
| **BGP routes** | From VPN / ExpressRoute |

```bash
az network route-table create -g my-rg -n spoke-rt
az network route-table route create -g my-rg --route-table-name spoke-rt \
  -n to-fw --address-prefix 0.0.0.0/0 \
  --next-hop-type VirtualAppliance --next-hop-ip-address 10.0.0.4
az network vnet subnet update -g my-rg --vnet-name my-vnet -n app-subnet --route-table spoke-rt
```

---

<a name="sec-5-10"></a>
## 5.10 🚪 Outbound Internet Access

Resources need **an explicit way** to reach the internet:

| Method | Notes |
| --- | --- |
| 🚪 **NAT Gateway** ⭐ | Recommended: shared static outbound IPs for a subnet |
| ⚖️ **Load Balancer outbound rules** | For LB backends |
| 🌍 **Public IP on the VM / NIC** | Per-VM public IP |
| 🔥 **Azure Firewall / NVA via UDR** | Central control |

> ⚠ Azure's old **"default outbound access"** is being retired. Plan an explicit outbound method (NAT Gateway) for new subnets.

---

<a name="sec-5-11"></a>
## 5.11 🔒 Connecting VNets to Services

| Option | Meaning |
| --- | --- |
| 🛣️ **Service endpoints** | Extend VNet identity to a PaaS service (still public IP) |
| 🔌 **Private Endpoint (Private Link)** ⭐ | Private IP for a specific PaaS resource |
| 🔗 **VPN Gateway / ExpressRoute** | Connect to on-premises |
| 🏰 **Azure Bastion** | Secure browser RDP / SSH without public IPs on VMs |

---

<a name="sec-5-12"></a>
## 5.12 🧭 DNS in a VNet

| Option | Meaning |
| --- | --- |
| **Azure-provided DNS** | Default; resolves VM names in the same VNet |
| **Custom DNS servers** | Your DNS VMs / DNS Private Resolver |
| **Azure Private DNS zones** | Private names across linked VNets |

---

<a name="sec-5-13"></a>
## 5.13 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| VMs cannot talk to each other | NSG rules blocking; check effective rules |
| Cannot peer VNets | Overlapping address spaces |
| Peered but traffic fails | Peering not created both ways, or A↔C transitive assumption |
| No internet from VM | No outbound method (NAT Gateway / public IP / firewall) or NSG outbound deny |
| Cannot change address space | Subnets / peerings using it; plan carefully |

Tools: **Network Watcher** (IP flow verify, Next hop, Connection troubleshoot), **Effective routes**, **Effective security rules**.

---

<a name="sec-5-14"></a>
## 5.14 🏗️ Real Example: Three-Tier Network

### 🎯 Requirement

Build a network for **web, app and database tiers** with separate subnets and controlled traffic.

### 🏗 Architecture

```text
🌍 Internet → 🌐 Application Gateway (appgw-subnet)
                      │
        🧩 web-subnet 10.0.1.0/24  (🛡️ NSG: allow 443 from gateway)
                      │
        🧩 app-subnet 10.0.2.0/24  (🛡️ NSG: allow from web only)
                      │
        🧩 db-subnet  10.0.3.0/24  (🛡️ NSG: allow 1433 from app only)
        🚪 NAT Gateway on web + app subnets for outbound updates
```

### 🪜 Steps to Build It

```text
1. Plan non-overlapping ranges (VNet 10.0.0.0/16)
2. Create the VNet and subnets
3. Create NSGs and attach them to each subnet
4. Create a NAT Gateway and attach it for outbound access
5. Deploy resources into the subnets
6. ✅ Only the allowed paths work between tiers
```

### ✅ Why This Is Better

| ❌ Flat Public Network | ✅ VNet with Subnets |
| --- | --- |
| Everything exposed | Private, segmented |
| No tier separation | Web / app / db isolation |
| Hard to control | NSG + routes + firewall |
| No on-premises link | VPN / ExpressRoute ready |

---

<a name="sec-5-15"></a>
## 5.15 📌 VNet Quick Revision

- VNet = **private network** in one region and subscription
- Uses **private CIDR ranges**; subnets split the network
- Azure **reserves 5 IPs** per subnet
- **Peering**: same region or global; **not transitive**; needs both directions
- **Routing**: system routes + **UDR**
- **NSG** filters traffic; **NAT Gateway** gives outbound access
- Special subnets: **GatewaySubnet, AzureFirewallSubnet, AzureBastionSubnet**
- Private access to PaaS: **Private Endpoint**
- Debug with **Network Watcher**

---

<a name="sec-5-16"></a>
## 5.16 🧠⚡ VNet One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🌐 **VNet** | Your private network in Azure |
| 🧩 **Subnet** | A floor in your network |
| 📐 **CIDR** | Notation for IP range (e.g. /24) |
| 🔗 **Peering** | Private link between two VNets |
| 🛣️ **UDR** | Your own custom route |
| 🚪 **NAT Gateway** | Outbound door for a subnet |
| 🔌 **Private Endpoint** | Private door to a PaaS service |

---

<a name="sec-5-17"></a>
## 5.17 🗺️ VNet Learning Map

```text
Azure Virtual Network
 ├── Basics      → What, Why, Region, CIDR
 ├── Structure   → Address Space, Subnets, Special Subnets
 ├── Connect     → Peering, VPN Gateway, ExpressRoute
 ├── Traffic     → Routes, UDR, NSG, Firewall
 ├── Internet    → NAT Gateway, Public IP, Load Balancer
 └── Services    → Private Endpoint, Service Endpoint, DNS
```

---

<a name="sec-5-18"></a>
## 5.18 ⭐ VNet Final Memory

```text
Where do my VMs get private IPs?            → Azure Virtual Network
How to separate web / app / db?             → Subnets (+ NSGs)
How to connect two VNets privately?         → VNet peering (both ways)
How to give subnet outbound internet?       → NAT Gateway
How to reach PaaS privately?                → Private Endpoint
```

> **A VNet is your private, secure network in Azure where all your resources connect.**

---

<a name="part-6"></a>
# 🛡️ PART 6 — Network Security Group (NSG) — Network Traffic Rules

> **NSG = Rule List That Allows or Denies Traffic to Subnets and NICs**

---

<a name="sec-6-1"></a>
## 6.1 🛡️ What is Azure Network Security Group (NSG)?

> **NSG = Basic Firewall That Allows or Denies Network Traffic to Azure Resources**

A Network Security Group contains **security rules** that **allow or deny inbound and outbound network traffic** to resources in a Virtual Network, based on **source, destination, port and protocol**. It works at **Layer 3 and Layer 4** and is **stateful**.

### 🔹 We can use NSG to:

- 🚪 Allow only needed ports (e.g. **443**, **22**) to VMs.
- 🧩 Separate tiers (web → app → database).
- 🚫 Block traffic from the internet to private subnets.
- 📜 Log and troubleshoot traffic flows.

### ⚙️ It Provides components such as:

- 📏 Inbound Security Rules
- 📏 Outbound Security Rules
- 🏷️ Service Tags
- 👥 Application Security Groups (ASG)
- 🔗 Association to Subnet or NIC

to control traffic inside and into the VNet.

#### 🏗 NSG Basic Flow

```text
🌍 Internet
     │  TCP 443
     ▼
🛡️ NSG (attached to subnet or NIC)
   Rule 100: Allow TCP 443 from Internet   ✅
   Rule 110: Allow TCP 22 from 203.0.113.10 ✅
   Rule 65500: Deny All                    ❌ (default)
     │
     ▼
🖥️ VM in subnet
```

#### 🧠 Easy Memory

> **NSG = Security Guard With a Rule List at the Door of a Subnet or a VM**

#### ⚠ Important

> **Rules are checked from the lowest priority number to the highest. The first matching rule wins.**

> **NSG is stateful: if inbound traffic is allowed, the reply is allowed automatically.**

---

<a name="sec-6-2"></a>
## 6.2 🤔 Why Do We Use NSG?

### ❌ Without NSG

```text
🖥️ All Ports Reachable
            ↓
🌍 SSH / RDP / Database Open to the World
            ↓
🕳️ Attacks and Lateral Movement
```

### ✅ With NSG

```text
🛡️ Only Required Ports Allowed
 ↓
🧩 Each Tier Reaches Only What It Needs
 ↓
📜 Flow Logs for Auditing
 ↓
🔒 Smaller Attack Surface
```

#### ⭐ Main Reasons

- 🔒 Basic network protection, free of cost
- 🧩 Micro-segmentation between tiers
- 🏷️ Easy rules with service tags and ASGs
- 📜 Traffic visibility with flow logs
- 🔗 Works with VMs, subnets, load balancers, VMSS, AKS nodes

---

<a name="sec-6-3"></a>
## 6.3 🧰 What Does NSG Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 📏 Security rules | Allow / Deny by 5-tuple |
| 🔁 Stateful | Return traffic automatically allowed |
| 🏷️ Service tags | Names for Azure IP groups: `Internet`, `VirtualNetwork`, `Storage`, `Sql` |
| 👥 ASG | Group VMs by role and use them in rules |
| 🔗 Association | Attach to subnet and / or NIC |
| 📜 Flow logs | Record allowed and denied flows |

---

<a name="sec-6-4"></a>
## 6.4 🔄 NSG vs AWS Security Group and NACL (Know It From AWS)

| Point | 🟠 Security Group | 🟠 NACL | 🔵 Azure NSG |
| --- | --- | --- | --- |
| Level | Instance / ENI | Subnet | **Subnet and / or NIC** |
| Stateful | ✅ Yes | ❌ No | ✅ **Yes** |
| Rule types | Allow only | Allow and Deny | **Allow and Deny** |
| Rule order | All rules evaluated | Number order | **Priority order (first match wins)** |
| Reference other group | SG ID | — | **ASG / Service Tag** |
| Default inbound | Deny all | Allow all (default NACL) | **Deny all** (except VNet / LB) |
| Default outbound | Allow all | Allow all | **Allow all** |

### ⚡ Key Differences

- 🔢 AWS SG has no priority. Azure NSG rules have a **priority number (100–4096)**; the lowest number wins.
- 🚫 NSG can **Deny** explicitly, which SG cannot do.
- 🏷️ **Service tags** (e.g. `Storage`, `Sql`) and **ASGs** replace many manual IP lists.

#### 🧠 Easy Memory

> **NSG = Security Group + NACL in one stateful, priority-based tool**

---

<a name="sec-6-5"></a>
## 6.5 📏 Security Rule Fields

| Field | Meaning |
| --- | --- |
| **Priority** | Number from **100 to 4096** (lower = checked first) |
| **Name** | Rule name |
| **Direction** | Inbound / Outbound |
| **Source / Destination** | IP, CIDR, service tag or ASG |
| **Port range** | e.g. `443`, `80-90`, `*` |
| **Protocol** | TCP, UDP, ICMP, Any |
| **Action** | **Allow** or **Deny** |

---

<a name="sec-6-6"></a>
## 6.6 🧱 Default Rules (Cannot Be Deleted)

### 🔹 Inbound

| Priority | Name | Meaning |
| --- | --- | --- |
| 65000 | `AllowVnetInBound` | Allow traffic inside the VNet |
| 65001 | `AllowAzureLoadBalancerInBound` | Allow Azure load balancer health probes |
| 65500 | `DenyAllInBound` | Deny everything else |

### 🔹 Outbound

| Priority | Name | Meaning |
| --- | --- | --- |
| 65000 | `AllowVnetOutBound` | Allow traffic inside the VNet |
| 65001 | `AllowInternetOutBound` | Allow outbound to internet |
| 65500 | `DenyAllOutBound` | Deny everything else |

> 🧠 So **inbound from the internet is denied by default**, but **outbound to the internet is allowed by default** (until you add deny rules).

---

<a name="sec-6-7"></a>
## 6.7 🔗 Where to Attach an NSG

| Association | Effect |
| --- | --- |
| 🧩 **Subnet** ⭐ | Applies to all resources in the subnet |
| 🔌 **NIC** | Applies to one VM interface only |

```text
Inbound traffic:   Subnet NSG  →  then NIC NSG
Outbound traffic:  NIC NSG     →  then Subnet NSG
(Both must allow the traffic.)
```

> 🧠 Best practice: attach NSGs to **subnets** for simple management; use NIC-level NSGs only when needed.

---

<a name="sec-6-8"></a>
## 6.8 ⚙️ Creating an NSG and Rules (CLI)

```bash
# Create NSG
az network nsg create -g my-rg -n web-nsg

# Allow HTTPS from internet
az network nsg rule create -g my-rg --nsg-name web-nsg -n Allow-HTTPS \
  --priority 100 --direction Inbound --access Allow --protocol Tcp \
  --source-address-prefixes Internet --source-port-ranges '*' \
  --destination-address-prefixes '*' --destination-port-ranges 443

# Allow SSH only from your IP
az network nsg rule create -g my-rg --nsg-name web-nsg -n Allow-SSH-Admin \
  --priority 110 --direction Inbound --access Allow --protocol Tcp \
  --source-address-prefixes 203.0.113.10 \
  --destination-port-ranges 22

# Attach NSG to a subnet
az network vnet subnet update -g my-rg --vnet-name my-vnet -n web-subnet \
  --network-security-group web-nsg

# Inspect
az network nsg rule list -g my-rg --nsg-name web-nsg -o table
```

---

<a name="sec-6-9"></a>
## 6.9 🏷️ Service Tags and 👥 Application Security Groups

### 🏷️ Service Tags

Azure-managed names for groups of IP addresses.

| Tag | Meaning |
| --- | --- |
| `Internet` | Public internet |
| `VirtualNetwork` | VNet + peered + on-premises ranges |
| `AzureLoadBalancer` | Azure LB health probe source |
| `Storage` / `Sql` | Azure service IP ranges |

### 👥 ASG (Application Security Group)

Group VMs by role and use the group in rules, instead of IP addresses.

```text
ASG "web-servers"  →  ASG "db-servers"
Rule: Allow TCP 1433 from ASG web-servers to ASG db-servers
```

---

<a name="sec-6-10"></a>
## 6.10 📜 Flow Logs and Diagnostics

- 📜 **Flow logs** record IP traffic through NSGs (allowed / denied). **VNet flow logs** are the newer replacement for NSG flow logs.
- 🔍 **Network Watcher**:
  - **IP flow verify** → which rule allows / blocks a packet
  - **Effective security rules** → combined result for a NIC
  - **Connection troubleshoot** → test connectivity

---

<a name="sec-6-11"></a>
## 6.11 🆚 NSG vs Azure Firewall vs WAF

| Feature | 🛡️ NSG | 🔥 Azure Firewall | 🌐 WAF |
| --- | --- | --- | --- |
| Layer | 3–4 | 3–7 (FQDN, TLS inspect in Premium) | 7 (HTTP) |
| Scope | Subnet / NIC | Central, many VNets | Web apps |
| FQDN rules | ❌ | ✅ | — |
| Cost | Free | Paid | Paid |

> 🧠 Use NSG **always**, and add Firewall / WAF when you need more.

---

<a name="sec-6-12"></a>
## 6.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| Cannot connect (SSH / RDP / HTTPS) | No allow rule, wrong priority, or a Deny with lower number |
| Rule seems ignored | Another rule matches first; check priorities |
| Works at subnet but not at NIC | Both NSGs must allow (subnet and NIC) |
| Standard Load Balancer traffic blocked | Allow the service port in NSG (Standard LB is closed by default) |
| Cannot know which rule blocks | Use IP flow verify / flow logs |
| Too many rules | Use service tags and ASGs |

---

<a name="sec-6-13"></a>
## 6.13 🏗️ Real Example: Three-Tier Rules

### 🎯 Requirement

Allow **internet → web (443)**, **web → app (8080)**, **app → database (1433)** and nothing else.

### 🏗 Architecture

```text
🌍 Internet ──443──► 🧩 web-subnet (web-nsg)
                        │ 8080
                        ▼
                     🧩 app-subnet (app-nsg)
                        │ 1433
                        ▼
                     🧩 db-subnet (db-nsg)   ❌ Internet blocked
```

### 🪜 Steps to Build It

```text
1. web-nsg: Allow 443 from Internet; admin SSH only from a trusted IP
2. app-nsg: Allow 8080 from web-subnet CIDR (or web ASG)
3. db-nsg:  Allow 1433 from app-subnet CIDR (or app ASG)
4. Add explicit Deny for any other inbound if needed
5. Turn on flow logs and test with IP flow verify
6. ✅ Only required traffic passes between tiers
```

### ✅ Why This Is Better

| ❌ Open Network | ✅ NSG Segmentation |
| --- | --- |
| All ports reachable | Only required ports |
| Database reachable from internet | Only from app tier |
| No audit | Flow logs |
| Hard to explain rules | Clear, tiered rules |

---

<a name="sec-6-14"></a>
## 6.14 📌 NSG Quick Revision

- NSG = **stateful L3/L4 firewall rules** for subnets and NICs
- Rule = **priority, source, destination, port, protocol, allow / deny**
- **Lower priority number wins**; range **100–4096**
- Defaults: **allow VNet**, **allow LB probes**, **deny all inbound**; **allow outbound internet**
- Attach to **subnet** (best) or **NIC**; both are checked
- **Service tags** and **ASGs** simplify rules
- Use **flow logs** and **Network Watcher** to debug

---

<a name="sec-6-15"></a>
## 6.15 🧠⚡ NSG One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🛡️ **NSG** | Rule list that guards subnets and NICs |
| 🔢 **Priority** | Smaller number is checked first |
| 🔁 **Stateful** | Replies allowed automatically |
| 🏷️ **Service Tag** | Name for a group of Azure IPs |
| 👥 **ASG** | Group of VMs used in rules |
| 🔥 **Default Deny** | Inbound blocked unless allowed |
| 📜 **Flow Logs** | Record of traffic |

---

<a name="sec-6-16"></a>
## 6.16 🗺️ NSG Learning Map

```text
Network Security Group
 ├── Basics      → What, Why, Stateful
 ├── Rules       → Priority, Source, Destination, Port, Action
 ├── Defaults    → AllowVnet, AllowLB, DenyAll
 ├── Attach      → Subnet, NIC, Evaluation order
 ├── Helpers     → Service Tags, ASGs
 └── Operate     → Flow Logs, Network Watcher, Troubleshooting
```

---

<a name="sec-6-17"></a>
## 6.17 ⭐ NSG Final Memory

```text
Allow only port 443 to my VMs?              → NSG inbound allow rule
Which rule is applied first?                → Lowest priority number
Where to attach it?                         → Subnet (preferred) or NIC
How to find the blocking rule?              → IP flow verify / flow logs
```

> **An NSG is a simple rule-based firewall that allows only the traffic we choose in and out of our network.**

---

<a name="part-7"></a>
# 🚪 PART 7 — Azure NAT Gateway — Outbound Internet Access

> **NAT Gateway = Shared Outbound Door With Fixed Public IPs for a Subnet**

---

<a name="sec-7-1"></a>
## 7.1 🚪 What is Azure NAT Gateway?

> **NAT Gateway = Shared, Reliable Outbound Internet Door for a Subnet**

Azure NAT Gateway (Network Address Translation) is a **managed service for outbound internet connectivity**. All resources in a subnet use the **same static public IP address(es)** of the NAT gateway when they connect to the internet. **Inbound connections from the internet are not allowed through it.**

### 🔹 We can use NAT Gateway to:

- 🌍 Give VMs and VMSS **outbound internet access** without public IPs on each VM.
- 📌 Use **fixed, known public IPs** for outbound traffic (partners can allow-list them).
- 🔒 Keep VMs **private** (no inbound exposure).
- 🧮 Avoid **SNAT port exhaustion** for many connections.

### ⚙️ It Provides components such as:

- 🚪 NAT Gateway resource
- 🌐 Public IP Addresses / Public IP Prefixes
- 🧩 Subnet Association
- ⏱️ Idle Timeout

to provide scalable, predictable outbound connectivity.

#### 🏗 NAT Gateway Basic Flow

```text
🖥️ VM 1 (10.0.1.4)   🖥️ VM 2 (10.0.1.5)   🖥️ VM 3 (10.0.1.6)
          └──────────────┬──────────────────┘
                         ▼   subnet: app-subnet
                 🚪 NAT Gateway ── uses ──► 🌐 Public IP 20.50.10.5
                         │
                         ▼
                      🌍 Internet  (sees all traffic from 20.50.10.5)
```

#### 🧠 Easy Memory

> **NAT Gateway = One Shared Mobile Number for Many Employees Making Outgoing Calls**

#### ⚠ Important

> **NAT Gateway is outbound only. For inbound traffic, use Load Balancer, Application Gateway or a public IP.**

> **It needs Standard SKU public IPs and is attached to subnets.**

---

<a name="sec-7-2"></a>
## 7.2 🤔 Why Do We Use NAT Gateway?

### ❌ Without NAT Gateway

```text
🖥️ Each VM Needs Its Own Public IP  (or)  Shares Limited LB SNAT Ports
            ↓
🌍 Public IPs Everywhere = More Exposure, More Cost
            ↓
💥 Outbound Connection Failures When SNAT Ports Run Out
            ↓
🔁 Outbound IPs Keep Changing
```

### ✅ With NAT Gateway

```text
🚪 One NAT Gateway for the Whole Subnet
 ↓
📌 Static Outbound Public IP(s)
 ↓
🧮 Large Pool of SNAT Ports
 ↓
🔒 VMs Stay Private
```

#### ⭐ Main Reasons

- 🔒 No public IP needed on each VM
- 📌 Static outbound IPs for allow-listing
- 🧮 Scales to many outbound connections
- 🛠️ Fully managed, no VM to maintain
- ⚙️ Simple: attach to a subnet and it works

---

<a name="sec-7-3"></a>
## 7.3 🧰 What Does NAT Gateway Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🚪 Outbound SNAT | Many private IPs share public IPs |
| 📌 Static IPs | Public IPs or Prefixes you control |
| 🧮 Large port pool | About 64,000 SNAT ports per public IP |
| 🧩 Subnet-level | Applies to the whole subnet |
| ⏱️ Idle timeout | Default 4 minutes, up to 120 minutes |
| 🔒 Outbound only | No inbound from internet |
| 🌍 Zonal placement | Placed in a zone or no-zone |

---

<a name="sec-7-4"></a>
## 7.4 🔄 Azure NAT Gateway vs AWS NAT Gateway (Know It From AWS)

| Point | 🟠 AWS NAT Gateway | 🔵 Azure NAT Gateway |
| --- | --- | --- |
| Placement | In a **public subnet**, with an Elastic IP | **Attached to a subnet** with public IP(s) |
| Routing | Add `0.0.0.0/0 → NAT GW` in private route table | **No route change** needed; association is enough |
| Scope | One AZ (create one per AZ for HA) | Subnet-level (zonal or no-zone) |
| Public IPs | 1 Elastic IP per gateway | Up to **16** public IPs / prefixes |
| Inbound | None | None |

### ⚡ Key Differences

- ✅ Azure is simpler: **attach the NAT Gateway to the subnet** and you are done.
- 🌍 Azure's old **default outbound access** is being retired, so plan NAT Gateway for private subnets.

#### 🧠 Easy Memory

> **AWS: route to NAT. Azure: attach NAT to the subnet.**

---

<a name="sec-7-5"></a>
## 7.5 🧮 SNAT Ports Explained

When many private IPs share one public IP, each outbound connection needs a **unique source port** on the public IP. These are **SNAT ports**.

```text
VM1:50001 → 20.50.10.5:1024  → website:443
VM2:50001 → 20.50.10.5:1025  → website:443
```

| Item | Value |
| --- | --- |
| Ports per public IP | about **64,512** |
| Public IPs per NAT gateway | up to **16** (about 1 million ports) |
| Behavior | Ports are used **on demand** by any VM in the subnet |

> 🧠 More public IPs = more outbound connections to the **same** destination IP and port.

---

<a name="sec-7-6"></a>
## 7.6 🧭 How NAT Gateway Compares with Other Outbound Options

| Option | Notes |
| --- | --- |
| 🚪 **NAT Gateway** ⭐ | Recommended: static IPs, large port pool, simple |
| ⚖️ **Load Balancer outbound rules** | Ports shared across backends; can exhaust |
| 🌍 **Public IP on each VM** | Works, but exposes and costs more |
| 🔥 **Azure Firewall** | Central filtering; can also use NAT Gateway for more ports |
| 🔓 **Default outbound access** | Being retired; do not rely on it |

> 🧠 When a NAT Gateway is attached to a subnet, it **takes precedence** over other outbound methods for that subnet.

---

<a name="sec-7-7"></a>
## 7.7 ⚙️ Creating a NAT Gateway (CLI)

```bash
# 1. Standard static public IP
az network public-ip create -g my-rg -n nat-pip --sku Standard --allocation-method Static

# 2. NAT Gateway
az network nat gateway create -g my-rg -n my-nat \
  --public-ip-addresses nat-pip --idle-timeout 10

# 3. Attach to the subnet
az network vnet subnet update -g my-rg --vnet-name my-vnet -n app-subnet \
  --nat-gateway my-nat

# Check
az network nat gateway show -g my-rg -n my-nat -o table
```

After this, VMs in `app-subnet` reach the internet using `nat-pip`.

```bash
# On a VM in the subnet, see the outbound IP:
curl ifconfig.me
```

---

<a name="sec-7-8"></a>
## 7.8 📏 Rules and Limits to Remember

| Rule | Meaning |
| --- | --- |
| ✅ Subnet association | One NAT gateway per subnet; a NAT gateway can serve many subnets in the same VNet |
| ✅ Standard SKU | Needs Standard public IPs / prefixes (not Basic) |
| ❌ Not for GatewaySubnet | Cannot be used on the VPN gateway subnet |
| ❌ No inbound | Internet cannot start connections through it |
| 🧩 Same VNet | Subnets must be in the same VNet as the NAT gateway |
| 🔁 Flow behavior | TCP idle timeout releases ports after idle time |

---

<a name="sec-7-9"></a>
## 7.9 🛡️ Security and Design Tips

- 🛡️ Keep **NSG outbound rules** to allow only what is needed.
- 🔥 For **FQDN-based control**, send traffic to **Azure Firewall** and attach NAT Gateway to the firewall subnet for more SNAT ports.
- 📌 Use **Public IP Prefix** to get a contiguous block of outbound IPs for partners to allow-list.
- 🌍 Use **zonal** design when you want resources and gateway in the same zone.

---

<a name="sec-7-10"></a>
## 7.10 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| No outbound internet | NAT gateway not attached to the subnet, or NSG / UDR blocks |
| Outbound IP is not the NAT IP | Another method wins (UDR to firewall, VM public IP rules) |
| Connection failures under load | Not enough SNAT ports; add more public IPs |
| Cannot attach to subnet | Basic SKU resources in the subnet or wrong VNet |
| Long idle connections drop | Increase idle timeout or use keep-alive |

---

<a name="sec-7-11"></a>
## 7.11 🏗️ Real Example: Private Servers That Download Updates

### 🎯 Requirement

Private app servers must **download updates and call a partner API**, and the partner must **allow only one fixed IP**.

### 🏗 Architecture

```text
🧩 app-subnet (no public IPs)
   🖥️ VM1  🖥️ VM2  🖥️ VM3
        └──────► 🚪 NAT Gateway ──► 🌐 Public IP 20.50.10.5 ──► 🌍 Partner API / Update servers
🛡️ NSG: no inbound from internet
```

### 🪜 Steps to Build It

```text
1. Create a Standard static public IP
2. Create the NAT Gateway with that IP
3. Attach the NAT Gateway to app-subnet
4. Give the partner 20.50.10.5 to allow-list
5. Keep NSG inbound rules closed
6. ✅ All VMs use the same outbound IP, with no public IP on VMs
```

### ✅ Why This Is Better

| ❌ Public IP on Each VM | ✅ NAT Gateway |
| --- | --- |
| Many public IPs | One shared outbound IP |
| More exposure | Private VMs |
| IPs change per VM | Static, known IP |
| Port exhaustion risk | Large SNAT port pool |

---

<a name="sec-7-12"></a>
## 7.12 📌 NAT Gateway Quick Revision

- NAT Gateway = **managed outbound-only** internet access for a **subnet**
- Uses **Standard static public IPs** or **prefixes** (up to 16 IPs)
- About **64,512 SNAT ports per public IP**
- Idle timeout **4 minutes (default)** up to **120 minutes**
- **No inbound** connections
- Takes precedence over **LB outbound rules** and default outbound access
- Cannot be used on **GatewaySubnet**
- Great for **static outbound IPs** and avoiding **SNAT exhaustion**

---

<a name="sec-7-13"></a>
## 7.13 🧠⚡ NAT Gateway One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🚪 **NAT Gateway** | Outbound door for a subnet |
| 📌 **Static IP** | Fixed outbound address |
| 🧮 **SNAT Port** | Number used for each outbound connection |
| ⏱️ **Idle Timeout** | How long idle connections are kept |
| 🔒 **Outbound Only** | Nobody can enter through it |
| 🧩 **Subnet-level** | Applies to all VMs in the subnet |

---

<a name="sec-7-14"></a>
## 7.14 🗺️ NAT Gateway Learning Map

```text
NAT Gateway
 ├── Basics      → What, Why, Outbound only
 ├── Parts       → Public IP / Prefix, Subnet association
 ├── Ports       → SNAT, Idle timeout
 ├── Compare     → LB outbound, VM public IP, Firewall
 ├── Create      → az network nat gateway, subnet update
 └── Operate     → Limits, Troubleshooting
```

---

<a name="sec-7-15"></a>
## 7.15 ⭐ NAT Gateway Final Memory

```text
Give private VMs outbound internet?           → NAT Gateway on the subnet
Need one fixed outbound IP for partners?      → NAT Gateway + static public IP
Outbound connections failing under load?      → Add public IPs (more SNAT ports)
Allow inbound from internet?                  → Not NAT Gateway (use LB / App Gateway)
```

> **NAT Gateway gives a whole subnet safe, scalable, outbound-only internet access with fixed public IPs.**

---

<a name="part-8"></a>
# 🖥️ PART 8 — Azure Virtual Machines — Virtual Servers (IaaS)

> **Azure VM = Rent a Full-Control Computer in the Cloud**

---

<a name="sec-8-1"></a>
## 8.1 🖥️ What is Azure Virtual Machines?

> **Azure VM = On-Demand, Scalable Virtual Servers (IaaS)**

An Azure Virtual Machine is a **virtual computer running in Microsoft's data center**. We choose the **operating system, size, disks and network**, and we manage the OS and applications ourselves (**IaaS**).

### 🔹 We can use Azure VMs to:

- 🌐 Host websites, applications and APIs.
- 🗄️ Run databases and custom software.
- 🧪 Create dev / test environments quickly.
- 🏢 **Lift and shift** on-premises servers to the cloud.

### ⚙️ It Provides components such as:

- 🖼️ Image (Windows / Linux)
- 📏 Size (vCPU + memory)
- 💽 OS Disk and Data Disks
- 🔌 Network Interface (NIC) and Public / Private IP
- 🛡️ NSG, Extensions and Managed Identity

to run any workload with full control.

#### 🏗 Azure VM Basic Flow

```text
🖼️ Image (Ubuntu / Windows)  +  📏 Size (Standard_B2s)
              │
              ▼
        🖥️ Azure Virtual Machine
   ├── 💽 OS Disk + Data Disk (Managed Disks)
   ├── 🔌 NIC → 🧩 Subnet in 🌐 VNet  (+ 🌍 Public IP optional)
   └── 🛡️ NSG controls traffic
```

#### 🧠 Easy Memory

> **Azure VM = Rent a Computer in the Cloud and Control It Fully**

#### ⚠ Important

> **A stopped VM from inside the OS still costs compute money. Use *Deallocate* to stop compute billing.**

> **Never open SSH (22) or RDP (3389) to the whole internet. Use Bastion, Just-in-Time access or a VPN.**

---

<a name="sec-8-2"></a>
## 8.2 🤔 Why Do We Use Azure VMs?

### ❌ Without Cloud VMs

```text
🏢 Buy and Install Physical Servers
            ↓
⏳ Weeks of Waiting
            ↓
💸 Fixed Cost and Idle Capacity
```

### ✅ With Azure VMs

```text
🖱️ Create a VM in Minutes
 ↓
📏 Choose the Right Size and Resize Later
 ↓
💰 Pay Per Second While Running
 ↓
🌍 Deploy in Many Regions and Zones
```

#### ⭐ Main Reasons

- 🎛️ Full control of OS and software
- ⚡ Fast provisioning
- 📈 Many sizes for any workload
- 🌍 Available worldwide with availability zones
- 🔁 Easy backup, scaling (VMSS) and automation
- 💰 Flexible pricing (pay-as-you-go, reserved, spot)

---

<a name="sec-8-3"></a>
## 8.3 🧰 What Does Azure VM Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 📏 Many sizes | General, compute, memory, storage, GPU |
| 💽 Managed disks | Durable, replicated disks |
| 🛡️ Availability options | Availability Zones, Availability Sets, VMSS |
| 🧩 Extensions | Install agents and run scripts |
| 🪪 Managed Identity | Password-free access to Azure services |
| 🔐 Security | Trusted Launch, disk encryption, Defender |
| 💾 Backup / DR | Azure Backup, Site Recovery |
| 💰 Pricing options | Pay-as-you-go, Reserved, Savings Plan, Spot |

---

<a name="sec-8-4"></a>
## 8.4 🔄 Azure VM vs AWS EC2 (Know It From AWS)

| 🟠 EC2 | 🔵 Azure VM |
| --- | --- |
| AMI | Image (Marketplace / Compute Gallery) |
| Instance type (`t3.micro`) | VM size (`Standard_B2s`) |
| EBS volume | Managed Disk (Standard HDD / SSD, Premium SSD, Ultra) |
| Instance store | Temporary disk |
| Key pair | SSH key |
| User data | Custom data / cloud-init |
| Security Group | NSG |
| IAM Role (instance profile) | Managed Identity |
| Elastic IP | Static Public IP |
| Session Manager | Azure Bastion / Run Command |
| Auto Scaling Group | VM Scale Sets |
| Spot / Reserved / Savings Plans | Spot / Reserved / Savings Plan |
| Placement Group | Proximity Placement Group |

### ⚡ Key Differences

- 💸 **Stop vs Deallocate:** in AWS a stopped instance does not charge compute. In Azure, **only a deallocated VM stops compute charges**.
- 🧩 In Azure, the VM needs **a VNet, a NIC and a Resource Group** (the CLI creates defaults if not given).
- 🔌 Azure VMs get a **private IP by NIC**; a public IP is a separate resource.

#### 🧠 Easy Memory

> **EC2 = VM, EBS = Managed Disk, Stop in Azure = Deallocate**

---

<a name="sec-8-5"></a>
## 8.5 📏 VM Size Families

| Family | Letter | Best For | Example |
| --- | --- | --- | --- |
| **General purpose** | B, D | Web servers, dev / test, small DBs | `Standard_D2s_v5` |
| **Burstable** | B | Low average CPU with spikes, learning | `Standard_B2s` |
| **Compute optimized** | F | Batch, gaming, high CPU | `Standard_F4s_v2` |
| **Memory optimized** | E, M | Databases, in-memory analytics | `Standard_E4s_v5` |
| **Storage optimized** | L | Big data, NoSQL | `Standard_L8s_v3` |
| **GPU** | N | AI / ML, graphics | `Standard_NC...` |

```text
Standard_D4s_v5
   │      │ │ └ generation (version)
   │      │ └── "s" = supports Premium SSD
   │      └──── 4 vCPUs
   └─────────── Family D
```

---

<a name="sec-8-6"></a>
## 8.6 💽 Disks

| Disk | Meaning |
| --- | --- |
| 💿 **OS disk** | Holds the operating system |
| 💽 **Data disk** | Extra storage for apps and data |
| 🧊 **Temporary disk** | Local, fast, **lost on stop / move** (not for important data) |

### 🔹 Managed Disk Types

| Type | Best For |
| --- | --- |
| **Standard HDD** | Backups, rarely used |
| **Standard SSD** | Web servers, dev / test |
| **Premium SSD** | Production, databases |
| **Premium SSD v2 / Ultra Disk** | Highest performance, tunable IOPS |

---

<a name="sec-8-7"></a>
## 8.7 ⚙️ Creating a Linux VM (CLI)

```bash
az group create -n vm-rg -l centralindia

az vm create \
  --resource-group vm-rg \
  --name web-vm \
  --image Ubuntu2204 \
  --size Standard_B2s \
  --admin-username azureuser \
  --generate-ssh-keys \
  --vnet-name my-vnet --subnet web-subnet \
  --nsg web-nsg \
  --public-ip-sku Standard

# Open a port (adds an NSG rule)
az vm open-port -g vm-rg -n web-vm --port 80

# Connect
ssh azureuser@<public-ip>
```

Windows VM: use `--image Win2022Datacenter` and connect using **RDP** (port 3389).

---

<a name="sec-8-8"></a>
## 8.8 🔁 VM Power States and Billing

| State | Compute Billed? | Notes |
| --- | --- | --- |
| ▶️ **Running** | ✅ Yes | Normal |
| ⏸️ **Stopped (OS shutdown)** | ✅ Yes | Resources still allocated |
| 💤 **Stopped (deallocated)** | ❌ No | Compute released; disks still billed; dynamic public IP may change |
| 🗑️ **Deleted** | ❌ No | Disks and IPs may remain unless deleted |

```bash
az vm start -g vm-rg -n web-vm
az vm stop  -g vm-rg -n web-vm          # stops but keeps billing!
az vm deallocate -g vm-rg -n web-vm     # ✅ stop compute charges
az vm restart -g vm-rg -n web-vm
az vm resize -g vm-rg -n web-vm --size Standard_D2s_v5
az vm delete -g vm-rg -n web-vm --yes
az vm list -d -o table                  # shows power state
```

---

<a name="sec-8-9"></a>
## 8.9 🛡️ Availability Options

| Option | Protects Against |
| --- | --- |
| 🏢 **Availability Zones** ⭐ | Whole data center failure (spread VMs across zones) |
| 🧱 **Availability Set** | Rack / maintenance failures inside one data center |
| 📈 **VM Scale Sets** | Scale and spread many identical VMs |

```text
Zone 1: 🖥️ web-vm-1     Zone 2: 🖥️ web-vm-2     Zone 3: 🖥️ web-vm-3
            └────────────── ⚖️ Load Balancer ──────────────┘
```

---

<a name="sec-8-10"></a>
## 8.10 🧩 Extensions, cloud-init and Run Command

| Tool | Use |
| --- | --- |
| 🧾 **cloud-init** | Linux startup configuration (packages, files) |
| 🧩 **Custom Script Extension** | Run a script after deployment |
| ▶️ **Run Command** | Run a script on a VM without logging in |
| 🤖 **Azure Monitor Agent** | Send metrics and logs |

```bash
az vm run-command invoke -g vm-rg -n web-vm \
  --command-id RunShellScript --scripts "sudo apt-get update && sudo apt-get install -y nginx"
```

---

<a name="sec-8-11"></a>
## 8.11 🔐 Secure Access and Security

| Feature | Meaning |
| --- | --- |
| 🏰 **Azure Bastion** | Browser-based SSH / RDP over TLS, no public IP on VM |
| ⏱️ **Just-in-Time (JIT) access** | Open management ports only when approved (Defender for Cloud) |
| 🔑 **SSH keys** | Prefer over passwords |
| 🛡️ **NSG** | Restrict ports and sources |
| 🔒 **Disk encryption** | Encryption at rest (platform / customer keys) |
| 🪪 **Managed Identity** | No secrets in the VM |
| 🛰️ **Trusted Launch** | Secure boot and vTPM |

---

<a name="sec-8-12"></a>
## 8.12 💰 Pricing Options

| Option | Meaning |
| --- | --- |
| **Pay-as-you-go** | Pay per second, no commitment |
| **Reserved Instances** | 1 or 3 year commitment for a big discount |
| **Savings Plan** | Commit to hourly spend |
| **Spot VMs** | Very cheap, can be evicted |
| **Azure Hybrid Benefit** | Use your existing Windows / SQL licenses |
| **Auto-shutdown** | Schedule shutdown of dev / test VMs |

---

<a name="sec-8-13"></a>
## 8.13 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| Cannot SSH / RDP | NSG blocks port, VM stopped, wrong IP / key |
| VM creation fails (quota / size) | vCPU quota or size not available in the region / zone |
| App not reachable | App not running, OS firewall, NSG rule missing |
| Bill is high | VMs only "stopped" not deallocated; unused disks / IPs |
| Disk full | Resize disk or add a data disk |
| Public IP changed | Dynamic IP after deallocate; use static IP |

Tools: **Boot diagnostics**, **Serial console**, **Run Command**, **Network Watcher**.

---

<a name="sec-8-14"></a>
## 8.14 🏗️ Real Example: Secure Web Server

### 🎯 Requirement

Run an **Nginx web server** that is reachable on **HTTPS only**, with **admin access through Bastion**.

### 🏗 Architecture

```text
🌍 Users ──443──► 🌍 Public IP / ⚖️ LB ──► 🖥️ web-vm (web-subnet, 🛡️ NSG: allow 443)
👩‍💻 Admin ──► 🏰 Azure Bastion (HTTPS) ──► 🖥️ web-vm (no public SSH)
                 💾 Azure Backup (daily)   📊 Azure Monitor
```

### 🪜 Steps to Build It

```text
1. Create VNet, web-subnet and NSG (allow 443 only)
2. Create the VM with an SSH key (Ubuntu, Standard_B2s)
3. Install Nginx using cloud-init or Run Command
4. Deploy Azure Bastion for admin access (no SSH from internet)
5. Enable Azure Backup and Azure Monitor
6. Deallocate the VM when not needed (dev / test)
7. ✅ Secure, monitored and backed-up web server
```

### ✅ Why This Is Better

| ❌ Open Server | ✅ Secure Azure VM |
| --- | --- |
| SSH open to internet | Bastion / JIT |
| No backup | Azure Backup |
| No monitoring | Azure Monitor |
| Always running cost | Deallocate / auto-shutdown |

---

<a name="sec-8-15"></a>
## 8.15 📌 Azure VM Quick Revision

- Azure VM = **IaaS** virtual server; you manage OS and apps
- Size families: **B, D, E, F, L, N** (e.g. `Standard_D4s_v5`)
- Disks: **OS disk, data disk, temp disk**; types: Standard HDD / SSD, Premium SSD, Ultra
- States: **Stopped (billing continues)** vs **Deallocated (no compute billing)**
- Availability: **Zones, Availability Sets, VMSS**
- Extensions: **cloud-init, Custom Script, Run Command**
- Secure access: **Bastion, JIT, SSH keys, NSG**
- Pricing: **Pay-as-you-go, Reserved, Savings Plan, Spot, Hybrid Benefit**

---

<a name="sec-8-16"></a>
## 8.16 🧠⚡ Azure VM One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🖥️ **Azure VM** | Rented computer in the cloud |
| 📏 **Size** | CPU and memory of the VM |
| 💽 **Managed Disk** | Durable disk for the VM |
| 💤 **Deallocate** | Stop and stop paying for compute |
| 🏢 **Availability Zone** | Separate data center for resilience |
| 🏰 **Bastion** | Safe browser door to the VM |
| 💸 **Spot VM** | Cheap VM that may be taken back |

---

<a name="sec-8-17"></a>
## 8.17 🗺️ Azure VM Learning Map

```text
Azure Virtual Machines
 ├── Basics      → What, Why, IaaS
 ├── Compute     → Sizes, Images, Generations
 ├── Storage     → OS / Data / Temp disks, Disk types
 ├── Network     → NIC, Public IP, NSG, VNet
 ├── Resilience  → Zones, Availability Sets, VMSS, Backup
 ├── Manage      → Extensions, cloud-init, Run Command
 └── Security    → Bastion, JIT, SSH keys, Managed Identity
```

---

<a name="sec-8-18"></a>
## 8.18 ⭐ Azure VM Final Memory

```text
Need full control of OS and software?       → Azure Virtual Machine
Stop paying for compute?                    → Deallocate the VM
Survive a data center failure?              → Spread across Availability Zones
Admin access without public SSH / RDP?      → Azure Bastion / JIT
Scale many identical VMs?                   → VM Scale Sets
```

> **Azure VMs give us full-control virtual servers, and we pay for them only while the compute is allocated.**

---

<a name="part-9"></a>
# 📈 PART 9 — Virtual Machine Scale Sets — Auto-Scaling Groups of VMs

> **VMSS = Many Identical VMs That Scale Automatically**

---

<a name="sec-9-1"></a>
## 9.1 🖥️ What is Azure Virtual Machine Scale Sets (VMSS)?

> **VMSS = A Group of Identical VMs That Can Scale Automatically**

Azure Virtual Machine Scale Sets let us **create and manage a group of identical, load-balanced virtual machines**. The number of VM instances can **increase or decrease automatically** based on demand or a schedule.

### 🔹 We can use VMSS to:

- 📈 Add VMs when traffic is high and remove them when it is low.
- 🔁 Run many copies of the same application.
- 🛡️ Keep the app available even if one VM fails.
- 🚀 Roll out updates gradually.

### ⚙️ It Provides components such as:

- 🖼️ A VM image / model (the "template" of each instance)
- 📈 Autoscale rules
- ⚖️ Load Balancer / Application Gateway integration
- 🔄 Upgrade and scale-in policies

to run scalable and highly available applications on VMs.

#### 🏗 VMSS Basic Flow

```text
                 👥 Users
                    │
                    ▼
            ⚖️ Load Balancer
          ┌─────────┼─────────┐
          ▼         ▼         ▼
       🖥️ VM 1    🖥️ VM 2    🖥️ VM 3    ← Scale Set (same image)
          ▲
          │ 📈 Autoscale: CPU > 70% → add VM, CPU < 30% → remove VM
```

#### 🧠 Easy Memory

> **VMSS = Photocopy Machine for Virtual Machines**

#### ⚠ Important

> **All VMs in a scale set come from the same model, so build one good image or startup script.**

---

<a name="sec-9-2"></a>
## 9.2 🤔 Why Do We Use VMSS?

Suppose a shopping site gets 10x traffic during a sale.

### ❌ Without VMSS

```text
🖥️ Fixed Number of VMs
            ↓
📈 Traffic Increases
            ↓
🐌 Site Slows Down or Crashes
            ↓
🖱️ Admin Adds VMs Manually (too late)
```

### ✅ With VMSS

```text
📈 Traffic Increases
 ↓
🤖 Autoscale Adds VMs Automatically
 ↓
📉 Traffic Drops
 ↓
💰 Extra VMs Are Removed (Pay Less)
```

#### ⭐ Main Reasons

- 📈 Automatic scale out and scale in
- 🛡️ High availability across Availability Zones and fault domains
- 💰 Pay only for the VMs that are running
- 🔁 Easy to manage many VMs as one unit
- ⚖️ Works with Load Balancer and Application Gateway

---

<a name="sec-9-3"></a>
## 9.3 🧰 What Does VMSS Provide?

VMSS provides:

- 🖼️ Identical VM Instances from one model
- 📈 Autoscale (metric-based and schedule-based)
- 🛡️ Availability Zones and Fault Domain spreading
- 🔄 Rolling Upgrades
- ⚖️ Load Balancer Integration
- 💸 Spot Instances (low-cost VMs)

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🖼️ Scale set model | Defines image, size, network, disks |
| 📈 Autoscale | Change instance count automatically |
| 🛡️ Zones | Spread VMs across data centers |
| 🔄 Upgrade policy | How new model versions reach VMs |
| 💸 Spot priority | Cheaper VMs that can be evicted |

---

<a name="sec-9-4"></a>
## 9.4 🔄 VMSS vs AWS Auto Scaling Group (Know It From AWS)

| 🟠 Auto Scaling Group | 🔵 VM Scale Set |
| --- | --- |
| Launch Template | Scale set model (image, size, network) |
| Min / Max / Desired capacity | Min / Max / Default instance count |
| Scaling policies (target tracking, step) | Autoscale rules (metric, schedule) |
| Target Group | Backend pool of Load Balancer / App Gateway |
| Health checks (ELB / EC2) | Health probe / Application Health extension |
| Instance Refresh | Rolling upgrade policy |
| Multi-AZ | Zones + fault domains |
| Mixed instances / Spot | Flexible orchestration + Spot |

### ⚡ Key Differences

- ⚙️ Azure autoscale is a **separate Azure Monitor resource** attached to the scale set (rules are created with `az monitor autoscale`).
- 🧬 **Flexible orchestration** is the recommended mode (mix sizes, manage VMs individually).

#### 🧠 Easy Memory

> **ASG = VMSS, Launch Template = Scale Set Model**

---

<a name="sec-9-5"></a>
## 9.5 🧱 Orchestration Modes: Flexible vs Uniform

| Mode | Meaning |
| --- | --- |
| **Flexible** ⭐ | Recommended. Mix VM sizes, add or remove VMs individually, spread across zones and fault domains |
| **Uniform** | All VMs strictly identical, managed only as a group (older style) |

> 🧠 For new deployments, use **Flexible orchestration** unless you need a Uniform-only feature.

---

<a name="sec-9-6"></a>
## 9.6 ⚙️ Creating a Scale Set

```bash
az group create --name vmss-rg --location centralindia

az vmss create \
  --resource-group vmss-rg \
  --name web-vmss \
  --image Ubuntu2204 \
  --vm-sku Standard_B2s \
  --instance-count 2 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --orchestration-mode Flexible \
  --lb web-lb
```

Useful commands:

```bash
az vmss list -o table
az vmss list-instances --resource-group vmss-rg --name web-vmss -o table
az vmss scale --resource-group vmss-rg --name web-vmss --new-capacity 4
az vmss stop -g vmss-rg -n web-vmss
az vmss start -g vmss-rg -n web-vmss
az vmss deallocate -g vmss-rg -n web-vmss
az vmss delete --resource-group vmss-rg --name web-vmss
```

---

<a name="sec-9-7"></a>
## 9.7 📈 Autoscale

Autoscale changes the **instance count** using rules.

| Type | Example |
| --- | --- |
| 📊 **Metric-based** | CPU above 70% for 10 minutes → add 1 VM |
| 🕒 **Schedule-based** | Weekdays 9 AM – 6 PM → minimum 5 VMs |
| 🔧 **Manual** | Set a fixed count yourself |

```bash
az monitor autoscale create \
  --resource-group vmss-rg \
  --resource web-vmss \
  --resource-type Microsoft.Compute/virtualMachineScaleSets \
  --name web-autoscale \
  --min-count 2 --max-count 10 --count 2

az monitor autoscale rule create \
  --resource-group vmss-rg --autoscale-name web-autoscale \
  --condition "Percentage CPU > 70 avg 10m" --scale out 1

az monitor autoscale rule create \
  --resource-group vmss-rg --autoscale-name web-autoscale \
  --condition "Percentage CPU < 30 avg 10m" --scale in 1
```

#### ⚠ Important

> **Always create both a scale-out and a scale-in rule, and set a minimum and maximum count.**

> **Use a cool-down time so the scale set does not keep adding and removing VMs again and again (flapping).**

---

<a name="sec-9-8"></a>
## 9.8 🚀 Installing the App on New VMs

New VMs must be ready to serve traffic automatically.

| Method | Meaning |
| --- | --- |
| 🧾 **cloud-init** | Startup script for Linux VMs |
| 🧩 **Custom Script Extension** | Run a script after VM creation |
| 🖼️ **Custom Image** (Compute Gallery) | Pre-built image with app installed ⭐ fastest |

```bash
az vmss extension set \
  --resource-group vmss-rg --vmss-name web-vmss \
  --name CustomScript --publisher Microsoft.Azure.Extensions \
  --settings '{"commandToExecute":"sudo apt-get update && sudo apt-get install -y nginx"}'
```

---

<a name="sec-9-9"></a>
## 9.9 🔄 Upgrade Policy

When the scale set model changes (new image or script), existing VMs can be updated in different ways.

| Policy | Meaning |
| --- | --- |
| **Manual** | You choose which VMs to update |
| **Rolling** | Azure updates in small batches and checks health between batches |
| **Automatic** | Azure updates all VMs automatically |

> 🧠 Use **Rolling** with a health probe so the app stays online during updates.

---

<a name="sec-9-10"></a>
## 9.10 🛡️ Availability: Zones and Fault Domains

```text
Region
 ├── 🏢 Zone 1 → VM 1, VM 4
 ├── 🏢 Zone 2 → VM 2, VM 5
 └── 🏢 Zone 3 → VM 3, VM 6
```

- Spread VMs across **Availability Zones** so one data center failure does not stop the app.
- **Fault Domains** spread VMs across hardware racks inside a data center.

```bash
az vmss create ... --zones 1 2 3
```

---

<a name="sec-9-11"></a>
## 9.11 💸 Spot Instances and Scale-In Policy

- 💸 **Spot VMs** use spare capacity at a big discount, but Azure can **evict** them. Good for batch, test and stateless work.
- 🗑️ **Scale-in policy** decides which VM is removed first: `Default` (balances zones), `NewestVM`, `OldestVM`.

---

<a name="sec-9-12"></a>
## 9.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| Instances not scaling | Check autoscale rules, min / max count and cool-down |
| New VMs unhealthy | Startup script failed; check extension logs and health probe |
| App has old version | Upgrade policy is Manual; update instances |
| Scale set creation fails (quota) | vCPU quota in the region is full; request quota increase |
| VMs keep adding and removing | Thresholds too close; add cool-down |

---

<a name="sec-9-13"></a>
## 9.13 🏗️ Real Example: Auto-Scaling Web Servers

### 🎯 Requirement

A website must **stay fast during traffic peaks** and **save cost at night**.

### 🏗 Architecture

```text
👥 Users → ⚖️ Load Balancer → 🖥️ VMSS (Nginx + App, min 2, max 10)
                                   ▲
                                   │ 📈 Autoscale on CPU
                              📊 Azure Monitor
```

### 🪜 Steps to Build It

```text
1. Build an image (or cloud-init) with the app
2. Create VMSS (Flexible) with 2 instances across 3 zones
3. Attach a Standard Load Balancer with a health probe
4. Add autoscale: CPU > 70% → +1, CPU < 30% → -1 (min 2, max 10)
5. Use Rolling upgrade for new versions
6. ✅ Site scales automatically and stays available
```

### ✅ Why This Is Better

| ❌ Fixed VMs | ✅ VM Scale Set |
| --- | --- |
| Crash at peak traffic | Scales out automatically |
| Waste money at night | Scales in automatically |
| Manual updates | Rolling updates |
| One failure = downtime | Spread across zones |

---

<a name="sec-9-14"></a>
## 9.14 📌 VMSS Quick Revision

- VMSS = group of **identical VMs** that **auto-scale**
- Modes: **Flexible** (recommended) and **Uniform**
- Autoscale: **metric-based**, **schedule-based**, manual
- Always set **min, max** and both **scale-out and scale-in** rules
- Use with **Load Balancer** or **Application Gateway**
- Spread across **Availability Zones**
- Upgrade policy: Manual, Rolling, Automatic
- Prepare VMs using **cloud-init**, **Custom Script** or **custom image**

---

<a name="sec-9-15"></a>
## 9.15 🧠⚡ VMSS One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🖥️ **VMSS** | Many identical VMs managed as one |
| 📈 **Autoscale** | Adds or removes VMs automatically |
| 🧬 **Flexible mode** | Recommended, mix and manage VMs freely |
| 🛡️ **Zones** | Spread VMs across data centers |
| 🔄 **Rolling upgrade** | Update in small batches |
| 💸 **Spot** | Cheap VMs that may be taken back |

---

<a name="sec-9-16"></a>
## 9.16 🗺️ VMSS Learning Map

```text
VMSS
 ├── Basics      → What, Why, Flexible vs Uniform
 ├── Create      → az vmss create, image, size
 ├── Scale       → Autoscale rules, schedule, manual
 ├── Setup       → cloud-init, Custom Script, Custom Image
 ├── Update      → Upgrade policy, Rolling
 └── Resilience  → Zones, Fault Domains, Load Balancer
```

---

<a name="sec-9-17"></a>
## 9.17 ⭐ VMSS Final Memory

```text
How to run many identical VMs?            → VM Scale Set
How to add VMs when traffic grows?        → Autoscale rule
How to survive a data center failure?     → Spread across Availability Zones
How to update without downtime?           → Rolling upgrade + health probe
```

> **VMSS runs many identical VMs and scales them automatically with demand.**

---

<a name="part-10"></a>
# 🪣 PART 10 — Azure Storage Account — Blob, File, Queue and Table Storage

> **Storage Account = Durable, Scalable Cloud Storage for All Kinds of Data**

---

<a name="sec-10-1"></a>
## 10.1 🪣 What is Azure Storage Account?

> **Storage Account = One Container for All Azure Storage Services and Their Data**

An Azure Storage Account is a **top-level resource that gives a unique namespace** for Azure storage data. Inside it we can create **Blob containers, File shares, Queues and Tables**. It stores data **durably, securely and redundantly**.

### 🔹 We can use a Storage Account to:

- 🪣 Store **files, images, videos, backups** (Blob).
- 📁 Create **shared file shares** (Files).
- 📬 Use **simple message queues** (Queue).
- 🗃️ Store **NoSQL key-value data** (Table).
- 🏞️ Build a **data lake** (Blob with hierarchical namespace, ADLS Gen2).

### ⚙️ It Provides components such as:

- 🪣 Blob Storage (Containers)
- 📁 Azure Files
- 📬 Queue Storage
- 🗃️ Table Storage
- 🔁 Redundancy options and Access Tiers

to store any kind of data in the cloud.

#### 🏗 Storage Account Basic Flow

```text
🏦 Storage Account  (mystorage12345)
 ├── 🪣 Blob Service    → https://mystorage12345.blob.core.windows.net/images/logo.png
 │       └── 📦 Container → 📄 Blobs
 ├── 📁 File Service    → https://mystorage12345.file.core.windows.net/share
 ├── 📬 Queue Service   → https://mystorage12345.queue.core.windows.net/orders
 └── 🗃️ Table Service   → https://mystorage12345.table.core.windows.net/customers
```

#### 🧠 Easy Memory

> **Storage Account = A Big Cupboard Whose Drawers Are Blob, File, Queue and Table**

#### ⚠ Important

> **The storage account name must be globally unique: 3–24 characters, lowercase letters and numbers only.**

> **Use Standard general-purpose v2 for most needs.**

---

<a name="sec-10-2"></a>
## 10.2 🤔 Why Do We Use Storage Account?

### ❌ Without Cloud Storage

```text
💾 Files on One Server's Disk
            ↓
💥 Disk Fails = Data Lost
            ↓
📏 Limited Space, Hard to Share
```

### ✅ With Storage Account

```text
🪣 Data Stored in Azure with Multiple Copies
 ↓
📈 Practically Unlimited Scale
 ↓
🌍 Access from Anywhere (HTTP / SDK / CLI)
 ↓
💰 Pay Only for What You Store
```

#### ⭐ Main Reasons

- 🔒 Highly durable (multiple copies) and encrypted by default
- 📈 Massive scalability
- 💰 Cost control with access tiers (Hot, Cool, Cold, Archive)
- 🔐 Fine-grained security (RBAC, SAS, Private Endpoint)
- 🧰 Works with many Azure services (VMs, Functions, Backup, Monitor)
- 🌍 Easy global access over HTTPS

---

<a name="sec-10-3"></a>
## 10.3 🧰 What Does Storage Account Provide?

| 🧰 Service | 💡 Meaning | Example |
| --- | --- | --- |
| 🪣 **Blob** | Object storage for unstructured data | Images, videos, backups, logs |
| 📁 **Files** | Managed SMB / NFS file shares | Shared folders |
| 📬 **Queue** | Simple message queue | Background jobs |
| 🗃️ **Table** | NoSQL key-attribute store | Simple structured data |
| 🏞️ **Data Lake Gen2** | Blob + hierarchical namespace | Big data analytics |

> 🧠 **Managed Disks** (VM disks) are a separate Azure service, not inside a storage account.

---

<a name="sec-10-4"></a>
## 10.4 🔄 Storage Account vs AWS S3 (Know It From AWS)

| 🟠 S3 / AWS | 🔵 Azure Storage Account |
| --- | --- |
| Bucket | **Blob container** (inside a Storage Account) |
| Object | Blob |
| S3 Standard / IA / Glacier | **Hot / Cool / Cold / Archive** tiers |
| Versioning | Blob versioning |
| Lifecycle rules | Lifecycle management policy |
| Presigned URL | **SAS token** |
| Bucket policy / IAM | **RBAC** + SAS + account keys |
| Cross-region replication | Object replication / GRS |
| SSE-S3 / SSE-KMS | SSE (platform or customer-managed keys) |
| S3 Static website | Static website (`$web` container) |
| SQS (basic) | **Queue Storage** |
| DynamoDB (simple) | **Table Storage** |

### ⚡ Key Differences

- 🏦 S3 starts with a **bucket**. Azure starts with a **Storage Account** (one namespace) that holds Blob, Files, Queue and Table.
- 🔁 Redundancy is chosen **per account** (LRS, ZRS, GRS, GZRS), not per object.
- 🔐 Management roles (Owner / Contributor) **do not** give blob data access; use **Storage Blob Data** roles.

#### 🧠 Easy Memory

> **S3 bucket = Container in a Storage Account**

---

<a name="sec-10-5"></a>
## 10.5 🏷️ Account Types and Performance

| Type | Use |
| --- | --- |
| **Standard general-purpose v2** ⭐ | Blob, File, Queue, Table; most scenarios |
| **Premium block blobs** | Low latency, high transaction rates |
| **Premium file shares** | High-performance Azure Files |
| **Premium page blobs** | Page blob workloads |

| Performance | Hardware |
| --- | --- |
| **Standard** | HDD-based |
| **Premium** | SSD-based |

---

<a name="sec-10-6"></a>
## 10.6 🔁 Redundancy Options

| Option | Copies | Protects Against |
| --- | --- | --- |
| **LRS** | 3 in one data center | Disk / rack failure |
| **ZRS** | 3 in 3 availability zones | Data center failure |
| **GRS** | LRS + 3 in a paired region | Region failure |
| **RA-GRS** | GRS + read access to the secondary | Region failure + read from secondary |
| **GZRS** | ZRS + copy in paired region | Zone and region failure |
| **RA-GZRS** | GZRS + read access to secondary | Highest protection |

```text
LRS  → one data center
ZRS  → three zones in one region
GRS  → LRS here + copy in another region
GZRS → ZRS here + copy in another region
```

---

<a name="sec-10-7"></a>
## 10.7 🔥 Blob Access Tiers

| Tier | For | Cost Pattern |
| --- | --- | --- |
| 🔥 **Hot** | Frequently used data | Higher storage, lower access cost |
| 🌤️ **Cool** | Infrequent, stored ≥ 30 days | Lower storage, higher access cost |
| ❄️ **Cold** | Rare, stored ≥ 90 days | Even lower storage cost |
| 🧊 **Archive** | Long-term, stored ≥ 180 days | Cheapest; **offline**, hours to rehydrate |

> 🧠 Use **Lifecycle management policies** to move data automatically (Hot → Cool → Archive → delete).

---

<a name="sec-10-8"></a>
## 10.8 ⚙️ Creating and Using Storage (CLI)

```bash
# Create the storage account
az storage account create -g my-rg -n mystorage12345 -l centralindia \
  --sku Standard_ZRS --kind StorageV2 --min-tls-version TLS1_2 \
  --allow-blob-public-access false

# Create a blob container (using your Entra identity)
az storage container create --account-name mystorage12345 \
  --name images --auth-mode login

# Upload and list blobs
az storage blob upload --account-name mystorage12345 --container-name images \
  --name logo.png --file ./logo.png --auth-mode login
az storage blob list --account-name mystorage12345 --container-name images \
  --auth-mode login -o table

# Change tier of a blob
az storage blob set-tier --account-name mystorage12345 --container-name images \
  --name logo.png --tier Cool --auth-mode login
```

---

<a name="sec-10-9"></a>
## 10.9 🔐 Security and Access Control

| Method | Meaning |
| --- | --- |
| 🪪 **Entra ID + RBAC** ⭐ | Roles like *Storage Blob Data Reader / Contributor* |
| 🎟️ **SAS token** | Time-limited, permission-limited URL |
| 🗝️ **Account keys** | Full access; protect and rotate |
| 🔌 **Private Endpoint** | Private IP access (`privatelink.blob.core.windows.net`) |
| 🔥 **Storage firewall** | Allow only selected networks / IPs |
| 🔒 **Encryption** | At rest by default; optional customer-managed keys |

```bash
# SAS token example (read, 1 hour)
az storage blob generate-sas --account-name mystorage12345 \
  --container-name images --name logo.png \
  --permissions r --expiry 2026-12-31T00:00Z --https-only --auth-mode login --as-user
```

> ⚠ Disable **anonymous public access** and prefer **Entra ID / managed identity** over account keys.

---

<a name="sec-10-10"></a>
## 10.10 🛡️ Data Protection Features

| Feature | Meaning |
| --- | --- |
| 🧹 **Soft delete** | Recover deleted blobs / containers for a retention period |
| 🔢 **Versioning** | Keep earlier versions of blobs |
| 🔒 **Immutable storage (WORM)** | Cannot be changed or deleted (compliance) |
| 📸 **Snapshots** | Point-in-time copy of a blob |
| 🔁 **Object replication** | Copy blobs asynchronously to another account |
| 💾 **Azure Backup for Blobs** | Managed backup of blob data |

---

<a name="sec-10-11"></a>
## 10.11 🌐 Other Capabilities

| Feature | Meaning |
| --- | --- |
| 🌍 **Static website hosting** | Serve HTML / JS from a `$web` container |
| 🏞️ **Data Lake Gen2** | Hierarchical namespace for analytics |
| 📥 **Tools** | Azure Portal, Storage Explorer, AzCopy, SDKs |
| 🔄 **AzCopy** | Fast copy to / from storage |

```bash
azcopy copy "./backup/*" "https://mystorage12345.blob.core.windows.net/backups" --recursive
```

---

<a name="sec-10-12"></a>
## 10.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| `AuthorizationPermissionMismatch` | Missing *Storage Blob Data* role (Owner / Contributor is not enough for data) |
| `403 Forbidden` from network | Storage firewall or private endpoint rules |
| Name already taken | Names are global; choose another |
| Cannot read Archive blob | Must **rehydrate** to Hot / Cool first |
| SAS URL not working | Expired, wrong permissions, or clock / IP restriction |
| Cannot change redundancy | Some changes need a conversion request or migration |

---

<a name="sec-10-13"></a>
## 10.13 🏗️ Real Example: Store Images and Control Cost

### 🎯 Requirement

A website stores **user images**. Old images are rarely opened and must be stored **cheaply and safely**.

### 🏗 Architecture

```text
🌐 Web App (managed identity) ──► 🪣 Blob container "images" (Hot)
                                       │ ⏳ Lifecycle policy
                                       ├─ 30 days → 🌤️ Cool
                                       ├─ 180 days → 🧊 Archive
                                       └─ 5 years → 🗑️ Delete
Soft delete + versioning ON • Private Endpoint • ZRS
```

### 🪜 Steps to Build It

```text
1. Create a Standard GPv2 storage account (ZRS), public access disabled
2. Create container "images"
3. Give the web app's managed identity "Storage Blob Data Contributor"
4. Enable soft delete and versioning
5. Add a lifecycle policy (Cool after 30 days, Archive after 180 days)
6. Add a Private Endpoint and close public access
7. ✅ Safe, private and cost-optimized image storage
```

### ✅ Why This Is Better

| ❌ Files on VM Disk | ✅ Storage Account |
| --- | --- |
| Lost if VM fails | Replicated and durable |
| Fixed capacity | Scales automatically |
| Full price for old data | Lifecycle tiering |
| Hard to secure | RBAC, private endpoint |

---

<a name="sec-10-14"></a>
## 10.14 📌 Storage Account Quick Revision

- Storage Account = **namespace** for **Blob, Files, Queue, Table**
- Use **Standard general-purpose v2** for most cases
- Name: **globally unique, 3–24 lowercase letters and numbers**
- Redundancy: **LRS, ZRS, GRS, RA-GRS, GZRS, RA-GZRS**
- Blob tiers: **Hot, Cool, Cold, Archive** (Archive is offline)
- Security: **Entra ID RBAC**, SAS, keys, **Private Endpoint**, firewall
- Protection: **Soft delete, versioning, immutability, snapshots**
- Automate cost saving with **lifecycle management**

---

<a name="sec-10-15"></a>
## 10.15 🧠⚡ Storage Account One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🏦 **Storage Account** | Big cupboard for Azure data |
| 🪣 **Blob** | Object storage for files |
| 📁 **Files** | Shared network folder |
| 📬 **Queue** | Simple message line |
| 🔁 **LRS / ZRS / GRS** | How many copies, and where |
| 🧊 **Archive** | Cheapest, but slow to read |
| 🎟️ **SAS** | Temporary access link |

---

<a name="sec-10-16"></a>
## 10.16 🗺️ Storage Account Learning Map

```text
Storage Account
 ├── Basics      → What, Why, Naming
 ├── Services    → Blob, Files, Queue, Table, Data Lake
 ├── Cost        → Account types, Access tiers, Lifecycle
 ├── Safety      → Redundancy, Soft delete, Versioning, Immutability
 ├── Access      → RBAC, SAS, Keys, Firewall, Private Endpoint
 └── Tools       → CLI, Storage Explorer, AzCopy
```

---

<a name="sec-10-17"></a>
## 10.17 ⭐ Storage Account Final Memory

```text
Store images, videos and backups?           → Blob Storage in a Storage Account
Shared SMB folder?                          → Azure Files
Survive a data center failure?              → ZRS (or GZRS for region too)
Reduce cost of old data?                    → Lifecycle policy + Cool / Archive
Give temporary access to one file?          → SAS token
```

> **A Storage Account is the base of Azure storage, giving durable, secure and scalable space for blobs, files, queues and tables.**

---

<a name="part-11"></a>
# 📁 PART 11 — Azure Files — Managed File Shares

> **Azure Files = Shared Network Folders in the Cloud (SMB / NFS)**

---

<a name="sec-11-1"></a>
## 11.1 📁 What is Azure Files?

> **Azure Files = Fully Managed Cloud File Shares (SMB and NFS)**

Azure Files gives **file shares in the cloud** that many VMs, containers and on-premises computers can **mount at the same time**, using the standard **SMB** (and **NFS**) protocols. It is like a **shared network drive** that Microsoft manages.

### 🔹 We can use Azure Files to:

- 🗂️ Share files between many VMs or servers.
- 🔁 Replace or extend on-premises **file servers**.
- 📦 Give containers (AKS, App Service) **persistent shared storage**.
- 💾 Store config files, logs and shared application data.

### ⚙️ It Provides components such as:

- 🏦 Storage Account
- 📁 File Share
- 📸 Share Snapshots
- 🔄 Azure File Sync
- 🔐 Identity-based Authentication

to give secure, shared file storage without managing file servers.

#### 🏗 Azure Files Basic Flow

```text
🖥️ Windows VM   🐧 Linux VM   ☸️ AKS Pods   🏢 On-Premises Server
        \          |             |            /
         ▼         ▼             ▼           ▼
          📁 Azure File Share (\\mystorage.file.core.windows.net\share)
                         │
                         ▼
                 🏦 Storage Account (replicated copies)
```

#### 🧠 Easy Memory

> **Azure Files = Google-Drive-Like Shared Folder That Servers Can Mount as a Drive**

#### ⚠ Important

> **SMB uses port 445. Make sure it is not blocked by your network or ISP.**

> **Azure Files is for shared files. For apps and objects (images, backups), Blob Storage is usually better.**

---

<a name="sec-11-2"></a>
## 11.2 🤔 Why Do We Use Azure Files?

### ❌ Without Azure Files

```text
🖥️ Run and Patch Your Own File Server VM
            ↓
💾 Manage Disks, Backups, Capacity
            ↓
🔧 Single Server = Single Point of Failure
```

### ✅ With Azure Files

```text
📁 Create a Share in Minutes
 ↓
🔄 Microsoft Manages Storage and Redundancy
 ↓
🖥️ Mount from Anywhere (Azure or On-Premises)
 ↓
✅ No File Server to Maintain
```

#### ⭐ Main Reasons

- 🛠️ Fully managed (no OS or disk management)
- 🖥️ Works with Windows, Linux and macOS
- 🌍 Accessible from Azure and on-premises
- 🔁 Built-in redundancy and snapshots
- 🔐 Integrates with Active Directory style identity
- 📈 Scales to large capacity

---

<a name="sec-11-3"></a>
## 11.3 🧰 What Does Azure Files Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🗂️ SMB shares | Windows-compatible file shares |
| 🐧 NFS shares | Linux-friendly shares (NFS 4.1, Premium only) |
| 📸 Snapshots | Point-in-time read-only copies |
| 🔄 Azure File Sync | Cache Azure share on Windows Servers on-premises |
| 🔐 Identity-based access | AD DS, Microsoft Entra Domain Services, Entra Kerberos |
| 🔒 Encryption | At rest and in transit |
| 🔌 Private Endpoint | Private access |

---

<a name="sec-11-4"></a>
## 11.4 🔄 Azure Files vs AWS EFS and FSx (Know It From AWS)

| 🟠 AWS | 🔵 Azure Files |
| --- | --- |
| EFS (NFS) | Azure Files **NFS** shares (Premium) |
| FSx for Windows File Server (SMB) | Azure Files **SMB** shares |
| EFS Standard / IA | Hot / Cool tiers |
| Storage Gateway (file) / on-premises cache | **Azure File Sync** |
| EFS mount target | Private Endpoint / storage endpoint |
| Backup via AWS Backup | Azure Backup |

### ⚡ Key Differences

- 🗂️ Azure Files lives **inside a Storage Account**.
- 🔌 SMB uses **port 445**, which some networks block.

#### 🧠 Easy Memory

> **EFS / FSx = Azure Files**

---

<a name="sec-11-5"></a>
## 11.5 🏷️ Performance Tiers (Media Types)

| Tier | Backed By | Best For |
| --- | --- | --- |
| **Premium** | SSD | Databases, high I/O, low latency |
| **Transaction optimized** | HDD | Transaction-heavy workloads |
| **Hot** | HDD | General purpose file shares |
| **Cool** | HDD | Online archive, backups (lower storage cost) |

> 🧠 Premium shares use a **FileStorage** account and are billed on **provisioned size**; standard shares are billed on **used size**.

---

<a name="sec-11-6"></a>
## 11.6 🔁 Redundancy Options

| Option | Meaning |
| --- | --- |
| **LRS** | 3 copies in one data center |
| **ZRS** | 3 copies across 3 availability zones |
| **GRS** | LRS + copy to a paired region |
| **GZRS** | ZRS + copy to a paired region |

> 🧠 Choose **ZRS** for zone-level protection, **GRS / GZRS** for disaster recovery.

---

<a name="sec-11-7"></a>
## 11.7 ⚙️ Creating a File Share (CLI)

```bash
# Storage account
az storage account create -g my-rg -n mystorage12345 \
  -l centralindia --sku Standard_LRS --kind StorageV2

# File share (quota in GiB)
az storage share-rm create -g my-rg --storage-account mystorage12345 \
  --name appdata --quota 100

# Upload a file
az storage file upload --account-name mystorage12345 \
  --share-name appdata --source ./config.json
```

> ⚠ The storage account name must be **globally unique**, 3–24 lowercase letters and numbers.

---

<a name="sec-11-8"></a>
## 11.8 🔌 Mounting the Share

### 🐧 Linux (SMB)

```bash
sudo mkdir -p /mnt/appdata
sudo mount -t cifs //mystorage12345.file.core.windows.net/appdata /mnt/appdata \
  -o vers=3.1.1,username=mystorage12345,password=<storage-key>,dir_mode=0777,file_mode=0777,serverino
```

### 🪟 Windows

```text
net use Z: \\mystorage12345.file.core.windows.net\appdata /user:Azure\mystorage12345 <storage-key>
```

> 🔐 Prefer **identity-based access** over storage account keys in production. The Azure Portal also gives a **Connect** script for each share.

---

<a name="sec-11-9"></a>
## 11.9 🔐 Authentication and Access

| Method | Meaning |
| --- | --- |
| 🗝️ **Storage account key** | Full access; easy but powerful, protect it |
| 🪪 **Identity-based (Kerberos)** | AD DS / Entra Domain Services / Entra Kerberos with share-level RBAC and NTFS permissions |
| 🎟️ **SAS token** | Limited-time, limited-permission access (REST) |

Share-level roles: **Storage File Data SMB Share Reader / Contributor / Elevated Contributor**.

---

<a name="sec-11-10"></a>
## 11.10 📸 Snapshots and Soft Delete

- 📸 **Share snapshot** = read-only point-in-time copy (incremental).
- 🧹 **Soft delete** keeps a deleted share recoverable for some days.
- 🔄 **Azure Backup** can protect file shares on a schedule (Recovery Services vault).

```bash
az storage share snapshot --account-name mystorage12345 --name appdata
```

---

<a name="sec-11-11"></a>
## 11.11 🔄 Azure File Sync

Azure File Sync **caches Azure file shares on Windows Servers** on-premises.

```text
🏢 Windows Server (hot files cached locally)
        ◄══ sync ══►
☁️ Azure File Share (full data, backup, DR)
```

- ✅ Local fast access to frequently used files
- ☁️ Cloud tiering moves rarely used files to Azure
- 🛡️ Central backup and disaster recovery

---

<a name="sec-11-12"></a>
## 11.12 🆚 Azure Files vs Blob Storage vs Managed Disks

| Service | Type | Best For |
| --- | --- | --- |
| 📁 **Azure Files** | File shares (SMB / NFS) | Shared folders, lift-and-shift |
| 🪣 **Blob Storage** | Object storage | Images, videos, backups, data lakes |
| 💽 **Managed Disk** | Block storage for one VM | OS and data disks |

---

<a name="sec-11-13"></a>
## 11.13 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| Mount fails / times out | Port **445** blocked; check NSG, firewall, ISP; or use VPN / Private Endpoint |
| `Access denied` | Wrong key / missing RBAC or NTFS permission |
| Share is slow | Use **Premium** tier or check network latency |
| Cannot mount from internet | Storage firewall allows selected networks only |
| Name not resolving to private IP | Private DNS zone for `privatelink.file.core.windows.net` |

---

<a name="sec-11-14"></a>
## 11.14 🏗️ Real Example: Shared Folder for Web Servers

### 🎯 Requirement

**Three web servers** must read and write the **same uploaded files**.

### 🏗 Architecture

```text
🖥️ Web VM 1 ┐
🖥️ Web VM 2 ├──► 📁 Azure File Share "uploads" (Premium, ZRS)
🖥️ Web VM 3 ┘          │
                        └──► 🔄 Azure Backup (daily)
```

### 🪜 Steps to Build It

```text
1. Create a storage account (FileStorage, Premium, ZRS)
2. Create the file share "uploads" with a quota
3. Allow access only from the VNet (Private Endpoint)
4. Mount the share on all three VMs at /mnt/uploads
5. Enable snapshots / Azure Backup
6. ✅ Every server sees the same files instantly
```

### ✅ Why This Is Better

| ❌ Files on Each VM | ✅ Azure Files |
| --- | --- |
| Different copies on each server | One shared copy |
| Lost if VM fails | Durable and redundant |
| Manual sync | Automatic |
| Manual backup | Snapshots / Backup |

---

<a name="sec-11-15"></a>
## 11.15 📌 Azure Files Quick Revision

- Azure Files = **managed file shares** using **SMB** (and **NFS**)
- Lives in a **Storage Account**; mounted by VMs, containers and on-premises
- Tiers: **Premium (SSD)**, **Transaction optimized**, **Hot**, **Cool**
- Redundancy: **LRS, ZRS, GRS, GZRS**
- **Snapshots**, **soft delete** and **Azure Backup** for protection
- **Azure File Sync** = on-premises cache for Windows Server
- SMB needs **port 445**
- Use **identity-based access** and **Private Endpoint** for security

---

<a name="sec-11-16"></a>
## 11.16 🧠⚡ Azure Files One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 📁 **Azure Files** | Shared network drive in the cloud |
| 🗂️ **SMB** | Windows file sharing protocol |
| 🐧 **NFS** | Linux file sharing protocol |
| 📸 **Snapshot** | Photo of the share at a moment |
| 🔄 **File Sync** | Local cache of the cloud share |
| 🔌 **Port 445** | Door SMB must use |
| ⚡ **Premium** | SSD-fast file share |

---

<a name="sec-11-17"></a>
## 11.17 🗺️ Azure Files Learning Map

```text
Azure Files
 ├── Basics      → What, Why, Storage Account
 ├── Protocols   → SMB, NFS
 ├── Tiers       → Premium, Transaction optimized, Hot, Cool
 ├── Safety      → Redundancy, Snapshots, Soft Delete, Backup
 ├── Access      → Keys, Identity-based, SAS, Private Endpoint
 └── Hybrid      → Azure File Sync
```

---

<a name="sec-11-18"></a>
## 11.18 ⭐ Azure Files Final Memory

```text
How to share one folder across many VMs?   → Azure Files share
Which port does SMB use?                   → 445
How to cache the share on-premises?        → Azure File Sync
How to protect against deletion?           → Snapshots + Soft delete + Azure Backup
```

> **Azure Files provides managed shared folders that servers can mount like a network drive.**

---

<a name="part-12"></a>
# 🗄️ PART 12 — Azure SQL Database — Managed Relational Database

> **Azure SQL Database = SQL Server Without the Server Work**

---

<a name="sec-12-1"></a>
## 12.1 🗄️ What is Azure SQL Database?

> **Azure SQL Database = Fully Managed Relational Database (SQL Server Engine) in the Cloud**

Azure SQL Database is a **PaaS relational database** built on the **Microsoft SQL Server engine**. Microsoft handles **patching, backups, high availability and monitoring**, so we only manage the **database and its data**.

### 🔹 We can use Azure SQL Database to:

- 🗃️ Store structured data in tables (SQL).
- 🌐 Run the database behind web and mobile applications.
- 📈 Scale performance up or down when needed.
- 🛡️ Get built-in backups, encryption and high availability.

### ⚙️ It Provides components such as:

- 🖥️ Logical SQL Server (the management and login point)
- 🗄️ Single Database / Elastic Pool
- 🔥 Server Firewall and Private Endpoint
- 💾 Automatic Backups
- 🌍 Geo-replication and Failover Groups

to run SQL databases without managing servers.

#### 🏗 Azure SQL Database Basic Flow

```text
🌐 App (connection string)
      │  Port 1433
      ▼
🖥️ Logical SQL Server  (myserver.database.windows.net)
      │   🔥 Firewall / 🔌 Private Endpoint check
      ▼
🗄️ SQL Database "appdb"
      │
      └── 💾 Automatic backups • 🛡️ TDE encryption • 📊 Monitoring
```

#### 🧠 Easy Memory

> **Azure SQL Database = SQL Server Without the Server Work**

#### ⚠ Important

> **A new database is private by default. Allow access using firewall rules, a Private Endpoint or VNet rules.**

> **Do not use the admin login in applications. Use Microsoft Entra ID or a limited user.**

---

<a name="sec-12-2"></a>
## 12.2 🤔 Why Do We Use Azure SQL Database?

### ❌ Without a Managed Database

```text
🖥️ Install SQL Server on a VM
            ↓
🔧 You Patch, Backup, Monitor and Cluster It
            ↓
💥 Failure = Your Problem
```

### ✅ With Azure SQL Database

```text
☁️ Create a Database in Minutes
 ↓
🔄 Automatic Patching and Backups
 ↓
🛡️ Built-in High Availability
 ↓
📈 Scale Without Downtime
```

#### ⭐ Main Reasons

- 🛠️ Less administration (PaaS)
- 🛡️ Built-in high availability (99.99% SLA options)
- 💾 Automatic backups and point-in-time restore
- 📈 Easy scaling
- 🔐 Strong security (encryption, Entra ID, auditing, threat protection)
- 💰 Pay only for the compute and storage you choose

---

<a name="sec-12-3"></a>
## 12.3 🧰 What Does Azure SQL Database Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🗄️ Managed engine | Latest SQL Server engine, always patched |
| 📈 Scale | Change compute size or tier |
| 💤 Serverless | Auto-scale and auto-pause (pay per second) |
| 💾 Backups | Automatic full / differential / log backups |
| 🌍 Geo-replication | Readable copy in another region |
| 🔐 Security | TDE, Always Encrypted, Entra auth, auditing |
| 📊 Intelligent features | Automatic tuning, query performance insights |

---

<a name="sec-12-4"></a>
## 12.4 🔄 Azure SQL Database vs AWS RDS (Know It From AWS)

| 🟠 RDS / Aurora | 🔵 Azure SQL Database |
| --- | --- |
| RDS for SQL Server | **Azure SQL Database / Managed Instance** |
| DB instance | Logical **server** + database |
| Instance class | vCore / DTU service tier |
| Multi-AZ | Zone redundancy |
| Read replica | Geo-replication / readable secondary |
| Automated backups + snapshots | **PITR** + **LTR** |
| Parameter group | Database-scoped configuration |
| Security Group | **Firewall rules / Private Endpoint** |
| IAM DB authentication | **Entra ID authentication** |
| Aurora Serverless | SQL **Serverless** (auto-pause) |
| Cross-region read replica / Global DB | **Failover groups** |

### ⚡ Key Differences

- 🖥️ In Azure you create a **logical SQL server** first (admin login, firewall), then databases inside it.
- 💰 Choose **vCore or DTU** model, and **provisioned or serverless** compute.
- 🧩 For MySQL / PostgreSQL / MariaDB, Azure has separate **Azure Database for ...** services.

#### 🧠 Easy Memory

> **RDS instance = Azure SQL server + database**

---

<a name="sec-12-5"></a>
## 12.5 🧩 Deployment Options

| Option | Meaning | Best For |
| --- | --- | --- |
| 🗄️ **Single Database** | One isolated database with its own resources | Most new cloud apps |
| 🏊 **Elastic Pool** | Many databases share one pool of resources | Many databases with varied load (SaaS) |
| 🏢 **SQL Managed Instance** | Almost 100% SQL Server compatible, near-full instance features | Lift-and-shift of existing SQL Server apps |
| 🖥️ **SQL Server on VM** | Full control (IaaS) | Special OS / version needs |

```text
Less Control, Less Work  ◄──────────────►  More Control, More Work
 Single DB / Elastic Pool → Managed Instance → SQL Server on VM
```

---

<a name="sec-12-6"></a>
## 12.6 💰 Purchasing and Service Tiers

| Model | Meaning |
| --- | --- |
| **vCore** ⭐ | Choose vCores, memory and storage separately (flexible, recommended) |
| **DTU** | Bundled measure of CPU, memory and I/O (simple, older) |

| Service Tier (vCore) | Best For |
| --- | --- |
| **General Purpose** | Most business apps, balanced cost |
| **Business Critical** | Low latency, high resilience, readable replica |
| **Hyperscale** | Very large databases, fast scale and restore |

| Compute Tier | Meaning |
| --- | --- |
| **Provisioned** | Fixed compute, always on |
| **Serverless** | Auto-scales, can **auto-pause** when idle (General Purpose) |

---

<a name="sec-12-7"></a>
## 12.7 ⚙️ Creating a Server and Database (CLI)

```bash
# Logical server
az sql server create -g my-rg -n mysqlserver12345 -l centralindia \
  --admin-user sqladmin --admin-password '<StrongPassword!>'

# Database (serverless, General Purpose)
az sql db create -g my-rg -s mysqlserver12345 -n appdb \
  --edition GeneralPurpose --compute-model Serverless \
  --family Gen5 --capacity 2 --auto-pause-delay 60

# Allow your client IP (firewall rule)
az sql server firewall-rule create -g my-rg -s mysqlserver12345 \
  -n myip --start-ip-address 203.0.113.10 --end-ip-address 203.0.113.10

# List databases
az sql db list -g my-rg -s mysqlserver12345 -o table
```

Connect:

```bash
sqlcmd -S mysqlserver12345.database.windows.net -d appdb -U sqladmin -P '<password>'
```

---

<a name="sec-12-8"></a>
## 12.8 🔐 Networking and Access Control

| Method | Meaning |
| --- | --- |
| 🔥 **Server firewall rules** | Allow public IP ranges |
| 🔌 **Private Endpoint** ⭐ | Private IP in your VNet (disable public access) |
| 🛣️ **VNet service endpoint rules** | Allow a subnet (older approach) |
| 🌐 **Allow Azure services** | Lets other Azure services connect (use carefully) |

| Authentication | Meaning |
| --- | --- |
| 🪪 **Microsoft Entra ID** ⭐ | Users, groups, managed identities, MFA |
| 🔑 **SQL authentication** | Username and password |

> 🧠 Best practice: **Entra authentication + Managed Identity + Private Endpoint + public access disabled**.

---

<a name="sec-12-9"></a>
## 12.9 🛡️ Security Features

| Feature | Meaning |
| --- | --- |
| 🔒 **TDE (Transparent Data Encryption)** | Encrypts data at rest (on by default) |
| 🧬 **Always Encrypted** | Sensitive columns encrypted so even admins cannot read them |
| 🎭 **Dynamic Data Masking** | Hide parts of data from some users |
| 📜 **Auditing** | Log database events to storage / Log Analytics |
| 🕵️ **Microsoft Defender for SQL** | Detect threats and vulnerabilities |
| 🧱 **Row-Level Security** | Limit which rows a user can see |

---

<a name="sec-12-10"></a>
## 12.10 💾 Backups and Restore

| Backup Type | Details |
| --- | --- |
| ⏱️ **Point-in-time restore (PITR)** | Automatic; retention 1–35 days (default 7) |
| 🗓️ **Long-term retention (LTR)** | Weekly / monthly / yearly copies up to 10 years |
| 🌍 **Geo-restore** | Restore from geo-redundant backup to another region |

```bash
az sql db restore -g my-rg -s mysqlserver12345 -n appdb \
  --dest-name appdb-restored --time "2026-11-01T10:00:00"
```

> 🧠 Azure SQL Database backups are **automatic**; no Azure Backup vault is needed.

---

<a name="sec-12-11"></a>
## 12.11 🌍 High Availability and Disaster Recovery

| Feature | Meaning |
| --- | --- |
| 🏢 **Zone redundancy** | Replicas in different availability zones |
| 🌍 **Active geo-replication** | Readable secondary database in another region |
| 🔁 **Failover groups** | Group of databases that fail over together with one endpoint |

```text
🌍 Region A (Primary)  ══ replication ══►  🌍 Region B (Secondary)
        ▲
        └── App uses failover group endpoint (no connection string change)
```

---

<a name="sec-12-12"></a>
## 12.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| `Cannot open server` / firewall error | Client IP not allowed; add firewall rule or use Private Endpoint |
| Login failed | Wrong user / password / Entra setup |
| First query slow (serverless) | Database was paused; resumes on first connection |
| High CPU / slow queries | Check Query Performance Insight, add indexes, scale up |
| Timeouts from app | Add retry logic for transient errors; check connection limits |
| Name resolves to public IP | Private DNS zone `privatelink.database.windows.net` not linked |

---

<a name="sec-12-13"></a>
## 12.13 🏗️ Real Example: Web App with Private Database

### 🎯 Requirement

A web app needs a **managed SQL database** that is **not exposed to the internet**.

### 🏗 Architecture

```text
👥 Users → 🌐 App Service ──(Managed Identity, VNet)──► 🔌 Private Endpoint ──► 🗄️ Azure SQL (public access OFF)
                                                              ▲
                                                 🧭 privatelink.database.windows.net
```

### 🪜 Steps to Build It

```text
1. Create SQL server and database (General Purpose, serverless)
2. Set a Microsoft Entra admin
3. Create a Private Endpoint and the private DNS zone
4. Disable public network access
5. Give the web app a Managed Identity and create a database user for it
6. ✅ App connects privately without a password
```

### ✅ Why This Is Better

| ❌ SQL on a VM | ✅ Azure SQL Database |
| --- | --- |
| You patch and back up | Automatic |
| Manual high availability | Built-in |
| Public exposure risk | Private Endpoint |
| Fixed size | Scale or serverless |

---

<a name="sec-12-14"></a>
## 12.14 📌 Azure SQL Database Quick Revision

- Azure SQL Database = **managed SQL Server engine** (PaaS)
- Options: **Single DB, Elastic Pool, Managed Instance**, SQL on VM (IaaS)
- Models: **vCore** (recommended) and **DTU**
- Tiers: **General Purpose, Business Critical, Hyperscale**; **Serverless** can auto-pause
- Access: **Firewall rules**, **Private Endpoint**, **Entra ID**
- Security: **TDE (default)**, Always Encrypted, Auditing, Defender
- Backups: **automatic**, PITR (1–35 days), **LTR** up to 10 years
- DR: **Geo-replication** and **Failover groups**
- Port **1433**

---

<a name="sec-12-15"></a>
## 12.15 🧠⚡ Azure SQL Database One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🗄️ **Azure SQL DB** | Managed SQL database |
| 🏊 **Elastic Pool** | Databases sharing resources |
| 🏢 **Managed Instance** | Almost full SQL Server in the cloud |
| 💤 **Serverless** | Auto-scale and auto-pause |
| 🔌 **Private Endpoint** | Private IP for the database |
| 💾 **PITR** | Restore to any time in the retention period |
| 🔁 **Failover Group** | Automatic cross-region failover |

---

<a name="sec-12-16"></a>
## 12.16 🗺️ Azure SQL Database Learning Map

```text
Azure SQL Database
 ├── Basics      → What, Why, Logical Server
 ├── Options     → Single, Elastic Pool, Managed Instance
 ├── Sizing      → vCore / DTU, Tiers, Serverless
 ├── Security    → Firewall, Private Endpoint, Entra ID, TDE
 ├── Protection  → Backups, PITR, LTR
 └── Resilience  → Zones, Geo-replication, Failover Groups
```

---

<a name="sec-12-17"></a>
## 12.17 ⭐ Azure SQL Database Final Memory

```text
Managed SQL database in Azure?             → Azure SQL Database
Many databases, shared cost?               → Elastic Pool
Need near 100% SQL Server compatibility?   → SQL Managed Instance
How to keep it off the internet?           → Private Endpoint + disable public access
How to protect against region failure?     → Failover group
```

> **Azure SQL Database is a managed SQL Server database where Azure handles servers, patches, backups and availability.**

---

<a name="part-13"></a>
# ⚖️ PART 13 — Azure Load Balancer — Layer 4 Traffic Distribution

> **Load Balancer = Spreads TCP / UDP Traffic Across Healthy Servers**

---

<a name="sec-13-1"></a>
## 13.1 ⚖️ What is Azure Load Balancer?

> **Azure Load Balancer = Layer 4 (TCP / UDP) Traffic Distributor**

Azure Load Balancer **spreads incoming network traffic across many healthy backend VMs**, so no single VM gets overloaded. It works at **Layer 4 (Transport layer)**, using IP address and port.

### 🔹 We can use Load Balancer to:

- ⚖️ Share traffic between VMs or VM Scale Set instances.
- 🛡️ Send traffic only to **healthy** servers.
- 🌐 Make an app available on a **public IP** or on a **private IP** (internal).
- 🚪 Provide **outbound internet access** for backend VMs.

### ⚙️ It Provides components such as:

- 🎯 Frontend IP Configuration
- 🖥️ Backend Pool
- ❤️ Health Probes
- 📏 Load Balancing Rules
- 🚪 Inbound NAT Rules and Outbound Rules

to distribute traffic with high availability.

#### 🏗 Load Balancer Basic Flow

```text
👥 Users
   │  Public IP : 80
   ▼
⚖️ Azure Load Balancer
   │   ❤️ Health Probe checks each VM
   ├──────────► 🖥️ VM 1  ✅
   ├──────────► 🖥️ VM 2  ✅
   └──────────► 🖥️ VM 3  ❌ (unhealthy → no traffic)
```

#### 🧠 Easy Memory

> **Load Balancer = Traffic Police Who Sends Cars to Free Lanes**

#### ⚠ Important

> **Load Balancer works on Layer 4. It does not read URLs or HTTP headers. For that, use Application Gateway.**

> **Use the Standard SKU. The Basic SKU has been retired.**

---

<a name="sec-13-2"></a>
## 13.2 🤔 Why Do We Use Load Balancer?

Suppose one web server handles all users.

### ❌ Without Load Balancer

```text
👥 All Users → 🖥️ One VM
            ↓
📈 Traffic Increases
            ↓
🐌 VM Overloaded or 💥 VM Fails = Downtime
```

### ✅ With Load Balancer

```text
👥 Users → ⚖️ Load Balancer → 🖥️ VM 1 / VM 2 / VM 3
 ↓
❤️ Unhealthy VM Is Skipped Automatically
 ↓
✅ App Stays Available
```

#### ⭐ Main Reasons

- 🛡️ High availability (no single point of failure)
- 📈 Handle more traffic by adding VMs
- ❤️ Automatic health checks
- ⚡ Very fast, low latency (Layer 4)
- 🔐 Internal load balancing for private tiers (app, database)

---

<a name="sec-13-3"></a>
## 13.3 🧰 What Does Load Balancer Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🎯 Frontend IP | The IP address users connect to (public or private) |
| 🖥️ Backend Pool | The VMs / instances that receive traffic |
| ❤️ Health Probe | Checks if a backend is working |
| 📏 Load Balancing Rule | Maps frontend IP:port → backend pool:port |
| 🚪 Inbound NAT Rule | Direct a port to one specific VM (e.g. SSH) |
| 📤 Outbound Rule | Controls outbound internet (SNAT) |
| 🌍 Zone Redundancy | Frontend survives a zone failure |

---

<a name="sec-13-4"></a>
## 13.4 🔄 Azure Load Balancer vs AWS ELB (Know It From AWS)

| 🟠 AWS ELB | 🔵 Azure |
| --- | --- |
| **NLB** (Layer 4) | **Azure Load Balancer** |
| **ALB** (Layer 7) | **Application Gateway** |
| Gateway Load Balancer | Gateway Load Balancer SKU |
| Target Group | Backend Pool |
| Listener + Rule | Load balancing rule |
| Health check | Health probe |
| Cross-zone load balancing | Zone-redundant frontend |
| Global Accelerator | Global tier Load Balancer / Front Door |

### ⚡ Key Differences

- 🧩 Azure splits ELB types into **different services**: L4 = Load Balancer, L7 = Application Gateway.
- 🔒 **Standard SKU is closed by default**; traffic must be allowed in the **NSG**.

#### 🧠 Easy Memory

> **NLB = Azure Load Balancer, ALB = Application Gateway**

---

<a name="sec-13-5"></a>
## 13.5 🌐 Public vs Internal Load Balancer

| Type | Frontend IP | Use |
| --- | --- | --- |
| 🌍 **Public** | Public IP address | Internet-facing apps |
| 🔒 **Internal (Private)** | Private IP inside the VNet | Between tiers (web → app → DB), hybrid apps |

```text
🌍 Internet → ⚖️ Public LB → 🖥️ Web Tier → ⚖️ Internal LB → 🖥️ App Tier → 🗄️ DB
```

---

<a name="sec-13-6"></a>
## 13.6 🏷️ SKUs and Tiers

| SKU | Notes |
| --- | --- |
| **Standard** ⭐ | Zone redundant, SLA, up to large backend pools, secure by default |
| **Gateway** | For chaining network virtual appliances (firewalls) |
| ~~Basic~~ | Retired, do not use |

| Tier | Meaning |
| --- | --- |
| **Regional** | Backends in one region |
| **Global** | Cross-region load balancing, one anycast public IP |

> ⚠ **Standard SKU is secure by default**: inbound traffic is **blocked until you allow it with a Network Security Group (NSG)**.

---

<a name="sec-13-7"></a>
## 13.7 ❤️ Health Probes

A **health probe** checks backends regularly. If a VM fails the probe, it **stops receiving new traffic**.

| Probe Type | Check |
| --- | --- |
| **TCP** | Can a TCP connection open on the port? |
| **HTTP / HTTPS** | Does the path (e.g. `/health`) return `200 OK`? |

```text
Probe every 5 seconds → 2 failures → VM marked unhealthy → no traffic
                        success    → VM healthy again → traffic returns
```

> 🧠 Use an **HTTP probe on `/health`** so the app itself is checked, not only the port.

---

<a name="sec-13-8"></a>
## 13.8 📏 Load Balancing Rules and Distribution

A **rule** says: *traffic arriving at frontend IP and port → send to backend pool and port*.

Default distribution is **5-tuple hash**:

```text
Source IP + Source Port + Destination IP + Destination Port + Protocol
```

| Session Persistence | Meaning |
| --- | --- |
| **None** (default) | Any VM can get any new connection |
| **Client IP** (2-tuple) | Same client IP goes to the same VM |
| **Client IP and protocol** (3-tuple) | Same client IP + protocol goes to the same VM |

---

<a name="sec-13-9"></a>
## 13.9 ⚙️ Creating a Load Balancer (CLI)

```bash
# Public IP (Standard)
az network public-ip create -g my-rg -n lb-pip --sku Standard

# Load balancer with frontend and backend pool
az network lb create -g my-rg -n web-lb --sku Standard \
  --public-ip-address lb-pip \
  --frontend-ip-name web-frontend --backend-pool-name web-backend

# Health probe
az network lb probe create -g my-rg --lb-name web-lb -n http-probe \
  --protocol http --port 80 --path /

# Load balancing rule
az network lb rule create -g my-rg --lb-name web-lb -n http-rule \
  --protocol Tcp --frontend-port 80 --backend-port 80 \
  --frontend-ip-name web-frontend --backend-pool-name web-backend \
  --probe-name http-probe
```

Then add VM NICs (or a VM Scale Set) to the backend pool, and allow port 80 in the **NSG**.

---

<a name="sec-13-10"></a>
## 13.10 🚪 Inbound NAT and Outbound Rules

- 🚪 **Inbound NAT rule**: forward a specific frontend port to one VM, e.g. `LB:50001 → VM1:22` for SSH.
- 📤 **Outbound rules**: control how backend VMs reach the internet (SNAT). For many VMs, use a **NAT Gateway** to avoid SNAT port exhaustion.

---

<a name="sec-13-11"></a>
## 13.11 ⚖️ Load Balancer vs Application Gateway vs Front Door vs Traffic Manager

| Service | Layer | Scope | Best For |
| --- | --- | --- | --- |
| ⚖️ **Load Balancer** | Layer 4 (TCP / UDP) | Regional | Any TCP / UDP traffic, very fast |
| 🌐 **Application Gateway** | Layer 7 (HTTP / HTTPS) | Regional | URL routing, SSL, WAF |
| 🌍 **Front Door** | Layer 7 | Global | Global web apps, CDN, WAF |
| 🧭 **Traffic Manager** | DNS | Global | DNS-based routing between regions |

---

<a name="sec-13-12"></a>
## 13.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| Cannot reach app from internet | NSG blocks port (Standard LB is closed by default) |
| All backends unhealthy | Wrong probe port / path, or app not running |
| Cannot connect from a backend VM to its own LB frontend | Internal LB limitation: a backend cannot use the LB frontend to reach itself |
| Outbound connections fail | SNAT port exhaustion; use NAT Gateway or outbound rules |
| Traffic goes to one VM only | Session persistence is set, or few client IPs |

---

<a name="sec-13-13"></a>
## 13.13 🏗️ Real Example: Highly Available Web App

### 🎯 Requirement

A web app on **3 VMs** must stay online even if one VM or one zone fails.

### 🏗 Architecture

```text
🌍 Internet
   │
   ▼
⚖️ Standard Public Load Balancer (zone redundant)
   │   Probe: HTTP /health
   ├─► 🖥️ VM 1 (Zone 1)
   ├─► 🖥️ VM 2 (Zone 2)
   └─► 🖥️ VM 3 (Zone 3)
```

### 🪜 Steps to Build It

```text
1. Create a Standard public IP
2. Create the load balancer with frontend and backend pool
3. Add an HTTP health probe on /health
4. Add a rule: port 80 → 80
5. Add the 3 VMs (or a VMSS) to the backend pool
6. Allow port 80 in the NSG
7. ✅ Stop one VM → traffic continues on the other two
```

### ✅ Why This Is Better

| ❌ Single VM | ✅ With Load Balancer |
| --- | --- |
| One failure = downtime | Failure is hidden from users |
| Hard to add capacity | Add VMs behind the LB |
| No health checks | Automatic health checks |
| Single zone risk | Zone-redundant design |

---

<a name="sec-13-14"></a>
## 13.14 📌 Load Balancer Quick Revision

- Azure Load Balancer = **Layer 4** (TCP / UDP) load balancer
- Types: **Public** and **Internal**
- Parts: **Frontend IP, Backend Pool, Health Probe, LB Rule**, NAT and Outbound rules
- **Standard SKU** is the one to use; it needs an **NSG** to allow traffic
- Distribution: **5-tuple hash**; optional session persistence
- **Global tier** gives cross-region load balancing
- For HTTP features (URL routing, WAF), use **Application Gateway**

---

<a name="sec-13-15"></a>
## 13.15 🧠⚡ Load Balancer One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| ⚖️ **Load Balancer** | Spreads TCP / UDP traffic to healthy VMs |
| 🎯 **Frontend IP** | Address users connect to |
| 🖥️ **Backend Pool** | The servers behind it |
| ❤️ **Health Probe** | Checks if a server is alive |
| 📏 **Rule** | Frontend port → backend port |
| 🔒 **Internal LB** | Private, inside the VNet |
| 🛡️ **NSG** | Must allow traffic for Standard SKU |

---

<a name="sec-13-16"></a>
## 13.16 🗺️ Load Balancer Learning Map

```text
Load Balancer
 ├── Basics      → What, Why, Layer 4
 ├── Types       → Public, Internal, Regional, Global
 ├── Parts       → Frontend, Backend Pool, Probe, Rule
 ├── Extras      → Inbound NAT, Outbound Rules, NAT Gateway
 ├── Security    → Standard SKU + NSG
 └── Compare     → Application Gateway, Front Door, Traffic Manager
```

---

<a name="sec-13-17"></a>
## 13.17 ⭐ Load Balancer Final Memory

```text
How to spread TCP / UDP traffic?          → Azure Load Balancer
How to know if a VM is healthy?           → Health Probe
How to balance private tiers?             → Internal Load Balancer
How to route by URL path?                 → Application Gateway (not LB)
```

> **Azure Load Balancer distributes Layer 4 traffic across healthy backends to keep applications available.**

---

<a name="part-14"></a>
# 🛣️ PART 14 — Azure Application Gateway — Layer 7 Load Balancer and WAF

> **Application Gateway = Smart Web Traffic Manager with a Web Firewall**

---

<a name="sec-14-1"></a>
## 14.1 🌐 What is Azure Application Gateway?

> **Application Gateway = Layer 7 (HTTP / HTTPS) Load Balancer with WAF**

Azure Application Gateway is a **web traffic load balancer** that works at **Layer 7 (Application layer)**. It can make decisions using the **URL path, host name and HTTP headers**, and it can also **protect web apps with a Web Application Firewall (WAF)**.

### 🔹 We can use Application Gateway to:

- 🧭 Route traffic by URL path (`/images` → one pool, `/api` → another pool).
- 🌍 Host many websites behind one gateway (multi-site).
- 🔐 Handle HTTPS / SSL termination in one place.
- 🛡️ Protect apps from common attacks using WAF.
- 📈 Autoscale with traffic (v2 SKU).

### ⚙️ It Provides components such as:

- 🎯 Frontend IP
- 👂 Listeners
- 📏 Routing Rules
- 🖥️ Backend Pools
- ⚙️ Backend Settings (HTTP Settings)
- ❤️ Health Probes
- 🛡️ WAF Policy

to manage and secure web traffic.

#### 🏗 Application Gateway Basic Flow

```text
👥 Users (HTTPS)
      │
      ▼
🌐 Application Gateway  (+ 🛡️ WAF)
 ┌─ 👂 Listener (port 443, host name)
 ├─ 📏 Rule (path / host based)
 └─ ⚙️ Backend Settings + ❤️ Probe
      │
 ┌────┴────────────┐
 ▼                 ▼
🖥️ Web Pool      🖥️ API Pool
(/ , /images)    (/api/*)
```

#### 🧠 Easy Memory

> **Application Gateway = Smart Receptionist Who Reads the Address and Sends You to the Right Room**

#### ⚠ Important

> **Application Gateway needs its own dedicated subnet.**

> **Use the v2 SKUs (Standard_v2 / WAF_v2). The older v1 is retired.**

---

<a name="sec-14-2"></a>
## 14.2 🤔 Why Do We Use Application Gateway?

Suppose one site has a website, an API and an admin portal.

### ❌ Without Application Gateway

```text
🌍 Every Server Has Its Own Public IP and SSL Certificate
            ↓
🔧 Many Certificates and Rules to Manage
            ↓
🕳️ Web Attacks Reach Servers Directly
```

### ✅ With Application Gateway

```text
🌐 One Entry Point for All Web Traffic
 ↓
🔐 SSL Handled in One Place
 ↓
🧭 Requests Routed by URL / Host
 ↓
🛡️ WAF Blocks Common Attacks
```

#### ⭐ Main Reasons

- 🧭 Smart routing by URL, host and headers
- 🔐 Central SSL / TLS termination
- 🛡️ Built-in WAF (SQL injection, XSS and more)
- 📈 Autoscaling and zone redundancy (v2)
- 🍪 Cookie-based session affinity
- 🔁 Rewrite headers and URLs, redirect HTTP → HTTPS

---

<a name="sec-14-3"></a>
## 14.3 🧰 What Does Application Gateway Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🧭 Path-based routing | Different URL paths → different backend pools |
| 🌍 Multi-site hosting | Many host names on one gateway |
| 🔐 SSL / TLS termination | Decrypt at the gateway; optional end-to-end TLS |
| 🛡️ WAF | Protect against OWASP top threats |
| 🔁 Redirect and Rewrite | HTTP → HTTPS, change headers / URLs |
| 🍪 Session affinity | Keep a user on the same backend |
| 📈 Autoscale | Scale with traffic (v2) |
| ☸️ AGIC | Ingress controller for AKS |

---

<a name="sec-14-4"></a>
## 14.4 🔄 Application Gateway vs AWS ALB (Know It From AWS)

| 🟠 ALB (+ WAF) | 🔵 Application Gateway (+ WAF) |
| --- | --- |
| Listener (80 / 443) | Listener |
| Listener rules (path, host) | Routing rules (path-based, multi-site) |
| Target Group | Backend Pool |
| Health check | Health probe |
| ACM certificate | Certificate in Key Vault / uploaded |
| AWS WAF | Built-in **WAF policy** (OWASP rules) |
| Redirect / fixed response | Redirect and rewrite rules |
| ALB Ingress Controller (EKS) | **AGIC** (AKS) |

### ⚡ Key Differences

- 🧩 Application Gateway needs its **own dedicated subnet**.
- 🛡️ WAF is part of the **WAF_v2 SKU**, not a separate service attached later.

#### 🧠 Easy Memory

> **ALB = Application Gateway**

---

<a name="sec-14-5"></a>
## 14.5 🧩 Application Gateway Components

```text
Frontend IP ──► Listener ──► Routing Rule ──► Backend Pool
                                  │               ▲
                                  └─ Backend Settings + Health Probe
```

| Component | Meaning |
| --- | --- |
| 🎯 **Frontend IP** | Public and / or private IP of the gateway |
| 👂 **Listener** | Waits for requests on a port + protocol (+ host name) |
| 📏 **Request Routing Rule** | Connects a listener to a backend pool and backend settings |
| 🖥️ **Backend Pool** | VMs, VMSS, App Service, IPs, FQDNs |
| ⚙️ **Backend Settings** | Protocol, port, cookie affinity, timeout for backend calls |
| ❤️ **Health Probe** | Checks backend health |

> 🧠 Listener types: **Basic** (one site) and **Multi-site** (host-name based).

---

<a name="sec-14-6"></a>
## 14.6 🧭 Routing Types

### 🛣️ Path-Based Routing

```text
https://shop.com/images/*  →  🖼️ Image Pool
https://shop.com/api/*     →  ⚙️ API Pool
https://shop.com/*         →  🌐 Web Pool (default)
```

### 🌍 Multi-Site (Host-Based) Routing

```text
www.shop.com   →  Pool A
blog.shop.com  →  Pool B
```

---

<a name="sec-14-7"></a>
## 14.7 🔐 SSL / TLS Termination

| Mode | Meaning |
| --- | --- |
| **SSL Termination** | HTTPS ends at the gateway, traffic to backend is HTTP |
| **End-to-End TLS** | Gateway decrypts, inspects, then re-encrypts to backend |

```text
👤 Browser ──HTTPS──► 🌐 App Gateway ──HTTP or HTTPS──► 🖥️ Backend
                        (certificate here)
```

- Certificates can be stored in **Azure Key Vault** and used through a **managed identity**.

---

<a name="sec-14-8"></a>
## 14.8 🛡️ Web Application Firewall (WAF)

WAF checks every HTTP request against rules (based on **OWASP Core Rule Set**).

| Mode | Meaning |
| --- | --- |
| 🔍 **Detection** | Log threats only |
| 🚫 **Prevention** | Log and **block** threats |

WAF protects from:

- 💉 SQL injection
- 🧪 Cross-site scripting (XSS)
- 🤖 Bad bots
- 🧱 Other common web attacks

> 🧠 Start with **Detection**, tune the rules, then move to **Prevention**.

---

<a name="sec-14-9"></a>
## 14.9 ⚙️ Creating an Application Gateway (CLI)

```bash
# Dedicated subnet for the gateway
az network vnet create -g my-rg -n my-vnet --address-prefix 10.0.0.0/16 \
  --subnet-name appgw-subnet --subnet-prefix 10.0.1.0/24

az network public-ip create -g my-rg -n appgw-pip --sku Standard

az network application-gateway create \
  -g my-rg -n my-appgw \
  --sku Standard_v2 --capacity 2 \
  --vnet-name my-vnet --subnet appgw-subnet \
  --public-ip-address appgw-pip \
  --http-settings-port 80 --http-settings-protocol Http \
  --frontend-port 80 \
  --servers 10.0.2.4 10.0.2.5
```

> ⏱️ Creating an Application Gateway can take several minutes.

---

<a name="sec-14-10"></a>
## 14.10 🔁 Redirects and Rewrites

- 🔁 **Redirect**: send HTTP (80) users to HTTPS (443) automatically.
- ✍️ **Rewrite**: add or change request / response headers and URLs (e.g. add `X-Forwarded-For`, remove `Server` header).

---

<a name="sec-14-11"></a>
## 14.11 ☸️ Application Gateway for AKS (AGIC)

**Application Gateway Ingress Controller (AGIC)** lets an AKS cluster use Application Gateway as its Ingress. Kubernetes Ingress rules are converted into gateway rules automatically.

```text
🌍 Internet → 🌐 App Gateway (+WAF) → ☸️ AKS Pods
```

---

<a name="sec-14-12"></a>
## 14.12 ⚖️ Application Gateway vs Load Balancer

| Point | 🌐 Application Gateway | ⚖️ Load Balancer |
| --- | --- | --- |
| Layer | 7 (HTTP / HTTPS) | 4 (TCP / UDP) |
| Routing | URL, host, headers | IP and port |
| SSL termination | ✅ Yes | ❌ No |
| WAF | ✅ Yes | ❌ No |
| Protocols | HTTP, HTTPS, HTTP/2, WebSocket | Any TCP / UDP |
| Speed | Slightly higher latency | Very low latency |

---

<a name="sec-14-13"></a>
## 14.13 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| **502 Bad Gateway** | Backend unhealthy, wrong probe, or backend not responding |
| Backend shows Unhealthy | Check probe path / port, NSG rules, host header |
| Cannot create gateway | Subnet is not dedicated or too small |
| HTTPS certificate error | Wrong certificate, missing chain, or wrong host name |
| WAF blocks valid requests | Tune or exclude WAF rules (false positive) |

---

<a name="sec-14-14"></a>
## 14.14 🏗️ Real Example: Secure Web App with WAF

### 🎯 Requirement

A company has a **web app and an API** and wants **HTTPS, one public entry point and attack protection**.

### 🏗 Architecture

```text
🌍 Internet
   │ HTTPS
   ▼
🌐 Application Gateway (WAF_v2, certificate from 🔐 Key Vault)
   ├── /api/*  → ⚙️ API App Service
   └── /*      → 🌐 Web App Service
```

### 🪜 Steps to Build It

```text
1. Create a VNet and a dedicated subnet for the gateway
2. Create the Application Gateway (WAF_v2) with a public IP
3. Add backend pools: Web and API
4. Add path rules: /api/* → API pool, default → Web pool
5. Add HTTPS listener with the certificate; redirect HTTP → HTTPS
6. Turn WAF on in Detection mode, tune it, then use Prevention
7. ✅ Users reach the apps through one secure URL
```

### ✅ Why This Is Better

| ❌ Direct Server Access | ✅ Application Gateway |
| --- | --- |
| Many public endpoints | One protected entry point |
| Many certificates | One place for SSL |
| No attack filtering | WAF blocks common attacks |
| Simple round-robin | URL and host-based routing |

---

<a name="sec-14-15"></a>
## 14.15 📌 Application Gateway Quick Revision

- Application Gateway = **Layer 7** load balancer for **web traffic**
- Parts: **Frontend IP, Listener, Routing Rule, Backend Pool, Backend Settings, Health Probe**
- Routing: **path-based** and **multi-site**
- **SSL termination** and **end-to-end TLS**
- **WAF** protects from OWASP threats (Detection / Prevention)
- Needs a **dedicated subnet**; use **v2** SKUs
- **AGIC** connects it to AKS

---

<a name="sec-14-16"></a>
## 14.16 🧠⚡ Application Gateway One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🌐 **Application Gateway** | Web traffic manager with brains |
| 👂 **Listener** | Waits for requests |
| 📏 **Rule** | Listener → backend pool |
| 🧭 **Path-based routing** | URL decides the pool |
| 🛡️ **WAF** | Firewall for web attacks |
| 🔐 **SSL termination** | HTTPS ends at the gateway |
| ☸️ **AGIC** | Ingress for AKS |

---

<a name="sec-14-17"></a>
## 14.17 🗺️ Application Gateway Learning Map

```text
Application Gateway
 ├── Basics      → What, Why, Layer 7
 ├── Components  → Frontend, Listener, Rule, Pool, Settings, Probe
 ├── Routing     → Path-based, Multi-site, Redirect, Rewrite
 ├── Security    → SSL, End-to-End TLS, WAF
 ├── Scale       → v2 Autoscale, Zones
 └── Integrate   → Key Vault, App Service, AKS (AGIC)
```

---

<a name="sec-14-18"></a>
## 14.18 ⭐ Application Gateway Final Memory

```text
How to route traffic by URL path?       → Application Gateway
How to host many sites on one gateway?  → Multi-site listeners
How to block SQL injection and XSS?     → WAF
How to manage HTTPS in one place?       → SSL termination
```

> **Application Gateway is a smart Layer 7 entry point that routes and protects web traffic.**

---

<a name="part-15"></a>
# 🧭 PART 15 — Azure DNS — Domain Name Hosting

> **Azure DNS = Turns Names into IP Addresses for Your Domains**

---

<a name="sec-15-1"></a>
## 15.1 🧭 What is Azure DNS?

> **Azure DNS = Hosting for DNS Domains on Microsoft's Global Name Servers**

DNS (Domain Name System) converts a **name** like `www.example.com` into an **IP address** like `20.50.10.5`. **Azure DNS hosts your DNS zones and records** on Azure name servers, so name lookups for your domain are answered fast and reliably.

### 🔹 We can use Azure DNS to:

- 🌍 Host a **public domain** (e.g. `example.com`) in Azure.
- 🔒 Create **private names** that work only inside a Virtual Network.
- 🔗 Point names to Azure resources using **alias records**.
- 🧑‍💻 Manage DNS using the Portal, CLI, ARM templates and RBAC.

### ⚙️ It Provides components such as:

- 🌍 Public DNS Zones
- 🔒 Private DNS Zones
- 📋 Record Sets (A, AAAA, CNAME, MX, TXT ...)
- 🔗 Alias Records
- 🔁 Private Resolver (for hybrid DNS)

to manage names for internet and private networks.

#### 🏗 Azure DNS Basic Flow

```text
👤 User types www.example.com
        │
        ▼
🌍 Domain Registrar (NS records point to Azure DNS)
        │
        ▼
🧭 Azure DNS Zone: example.com
   www  A  20.50.10.5
        │
        ▼
🌐 Browser connects to 20.50.10.5
```

#### 🧠 Easy Memory

> **DNS = Phone Book of the Internet, Azure DNS = Microsoft Keeps Your Page of the Phone Book**

#### ⚠ Important

> **Azure DNS does not sell or register domain names. You buy the domain from a registrar, then host the zone in Azure DNS.**

---

<a name="sec-15-2"></a>
## 15.2 🤔 Why Do We Use Azure DNS?

### ❌ Without Azure DNS

```text
🧑‍💻 Separate DNS Provider, Separate Login, Separate Tools
            ↓
🔧 DNS Changes Not Part of Azure Automation
            ↓
🕳️ Hard to Control Who Can Edit DNS
```

### ✅ With Azure DNS

```text
🧭 DNS Zones Live Next to Your Azure Resources
 ↓
🛡️ RBAC, Activity Log and Locks Protect Records
 ↓
🔁 Manage with CLI / Templates / Pipelines
 ↓
🌍 Fast Answers from Global Name Servers
```

#### ⭐ Main Reasons

- 🛡️ Secure: RBAC, locks and activity logs
- ⚡ Fast and reliable with global anycast name servers
- 🔁 Automation: CLI, ARM / Bicep, Terraform
- 🔗 Alias records follow Azure resources automatically
- 🔒 Private DNS zones for internal names

---

<a name="sec-15-3"></a>
## 15.3 🧰 What Does Azure DNS Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🌍 Public zones | Names visible on the internet |
| 🔒 Private zones | Names visible only inside linked VNets |
| 📋 Many record types | A, AAAA, CNAME, MX, NS, TXT, SRV, CAA, PTR, SOA |
| 🔗 Alias records | Point to Azure resources (Public IP, Front Door, Traffic Manager) |
| 🔁 DNS Private Resolver | Resolve names between Azure and on-premises |
| 🛡️ RBAC and locks | Control who can change records |

---

<a name="sec-15-4"></a>
## 15.4 🔄 Azure DNS vs AWS Route 53 (Know It From AWS)

| 🟠 Route 53 | 🔵 Azure |
| --- | --- |
| Hosted zone (public) | **Public DNS zone** |
| Private hosted zone | **Private DNS zone** (+ VNet link) |
| Alias record | **Alias record** |
| Routing policies (weighted, latency, geo, failover) | **Traffic Manager** (not inside Azure DNS) |
| Health checks | Traffic Manager endpoint monitoring |
| Domain registration | **App Service Domains** (Azure DNS does not register domains) |
| Route 53 Resolver | **DNS Private Resolver** |

### ⚡ Key Differences

- 🧭 Route 53 is DNS + registrar + routing policies in one. In Azure these are **separate services**.
- 🔒 Private zones must be **linked to VNets**; auto-registration is optional.

#### 🧠 Easy Memory

> **Route 53 = Azure DNS + Traffic Manager (+ App Service Domains)**

---

<a name="sec-15-5"></a>
## 15.5 📋 DNS Record Types

| Record | Meaning | Example |
| --- | --- | --- |
| **A** | Name → IPv4 address | `www → 20.50.10.5` |
| **AAAA** | Name → IPv6 address | `www → 2001:db8::1` |
| **CNAME** | Name → another name | `blog → myblog.azurewebsites.net` |
| **MX** | Mail servers of the domain | `mail.example.com` priority 10 |
| **TXT** | Text (verification, SPF) | `v=spf1 ...` |
| **NS** | Name servers of the zone | `ns1-xx.azure-dns.com` |
| **SOA** | Zone start of authority | Created automatically |
| **SRV / CAA / PTR** | Service location / certificate authority / reverse lookup | — |

> ⚠ A **CNAME cannot be at the zone apex** (`example.com`). Use an **alias A record** instead.

---

<a name="sec-15-6"></a>
## 15.6 🌍 Public DNS Zone and Delegation

```bash
# Create a public zone
az network dns zone create -g my-rg -n example.com

# See Azure name servers
az network dns zone show -g my-rg -n example.com --query nameServers

# Add records
az network dns record-set a add-record -g my-rg -z example.com -n www -a 20.50.10.5
az network dns record-set cname set-record -g my-rg -z example.com -n blog -c myblog.azurewebsites.net

# List records
az network dns record-set list -g my-rg -z example.com -o table
```

### 🪜 Delegation Steps

```text
1. Create the zone in Azure DNS
2. Copy the 4 Azure name servers (ns1-..azure-dns.com, ...)
3. At your domain registrar, replace the NS records with those name servers
4. Wait for DNS propagation
5. ✅ Azure DNS now answers for your domain
```

---

<a name="sec-15-7"></a>
## 15.7 🔗 Alias Records

An **alias record** points a name directly to an **Azure resource** (not to a fixed IP).

| Can point to | Benefit |
| --- | --- |
| Public IP address | If the IP changes, the record updates automatically |
| Traffic Manager profile | Use it at the zone apex |
| Azure Front Door / CDN endpoint | Apex domain support |

```text
example.com (apex)  ──alias──►  🌍 Public IP / Front Door
```

---

<a name="sec-15-8"></a>
## 15.8 🔒 Private DNS Zones

A **private zone** resolves names **only inside the Virtual Networks you link** to it.

```bash
az network private-dns zone create -g my-rg -n corp.internal

az network private-dns link vnet create -g my-rg \
  -z corp.internal -n link-to-vnet \
  -v my-vnet -e true        # e true = auto-registration of VM names

az network private-dns record-set a add-record -g my-rg \
  -z corp.internal -n db -a 10.0.2.10
```

| Setting | Meaning |
| --- | --- |
| **Virtual network link** | Makes the zone visible to a VNet |
| **Auto-registration** | VM names are added to the zone automatically |

```text
🖥️ App VM → asks db.corp.internal → 🔒 Private Zone → 10.0.2.10
```

> 🧠 Private DNS zones are also used with **Private Link** (e.g. `privatelink.database.windows.net`).

---

<a name="sec-15-9"></a>
## 15.9 🔁 DNS Private Resolver (Hybrid DNS)

| Need | Solution |
| --- | --- |
| Azure VMs must resolve **on-premises** names | Outbound endpoint + forwarding rules |
| On-premises must resolve **Azure private** names | Inbound endpoint |

It replaces custom DNS servers (VMs) for hybrid name resolution.

---

<a name="sec-15-10"></a>
## 15.10 ⏱️ TTL (Time To Live)

**TTL** = how long (in seconds) resolvers may cache a record.

| TTL | Effect |
| --- | --- |
| Short (300 s) | Changes apply quickly, more DNS queries |
| Long (3600 s+) | Fewer queries, changes apply slowly |

> 🧠 Lower the TTL **before** a planned migration, then raise it again.

---

<a name="sec-15-11"></a>
## 15.11 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| Domain does not resolve | NS records at registrar do not match Azure name servers |
| Old IP still returned | TTL / cache; wait or flush DNS (`ipconfig /flushdns`) |
| CNAME at apex rejected | Use an alias record |
| Private name not resolving | VNet not linked to the private zone |
| Cannot resolve on-premises names | Add DNS Private Resolver or conditional forwarder |

Useful tools: `nslookup www.example.com`, `dig www.example.com`.

---

<a name="sec-15-12"></a>
## 15.12 🏗️ Real Example: Custom Domain for a Web App

### 🎯 Requirement

Users should open **`www.shop.com`** instead of `shop.azurewebsites.net`.

### 🏗 Architecture

```text
🌍 Registrar → NS → 🧭 Azure DNS Zone shop.com
                       ├─ www  CNAME  shop.azurewebsites.net
                       └─ @    alias  → Front Door / Public IP
```

### 🪜 Steps to Build It

```text
1. Buy shop.com from a registrar
2. Create the Azure DNS zone shop.com
3. Update NS records at the registrar to Azure's name servers
4. Add TXT record for domain verification in App Service
5. Add CNAME www → shop.azurewebsites.net
6. Add the custom domain and a TLS certificate in App Service
7. ✅ https://www.shop.com works
```

### ✅ Why This Is Better

| ❌ Default URL | ✅ Custom Domain with Azure DNS |
| --- | --- |
| Hard to remember | Brand name |
| No control over DNS | RBAC and automation |
| Separate provider | DNS next to Azure resources |

---

<a name="sec-15-13"></a>
## 15.13 📌 Azure DNS Quick Revision

- DNS converts **names → IP addresses**
- Azure DNS **hosts zones** (it does not register domains)
- **Public zone** = internet, **Private zone** = inside linked VNets
- Common records: **A, AAAA, CNAME, MX, TXT, NS**
- **Alias record** points to Azure resources and works at the apex
- Delegation = set registrar **NS records** to Azure name servers
- **DNS Private Resolver** = hybrid name resolution
- Private Link uses **private DNS zones**

---

<a name="sec-15-14"></a>
## 15.14 🧠⚡ Azure DNS One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🧭 **DNS** | Name → IP address |
| 🌍 **Public Zone** | Names for the internet |
| 🔒 **Private Zone** | Names inside the VNet only |
| 🔗 **Alias Record** | Points to an Azure resource |
| 📋 **CNAME** | Name → another name |
| ⏱️ **TTL** | Cache time |
| 🔁 **Private Resolver** | Bridge between Azure and on-prem DNS |

---

<a name="sec-15-15"></a>
## 15.15 🗺️ Azure DNS Learning Map

```text
Azure DNS
 ├── Basics      → DNS, Zone, Record
 ├── Public      → Zone, Records, Delegation
 ├── Private     → Private Zone, VNet Link, Auto-registration
 ├── Advanced    → Alias Records, TTL, Private Resolver
 └── Used With   → App Service, Front Door, Private Link
```

---

<a name="sec-15-16"></a>
## 15.16 ⭐ Azure DNS Final Memory

```text
How to host my domain's DNS in Azure?    → Public DNS Zone + NS delegation
How to have internal names in a VNet?    → Private DNS Zone + VNet link
How to point apex domain to Azure?       → Alias record
How to resolve on-prem names from Azure? → DNS Private Resolver
```

> **Azure DNS hosts your domain's records so names turn into IP addresses, securely and automatically.**

---

<a name="part-16"></a>
# 🔥 PART 16 — Azure Firewall — Managed Network Firewall

> **Azure Firewall = Central Security Guard for Network Traffic**

---

<a name="sec-16-1"></a>
## 16.1 🔥 What is Azure Firewall?

> **Azure Firewall = Managed, Cloud-Based Network Security Service**

Azure Firewall is a **managed, stateful firewall as a service**. It **filters and logs traffic going in, out and between networks** using rules based on IP, port, protocol and even domain names (FQDN).

### 🔹 We can use Azure Firewall to:

- 🚧 Control **outbound** internet access from VNets (allow only needed sites).
- 🛡️ Protect **inbound** traffic using DNAT rules.
- 🔀 Filter traffic **between** VNets and to on-premises (hub-and-spoke).
- 📜 Log all allowed and denied traffic.

### ⚙️ It Provides components such as:

- 📏 Network Rules
- 🌐 Application Rules (FQDN based)
- 🎯 NAT (DNAT) Rules
- 📚 Firewall Policy
- 🧠 Threat Intelligence

to secure network traffic centrally.

#### 🏗 Azure Firewall Basic Flow

```text
🖥️ Spoke VNet VMs
      │ User Defined Route: 0.0.0.0/0 → Firewall private IP
      ▼
🔥 Azure Firewall (in Hub VNet, AzureFirewallSubnet)
   ├── ✅ Allowed → 🌍 Internet
   └── ❌ Denied  → Dropped + Logged
```

#### 🧠 Easy Memory

> **Azure Firewall = Security Guard at the Gate Who Checks Every Visitor and Writes It in a Book**

#### ⚠ Important

> **Traffic goes through the firewall only if you send it there using a route table (UDR).**

> **It needs a subnet named exactly `AzureFirewallSubnet`.**

---

<a name="sec-16-2"></a>
## 16.2 🤔 Why Do We Use Azure Firewall?

### ❌ Without a Central Firewall

```text
🖥️ Every VM Has Direct Internet Access
            ↓
🧩 NSGs Spread Everywhere, Hard to Manage
            ↓
🕳️ Data Can Leak to Any Site, No Central Logs
```

### ✅ With Azure Firewall

```text
🔥 One Central Firewall for All VNets
 ↓
📏 Rules by IP, Port, FQDN and Category
 ↓
📜 All Traffic Logged
 ↓
✅ Only Approved Traffic Passes
```

#### ⭐ Main Reasons

- 🏢 Central control of network rules for many VNets
- 🌐 FQDN filtering (`*.microsoft.com`, `github.com`)
- 📈 Built-in high availability and scalability
- 🧠 Threat intelligence blocks known bad IPs
- 📜 Full logging to Azure Monitor / Log Analytics
- 🔒 Premium adds TLS inspection and IDPS

---

<a name="sec-16-3"></a>
## 16.3 🧰 What Does Azure Firewall Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🧱 Stateful filtering | Tracks connections automatically |
| 🌐 FQDN filtering | Allow / deny by domain name |
| 🎯 DNAT | Publish inbound services using firewall public IP |
| 🧠 Threat intelligence | Alert or deny to known malicious IPs / domains |
| 📚 Firewall Policy | Reusable rule set for many firewalls |
| 🔍 IDPS and TLS inspection | Premium SKU only |
| 📜 Logs | Rule, DNS and threat logs |

---

<a name="sec-16-4"></a>
## 16.4 🔄 Azure Firewall vs AWS Network Firewall (Know It From AWS)

| 🟠 AWS | 🔵 Azure |
| --- | --- |
| AWS Network Firewall | **Azure Firewall** |
| Firewall rule groups | Rule Collection Groups / **Firewall Policy** |
| Domain list rules | **Application rules (FQDN)** |
| AWS Firewall Manager | Azure Firewall Manager |
| AWS WAF | WAF (on Application Gateway / Front Door) |
| Security Group / NACL | NSG |
| Route table to firewall endpoint | **UDR** `0.0.0.0/0` → firewall IP |

### ⚡ Key Differences

- 🔥 Azure Firewall needs the subnet **`AzureFirewallSubnet`** and a **route table (UDR)** to send traffic to it.
- 🏰 Common design is **hub-and-spoke** with the firewall in the hub VNet.

#### 🧠 Easy Memory

> **Network Firewall = Azure Firewall**

---

<a name="sec-16-5"></a>
## 16.5 🏷️ SKUs

| SKU | Best For | Highlights |
| --- | --- | --- |
| **Basic** | Small business | Core filtering, lower cost |
| **Standard** | Most workloads | Network + application rules, threat intelligence, FQDN |
| **Premium** | Regulated / sensitive | TLS inspection, IDPS, URL filtering, web categories |

---

<a name="sec-16-6"></a>
## 16.6 📏 Rule Types and Processing Order

| Rule Type | Matches On | Use |
| --- | --- | --- |
| 🎯 **DNAT rules** | Destination IP + port | Inbound: public IP → private server |
| 🧱 **Network rules** | IP, port, protocol | Allow SQL (1433) to a subnet, DNS |
| 🌐 **Application rules** | FQDN, URL, web category | Allow `*.ubuntu.com`, `github.com` over HTTP / HTTPS |

```text
Processing order:   🎯 DNAT  →  🧱 Network  →  🌐 Application
Default: ❌ everything is denied unless a rule allows it
```

- Rules are grouped in **Rule Collections** and **Rule Collection Groups**, each with a **priority number** (lower number = checked first).
- The firewall is **deny by default** for traffic it handles.

---

<a name="sec-16-7"></a>
## 16.7 📚 Firewall Policy

A **Firewall Policy** holds the rules, threat intelligence and DNS settings. One policy can be used by **many firewalls**, and policies can **inherit** from a parent policy.

```text
📚 Base Policy (company-wide rules)
      └── 📚 Child Policy (team rules)
              └── 🔥 Firewall
```

> 🧠 Use **Firewall Policy** instead of classic rules for new deployments.

---

<a name="sec-16-8"></a>
## 16.8 🏗️ Typical Design: Hub and Spoke

```text
                🌍 Internet
                     ▲
                     │
         ┌──── 🔥 Hub VNet (Azure Firewall) ────┐
         │                                       │
   peering                                 peering
         │                                       │
 🖥️ Spoke VNet 1 (Web)                   🗄️ Spoke VNet 2 (Data)
 UDR: 0.0.0.0/0 → Firewall IP           UDR: 0.0.0.0/0 → Firewall IP
```

- Spokes connect to the hub using **VNet peering**.
- A **route table (UDR)** on each spoke subnet sends traffic to the firewall.

---

<a name="sec-16-9"></a>
## 16.9 ⚙️ Creating Azure Firewall (CLI)

```bash
# Subnet MUST be named AzureFirewallSubnet (minimum /26)
az network vnet subnet create -g hub-rg --vnet-name hub-vnet \
  -n AzureFirewallSubnet --address-prefixes 10.0.0.0/26

az network public-ip create -g hub-rg -n fw-pip --sku Standard --allocation-method Static

# Policy
az network firewall policy create -g hub-rg -n fw-policy --sku Standard

# Firewall
az network firewall create -g hub-rg -n hub-fw \
  --vnet-name hub-vnet --firewall-policy fw-policy --sku AZFW_VNet --tier Standard
az network firewall ip-config create -g hub-rg -f hub-fw -n fw-config \
  --public-ip-address fw-pip --vnet-name hub-vnet

# Route table for a spoke
az network route-table create -g spoke-rg -n spoke-rt
az network route-table route create -g spoke-rg --route-table-name spoke-rt \
  -n to-firewall --address-prefix 0.0.0.0/0 \
  --next-hop-type VirtualAppliance --next-hop-ip-address 10.0.0.4
```

> 💡 Some `az network firewall` commands need the extension: `az extension add -n azure-firewall`.

---

<a name="sec-16-10"></a>
## 16.10 🆚 Azure Firewall vs NSG vs WAF

| Feature | 🔥 Azure Firewall | 🛡️ NSG | 🌐 WAF (App Gateway) |
| --- | --- | --- | --- |
| Level | Network + application (FQDN) | Subnet / NIC (L3-L4) | HTTP / HTTPS (L7) |
| Scope | Central, many VNets | One subnet / NIC | Web apps |
| FQDN rules | ✅ Yes | ❌ No | — |
| Cost | Higher | Free | Per gateway |
| Best For | Outbound control, hub-and-spoke | Basic allow / deny | Web attacks |

> 🧠 Use them **together**: NSG for basic filtering, Firewall for central control, WAF for web apps.

---

<a name="sec-16-11"></a>
## 16.11 📜 Logging and Monitoring

- Enable **Diagnostic settings** → send logs to **Log Analytics**.
- Useful logs: **Application rule log**, **Network rule log**, **DNS proxy log**, **Threat intelligence log**.

Example KQL (query to see denied traffic):

```text
AZFWNetworkRule
| where Action == "Deny"
| summarize count() by SourceIp, DestinationIp, DestinationPort
```

---

<a name="sec-16-12"></a>
## 16.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| Traffic not passing through firewall | Missing UDR on subnet, or wrong next-hop IP |
| Everything blocked | Deny by default; add allow rules |
| Rule not working | Check rule priority and rule type order |
| Asymmetric routing | Return path bypasses firewall; fix routes |
| Cannot create firewall | Subnet name or size is wrong (`AzureFirewallSubnet`, /26+) |

---

<a name="sec-16-13"></a>
## 16.13 🏗️ Real Example: Control Outbound Internet

### 🎯 Requirement

App servers may **only download updates from approved sites** and nothing else.

### 🏗 Architecture

```text
🖥️ App Subnet ──UDR──► 🔥 Azure Firewall ──► ✅ *.ubuntu.com, github.com
                                          └─► ❌ everything else
```

### 🪜 Steps to Build It

```text
1. Create AzureFirewallSubnet and Azure Firewall with a policy
2. Create a route table: 0.0.0.0/0 → Firewall private IP
3. Attach the route table to the app subnet
4. Add application rule: allow *.ubuntu.com and github.com (HTTP / HTTPS)
5. Enable diagnostic logs to Log Analytics
6. ✅ Other sites are blocked and logged
```

### ✅ Why This Is Better

| ❌ Open Internet Access | ✅ Azure Firewall |
| --- | --- |
| Any site reachable | Only approved FQDNs |
| No central logs | All traffic logged |
| Rules everywhere | One central policy |
| Data leak risk | Reduced risk |

---

<a name="sec-16-14"></a>
## 16.14 📌 Azure Firewall Quick Revision

- Azure Firewall = **managed, stateful** network firewall
- SKUs: **Basic, Standard, Premium**
- Rules: **DNAT → Network → Application** (processed in that order)
- **Deny by default**; rule collections have **priority**
- Subnet name: **`AzureFirewallSubnet`** (min /26)
- Use **UDR (0.0.0.0/0)** to send traffic to the firewall
- **Firewall Policy** can be shared and inherited
- Premium: **TLS inspection** and **IDPS**
- Best in **hub-and-spoke** designs

---

<a name="sec-16-15"></a>
## 16.15 🧠⚡ Azure Firewall One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🔥 **Azure Firewall** | Central security guard of the network |
| 🎯 **DNAT** | Inbound publishing rule |
| 🧱 **Network rule** | IP and port rule |
| 🌐 **Application rule** | Domain name (FQDN) rule |
| 📚 **Policy** | Reusable rule set |
| 🧭 **UDR** | Route that sends traffic to the firewall |
| 🔍 **Premium** | Adds TLS inspection and IDPS |

---

<a name="sec-16-16"></a>
## 16.16 🗺️ Azure Firewall Learning Map

```text
Azure Firewall
 ├── Basics      → What, Why, SKUs
 ├── Rules       → DNAT, Network, Application, Priority
 ├── Policy      → Firewall Policy, Inheritance
 ├── Design      → Hub-and-Spoke, UDR, Peering
 ├── Security    → Threat Intelligence, TLS Inspection, IDPS
 └── Operations  → Logs, KQL, Troubleshooting
```

---

<a name="sec-16-17"></a>
## 16.17 ⭐ Azure Firewall Final Memory

```text
How to control outbound internet by domain? → Azure Firewall application rules
How to send traffic to the firewall?        → Route table (UDR) 0.0.0.0/0
How to reuse rules on many firewalls?       → Firewall Policy
How to inspect encrypted traffic?           → Premium SKU TLS inspection
```

> **Azure Firewall centrally filters and logs network traffic, and only approved traffic passes.**

---

<a name="part-17"></a>
# 🔌 PART 17 — Azure VPN Gateway — Secure Hybrid Connectivity

> **VPN Gateway = Encrypted Tunnel Between Azure and Other Networks**

---

<a name="sec-17-1"></a>
## 17.1 🔌 What is Azure VPN Gateway?

> **VPN Gateway = Encrypted Tunnel Between Azure and Other Networks**

Azure VPN Gateway sends **encrypted traffic over the public internet** between an **Azure Virtual Network and another network**, such as an on-premises office or a user's laptop.

### 🔹 We can use VPN Gateway to:

- 🏢 Connect an **office network** to Azure (Site-to-Site).
- 💻 Let **remote users** connect to Azure (Point-to-Site).
- 🔗 Connect **two Azure VNets** securely (VNet-to-VNet).
- 🔐 Protect data with **IPsec / IKE** encryption.

### ⚙️ It Provides components such as:

- 🚪 Virtual Network Gateway (the Azure side)
- 🏢 Local Network Gateway (the on-premises side)
- 🔗 Connection (with a shared key)
- 🌐 GatewaySubnet and Public IP

to build secure hybrid networks.

#### 🏗 VPN Gateway Basic Flow

```text
🏢 On-Premises Network                              ☁️ Azure VNet
   192.168.0.0/16                                     10.0.0.0/16
        │                                                  │
   🧱 VPN Device  ◄══ 🔐 Encrypted IPsec Tunnel ══►  🚪 VPN Gateway
                        (over the Internet)
```

#### 🧠 Easy Memory

> **VPN Gateway = Private Secret Tunnel Through the Public Internet**

#### ⚠ Important

> **The gateway needs a subnet named exactly `GatewaySubnet`.**

> **Creating a VPN Gateway can take 30–45 minutes.**

---

<a name="sec-17-2"></a>
## 17.2 🤔 Why Do We Use VPN Gateway?

### ❌ Without VPN Gateway

```text
🏢 Office Servers and ☁️ Azure Apps Talk over Public IPs
            ↓
🕳️ Traffic Exposed on the Internet
            ↓
🔧 Databases Must Be Public to Be Reached
```

### ✅ With VPN Gateway

```text
🔐 Encrypted Tunnel Between Office and Azure
 ↓
🔒 Use Private IP Addresses Only
 ↓
🌍 Remote Staff Connect Securely
 ↓
✅ Hybrid Cloud Without Dedicated Lines
```

#### ⭐ Main Reasons

- 🔐 Encrypted traffic over the internet
- 💰 Cheaper and quicker than a dedicated line
- 🏢 Extend the office network into Azure
- 👩‍💻 Secure access for remote users
- 🔁 Active-active mode for high availability

---

<a name="sec-17-3"></a>
## 17.3 🧰 What Does VPN Gateway Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🏢 Site-to-Site (S2S) | Office ↔ Azure using IPsec / IKE |
| 💻 Point-to-Site (P2S) | One device ↔ Azure (OpenVPN, IKEv2, SSTP) |
| 🔗 VNet-to-VNet | Azure VNet ↔ Azure VNet |
| 🔁 Active-active | Two gateway instances for high availability |
| 🧭 BGP | Dynamic route exchange |
| 🌍 Zone-redundant SKUs | Survive zone failure |

---

<a name="sec-17-4"></a>
## 17.4 🔄 VPN Gateway vs AWS VPN (Know It From AWS)

| 🟠 AWS | 🔵 Azure |
| --- | --- |
| Virtual Private Gateway / Transit Gateway | **Virtual Network Gateway** (VPN) |
| Customer Gateway | **Local Network Gateway** |
| VPN Connection | **Connection** (shared key) |
| Site-to-Site VPN | Site-to-Site (S2S) |
| Client VPN | Point-to-Site (P2S) |
| Direct Connect | **ExpressRoute** |
| Transit Gateway | Virtual WAN |

### ⚡ Key Differences

- 🚪 The gateway needs a subnet named **`GatewaySubnet`**.
- ⏱️ Creating a VPN Gateway takes **30–45 minutes**.

#### 🧠 Easy Memory

> **Customer Gateway = Local Network Gateway**

---

<a name="sec-17-5"></a>
## 17.5 🔗 Connection Types

| Type | Connects | Use |
| --- | --- | --- |
| 🏢 **Site-to-Site (S2S)** | On-premises network ↔ VNet | Office or data center to Azure |
| 💻 **Point-to-Site (P2S)** | Single client ↔ VNet | Remote employees, developers |
| 🔗 **VNet-to-VNet** | VNet ↔ VNet | Join networks across regions |

```text
🏢 S2S:   Office router  ◄══════►  VPN Gateway
💻 P2S:   Laptop (VPN client) ◄══►  VPN Gateway
🔗 V2V:   VPN Gateway A ◄═══════►  VPN Gateway B
```

---

<a name="sec-17-6"></a>
## 17.6 🧩 Components for Site-to-Site

| Component | Meaning |
| --- | --- |
| 🚪 **Virtual Network Gateway** | The VPN gateway in Azure (in `GatewaySubnet`) |
| 🌐 **Public IP** | Public address of the Azure gateway |
| 🏢 **Local Network Gateway** | Describes the on-premises device: its public IP and address ranges |
| 🔗 **Connection** | Links the two gateways with a **shared key (PSK)** |
| 🧱 **On-premises VPN device** | Router or firewall that supports IPsec |

---

<a name="sec-17-7"></a>
## 17.7 🏷️ Gateway SKUs and VPN Type

| Item | Notes |
| --- | --- |
| **Gateway SKUs** | `VpnGw1` – `VpnGw5` and zone-redundant `VpnGw1AZ` – `VpnGw5AZ` (higher number = more bandwidth and tunnels) |
| **Route-based VPN** ⭐ | Uses routing tables; supports multiple tunnels, P2S, VNet-to-VNet, BGP |
| **Policy-based VPN** | Older style, limited features |

> 🧠 Use a **route-based** gateway for almost every new design.

---

<a name="sec-17-8"></a>
## 17.8 ⚙️ Creating a Site-to-Site VPN (CLI)

```bash
# 1. GatewaySubnet
az network vnet subnet create -g my-rg --vnet-name my-vnet \
  -n GatewaySubnet --address-prefixes 10.0.255.0/27

# 2. Public IP
az network public-ip create -g my-rg -n vpngw-pip --sku Standard --allocation-method Static

# 3. VPN Gateway (takes a long time)
az network vnet-gateway create -g my-rg -n my-vpngw \
  --vnet my-vnet --public-ip-addresses vpngw-pip \
  --gateway-type Vpn --vpn-type RouteBased --sku VpnGw1 --no-wait

# 4. Local Network Gateway (on-premises)
az network local-gateway create -g my-rg -n office-lgw \
  --gateway-ip-address 203.0.113.10 \
  --local-address-prefixes 192.168.0.0/16

# 5. Connection with shared key
az network vpn-connection create -g my-rg -n office-to-azure \
  --vnet-gateway1 my-vpngw --local-gateway2 office-lgw \
  --shared-key "<strong-secret>"
```

Then configure the **same shared key and address ranges** on the on-premises VPN device.

---

<a name="sec-17-9"></a>
## 17.9 💻 Point-to-Site Basics

Used when **individual users** need access to Azure resources.

| Tunnel Type | Notes |
| --- | --- |
| **OpenVPN** | Works on Windows, Mac, Linux, mobile |
| **IKEv2** | Windows, Mac |
| **SSTP** | Windows only, works through firewalls (TCP 443) |

| Authentication | Meaning |
| --- | --- |
| **Microsoft Entra ID** | Users sign in with their work account ⭐ |
| **Certificate** | Client certificates |
| **RADIUS** | Existing RADIUS server |

---

<a name="sec-17-10"></a>
## 17.10 🧭 BGP and Active-Active

- 🧭 **BGP** exchanges routes automatically, so you do not need to update routes by hand.
- 🔁 **Active-active** runs **two gateway instances**; both tunnels are active, so a failure does not break the connection.

---

<a name="sec-17-11"></a>
## 17.11 ⚖️ VPN Gateway vs ExpressRoute

| Point | 🔌 VPN Gateway | 🚄 ExpressRoute |
| --- | --- | --- |
| Path | Over the public internet (encrypted) | Private dedicated connection |
| Speed / consistency | Variable | Predictable, high bandwidth |
| Setup | Quick | Needs a connectivity provider |
| Cost | Lower | Higher |
| Best For | Small / medium, backup path | Large, critical workloads |

> 🧠 A VPN is also used as a **backup** for ExpressRoute.

---

<a name="sec-17-12"></a>
## 17.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| Tunnel not coming up | Shared key mismatch, wrong public IP, or IPsec settings mismatch |
| Connected but no traffic | Overlapping address spaces, wrong local address prefixes, NSG or UDR |
| Gateway creation very slow | Normal; it takes 30–45 minutes |
| P2S client cannot connect | Certificate / Entra ID setup, client config not updated |
| Overlapping IP ranges | Azure and on-premises must use **different** address spaces |

---

<a name="sec-17-13"></a>
## 17.13 🏗️ Real Example: Connect Office to Azure

### 🎯 Requirement

The office network must reach **Azure servers using private IPs**, without exposing them to the internet.

### 🏗 Architecture

```text
🏢 Office 192.168.0.0/16 ── 🧱 Router ══ 🔐 IPsec ══ 🚪 VPN Gateway ── ☁️ VNet 10.0.0.0/16
                                                                          ├─ 🖥️ App VMs
                                                                          └─ 🗄️ SQL (Private)
```

### 🪜 Steps to Build It

```text
1. Plan non-overlapping address ranges
2. Create GatewaySubnet and a Standard public IP
3. Create the route-based VPN Gateway (wait ~30–45 min)
4. Create the Local Network Gateway (office public IP + 192.168.0.0/16)
5. Create the Connection with a shared key
6. Configure the office router with the same key
7. ✅ Ping Azure private IPs from the office
```

### ✅ Why This Is Better

| ❌ Public Access | ✅ VPN Gateway |
| --- | --- |
| Servers exposed to internet | Private IPs only |
| Unencrypted paths | Encrypted tunnel |
| Per-user firewall rules | Network-level connection |
| No remote user option | P2S for staff |

---

<a name="sec-17-14"></a>
## 17.14 📌 VPN Gateway Quick Revision

- VPN Gateway = **encrypted tunnels** over the internet
- Types: **Site-to-Site, Point-to-Site, VNet-to-VNet**
- Needs **GatewaySubnet**, **Public IP**, **Local Network Gateway**, **Connection (shared key)**
- Use **Route-based** VPN with **VpnGw1+** SKUs (AZ for zone redundancy)
- **Active-active** and **BGP** for high availability and dynamic routing
- Address spaces **must not overlap**
- **ExpressRoute** = private dedicated line, VPN = over internet

---

<a name="sec-17-15"></a>
## 17.15 🧠⚡ VPN Gateway One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🔌 **VPN Gateway** | Secret tunnel to Azure |
| 🏢 **S2S** | Office to Azure |
| 💻 **P2S** | One laptop to Azure |
| 🔗 **VNet-to-VNet** | Azure to Azure |
| 🚪 **GatewaySubnet** | Special subnet for the gateway |
| 🏢 **Local Network Gateway** | Azure's record of your office router |
| 🔑 **Shared Key** | Password of the tunnel |

---

<a name="sec-17-16"></a>
## 17.16 🗺️ VPN Gateway Learning Map

```text
VPN Gateway
 ├── Basics      → What, Why, Tunnel
 ├── Types       → S2S, P2S, VNet-to-VNet
 ├── Components  → Gateway, GatewaySubnet, Local GW, Connection
 ├── Options     → SKUs, Route-based, Active-active, BGP
 ├── Users       → P2S: OpenVPN, IKEv2, Entra ID
 └── Compare     → ExpressRoute
```

---

<a name="sec-17-17"></a>
## 17.17 ⭐ VPN Gateway Final Memory

```text
How to connect office to Azure securely?   → Site-to-Site VPN
How to let remote users connect?           → Point-to-Site VPN
Which subnet name is required?             → GatewaySubnet
When is a private dedicated line better?   → ExpressRoute
```

> **VPN Gateway builds encrypted tunnels so Azure and other networks can talk privately over the internet.**

---

<a name="part-18"></a>
# 🔗 PART 18 — Azure Private Link — Private Access to Azure Services

> **Private Link = Reach Azure Services With Private IPs, Not the Internet**

---

<a name="sec-18-1"></a>
## 18.1 🔗 What is Azure Private Link?

> **Private Link = Access Azure Services Over a Private IP Inside Your VNet**

Azure Private Link lets us reach **Azure PaaS services** (like Storage, SQL Database, Key Vault) and **our own services** using a **private IP address in our Virtual Network**, so traffic **stays on the Microsoft backbone network and never goes over the public internet**.

### 🔹 We can use Private Link to:

- 🔒 Access Storage, SQL, Key Vault and more using **private IPs**.
- 🚫 **Disable public access** of PaaS services.
- 🏢 Reach services from **on-premises** over VPN / ExpressRoute privately.
- 🤝 Share **our own service** with other VNets or customers privately.

### ⚙️ It Provides components such as:

- 🔌 Private Endpoint
- 🚪 Private Link Service
- 🧭 Private DNS Zone integration

to keep service traffic private and secure.

#### 🏗 Private Link Basic Flow

```text
🖥️ VM in VNet (10.0.1.5)
      │
      ▼
🔌 Private Endpoint (NIC with private IP 10.0.2.4) in your subnet
      │   Microsoft backbone network (no internet)
      ▼
🗄️ Azure SQL Database / 📦 Storage / 🔐 Key Vault
   (public network access = Disabled)
```

#### 🧠 Easy Memory

> **Private Endpoint = A Private Door in Your Own Building to a Service Outside**

#### ⚠ Important

> **Private Endpoint is not enough alone. Set up the correct Private DNS zone so the service name resolves to the private IP.**

---

<a name="sec-18-2"></a>
## 18.2 🤔 Why Do We Use Private Link?

### ❌ Without Private Link

```text
🖥️ App → Public Endpoint of SQL / Storage (internet path)
            ↓
🌍 Service Has a Public IP
            ↓
🕳️ Risk of Data Exposure and Public Attacks
```

### ✅ With Private Link

```text
🖥️ App → Private IP in the VNet → Service
 ↓
🚫 Public Access Disabled
 ↓
🔒 Traffic Stays on Microsoft Backbone
 ↓
✅ Smaller Attack Surface
```

#### ⭐ Main Reasons

- 🔒 Private connectivity to PaaS services
- 🚫 Service can be fully closed to the internet
- 🛡️ Protection against data exfiltration (specific resource only)
- 🏢 Works from on-premises through VPN / ExpressRoute
- 🌍 Works across regions and peered VNets

---

<a name="sec-18-3"></a>
## 18.3 🧰 What Does Private Link Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🔌 Private Endpoint | Network interface with a private IP for one service |
| 🚪 Private Link Service | Expose your own service (behind Standard Load Balancer) |
| 🧭 Private DNS integration | Name resolves to the private IP |
| ✅ Approval workflow | Owner can approve / reject connections |
| 🧩 Many services | Storage, SQL, Key Vault, App Service, ACR, Cosmos DB and more |

---

<a name="sec-18-4"></a>
## 18.4 🔄 Azure Private Link vs AWS PrivateLink (Know It From AWS)

| 🟠 AWS | 🔵 Azure |
| --- | --- |
| Interface VPC Endpoint | **Private Endpoint** |
| Gateway Endpoint (S3 / DynamoDB) | **Service Endpoint** (still public IP of service) |
| Endpoint Service (your own) | **Private Link Service** |
| Private DNS for endpoint | **Private DNS zone** (`privatelink...`) |
| Endpoint policy | Resource firewall + RBAC |

### ⚡ Key Differences

- 🧭 A Private Endpoint needs the **correct Private DNS zone linked to the VNet**, or the name still resolves to the public IP.
- 🚫 After creating it, **disable public network access** on the service.

#### 🧠 Easy Memory

> **Interface Endpoint = Private Endpoint**

---

<a name="sec-18-5"></a>
## 18.5 🔌 Private Endpoint

A **Private Endpoint** is a **network interface (NIC)** with a **private IP from your subnet** that connects to **one specific resource** (one storage account, one SQL server).

```text
Resource:   mysqlserver.database.windows.net
Endpoint:   NIC 10.0.2.4 in subnet "pe-subnet"
Sub-resource (group-id): sqlServer
```

| Term | Meaning |
| --- | --- |
| **Resource** | The service you connect to |
| **Group ID (sub-resource)** | Which part: `blob`, `file`, `sqlServer`, `vault` ... |
| **Subnet** | Where the private IP is taken from |
| **Connection state** | Approved / Pending / Rejected |

---

<a name="sec-18-6"></a>
## 18.6 🧭 Private DNS Zones (Very Important)

The service name must resolve to the **private IP**, not the public IP.

| Service | Private DNS Zone |
| --- | --- |
| Azure SQL Database | `privatelink.database.windows.net` |
| Blob Storage | `privatelink.blob.core.windows.net` |
| Azure Files | `privatelink.file.core.windows.net` |
| Key Vault | `privatelink.vaultcore.azure.net` |
| Container Registry | `privatelink.azurecr.io` |

```text
mysqlserver.database.windows.net
        │  CNAME
        ▼
mysqlserver.privatelink.database.windows.net
        │  Private DNS Zone A record
        ▼
10.0.2.4   ✅ (private IP)
```

> 🧠 The Private DNS zone must be **linked to the VNet** that needs the private IP. For on-premises users, use **DNS Private Resolver** or conditional forwarders.

---

<a name="sec-18-7"></a>
## 18.7 ⚙️ Creating a Private Endpoint (CLI)

```bash
# Subnet for private endpoints
az network vnet subnet create -g my-rg --vnet-name my-vnet \
  -n pe-subnet --address-prefixes 10.0.2.0/24

# Private endpoint for an Azure SQL server
az network private-endpoint create -g my-rg -n sql-pe \
  --vnet-name my-vnet --subnet pe-subnet \
  --private-connection-resource-id $(az sql server show -g my-rg -n mysqlserver --query id -o tsv) \
  --group-id sqlServer \
  --connection-name sql-pe-conn

# Private DNS zone + link
az network private-dns zone create -g my-rg -n privatelink.database.windows.net
az network private-dns link vnet create -g my-rg \
  -z privatelink.database.windows.net -n link-vnet -v my-vnet -e false

# Attach the zone to the endpoint
az network private-endpoint dns-zone-group create -g my-rg \
  --endpoint-name sql-pe -n default \
  --private-dns-zone privatelink.database.windows.net --zone-name sql
```

Then **disable public network access** on the service.

---

<a name="sec-18-8"></a>
## 18.8 🆚 Private Endpoint vs Service Endpoint

| Point | 🔌 Private Endpoint | 🛣️ Service Endpoint |
| --- | --- | --- |
| IP used | **Private IP** in your VNet | Public IP of the service |
| Reach from on-premises | ✅ Yes (via VPN / ExpressRoute) | ❌ No |
| Scope | One specific resource | Whole service type in a region |
| DNS | Needs private DNS | No DNS change |
| Public access | Can be fully disabled | Service firewall allows the subnet |
| Cost | Per endpoint + data | Free |

> 🧠 **Private Endpoint is the stronger and more flexible option.**

---

<a name="sec-18-9"></a>
## 18.9 🚪 Private Link Service (Expose Your Own Service)

Publish **your own application** (behind a **Standard Load Balancer**) so other VNets or other organizations can reach it privately with a Private Endpoint.

```text
🏢 Provider VNet                          🏢 Consumer VNet
⚖️ Standard LB → 🖥️ App VMs                🔌 Private Endpoint ──┐
        ▲                                                       │
        └────── 🚪 Private Link Service ◄──── Microsoft backbone┘
```

- The provider **approves or rejects** each connection.
- No VNet peering, no overlapping IP problems.

---

<a name="sec-18-10"></a>
## 18.10 🔐 Network Policies and Access Control

- NSG and route table rules on private endpoints are controlled by the subnet's **private endpoint network policy** setting.
- Combine with **RBAC** and the service's own firewall.
- Use **Azure Policy** to require private endpoints for storage or SQL.

---

<a name="sec-18-11"></a>
## 18.11 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| Name still resolves to public IP | Private DNS zone missing or VNet not linked |
| Connection times out | NSG / firewall / UDR blocks; check endpoint subnet policies |
| Works in Azure, fails from on-premises | On-prem DNS cannot resolve `privatelink` zone; add forwarder |
| Connection stays "Pending" | Owner must approve the private endpoint connection |
| Public access still open | Disable "Public network access" on the service |

Test with: `nslookup mysqlserver.database.windows.net` (should return a private IP).

---

<a name="sec-18-12"></a>
## 18.12 🏗️ Real Example: Private SQL Database for an App

### 🎯 Requirement

A web app must read an **Azure SQL Database** and the database must **not be reachable from the internet**.

### 🏗 Architecture

```text
🌐 App Service (VNet integration)
        │
        ▼
🔌 Private Endpoint 10.0.2.4  ──►  🗄️ Azure SQL (public access OFF)
        ▲
🧭 Private DNS: privatelink.database.windows.net → 10.0.2.4
```

### 🪜 Steps to Build It

```text
1. Create a VNet with an app subnet and a pe-subnet
2. Connect the web app to the VNet (VNet integration)
3. Create a Private Endpoint for the SQL server (group-id sqlServer)
4. Create the privatelink.database.windows.net DNS zone and link the VNet
5. Disable public network access on SQL
6. ✅ App connects using the same server name, now via private IP
```

### ✅ Why This Is Better

| ❌ Public Endpoint | ✅ Private Link |
| --- | --- |
| Database reachable from internet | Only from your private network |
| Firewall IP lists to maintain | No public path |
| Data crosses internet | Stays on Microsoft backbone |
| Larger attack surface | Smaller attack surface |

---

<a name="sec-18-13"></a>
## 18.13 📌 Private Link Quick Revision

- Private Link = **private IP access** to Azure services
- **Private Endpoint** = NIC in your subnet linked to **one resource**
- **Private Link Service** = expose **your own** service privately
- Needs the right **Private DNS zone** (e.g. `privatelink.blob.core.windows.net`)
- **Disable public access** on the service after setup
- Works from **on-premises** through VPN / ExpressRoute
- Stronger than **Service Endpoints**

---

<a name="sec-18-14"></a>
## 18.14 🧠⚡ Private Link One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🔗 **Private Link** | Private road to Azure services |
| 🔌 **Private Endpoint** | Private door (NIC) in your subnet |
| 🚪 **Private Link Service** | Share your service privately |
| 🧭 **Private DNS Zone** | Makes the name point to the private IP |
| 🛣️ **Service Endpoint** | Older, still uses public IP |
| 🚫 **Public Access Off** | Closes the internet door |

---

<a name="sec-18-15"></a>
## 18.15 🗺️ Private Link Learning Map

```text
Private Link
 ├── Basics      → What, Why, Backbone Network
 ├── Endpoint    → Private Endpoint, Group ID, Approval
 ├── DNS         → privatelink zones, VNet link, Resolver
 ├── Provider    → Private Link Service + Standard LB
 ├── Compare     → Service Endpoint
 └── Security    → Disable public access, Policy, RBAC
```

---

<a name="sec-18-16"></a>
## 18.16 ⭐ Private Link Final Memory

```text
How to reach SQL / Storage without the internet?  → Private Endpoint
What must be set up with it?                      → Private DNS Zone + VNet link
How to share my own service privately?            → Private Link Service
How to block internet access to the service?      → Disable public network access
```

> **Private Link brings Azure services into your VNet with private IPs, so data never travels over the public internet.**

---

<a name="part-19"></a>
# 🔐 PART 19 — Azure Key Vault — Secrets, Keys and Certificates

> **Key Vault = Safe for Passwords, Keys and Certificates**

---

<a name="sec-19-1"></a>
## 19.1 🔐 What is Azure Key Vault?

> **Key Vault = Secure Safe for Secrets, Keys and Certificates**

Azure Key Vault is a cloud service that **safely stores and controls access to secrets** (passwords, connection strings, API keys), **encryption keys** and **certificates**.

### 🔹 We can use Key Vault to:

- 🔑 Store **secrets** such as database passwords and API keys.
- 🗝️ Create and manage **encryption keys** (even in HSM hardware).
- 📜 Store and renew **TLS / SSL certificates**.
- 🚫 Remove passwords from code and config files.

### ⚙️ It Provides components such as:

- 🔑 Secrets
- 🗝️ Keys
- 📜 Certificates
- 🛡️ Access Control (Azure RBAC)
- 📜 Logging and Soft-Delete

to protect sensitive data and control who can use it.

#### 🏗 Key Vault Basic Flow

```text
🖥️ App / VM / Function  (🪪 Managed Identity)
        │  "Give me secret DbPassword"
        ▼
🛡️ Entra ID + RBAC check  ──► ✅ allowed?
        │
        ▼
🔐 Azure Key Vault  ──► 🔑 returns secret value
        │
        └──► 📜 Every access is logged
```

#### 🧠 Easy Memory

> **Key Vault = Bank Locker for Passwords, Keys and Certificates**

#### ⚠ Important

> **Never put passwords in code, Git or pipeline files. Keep them in Key Vault.**

> **Use Managed Identity so the app needs no password to reach Key Vault.**

---

<a name="sec-19-2"></a>
## 19.2 🤔 Why Do We Use Key Vault?

### ❌ Without Key Vault

```text
💻 Password Written in Code / Config File
            ↓
📤 Pushed to Git / Shared on Chat
            ↓
🕳️ Leaked Secrets, Hard to Rotate
```

### ✅ With Key Vault

```text
🔐 Secrets Stored in Key Vault
 ↓
🪪 App Reads Them Using Managed Identity
 ↓
🔁 Rotate in One Place
 ↓
📜 Full Audit Log
```

#### ⭐ Main Reasons

- 🔒 Central and secure storage
- 🪪 No passwords in code (managed identity)
- 🛡️ Fine-grained access with RBAC
- 🔁 Easy rotation and versioning
- 📜 Audit logs of every access
- 🧰 Integrates with App Service, Functions, AKS, VMs, Pipelines, Application Gateway

---

<a name="sec-19-3"></a>
## 19.3 🧰 What Does Key Vault Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🔑 **Secrets** | Any small sensitive text (up to 25 KB): passwords, tokens, connection strings |
| 🗝️ **Keys** | RSA / EC keys for encrypt, decrypt, sign; software or HSM-protected |
| 📜 **Certificates** | Create, import, auto-renew TLS certificates |
| 🛡️ **Access control** | Azure RBAC (recommended) or access policies |
| 🧹 **Soft delete and purge protection** | Recover deleted items; block permanent delete |
| 🔁 **Versioning** | Every update creates a new version |

---

<a name="sec-19-4"></a>
## 19.4 🔄 Key Vault vs AWS Secrets Manager, KMS and ACM (Know It From AWS)

| 🟠 AWS | 🔵 Key Vault |
| --- | --- |
| Secrets Manager | **Secrets** |
| KMS keys | **Keys** |
| ACM certificates | **Certificates** |
| CloudHSM | Premium / **Managed HSM** |
| IAM policy / key policy | **Azure RBAC** (or access policies) |
| Systems Manager Parameter Store | App Configuration (config) / Key Vault (secrets) |
| Secrets rotation (Lambda) | Rotation with Event Grid + Functions |

### ⚡ Key Differences

- 🗝️ **One Key Vault** holds secrets, keys and certificates (AWS splits them into three services).
- 🪪 Apps use a **managed identity** with a role like *Key Vault Secrets User*.

#### 🧠 Easy Memory

> **Secrets Manager + KMS + ACM = Key Vault**

---

<a name="sec-19-5"></a>
## 19.5 🏷️ Standard vs Premium vs Managed HSM

| Option | Meaning |
| --- | --- |
| **Standard** | Keys protected by software |
| **Premium** | Keys protected by **HSM** (hardware security module) |
| **Managed HSM** | Separate single-tenant, fully managed HSM service for strict compliance |

---

<a name="sec-19-6"></a>
## 19.6 🛡️ Access Control: RBAC vs Access Policies

| Model | Notes |
| --- | --- |
| **Azure RBAC** ⭐ | Recommended. Same role system as the rest of Azure, works at vault or individual secret scope |
| **Access policies** | Older vault-level permission model |

Common RBAC roles:

| Role | Allows |
| --- | --- |
| **Key Vault Administrator** | Full control of data and settings |
| **Key Vault Secrets Officer** | Create, update, delete secrets |
| **Key Vault Secrets User** | Read secret values (apps) |
| **Key Vault Crypto Officer / User** | Manage / use keys |
| **Key Vault Certificates Officer** | Manage certificates |

```text
Management plane: create / delete the vault itself  (Contributor etc.)
Data plane:       read / write secrets, keys, certs  (Key Vault roles)
```

---

<a name="sec-19-7"></a>
## 19.7 ⚙️ Creating a Vault and Working with Secrets

```bash
# Create a vault with RBAC and protection
az keyvault create -g my-rg -n my-kv-12345 -l centralindia \
  --enable-rbac-authorization true \
  --enable-purge-protection true

# Give yourself permission to manage secrets
az role assignment create --assignee user@example.com \
  --role "Key Vault Secrets Officer" \
  --scope $(az keyvault show -n my-kv-12345 --query id -o tsv)

# Add and read a secret
az keyvault secret set --vault-name my-kv-12345 --name DbPassword --value "S3cr3t!"
az keyvault secret show --vault-name my-kv-12345 --name DbPassword --query value -o tsv

# List secrets and versions
az keyvault secret list --vault-name my-kv-12345 -o table
az keyvault secret list-versions --vault-name my-kv-12345 --name DbPassword
```

> ⚠ The vault name must be **globally unique** (3–24 characters).

---

<a name="sec-19-8"></a>
## 19.8 🪪 Managed Identity and Apps

A **Managed Identity** is an automatic identity for an Azure resource (no password to manage).

```bash
# Turn on system-assigned identity for a web app
az webapp identity assign -g my-rg -n my-webapp

# Allow the app to read secrets
az role assignment create \
  --assignee <principalId-of-the-app> \
  --role "Key Vault Secrets User" \
  --scope $(az keyvault show -n my-kv-12345 --query id -o tsv)
```

```text
🌐 Web App ──(Managed Identity)──► 🔐 Key Vault ──► DbPassword
```

### 🔗 Key Vault References in App Service

App settings can point to a secret directly:

```text
@Microsoft.KeyVault(SecretUri=https://my-kv-12345.vault.azure.net/secrets/DbPassword/)
```

---

<a name="sec-19-9"></a>
## 19.9 🧹 Soft Delete and Purge Protection

| Feature | Meaning |
| --- | --- |
| **Soft delete** | Deleted vaults / items stay recoverable for a retention period (default 90 days) |
| **Purge protection** | Nobody (even admins) can permanently delete during retention |

```bash
az keyvault secret delete --vault-name my-kv-12345 --name DbPassword
az keyvault secret recover --vault-name my-kv-12345 --name DbPassword
```

---

<a name="sec-19-10"></a>
## 19.10 🔒 Network Security and Logging

- 🔌 Use **Private Endpoint** (`privatelink.vaultcore.azure.net`) and disable public access.
- 🔥 Or restrict with the Key Vault **firewall** and trusted VNets.
- 📜 Enable **Diagnostic settings** to send audit logs to **Log Analytics**.

Example query:

```text
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.KEYVAULT"
| summarize count() by OperationName, CallerIPAddress
```

---

<a name="sec-19-11"></a>
## 19.11 🔁 Rotation and Certificates

- 🔁 **Secrets**: update with a new version; apps that read "latest" pick it up (rotation can be automated with Event Grid + Functions).
- 📜 **Certificates**: Key Vault can **auto-renew** certificates from supported authorities and store them for **Application Gateway**, App Service and more.
- 🗝️ **Keys**: create new key versions on a schedule (key rotation policy).

---

<a name="sec-19-12"></a>
## 19.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| `Forbidden` / `AccessDenied` | Missing RBAC role on the data plane (e.g. Secrets User) |
| Contributor cannot read secrets | Contributor is **management plane** only |
| Cannot reach vault from VNet | Firewall / private endpoint / DNS settings |
| Cannot recreate deleted vault name | Soft-deleted; recover or purge (if allowed) |
| App still sees old secret | App caches value; restart or use latest-version reference |

---

<a name="sec-19-13"></a>
## 19.13 🏗️ Real Example: Secure Database Password for a Web App

### 🎯 Requirement

A web app needs its **database password**, but it must **not appear in code or settings**.

### 🏗 Architecture

```text
🌐 App Service (Managed Identity) ──► 🔐 Key Vault (DbPassword)
                                        ▲
                       👩‍💻 Admin updates secret ─┘ (RBAC: Secrets Officer)
```

### 🪜 Steps to Build It

```text
1. Create Key Vault with RBAC enabled and purge protection
2. Add secret DbPassword
3. Enable system-assigned Managed Identity on the web app
4. Give the identity the "Key Vault Secrets User" role
5. In app settings use the Key Vault reference
6. ✅ App gets the password with no secret in code
```

### ✅ Why This Is Better

| ❌ Password in Config | ✅ Key Vault |
| --- | --- |
| Visible in code / Git | Stored securely |
| Hard to rotate | Rotate in one place |
| No audit | Every access logged |
| Shared by many people | Access by RBAC only |

---

<a name="sec-19-14"></a>
## 19.14 📌 Key Vault Quick Revision

- Key Vault stores **Secrets, Keys, Certificates**
- Tiers: **Standard**, **Premium (HSM)**, **Managed HSM**
- Use **Azure RBAC** (e.g. *Secrets User* for apps, *Secrets Officer* for admins)
- **Management plane** ≠ **Data plane** permissions
- Use **Managed Identity** instead of passwords
- **Soft delete** + **Purge protection** protect against deletion
- Secure with **Private Endpoint** and **diagnostic logs**
- App Service can use **Key Vault references**

---

<a name="sec-19-15"></a>
## 19.15 🧠⚡ Key Vault One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🔐 **Key Vault** | Safe for secrets, keys, certificates |
| 🔑 **Secret** | Password or token |
| 🗝️ **Key** | Encryption key |
| 📜 **Certificate** | TLS certificate, auto-renewed |
| 🪪 **Managed Identity** | Password-free identity for apps |
| 🧹 **Soft Delete** | Recycle bin for the vault |
| 🛡️ **Purge Protection** | Cannot be permanently deleted early |

---

<a name="sec-19-16"></a>
## 19.16 🗺️ Key Vault Learning Map

```text
Key Vault
 ├── Basics      → What, Why, Secrets / Keys / Certificates
 ├── Tiers       → Standard, Premium, Managed HSM
 ├── Access      → RBAC roles, Management vs Data plane
 ├── Apps        → Managed Identity, Key Vault References
 ├── Protection  → Soft Delete, Purge Protection, Private Endpoint
 └── Operations  → Rotation, Logging, Troubleshooting
```

---

<a name="sec-19-17"></a>
## 19.17 ⭐ Key Vault Final Memory

```text
Where to store passwords and API keys?    → Azure Key Vault
How can an app read them without a password? → Managed Identity + RBAC
How to prevent accidental permanent delete?  → Soft delete + Purge protection
How to keep the vault off the internet?      → Private Endpoint
```

> **Key Vault keeps secrets, keys and certificates safe, so applications never need passwords in code.**

---

<a name="part-20"></a>
# 🌍 PART 20 — Azure App Service — Web App and API Hosting

> **App Service = Host Web Apps Without Managing Servers**

---

<a name="sec-20-1"></a>
## 20.1 🌐 What is Azure App Service?

> **App Service = Fully Managed Platform to Host Web Apps and APIs**

Azure App Service is a **PaaS platform for hosting web applications, REST APIs and mobile backends**. We upload our code (or a container) and Azure takes care of **servers, OS patching, scaling and load balancing**.

### 🔹 We can use App Service to:

- 🌐 Host websites and web apps (.NET, Java, Node.js, Python, PHP).
- ⚙️ Host REST APIs.
- 🐳 Run custom Docker containers.
- 🚀 Deploy from GitHub, Azure DevOps or a ZIP file.

### ⚙️ It Provides components such as:

- 📋 App Service Plan (the compute)
- 🌐 Web App (your application)
- 🔀 Deployment Slots
- 📈 Autoscale
- 🔑 App Settings and Managed Identity

to run web apps without managing servers.

#### 🏗 App Service Basic Flow

```text
👩‍💻 Developer ── git push / ZIP / container ──► 🌐 Web App (myapp.azurewebsites.net)
                                                    │
                                                    ▼
                                      📋 App Service Plan (VMs managed by Azure)
                                       (Region + Size + Number of instances)
```

#### 🧠 Easy Memory

> **App Service = Rent a Ready Restaurant Kitchen, Just Bring Your Recipe (Code)**

#### ⚠ Important

> **The App Service Plan decides the cost. Many apps can share one plan.**

> **The web app name becomes part of the URL, so it must be globally unique.**

---

<a name="sec-20-2"></a>
## 20.2 🤔 Why Do We Use App Service?

### ❌ Without App Service

```text
🖥️ Create VM → Install Web Server → Patch OS
            ↓
⚖️ Set Up Load Balancer and Scaling Yourself
            ↓
🔧 Manage Certificates, Backups, Updates
```

### ✅ With App Service

```text
📦 Upload Code
 ↓
🌐 App Is Live in Minutes with HTTPS
 ↓
📈 Autoscale and Slots Built-in
 ↓
✅ Focus Only on the Application
```

#### ⭐ Main Reasons

- 🛠️ No server management (PaaS)
- 🌍 Multiple languages and Windows or Linux
- 🔀 Deployment slots for safe releases
- 📈 Easy autoscaling
- 🔐 Built-in authentication, HTTPS and custom domains
- 🔗 Integrates with GitHub, Azure DevOps, Key Vault and VNets

---

<a name="sec-20-3"></a>
## 20.3 🧰 What Does App Service Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🌐 Web Apps / API Apps | Host websites and APIs |
| 🐳 Containers | Run custom Docker images |
| 🔀 Deployment slots | Staging copies with instant swap |
| 📈 Autoscale | Add / remove instances automatically |
| 🔐 TLS / custom domains | HTTPS and your own domain name |
| 🪪 Managed Identity | Password-free access to Key Vault, SQL |
| 🔌 VNet integration | Reach private resources |
| 📊 Monitoring | Application Insights and logs |

---

<a name="sec-20-4"></a>
## 20.4 🔄 App Service vs AWS Elastic Beanstalk (Know It From AWS)

| 🟠 Elastic Beanstalk | 🔵 App Service |
| --- | --- |
| Application + Environment | **Web App** + **App Service Plan** |
| Platform (Node, Python, Java ...) | Runtime stack |
| EC2 instances behind ALB | VMs managed by the **App Service Plan** |
| `eb deploy` | `az webapp deploy` / GitHub Actions |
| Environment variables | **App settings** |
| Swap environment URLs | **Deployment slots** (swap) |
| Auto Scaling | Autoscale / scale out |
| IAM Instance Profile | Managed Identity |

### ⚡ Key Differences

- 📋 The **App Service Plan** is the paid compute; many apps can share one plan.
- 🔀 **Deployment slots** (Standard tier and above) give easy blue-green releases.
- 🛠️ You do **not** see or manage EC2-like instances.

#### 🧠 Easy Memory

> **Beanstalk Environment = Web App + App Service Plan**

---

<a name="sec-20-5"></a>
## 20.5 📋 App Service Plan

The **App Service Plan** defines **region, OS, VM size and number of instances**. All apps in the plan **share** these resources.

| Tier | Features |
| --- | --- |
| **Free / Shared** | Learning and testing only, limited |
| **Basic** | Dev / test, manual scale |
| **Standard** | Production: autoscale, **deployment slots**, custom domains + TLS |
| **Premium (v3 / v4)** | More performance, more scale, VNet features |
| **Isolated (ASE)** | Dedicated environment in your VNet, highest isolation |

```bash
az appservice plan create -g my-rg -n my-plan --sku B1 --is-linux
az appservice plan list -o table
```

> 🧠 Put apps that scale together in the same plan to **save money**.

---

<a name="sec-20-6"></a>
## 20.6 ⚙️ Creating and Deploying a Web App (CLI)

```bash
# Resource group and plan
az group create -n my-rg -l centralindia
az appservice plan create -g my-rg -n my-plan --sku B1 --is-linux

# See supported runtimes
az webapp list-runtimes --os linux

# Create the web app
az webapp create -g my-rg -p my-plan -n my-unique-app-123 --runtime "PYTHON:3.12"

# Deploy code from a ZIP
az webapp deploy -g my-rg -n my-unique-app-123 --src-path app.zip --type zip

# Open logs
az webapp log tail -g my-rg -n my-unique-app-123
```

App URL: `https://my-unique-app-123.azurewebsites.net`

---

<a name="sec-20-7"></a>
## 20.7 🚀 Deployment Methods

| Method | Meaning |
| --- | --- |
| 📦 **ZIP / WAR deploy** | Upload a package |
| 🐙 **GitHub Actions** | Build and deploy on every push |
| 🚀 **Azure DevOps Pipelines** | CI/CD with approvals |
| 🌿 **Local Git** | Push to an Azure Git remote |
| 🐳 **Container** | Pull image from ACR or Docker Hub |
| 🗂️ **Run from package** | App runs from a read-only ZIP (fast, safe) |

---

<a name="sec-20-8"></a>
## 20.8 🔑 App Settings and Configuration

**App settings** are environment variables for your app (kept outside code).

```bash
az webapp config appsettings set -g my-rg -n my-unique-app-123 \
  --settings ENVIRONMENT=prod API_URL=https://api.example.com

az webapp config appsettings list -g my-rg -n my-unique-app-123 -o table
```

- 🔐 Use **Key Vault references** for secrets: `@Microsoft.KeyVault(SecretUri=...)`
- 🔌 **Connection strings** can be stored as separate settings.
- 📜 Turn on **application logging** and send logs to Log Analytics.

---

<a name="sec-20-9"></a>
## 20.9 🔀 Deployment Slots

A **slot** is a **live copy** of your app (e.g. `staging`) with its own URL. You deploy to staging, test, and then **swap** it to production.

```text
🟢 Production slot  ◄─── 🔄 SWAP ───►  🟡 Staging slot
   (v1 live)                              (v2 deployed + tested)
```

```bash
az webapp deployment slot create -g my-rg -n my-unique-app-123 --slot staging
az webapp deploy -g my-rg -n my-unique-app-123 --slot staging --src-path app.zip --type zip
az webapp deployment slot swap -g my-rg -n my-unique-app-123 --slot staging --target-slot production
```

- ✅ Zero-downtime release (the new version is warmed up before swap)
- ↩️ Quick rollback by swapping back
- 🏷️ Mark a setting as **slot setting** to keep it stuck to one slot
- ⚠ Slots need **Standard tier or higher**

---

<a name="sec-20-10"></a>
## 20.10 📈 Scaling

| Type | Meaning |
| --- | --- |
| ⬆️ **Scale up (vertical)** | Bigger VM size / higher tier |
| ➡️ **Scale out (horizontal)** | More instances |
| 🤖 **Autoscale** | Rules: CPU, memory, schedule |

```bash
az appservice plan update -g my-rg -n my-plan --number-of-workers 3
```

---

<a name="sec-20-11"></a>
## 20.11 🔒 Networking and Security

| Feature | Meaning |
| --- | --- |
| 🔐 **HTTPS Only** | Redirect HTTP to HTTPS |
| 🌍 **Custom domain + certificate** | `www.example.com` with TLS |
| 🪪 **Managed Identity** | Access Key Vault / SQL without passwords |
| 🔌 **VNet Integration** | App can reach private resources (outbound) |
| 🔗 **Private Endpoint** | Make the app reachable only privately (inbound) |
| 🔥 **Access restrictions** | Allow only certain IPs / subnets / Front Door |
| 👤 **Easy Auth** | Built-in sign-in with Entra ID and others |

---

<a name="sec-20-12"></a>
## 20.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| App shows default page / 404 | Deployment failed or wrong startup command / path |
| `503 Service Unavailable` | App crashed or still starting; check logs |
| Works locally, fails on Azure | Missing app settings or wrong runtime version |
| Cannot reach private database | VNet integration, DNS or Private Endpoint missing |
| Slow after idle | Turn on **Always On** (Basic and above) |
| Name already taken | Web app names are global; choose another |

Use: **Log stream**, **Kudu / Advanced Tools**, **Application Insights**.

---

<a name="sec-20-13"></a>
## 20.13 🏗️ Real Example: Production Web App with Safe Releases

### 🎯 Requirement

Deploy a web app with **HTTPS, secrets in Key Vault and zero-downtime releases**.

### 🏗 Architecture

```text
🐙 GitHub / 🚀 Azure DevOps
        │ deploy
        ▼
🟡 Staging slot ──swap──► 🟢 Production slot (Standard plan, autoscale 2–5)
                               │
                               ├──► 🔐 Key Vault (Managed Identity)
                               └──► 🗄️ Azure SQL (Private Endpoint)
```

### 🪜 Steps to Build It

```text
1. Create a Standard App Service Plan and the web app
2. Create a staging slot
3. Set app settings and Key Vault references
4. Enable Managed Identity and give Key Vault access
5. Deploy v2 to staging and test it
6. Swap staging → production
7. ✅ New version is live with no downtime (swap back to roll back)
```

### ✅ Why This Is Better

| ❌ VM-Hosted Web App | ✅ App Service |
| --- | --- |
| Patch and manage servers | Azure manages it |
| Downtime during release | Slot swap |
| Manual scaling | Autoscale |
| Secrets in files | Key Vault references |

---

<a name="sec-20-14"></a>
## 20.14 📌 App Service Quick Revision

- App Service = **PaaS** hosting for **web apps, APIs, containers**
- **App Service Plan** = compute (region, size, instances); many apps can share it
- Tiers: Free / Shared, Basic, **Standard**, Premium, Isolated
- **Deployment slots** (Standard+) for zero-downtime swap
- **App settings** = environment variables; use **Key Vault references**
- **Managed Identity**, **VNet integration**, **Private Endpoint**
- Deploy via **ZIP, GitHub Actions, Azure DevOps, container**
- Scale up = bigger, scale out = more instances

---

<a name="sec-20-15"></a>
## 20.15 🧠⚡ App Service One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🌐 **App Service** | Managed hosting for web apps |
| 📋 **Plan** | The servers you pay for |
| 🔀 **Slot** | Staging copy of your app |
| 🔄 **Swap** | Make staging the live version |
| 🔑 **App Settings** | Environment variables |
| 🪪 **Managed Identity** | Password-free access to other services |
| 📈 **Autoscale** | Adds instances when busy |

---

<a name="sec-20-16"></a>
## 20.16 🗺️ App Service Learning Map

```text
App Service
 ├── Basics      → What, Why, Web App, Plan
 ├── Plans       → Tiers, Scale up / out, Autoscale
 ├── Deploy      → ZIP, GitHub Actions, DevOps, Container
 ├── Config      → App Settings, Key Vault References, Slots
 ├── Network     → VNet Integration, Private Endpoint, Access Restrictions
 └── Operate     → Logs, Application Insights, Troubleshooting
```

---

<a name="sec-20-17"></a>
## 20.17 ⭐ App Service Final Memory

```text
Host a web app without servers?            → Azure App Service
What decides the price?                    → App Service Plan
Release with zero downtime?                → Deployment slot + swap
Keep secrets out of code?                  → App settings + Key Vault references
```

> **App Service lets us host web apps and APIs while Azure manages servers, patches and scaling.**

---

<a name="part-21"></a>
# ⚡ PART 21 — Azure Functions — Serverless Compute

> **Azure Functions = Code That Runs Only When Something Happens**

---

<a name="sec-21-1"></a>
## 21.1 ⚡ What is Azure Functions?

> **Azure Functions = Serverless, Event-Driven Compute**

Azure Functions lets us **run small pieces of code (functions) in response to events**, without creating or managing servers. Code runs **only when triggered**, and with consumption-based plans we **pay only for execution**.

### 🔹 We can use Azure Functions to:

- 🌐 Create small **HTTP APIs** and webhooks.
- ⏰ Run **scheduled jobs** (timers, like cron).
- 📬 Process **queue messages** and **events**.
- 🪣 React to **file uploads** in Blob Storage.
- 🔁 Build **workflows** with Durable Functions.

### ⚙️ It Provides components such as:

- 🧩 Function App (container for functions)
- 🔔 Triggers
- 🔌 Bindings (input / output)
- 📋 Hosting Plans
- 🔁 Durable Functions

to run event-driven code without servers.

#### 🏗 Azure Functions Basic Flow

```text
🔔 Event (HTTP request / Timer / Queue message / Blob upload)
        │ trigger
        ▼
⚡ Azure Function (your code runs)
        │ output binding
        ▼
🗄️ Database / 📬 Queue / 🪣 Storage / 📧 Email
```

#### 🧠 Easy Memory

> **Azure Functions = Code That Wakes Up Only When Something Happens**

#### ⚠ Important

> **A function has exactly one trigger, but it can have many bindings.**

> **Functions should be short and stateless. Use Durable Functions for long workflows.**

---

<a name="sec-21-2"></a>
## 21.2 🤔 Why Do We Use Azure Functions?

### ❌ Without Serverless

```text
🖥️ Run a VM / Web App 24x7 for a Small Task
            ↓
💸 Pay Even When Nothing Runs
            ↓
🔧 Manage Servers and Scaling
```

### ✅ With Azure Functions

```text
🔔 Event Arrives
 ↓
⚡ Code Starts Automatically
 ↓
📈 Scales with the Number of Events
 ↓
💰 Pay Only for Execution (consumption plans)
```

#### ⭐ Main Reasons

- 🛠️ No server management
- 💰 Pay per execution (Consumption / Flex Consumption)
- 📈 Automatic scaling
- 🔌 Triggers and bindings reduce boilerplate code
- 🌍 Many languages: C#, JavaScript / TypeScript, Python, Java, PowerShell
- 🔗 Easy integration with other Azure services

---

<a name="sec-21-3"></a>
## 21.3 🧰 What Does Azure Functions Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🔔 Triggers | What starts a function |
| 🔌 Bindings | Declarative input / output connections |
| 📈 Auto scale | Instances change with load |
| 📋 Hosting plans | Choose cost, scale and network features |
| 🔁 Durable Functions | Stateful workflows and orchestration |
| 🧪 Local development | Core Tools and VS Code |
| 🪪 Managed Identity | Secure access to Azure services |

---

<a name="sec-21-4"></a>
## 21.4 🔄 Azure Functions vs AWS Lambda (Know It From AWS)

| 🟠 Lambda | 🔵 Azure Functions |
| --- | --- |
| Function | Function inside a **Function App** |
| Event source / trigger | **Trigger** |
| (SDK calls for input / output) | **Bindings** (input / output) |
| Execution role | **Managed Identity** |
| Provisioned concurrency | Premium / always-ready instances |
| Layers | (use packages / dependencies) |
| Step Functions | **Durable Functions** / Logic Apps |
| EventBridge schedule | **Timer trigger** (CRON) |
| API Gateway + Lambda | HTTP trigger (+ API Management) |

### ⚡ Key Differences

- 📦 A **Function App** hosts many functions that share one plan and settings (a Lambda is one function per resource).
- 🔌 **Bindings** let you read and write other services without SDK connection code.
- 🗃️ A Function App needs a **Storage Account**.

#### 🧠 Easy Memory

> **Lambda = Azure Function, Step Functions = Durable Functions**

---

<a name="sec-21-5"></a>
## 21.5 🔔 Triggers and 🔌 Bindings

### 🔹 Common Triggers

| Trigger | Starts When |
| --- | --- |
| 🌐 **HTTP** | An HTTP request arrives |
| ⏰ **Timer** | On a schedule (CRON expression) |
| 📬 **Queue / Service Bus** | A message arrives |
| 🪣 **Blob** | A file is added or changed |
| 📡 **Event Hub / Event Grid** | An event arrives |
| 🗄️ **Cosmos DB** | A document changes |

### 🔹 Bindings

```text
Input binding  → read data (e.g. a blob, a database row) into your function
Output binding → write data (e.g. a queue message, a database row) from your function
```

> 🧠 Bindings let you read and write other services **without writing connection code**.

---

<a name="sec-21-6"></a>
## 21.6 📋 Hosting Plans

| Plan | Highlights |
| --- | --- |
| **Flex Consumption** ⭐ | Newer serverless plan: fast scale, VNet support, per-function scaling, pay for use (optional always-ready instances) |
| **Consumption** | Classic serverless: scales to zero, pay per execution |
| **Premium** | Pre-warmed instances (no cold start), VNet, longer runtime |
| **Dedicated (App Service plan)** | Run on your existing App Service plan |
| **Container Apps** | Host functions in Azure Container Apps |

> 🧠 **Cold start** = delay when a new instance starts after being idle. Premium or "always ready" instances reduce it.

---

<a name="sec-21-7"></a>
## 21.7 🧪 Creating a Function Locally (Core Tools)

```bash
# Install Azure Functions Core Tools, then:
func init MyFunctionApp --python
cd MyFunctionApp
func new --name HelloHttp --template "HTTP trigger"
func start                      # run locally at http://localhost:7071
```

Example Python HTTP function (concept):

```python
import azure.functions as func

app = func.FunctionApp()

@app.route(route="hello")
def hello(req: func.HttpRequest) -> func.HttpResponse:
    name = req.params.get("name", "World")
    return func.HttpResponse(f"Hello, {name}!")
```

---

<a name="sec-21-8"></a>
## 21.8 ☁️ Creating and Publishing in Azure (CLI)

```bash
# Storage account (required by Functions)
az storage account create -g my-rg -n myfuncstore12345 -l centralindia --sku Standard_LRS

# Function app on a Consumption plan
az functionapp create -g my-rg -n my-func-app-123 \
  --storage-account myfuncstore12345 \
  --consumption-plan-location centralindia \
  --runtime python --runtime-version 3.11 \
  --functions-version 4 --os-type Linux

# Publish your code
func azure functionapp publish my-func-app-123

# Settings
az functionapp config appsettings set -g my-rg -n my-func-app-123 --settings MY_SETTING=value
```

> 💡 **Flex Consumption** is the newer recommended consumption-based plan. Check the latest `az functionapp create` options for it.

---

<a name="sec-21-9"></a>
## 21.9 ⏰ Timer Trigger Example (CRON)

Azure uses a **6-field CRON** expression: `{second} {minute} {hour} {day} {month} {day-of-week}`

| Expression | Meaning |
| --- | --- |
| `0 */5 * * * *` | Every 5 minutes |
| `0 0 9 * * 1-5` | 9:00 AM on weekdays |
| `0 30 2 * * *` | Every day at 2:30 AM |

---

<a name="sec-21-10"></a>
## 21.10 🔁 Durable Functions

**Durable Functions** is an extension for **stateful workflows** written in code.

| Pattern | Meaning |
| --- | --- |
| ⛓️ **Function chaining** | Run steps one after another |
| 🔀 **Fan-out / fan-in** | Run many in parallel, then combine results |
| 🤝 **Human interaction** | Wait for approval |
| ⏳ **Long-running** | Workflows that run for hours or days |

```text
🎼 Orchestrator → ⚡ Activity 1 → ⚡ Activity 2 → ⚡ Activity 3 → ✅ Result
```

---

<a name="sec-21-11"></a>
## 21.11 🔐 Security and Networking

- 🔑 **Authorization levels** for HTTP triggers: `anonymous`, `function` (needs a key), `admin`.
- 🪪 Use **Managed Identity** to reach Key Vault, Storage and SQL.
- 🔌 **VNet integration** (Premium / Flex) to reach private resources.
- 🔐 Store secrets in **Key Vault**, not in code.
- 🔥 Add **access restrictions** or Private Endpoints when needed.

---

<a name="sec-21-12"></a>
## 21.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| Function not triggering | Check trigger settings, connection string, app is running |
| `401 Unauthorized` | Missing function key or wrong auth level |
| Slow first call | Cold start; use Premium or always-ready instances |
| Timeout | Consumption plan has time limits; use Durable Functions or Premium |
| Cannot reach private resource | VNet integration / DNS / network rules |
| Works locally, fails in Azure | App settings (`local.settings.json` is not deployed) |

Use **Application Insights** and **Log stream** to debug.

---

<a name="sec-21-13"></a>
## 21.13 🏗️ Real Example: Process Uploaded Images

### 🎯 Requirement

When a user uploads an **image to Blob Storage**, create a **thumbnail** and save a record in a database.

### 🏗 Architecture

```text
👤 Upload image ──► 🪣 Blob (images/original)
                        │ blob trigger
                        ▼
                    ⚡ Function (resize)
                        ├──► 🪣 Blob (images/thumbnails)  (output binding)
                        └──► 🗄️ Database record
```

### 🪜 Steps to Build It

```text
1. Create a storage account and containers: original, thumbnails
2. Create a Function App with a Blob trigger on "original"
3. Write code to resize and save to "thumbnails" (output binding)
4. Give the Function App a Managed Identity for storage access
5. Deploy with func azure functionapp publish
6. ✅ Every upload creates a thumbnail automatically
```

### ✅ Why This Is Better

| ❌ Always-Running Server | ✅ Azure Functions |
| --- | --- |
| Pay 24x7 | Pay per execution |
| Manual scaling | Automatic scaling |
| Polling code needed | Event-driven trigger |
| Server maintenance | None |

---

<a name="sec-21-14"></a>
## 21.14 📌 Azure Functions Quick Revision

- Azure Functions = **serverless, event-driven** code
- **Trigger** starts a function (one per function); **Bindings** read / write data
- Common triggers: **HTTP, Timer, Queue, Blob, Event Hub**
- Plans: **Flex Consumption, Consumption, Premium, Dedicated**
- **Cold start** happens after idle time on scale-to-zero plans
- **Durable Functions** = stateful workflows (chaining, fan-out / fan-in)
- Needs a **storage account**; use **Managed Identity**
- Deploy with **Core Tools** or CI/CD

---

<a name="sec-21-15"></a>
## 21.15 🧠⚡ Azure Functions One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| ⚡ **Azure Functions** | Code that runs on events |
| 🔔 **Trigger** | What wakes the function up |
| 🔌 **Binding** | Easy input / output connection |
| ❄️ **Cold Start** | Delay after being idle |
| 🔁 **Durable Functions** | Workflows with memory |
| ⏰ **Timer** | Cron job in the cloud |
| 🪪 **Managed Identity** | Password-free access |

---

<a name="sec-21-16"></a>
## 21.16 🗺️ Azure Functions Learning Map

```text
Azure Functions
 ├── Basics      → What, Why, Serverless
 ├── Core        → Function App, Trigger, Bindings
 ├── Plans       → Flex Consumption, Consumption, Premium, Dedicated
 ├── Develop     → Core Tools, VS Code, Languages
 ├── Advanced    → Durable Functions, Timer CRON
 └── Security    → Auth Levels, Managed Identity, VNet
```

---

<a name="sec-21-17"></a>
## 21.17 ⭐ Azure Functions Final Memory

```text
Run code only when an event happens?       → Azure Functions
What starts a function?                    → Trigger
How to read / write other services easily? → Bindings
How to build long workflows?               → Durable Functions
How to avoid cold start?                   → Premium / always-ready instances
```

> **Azure Functions runs small event-driven code without servers and scales automatically.**

---

<a name="part-22"></a>
# 📦 PART 22 — Azure Container Registry — Private Container Image Registry

> **ACR = Private Warehouse for Docker Images**

---

<a name="sec-22-1"></a>
## 22.1 📦 What is Azure Container Registry (ACR)?

> **ACR = Private Registry to Store and Manage Container Images**

Azure Container Registry is a **managed private registry** (based on the open-source Docker Registry 2.0) for **container images and OCI artifacts**, such as Docker images and Helm charts. It is like a **private Docker Hub inside Azure**.

### 🔹 We can use ACR to:

- 📦 Store our **Docker images** privately.
- 🚀 Pull images into **AKS, App Service, Container Apps and VMs**.
- 🔨 Build images in the cloud using **ACR Tasks**.
- 🌍 Replicate images to many regions (Premium).

### ⚙️ It Provides components such as:

- 🏷️ Registry (`<name>.azurecr.io`)
- 📚 Repositories and Tags
- 🔨 ACR Tasks
- 🔐 Authentication and RBAC
- 🌍 Geo-replication (Premium)

to build, store and deploy container images securely.

#### 🏗 ACR Basic Flow

```text
👩‍💻 Developer / ⚙️ CI Pipeline
        │  docker build, docker push
        ▼
📦 Azure Container Registry  (myregistry.azurecr.io/myapp:v1)
        │  docker pull
        ├──► ☸️ AKS
        ├──► 🌐 App Service (containers)
        └──► 🖥️ VMs / Container Apps
```

#### 🧠 Easy Memory

> **ACR = Company Warehouse for Docker Images**

#### ⚠ Important

> **Registry name must be globally unique, 5–50 lowercase letters and numbers.**

> **Do not use the admin user in production. Use RBAC roles or managed identity.**

---

<a name="sec-22-2"></a>
## 22.2 🤔 Why Do We Use ACR?

### ❌ Without a Private Registry

```text
🌍 Images on Public Docker Hub or on a Laptop
            ↓
🕳️ No Control Over Who Pulls or Pushes
            ↓
🐌 Slow, Rate-Limited Pulls Over the Internet
```

### ✅ With ACR

```text
📦 Private Registry Next to Your Azure Services
 ↓
🔐 RBAC and Managed Identity Control Access
 ↓
⚡ Fast Pulls Inside Azure
 ↓
✅ Same Image Moves from Dev to Prod
```

#### ⭐ Main Reasons

- 🔐 Private and secure (RBAC, Private Link)
- ⚡ Fast pulls from Azure services in the same region
- 🔗 Native integration with AKS, App Service, Container Apps, Azure DevOps and GitHub Actions
- 🔨 Build images in the cloud (ACR Tasks)
- 🌍 Geo-replication for global deployments (Premium)
- 🧹 Retention and cleanup features

---

<a name="sec-22-3"></a>
## 22.3 🧰 What Does ACR Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 📦 Image storage | Docker and OCI images, Helm charts |
| 🔨 ACR Tasks | Build, test and patch images in Azure |
| 🌍 Geo-replication | One registry, many regions (Premium) |
| 🔌 Private Link | Private access (Premium) |
| 🔍 Vulnerability scanning | With Microsoft Defender for Containers |
| ✍️ Content trust / signing | Verify images (Premium) |
| 🧹 Retention / purge | Delete untagged or old images |

---

<a name="sec-22-4"></a>
## 22.4 🔄 ACR vs AWS ECR (Know It From AWS)

| 🟠 ECR | 🔵 ACR |
| --- | --- |
| Repository | Repository |
| Registry URL `<acct>.dkr.ecr.<region>.amazonaws.com` | `<name>.azurecr.io` |
| `aws ecr get-login-password` | `az acr login` |
| Image scanning | Defender for Containers |
| Replication | **Geo-replication** (Premium) |
| IAM permissions | **AcrPull / AcrPush** roles |
| CodeBuild image build | **ACR Tasks** (`az acr build`) |
| Lifecycle policies | Retention / purge |

### ⚡ Key Differences

- 🏷️ In Azure, **one registry** (with a unique name) holds many repositories.
- ☸️ Connect to AKS with one command: `az aks update --attach-acr`.

#### 🧠 Easy Memory

> **ECR = ACR**

---

<a name="sec-22-5"></a>
## 22.5 🏷️ SKUs

| SKU | Best For |
| --- | --- |
| **Basic** | Learning and small projects |
| **Standard** | Most production workloads (more storage and throughput) |
| **Premium** | Highest throughput, **geo-replication, Private Link**, content trust, zone redundancy |

---

<a name="sec-22-6"></a>
## 22.6 📚 Registry, Repository, Image, Tag

```text
myregistry.azurecr.io               ← 🏷️ Registry (login server)
   └── myapp                        ← 📚 Repository
         ├── v1                     ← 🔖 Tag
         ├── v2
         └── latest
Full image name:  myregistry.azurecr.io/myapp:v2
```

> 🧠 Use **specific version tags** (`v2`, git commit SHA) in production, not only `latest`.

---

<a name="sec-22-7"></a>
## 22.7 ⚙️ Creating a Registry and Pushing an Image (CLI)

```bash
# Create the registry
az acr create -g my-rg -n myregistry12345 --sku Standard

# Log in (uses your Azure identity)
az acr login --name myregistry12345

# Tag and push a local image
docker tag myapp:v1 myregistry12345.azurecr.io/myapp:v1
docker push myregistry12345.azurecr.io/myapp:v1

# List repositories and tags
az acr repository list --name myregistry12345 -o table
az acr repository show-tags --name myregistry12345 --repository myapp -o table

# Pull
docker pull myregistry12345.azurecr.io/myapp:v1
```

---

<a name="sec-22-8"></a>
## 22.8 🔨 ACR Tasks (Build in the Cloud)

ACR Tasks can **build images without Docker installed locally**.

```bash
# Build from the current folder and push automatically
az acr build --registry myregistry12345 --image myapp:v2 .
```

| Task Type | Meaning |
| --- | --- |
| **Quick task** | One-time build (`az acr build`) |
| **Triggered task** | Build on Git commit or base image update |
| **Multi-step task** | Build, test and push in steps (YAML) |

---

<a name="sec-22-9"></a>
## 22.9 🔐 Authentication and Authorization

| Method | Use |
| --- | --- |
| 🪪 **Microsoft Entra identity** (`az acr login`) | Developers and CI |
| 🤖 **Service principal / Managed identity** ⭐ | Pipelines, AKS, App Service |
| 🔑 **Admin user** | Quick tests only (shared password) |
| 🎟️ **Repository token** | Limited access to specific repositories |

| Role | Allows |
| --- | --- |
| **AcrPull** | Pull images |
| **AcrPush** | Pull and push images |
| **Owner / Contributor** | Manage the registry |

```bash
# Let AKS pull from ACR
az aks update -g my-rg -n my-aks --attach-acr myregistry12345

# Give a managed identity pull permission
az role assignment create --assignee <identity-id> --role AcrPull \
  --scope $(az acr show -n myregistry12345 --query id -o tsv)
```

---

<a name="sec-22-10"></a>
## 22.10 🌍 Geo-Replication and Private Access (Premium)

- 🌍 **Geo-replication**: one registry name, copies in many regions → faster pulls near each region.
- 🔌 **Private Link**: access the registry only through a Private Endpoint (`privatelink.azurecr.io`).
- 🔥 Combine with **firewall rules** and disable public network access.

```text
🌍 Region A: AKS ──pull──► replica A
🌍 Region B: AKS ──pull──► replica B     (one registry: myregistry.azurecr.io)
```

---

<a name="sec-22-11"></a>
## 22.11 🧹 Image Management

- 🗑️ Delete old images: `az acr repository delete`
- ⏰ **Retention policy** for untagged manifests
- 🔒 **Lock** important tags (`az acr repository update --write-enabled false`)
- 🔍 Scan images with **Microsoft Defender for Containers**

---

<a name="sec-22-12"></a>
## 22.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| `unauthorized: authentication required` | Not logged in; run `az acr login` |
| AKS `ImagePullBackOff` | AKS has no `AcrPull`; run `--attach-acr` |
| `denied: requested access is denied` | Missing `AcrPush` for push |
| Cannot reach registry privately | Private Endpoint / DNS zone missing |
| Registry name taken | Name must be globally unique |
| Docker not found for build | Use `az acr build` (no local Docker needed) |

---

<a name="sec-22-13"></a>
## 22.13 🏗️ Real Example: Push from Pipeline, Pull from AKS

### 🎯 Requirement

A CI pipeline must **build and store a container image**, and **AKS must pull it securely**.

### 🏗 Architecture

```text
🐙 Git push → 🚀 Pipeline → 🔨 az acr build → 📦 ACR (myapp:build-123)
                                                  │ AcrPull (managed identity)
                                                  ▼
                                              ☸️ AKS Deployment
```

### 🪜 Steps to Build It

```text
1. Create ACR (Standard)
2. Pipeline runs: az acr build --image myapp:$(Build.BuildId) .
3. Attach ACR to AKS: az aks update --attach-acr
4. Kubernetes deployment uses image myregistry.azurecr.io/myapp:<build id>
5. ✅ New push → new image → new rollout
```

### ✅ Why This Is Better

| ❌ Docker Hub / Local Images | ✅ ACR |
| --- | --- |
| Public or unmanaged | Private, RBAC controlled |
| Rate limits | Fast Azure-network pulls |
| Passwords in secrets | Managed identity |
| No build service | ACR Tasks |

---

<a name="sec-22-14"></a>
## 22.14 📌 ACR Quick Revision

- ACR = **private registry** for **Docker / OCI images** and Helm charts
- Login server: **`<name>.azurecr.io`**
- SKUs: **Basic, Standard, Premium** (Premium = geo-replication + Private Link)
- Push flow: **`az acr login` → `docker tag` → `docker push`**
- **ACR Tasks / `az acr build`** builds images in Azure
- Roles: **AcrPull**, **AcrPush**; avoid the **admin user**
- AKS integration: **`az aks update --attach-acr`**

---

<a name="sec-22-15"></a>
## 22.15 🧠⚡ ACR One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 📦 **ACR** | Private Docker image storage in Azure |
| 📚 **Repository** | Folder for one app's images |
| 🔖 **Tag** | Version label of an image |
| 🔨 **ACR Tasks** | Build images in the cloud |
| 🔑 **AcrPull** | Permission to download images |
| 🌍 **Geo-replication** | Same registry in many regions |
| 🔌 **Private Link** | Private access to the registry |

---

<a name="sec-22-16"></a>
## 22.16 🗺️ ACR Learning Map

```text
Azure Container Registry
 ├── Basics      → What, Why, Registry / Repository / Tag
 ├── SKUs        → Basic, Standard, Premium
 ├── Use         → login, tag, push, pull
 ├── Build       → ACR Tasks, az acr build
 ├── Security    → RBAC (AcrPull / AcrPush), Managed Identity, Private Link
 └── Integrate   → AKS, App Service, Azure DevOps, GitHub Actions
```

---

<a name="sec-22-17"></a>
## 22.17 ⭐ ACR Final Memory

```text
Where to store private Docker images in Azure? → Azure Container Registry
Build an image without local Docker?           → az acr build (ACR Tasks)
Let AKS pull images?                           → az aks update --attach-acr / AcrPull
Faster pulls in many regions?                  → Premium geo-replication
```

> **ACR stores container images privately and delivers them securely to AKS and other Azure services.**

---

<a name="part-23"></a>
# ☸️ PART 23 — Azure Kubernetes Service — Managed Kubernetes

> **AKS = Kubernetes Where Azure Manages the Control Plane**

---

<a name="sec-23-1"></a>
## 23.1 ☸️ What is Azure Kubernetes Service (AKS)?

> **AKS = Managed Kubernetes Service on Azure**

Azure Kubernetes Service is a **managed Kubernetes** service. Azure **runs and maintains the Kubernetes control plane** (API server, scheduler, etcd) for us, and we **manage only the worker nodes and our applications**.

### 🔹 We can use AKS to:

- 🐳 Run and manage **containerized applications**.
- 📈 **Scale** apps automatically (pods and nodes).
- 🔁 Do **rolling updates** and rollbacks.
- 🛡️ Heal apps automatically (restart failed containers).
- 🧩 Run **microservices** at scale.

### ⚙️ It Provides components such as:

- 🧠 Managed Control Plane
- 🖥️ Node Pools (VM Scale Sets)
- 🌐 Networking (Azure CNI / kubenet)
- 🔑 Entra ID and RBAC integration
- 📊 Container Insights (Azure Monitor)

to run Kubernetes without managing the control plane.

#### 🏗 AKS Basic Flow

```text
👩‍💻 kubectl / 🚀 CI pipeline
        │
        ▼
🧠 AKS Control Plane  (managed by Azure)
   API Server • Scheduler • etcd • Controller Manager
        │
        ▼
🖥️ Node Pool (VMs)                🖥️ Node Pool (VMs)
 ├─ 📦 Pod  ├─ 📦 Pod              ├─ 📦 Pod  ├─ 📦 Pod
        │
        ▼
📦 ACR (images)     🔐 Key Vault     🌐 Load Balancer / App Gateway
```

#### 🧠 Easy Memory

> **AKS = Kubernetes Where Azure Manages the Brain, You Manage the Workers**

#### ⚠ Important

> **Node VMs cost money even if no pods run. Scale down or stop clusters you do not use.**

> **Give AKS access to ACR with `--attach-acr` or the AcrPull role.**

---

<a name="sec-23-2"></a>
## 23.2 🤔 Why Do We Use AKS?

### ❌ Without AKS (Self-Managed Kubernetes)

```text
🖥️ Install and Upgrade Kubernetes Yourself
            ↓
🧠 Manage etcd, API Server, Certificates
            ↓
🔧 Complex Operations and Downtime Risk
```

### ✅ With AKS

```text
☁️ Create a Cluster with One Command
 ↓
🧠 Azure Manages the Control Plane
 ↓
🔄 Easy Upgrades and Auto-scaling
 ↓
✅ Focus on Applications
```

#### ⭐ Main Reasons

- 🧠 Control plane managed by Azure (no node cost for it on the Free tier)
- 📈 Cluster autoscaler and pod autoscaling
- 🔐 Integration with Entra ID, RBAC, Key Vault and Azure Policy
- 🔗 Easy integration with ACR, Load Balancer, Application Gateway, Azure Monitor
- 🔄 Controlled Kubernetes version upgrades
- 🌍 Availability Zones support

---

<a name="sec-23-3"></a>
## 23.3 🧰 What Does AKS Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🧠 Managed control plane | Azure runs API server and etcd |
| 🖥️ Node pools | Groups of nodes (system and user pools) |
| 📈 Autoscaling | Cluster autoscaler + HPA |
| 🔑 Identity | Entra ID integration, managed identities, Kubernetes RBAC |
| 🌐 Networking | Azure CNI, CNI Overlay, kubenet |
| 📊 Monitoring | Container Insights, Prometheus / Grafana managed services |
| 🔄 Upgrades | Controlled Kubernetes version upgrades |
| 🧩 Add-ons | Ingress (app routing), Key Vault CSI driver, Azure Policy |

---

<a name="sec-23-4"></a>
## 23.4 🔄 AKS vs AWS EKS (Know It From AWS)

| 🟠 EKS | 🔵 AKS |
| --- | --- |
| Managed control plane | Managed control plane |
| Managed node groups | **Node pools** (VM Scale Sets) |
| Fargate | Virtual nodes / AKS Automatic |
| `aws eks update-kubeconfig` | `az aks get-credentials` |
| IRSA (IAM Roles for Service Accounts) | **Workload Identity** |
| AWS Load Balancer Controller (ALB) | **AGIC** / App Routing add-on |
| VPC CNI | **Azure CNI** (Overlay) |
| Container Insights (CloudWatch) | **Container insights** (Azure Monitor) |
| Cluster Autoscaler / Karpenter | Cluster Autoscaler |
| ECR | ACR |

### ⚡ Key Differences

- 💰 AKS has a **Free tier** for the control plane (no uptime SLA). Pay mainly for the nodes. Use **Standard tier** for the SLA.
- 🧱 AKS needs a **system node pool** (system pods) plus **user node pools**.
- 🪪 Pod access to Azure uses **Workload Identity**, like IRSA in EKS.

#### 🧠 Easy Memory

> **EKS = AKS, Node Group = Node Pool, IRSA = Workload Identity**

---

<a name="sec-23-5"></a>
## 23.5 🧱 Architecture: Control Plane and Node Pools

| Part | Managed By | Notes |
| --- | --- | --- |
| 🧠 **Control plane** | Azure | API server, scheduler, etcd, controllers |
| 🖥️ **Nodes** | You (VMs in a VM Scale Set) | Run your pods |
| 📦 **Pods** | You | Your containers |

### 🔹 Node Pool Types

| Type | Purpose |
| --- | --- |
| **System node pool** | Runs important system pods (CoreDNS, metrics) – at least one required |
| **User node pool** | Runs your application pods |

> 🧠 Use separate user pools for different needs (e.g. GPU pool, spot pool, Windows pool).

### 🔹 Cluster Tiers

| Tier | Meaning |
| --- | --- |
| **Free** | No cost for control plane; no uptime SLA (learning, dev / test) |
| **Standard** | Financially backed uptime SLA, for production |
| **Premium** | Standard + long-term support options |

---

<a name="sec-23-6"></a>
## 23.6 ⚙️ Creating a Cluster (CLI)

```bash
az group create -n aks-rg -l centralindia

az aks create -g aks-rg -n my-aks \
  --node-count 2 \
  --node-vm-size Standard_DS2_v2 \
  --enable-managed-identity \
  --generate-ssh-keys \
  --attach-acr myregistry12345

# Connect kubectl to the cluster
az aks get-credentials -g aks-rg -n my-aks

kubectl get nodes
kubectl get pods -A
```

Cluster operations:

```bash
az aks scale -g aks-rg -n my-aks --node-count 3
az aks upgrade -g aks-rg -n my-aks --kubernetes-version <version>
az aks nodepool add -g aks-rg --cluster-name my-aks -n userpool --node-count 2
az aks stop  -g aks-rg -n my-aks      # stop to save cost
az aks start -g aks-rg -n my-aks
az aks delete -g aks-rg -n my-aks
```

---

<a name="sec-23-7"></a>
## 23.7 🚀 Deploying an Application

`deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
        - name: myapp
          image: myregistry12345.azurecr.io/myapp:v1
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: myapp-svc
spec:
  type: LoadBalancer
  selector:
    app: myapp
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f deployment.yaml
kubectl get svc myapp-svc        # wait for the EXTERNAL-IP (Azure Load Balancer)
kubectl rollout status deployment/myapp
```

> 🧠 A Service of type **LoadBalancer** creates an **Azure Load Balancer** and public IP automatically.

---

<a name="sec-23-8"></a>
## 23.8 🌐 Networking Models

| Model | Meaning |
| --- | --- |
| **Azure CNI** | Pods get IPs from the VNet subnet (direct VNet connectivity) |
| **Azure CNI Overlay** ⭐ | Pods get IPs from a private overlay range (saves VNet IPs, scales well) |
| **kubenet** | Basic; pods use a separate range with NAT (limited) |

| Ingress Option | Meaning |
| --- | --- |
| **App Routing add-on** | Managed NGINX ingress |
| **Application Gateway for Containers / AGIC** | Layer 7 with WAF |
| **Own ingress controller** | NGINX, Traefik, etc. |

---

<a name="sec-23-9"></a>
## 23.9 🔐 Identity and Security

| Feature | Meaning |
| --- | --- |
| 🔑 **Entra ID integration** | Sign in to the cluster with Azure accounts |
| 🛡️ **Azure RBAC for Kubernetes** | Assign Azure roles that control kubectl access |
| 🪪 **Workload identity** | Pods use Entra identity to access Azure services (no secrets) |
| 🔐 **Key Vault CSI driver** | Mount Key Vault secrets into pods |
| 📏 **Azure Policy / Defender** | Governance and threat protection |
| 🔌 **Private cluster** | API server reachable only privately |

---

<a name="sec-23-10"></a>
## 23.10 📈 Scaling

| Level | Tool | Meaning |
| --- | --- | --- |
| Pods | **HPA** (Horizontal Pod Autoscaler) | More / fewer pods by CPU or metrics |
| Nodes | **Cluster Autoscaler** | More / fewer nodes based on pending pods |
| Events | **KEDA** | Scale on queue length and events |

```bash
az aks nodepool update -g aks-rg --cluster-name my-aks -n userpool \
  --enable-cluster-autoscaler --min-count 1 --max-count 5

kubectl autoscale deployment myapp --cpu-percent=70 --min=2 --max=10
```

---

<a name="sec-23-11"></a>
## 23.11 📊 Monitoring

- 📊 **Container Insights** (Azure Monitor): node and pod metrics, logs.
- 🔥 **Managed Prometheus + Managed Grafana**: Kubernetes metrics and dashboards.

```bash
az aks enable-addons -g aks-rg -n my-aks --addons monitoring
kubectl top nodes
kubectl logs <pod-name>
kubectl describe pod <pod-name>
```

---

<a name="sec-23-12"></a>
## 23.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| `ImagePullBackOff` | AKS cannot pull from ACR; attach ACR / AcrPull; check image name and tag |
| `Pending` pods | Not enough node CPU / memory; scale nodes |
| `CrashLoopBackOff` | App crashes; check `kubectl logs` |
| Service has no EXTERNAL-IP | Load balancer creation pending or quota problem |
| Cannot reach API server | Private cluster / firewall; check authorized IP ranges |
| Upgrade fails | Check available versions and node pool health |

---

<a name="sec-23-13"></a>
## 23.13 🏗️ Real Example: Containerized App on AKS

### 🎯 Requirement

Run a **3-replica web application** that **scales automatically** and pulls images from ACR.

### 🏗 Architecture

```text
🚀 Azure DevOps Pipeline → 📦 ACR (myapp:build-42)
                                  │
                                  ▼
🌍 Users → 🌐 Ingress / Load Balancer → ☸️ AKS (myapp ×3, HPA 3–10)
                                              ├─► 🔐 Key Vault (CSI driver)
                                              └─► 🗄️ Azure SQL (Private Endpoint)
```

### 🪜 Steps to Build It

```text
1. Create ACR and AKS (attach ACR)
2. Build and push the image to ACR
3. Apply deployment.yaml and service
4. Add an ingress and TLS certificate
5. Enable HPA and the cluster autoscaler
6. Enable Container Insights
7. ✅ Rolling updates with: kubectl set image / pipeline deployment
```

### ✅ Why This Is Better

| ❌ Self-Managed Kubernetes | ✅ AKS |
| --- | --- |
| Manage control plane | Azure manages it |
| Manual upgrades | Guided upgrades |
| Complex integrations | Native ACR, Key Vault, Monitor |
| Manual scaling | Autoscaler and HPA |

---

<a name="sec-23-14"></a>
## 23.14 📌 AKS Quick Revision

- AKS = **managed Kubernetes**; Azure manages the **control plane**
- **Node pools**: system pool (required) and user pools
- Tiers: **Free, Standard, Premium**
- Connect with **`az aks get-credentials`** and **`kubectl`**
- **Service type LoadBalancer** creates an Azure Load Balancer
- Networking: **Azure CNI (Overlay)** or kubenet
- Scaling: **HPA, Cluster Autoscaler, KEDA**
- Integrations: **ACR, Key Vault, Entra ID, Container Insights**
- Stop clusters when unused to save cost

---

<a name="sec-23-15"></a>
## 23.15 🧠⚡ AKS One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| ☸️ **AKS** | Kubernetes managed by Azure |
| 🧠 **Control Plane** | Cluster's brain, run by Azure |
| 🖥️ **Node Pool** | Group of worker VMs |
| 📦 **Pod** | Smallest unit that runs containers |
| 📈 **HPA** | Scales pods |
| 🧮 **Cluster Autoscaler** | Scales nodes |
| 🪪 **Workload Identity** | Password-free pod access to Azure |

---

<a name="sec-23-16"></a>
## 23.16 🗺️ AKS Learning Map

```text
AKS
 ├── Basics      → What, Why, Control Plane, Node Pools
 ├── Create      → az aks create, kubectl, get-credentials
 ├── Deploy      → Deployment, Service, Ingress
 ├── Network     → Azure CNI, Overlay, Load Balancer
 ├── Security    → Entra ID, RBAC, Workload Identity, Key Vault CSI
 ├── Scale       → HPA, Cluster Autoscaler, KEDA
 └── Operate     → Container Insights, Upgrades, Troubleshooting
```

---

<a name="sec-23-17"></a>
## 23.17 ⭐ AKS Final Memory

```text
Run Kubernetes without managing the control plane? → AKS
Let AKS pull images from ACR?                      → --attach-acr / AcrPull
Scale pods? Scale nodes?                           → HPA / Cluster Autoscaler
Pods need Azure access without secrets?            → Workload Identity
```

> **AKS runs Kubernetes for us, so we can focus on deploying and scaling containerized applications.**

---

<a name="part-24"></a>
# 📊 PART 24 — Azure Monitor — Metrics, Logs and Alerts

> **Azure Monitor = Health Check Center: Metrics, Logs and Alarms**

---

<a name="sec-24-1"></a>
## 24.1 📊 What is Azure Monitor?

> **Azure Monitor = Collect, Analyze and Act on Metrics and Logs**

Azure Monitor is a platform that **collects metrics and logs** from Azure resources, applications and on-premises systems, lets us **analyze and visualize** them, and **sends alerts or takes automatic actions**.

### 🔹 We can use Azure Monitor to:

- 📈 See CPU, memory, requests and other **metrics**.
- 📜 Search **logs** using KQL (Kusto Query Language).
- 🚨 Create **alerts** and notifications.
- 🧪 Monitor **applications** with Application Insights.
- 📋 Build **dashboards and workbooks**.

### ⚙️ It Provides components such as:

- 📈 Metrics
- 📜 Logs (Log Analytics Workspace)
- 🗂️ Activity Log
- 🧪 Application Insights
- 🚨 Alerts and Action Groups
- 🔧 Diagnostic Settings

to understand the health and performance of our systems.

#### 🏗 Azure Monitor Basic Flow

```text
🖥️ VMs   🌐 App Service   🗄️ SQL   ☸️ AKS   🔐 Key Vault   🧪 Your App
        │ metrics + logs
        ▼
📊 Azure Monitor
   ├── 📈 Metrics Database (numbers over time)
   └── 📜 Log Analytics Workspace (logs, KQL)
        │
        ├──► 📋 Dashboards / Workbooks / Grafana
        └──► 🚨 Alert Rules ──► 👥 Action Group ──► 📧 Email / 💬 SMS / 🔗 Webhook
```

#### 🧠 Easy Memory

> **Azure Monitor = Health Check Center with Cameras (Logs), Meters (Metrics) and Alarms (Alerts)**

#### ⚠ Important

> **Platform metrics are collected automatically. Resource logs must be turned on using Diagnostic Settings.**

> **Log Analytics storage is billed by data volume. Collect only what you need.**

---

<a name="sec-24-2"></a>
## 24.2 🤔 Why Do We Use Azure Monitor?

### ❌ Without Monitoring

```text
👤 Users Report the Problem First
            ↓
🔍 Team Searches Many Places for Logs
            ↓
💥 Long Downtime
```

### ✅ With Azure Monitor

```text
📈 All Metrics and Logs in One Place
 ↓
🚨 Alert Fires Immediately
 ↓
🔎 KQL Finds the Root Cause Fast
 ↓
✅ Problem Fixed Before Users Complain
```

#### ⭐ Main Reasons

- 👀 Full visibility of Azure and hybrid systems
- 🚨 Proactive alerts
- 🔎 Powerful log search with KQL
- 🧪 Application performance monitoring
- 🤖 Autoscale uses Monitor metrics
- 🔗 Integrates with Grafana, Power BI, Event Hubs and ITSM tools

---

<a name="sec-24-3"></a>
## 24.3 🧰 What Does Azure Monitor Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 📈 Metrics | Numeric time-series data (near real-time) |
| 📜 Logs | Detailed records stored in Log Analytics |
| 🗂️ Activity Log | Who did what to which resource (control plane) |
| 🧪 Application Insights | Application performance monitoring (APM) |
| 🚨 Alerts | Notify or act when a condition is met |
| 📋 Workbooks / Dashboards | Visual reports |
| 🔍 Insights | VM insights, Container insights, Network insights |
| 🤖 Autoscale | Scale resources based on metrics |

---

<a name="sec-24-4"></a>
## 24.4 🔄 Azure Monitor vs AWS CloudWatch (Know It From AWS)

| 🟠 AWS | 🔵 Azure Monitor |
| --- | --- |
| CloudWatch Metrics | **Metrics** |
| CloudWatch Logs | **Logs** (Log Analytics workspace) |
| Logs Insights query | **KQL** query |
| CloudWatch Alarm | **Alert rule** |
| SNS topic for alarm | **Action Group** |
| CloudTrail | **Activity Log** |
| X-Ray | **Application Insights** |
| CloudWatch Dashboards | Dashboards / **Workbooks** |
| EventBridge | Event Grid |
| Auto Scaling policies | Autoscale (uses Monitor metrics) |
| CloudWatch Agent | **Azure Monitor Agent** |

### ⚡ Key Differences

- 🔧 Many Azure resource logs are **off until you create a Diagnostic Setting** (platform metrics are automatic).
- 🔎 Log queries use **KQL** (table | where | summarize), not Logs Insights syntax.
- 🗂️ The **Activity Log** shows control-plane actions on the subscription (like CloudTrail management events).

#### 🧠 Easy Memory

> **CloudWatch = Metrics + Logs + Alerts in Azure Monitor**

---

<a name="sec-24-5"></a>
## 24.5 📈 Metrics vs 📜 Logs vs 🗂️ Activity Log

| Data | What It Is | Example | Stored In |
| --- | --- | --- | --- |
| 📈 **Metrics** | Numbers sampled over time | CPU %, requests / second | Azure Monitor Metrics |
| 📜 **Resource Logs** | Detailed events from a resource | SQL audit, Key Vault access | Log Analytics / Storage / Event Hub |
| 🗂️ **Activity Log** | Subscription-level operations | "VM deleted by user X" | Kept 90 days; send to Log Analytics for more |
| 🧪 **App telemetry** | Requests, exceptions, dependencies | Slow API call | Application Insights |

> 🧠 **Metrics = fast numbers. Logs = detailed text and records.**

---

<a name="sec-24-6"></a>
## 24.6 🔧 Diagnostic Settings

Diagnostic settings send **resource logs and metrics** to a destination.

| Destination | Use |
| --- | --- |
| 📜 **Log Analytics workspace** | Search, query, alert |
| 🪣 **Storage account** | Cheap long-term archive |
| 📡 **Event Hub** | Stream to other tools (SIEM) |

```bash
# Create a Log Analytics workspace
az monitor log-analytics workspace create -g my-rg -n my-law

# Send Key Vault logs and metrics to the workspace
az monitor diagnostic-settings create \
  --name kv-diag \
  --resource $(az keyvault show -n my-kv-12345 --query id -o tsv) \
  --workspace $(az monitor log-analytics workspace show -g my-rg -n my-law --query id -o tsv) \
  --logs '[{"categoryGroup":"audit","enabled":true}]' \
  --metrics '[{"category":"AllMetrics","enabled":true}]'
```

---

<a name="sec-24-7"></a>
## 24.7 🔎 Log Analytics and KQL

**Log Analytics** stores logs in a **workspace**. We query them with **KQL**.

```text
Perf
| where TimeGenerated > ago(1h)
| where CounterName == "% Processor Time"
| summarize AvgCPU = avg(CounterValue) by Computer, bin(TimeGenerated, 5m)
| order by AvgCPU desc
```

```text
AzureActivity
| where TimeGenerated > ago(1d)
| where OperationNameValue endswith "delete"
| project TimeGenerated, Caller, ResourceGroup, OperationNameValue
```

```text
Heartbeat
| summarize LastSeen = max(TimeGenerated) by Computer
| where LastSeen < ago(10m)
```

| KQL Word | Meaning |
| --- | --- |
| `where` | Filter rows |
| `project` | Choose columns |
| `summarize` | Group and calculate |
| `order by` | Sort |
| `ago(1h)` | Time range |

---

<a name="sec-24-8"></a>
## 24.8 🚨 Alerts and Action Groups

| Alert Type | Fires When |
| --- | --- |
| 📈 **Metric alert** | A metric crosses a threshold (CPU > 80%) |
| 📜 **Log search alert** | A KQL query returns results |
| 🗂️ **Activity log alert** | A control-plane event happens (VM deleted) |
| 💚 **Service Health alert** | Azure service issue affects you |

```text
🚨 Alert Rule → 👥 Action Group → 📧 Email • 📱 SMS • 🔗 Webhook • ⚡ Function • 🎫 ITSM
```

```bash
# Action group (email)
az monitor action-group create -g my-rg -n ops-team --short-name ops \
  --action email admin admin@example.com

# Metric alert: VM CPU > 80% for 5 minutes
az monitor metrics alert create -g my-rg -n high-cpu \
  --scopes $(az vm show -g my-rg -n web-vm --query id -o tsv) \
  --condition "avg Percentage CPU > 80" \
  --window-size 5m --evaluation-frequency 1m \
  --action ops-team
```

---

<a name="sec-24-9"></a>
## 24.9 🧪 Application Insights

Application Insights is **application performance monitoring (APM)**.

| It Tracks | Example |
| --- | --- |
| 🌐 Requests | Response times, failure rates |
| 💥 Exceptions | Errors with stack traces |
| 🔗 Dependencies | Calls to SQL, APIs |
| 🧭 Distributed tracing | One request across many services |
| 👥 Usage | Page views, users |

```text
🌐 Web App + 🧪 App Insights SDK / OpenTelemetry → 📊 Log Analytics Workspace
```

---

<a name="sec-24-10"></a>
## 24.10 🔍 Insights (Ready-Made Monitoring)

| Insight | For |
| --- | --- |
| 🖥️ **VM insights** | CPU, memory, disk, processes and dependencies of VMs |
| ☸️ **Container insights** | AKS nodes, pods, containers |
| 🌐 **Network insights** | Network topology and health |
| 🗄️ **SQL insights** | Database performance |

---

<a name="sec-24-11"></a>
## 24.11 💰 Cost and Good Practices

- 🎯 Collect only **needed logs** (they are billed by GB).
- ⏳ Set **retention** per table (short for noisy logs, long for audit logs).
- 🗂️ Use **one workspace per environment or region** (not too many).
- 🔔 Alert on **symptoms** (errors, latency) and use **action groups** for the right teams.
- 🏷️ Use **tags** and **workbooks** for reports.

---

<a name="sec-24-12"></a>
## 24.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| No logs for a resource | Diagnostic setting not created |
| No VM data in Log Analytics | Azure Monitor Agent not installed / data collection rule missing |
| Alert not firing | Check condition, scope, window and evaluation frequency |
| Alert fires but nobody notified | Action group missing or wrong |
| Query returns nothing | Wrong table, time range, or logs not yet ingested |
| Unexpected high cost | Too much data ingested; add filters or lower retention |

---

<a name="sec-24-13"></a>
## 24.13 🏗️ Real Example: Monitor a Web App and Alert the Team

### 🎯 Requirement

Know when the **web app is slow or failing**, and notify the team immediately.

### 🏗 Architecture

```text
🌐 App Service ──► 🧪 Application Insights ──► 📜 Log Analytics Workspace
🗄️ Azure SQL ──diagnostic settings──────────────────┘
                                                      │
                          🚨 Alert: failed requests > 5 in 5 min
                                                      ▼
                                           👥 Action Group → 📧 Email + 💬 Teams webhook
```

### 🪜 Steps to Build It

```text
1. Create a Log Analytics workspace
2. Connect App Service to Application Insights
3. Enable diagnostic settings for SQL and other resources
4. Create an action group (email / webhook)
5. Create alert rules: failed requests, response time, CPU
6. Build a workbook / dashboard for the team
7. ✅ Team is alerted before users complain
```

### ✅ Why This Is Better

| ❌ No Monitoring | ✅ Azure Monitor |
| --- | --- |
| Users find problems | Alerts find problems |
| Logs scattered | One workspace |
| Slow troubleshooting | KQL and Application Insights |
| Manual scaling | Autoscale from metrics |

---

<a name="sec-24-14"></a>
## 24.14 📌 Azure Monitor Quick Revision

- Azure Monitor = **metrics + logs + alerts** platform
- **Metrics** = numbers over time; **Logs** = detailed records in **Log Analytics (KQL)**
- **Activity Log** = control-plane operations (who did what)
- **Diagnostic Settings** send resource logs to Log Analytics, Storage or Event Hub
- **Application Insights** = APM for applications
- **Alert rule → Action Group** (email, SMS, webhook)
- **VM insights** and **Container insights** for ready-made monitoring
- Control cost with **filters and retention**

---

<a name="sec-24-15"></a>
## 24.15 🧠⚡ Azure Monitor One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 📊 **Azure Monitor** | Central health-check system |
| 📈 **Metrics** | Quick numbers over time |
| 📜 **Logs** | Detailed records |
| 🔎 **KQL** | Language to search logs |
| 🗂️ **Activity Log** | Who did what in Azure |
| 🚨 **Alert** | Alarm when a rule is met |
| 👥 **Action Group** | Who gets notified |
| 🧪 **App Insights** | Performance monitor for your app |

---

<a name="sec-24-16"></a>
## 24.16 🗺️ Azure Monitor Learning Map

```text
Azure Monitor
 ├── Basics      → What, Why, Data Sources
 ├── Data        → Metrics, Logs, Activity Log
 ├── Collect     → Diagnostic Settings, Agents, Workspaces
 ├── Analyze     → Log Analytics, KQL, Workbooks
 ├── Act         → Alerts, Action Groups, Autoscale
 └── Insights    → Application Insights, VM, Container
```

---

<a name="sec-24-17"></a>
## 24.17 ⭐ Azure Monitor Final Memory

```text
See CPU and other numbers over time?       → Metrics
Search detailed logs?                      → Log Analytics + KQL
Get notified when something is wrong?      → Alert rule + Action Group
Monitor my application's performance?      → Application Insights
See who deleted a resource?                → Activity Log
```

> **Azure Monitor collects metrics and logs, helps us analyze them, and alerts us before problems grow.**

---

<a name="part-25"></a>
# 💾 PART 25 — Azure Backup — Data Protection and Restore

> **Azure Backup = Automatic, Secure Copies of Your Data**

---

<a name="sec-25-1"></a>
## 25.1 💾 What is Azure Backup?

> **Azure Backup = Managed, Secure Backup Service in the Cloud**

Azure Backup is a **cloud-based backup service** that **backs up and restores data and workloads** (VMs, databases, file shares, disks, blobs and on-premises servers). Backups are stored in a **vault**, so we do not need to manage backup servers or tapes.

### 🔹 We can use Azure Backup to:

- 🖥️ Back up **Azure VMs** and **managed disks**.
- 📁 Back up **Azure Files** shares and **Blobs**.
- 🗄️ Back up **SQL Server / SAP HANA running inside VMs**.
- 🏢 Back up **on-premises** files and servers (MARS agent, backup server).
- ☸️ Back up **AKS** clusters (supported workloads).

### ⚙️ It Provides components such as:

- 🏦 Recovery Services Vault / Backup Vault
- 📅 Backup Policy (schedule + retention)
- 🔄 Recovery Points
- 🔐 Soft Delete, Immutability and Encryption

to protect data against deletion, corruption and ransomware.

#### 🏗 Azure Backup Basic Flow

```text
🖥️ VM / 📁 File Share / 🗄️ Database
        │  scheduled by 📅 Backup Policy
        ▼
🏦 Recovery Services Vault (Backup Vault)
   ├── 🔄 Recovery Point 1 (Mon)
   ├── 🔄 Recovery Point 2 (Tue)
   └── 🔄 Recovery Point 3 (Wed)
        │  restore when needed
        ▼
♻️ Restore VM / Disk / Files / Database
```

#### 🧠 Easy Memory

> **Azure Backup = Automatic Photo Album of Your Data That Can Be Restored Anytime**

#### ⚠ Important

> **Backup protects against deletion and corruption. It is not the same as Disaster Recovery (Azure Site Recovery).**

> **Azure SQL Database already has automatic backups. Azure Backup vault is not required for it.**

---

<a name="sec-25-2"></a>
## 25.2 🤔 Why Do We Use Azure Backup?

### ❌ Without Backup

```text
🗑️ Accidental Delete / 🦠 Ransomware / 💥 Corruption
            ↓
😱 Data Is Gone
            ↓
💸 Long Downtime and Business Loss
```

### ✅ With Azure Backup

```text
📅 Backups Run Automatically
 ↓
🔐 Stored Securely in a Vault (Encrypted)
 ↓
♻️ Restore Whole VM, Disk or Single Files
 ↓
✅ Recover Quickly
```

#### ⭐ Main Reasons

- 🛠️ No backup infrastructure to manage
- 🔐 Encrypted, with soft delete and immutability
- 📅 Flexible schedules and retention
- 🌍 Cross-region restore with geo-redundant vault
- 📊 Central monitoring and reports
- 💰 Pay for protected instance and storage used

---

<a name="sec-25-3"></a>
## 25.3 🧰 What Does Azure Backup Provide?

| 🧰 Feature | 💡 Meaning |
| --- | --- |
| 🖥️ VM backup | Application-consistent backups without shutdown |
| 💽 Disk backup | Backup of managed disks |
| 📁 Azure Files backup | Share snapshots with retention |
| 🗄️ Database in VM | SQL Server and SAP HANA backups |
| 🪣 Blob backup | Operational and vaulted protection |
| 🏢 On-premises backup | MARS agent / Azure Backup Server |
| 🔐 Security | Soft delete, immutable vaults, MFA for critical ops |
| 📈 Reports | Backup health and usage |

---

<a name="sec-25-4"></a>
## 25.4 🔄 Azure Backup vs AWS Backup (Know It From AWS)

| 🟠 AWS Backup | 🔵 Azure Backup |
| --- | --- |
| Backup Vault | **Recovery Services Vault** / Backup Vault |
| Backup Plan | **Backup Policy** |
| Recovery Point | Recovery Point |
| EBS snapshots | VM / Disk snapshots + vault copy |
| Vault Lock | **Immutable vault** |
| Cross-region copy | Cross Region Restore (GRS vault) |
| AWS Elastic Disaster Recovery | **Azure Site Recovery** |
| RDS automated backups | Built into Azure SQL (no vault needed) |

### ⚡ Key Differences

- 🏦 The vault must be in the **same region** as the VM it protects.
- 🔁 **Backup (restore data)** and **Site Recovery (failover)** are two separate services.

#### 🧠 Easy Memory

> **Backup Plan = Backup Policy, DR = Site Recovery**

---

<a name="sec-25-5"></a>
## 25.5 🏦 Vault Types

| Vault | Used For |
| --- | --- |
| **Recovery Services Vault** | VMs, SQL / SAP in VMs, Azure Files, on-premises (MARS / MABS), Site Recovery |
| **Backup Vault** | Newer workloads: Disks, Blobs, PostgreSQL, AKS and more |

> 🧠 A vault must be in the **same region** as the resource it protects (VMs).

### 🔹 Vault Storage Redundancy

| Option | Meaning |
| --- | --- |
| **LRS** | Copies in one data center |
| **ZRS** | Across availability zones |
| **GRS** | Copy in the paired region (default for new Recovery Services vaults) |
| **GRS + Cross Region Restore** | Restore in the paired region during a regional outage |

> ⚠ Set the redundancy **before** the first backup is configured.

---

<a name="sec-25-6"></a>
## 25.6 📅 Backup Policy

A **policy** says **when** to back up and **how long** to keep it.

| Part | Example |
| --- | --- |
| 🕒 **Schedule** | Daily at 2:00 AM |
| 🗓️ **Daily retention** | Keep 30 days |
| 🗓️ **Weekly retention** | Keep 12 weeks |
| 🗓️ **Monthly retention** | Keep 12 months |
| 🗓️ **Yearly retention** | Keep 5 years |

```text
Daily recovery points (30)  →  Weekly (12)  →  Monthly (12)  →  Yearly (5)
```

> 🧠 **GFS** idea (Grandfather-Father-Son): keep many recent backups and fewer older ones.

---

<a name="sec-25-7"></a>
## 25.7 ⚙️ Backing Up a VM (CLI)

```bash
# Create the vault
az backup vault create -g my-rg -n my-vault -l centralindia

# Enable backup for a VM (default policy)
az backup protection enable-for-vm -g my-rg --vault-name my-vault \
  --vm web-vm --policy-name DefaultPolicy

# Run a backup now
az backup protection backup-now -g my-rg --vault-name my-vault \
  --container-name web-vm --item-name web-vm \
  --backup-management-type AzureIaasVM --retain-until 30-12-2026

# List jobs and recovery points
az backup job list -g my-rg --vault-name my-vault -o table
az backup recoverypoint list -g my-rg --vault-name my-vault \
  --container-name web-vm --item-name web-vm \
  --backup-management-type AzureIaasVM -o table
```

> 💡 Container and item names for VMs can differ (`iaasvmcontainerv2;rg;vm`); check `az backup item list` for exact names.

---

<a name="sec-25-8"></a>
## 25.8 ♻️ Restore Options

| Restore Type | Meaning |
| --- | --- |
| 💽 **Restore disks** | Create disks from a recovery point, then build a VM |
| 🖥️ **Create new VM** | Restore as a new VM |
| 🔁 **Replace existing** | Replace disks of the current VM |
| 📄 **File recovery** | Mount the recovery point and copy individual files |
| 🌍 **Cross-region restore** | Restore in the paired region |

```bash
az backup restore restore-disks -g my-rg --vault-name my-vault \
  --container-name web-vm --item-name web-vm \
  --rp-name <recovery-point-name> --storage-account mystorage12345
```

---

<a name="sec-25-9"></a>
## 25.9 ⚡ Instant Restore and Snapshots

For VMs, Azure Backup first takes a **snapshot** and keeps it for a few days (**instant restore**), then transfers data to the **vault**.

```text
🖥️ VM → 📸 Snapshot (kept 1–5 days: fast restore) → 🏦 Vault (long-term)
```

---

<a name="sec-25-10"></a>
## 25.10 🔐 Security Features

| Feature | Meaning |
| --- | --- |
| 🧹 **Soft delete** | Deleted backups stay recoverable for 14 days (extendable) |
| 🔒 **Immutable vault** | Recovery points cannot be deleted or changed early |
| 🔑 **Multi-user authorization (MUA)** | Critical actions need a second approval |
| 🔐 **Encryption** | Data encrypted at rest (platform keys or customer-managed keys) |
| 🪪 **RBAC** | Roles such as Backup Contributor, Backup Operator, Backup Reader |

---

<a name="sec-25-11"></a>
## 25.11 🆚 Azure Backup vs Azure Site Recovery

| Point | 💾 Azure Backup | 🔁 Azure Site Recovery |
| --- | --- | --- |
| Goal | Restore data from the past | Keep services running during a disaster |
| Method | Backup points | Continuous replication to another region |
| Recovery time | Minutes to hours | Minutes (failover) |
| Use | Deletion, corruption, ransomware | Region / site outage |

> 🧠 Many companies use **both**.

---

<a name="sec-25-12"></a>
## 25.12 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| Backup job fails | VM agent / extension issue, VM is stopped or has no outbound connectivity |
| Cannot change vault redundancy | Already has protected items; set it before the first backup |
| Cannot delete vault | Backups still exist; stop protection and delete data, disable soft delete holds |
| Restore takes long | Large disks; use instant restore snapshots when possible |
| Vault in wrong region | VM backup needs vault in the same region |

---

<a name="sec-25-13"></a>
## 25.13 🏗️ Real Example: Daily Backup for Production VMs and File Share

### 🎯 Requirement

Back up **production VMs and a file share daily** and keep monthly copies for **one year**, protected against accidental deletion.

### 🏗 Architecture

```text
🖥️ VM 1  🖥️ VM 2  📁 Azure File Share
        │
        ▼ 📅 Policy: daily 2 AM, 30 days + 12 months
🏦 Recovery Services Vault (GRS, soft delete, immutable)
        │
        └──► 🚨 Azure Monitor alert on backup failure
```

### 🪜 Steps to Build It

```text
1. Create a Recovery Services vault (choose GRS)
2. Create a backup policy (daily + monthly retention)
3. Enable backup for the VMs and the file share
4. Turn on soft delete and immutability
5. Create an alert for failed backup jobs
6. Test a restore regularly
7. ✅ Data can be restored after deletion or corruption
```

### ✅ Why This Is Better

| ❌ No / Manual Backup | ✅ Azure Backup |
| --- | --- |
| Data lost on delete | Restore from recovery point |
| Manual copying | Automatic schedule |
| No ransomware protection | Immutability + soft delete |
| Untested recovery | Easy restore testing |

---

<a name="sec-25-14"></a>
## 25.14 📌 Azure Backup Quick Revision

- Azure Backup = **managed backup** for VMs, disks, files, blobs, databases and on-premises
- Stored in **Recovery Services Vault** or **Backup Vault**
- **Backup policy** = schedule + retention (daily / weekly / monthly / yearly)
- Restore: **disks, new VM, replace VM, file recovery, cross-region**
- **Soft delete, immutability, MUA, encryption** protect backups
- Vault must be in the **same region** as the VM
- **Azure Backup ≠ Site Recovery**
- Azure SQL Database has **built-in** backups

---

<a name="sec-25-15"></a>
## 25.15 🧠⚡ Azure Backup One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 💾 **Azure Backup** | Safe copy of your data |
| 🏦 **Vault** | Storage place for backups |
| 📅 **Policy** | When and how long to keep |
| 🔄 **Recovery Point** | One saved copy in time |
| 🧹 **Soft Delete** | Recycle bin for backups |
| 🔒 **Immutable** | Cannot be deleted early |
| 🔁 **Site Recovery** | Disaster failover, not backup |

---

<a name="sec-25-16"></a>
## 25.16 🗺️ Azure Backup Learning Map

```text
Azure Backup
 ├── Basics      → What, Why, Backup vs DR
 ├── Vaults      → Recovery Services, Backup Vault, Redundancy
 ├── Policy      → Schedule, Retention (GFS)
 ├── Workloads   → VM, Disk, Files, Blob, SQL in VM, On-prem
 ├── Restore     → Disks, VM, Files, Cross-region
 └── Security    → Soft Delete, Immutability, MUA, RBAC
```

---

<a name="sec-25-17"></a>
## 25.17 ⭐ Azure Backup Final Memory

```text
Back up Azure VMs automatically?           → Azure Backup (Recovery Services Vault)
Decide frequency and retention?            → Backup policy
Protect backups from ransomware deletion?  → Soft delete + Immutable vault
Keep service running in a regional outage? → Azure Site Recovery (not Backup)
```

> **Azure Backup automatically protects our data, and we can restore it after deletion, corruption or attack.**

---

<a name="part-26"></a>
# 🚀 PART 26 — Azure DevOps — CI/CD and Software Delivery

> **Azure DevOps = Plan, Build, Test and Release Software in One Place**

---

<a name="sec-26-1"></a>
## 26.1 🚀 What is Azure DevOps?

> **Azure DevOps = Complete Toolset for Planning, Coding, Building, Testing and Releasing Software**

Azure DevOps is a Microsoft service that gives teams **everything needed for the software lifecycle**: work tracking, Git repositories, CI/CD pipelines, test management and package feeds.

### 🔹 We can use Azure DevOps to:

- 📋 Plan and track work (**Boards**).
- 🌿 Store code in Git (**Repos**).
- ⚙️ Build, test and deploy automatically (**Pipelines**).
- 🧪 Manage manual and automated tests (**Test Plans**).
- 📦 Share packages (**Artifacts**).

### ⚙️ It Provides components such as:

- 📋 Azure Boards
- 🌿 Azure Repos
- ⚙️ Azure Pipelines
- 🧪 Azure Test Plans
- 📦 Azure Artifacts

to manage the complete DevOps lifecycle in one place.

#### 🏗 Azure DevOps Basic Flow

```text
📋 Boards (work item)
      │
      ▼
👩‍💻 Developer → 🌿 Repos (Git commit / PR)
                       │ trigger
                       ▼
                 ⚙️ Pipelines  (build → test → package)
                       │
        ┌──────────────┼───────────────┐
        ▼              ▼               ▼
   📦 Artifacts     📦 ACR         🚀 Deploy: App Service / AKS / VMs
```

#### 🧠 Easy Memory

> **Azure DevOps = Factory Floor for Software: Plan, Build, Test, Ship**

#### ⚠ Important

> **Azure DevOps (a DevOps platform) is different from Azure (the cloud). It can deploy to Azure, AWS or on-premises.**

> **Never store secrets in pipeline YAML. Use variable groups, Key Vault and service connections.**

---

<a name="sec-26-2"></a>
## 26.2 🤔 Why Do We Use Azure DevOps?

### ❌ Without DevOps Automation

```text
👩‍💻 Developer Builds on a Laptop
            ↓
📤 Copies Files to Servers Manually
            ↓
🐞 Mistakes, Different Versions, Slow Releases
```

### ✅ With Azure DevOps

```text
🌿 Code Pushed to Repo
 ↓
⚙️ Pipeline Builds and Tests Automatically
 ↓
✅ Approvals + Automatic Deployment
 ↓
🚀 Fast, Repeatable Releases
```

#### ⭐ Main Reasons

- 🔁 Automated CI/CD
- 📋 Work tracking linked to code and builds
- 🌿 Git repositories with pull requests and branch policies
- 🔌 Works with GitHub, any language and any cloud
- 🧩 Large extension marketplace
- 🔐 Enterprise security and Entra ID sign-in

---

<a name="sec-26-3"></a>
## 26.3 🧰 What Does Azure DevOps Provide?

| 🧰 Service | 💡 Use |
| --- | --- |
| 📋 **Boards** | Work items, Kanban, sprints, backlogs |
| 🌿 **Repos** | Private Git repositories, pull requests, branch policies |
| ⚙️ **Pipelines** | CI/CD with YAML pipelines |
| 🧪 **Test Plans** | Manual and exploratory testing |
| 📦 **Artifacts** | NuGet, npm, Maven, Python, Universal packages |

---

<a name="sec-26-4"></a>
## 26.4 🔄 Azure DevOps vs AWS Developer Tools (Know It From AWS)

| 🟠 AWS | 🔵 Azure DevOps |
| --- | --- |
| CodeCommit | **Repos** (Git) |
| CodeBuild + CodePipeline + CodeDeploy | **Pipelines** (YAML, stages, jobs, steps) |
| CodeArtifact | **Artifacts** |
| (Jira / third party) | **Boards** |
| (third party) | **Test Plans** |
| IAM role for pipeline | **Service connection** |
| CodePipeline manual approval | **Environment approvals and checks** |
| buildspec.yml | `azure-pipelines.yml` |

### ⚡ Key Differences

- 🧩 Azure DevOps is **one product** with Boards, Repos, Pipelines, Test Plans and Artifacts.
- ☁️ It is **not limited to Azure**; it can deploy to AWS too.
- 🐙 GitHub Actions is the other popular choice in the Microsoft ecosystem.

#### 🧠 Easy Memory

> **CodePipeline + CodeBuild + CodeDeploy = Azure Pipelines**

---

<a name="sec-26-5"></a>
## 26.5 🏢 Organization → Project

```text
🏢 Organization (dev.azure.com/mycompany)
   └── 📁 Project (e.g. "ShopApp")
         ├── 📋 Boards
         ├── 🌿 Repos
         ├── ⚙️ Pipelines
         ├── 🧪 Test Plans
         └── 📦 Artifacts
```

- 🏢 **Organization** = top-level account, billing, users.
- 📁 **Project** = container for one product or team.

---

<a name="sec-26-6"></a>
## 26.6 ⚙️ Azure Pipelines: Key Concepts

| Term | Meaning |
| --- | --- |
| 📜 **Pipeline** | Automated process defined in `azure-pipelines.yml` |
| 🔔 **Trigger** | Starts the pipeline (push, PR, schedule) |
| 🏭 **Stage** | Big part (Build, Test, Deploy) |
| 🧱 **Job** | Group of steps that run on one agent |
| 🪜 **Step / Task** | One action (script, Docker build, deploy) |
| 🤖 **Agent / Pool** | Machine that runs the job |
| 🔌 **Service Connection** | Secure link to Azure, ACR, GitHub, Kubernetes |
| 🌍 **Environment** | Deployment target with approvals and checks |
| 🔤 **Variable / Variable Group** | Values and secrets used by pipelines |

```text
Pipeline → Stages → Jobs → Steps (Tasks / Scripts)
```

---

<a name="sec-26-7"></a>
## 26.7 🤖 Agents

| Type | Meaning |
| --- | --- |
| ☁️ **Microsoft-hosted** | Fresh VM per job (`ubuntu-latest`, `windows-latest`), no maintenance |
| 🏠 **Self-hosted** | Your own VM or machine; custom tools, private network access |

```yaml
pool:
  vmImage: ubuntu-latest      # Microsoft-hosted
# or
pool:
  name: MyPrivatePool         # Self-hosted
```

> 💡 New organizations may need to **request free parallelism** (parallel jobs) before running pipelines on Microsoft-hosted agents.

---

<a name="sec-26-8"></a>
## 26.8 📜 YAML Pipeline Example (Build and Test)

```yaml
trigger:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

variables:
  buildConfiguration: Release

steps:
  - checkout: self

  - script: |
      mvn clean package
    displayName: Build with Maven

  - task: PublishTestResults@2
    inputs:
      testResultsFormat: JUnit
      testResultsFiles: '**/surefire-reports/*.xml'

  - task: PublishBuildArtifacts@1
    inputs:
      PathtoPublish: target
      ArtifactName: drop
```

---

<a name="sec-26-9"></a>
## 26.9 🚢 Multi-Stage Pipeline: Build → Push to ACR → Deploy

```yaml
trigger:
  - main

variables:
  imageRepo: myapp
  acrName: myregistry12345.azurecr.io
  tag: $(Build.BuildId)

stages:
  - stage: Build
    jobs:
      - job: BuildAndPush
        pool:
          vmImage: ubuntu-latest
        steps:
          - task: Docker@2
            inputs:
              containerRegistry: acr-service-connection
              repository: $(imageRepo)
              command: buildAndPush
              Dockerfile: Dockerfile
              tags: $(tag)

  - stage: Deploy
    dependsOn: Build
    jobs:
      - deployment: DeployToAKS
        environment: production        # approvals configured on the environment
        pool:
          vmImage: ubuntu-latest
        strategy:
          runOnce:
            deploy:
              steps:
                - task: KubernetesManifest@1
                  inputs:
                    action: deploy
                    connectionType: kubernetesServiceConnection
                    kubernetesServiceConnection: aks-service-connection
                    manifests: k8s/deployment.yaml
                    containers: $(acrName)/$(imageRepo):$(tag)
```

| Part | Purpose |
| --- | --- |
| `containerRegistry` / `kubernetesServiceConnection` | Names of **service connections** created in Project Settings |
| `environment: production` | Adds **approvals and checks** before deploy |
| `dependsOn` | Order of stages |

---

<a name="sec-26-10"></a>
## 26.10 🔌 Service Connections and 🔐 Secrets

- 🔌 **Service connection** = secure link to Azure subscription, ACR, AKS, GitHub, Docker Hub. Prefer **workload identity federation** (no stored secrets) for Azure.
- 🔑 **Variable groups** can link to **Azure Key Vault**.
- 🔒 Mark variables as **secret** so they are masked in logs.

```yaml
variables:
  - group: prod-secrets        # variable group linked to Key Vault
```

---

<a name="sec-26-11"></a>
## 26.11 🌿 Azure Repos and 📋 Boards

### 🌿 Repos

- Git repositories with **pull requests** and **branch policies** (required reviewers, build validation).
- Typical flow: `feature branch → PR → review + build → merge to main`.

```bash
git clone https://dev.azure.com/myorg/ShopApp/_git/shop-web
git checkout -b feature/login
git push -u origin feature/login      # then create a Pull Request
```

### 📋 Boards

- **Work items**: Epic → Feature → User Story → Task / Bug.
- Views: **Backlog, Sprint board, Kanban**.
- Link commits and PRs to work items with `#123`.

---

<a name="sec-26-12"></a>
## 26.12 📦 Azure Artifacts and 🧪 Test Plans

| Service | Details |
| --- | --- |
| 📦 **Artifacts** | Private package feeds for NuGet, npm, Maven, Python, Universal packages |
| 🧪 **Test Plans** | Manual test cases, exploratory testing, test results linked to builds |

---

<a name="sec-26-13"></a>
## 26.13 🆚 Azure DevOps vs GitHub Actions

| Point | 🚀 Azure DevOps | 🐙 GitHub Actions |
| --- | --- | --- |
| Pipeline file | `azure-pipelines.yml` | `.github/workflows/*.yml` |
| Strength | All-in-one (Boards, Repos, Pipelines, Test Plans) | Tight GitHub integration, huge action marketplace |
| Environments / approvals | Built-in | Built-in |
| Best For | Enterprises, Microsoft ecosystem | Open source, GitHub-centric teams |

> 🧠 Azure Pipelines can also build code that lives in GitHub.

---

<a name="sec-26-14"></a>
## 26.14 🧯 Troubleshooting

| Problem | Reason / Fix |
| --- | --- |
| "No hosted parallelism has been purchased or granted" | Request free parallelism or use a self-hosted agent |
| YAML error | Check indentation (spaces only) and task names |
| Cannot push to ACR / deploy to AKS | Service connection missing or has wrong permissions |
| Pipeline not triggering | Wrong branch filter / trigger settings / path filters |
| Secret appears as `***` | Normal; secret values are masked |
| Deployment waits forever | Approval pending on the environment |

---

<a name="sec-26-15"></a>
## 26.15 🏗️ Real Example: CI/CD from Commit to AKS

### 🎯 Requirement

On every merge to `main`, **build, test, create a container image and deploy to AKS** after approval.

### 🏗 Architecture

```text
👩‍💻 PR merged to main
        │
        ▼
⚙️ Azure Pipelines
  ├─ 🏭 Build: mvn package + tests
  ├─ 🐳 Docker build + push → 📦 ACR (myapp:123)
  └─ 🏭 Deploy: ✅ approval → ☸️ AKS (kubectl apply)
        │
        ▼
📊 Azure Monitor / App Insights (feedback)
```

### 🪜 Steps to Build It

```text
1. Create the project and import / push the code to Azure Repos (or GitHub)
2. Add branch policy: PR + build validation on main
3. Create service connections for ACR and AKS
4. Create azure-pipelines.yml with Build and Deploy stages
5. Add the "production" environment with an approver
6. Merge a PR → pipeline runs
7. ✅ New version reaches AKS automatically after approval
```

### ✅ Why This Is Better

| ❌ Manual Release | ✅ Azure DevOps CI/CD |
| --- | --- |
| Manual builds and copy | Fully automated |
| Inconsistent versions | Same image every time |
| No approvals | Environment approvals |
| No traceability | Work item → commit → build → release |

---

<a name="sec-26-16"></a>
## 26.16 📌 Azure DevOps Quick Revision

- Azure DevOps = **Boards, Repos, Pipelines, Test Plans, Artifacts**
- Hierarchy: **Organization → Project**
- Pipelines: **Stages → Jobs → Steps**, defined in **`azure-pipelines.yml`**
- Agents: **Microsoft-hosted** or **self-hosted**
- **Service connections** link to Azure, ACR, AKS, GitHub
- **Environments** give **approvals and checks**
- Secrets: **variable groups / Key Vault**, masked in logs
- Works with **any cloud** and with **GitHub** code

---

<a name="sec-26-17"></a>
## 26.17 🧠⚡ Azure DevOps One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🚀 **Azure DevOps** | One platform for the whole software lifecycle |
| 📋 **Boards** | Plan the work |
| 🌿 **Repos** | Store the code |
| ⚙️ **Pipelines** | Build and deploy automatically |
| 🔌 **Service Connection** | Safe link to Azure / registries |
| 🌍 **Environment** | Deployment target with approvals |
| 📦 **Artifacts** | Package storage |

---

<a name="sec-26-18"></a>
## 26.18 🗺️ Azure DevOps Learning Map

```text
Azure DevOps
 ├── Basics      → Organization, Project
 ├── Plan        → Boards, Work Items, Sprints
 ├── Code        → Repos, Pull Requests, Branch Policies
 ├── Build       → Pipelines, YAML, Agents, Tasks
 ├── Release     → Stages, Environments, Approvals, Service Connections
 └── Share       → Artifacts, Test Plans, Extensions
```

---

<a name="sec-26-19"></a>
## 26.19 ⭐ Azure DevOps Final Memory

```text
Automate build and deployment?             → Azure Pipelines (YAML)
Where is the code stored?                  → Azure Repos (or GitHub)
Track tasks and bugs?                      → Azure Boards
Approval before production deploy?         → Environment checks
Connect pipeline to Azure / ACR / AKS?     → Service connection
```

> **Azure DevOps helps teams plan, build, test and release software automatically in one platform.**

---

<a name="part-27"></a>
# 🧩 PART 27 — Putting It All Together — A Complete Azure Application

> **Identity, Network, Compute, Data, Security and Operations Working as One**

---

<a name="sec-27-1"></a>
## 27.1 🧩 The Big Picture: How Azure Services Work Together

A real application uses **many Azure services together**. Each service has one clear job.

```text
👥 Users
   │
   ▼
🧭 Azure DNS  ──► 🌐 Application Gateway (WAF, HTTPS)
                         │
                         ▼
        ┌────────── 🌐 Virtual Network ──────────┐
        │  🧩 web-subnet : 🌐 App Service / 🖥️ VMSS / ☸️ AKS │
        │  🧩 data-subnet: 🔌 Private Endpoints              │
        │  🛡️ NSGs   🚪 NAT Gateway   🔥 Azure Firewall      │
        └────────┬───────────────┬───────────────┬──────────┘
                 ▼               ▼               ▼
          🗄️ Azure SQL     🪣 Storage /     🔐 Key Vault
          (private)         📁 Files         (secrets)
                 ▲
🔑 Entra ID (identity, managed identities, RBAC)
⚙️ ARM / Bicep (deploys everything)
🚀 Azure DevOps (CI/CD)  →  📦 ACR  →  ☸️ AKS / App Service
📊 Azure Monitor (logs, alerts)    💾 Azure Backup (protection)
🔌 VPN Gateway (office ↔ Azure)
```

#### 🧠 Easy Memory

> **Identity decides WHO, Network decides WHERE, Compute does the WORK, Storage and Database keep the DATA, Monitor and Backup keep it SAFE.**

---

<a name="sec-27-2"></a>
## 27.2 🗂️ Which Service Do I Use For What?

| 🎯 I Need To... | ✅ Use This |
| --- | --- |
| Manage users, sign-in and MFA | 🔑 Microsoft Entra ID |
| Deploy infrastructure from code | ⚙️ Azure Resource Manager (Bicep / ARM) |
| Create a private network | 🌐 Virtual Network |
| Allow / deny ports | 🛡️ Network Security Group |
| Give private subnets outbound internet | 🚪 NAT Gateway |
| Run a full-control server | 🖥️ Virtual Machines |
| Auto-scale many identical servers | 📈 VM Scale Sets |
| Store files, images, backups | 🪣 Storage Account (Blob) |
| Shared folder for servers | 📁 Azure Files |
| Managed relational database | 🗄️ Azure SQL Database |
| Spread TCP / UDP traffic | ⚖️ Load Balancer |
| Route HTTP by URL + WAF | 🌐 Application Gateway |
| Host my domain's DNS | 🧭 Azure DNS |
| Central network firewall | 🔥 Azure Firewall |
| Connect office to Azure | 🔌 VPN Gateway |
| Reach PaaS over private IPs | 🔗 Private Link |
| Store passwords, keys, certificates | 🔐 Key Vault |
| Host a web app without servers | 🌐 App Service |
| Run event-driven code | ⚡ Azure Functions |
| Store Docker images | 📦 Container Registry |
| Run containers at scale | ☸️ Kubernetes Service |
| Metrics, logs, alerts | 📊 Azure Monitor |
| Back up data | 💾 Azure Backup |
| CI/CD pipelines | 🚀 Azure DevOps |

---

<a name="sec-27-3"></a>
## 27.3 🔄 The Same Project on AWS vs Azure

| 🎯 Job | 🟠 On AWS | 🔵 On Azure |
| --- | --- | --- |
| Identity | IAM users / roles | Entra ID + RBAC + Managed Identity |
| Infrastructure as Code | CloudFormation | ARM / Bicep |
| Network | VPC, subnets, SG, NACL, IGW, NAT GW | VNet, subnets, NSG, NAT Gateway |
| Entry point | Route 53 → ALB + WAF | Azure DNS → Application Gateway + WAF |
| Compute | EC2 + Auto Scaling / Beanstalk / EKS | VMSS / App Service / AKS |
| Database | RDS in private subnet | Azure SQL + Private Endpoint |
| Object storage | S3 + VPC endpoint | Storage Account + Private Endpoint |
| Secrets | Secrets Manager | Key Vault |
| Registry | ECR | ACR |
| CI/CD | CodePipeline / CodeBuild | Azure DevOps Pipelines |
| Monitoring | CloudWatch, CloudTrail | Azure Monitor, Activity Log |
| Backup | AWS Backup | Azure Backup |

#### 🧠 Easy Memory

> **Same architecture, different names: map each AWS box to its Azure box.**

---

<a name="sec-27-4"></a>
## 27.4 🏗️ Project: Secure Three-Tier Web Application

### 🎯 Requirement

Deploy a **web application** that is:

- 🔒 **Secure** (HTTPS, private database, no secrets in code)
- 📈 **Scalable** and highly available
- 🔁 **Automatically deployed**
- 📊 **Monitored** and **backed up**

### 🏗 Architecture

```text
              👥 Users
                 │ https://www.shop.com
                 ▼
            🧭 Azure DNS
                 ▼
     🌐 Application Gateway (WAF_v2, certificate from Key Vault)
                 ▼
┌────────────────────────── 🌐 VNet 10.0.0.0/16 ─────────────────────────────┐
│ 🧩 appgw-subnet                                                            │
│ 🧩 app-subnet  : 🌐 App Service (VNet integration) or ☸️ AKS / 🖥️ VMSS     │
│                  🛡️ NSG • 🚪 NAT Gateway (outbound)                         │
│ 🧩 pe-subnet   : 🔌 Private Endpoints → 🗄️ SQL • 🪣 Storage • 🔐 Key Vault   │
└────────────────────────────────────────────────────────────────────────────┘
 🔑 Managed Identity • 🛡️ RBAC • ⚙️ Bicep • 📊 Monitor • 💾 Backup
 🚀 Azure DevOps Pipeline → 📦 ACR → deploy
```

### 🪜 Steps to Build It

```text
1. 🔑 Entra ID: create groups (Developers, Admins); assign RBAC on the resource group
2. ⚙️ ARM / Bicep: create resource groups and deploy infrastructure from code
3. 🌐 VNet: create VNet with app-subnet, pe-subnet and appgw-subnet
4. 🛡️ NSG: allow only needed traffic between subnets
5. 🚪 NAT Gateway: attach to app-subnet for outbound access
6. 🗄️ Azure SQL: create database; add Private Endpoint; disable public access
7. 🪣 Storage Account: create for uploads; Private Endpoint; lifecycle policy
8. 🔐 Key Vault: store secrets; give the app's managed identity "Secrets User"
9. 🌐 App Service (or ☸️ AKS): deploy the app, VNet integration, Key Vault references
10. 🌐 Application Gateway + WAF: HTTPS entry point to the app
11. 🧭 Azure DNS: point www.shop.com to the gateway
12. 📦 ACR + 🚀 Azure DevOps: pipeline builds image, pushes to ACR, deploys with approval
13. 📊 Azure Monitor: Application Insights, diagnostic settings, alerts
14. 💾 Azure Backup: protect VMs / file shares; verify restore
15. ✅ Secure, scalable, monitored and automated application is live
```

---

<a name="sec-27-5"></a>
## 27.5 🌍 Request Journey (Step by Step)

```text
1. 👤 User opens https://www.shop.com
2. 🧭 Azure DNS returns the Application Gateway's public IP
3. 🌐 Application Gateway (WAF) checks the request and terminates TLS
4. 🛡️ NSG allows traffic from the gateway subnet to the app subnet
5. 🌐 App receives the request (managed identity signs in to Azure)
6. 🔐 App reads the DB password from Key Vault (via private endpoint)
7. 🗄️ App queries Azure SQL (via private endpoint, no internet)
8. 🪣 App reads / writes images in Storage (via private endpoint)
9. 📊 Logs and metrics go to Azure Monitor
10. 👤 User receives the response
```

---

<a name="sec-27-6"></a>
## 27.6 🔐 Security Layers (Defense in Depth)

| 🧱 Layer | 🛡️ Azure Service |
| --- | --- |
| Identity | Entra ID, MFA, Conditional Access, RBAC, Managed Identity |
| Perimeter | Application Gateway WAF, Azure Firewall |
| Network | VNet, NSG, Private Link, NAT Gateway |
| Compute | Patched VMs, Bastion, App Service, AKS policies |
| Data | Key Vault, encryption at rest, SQL security features |
| Operations | Azure Monitor, Defender for Cloud, Azure Policy |
| Recovery | Azure Backup, soft delete, geo-redundancy |

---

<a name="sec-27-7"></a>
## 27.7 📈 Scaling and High Availability Choices

| 🎯 Goal | ✅ How |
| --- | --- |
| Survive a data center failure | Availability Zones, ZRS storage, zone-redundant SQL |
| Survive a region failure | Geo-replication, failover groups, GRS / GZRS, Site Recovery |
| Handle traffic peaks | VMSS autoscale, App Service autoscale, AKS HPA + cluster autoscaler |
| Fast global users | Front Door / CDN with Application Gateway or App Service |
| Zero-downtime release | App Service slots, AKS rolling update |

---

<a name="sec-27-8"></a>
## 27.8 🆚 Choosing a Compute Service

| Need | Best Choice |
| --- | --- |
| Full OS control, lift-and-shift | 🖥️ Virtual Machines (+ VMSS) |
| Web app / API, no servers | 🌐 App Service |
| Small event-driven code | ⚡ Azure Functions |
| Many microservices, containers | ☸️ AKS |

```text
More Control, More Work  ◄─────────────────────────────►  Less Work, Less Control
 Virtual Machines → AKS → App Service → Azure Functions
```

---

<a name="sec-27-9"></a>
## 27.9 💰 Cost Control Checklist

- 🗑️ Delete unused resource groups, disks, public IPs
- 💤 **Deallocate** dev / test VMs; use auto-shutdown
- 📏 Right-size VMs, databases and App Service plans
- 💤 Use **serverless SQL** and **Functions** for spiky workloads
- 🧊 Use **lifecycle policies** and cheaper storage tiers
- 🎟️ Use **Reservations / Savings Plans** for steady workloads
- 📊 Set **Cost Management budgets and alerts**; use **tags**

---

<a name="sec-27-10"></a>
## 27.10 🧯 Common Problems Across Services

| Problem | First Place to Check |
| --- | --- |
| Cannot reach a resource | NSG, route table, firewall, Private DNS |
| `AuthorizationFailed` | Azure RBAC role at the right scope |
| Private endpoint not working | Private DNS zone linked to the VNet |
| App cannot read secrets | Managed identity + Key Vault RBAC |
| Pipeline cannot deploy | Service connection permissions |
| Surprise bill | Running VMs, unused disks / IPs, high log ingestion |

---

<a name="sec-27-11"></a>
## 27.11 📌 Putting It All Together: Quick Revision

- **Entra ID** = who, **RBAC** = what they can do, **Managed Identity** = password-free apps
- **ARM / Bicep** deploys infrastructure as code
- **VNet + NSG + NAT Gateway** build the secure network; **Private Link** keeps PaaS private
- **VMs / VMSS / App Service / Functions / AKS** run the application
- **Storage / Files / SQL** keep data; **Key Vault** keeps secrets
- **Application Gateway / Load Balancer / DNS / Firewall / VPN** control traffic
- **Azure DevOps + ACR** automate releases
- **Monitor + Backup** keep the system observable and recoverable

---

<a name="sec-27-12"></a>
## 27.12 🧠⚡ Putting It All Together: One-Line Memory

| Topic | Easy Memory |
| --- | --- |
| 🔑 **Identity** | Who are you? |
| 🌐 **Network** | Where can you go? |
| 🖥️ **Compute** | Who does the work? |
| 🗄️ **Data** | Where is the data kept? |
| 🔐 **Secrets** | Where are the keys kept? |
| 📊 **Monitor** | Is everything healthy? |
| 💾 **Backup** | Can we recover? |
| 🚀 **DevOps** | How do we release safely? |

---

<a name="sec-27-13"></a>
## 27.13 🗺️ Putting It All Together: Learning Map

```text
Azure Application
 ├── Foundation  → Entra ID, ARM, VNet, NSG, NAT Gateway
 ├── Compute     → VMs, VMSS, App Service, Functions, AKS
 ├── Data        → Storage, Files, SQL
 ├── Traffic     → Load Balancer, App Gateway, DNS, Firewall, VPN, Private Link
 ├── Security    → Key Vault, RBAC, Managed Identity
 └── Operations  → Monitor, Backup, Azure DevOps, ACR
```

---

<a name="sec-27-14"></a>
## 27.14 ⭐ Putting It All Together: Final Memory

```text
Who can access?                    → Entra ID + RBAC
Where do resources live?           → VNet / Subnets protected by NSG
How do users reach the app?        → DNS → Application Gateway → App
How do we keep data private?       → Private Endpoint + Key Vault
How do we release safely?          → Azure DevOps → ACR → deploy
How do we stay safe and healthy?   → Monitor + Backup
```

> **Azure services work best together: identity, network, compute, data, security, operations and automation, each doing its own job.**

---

<a name="complete-quick-revision"></a>

# 📌🧠 Complete Azure Quick Revision

| 🏷️ Group | 🧰 Service | 📌 Remember |
| --- | --- | --- |
| 🔄 Bridge | **AWS → Azure** | Account → Subscription; IAM → Entra ID + RBAC; VPC → VNet; SG / NACL → NSG; Stop → Deallocate |
| 🔑 Identity | **Entra ID** | Who you are; RBAC = what you can do; Managed Identity = password-free apps |
| 🛠️ Management | **ARM** | Deploy with templates / Bicep; Resource Groups, Tags, Locks, Policy |
| 🌐 Network | **VNet** | Private network; subnets; peering is not transitive |
| 🌐 Network | **NSG** | Stateful rules; lowest priority number wins; default deny inbound |
| 🌐 Network | **NAT Gateway** | Outbound-only; static public IPs; SNAT ports |
| 🖥️ Compute | **Virtual Machines** | IaaS; Deallocate to stop billing; Bastion / JIT for access |
| 🖥️ Compute | **VM Scale Sets** | Identical VMs; autoscale; Flexible mode; zones |
| 🪣 Storage | **Storage Account** | Blob / Files / Queue / Table; LRS-ZRS-GRS-GZRS; Hot-Cool-Cold-Archive |
| 📁 Storage | **Azure Files** | SMB / NFS shares; port 445; File Sync |
| 🗄️ Database | **SQL Database** | Managed SQL; Single / Elastic Pool / MI; vCore; PITR backups |
| 🚦 Traffic | **Load Balancer** | Layer 4; Standard SKU; probes and rules |
| 🚦 Traffic | **Application Gateway** | Layer 7; path routing; WAF; dedicated subnet |
| 🚦 Traffic | **DNS** | Zones, records, alias; private zones for Private Link |
| 🚦 Traffic | **Firewall** | DNAT → Network → Application rules; UDR 0.0.0.0/0 |
| 🚦 Traffic | **VPN Gateway** | S2S / P2S / VNet-to-VNet; GatewaySubnet |
| 🚦 Traffic | **Private Link** | Private Endpoint + Private DNS zone; disable public access |
| 🔐 Security | **Key Vault** | Secrets, Keys, Certificates; RBAC; soft delete |
| 🌍 Apps | **App Service** | PaaS web hosting; Plan; slots; app settings |
| ⚡ Apps | **Functions** | Serverless; triggers and bindings; Durable Functions |
| 🐳 Containers | **ACR** | Private registry; AcrPull / AcrPush; ACR Tasks |
| ☸️ Containers | **AKS** | Managed Kubernetes; node pools; HPA + cluster autoscaler |
| 📊 Operations | **Monitor** | Metrics, Logs (KQL), Alerts, Application Insights |
| 💾 Operations | **Backup** | Vault + policy; soft delete; not the same as Site Recovery |
| 🚀 DevOps | **Azure DevOps** | Boards, Repos, Pipelines, Test Plans, Artifacts |

---

<a name="complete-one-line-memory"></a>

# 🧠⚡ Complete Azure One-Line Memory

| Service | Easy Memory |
| --- | --- |
| 🔑 **Entra ID** | Microsoft cloud ID card office |
| ⚙️ **ARM** | Manager behind every Azure request |
| 🌐 **VNet** | Your private network in Azure |
| 🛡️ **NSG** | Rule list that guards subnets and NICs |
| 🚪 **NAT Gateway** | Outbound door for a subnet |
| 🖥️ **Virtual Machine** | Rented computer in the cloud |
| 📈 **VMSS** | Photocopy machine for VMs |
| 🪣 **Storage Account** | Big cupboard with Blob, File, Queue and Table drawers |
| 📁 **Azure Files** | Shared network drive in the cloud |
| 🗄️ **SQL Database** | SQL Server without the server work |
| ⚖️ **Load Balancer** | Traffic police for TCP / UDP |
| 🛣️ **Application Gateway** | Smart receptionist for web traffic |
| 🧭 **DNS** | Phone book of the internet |
| 🔥 **Firewall** | Central security guard |
| 🔌 **VPN Gateway** | Secret tunnel to Azure |
| 🔗 **Private Link** | Private door to Azure services |
| 🔐 **Key Vault** | Bank locker for secrets |
| 🌍 **App Service** | Ready kitchen: bring your recipe (code) |
| ⚡ **Functions** | Code that wakes up on events |
| 📦 **ACR** | Warehouse for Docker images |
| ☸️ **AKS** | Kubernetes managed by Azure |
| 📊 **Monitor** | Health check center |
| 💾 **Backup** | Automatic photo album of your data |
| 🚀 **Azure DevOps** | Factory floor for software |

---

<a name="complete-learning-map"></a>

# 🗺️ Complete Azure Learning Map

```text
                               ☁️ Microsoft Azure
                                       │
   ┌──────────┬──────────┬─────────────┼────────────┬───────────┬──────────┐
   ▼          ▼          ▼             ▼            ▼           ▼          ▼
IDENTITY   NETWORK    COMPUTE     STORAGE / DB   TRAFFIC    APPS /     OPERATIONS
   │          │          │             │            │       CONTAINERS      │
   ├ Entra ID ├ VNet     ├ VMs         ├ Storage    ├ Load    ├ App Service ├ Monitor
   ├ RBAC     ├ NSG      └ VMSS        ├ Files      │ Balancer├ Functions   ├ Backup
   └ Key Vault└ NAT GW                 └ SQL DB     ├ App GW  ├ ACR         └ Azure DevOps
                                                    ├ DNS     └ AKS
                                                    ├ Firewall
                                                    ├ VPN Gateway
                                                    └ Private Link
          ⚙️ ARM / Bicep deploys all of them
```

### 🪜 Suggested Learning Order (Same as the Order of These Notes)

```text
 1. AWS → AZURE BRIDGE  →  Learn Azure Using Your AWS Knowledge
 2. AZURE BASICS  →  Cloud and Azure Introduction
 3. Microsoft Entra ID  →  Identity and Access Management
 4. Azure Resource Manager  →  Deployment and Management Layer
 5. Azure Virtual Network  →  Your Private Network in Azure
 6. Network Security Group (NSG)  →  Network Traffic Rules
 7. Azure NAT Gateway  →  Outbound Internet Access
 8. Azure Virtual Machines  →  Virtual Servers (IaaS)
 9. Virtual Machine Scale Sets  →  Auto-Scaling Groups of VMs
10. Azure Storage Account  →  Blob, File, Queue and Table Storage
11. Azure Files  →  Managed File Shares
12. Azure SQL Database  →  Managed Relational Database
13. Azure Load Balancer  →  Layer 4 Traffic Distribution
14. Azure Application Gateway  →  Layer 7 Load Balancer and WAF
15. Azure DNS  →  Domain Name Hosting
16. Azure Firewall  →  Managed Network Firewall
17. Azure VPN Gateway  →  Secure Hybrid Connectivity
18. Azure Private Link  →  Private Access to Azure Services
19. Azure Key Vault  →  Secrets, Keys and Certificates
20. Azure App Service  →  Web App and API Hosting
21. Azure Functions  →  Serverless Compute
22. Azure Container Registry  →  Private Container Image Registry
23. Azure Kubernetes Service  →  Managed Kubernetes
24. Azure Monitor  →  Metrics, Logs and Alerts
25. Azure Backup  →  Data Protection and Restore
26. Azure DevOps  →  CI/CD and Software Delivery
27. Putting It All Together  →  A Complete Azure Application

```

---

<a name="complete-final-memory"></a>

# ⭐ Complete Azure Final Memory

```text
Azure
 │
 ├── Who can sign in and what can they do?            → Entra ID + RBAC
 ├── How to deploy infrastructure as code?            → ARM / Bicep
 ├── Where do resources live and how do they talk?    → VNet + NSG (+ NAT Gateway)
 ├── How to run servers?                              → Virtual Machines / VMSS
 ├── How to store files and objects?                  → Storage Account / Azure Files
 ├── How to run a managed SQL database?               → Azure SQL Database
 ├── How to spread and protect traffic?               → Load Balancer / Application Gateway / Firewall
 ├── How to name and connect networks privately?      → DNS / VPN Gateway / Private Link
 ├── Where to keep secrets?                           → Key Vault
 ├── How to host apps without servers?                → App Service / Functions
 ├── How to run containers?                           → ACR + AKS
 ├── How to watch and recover?                        → Monitor + Backup
 └── How to release automatically?                    → Azure DevOps
```

---

<p align="center">

## ☁️ Azure — Identity → Network → Compute → Data → Secure → Automate → Monitor

**Learn → Practice → Build → Automate → Monitor**

</p>
