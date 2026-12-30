# 🚀 GIT & GITHUB — REVISION + MEMORY NOTES

> **Goal:** Theory ratna nahi hai. Points dekhte hi concept recall hona chahiye.

---

# 🧭 1. GIT & GITHUB FUNDAMENTALS

## Git

**Git = Distributed Version Control System**

* Tracks code changes
* Maintains versions/history
* Supports branches
* Supports merging
* Helps collaboration

### 🧠 Remember

```text
GIT
↓
Track Changes
↓
Manage Versions
↓
Collaborate
```

---

## GitHub

**GitHub = Online platform for Git repositories + collaboration**

* Hosts repositories
* Push / Pull code
* Pull Requests
* Code Reviews
* Issues
* CI/CD integration

### 🧠 Remember

```text
Git    = Version Control
GitHub = Online + Collaboration
```

---

## Git vs GitHub

```text
Git
→ Tool
→ Local
→ Tracks changes

GitHub
→ Platform
→ Online
→ Hosts + Collaborates
```

---

# 📦 2. GIT REPOSITORY

## Repository

**Repository = Project files + Git history**

Two types:

```text
Repository
├── Local
└── Remote
```

### Local Repository

```text
My Computer
↓
Local Repository
```

Used for:

* Commits
* Branches
* History
* Local development

### Remote Repository

```text
GitHub
↓
Remote Repository
```

Used for:

* Sharing
* Collaboration
* Pull Requests
* Code Reviews
* Remote copy

### 🧠 Remember

```text
Local  = My Computer
Remote = GitHub
```

---

# 📦 3. GIT WORKING AREAS

The **3 most important areas**:

```text
Working Directory
       ↓ git add
Staging Area
       ↓ git commit
Local Repository
```

## Working Directory

**Where we modify files.**

```text
Working Directory
= Where I work
```

---

## Staging Area

**Where we prepare/select changes for commit.**

```text
git add
↓
Working Directory → Staging Area
```

```text
Staging = Prepare
```

---

## Local Repository

**Where committed changes/history are stored.**

```text
git commit
↓
Staging Area → Local Repository
```

```text
Commit = Save
```

---

# 🔥 BASIC GIT WORKFLOW

```text
Modify
  ↓
git status
  ↓
git add
  ↓
Staging
  ↓
git commit
  ↓
Local Repository
  ↓
git push
  ↓
GitHub
```

### 🧠 MASTER MEMORY

```text
ADD    = Prepare
COMMIT = Save
PUSH   = Send
```

---

# 🛠️ 4. BASIC GIT COMMANDS

## `git status`

```bash
git status
```

→ Shows current repository state.

Shows:

* Modified files
* Untracked files
* Staged files
* Branch information

```text
STATUS = CHECK
```

---

## `git add`

```bash
git add filename
git add .
```

→ Moves changes to **Staging Area**.

```text
Working Directory
↓
git add
↓
Staging Area
```

```text
ADD = PREPARE
```

⚠️ `git add` does **not** create a commit.

---

## `git commit`

```bash
git commit -m "message"
```

→ Saves staged changes as a snapshot in local history.

```text
Staging Area
↓
git commit
↓
Local Repository
```

```text
COMMIT = SAVE VERSION
```

---

## `git log`

```bash
git log
git log --oneline
```

→ Shows commit history.

```text
LOG = HISTORY
```

---

## `git diff`

```bash
git diff
```

→ Shows unstaged changes.

```text
DIFF = WHAT CHANGED?
```

---

# 🌐 5. GIT REMOTE

## Remote

**Remote = Reference to another Git repository.**

```text
Local Repository
       ↓
     Remote
       ↓
GitHub
```

---

## `origin`

**origin = Common name of remote repository**

```text
origin → GitHub Repository
```

Example:

```bash
git push origin main
```

Meaning:

> Push `main` branch to remote `origin`.

```text
origin = Remote Name
```

---

## `git remote`

```bash
git remote
git remote -v
```

→ Shows configured remote information.

---

# 📥 6. CLONE, PUSH, FETCH, PULL

## `git clone`

```bash
git clone <repository-url>
```

→ Copies remote repository to local computer.

```text
GitHub
↓
git clone
↓
Computer
```

```text
CLONE = REMOTE → LOCAL
```

---

## `git push`

```bash
git push origin main
```

→ Sends local commits to remote.

```text
Local
↓
git push
↓
GitHub
```

```text
PUSH = LOCAL → REMOTE
```

---

## `git fetch`

```bash
git fetch
git fetch origin
```

→ Downloads remote changes **without automatically integrating them** into current branch.

```text
Remote
↓
Fetch
↓
Local Git Information
```

```text
FETCH = GET
```

---

## `git pull`

```bash
git pull
git pull origin main
```

→ Gets remote changes **and integrates them** into current branch.

```text
Remote
↓
Pull
↓
Get + Integrate
```

```text
PULL = GET + INTEGRATE
```

---

## Fetch vs Pull

```text
FETCH
→ Get remote changes
→ Don't automatically integrate

PULL
→ Get remote changes
→ Integrate
```

### 🧠 Remember

> **Fetch = Get**
> **Pull = Get + Integrate**

---

# 🌿 7. GIT BRANCHING

## Branch

**Branch = Separate line of development**

```text
main
│
├── feature-login
├── feature-payment
└── bugfix-cart
```

### Why branches?

* Develop features separately
* Fix bugs separately
* Protect main
* Multiple developers work independently
* Review before merge

### 🧠 Remember

```text
main
→ Stable Code

feature branch
→ New Work
```

---

# 🌿 BRANCH COMMANDS

### List branches

```bash
git branch
```

### Create branch

```bash
git branch feature-login
```

### Switch branch

```bash
git switch feature-login
```

### Create + switch

```bash
git switch -c feature-login
```

### Delete branch

```bash
git branch -d feature-login
```

---

# 🎯 8. HEAD

**HEAD = Current location in Git**

Example:

```text
HEAD
 ↓
main
 ↓
Latest Commit
```

Switch branch:

```text
HEAD
 ↓
feature-login
 ↓
Latest Commit
```

### 🧠 Remember

```text
Commit = Saved Snapshot
Branch = Pointer
HEAD   = Current Location
```

---

# 🔀 9. GIT MERGE

## Merge

**Merge = Combine branch changes**

```bash
git switch main
git merge feature-login
```

Flow:

```text
feature-login
      ↓
    MERGE
      ↓
     main
```

### 🧠 Remember

```text
Feature Branch
↓
Merge
↓
Main
```

---

# ⚠️ MERGE CONFLICT

**Merge Conflict = Git cannot decide which change to keep.**

Usually happens when different branches modify the same part of a file.

```text
Developer A
     ↓
Change Same Part
     ↑
Developer B
     ↓
Git Merge
     ↓
Conflict
```

### Resolve

```text
Merge
 ↓
Conflict
 ↓
Open File
 ↓
Fix Manually
 ↓
git add
 ↓
git commit
```

### 🧠 Remember

> **Conflict = Manual Decision**

---

# 🔄 10. GIT REBASE

```bash
git rebase main
```

**Rebase = Reapply your commits on a new base.**

```text
Old Base
   ↓
Feature Commits

        ↓ REBASE

Latest Base
   ↓
Feature Commits Reapplied
```

### Important

* Creates a cleaner linear history
* Can rewrite commit history
* Use carefully on shared branches

### 🧠 Remember

```text
MERGE
→ Combine

REBASE
→ Move/Reapply on New Base
```

---

# 📊 MERGE vs REBASE

```text
Merge
→ Combines histories
→ Preserves existing history
→ Can create merge commit

Rebase
→ Reapplies commits
→ Creates linear history
→ Can rewrite history
```

---

# 🤝 11. GITHUB COLLABORATION

## Pull Request

**Pull Request = Request to merge changes from one branch into another.**

```text
Feature Branch
      ↓
Push
      ↓
Pull Request
      ↓
Code Review
      ↓
Testing
      ↓
Approval
      ↓
Merge
      ↓
Main
```

Used for:

* Code review
* Discussion
* Testing
* Approval
* Controlled merging

### 🧠 Remember

```text
PR = Review Before Merge
```

---

## GitHub Issues

**Issue = Track a task/problem/bug**

Examples:

```text
Bug
Task
Feature Request
Work Item
```

```text
Issue = Work to Track
```

---

# 🍴 12. FORK vs CLONE

## Fork

**Fork = Copy repository to your GitHub account.**

```text
Original GitHub
      ↓
    Fork
      ↓
Your GitHub
```

## Clone

**Clone = Copy remote repository to your computer.**

```text
GitHub
  ↓
Clone
  ↓
Computer
```

### 🧠 Remember

```text
FORK
GitHub → Your GitHub

CLONE
GitHub → Your Computer
```

---

# 🚫 13. `.gitignore`

**`.gitignore` = Tell Git what NOT to track.**

Common examples:

```text
.env
node_modules/
*.log
target/
```

Avoid tracking:

* Secrets
* Passwords
* API keys
* Environment files
* Temporary files
* Build files

### 🧠 Remember

```text
.gitignore
=
DON'T TRACK THESE
```

---

# ↩️ 14. UNDOING CHANGES

Three commands to remember:

```text
reset
restore
revert
```

## `git reset`

```bash
git reset HEAD filename
```

→ Resets Git state/staging depending on mode.

Example:

```text
Staged File
↓
git reset HEAD filename
↓
Unstaged File
```

⚠️ Can also affect commit history depending on reset mode.

```text
RESET = RESET GIT STATE
```

---

## `git restore`

```bash
git restore filename
```

→ Restore file changes.

```bash
git restore --staged filename
```

→ Remove file from staging while keeping changes.

```text
RESTORE = RESTORE FILE / UNSTAGE
```

---

## `git revert`

```bash
git revert <commit-id>
```

→ Creates a **new commit** that reverses an earlier commit.

```text
Old Commit
    ↓
git revert
    ↓
New Commit
    ↓
Old Change Reversed
```

### 🧠 Remember

```text
RESET
→ Reset state/history

RESTORE
→ Restore files

REVERT
→ Undo using NEW commit
```

### ⭐ Important

For already shared history, `revert` is commonly preferred because it doesn't remove the old commit from history; it creates a new reversing commit.

---

# 📦 15. GIT STASH

## `git stash`

```bash
git stash
```

**Stash = Temporarily save uncommitted changes.**

Useful when:

```text
Working on Feature
       ↓
Urgent Bug Comes
       ↓
git stash
       ↓
Switch Branch
       ↓
Fix Bug
       ↓
Return
       ↓
git stash pop
```

---

## Stash Commands

```bash
git stash
git stash list
git stash apply
git stash pop
```

### Apply vs Pop

```text
apply
→ Apply changes
→ Keep stash

pop
→ Apply changes
→ Remove stash
```

### 🧠 Remember

```text
STASH = TEMPORARY SAVE
```

---

# 🧠 16. GIT REFLOG

```bash
git reflog
```

**Reflog = Record of HEAD/branch movements locally.**

Useful for recovery after operations such as accidental reset.

```text
HEAD
↓
Previous States
↓
Reflog
↓
Find Old Commit
↓
Recover
```

### Important

> Reflog is mainly a **local recovery mechanism**.

### 🧠 Remember

```text
REFLOG = RECOVERY HISTORY
```

---

# ⚡ 17. CHERRY-PICK

```bash
git cherry-pick <commit-id>
```

**Cherry-pick = Apply one specific commit to current branch.**

```text
Commit D
   ↓
Cherry-pick
   ↓
Another Branch
```

Used when:

> Entire branch nahi chahiye, sirf ek particular commit chahiye.

### 🧠 Remember

```text
CHERRY-PICK
=
PICK ONE COMMIT
```

---

# 🔐 18. GITHUB AUTHENTICATION

Common methods:

```text
HTTPS
SSH
```

## HTTPS

→ HTTPS-based authentication.

## SSH

→ SSH key-based authentication.

Example:

```text
git@github.com:user/project.git
```

### 🧠 Remember

```text
HTTPS → HTTPS Authentication
SSH   → SSH Keys
```

---

# 🏷️ 19. GIT TAGS

**Tag = Mark a specific point in Git history.**

Commonly used for releases:

```text
v1.0
v2.0
v2.1
```

### Create tag

```bash
git tag v1.0
```

### Annotated tag

```bash
git tag -a v1.0 -m "Version 1.0"
```

### Push tag

```bash
git push origin v1.0
```

### 🧠 Remember

```text
TAG = RELEASE MARKER
```

---

# ☁️ 20. GIT IN DEVOPS

Git is used for **Source Code Management**.

Basic flow:

```text
Developer
   ↓
Git
   ↓
GitHub
   ↓
Jenkins
   ↓
Maven
   ↓
Test
   ↓
Docker
   ↓
Deployment
```

---

## Git + Jenkins

```text
Developer
   ↓
git push
   ↓
GitHub
   ↓
Webhook
   ↓
Jenkins
   ↓
Pipeline
```

Jenkins can:

* Checkout code
* Build
* Test
* Code analysis
* Build Docker image
* Deploy

### 🧠 Remember

```text
GitHub
→ Stores Code

Jenkins
→ Automates Pipeline
```

---

## Git + Maven

```text
GitHub
   ↓
Jenkins
   ↓
Maven
   ↓
Compile
   ↓
Test
   ↓
JAR/WAR
```

```text
Git   → Source Code
Maven → Java Build
```

---

## Git + Docker

```text
GitHub
   ↓
Jenkins
   ↓
Dockerfile
   ↓
Docker Build
   ↓
Docker Image
```

```text
Git    → Source Code
Docker → Container Image
```

---

# 🚀 COMPLETE DEVOPS FLOW

```text
Developer
    ↓
Feature Branch
    ↓
Code Changes
    ↓
git add
    ↓
git commit
    ↓
git push
    ↓
GitHub
    ↓
Pull Request
    ↓
Code Review
    ↓
Testing
    ↓
Merge
    ↓
Jenkins
    ↓
Maven
    ↓
Docker
    ↓
Container Registry
    ↓
Deployment
```

### 🧠 ONE-LINE MEMORY

> **Git manages code → GitHub hosts code → Jenkins automates → Maven builds → Docker packages → Deployment runs the application**

---

# 🧪 21. BASIC GIT PRACTICAL

## Check Git

```bash
git --version
```

## Configure Git

```bash
git config --global user.name "Name"

git config --global user.email "email@example.com"
```

## Create Project

```bash
mkdir my-project
cd my-project
```

## Initialize

```bash
git init
```

## Create File

```bash
echo "Hello DevOps" > README.md
```

## Check

```bash
git status
```

## Stage

```bash
git add README.md
```

## Commit

```bash
git commit -m "Initial commit"
```

## Add Remote

```bash
git remote add origin <repository-url>
```

## Push

```bash
git push -u origin main
```

### 🔥 Practical Flow

```text
Create Project
      ↓
git init
      ↓
Create File
      ↓
git status
      ↓
git add
      ↓
git commit
      ↓
git remote add origin
      ↓
git push
      ↓
GitHub
```

---

# 🌍 22. REAL-WORLD GIT WORKFLOW

Multiple developers:

```text
main
│
├── feature-login
├── feature-payment
├── bugfix-cart
└── feature-profile
```

Developer workflow:

```text
Clone Repository
      ↓
Create Feature Branch
      ↓
Make Changes
      ↓
git status
      ↓
git add
      ↓
git commit
      ↓
git push
      ↓
Pull Request
      ↓
Code Review
      ↓
Testing
      ↓
Approval
      ↓
Merge
      ↓
main
```

Then CI/CD:

```text
GitHub
   ↓
Webhook
   ↓
Jenkins
   ↓
Maven
   ↓
Test
   ↓
Docker
   ↓
Deployment
```

---

# ⭐ 23. ADVANTAGES

## Git

* Version Control
* Distributed
* Branching
* Collaboration
* History
* Offline operations

## GitHub

* Remote repository hosting
* Collaboration
* Pull Requests
* Issues
* CI/CD integration
* Access control

---

# ⚠️ LIMITATIONS

## Git

* Can be confusing for beginners
* Merge conflicts require manual resolution
* Large repositories can become difficult to manage

## GitHub

* Network needed for many remote operations
* Sensitive information must be handled carefully
* Permissions must be configured correctly

---

# 🎯 24. MOST IMPORTANT INTERVIEW QUESTIONS

## Git kya hai?

> Git is a distributed version control system used to track code changes and manage different versions of files.

```text
Git = Version Control
```

---

## GitHub kya hai?

> GitHub is a platform that hosts Git repositories and provides collaboration features like Pull Requests, code reviews, and Issues.

```text
GitHub = Hosting + Collaboration
```

---

## Git vs GitHub?

```text
Git
→ Version Control Tool

GitHub
→ Online Platform
→ Repository Hosting + Collaboration
```

---

## Repository kya hai?

> Repository is a location containing project files and Git history.

```text
Repository = Files + History
```

---

## `git add` vs `git commit`

```text
git add
→ Working Directory → Staging

git commit
→ Staging → Local Repository
```

### Memory

```text
ADD    = Prepare
COMMIT = Save
```

---

## `git commit` vs `git push`

```text
commit
→ Save locally

push
→ Send to remote
```

---

## `git push` vs `git pull`

```text
push
→ Local → Remote

pull
→ Remote → Local + Integrate
```

---

## `git fetch` vs `git pull`

```text
fetch
→ Get

pull
→ Get + Integrate
```

---

## Branch kya hai?

> Branch is an independent line of development used to work on features or fixes without directly modifying the main branch.

```text
Branch = Separate Development
```

---

## Branch kyun use karte hain?

```text
Feature
Bug Fix
Independent Work
Code Review
Protect Main
```

---

## HEAD kya hai?

> HEAD tells Git which branch or commit we are currently working on.

```text
HEAD = Current Location
```

---

## Pull Request kya hai?

> Pull Request is a request to merge changes from one branch into another after review, discussion, and testing.

```text
PR = Review Before Merge
```

---

## Merge Conflict kya hai?

> Conflict occurs when Git cannot automatically combine changes, usually because different branches changed the same part of a file.

```text
Conflict = Git Cannot Decide
```

---

## Merge vs Rebase

```text
Merge
→ Combine histories

Rebase
→ Reapply commits on new base
→ Can rewrite history
```

---

## Stash kya hai?

> Stash temporarily saves uncommitted changes.

```text
stash = Temporary Save
```

---

## Revert kya hai?

> Revert creates a new commit that reverses an earlier commit.

```text
revert = Undo with New Commit
```

---

## Reset kya hai?

> Reset moves the current branch reference and/or changes staging depending on the mode.

```text
reset = Reset Git State
```

---

## Restore kya hai?

> Restore is used to restore file changes or unstage files.

```text
restore = Restore / Unstage
```

---

## Reflog kya hai?

> Reflog records local movements of HEAD and branch references and can help recover previous states.

```text
reflog = Recovery
```

---

## Cherry-pick kya hai?

> Cherry-pick applies the changes from a specific commit onto the current branch.

```text
cherry-pick = Pick One Commit
```

---

## Fork vs Clone

```text
Fork
→ GitHub → Your GitHub

Clone
→ GitHub → Your Computer
```

---

## `.gitignore` kya hai?

> `.gitignore` tells Git which files/directories should not be tracked.

```text
.gitignore = Don't Track
```

---

## Git Tag kya hai?

> Tag marks a specific point in Git history, commonly for releases.

```text
Tag = Release Marker
```

---

# 🎤 25. 30–60 SECOND INTERVIEW ANSWER

> Git is a distributed version control system used to track changes in source code. Developers work on branches, commit their changes, and push them to a remote repository such as GitHub. GitHub provides repository hosting and collaboration features like Pull Requests, code reviews, and Issues. In DevOps, Git and GitHub are used for source code management and can be connected with Jenkins for CI/CD. Jenkins can build and test the application, create Docker images, and deploy the application.

---

# ⚡ 26. ULTRA-QUICK REVISION

## Git

```text
Git = Version Control
```

## GitHub

```text
GitHub = Repository Hosting + Collaboration
```

## Repository

```text
Repository = Files + Git History
```

## Working Areas

```text
Working Directory
      ↓
Staging Area
      ↓
Local Repository
```

## Basic Workflow

```text
Modify
 ↓
Status
 ↓
Add
 ↓
Commit
 ↓
Push
 ↓
GitHub
```

## Branch Workflow

```text
main
 ↓
feature
 ↓
Development
 ↓
Pull Request
 ↓
Code Review
 ↓
Merge
 ↓
main
```

## Remote Workflow

```text
GitHub
 ↓ clone
Local
```

```text
Local
 ↓ push
GitHub
```

```text
GitHub
 ↓ fetch/pull
Local
```

---

# 🧠 27. IMPORTANT DIFFERENCES — MUST REMEMBER

```text
Git vs GitHub

Git
→ Tool

GitHub
→ Platform
```

```text
Add vs Commit

add
→ Prepare

commit
→ Save
```

```text
Commit vs Push

commit
→ Local

push
→ Remote
```

```text
Fetch vs Pull

fetch
→ Get

pull
→ Get + Integrate
```

```text
Merge vs Rebase

merge
→ Combine

rebase
→ Reapply on New Base
```

```text
Reset vs Restore vs Revert

reset
→ Reset Git State

restore
→ Restore Files / Unstage

revert
→ Undo with New Commit
```

```text
Fork vs Clone

fork
→ GitHub → Your GitHub

clone
→ GitHub → Your Computer
```

---

# 📋 28. COMMAND CHEAT SHEET

```bash
# Git version
git --version

# Configure
git config --global user.name "Name"
git config --global user.email "email@example.com"

# Repository
git init

# Status
git status

# Stage
git add .
git add filename

# Commit
git commit -m "message"

# History
git log
git log --oneline

# Changes
git diff

# Branch
git branch
git branch feature-login
git switch feature-login
git switch -c feature-login
git branch -d feature-login

# Merge
git switch main
git merge feature-login

# Rebase
git rebase main

# Remote
git remote
git remote -v

# Clone
git clone <repository-url>

# Push
git push origin main

# Fetch
git fetch origin

# Pull
git pull origin main

# Reset
git reset HEAD filename

# Restore
git restore filename
git restore --staged filename

# Revert
git revert <commit-id>

# Stash
git stash
git stash list
git stash apply
git stash pop

# Reflog
git reflog

# Cherry-pick
git cherry-pick <commit-id>

# Tags
git tag v1.0
git tag -a v1.0 -m "Version 1.0"
git push origin v1.0

# Remote add
git remote add origin <repository-url>
```

---

# 🏆 FINAL MEMORY MAP

```text
                         GIT
                          │
                Version Control
                          │
              ┌───────────┴───────────┐
              ↓                       ↓
        Working Areas              Branch
              │                       │
       ┌──────┴──────┐                ↓
       ↓             ↓            Feature Work
   Working       Staging              │
   Directory        ↓                 ↓
       │          Commit          Pull Request
       │             ↓                 ↓
      Add       Local Repo        Code Review
       │             ↓                 ↓
       └────────── Push ─────────→ GitHub
                                      │
                                      ↓
                                   Jenkins
                                      │
                                      ↓
                                    Maven
                                      │
                                      ↓
                                    Docker
                                      │
                                      ↓
                                  Deployment
```

# 🔥 THE 15 WORDS TO REMEMBER

```text
Git
GitHub
Repository
Working Directory
Staging
Commit
Remote
Push
Pull
Branch
HEAD
Merge
Rebase
Stash
Revert
```

### Final mental shortcut:

```text
Git
= Track

add
= Prepare

commit
= Save

push
= Send

pull
= Get + Integrate

branch
= Separate Work

merge
= Combine

rebase
= New Base

stash
= Temporary Save

revert
= Undo with New Commit

GitHub
= Online Collaboration
```

# ⭐ ONE FINAL FLOW

```text
WORK
 ↓
git status
 ↓
git add
 ↓
git commit
 ↓
git push
 ↓
GitHub
 ↓
Pull Request
 ↓
Code Review
 ↓
Merge
 ↓
Jenkins
 ↓
Build + Test
 ↓
Docker
 ↓
Deployment
```

> **If you remember this flow, most of the Git & GitHub concepts become easy to recall.**
