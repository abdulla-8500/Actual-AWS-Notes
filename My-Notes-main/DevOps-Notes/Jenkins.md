# 🚀 Jenkins in DevOps

<p align="center">
  <img src="https://www.jenkins.io/images/logos/jenkins/jenkins.png" width="120" alt="Jenkins Logo">
</p>

<h2 align="center">⚙️ Jenkins — CI/CD Automation in DevOps</h2>

<p align="center"><b>Build • Test • Package • Deploy • Automate</b></p>

---

## 🎯 Study Scope

This README is focused on **Jenkins itself** for DevOps learning and interviews. Docker, Kubernetes, AWS, Terraform, SonarQube, Trivy, ArgoCD, Helm, Prometheus/Grafana, etc. are studied separately.

## 📚 Table of Contents

1. [Jenkins Fundamentals](#1-jenkins-fundamentals)
2. [CI/CD with Jenkins](#2-cicd-with-jenkins)
3. [Jenkins Architecture](#3-jenkins-architecture)
4. [Jenkins Installation & Setup](#4-jenkins-installation--setup)
5. [Jenkins UI & Jobs](#5-jenkins-ui--jobs)
6. [Jenkins Plugins](#6-jenkins-plugins)
7. [Jenkins + Git / GitHub](#7-jenkins--git--github)
8. [Jenkins Triggers](#8-jenkins-triggers)
9. [Jenkins Pipeline Fundamentals](#9-jenkins-pipeline-fundamentals)
10. [Declarative Pipeline](#10-declarative-pipeline)
11. [Jenkinsfile Advanced Syntax](#11-jenkinsfile-advanced-syntax)
12. [Declarative vs Scripted Pipeline](#12-declarative-vs-scripted-pipeline)
13. [Jenkins Environment Variables](#13-jenkins-environment-variables)
14. [Jenkins Parameters](#14-jenkins-parameters)
15. [Jenkins Credentials](#15-jenkins-credentials)
16. [Jenkins + Maven](#16-jenkins--maven)
17. [Jenkins Artifacts](#17-jenkins-artifacts)
18. [Jenkins Pipeline from SCM](#18-jenkins-pipeline-from-scm)
19. [Multibranch Pipeline](#19-multibranch-pipeline)
20. [Jenkins Shared Libraries](#20-jenkins-shared-libraries)
21. [Jenkins Security](#21-jenkins-security)
22. [Jenkins Failure Handling](#22-jenkins-failure-handling)
23. [Jenkins Administration](#23-jenkins-administration)
24. [Jenkins Troubleshooting](#24-jenkins-troubleshooting)
25. [Complete Jenkins CI/CD Workflow](#25-complete-jenkins-cicd-workflow)
26. [Jenkins Practical Commands](#26-jenkins-practical-commands)
27. [Jenkins Interview Preparation](#27-jenkins-interview-preparation)
28. [Quick Revision](#28-quick-revision)

---
# 1. Jenkins Fundamentals

## What is Jenkins?

## 📌 Technical Definition

**Jenkins is an open-source automation server used to automate software development and delivery processes such as building, testing, and deploying applications.**

Jenkins is mainly used to implement **CI/CD in DevOps**.

Jenkins helps us automatically perform repetitive tasks whenever developers make changes to the code.

Jenkins is a tool that automatically:

- 🔨 Builds applications
- 🧪 Tests applications
- 📦 Packages applications
- 🚀 Deploys applications

Jenkins also connects different tools and automates the flow between them.

### 🧠 Easy Memory

> **Jenkins = Automation Server + CI/CD**

---

---

## Why Do We Use Jenkins?

In a software project, developers frequently make changes to the application.

Every time we perform build, testing, and deployment manually, it takes time and can cause mistakes.

**Jenkins automates these tasks.**

## ❌ Without Jenkins

```text
Developer
    ↓
Push Code
    ↓
Manually Build
    ↓
Manually Test
    ↓
Manually Deploy
```

## ✅ With Jenkins

```text
Developer
    ↓
GitHub
    ↓
Jenkins
    ↓
Build
    ↓
Test
    ↓
Package
    ↓
Deploy
```

## 🌟 Main Benefits

- Reduces manual work
- Saves time
- Reduces human errors
- Automates repetitive tasks
- Provides faster software delivery
- Helps implement CI/CD

### 🧠 Easy Memory

> **Jenkins = Less Manual Work + Faster Delivery**

---

---

## Jenkins Features

Jenkins is an open-source automation server that can **Automate**:

- **build**
- **test**
- **package**
- **deployment activities**

and can connect **different tools**.

## Jenkins Use Cases

- Automating builds
- Running tests
- Packaging applications
- Triggering deployments
- Orchestrating CI/CD workflows
- Integrating source control and build tools

## Advantages

- Reduces manual work
- Saves time
- Reduces human errors
- Automates repetitive tasks
- Supports CI/CD

## Disadvantages / Practical Limitations

- Jenkins requires administration and maintenance
- Plugins add dependencies and can introduce compatibility/maintenance concerns
- Builds, workspaces, logs, and artifacts can consume significant disk space
- Security and permissions must be configured carefully

## Important Jenkins Terminology

See **Section 28 — Quick Revision** for the final terminology table and memory map.

---
# 2. CI/CD with Jenkins

CI/CD in Jenkins

## 📌 What is CI/CD?

CI/CD means automatically taking code from a developer's commit and:

```text
Build
  ↓
Test
  ↓
Check Quality
  ↓
Deliver / Deploy
```

CI/CD is the automatic process of building, testing, and deploying an application.

Jenkins is an automation tool that can implement a **CI/CD pipeline**.

---

## 🔵 CI — Continuous Integration

### Definition

**Continuous Integration** means developers frequently merge their code into a shared repository, and the code is automatically built and tested.

### Example

```text
Developer
    ↓
Push Code
    ↓
GitHub
    ↓
Jenkins
    ↓
Build + Test
```

### 🧠 Easy Memory

> **CI = Build + Test**

---

## 🟠 CD — Continuous Delivery

### Definition

**Continuous Delivery** means the application is automatically built, tested, and prepared for release.

It can require a **manual approval** before deployment.

```text
Build
  ↓
Test
  ↓
Package
  ↓
Prepare for Release
  ↓
Manual Approval
```

### 🧠 Easy Memory

> **Continuous Delivery = Build + Test + Prepare for Release**

---

## 🟢 CD — Continuous Deployment

### Definition

**Continuous Deployment** means the application is automatically deployed to the target environment after successful testing.

No manual approval is required.

```text
Build
  ↓
Test
  ↓
Package
  ↓
Automatically Deploy
```

### 🧠 Easy Memory

> **Continuous Deployment = Build + Test + Automatically Deploy**

---

## 📊 Simple Difference

| Concept | Flow |
|---|---|
| **CI** | Build + Test |
| **Continuous Delivery** | Build + Test + Prepare for Release |
| **Continuous Deployment** | Build + Test + Automatically Deploy |

### 💡 Remember

```text
CI = Continuous Integration

CD = Continuous Delivery

CD = Continuous Deployment
```

---

---

---
# 3. Jenkins Architecture

Jenkins Architecture

## 📌 Jenkins Architecture

Jenkins can use a **Controller-Agent architecture** to manage and distribute build workloads.

```text
                    Jenkins Controller
                           │
             ┌─────────────┼─────────────┐
             ↓             ↓             ↓
          Agent 1       Agent 2       Agent 3
          Java Build    Testing       Other Work
```

### 🧠 Easy Memory

> **Controller = Manages + Coordinates**
> 
> **Agent = Executes Tasks**

## Controller

The **Jenkins Controller** is the central component that manages Jobs and Pipelines, schedules work, manages configuration, and assigns work to Agents.

## Agent

A **Jenkins Agent** is a machine that executes tasks assigned by the Controller. Agents help distribute workloads.

## Node

A **Node** is a machine that Jenkins can use to execute work. The Controller and Agents are part of the Jenkins node model.

## Executor

An **Executor** is a slot that allows a Jenkins node to run a build or task. A node can have multiple executors depending on its configuration and capacity.

## Labels

A **Label** identifies agents with particular capabilities. A Pipeline can request an agent using a label.

Example:

```groovy
agent {
    label 'linux-agent'
}
```

## SSH Agent Connection

A common setup is to connect a Jenkins Controller to a remote Agent using SSH credentials.

```text
Controller
   │
   │ SSH
   ↓
Agent
```

### Typical Flow

```text
1. Create SSH key pair
        ↓
2. Add public key to Agent
        ↓
3. Store private key in Jenkins Credentials
        ↓
4. Create Agent/Node in Jenkins
        ↓
5. Configure IP + credentials + label
        ↓
6. Pipeline selects the label
```

### Interview Point

**Why use Agents?**

- Distribute build workloads
- Keep heavy workloads away from the Controller
- Use different environments for different jobs
- Scale build execution

---

---
# 4. Jenkins Installation & Setup

Jenkins Installation & Setup

## 📌 Installation Environment

Jenkins can be installed on **Ubuntu/Linux**. A common practical setup uses an Ubuntu server.

### Main Setup Concepts

- Ubuntu/Linux
- Java
- Jenkins package
- Port `8080`
- Security Group / firewall access
- Jenkins service
- Initial administrator password

### Basic Service Commands

```bash
sudo systemctl status jenkins
sudo systemctl start jenkins
sudo systemctl stop jenkins
sudo systemctl restart jenkins
```

### Initial Setup Flow

```text
Ubuntu
  ↓
Java
  ↓
Jenkins Installation
  ↓
Start Jenkins Service
  ↓
Port 8080
  ↓
Initial Password
  ↓
Unlock Jenkins
  ↓
Install Required Plugins
  ↓
Create Admin User
```

> AWS/EC2 concepts are covered separately.

---

---
# 5. Jenkins UI & Jobs

Jenkins Job

## 📌 Definition

A **Jenkins Job** is a task configured in Jenkins that tells Jenkins what work to perform.

A Jenkins Job is a task that Jenkins performs, such as:

- Building an application
- Testing an application
- Deploying an application

Jenkins Jobs are used to automate repetitive tasks.

## A Job Can

- Get code from Git/GitHub
- Build an application
- Run tests
- Run shell commands
- Create JAR/WAR files
- Create Docker images
- Deploy applications

---

## 📋 Types of Jenkins Jobs

### 1. Freestyle Project

A simple job configured through the Jenkins UI.

### 2. Pipeline

A CI/CD process defined as code using a `Jenkinsfile`.

### 3. Multibranch Pipeline

Automatically manages pipelines for multiple Git branches.

---

## 💡 Example

Suppose we create a Job called:

```text
Java-Application-Build
```

It can perform:

```text
Get Code
   ↓
Build
   ↓
Test
   ↓
Create JAR
```

### 🧠 Remember

```text
Jenkins = Automation Server

Job = Task given to Jenkins
```

---

---

Jenkins Build, Workspace & Console Output

## 🔨 Build

A **Jenkins Build** is an execution of a Jenkins Job or Pipeline.

A build may perform:

- Code checkout
- Compilation
- Testing
- Packaging
- Deployment

### Simple Difference

```text
Job   = Task / Configuration
Build = Execution of that Job
```

## 📁 Workspace

The **Jenkins Workspace** is the working directory where Jenkins checks out source code and performs build/test operations for a Job.

```text
Jenkins
   ↓
Checkout Code
   ↓
Workspace
   ↓
Build
   ↓
Test
```

## 🖥️ Console Output

Console Output shows the logs produced while a build is running. It is one of the first places to inspect when a build fails.

### Interview Point

> **Build = execution**
> 
> **Workspace = working directory**
> 
> **Console Output = execution logs**

---

---
# 6. Jenkins Plugins

Jenkins Plugin

## 📌 Definition

A **Jenkins Plugin** adds extra functionality to Jenkins and allows Jenkins to integrate with other tools.

## Examples

- Git Plugin
- Docker Plugin
- Kubernetes Plugin
- Maven-related plugins
- Cloud-related plugins

### 💡 Simple Meaning

> **Plugin = Extra functionality for Jenkins**

Plugins allow Jenkins to work with many tools used in DevOps.

### 🧠 Easy Memory

```text
Plugin
   ↓
Extra Functionality
   ↓
More Tool Integrations
```

---

---

## Plugin Installation / Update

Plugins are managed from Jenkins administration. Typical administration tasks include installing required plugins, updating plugins, reviewing dependencies, and removing unused plugins carefully.

## Plugin Dependencies

A plugin can depend on other plugins. Dependency compatibility should be considered before updates or removals.

## Common Jenkins Plugin Categories

- Source-control integration
- Pipeline functionality
- Credentials/security integration
- Build-tool integration
- Agent/node connectivity

---
# 7. Jenkins + Git / GitHub

## SCM

**SCM (Source Code Management)** is the source-control system Jenkins uses to obtain application code. Git and GitHub are common examples.

Jenkins + Git

Jenkins can connect to Git repositories to get application source code.

## Basic Flow

```text
Git Repository
      ↓
   Jenkins
      ↓
Get Latest Code
      ↓
    Build
```

### 🧠 Remember

```text
Git
 ↓
Stores Code

Jenkins
 ↓
Automates Build / Test / Deploy
```


---
# Jenkins + GitHub

GitHub is used to store and manage source code.

Jenkins can automatically get code from GitHub and start a Pipeline when changes are pushed.

## Flow

```text
Developer
    ↓
Push Code
    ↓
GitHub
    ↓
Webhook
    ↓
Jenkins
    ↓
Build → Test → Deploy
```

### 🧠 Remember

```text
GitHub → Stores source code

Jenkins → Automates the software delivery process
```

---

---

## Repository

The repository contains the application source code and can also contain the `Jenkinsfile`.

## Checkout

**Checkout** means Jenkins retrieves the required source code into the build workspace.

## Jenkinsfile from Git

A Jenkinsfile can be stored in the Git repository so the Pipeline definition is version controlled. The detailed **Pipeline from SCM** concept is covered again in Section 18.

---
# 8. Jenkins Triggers

Jenkins Triggers

## 📌 Definition

A **Trigger** is an event or condition that starts a Jenkins Job or Pipeline.

---

## 1️⃣ Manual Trigger

A user starts the Job by clicking:

```text
Build Now
```

---

## 2️⃣ Webhook

GitHub can notify Jenkins when new code is pushed.

```text
Developer
    ↓
Push Code
    ↓
GitHub
    ↓
Webhook
    ↓
Jenkins
    ↓
Pipeline Starts
```

---

## 3️⃣ Schedule

A Job can run at a specific time.

Example:

```text
Every night
    ↓
Jenkins Job
```

---

## 4️⃣ Polling

Jenkins periodically checks the source repository for changes.

### 🧠 Easy Memory

> **Trigger = What starts the Job/Pipeline?**

---

---

## Poll SCM

With **Poll SCM**, Jenkins periodically checks the source repository for changes and can start a build when changes are detected.

---
# 9. Jenkins Pipeline Fundamentals

Jenkins Pipeline

## 📌 Definition

A **Jenkins Pipeline** is a series of automated steps used to automate the software delivery process, such as building, testing, and deploying an application.

It helps us automate the complete process.

A Jenkins Pipeline is used to:

- Build an application
- Test an application
- Package an application
- Deploy an application

The pipeline is usually written as code in a `Jenkinsfile`.

---

## A Pipeline Can Contain

```text
Build
  ↓
Test
  ↓
Package
  ↓
Deploy
```

---

## ❓ Why Use Pipeline?

Pipeline helps us define the complete CI/CD workflow in an organized way.

### Example

```text
Pipeline
   │
   ├── Build Stage
   │      └── Maven Build
   │
   ├── Test Stage
   │      └── Run Tests
   │
   └── Deploy Stage
          └── Deploy Application
```

### 🧠 Easy Memory

> **Pipeline = Complete CI/CD Workflow**

---

---

## Groovy Basics for Jenkins

Jenkins Pipeline uses Groovy-based syntax. Common constructs include blocks such as `pipeline {}`, `stage {}`, `steps {}`, `node {}`, `try/catch`, variables, strings, and function calls.

> Here we focus on the Groovy syntax needed to read and write Jenkins Pipelines.

## Stage

## 📌 Definition

A **Stage** is a major section of a Jenkins Pipeline.

## Common Stages

```text
Build
Test
Package
Deploy
```

### Example

```text
Pipeline
   ↓
Build Stage
   ↓
Test Stage
   ↓
Deploy Stage
```

Stages make the pipeline easier to understand and manage.

### 🧠 Easy Memory

> **Stage = Major Section of a Pipeline**


---
## Step

## 📌 Definition

A **Step** is an individual command or action performed inside a Stage.

### Example 1

```text
Stage: Build
       ↓
Step: mvn clean package
```

### Example 2

```text
Stage: Deploy
       ↓
Step: Run deployment command
```

## 🧠 Easy Difference

```text
Pipeline → Complete workflow

Stage    → Major section

Step     → Individual action
```

### ⭐ Final Memory

> **Jenkins Pipeline = Pipeline → Stages → Steps**

---

---

---
# 10. Declarative Pipeline

## What is Declarative Pipeline?

A **Declarative Pipeline** uses a structured Pipeline syntax with `pipeline {}`, `agent`, `stages`, `stage`, and `steps` as its main structure.

### Basic Structure

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }
    }
}
```

### Multiple Stages

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps { echo 'Build' }
        }
        stage('Test') {
            steps { echo 'Test' }
        }
        stage('Package') {
            steps { echo 'Package' }
        }
    }
}
```

### Stage View

The Pipeline stage view is used to understand the execution of individual stages and their status.

### Easy Memory

> **Declarative Pipeline = Structured Jenkins Pipeline syntax**

---
# 11. Jenkinsfile Advanced Syntax

Jenkinsfile Advanced Syntax

This section extends the basic Jenkinsfile concepts with the Jenkins Pipeline constructs commonly used in real projects and interviews.

## 14.1 `agent`

Defines where the Pipeline or a stage runs.

```groovy
agent any
```

or:

```groovy
agent { label 'linux-agent' }
```

## 14.2 `environment`

Defines environment variables available to Pipeline steps.

```groovy
environment {
    APP_NAME = 'my-app'
}
```

## 14.3 `parameters`

Defines values that can be supplied when starting a build.

```groovy
parameters {
    string(name: 'VERSION', defaultValue: '1.0')
}
```

## 14.4 `options`

Controls Pipeline behavior and execution options.

Example use cases include build retention and timeouts.

## 14.5 `tools`

Declares tools that Jenkins should make available to the Pipeline when the relevant tool installations are configured.

## 14.6 `when`

Controls whether a stage should execute based on a condition.

```groovy
when {
    branch 'main'
}
```

## 14.7 `input`

Pauses a Pipeline and waits for human input/approval before continuing.

## 14.8 `post`

Runs actions after a Pipeline or stage completes. Common conditions include:

- `always`
- `success`
- `failure`
- `unstable`

Example:

```groovy
post {
    always {
        echo 'Pipeline finished'
    }

    success {
        echo 'Build successful'
    }

    failure {
        echo 'Build failed'
    }
}
```

## 14.9 `timeout`

Stops execution when it exceeds a defined time limit.

## 14.10 `retry`

Retries a block when a step fails.

```groovy
retry(3) {
    sh 'some-command'
}
```

## 14.11 `parallel`

Runs independent branches concurrently.

```text
                 Pipeline
                    │
          ┌─────────┴─────────┐
          ↓                   ↓
       Unit Test          Security Test
          ↓                   ↓
          └─────────┬─────────┘
                    ↓
                  Deploy
```

### 🧠 Interview Memory

```text
agent       → Where?
environment → Variables
parameters  → User Input
when        → Condition
options     → Pipeline Options
input       → Approval/Input
post        → After Execution
timeout     → Time Limit
retry       → Retry Failure
parallel    → Run Together
```

---

---
# 12. Declarative vs Scripted Pipeline

Declarative vs Scripted Pipeline

## Declarative Pipeline

Declarative Pipeline uses a structured syntax for defining the Pipeline. It is generally easier to read and is the primary style used in the notes.

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
            }
        }
    }
}
```

## Scripted Pipeline

Scripted Pipeline uses Groovy scripting more directly and provides greater programming flexibility.

```groovy
node {
    stage('Build') {
        echo 'Building...'
    }
}
```

## Simple Difference

| Declarative | Scripted |
|---|---|
| Structured syntax | More code-oriented |
| Easier to read | More flexible |
| Uses `pipeline {}` | Commonly uses `node {}` |
| Good default for many teams | Useful for complex Groovy logic |

> **Interview focus:** Know the syntax, basic difference, and when each style is appropriate.

---

---
# 13. Jenkins Environment Variables

Environment Variables

Environment variables allow values to be reused during Pipeline execution.

## Jenkins Built-in Variables

Jenkins exposes predefined environment information to builds. A common way to access environment variables in Pipeline is through `env`.

Example:

```groovy
echo "Build number: ${env.BUILD_NUMBER}"
```

## Custom Variables

```groovy
environment {
    APP_NAME = 'notes-app'
    ENV_NAME = 'production'
}
```

Then use them in steps:

```groovy
echo "Deploying ${env.APP_NAME}"
```

### Interview Questions

- What is an environment variable?
- What is `env` in Jenkins?
- How do you define a custom environment variable?
- How are credentials safely exposed to a Pipeline?

---

---
# 14. Jenkins Parameters

Parameterized Builds

A **Parameterized Build** allows a user to provide input when starting a Jenkins build.

## Common Parameter Types

- String
- Choice
- Boolean
- Password/secret-oriented parameters where appropriate

### Example

```groovy
parameters {
    string(name: 'VERSION', defaultValue: '1.0')
    choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'prod'])
    booleanParam(name: 'RUN_TESTS', defaultValue: true)
}
```

The values can be accessed using `params`.

```groovy
echo "Version: ${params.VERSION}"
echo "Environment: ${params.ENVIRONMENT}"
```

### Flow

```text
User
  ↓
Build with Parameters
  ↓
Enter Values
  ↓
Jenkins Pipeline
  ↓
Use params.*
```

### Interview Point

> **Parameters = user-provided input for a build.**

---

---
# 15. Jenkins Credentials

Jenkins Credentials

## 📌 Definition

**Jenkins Credentials** are used to securely store authentication information in Jenkins.

Examples include:

- Username/passwords
- API tokens
- SSH keys
- Secret text

Instead of writing passwords or tokens directly in the Jenkinsfile, we store them securely in **Jenkins Credentials** and use them when required.

### 🔐 Concept

```text
Jenkinsfile
username = ?
password = ?
       ❌
       ↓
Jenkins Credentials
       ↓
Use When Required
```

### 🧠 Easy Memory

> **Credentials = Secure Authentication Information**

---

---

## Credentials ID

A **Credentials ID** identifies a stored Jenkins credential so a Pipeline/job can reference the required credential without hard-coding the secret itself.

## Credential Binding / `withCredentials`

Credentials should be stored securely and used only when required. In Pipeline practice, credentials can be bound for a specific block rather than writing secrets directly in the Jenkinsfile.

```groovy
withCredentials([usernamePassword(
    credentialsId: 'app-creds',
    usernameVariable: 'USER',
    passwordVariable: 'PASS'
)]) {
    sh 'some-command'
}
```

---
# 16. Jenkins + Maven

Jenkins + Maven

## 📌 Maven

Maven is a build and dependency management tool commonly used for Java applications.

Jenkins can execute Maven commands.

### Example

```bash
mvn clean package
```

## Flow

```text
GitHub
   ↓
Jenkins
   ↓
Maven
   ↓
Build
   ↓
Test
   ↓
JAR / WAR
```

### 🧠 Remember

```text
Jenkins → Automation

Maven → Java Build
```

---

---

## Build / Test / Package

A typical Maven-driven Jenkins flow is:

```text
Build
  ↓
Test
  ↓
Package
  ↓
JAR / WAR
```

## JAR and WAR

- **JAR** — common Java application/package output
- **WAR** — Java web application archive

---
# 17. Jenkins Artifacts

Jenkins Artifacts

## 📦 What is an Artifact?

An **artifact** is a build output produced by the build process, such as a JAR, WAR, ZIP, or another generated file.

```text
Source Code
    ↓
Build
    ↓
Test
    ↓
Package
    ↓
Artifact
```

## `archiveArtifacts`

Jenkins can archive selected build outputs so they can be accessed from the build record.

Example:

```groovy
post {
    success {
        archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
    }
}
```

## Artifact vs Source Code

| Source Code | Artifact |
|---|---|
| Human-written application code | Generated build output |
| Input to the build | Output of the build |
| Example: `.java` files | Example: `.jar` / `.war` |

---

---
# 18. Jenkins Pipeline from SCM

Pipeline from SCM

A **Pipeline from SCM** loads the Jenkinsfile from a source-control repository rather than storing the entire Pipeline definition only in the Jenkins UI.

```text
Git Repository
     │
     ├── Application Code
     └── Jenkinsfile
             ↓
          Jenkins
             ↓
          Pipeline
```

### Why Use It?

- Pipeline definition is version controlled
- Jenkinsfile stays with application code
- Changes can be reviewed through source control
- Supports Pipeline as Code

---

---
# 19. Multibranch Pipeline

Multibranch Pipeline

A **Multibranch Pipeline** automatically discovers branches in a repository and can create Pipeline jobs for branches that contain a Jenkinsfile.

### Concept

```text
Git Repository
│
├── main
│    └── Jenkinsfile
│
├── develop
│    └── Jenkinsfile
│
└── feature/login
     └── Jenkinsfile
```

Jenkins can manage the Pipeline for each discovered branch.

### Why Use It?

- Branch-specific Pipelines
- Better CI for feature branches
- Jenkinsfile remains with the branch code
- Useful for Git-based development workflows

### Interview Question

**What is the difference between a normal Pipeline and a Multibranch Pipeline?**

A normal Pipeline represents one configured Pipeline job, while a Multibranch Pipeline discovers branches and creates/manages branch-specific Pipeline jobs based on the repository structure and Jenkinsfile.

---

## Branch Discovery

A Multibranch Pipeline discovers repository branches and can create/manage branch-specific Pipeline jobs when the relevant branch contains a Jenkinsfile.

## Feature / Main / Develop Branches

```text
Repository
├── main
│   └── Jenkinsfile
├── develop
│   └── Jenkinsfile
└── feature/login
    └── Jenkinsfile
```

---
# 20. Jenkins Shared Libraries

Shared Libraries

**Jenkins Shared Libraries** provide reusable Pipeline code so teams do not repeat the same Groovy logic across many Jenkinsfiles.

## Why Shared Libraries?

They help apply the **DRY (Don't Repeat Yourself)** principle.

## Common Structure

```text
shared-library-repo/
│
├── vars/
│   ├── buildApp.groovy
│   └── deployApp.groovy
│
└── src/
```

A shared function can be called from Jenkinsfiles after the library is configured.

Example concept:

```groovy
@Library('my-shared-library') _

buildApp()
```

### Interview Memory

> **Shared Library = Reusable Jenkins Pipeline code**

---

---
# 21. Jenkins Security

Jenkins Security

## Authentication

Authentication answers:

> **Who are you?**

## Authorization

Authorization answers:

> **What are you allowed to do?**

## RBAC

**Role-Based Access Control (RBAC)** gives users permissions according to assigned roles.

Example:

```text
Admin
 ├── Manage Jenkins
 ├── Manage Jobs
 └── Manage Users

Developer
 ├── Build Jobs
 └── View Jobs

Viewer
 └── View Jobs
```

## Least Privilege

Users should receive only the permissions required for their responsibilities.

### Interview Questions

- What is authentication vs authorization?
- What is RBAC?
- Why should Jenkins credentials not be hard-coded?
- Why is least privilege important?

---

## User Management

Jenkins security also includes managing users and assigning the permissions required for their responsibilities.

---
# 22. Jenkins Failure Handling

Failure Handling

Real Jenkins Pipelines must handle failures safely and predictably.

## `try / catch`

Used in scripted Groovy logic to catch exceptions and handle them.

```groovy
try {
    sh 'some-command'
} catch (err) {
    echo "Command failed"
}
```

## `error`

Explicitly marks a Pipeline as failed.

## `catchError`

Allows a Pipeline to catch an error and control the resulting build/stage status rather than immediately stopping all processing.

## `retry`

Useful for transient failures:

```groovy
retry(3) {
    sh 'some-command'
}
```

## `timeout`

Prevents a Pipeline from waiting forever.

### Failure Strategy

```text
Step
 ↓
Fails
 ↓
Can we retry? ── Yes → retry
 ↓ No
Handle / Mark Failure
 ↓
post { failure { ... } }
```

### Interview Focus

Know **retry vs timeout vs catchError vs try/catch** and understand when each is useful.

---

---
# 23. Jenkins Administration

Jenkins Administration

Jenkins administration includes maintaining the Jenkins Controller, jobs, plugins, storage, logs, and configuration.

## Important Areas

### Service Management

```bash
sudo systemctl status jenkins
sudo systemctl restart jenkins
```

### Logs

Logs help identify service startup, plugin, configuration, and runtime problems.

### Plugin Management

- Install plugins
- Update plugins
- Review dependencies
- Remove unused plugins carefully

### Disk Space

Jenkins can consume significant storage through builds, workspaces, logs, and archived artifacts.

### Build Cleanup

Old builds can be removed using appropriate build retention policies.

### Workspace Cleanup

Unused workspaces can consume disk space and sometimes cause stale-file problems.

### Backup / Restore

A Jenkins backup strategy should protect important Jenkins configuration and job data.

### Restart vs Reload

- **Restart:** restarts the Jenkins service/process.
- **Reload:** reloads configuration without performing a full service restart where supported.

---

---
# 24. Jenkins Troubleshooting

Jenkins Troubleshooting

Troubleshooting is a high-value interview topic because Jenkins problems often appear as integration or infrastructure failures.

## 1. Jenkins Service Not Starting

Check:

```bash
sudo systemctl status jenkins
sudo journalctl -u jenkins
```

Check Java compatibility, configuration, permissions, and logs.

## 2. Agent Offline

Check:

- Agent connectivity
- SSH credentials
- Network/security rules
- Java/runtime availability
- Agent logs
- Label configuration

## 3. Git Checkout Failure

Check:

- Repository URL
- Credentials
- Network access
- Branch name
- Git installation/configuration

## 4. Permission Denied

Check file ownership, permissions, user identity, and whether the Jenkins process has access to the required resource.

## 5. Credentials Error

Check:

- Credential ID
- Credential type
- Credential scope
- Whether the Pipeline references the correct ID

## 6. Webhook Not Triggering

Check:

```text
GitHub
  ↓
Webhook Configuration
  ↓
Payload URL
  ↓
Network Reachability
  ↓
Jenkins Job Trigger Configuration
  ↓
Build
```

## 7. Pipeline Failure

Start with **Console Output**, identify the failing stage/step, then inspect the command and environment.

## 8. Disk Full

Check disk usage and clean unnecessary builds/workspaces/artifacts according to the retention policy.

### 🧠 Troubleshooting Rule

> **First identify WHERE it failed → then identify WHY → then fix the root cause.**

---

---
# 25. Complete Jenkins CI/CD Workflow

Complete Jenkins CI/CD Workflow

This is the Jenkins-focused view of a typical workflow. Tool-specific details are intentionally kept outside this README.

```text
Developer
    ↓
Git Repository
    ↓
Webhook / Trigger
    ↓
Jenkins Controller
    ↓
Select Agent
    ↓
Checkout Code
    ↓
Build
    ↓
Test
    ↓
Package
    ↓
Create Artifact
    ↓
Post Actions / Notifications
    ↓
Deployment Trigger
```

## Jenkins Responsibilities

```text
Trigger
   ↓
Orchestrate
   ↓
Execute Steps
   ↓
Track Status
   ↓
Show Logs
   ↓
Store Build Information
```

### 🧠 Big Picture

> **Jenkins is the automation/orchestration layer.**

Docker, Kubernetes, AWS, registries, security scanners, and deployment platforms are external tools that Jenkins can invoke or integrate with.

---

---
# 26. Jenkins Practical Commands

Important Jenkins Commands

## ▶️ Start Jenkins

```bash
sudo systemctl start jenkins
```

**Purpose:** Start Jenkins service.

---

## ⏹️ Stop Jenkins

```bash
sudo systemctl stop jenkins
```

**Purpose:** Stop Jenkins service.

---

## 🔄 Restart Jenkins

```bash
sudo systemctl restart jenkins
```

**Purpose:** Restart Jenkins service.

---

## 🔍 Check Jenkins Status

```bash
sudo systemctl status jenkins
```

**Purpose:** Check Jenkins service status.

---

## 🚀 Enable Jenkins at Boot

```bash
sudo systemctl enable jenkins
```

**Purpose:** Start Jenkins automatically when the system boots.

---

## ☕ Maven Build

```bash
mvn clean package
```

**Purpose:** Build a Java application using Maven.

It can:

```text
Clean
  ↓
Compile
  ↓
Test
  ↓
Package
```

### 🧠 Quick Command Memory

| Command | Purpose |
|---|---|
| `sudo systemctl start jenkins` | Start Jenkins |
| `sudo systemctl stop jenkins` | Stop Jenkins |
| `sudo systemctl restart jenkins` | Restart Jenkins |
| `sudo systemctl status jenkins` | Check Jenkins status |
| `sudo systemctl enable jenkins` | Start Jenkins automatically at boot |
| `mvn clean package` | Maven build |

---

---

---
# 27. Jenkins Interview Preparation

## Basic Questions

## Interview Questions

### Q1. What is Jenkins?

### Answer

Jenkins is an open-source automation server mainly used for CI/CD. It helps automate tasks such as building, testing, and deploying applications.

---

### Q2. Why is Jenkins used in DevOps?

### Answer

Jenkins is used in DevOps to automate repetitive tasks such as build, testing, packaging, and deployment. It reduces manual work and helps deliver applications faster.

---

### Q3. What is a Jenkins Job?

### Answer

A Jenkins Job is a task configured in Jenkins that tells Jenkins what work to perform. For example, a Job can get code from GitHub, build it using Maven, run tests, and create a JAR file.

---

### Q4. What is a Jenkins Pipeline?

### Answer

A Jenkins Pipeline is a sequence of automated steps that defines the software delivery process. For example, it can have Build, Test, Package, and Deploy stages.

---

### Q5. What is a Jenkinsfile?

### Answer

A Jenkinsfile is a file that defines a Jenkins Pipeline as code. It contains the stages and steps that Jenkins should execute.

---

### Q6. What are Jenkins Plugins?

### Answer

Jenkins Plugins add extra functionality and allow Jenkins to integrate with other tools such as Git, Docker, Kubernetes, Maven, and cloud platforms.

---

### Q7. What is a Jenkins Agent?

### Answer

A Jenkins Agent is a machine that executes the tasks assigned by the Jenkins Controller. Agents are useful for distributing workloads.

---

### Q8. What is a Jenkins Controller?

### Answer

The Jenkins Controller is the central component that manages Jobs and Pipelines, schedules work, and assigns tasks to Agents.

---

### Q9. How does Jenkins work with GitHub?

### Answer

Jenkins connects to a GitHub repository to get the source code. A webhook can notify Jenkins when new code is pushed, and Jenkins can then start the configured Pipeline.

---

### Q10. How does Jenkins work with Maven?

### Answer

Jenkins can run Maven commands to build Java applications. For example, Jenkins can run `mvn clean package` to compile, test, and package the application.

---

---

## Pipeline Questions

- What is a Jenkins Pipeline?
- What is the difference between a Pipeline and a Freestyle project?
- What is a Jenkinsfile?
- What are stages and steps?

## Jenkinsfile Questions

- What is `agent`?
- What is `environment`?
- What is `when`?
- What is `post`?
- What is `parallel`?

## Controller-Agent Questions

- What is a Controller?
- What is an Agent?
- What is an Executor?
- Why use distributed builds?

## Credentials Questions

- Why should credentials not be hard-coded?
- What is a Credentials ID?
- What credential types can Jenkins store?

## Webhook Questions

- What is a webhook?
- How does GitHub trigger Jenkins?
- What would you check if a webhook is not triggering?

## Scenario-Based Questions

- How would you troubleshoot a failed build?
- What would you check if an agent is offline?
- What would you do if Jenkins disk space is full?

## Troubleshooting Questions

- Jenkins service is not starting — what do you check?
- Git checkout is failing — what do you check?
- Credentials are failing — what do you check?
- Pipeline is failing — where do you start?

---
# 28. Quick Revision

Important Jenkins Terms

| Term | Meaning |
|---|---|
| **Jenkins** | Automation Server |
| **Job** | Task configured in Jenkins |
| **Pipeline** | Complete CI/CD workflow |
| **Stage** | Major section of Pipeline |
| **Step** | Individual action |
| **Jenkinsfile** | Pipeline as Code |
| **Controller** | Manages Jenkins |
| **Agent** | Executes tasks |
| **Plugin** | Adds functionality |
| **Workspace** | Working directory |
| **Trigger** | Starts a Job/Pipeline |
| **Build** | Build process / execution |
| **Artifact** | Output produced by a build |
| **Webhook** | Sends event notification to Jenkins |

### 🧠 Remember

> These terms are very important for Jenkins interviews and real-world use.

---

---

## Important Commands

See **Section 26 — Jenkins Practical Commands**.

## Important Jenkinsfile Syntax

```text
pipeline      → Pipeline definition
agent         → Where it runs
stages        → Major sections
stage         → One stage
steps         → Actions
environment   → Variables
parameters    → User input
options       → Pipeline behavior
tools         → Configured tools
when          → Condition
input         → Human input/approval
post          → After execution
timeout       → Time limit
retry         → Retry failed block
parallel      → Concurrent execution
```

## Important Differences

```text
Job      = Task / configuration
Build    = Execution
Stage    = Major section
Step     = Individual action
Agent    = Executes work
Controller = Manages / coordinates
Workspace = Working directory
Artifact = Build output
Trigger  = Starts Job/Pipeline
```

## 30–60 Second Jenkins Explanation

30–60 Second Interview Explanation

> **Jenkins is an open-source automation server mainly used for CI/CD. In a typical workflow, developers push code to a Git repository and a webhook can trigger Jenkins. Jenkins checks out the code, selects an agent, runs the configured build and test stages, creates the required artifact, and can trigger deployment actions. Jenkins uses Jobs and Pipelines to define these automated tasks, while Plugins provide additional functionality and integrations. The main purpose of Jenkins is to automate the software delivery process and reduce manual work.**

### 🎤 Short Speaking Flow

```text
Jenkins
   ↓
Open-source Automation Server
   ↓
CI/CD
   ↓
GitHub
   ↓
Webhook
   ↓
Build
   ↓
Test
   ↓
Package
   ↓
Docker
   ↓
Deploy
   ↓
AWS / Kubernetes
```

---

---

## Final Jenkins Study Tree

```text
JENKINS
│
├── 1. Jenkins Fundamentals
├── 2. CI/CD with Jenkins
├── 3. Jenkins Architecture
├── 4. Jenkins Installation & Setup
├── 5. Jenkins UI & Jobs
├── 6. Jenkins Plugins
├── 7. Jenkins + Git / GitHub
├── 8. Jenkins Triggers
├── 9. Jenkins Pipeline Fundamentals
├── 10. Declarative Pipeline
├── 11. Jenkinsfile Advanced Syntax
├── 12. Declarative vs Scripted Pipeline
├── 13. Jenkins Environment Variables
├── 14. Jenkins Parameters
├── 15. Jenkins Credentials
├── 16. Jenkins + Maven
├── 17. Jenkins Artifacts
├── 18. Jenkins Pipeline from SCM
├── 19. Multibranch Pipeline
├── 20. Jenkins Shared Libraries
├── 21. Jenkins Security
├── 22. Jenkins Failure Handling
├── 23. Jenkins Administration
├── 24. Jenkins Troubleshooting
├── 25. Complete Jenkins CI/CD Workflow
├── 26. Jenkins Practical Commands
├── 27. Jenkins Interview Preparation
└── 28. Quick Revision
```

---

<p align="center"><b>🔥 Learn → Practice → Troubleshoot → Explain → Master Jenkins</b></p>

<p align="center">🚀 Jenkins | DevOps | CI/CD | Automation</p>
