# ☸️ Kubernetes in DevOps

<p align="center">
  <img src="https://raw.githubusercontent.com/kubernetes/kubernetes/master/logo/logo.png" width="120" alt="Kubernetes Logo">
</p>

<h2 align="center">⚙️ Kubernetes — Container Orchestration in DevOps</h2>

<p align="center"><b>Deploy • Scale • Network • Secure • Troubleshoot • Automate</b></p>

---

## 🎯 Study Scope

This README focuses on **Kubernetes itself** for DevOps learning, practical work, and interview preparation. It covers Kubernetes fundamentals, architecture, workloads, networking, storage, configuration, security, health checks, scheduling, scaling, `kubectl` commands, deployment practice, troubleshooting, and interview revision. Tools and platforms such as Docker, Jenkins, cloud providers, Helm, and monitoring systems can integrate with Kubernetes but are studied separately.

## 📚 Table of Contents

1. [Kubernetes Fundamentals](#1-kubernetes-fundamentals)
2. [Kubernetes Architecture](#2-kubernetes-architecture)
3. [Kubernetes Objects and Workloads](#3-kubernetes-objects-and-workloads)
4. [Kubernetes Networking](#4-kubernetes-networking)
5. [Kubernetes Storage](#5-kubernetes-storage)
6. [Configuration and Security](#6-configuration-and-security)
7. [Health Checks and Probes](#7-health-checks-and-probes)
8. [Scheduling and Scaling](#8-scheduling-and-scaling)
9. [Practical kubectl Commands](#9-practical-kubectl-commands)
10. [Complete Practical: Deploy an Application](#10-complete-practical-deploy-an-application)
11. [Troubleshooting](#11-troubleshooting)
12. [Important Interview Comparisons](#12-important-interview-comparisons)
13. [Quick Interview Questions and Answers](#13-quick-interview-questions-and-answers)
14. [Final Revision: How Everything Connects](#14-final-revision-how-everything-connects)

---

# 1. Kubernetes Fundamentals

## 📌 What Is Kubernetes?

Kubernetes (K8s) is an open-source container orchestration platform used to deploy, scale, and manage containerized applications.

It automates tasks such as starting containers, replacing failed application instances, distributing workloads across nodes, and managing application networking.

💡 **Example:**
Suppose an application needs 3 replicas. Kubernetes manages these replicas and works to maintaine required number if one fails.

🎯 **Interview Answer:**
Kubernetes is an open-source container orchestration platform that automates the deployment, scaling, and management of containerized applications.

## ❓ Why Do We Use Kubernetes?

Managing containers manually becomes difficult when an application runs many containers across multiple servers.

Kubernetes helps with:

1. Automated Deployment – Deploys applications.
2. Scaling – Increases or decreases application replicas.
3. Self-Healing – Helps recover from failures.
4. Networking – Enables communication between applications.
5. Load Distribution – Distributes traffic across eligible Pods.
6. Rolling Updates – Updates applications gradually.
7. Rollbacks – Returns a Deployment to a previous revision.
8. Resource Management – Manages CPU and memory allocation.
9. Storage Management – Connects applications to storage.
10. Configuration Management – Manages application settings and secrets.

💡 **Example:**
Suppose an application needs 3 replicas. We specify replicas: 3 in a Deployment. If a Pod fails, Kubernetes works to restore the required number of replicas.

🎯 **Interview Answer:**
We use Kubernetes to automate the deployment, scaling, networking, recovery, and management of containerized applications across a cluster.

## 🌟 Kubernetes Features and Benefits

### 🩹 Self-Healing
Restarts failed containers and replaces failed Pods when required.

### 📈 Scaling
Kubernetes allows us to increase or decrease application replicas manually or automatically using autoscalers.

### 🌐 Service Discovery
Kubernetes DNS allows applications to discover and communicate with Services using their names.

### ⚖️ Load Distribution
Services provide stable endpoints and distribute eligible traffic across backend Pods.

### 🔄 Rolling Updates
Deployments can gradually replace old application replicas with new ones.

### ↩️ Rollbacks
Deployments allow us to return to a previous revision when an update causes problems.

### 💾 Storage Management
Kubernetes supports application storage through Volumes, PersistentVolumes (PVs), PersistentVolumeClaims (PVCs), and StorageClasses.

### 📊 Resource Management
CPU and memory requests and limits help manage workload resources.

### ⚙️ Configuration Management
ConfigMaps and Secrets allow configuration to be separated from container images.

### 📝 Declarative Management
Users describe the desired state, and Kubernetes continuously works to reconcile the actual state with it.

🎯 **Interview Answer:**
Kubernetes provides declarative management, self-healing, scaling, service discovery, rolling updates, rollback, storage integration, and resource management.

## 📚 Important Kubernetes Terminology

**Cluster:**
A group of machines that work together to run and manage applications using Kubernetes.

**Node:**
A machine in a Kubernetes cluster.

**Control Plane:**
The components that manage the cluster and its desired state.

**Worker Node:**
A node that runs application workloads.

**Pod:**
The smallest deployable unit in Kubernetes. It contains one or more containers.

**Container:**
A running instance of an application packaged with its dependencies.

**Manifest:**
A YAML or JSON file that defines Kubernetes resources and their configuration.

**Controller:**
A component that checks the current state and works to match it with the desired state.

**Namespace:**
A logical grouping of Kubernetes resources.

## 🔀 Declarative vs Imperative Management

### Declarative

We define what we want in a YAML file. Kubernetes works to make the cluster match it.

💡 **Example:**

```bash
kubectl apply -f deployment.yaml
```

🔧 **Use Case:**
Managing applications using YAML files stored in Git.

### Imperative

We directly tell Kubernetes what action to perform using a command.

💡 **Example:**

```bash
kubectl create deployment nginx --image=nginx:stable
```

🔧 **Use Case:**
Use Case: Quick testing, learning, and creating resources directly.

🎯 **Interview Answer:**
Declarative management defines the desired state in a configuration file, while imperative management uses direct commands to perform specific actions.

---
# 2. Kubernetes Architecture

## 📌 Architecture Overview

A Kubernetes cluster has two major parts:

1. Control Plane – Manages the cluster.
2. Worker Nodes – Run applications inside Pods.

Simplified architecture:

```text
Administrator
      |
      v
   kubectl
      |
      v
  API Server
      |
      +------ etcd
      |
      +------ Scheduler
      |
      +------ Controller Manager
      |
      v
  Worker Nodes
      |
      +------ Kubelet
      +------ Container Runtime
      +------ Networking components
      +------ Pods and Containers
```

📌 **Important:**
The API Server is the main communication point for Kubernetes components. Cluster state is stored in etcd through the API Server.

## 🧠 Control Plane

The Control Plane manages the cluster and works to maintain its desired state.

Main components:

1. API Server
2. etcd
3. Scheduler
4. Controller Manager

🎯 **Interview Answer:**
The Control Plane manages cluster state, schedules workloads, and coordinates Kubernetes resources.

## 🖥️ Worker Node

A Worker Node is a machine that runs application workloads inside Pods.

Main components:

1. Kubelet – Manages Pods assigned to the node.
2. Container Runtime – Runs containers.
3. Networking Components – Enable Pod communication and networking.
4. kube-proxy – Implements Service networking rules when used by the cluster.

A Worker Node can run multiple Pods depending on available resources and scheduling requirements.

🎯 **Interview Answer:**
Worker Nodes provide the resources and components required to run application Pods.

## 🌐 API Server

The API Server is the main entry point for Kubernetes API requests.

Responsibilities:

- Receives requests from kubectl and other clients.
- Authenticates and authorizes requests.
- Validates resource configurations.
- Applies admission controls.
- Processes requests and communicates with etcd to persist cluster state.
- Provides the API used by Kubernetes components.

💡 **Example:**

```bash
kubectl get pods
```
This command sends a request to the API Server, which returns information about Pods.

🎯 **Interview Answer:**
The API Server processes Kubernetes API requests and acts as the central communication point for the cluster.

## 🗄️ etcd

etcd is a distributed key-value store that saves Kubernetes cluster state.

It stores information about Kubernetes resources, such as:

- Pods
- Deployments
- ConfigMaps
- Secrets
- Namespaces
- Other API objects

📌 **Important:**
etcd stores cluster configuration and resource data, not container images or ordinary application files.

Production clusters should protect etcd using access controls, backups, and encryption.

🎯 **Interview Answer:**
etcd is the consistent key-value store used to persist Kubernetes cluster state.

## 📍 Scheduler

The Scheduler selects a suitable Worker Node for a Pod that has not yet been assigned to a node.

It considers:

- Available CPU and memory.
- Node selectors.
- Node selectors.
- Affinity and anti-affinity rules.
- Taints and tolerations.
- Scheduling policies.

After selecting a node, the Scheduler records the assignment. The Kubelet on that node then works to start the Pod.

🎯 **Interview Answer:**
The Scheduler assigns unscheduled Pods to suitable nodes based on available resources and scheduling rules.

## 🔄 Controller Manager

The Controller Manager runs controllers that work to match the actual state with the desired state.

Examples:

- Deployment-related controllers.
- ReplicaSet controller.
- Node controller.
- Job controller.

💡 **Example:**
If a ReplicaSet requires three Pods but only two exist, its controller works to create another Pod.

🎯 **Interview Answer:**
The Controller Manager runs controllers that continuously reconcile Kubernetes resources with their desired state.

## ⚙️ Kubelet

Kubelet is an agent that runs on each Worker Node.

Its responsibilities include:

- Watching for Pods assigned to its node.
- Working with the container runtime to start and manage containers.
- Reporting Pod and node status.
- Running configured health probes.

🎯 **Interview Answer:**
Kubelet ensures that Pods assigned to its node are running according to their specifications.

## 🔀 kube-proxy

kube-proxy implements networking rules that allow Kubernetes Services to route traffic to eligible backend Pods, when the cluster uses kube-proxy

📌 **Important:**
Some networking implementations provide Service functionality without kube-proxy.

🎯 **Interview Answer:**
kube-proxy implements Service traffic-routing rules in clusters that use it.

## 📦 Container Runtime

The Container Runtime is responsible for running containers on Worker Nodes.

Examples:

- containerd
- CRI-O

Kubelet communicates with the runtime through the Container Runtime Interface (CRI).

Docker-built container images can generally run in Kubernetes, but Docker Engine is not normally the direct runtime on modern Kubernetes nodes.

🎯 **Interview Answer:**
A container runtime manages container images and runs containers on Worker Nodes.

## 🔄 How Kubernetes Works: Complete Workflow

1. The administrator creates a YAML manifest describing the desired application state.
2. The administrator submits it using kubectl.
3. The API Server validates and processes the request.
4. The desired resource state is saved in etcd through the API Server.
5. Controllers work to create the required resources.
6. The Scheduler assigns unscheduled Pods to suitable Worker Nodes.
7. Kubelet on each selected node receives the Pod specifications.
8. The container runtime pulls the required images and starts containers.
9. Kubelet reports status and runs configured health checks.
10. Networking components provide connectivity according to the cluster configuration.
11. Controllers continue reconciling the actual state with the desired state.

Easy way to remember:

- API Server → Receives and processes requests.
- etcd → Stores cluster state.
- Scheduler → Selects a node.
- Controller Manager → Maintains the desired state.
- Kubelet → Manages Pods on a node.
- Container Runtime → Runs containers.
- Networking Components → Connect workloads and route traffic.

---
# 3. Kubernetes Objects and Workloads

## 📦 Pod

A **Pod** is the smallest unit that Kubernetes can deploy.

A Pod contains one or more containers. Containers inside the same Pod:

- Share the same Pod IP address and network space.
- Can talk to each other using `localhost`.
- Can use the same storage volumes when configured.

Pods are usually managed by resources such as **Deployments** or **StatefulSets**, instead of being created one by one.

💡 **Example:** `pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:stable
      ports:
        - containerPort: 80
```

Commands:

```bash
kubectl apply -f pod.yaml
kubectl get pods
kubectl get pods -o wide
kubectl describe pod nginx-pod
kubectl logs nginx-pod
kubectl delete pod nginx-pod
```

📌 **Important:** `containerPort` describes the port used by the container. It does **not** make the Pod available from outside the cluster by itself.

🎯 **Interview Answer:**
A Pod is Kubernetes' smallest deployable unit. It contains one or more containers that share networking and may share storage.

## 🔄 Pod Lifecycle and Container States

A Pod can have these common phases:

**Pending:** Kubernetes has accepted the Pod, but it is not fully running yet. It may be waiting for a node, an image download, or setup.

**Running:** The Pod has been assigned to a node, and at least one container is running or starting.

**Succeeded:** All containers finished successfully and will not be restarted.

**Failed:** All containers have stopped, and at least one stopped with an error.

**Unknown:** Kubernetes cannot find out the Pod's state. This can happen when it cannot communicate with the node.

Common container states:

- **Waiting:** The container is waiting to start, for example while its image is downloading.
- **Running:** The container is running.
- **Terminated:** The container has stopped. Kubernetes records its exit code and reason.

📌 **Important:** `CrashLoopBackOff` is a waiting reason shown for a container. It is not a Pod phase.

Commands:

```bash
kubectl get pods
kubectl describe pod <pod-name>
kubectl get events
```

## 🔢 ReplicaSet

A **ReplicaSet** tries to keep the required number of matching Pod copies running.

💡 **Example:** If the desired number is `3`, the ReplicaSet works to keep three matching Pods available. If a Pod disappears, it tries to create a replacement.

Example YAML:

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-rs
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-rs
  template:
    metadata:
      labels:
        app: nginx-rs
    spec:
      containers:
        - name: nginx
          image: nginx:stable
```

Commands:

```bash
kubectl apply -f replicaset.yaml
kubectl get replicasets
kubectl scale rs nginx-rs --replicas=5
kubectl delete rs nginx-rs
```

📌 **Important:** For most applications, create a **Deployment**. The Deployment manages the ReplicaSet for you.

🎯 **Interview Answer:**
A ReplicaSet keeps the required number of matching Pod replicas running.

## 🚀 Deployment

A **Deployment** manages stateless application Pods by managing ReplicaSets. It helps you update and roll back an application safely.

Main features:

- Keeps the desired number of replicas.
- Updates the application configuration declaratively.
- Supports rolling updates and rollbacks.
- Allows scaling up or down.
- Keeps rollout revision history.

Example YAML:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
```

Commands:

```bash
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get replicasets
kubectl get pods
kubectl scale deployment nginx-deployment --replicas=5
kubectl rollout status deployment/nginx-deployment
kubectl rollout history deployment/nginx-deployment
kubectl rollout undo deployment/nginx-deployment
```

Update the image:

```bash
kubectl set image deployment/nginx-deployment nginx=nginx:1.28
```

🎯 **Interview Answer:**
A Deployment manages stateless application Pods through ReplicaSets. It supports scaling, rolling updates, and rollbacks.

## 🗃️ StatefulSet

A **StatefulSet** manages applications that need stable Pod names or stable storage, often both.

Common uses:

- Databases.
- Distributed data systems.
- Applications that need stable network names.
- Applications that need Pods created or stopped in a particular order.

Unlike Deployment replicas, which are usually interchangeable, StatefulSet Pods get stable names such as:

```text
database-0
database-1
database-2
```

A StatefulSet can use `volumeClaimTemplates` to create a separate PersistentVolumeClaim for each Pod.

📌 **Important:** A StatefulSet does not automatically set up database replication, backups, or data consistency. These need to be handled separately.

🎯 **Interview Answer:**
A StatefulSet manages stateful applications that need stable Pod identities and often persistent storage.

## 🖥️ DaemonSet

A **DaemonSet** makes sure a Pod runs on each node that is eligible under its scheduling rules.

Common uses:

- Log collection agents.
- Node monitoring agents.
- Networking components.
- Storage agents.

When a new eligible node joins the cluster, the DaemonSet controller works to run the required Pod on it.

🎯 **Interview Answer:**
A DaemonSet runs a Pod on each eligible node for node-level tasks.

## 🧰 Job

A **Job** runs a task and works to make sure it finishes successfully.

Common uses:

- Processing data.
- Database maintenance.
- Batch tasks.
- One-time admin tasks.

💡 **Example:**

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: example-job
spec:
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: task
          image: busybox:1.36
          command: ["sh", "-c", "echo Task completed"]
```

Commands:

```bash
kubectl apply -f job.yaml
kubectl get jobs
kubectl logs job/example-job
```

🎯 **Interview Answer:**
A Job runs Pods to complete a task, instead of running an application continuously.

## ⏰ CronJob

A **CronJob** creates Jobs on a schedule.

💡 **Example:**

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: scheduled-task
spec:
  schedule: "*/5 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: task
              image: busybox:1.36
              command: ["sh", "-c", "date; echo Scheduled task"]
```

The schedule `*/5 * * * *` means the task is scheduled every five minutes.

Commands:

```bash
kubectl apply -f cronjob.yaml
kubectl get cronjobs
kubectl get jobs
```

📌 **Important:** A scheduled Job may not start at the exact second shown by the clock. For production tasks, think about missed schedules, retries, overlapping Jobs, and making the task safe to run more than once.

🎯 **Interview Answer:**
A CronJob creates Jobs repeatedly using a cron-style schedule.

## 📊 Deployment vs StatefulSet vs DaemonSet vs Job vs CronJob

- **Deployment:** For interchangeable replicas, usually for stateless apps.
- **StatefulSet:** For apps that need stable Pod identities and often persistent storage.
- **DaemonSet:** For a Pod on each eligible node.
- **Job:** For a task that should finish.
- **CronJob:** For tasks that should run on a schedule.

## 🚦 Init Containers

**Init containers** run before the main application containers start. The init containers must finish successfully before the application containers can start.

They can be used to:

- Prepare files or folders.
- Check required dependencies.
- Run setup tasks.
- Wait for a required condition before starting the app.

💡 **Example:**

```yaml
spec:
  initContainers:
    - name: initialization
      image: busybox:1.36
      command: ["sh", "-c", "echo Initializing"]
  containers:
    - name: application
      image: nginx:stable
```

🎯 **Interview Answer:**
Init containers complete setup work before the main application containers start.

## 📦 Sidecar Containers and Multi-Container Pods

A Pod can run more than one container when the containers need to work closely together.

Examples:

- An application container with a log collector.
- An application container with a proxy.
- An application container with a helper agent.

Containers in the same Pod share the Pod's network and can share volumes when configured.

**Sidecar:** A helper container that runs alongside the main application container and adds a supporting feature.

📌 **Important:** Not every Pod with multiple containers uses a sidecar pattern. Put containers in one Pod when they need to share networking, storage, or a lifecycle closely.

🎯 **Interview Answer:**
A sidecar is a helper container that runs beside the main application container to provide an extra feature.

## 🗂️ Namespaces

A **Namespace** groups and separates resources inside one cluster. It helps organize resources and apply access rules.

Common built-in Namespaces:

- `default`
- `kube-system`
- `kube-public`
- `kube-node-lease`

Commands:

```bash
kubectl get namespaces
kubectl create namespace development
kubectl get pods -n development
kubectl get all -n development
kubectl delete namespace development
```

📌 **Important:** `kubectl get all` does not show every resource type. Namespaces help with organization and access control, but they are not a complete security boundary on their own.

## 🏷️ Labels and Selectors

**Labels** are key-value pairs added to Kubernetes objects to describe or group them.

💡 **Example:**

```yaml
labels:
  app: frontend
  environment: production
```

**Selectors** find objects by checking their labels.

Commands:

```bash
kubectl get pods --show-labels
kubectl get pods -l app=frontend
kubectl get pods -l environment=production
```

📌 **Important:** A Service uses a selector to find its backend Pods. A Deployment's selector must match the labels in its Pod template.

## 📝 Annotations

**Annotations** store extra information about an object. They are not normally used to select objects.

Examples:

- Details about deployment tools.
- Links to documentation.
- Information used by external systems.
- Configuration used by controllers.

💡 **Example:**

```yaml
metadata:
  annotations:
    description: "Frontend application"
```

**Difference:** Labels help identify and select objects. Annotations store extra descriptive information.

---
# 4. Kubernetes Networking

## 🌐 Cluster Networking

Kubernetes networking allows:

- Pods to communicate with other Pods.
- Pods to access Services.
- External users to reach applications when access is configured.
- Applications to contact allowed external systems.

A **Container Network Interface (CNI) plugin** commonly provides Pod networking.

Examples:

- Cilium
- Calico
- Flannel

Each plugin has different features and configuration options.

🎯 **Interview Answer:**
Kubernetes networking connects Pods, nodes, and Services using the cluster's networking setup.

## 🔗 Pod Networking

Each Pod gets its own network identity and IP address inside the cluster's Pod network.

Containers in the same Pod share the network namespace and can communicate using `localhost`.

A Pod's IP can change when Kubernetes replaces the Pod. For this reason, applications usually connect through a Service instead of depending on a Pod IP.

Commands:

```bash
kubectl get pods -o wide
kubectl describe pod <pod-name>
```

## Service

A **Service** gives clients a stable network address for reaching matching Pods.

**Why do we need it?** Pods can be replaced and get new IP addresses. A Service provides a stable way to reach the application.

💡 **Example:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

Explanation:

- `port`: The port clients use to connect to the Service.
- `targetPort`: The port on the backend Pod where traffic is sent.
- `selector`: Finds the Pods that should receive the traffic.

Commands:

```bash
kubectl apply -f service.yaml
kubectl get services
kubectl describe service nginx-service
kubectl get endpointslices
```

🎯 **Interview Answer:**
A Service provides a stable network address and sends traffic to eligible backend Pods.

## 📋 Service Types

### 🔒 ClusterIP

Creates an internal cluster IP for the Service.

🔧 **Use Case:** Communication between application parts inside the cluster.

### 🚪 NodePort

Makes the Service available through a port on eligible nodes.

🔧 **Use Case:** Basic outside access when the network route and firewall rules allow it.

### ⚖️ LoadBalancer

Requests an external load balancer from a supported cloud provider or infrastructure integration.

🔧 **Use Case:** Giving users an external endpoint to reach an application.

### 🔗 ExternalName

Maps a Service name to an external DNS name using a CNAME record.

💡 **Example:**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-service
spec:
  type: ExternalName
  externalName: example.com
```

🎯 **Interview Answer:**
ClusterIP provides internal access, NodePort uses a node port, LoadBalancer requests an external load balancer, and ExternalName maps a Service name to an external DNS name.

## 🔗 EndpointSlices

**EndpointSlices** list the network endpoints connected to a Service. These endpoints often represent the Pods that receive Service traffic.

Commands:

```bash
kubectl get endpointslices
kubectl describe endpointslice <endpointslice-name>
```

If a Service has no usable endpoints, check its selector, Pod labels, readiness, and Namespace.

## 🌍 Kubernetes DNS

Kubernetes DNS lets applications find Services by name instead of using changing Pod IP addresses.

💡 **Example:**

```text
http://nginx-service
```

To refer to a Service in another Namespace, you can use a name like:

```text
http://nginx-service.development.svc.cluster.local
```

The full DNS domain can be different depending on the cluster setup.

🎯 **Interview Answer:**
Kubernetes DNS lets applications discover Services by name instead of hardcoding Pod IP addresses.

## 🌐 Ingress

**Ingress** defines rules for HTTP and HTTPS traffic coming from outside the cluster to Services.

Rules can use:

- Hostnames.
- URL paths.
- Supported TLS settings.

💡 **Example:**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: nginx-service
                port:
                  number: 80
```

📌 **Important:** An Ingress resource does not route traffic by itself. A compatible **Ingress controller** must be installed and configured.

The Ingress API is still supported, but its development is frozen. **Gateway API** is a newer and more flexible choice for many new networking needs.

## 🚦 Gateway API

**Gateway API** provides Kubernetes resources for configuring gateways and traffic routing.

Important resources:

- **GatewayClass:** Describes a type of gateway managed by a controller.
- **Gateway:** Represents a gateway that handles traffic.
- **HTTPRoute:** Defines HTTP routing rules to backend destinations.

Depending on the implementation, Gateway API can support more detailed routing and traffic distribution rules.

📌 **Important:** You need a compatible implementation and the required CRDs to use Gateway API resources.

🎯 **Interview Answer:**
Gateway API provides flexible Kubernetes resources for setting up gateways and advanced traffic routing.

## 🛡️ NetworkPolicy

A **NetworkPolicy** sets rules for which network traffic can reach selected Pods and which traffic those Pods can send.

It can control:

- Pod-to-Pod communication.
- Incoming traffic to Pods (ingress).
- Outgoing traffic from Pods (egress).

The cluster's network implementation must support NetworkPolicy for the rules to be enforced.

💡 **Example:**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: frontend
```

This policy allows matching frontend Pods to send incoming traffic to matching backend Pods in the policy's Namespace, subject to other network rules.

📌 **Important:** The YAML being accepted does not mean the policy is enforced. The network implementation must support it.

🎯 **Interview Answer:**
NetworkPolicy defines which network traffic is allowed to and from selected Pods.

---
# 5. Kubernetes Storage

## 💾 Volumes

A **Volume** provides storage that containers in a Pod can mount and use. Some volumes are temporary, while others connect to persistent storage.

💡 **Example:**

```yaml
spec:
  containers:
    - name: nginx
      image: nginx:stable
      volumeMounts:
        - name: app-storage
          mountPath: /usr/share/nginx/html
  volumes:
    - name: app-storage
      emptyDir: {}
```

`emptyDir` is created for the Pod and removed when the Pod is removed. If a container restarts but the Pod stays, the `emptyDir` data normally remains.

🎯 **Interview Answer:**
A Volume gives containers in a Pod a place to store and access data.

## 💾 PersistentVolume (PV)

A **PersistentVolume (PV)** represents storage that Kubernetes can make available to workloads.

It can be created manually by an administrator or created automatically through dynamic provisioning. The actual storage may be a cloud disk, network storage, or another supported storage system.

🎯 **Interview Answer:**
A PersistentVolume represents a storage resource that workloads can use in Kubernetes.

## 💾 PersistentVolumeClaim (PVC)

A **PersistentVolumeClaim (PVC)** is a request for storage. It can ask for:

- A certain amount of storage.
- Specific access modes.
- A particular StorageClass.

💡 **Example:**

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

Commands:

```bash
kubectl apply -f pvc.yaml
kubectl get pvc
kubectl describe pvc app-pvc
```

🎯 **Interview Answer:**
A PVC requests storage. Kubernetes tries to connect it to a suitable PV or create storage dynamically.

## 🗃️ StorageClass

A **StorageClass** describes how a type of storage should be created dynamically.

It can define:

- The storage provisioner.
- Storage settings.
- Reclaim-related settings.
- Other settings supported by the storage system.

💡 **Example:**

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: example-storage
provisioner: example.com/csi-driver
```

📌 **Important:** `example.com/csi-driver` is only a placeholder. A real StorageClass needs a supported provisioner and the required infrastructure.

🎯 **Interview Answer:**
A StorageClass defines a type of storage and how Kubernetes can create it when needed.

## 🔐 Access Modes

- **ReadWriteOnce (RWO):** Allows read-write mounting from one node. Depending on the storage system, multiple Pods on that node may use it.
- **ReadOnlyMany (ROX):** Allows read-only mounting from multiple nodes when supported.
- **ReadWriteMany (RWX):** Allows read-write mounting from multiple nodes when supported.
- **ReadWriteOncePod (RWOP):** Allows read-write mounting by one Pod, when the Kubernetes and CSI versions support it.

📌 **Important:** Access modes describe how storage can be mounted. They do not automatically provide application-level file locking or database consistency.

## ♻️ Reclaim Policies

- **Retain:** Keeps the underlying storage after the claim is released. An administrator may need to clean it up.
- **Delete:** The backing storage may be deleted when the volume is released, depending on the provisioner.
- **Recycle:** An old, deprecated policy that should generally not be used.

📌 **Important:** Check the reclaim policy before deleting production PVCs or PVs.

## Dynamic vs Static Provisioning

**Static Provisioning:** An administrator creates the PV before a PVC requests storage.

**Dynamic Provisioning:** A PVC can trigger storage creation through a StorageClass and a supported provisioner.

🎯 **Interview Answer:**
Static provisioning uses storage volumes created in advance. Dynamic provisioning creates storage on demand through a StorageClass and provisioner.

---
# 6. Configuration and Security

## ⚙️ ConfigMap

A **ConfigMap** stores non-sensitive application settings separately from the container image.

An application can use ConfigMap data through:

- Environment variables.
- Container command arguments.
- Mounted files.

💡 **Example:**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
  LOG_LEVEL: info
```

Commands:

```bash
kubectl apply -f configmap.yaml
kubectl get configmaps
kubectl describe configmap app-config
```

📌 **Important:** Updating a ConfigMap does not automatically change environment variables inside containers that are already running. Mounted files behave differently, and the application may still need to reload the settings.

🎯 **Interview Answer:**
A ConfigMap stores non-sensitive app settings separately from the container image.

## 🔐 Secret

A **Secret** is designed to hold sensitive information such as passwords, tokens, or credentials.

💡 **Example:**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: app-secret
type: Opaque
stringData:
  username: appuser
  password: change-me
```

Commands:

```bash
kubectl apply -f secret.yaml
kubectl get secrets
kubectl describe secret app-secret
```

Security points:

- Base64 encoding is **not encryption**.
- Give access only to identities that need it, using least-privilege RBAC.
- Enable encryption at rest where supported.
- Do not commit production credentials to source control.
- Consider using an external secret manager.
- Limit who can read Secrets.

📌 **Important:** Updating a Secret does not automatically change environment variable values inside already-running containers.

🎯 **Interview Answer:**
A Secret stores sensitive configuration so credentials do not need to be built directly into a container image.

## 👤 ServiceAccount

A **ServiceAccount** gives a process running in a Pod an identity when it needs to use the Kubernetes API.

RBAC can grant permissions to that identity.

Common uses:

- Reading or managing Kubernetes API resources.
- Running controllers and automation.
- Giving a workload its own identity.

📌 **Important:** Give an application only the permissions it needs.

🎯 **Interview Answer:**
A ServiceAccount provides an identity for a workload that needs to authenticate to the Kubernetes API.

## 🛡️ RBAC

**RBAC** means **Role-Based Access Control**. It controls which identities can perform actions on Kubernetes resources.

- **Role:** Defines permissions within one Namespace.
- **ClusterRole:** Defines permissions at cluster level or permissions that can also be reused in bindings.
- **RoleBinding:** Gives a Role or ClusterRole permissions to subjects within one Namespace.
- **ClusterRoleBinding:** Gives a ClusterRole permissions across the cluster.

Example Role:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: development
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

🎯 **Interview Answer:**
RBAC gives users, groups, or ServiceAccounts permission to perform actions through roles and bindings.

## 🔒 SecurityContext

A **SecurityContext** sets security options for a Pod or container.

It can configure things such as:

- Running as a non-root user.
- Setting the user ID and group ID.
- Blocking privilege escalation.
- Removing Linux capabilities.
- Controlling filesystem access.

💡 **Example:**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-example
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
  containers:
    - name: app
      image: nginxinc/nginx-unprivileged:stable
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop:
            - ALL
```

📌 **Important:** The security settings must work with the selected image and application. Check the application's runtime needs before using strict settings in production.

🎯 **Interview Answer:**
SecurityContext sets Pod and container security options, such as user identity and privilege limits.

## 📊 Resource Requests and Limits

**Requests:** The CPU and memory a container asks Kubernetes to reserve for scheduling decisions.

**Limits:** The maximum CPU and memory usage configured for a container.

💡 **Example:**

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

- **CPU:** `100m` means `0.1` of one CPU core.
- **Memory:** `128Mi` means 128 mebibytes.

If a container goes over its memory limit, it may be stopped because of an out-of-memory condition. If it reaches its CPU limit, it may be throttled. If the cluster cannot meet a Pod's resource requests, the Pod may stay Pending.

🎯 **Interview Answer:**
Requests help Kubernetes decide where to schedule a container. Limits set the maximum CPU and memory it can use.

## ✅ Kubernetes Security Best Practices

1. Use RBAC with the least permissions needed.
2. Avoid running containers as root unless required.
3. Prevent unnecessary privilege escalation.
4. Protect Secrets and enable encryption at rest where supported.
5. Use NetworkPolicies when the network plugin supports them.
6. Use trusted container images.
7. Scan images for security issues.
8. Keep Kubernetes components and images updated.
9. Do not expose the Kubernetes API unnecessarily.
10. Use suitable Pod Security controls and admission policies.
11. Do not store credentials in Git repositories.
12. Review audit logs and security events.

---
# 7. Health Checks and Probes

## 🩺 Why Are Probes Needed?

A container may be running even when its application is not ready to handle requests.

Kubernetes **probes** check whether an application has started, is healthy, and is ready to receive traffic.

The three main probes are:

1. Startup Probe
2. Liveness Probe
3. Readiness Probe

## 🩺 Startup Probe

A **startup probe** checks whether the application has finished starting. It is useful for apps that need more time to initialize.

When a startup probe is configured, liveness and readiness checks wait until the startup probe succeeds.

## 🩺 Liveness Probe

A **liveness probe** checks whether the container should be restarted. If it keeps failing past the configured threshold, kubelet restarts the container.

🔧 **Use Case:** Finding an application that is stuck or cannot recover by itself.

## 🩺 Readiness Probe

A **readiness probe** checks whether the application can receive traffic.

If it fails, the Pod is marked not ready and is normally removed from the set of endpoints receiving regular Service traffic. A readiness failure alone does not restart the container.

## 🩺 Probe Example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: probe-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: probe-demo
  template:
    metadata:
      labels:
        app: probe-demo
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
          startupProbe:
            httpGet:
              path: /
              port: 80
            failureThreshold: 30
            periodSeconds: 5
          readinessProbe:
            httpGet:
              path: /
              port: 80
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10
```

Commands:

```bash
kubectl apply -f probe-demo.yaml
kubectl describe deployment probe-demo
kubectl get pods
```

📌 **Important:** Probe endpoints should check the real health of the app. A badly designed liveness check can cause repeated restarts when the system is busy.

🎯 **Interview Answer:**
Startup probes check whether an app has started, liveness probes check whether its container should restart, and readiness probes check whether it should receive traffic.

---
# 8. Scheduling and Scaling

## 📍 Node Selector

A `nodeSelector` restricts a Pod to nodes that have the requested labels.

💡 **Example:**

```yaml
spec:
  nodeSelector:
    disktype: ssd
```

Add the label to a node:

```bash
kubectl label nodes <node-name> disktype=ssd
```

🎯 **Interview Answer:**
A nodeSelector places a Pod only on nodes with the specified labels.

## 📍 Node Affinity

**Node affinity** gives more control over which nodes can run a Pod. It supports rules that are required and rules that are preferred.

- **Required:** The Pod must match the rule to be scheduled on a node.
- **Preferred:** The Scheduler tries to follow the rule but can choose another suitable node.

🎯 **Interview Answer:**
Node affinity controls Pod placement using node labels and required or preferred rules.

## 📍 Taints and Tolerations

A **taint** tells Kubernetes to keep away Pods that do not tolerate it. A **toleration** allows a Pod to tolerate a matching taint, but it does not guarantee the Pod will run on that node.

Example taint:

```bash
kubectl taint nodes <node-name> dedicated=app:NoSchedule
```

Example toleration:

```yaml
tolerations:
  - key: dedicated
    operator: Equal
    value: app
    effect: NoSchedule
```

Common effects:

- **NoSchedule:** New Pods without a matching toleration are not scheduled on the node.
- **PreferNoSchedule:** Kubernetes tries to avoid that node for Pods without a matching toleration.
- **NoExecute:** Pods without a matching toleration may be evicted, and new ones without it are not scheduled there.

🎯 **Interview Answer:**
Taints keep Pods away from a node unless they have a matching toleration.

## 📍 Pod Affinity and Anti-Affinity

- **Pod affinity:** Tells Kubernetes to place a Pod near other matching Pods, either as a requirement or a preference.
- **Pod anti-affinity:** Tells Kubernetes to place a Pod away from matching Pods, either as a requirement or a preference.

Use cases:

- Keeping related workloads close together.
- Spreading replicas across different nodes.
- Reducing the effect of a node failure.

🎯 **Interview Answer:**
Pod affinity and anti-affinity control placement based on where other matching Pods are running.

## 📍 Topology Spread Constraints

Topology spread constraints help distribute Pods across groups of nodes, such as separate nodes or availability zones.

This can improve reliability by avoiding a situation where too many replicas run in one place.

💡 **Example:**

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels:
        app: web
```

This example asks Kubernetes to spread matching Pods more evenly across eligible nodes, based on the cluster's scheduling setup.

## PriorityClass

A **PriorityClass** sets a priority value for Pods. The Scheduler uses priority when deciding which Pods should be scheduled first. It can also affect preemption, where a lower-priority Pod may be removed to make room for a higher-priority one.

📌 **Important:** Priority does not add resources to the cluster. Use priorities carefully because they can affect other workloads.

## 📈 Horizontal Pod Autoscaler (HPA)

The **Horizontal Pod Autoscaler (HPA)** changes the number of Pod replicas based on configured metrics.

💡 **Example:**

```bash
kubectl autoscale deployment nginx-deployment --cpu-percent=60 --min=2 --max=10
```

Check the HPA:

```bash
kubectl get hpa
kubectl describe hpa
```

📌 **Important:** CPU-based HPA usually needs resource requests and a working metrics source, such as Metrics Server. HPA changes the number of Pod replicas; it does not directly add Worker Nodes.

## 📈 Vertical Pod Autoscaler (VPA)

The **Vertical Pod Autoscaler (VPA)** can suggest or change the CPU and memory requests for containers, depending on how it is installed and configured.

It focuses on the resources given to each container, while HPA mainly changes the number of replicas.

📌 **Important:** VPA is an extra component and may not be installed in every cluster. Plan carefully before using VPA and HPA together, especially if both use CPU or memory metrics.

## 📈 Cluster Autoscaling

**Cluster Autoscaling** changes the number of cluster nodes when the infrastructure and autoscaling tools support it.

It can add nodes when Pods cannot be scheduled because there is not enough capacity. It may also remove suitable underused nodes when it is safe to do so.

🎯 **Interview Answer:**
Cluster Autoscaling changes Worker Node capacity, while HPA changes the number of application Pod replicas.

---
# 9. Practical kubectl Commands

## 🔎 Cluster Information

```bash
kubectl version
kubectl cluster-info
kubectl get nodes
kubectl describe node <node-name>
```

## 📦 Pods

```bash
kubectl get pods
kubectl get pods -A
kubectl get pods -o wide
kubectl get pods --show-labels
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
kubectl exec -it <pod-name> -- sh
```

## 🚀 Deployments

```bash
kubectl get deployments
kubectl describe deployment <deployment-name>
kubectl scale deployment <deployment-name> --replicas=3
kubectl rollout status deployment/<deployment-name>
kubectl rollout history deployment/<deployment-name>
kubectl rollout undo deployment/<deployment-name>
```

## 🌐 Services

```bash
kubectl get services
kubectl describe service <service-name>
kubectl get endpointslices
```

## Configuration and Security

```bash
kubectl get configmaps
kubectl get secrets
kubectl get serviceaccounts
kubectl get roles
kubectl get rolebindings
```

## 🗂️ Namespaces

```bash
kubectl get namespaces
kubectl get pods -n <namespace>
kubectl get all -n <namespace>
```

## 📄 Events and Logs

```bash
kubectl get events
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
kubectl describe pod <pod-name>
```

## Resource Usage

```bash
kubectl top nodes
kubectl top pods
```

These commands need a working metrics source in the cluster.

## Apply and Validate YAML

```bash
kubectl apply -f deployment.yaml
kubectl diff -f deployment.yaml
kubectl apply --dry-run=client -f deployment.yaml
kubectl delete -f deployment.yaml
```

📌 **Important:** A client-side dry run checks the YAML locally. It does not prove that the live cluster can schedule or run the application.

## Kubeconfig and Contexts

A **kubeconfig** file stores cluster connection details and user authentication settings.

Commands:

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context <context-name>
kubectl config view
```

A context connects a cluster, a user, and sometimes a default Namespace.

Be careful when changing contexts. Your next command may affect a different cluster.

---
# 10. Complete Practical: Deploy an Application

## 🚀 Create a Deployment and Service

Save the following YAML as `app.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "64Mi"
            limits:
              cpu: "500m"
              memory: "128Mi"
---
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
```

## Apply the Manifest

```bash
kubectl apply -f app.yaml
```

## 🚀 Check the Deployment

```bash
kubectl get deployments
kubectl rollout status deployment/web-app
```

**Expected:** The Deployment should show two desired replicas. After the Pods start and become ready, it should show two available replicas.

## 📦 Check the Pods

```bash
kubectl get pods -o wide
kubectl get pods --show-labels
```

**Expected:** Two Pods should eventually become Running and Ready if the cluster has enough resources and can download the image.

## Check the Service

```bash
kubectl get service web-service
kubectl describe service web-service
kubectl get endpointslices
```

**Expected:** The Service should have endpoints for eligible backend Pods.

## Test the Application

Run this command:

```bash
kubectl port-forward service/web-service 8080:80
```

Keep that terminal open. In another terminal on the same computer, open:

```text
http://localhost:8080
```

If the Deployment is healthy and port forwarding works, you should see the NGINX welcome page.

## Scale the Application

```bash
kubectl scale deployment web-app --replicas=4
```

Verify:

```bash
kubectl get deployment web-app
kubectl get pods
```

**Expected:** Kubernetes should work toward keeping four replicas running.

## Update the Application Image

```bash
kubectl set image deployment/web-app nginx=nginx:1.28
```

Check:

```bash
kubectl rollout status deployment/web-app
kubectl rollout history deployment/web-app
```

The update will work only if the image is available and the new Pods start successfully.

## Roll Back

```bash
kubectl rollout undo deployment/web-app
```

Check:

```bash
kubectl rollout status deployment/web-app
kubectl rollout history deployment/web-app
```

## Clean Up

```bash
kubectl delete -f app.yaml
```

This deletes the Deployment and Service created by this manifest.

---
# 11. Troubleshooting

## 📦 Pod Pending

**Meaning:** Kubernetes has not been able to schedule the Pod or finish setting it up.

Possible causes:

- Not enough CPU or memory.
- Node selector or affinity rules do not match available nodes.
- The Pod does not tolerate a node taint.
- A PersistentVolumeClaim is not bound.
- Scheduling rules cannot be satisfied.

Commands:

```bash
kubectl describe pod <pod-name>
kubectl get nodes
kubectl get pvc
kubectl get events --sort-by=.metadata.creationTimestamp
```

Read the Events section to find the reported reason.

## 📥 ImagePullBackOff

**Meaning:** Kubernetes keeps failing to download the container image.

Possible causes:

- The image name is wrong.
- The image tag does not exist.
- Private registry credentials are missing or incorrect.
- There is a network problem.
- The registry is unavailable.

Command:

```bash
kubectl describe pod <pod-name>
```

Check the image name and tag, registry credentials, and Events.

## 🔁 CrashLoopBackOff

**Meaning:** The container starts, stops, and keeps getting restarted.

Possible causes:

- The application fails during startup.
- The command or arguments are wrong.
- Required configuration is missing.
- A dependency is not available.
- Startup or liveness probes fail.
- There is a bug in the application.

Commands:

```bash
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
kubectl describe pod <pod-name>
```

## OOMKilled

**Meaning:** The container was stopped because it ran out of memory or went over its memory limit.

Possible causes:

- The app needs more memory.
- The app has a memory leak.
- The memory limit is too low.
- The workload suddenly increased.

Commands:

```bash
kubectl describe pod <pod-name>
kubectl top pods
kubectl get pod <pod-name> -o yaml
```

Check the last termination state, exit code, resource limits, and memory usage.

## 📦 Pod Running but Not Ready

Possible causes:

- The readiness probe is failing.
- The application has not finished starting.
- A required dependency is unavailable.
- The application is overloaded.
- The probe uses the wrong path or port.

Commands:

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl get endpointslices
```

A Pod can be Running without being Ready to serve traffic.

## Service Not Working

Check these points:

1. Is the Service in the correct Namespace?
2. Does its selector match the Pod labels?
3. Are the Pods Ready?
4. Are `port` and `targetPort` correct?
5. Are there usable EndpointSlices?
6. Are NetworkPolicies or other network rules blocking traffic?
7. Is the application listening on the expected interface and port?

Commands:

```bash
kubectl describe service <service-name>
kubectl get pods --show-labels
kubectl get endpointslices
kubectl describe pod <pod-name>
```

## Node NotReady

Possible causes:

- The node has a connectivity problem.
- Kubelet is not working.
- The container runtime has a problem.
- The node has resource pressure.
- The underlying infrastructure has failed.

Commands:

```bash
kubectl get nodes
kubectl describe node <node-name>
kubectl get events
```

You may need access to the node itself and its system logs to investigate further.

## 🚀 Deployment Rollout Stuck

Possible causes:

- The image cannot be downloaded.
- Pods cannot be scheduled.
- Readiness probes keep failing.
- There are not enough resources.
- The application configuration is invalid.

Commands:

```bash
kubectl rollout status deployment/<deployment-name>
kubectl rollout history deployment/<deployment-name>
kubectl describe deployment <deployment-name>
kubectl get pods
kubectl get events
```

## 💾 PersistentVolumeClaim Pending

Possible causes:

- No suitable PV is available.
- The required or default StorageClass is missing.
- The storage provisioner is not working.
- The requested capacity or access mode cannot be provided.

Commands:

```bash
kubectl get pvc
kubectl describe pvc <pvc-name>
kubectl get pv
kubectl get storageclass
```

## 🛠️ Troubleshooting Method

Follow this order when finding a problem:

1. Check the status of the affected resource.
2. Describe the resource for more details.
3. Read recent Events.
4. Check application logs.
5. Check labels, selectors, ports, and endpoints.
6. Check resource requests, limits, and actual usage.
7. Check configuration, Secrets, probes, and storage.
8. Check node health and networking.
9. Fix the actual cause.
10. Check that the application recovered and keep monitoring it.

Do not delete resources immediately without first understanding the problem.

---
# 12. Important Interview Comparisons

## 📦 Pod vs Container

- **Container:** Runs an application process with its required dependencies.
- **Pod:** The Kubernetes unit that contains one or more containers.

## 🔢 ReplicaSet vs Deployment

- **ReplicaSet:** Keeps the required number of matching Pod replicas running.
- **Deployment:** Manages ReplicaSets and supports controlled updates and rollbacks.

## 📊 Deployment vs StatefulSet

- **Deployment:** Best for interchangeable replicas of stateless applications.
- **StatefulSet:** Best for applications that need stable Pod identities and often persistent storage.

## 🌐 Service vs Ingress

- **Service:** Gives clients a stable way to reach backend Pods.
- **Ingress:** Defines HTTP/HTTPS rules for outside traffic to reach Services through a compatible controller.

## 🌐 Ingress vs Gateway API

- **Ingress:** An established API for basic HTTP/HTTPS routing.
- **Gateway API:** A newer, more flexible set of resources for broader routing needs, when supported by an implementation.

## ⚙️ ConfigMap vs Secret

- **ConfigMap:** Stores non-sensitive configuration.
- **Secret:** Is designed for sensitive configuration and should be protected with proper access controls and encryption practices.

## Requests vs Limits

- **Requests:** Resource amounts used for scheduling and allocation decisions.
- **Limits:** Configured maximum resource usage for a container.

## 🩺 Liveness vs Readiness vs Startup Probe

- **Startup:** Checks whether the application has finished starting.
- **Liveness:** Checks whether the container should be restarted.
- **Readiness:** Checks whether the application should receive regular traffic.

## 📈 HPA vs Cluster Autoscaling

- **HPA:** Changes the desired number of Pod replicas.
- **Cluster Autoscaling:** Changes the number of Worker Nodes.

## 📍 Node Selector vs Affinity

- **Node Selector:** Matches simple node labels.
- **Node Affinity:** Supports more detailed required and preferred placement rules.

## Taints vs Tolerations

- **Taint:** Keeps away Pods that do not tolerate it.
- **Toleration:** Allows a Pod to tolerate a matching taint, but does not guarantee that it will be scheduled there.

## 🗃️ PV vs PVC vs StorageClass

- **PV:** Represents storage available to Kubernetes.
- **PVC:** Requests storage.
- **StorageClass:** Describes how a type of storage can be provisioned.

---
# 13. Quick Interview Questions and Answers

1. **What is Kubernetes?**
   Kubernetes is an open-source platform that automates deployment, scaling, and management of containerized applications.

2. **What is a Pod?**
   A Pod is Kubernetes' smallest deployable unit and contains one or more containers.

3. **What is a Deployment?**
   A Deployment manages stateless application replicas through ReplicaSets and supports updates and rollbacks.

4. **What is a ReplicaSet?**
   A ReplicaSet keeps the required number of matching Pod replicas running.

5. **What is a StatefulSet?**
   A StatefulSet manages applications that need stable Pod identities and often persistent storage.

6. **What is a DaemonSet?**
   A DaemonSet runs a Pod on each eligible node according to its scheduling rules.

7. **What is a Job?**
   A Job runs Pods to complete a task.

8. **What is a CronJob?**
   A CronJob creates Jobs according to a schedule.

9. **What is the API Server?**
   The API Server is the main entry point for Kubernetes API requests.

10. **What is etcd?**
    etcd is the key-value store Kubernetes uses to save cluster state.

11. **What is the Scheduler?**
    The Scheduler selects suitable nodes for Pods that have not been scheduled yet.

12. **What is the Controller Manager?**
    It runs controllers that work to make the actual state match the desired state.

13. **What is Kubelet?**
    Kubelet is the node agent that makes sure assigned Pods run according to their specifications.

14. **What is kube-proxy?**
    In clusters that use it, kube-proxy sets up network rules for Services.

15. **What is a Container Runtime?**
    It manages container images and runs containers on Worker Nodes.

16. **What is a Service?**
    A Service gives clients a stable way to reach backend Pods.

17. **What is a Namespace?**
    A Namespace groups and separates resources inside a cluster.

18. **What is a ConfigMap?**
    A ConfigMap stores non-sensitive application settings.

19. **What is a Secret?**
    A Secret is designed to store sensitive configuration.

20. **What is RBAC?**
    RBAC controls which identities can perform actions on Kubernetes resources.

21. **What is a ServiceAccount?**
    A ServiceAccount gives a workload an identity for using the Kubernetes API.

22. **What is a PersistentVolume?**
    A PersistentVolume represents storage available to workloads.

23. **What is a PVC?**
    A PVC is a request for storage.

24. **What is a StorageClass?**
    A StorageClass describes a type of storage and how it can be provisioned.

25. **What is Ingress?**
    Ingress defines HTTP/HTTPS routing rules for outside traffic to reach Services.

26. **What is Gateway API?**
    Gateway API provides flexible resources for configuring Kubernetes gateways and traffic routing.

27. **What is NetworkPolicy?**
    NetworkPolicy sets rules for allowed traffic to and from selected Pods.

28. **What is a readiness probe?**
    It checks whether a Pod should receive regular traffic.

29. **What is a liveness probe?**
    It checks whether a container should be restarted.

30. **What is a startup probe?**
    It checks whether an application has finished starting.

31. **What is HPA?**
    HPA adjusts the number of Pod replicas based on configured metrics.

32. **What is Cluster Autoscaling?**
    Cluster Autoscaling adjusts the number of Worker Nodes.

33. **What is a rolling update?**
    A rolling update replaces old application replicas with new ones gradually.

34. **What is a rollback?**
    A rollback returns a Deployment to an earlier revision.

35. **What is CrashLoopBackOff?**
    It is a displayed reason showing that a container keeps failing and being restarted.

36. **What is ImagePullBackOff?**
    It means Kubernetes keeps failing to download a required container image.

37. **What is OOMKilled?**
    It means a container was stopped because of an out-of-memory condition.

38. **Why use a Service if Pods already have IP addresses?**
    Pod IPs can change when Pods are replaced. A Service gives clients a stable endpoint.

39. **Why do we use resource requests?**
    Requests help Kubernetes decide where a Pod can be scheduled and how resources should be allocated.

40. **What is the difference between Docker and Kubernetes?**
    Docker is commonly used to build and run containers. Kubernetes manages containerized workloads across a cluster. They solve different but related problems.

---
# 14. Final Revision: How Everything Connects

1. A developer builds a container image.
2. The image is saved in a container registry.
3. A Deployment describes how many application replicas should run.
4. The API Server receives and processes the Deployment request.
5. Controllers create and manage ReplicaSets and Pods.
6. The Scheduler selects suitable Worker Nodes.
7. Kubelet and the container runtime start the containers.
8. Probes help check whether the app has started and is ready.
9. Services provide stable network access to eligible Pods.
10. Ingress or Gateway API can route external HTTP/HTTPS traffic when a compatible implementation is installed.
11. ConfigMaps and Secrets provide application configuration.
12. PVCs and StorageClasses can provide persistent storage.
13. Requests, limits, affinity, taints, and tolerations affect resource use and Pod placement.
14. HPA can change the number of Pod replicas, while Cluster Autoscaling can change node capacity.
15. Controllers keep working to make the actual state match the desired state.
16. Logs, Events, metrics, and resource descriptions help find and fix problems.

---

## 🌳 Final Kubernetes Study Tree

```text
KUBERNETES
├── 1. Kubernetes Fundamentals
├── 2. Kubernetes Architecture
├── 3. Kubernetes Objects and Workloads
├── 4. Kubernetes Networking
├── 5. Kubernetes Storage
├── 6. Configuration and Security
├── 7. Health Checks and Probes
├── 8. Scheduling and Scaling
├── 9. Practical kubectl Commands
├── 10. Complete Practical: Deploy an Application
├── 11. Troubleshooting
├── 12. Important Interview Comparisons
├── 13. Quick Interview Questions and Answers
└── 14. Final Revision: How Everything Connects
```

---

<p align="center"><b>🔥 Learn → Practice → Troubleshoot → Explain → Master Kubernetes</b></p>

<p align="center">🚀 Kubernetes | DevOps | Containers | Orchestration</p>
