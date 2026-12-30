# ☸️🚀 Kubernetes Complete Notes — Fundamentals to Hands-on Projects

<p align="center">

**Container Orchestration with Kubernetes**

![Kubernetes](https://img.shields.io/badge/Kubernetes-Container%20Orchestration-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![DevOps](https://img.shields.io/badge/DevOps-Learning-FF6F00?style=for-the-badge)
![YAML](https://img.shields.io/badge/YAML-Manifests-CB171E?style=for-the-badge)

</p>

> **🎯 Goal:** Learn Kubernetes fundamentals, architecture, workloads, networking, storage, configuration, hands-on projects, and interview concepts.
>
> **🧠 Memory Rule:** `Kubernetes = Container Orchestration`
>
> **📌 How to revise:** Focus on the **purpose**, **working flow**, **YAML configuration**, **kubectl commands**, and **troubleshooting** for each resource.

---
## 🧭 Table of Contents

- [1. 🌟 Introduction](#introduction)
- [2. 🏗️ Kubernetes Architecture & Components](#kubernetes-architecture)
- [3. 📝 YAML Manifests](#yaml-manifests)
- [4. 🗂️ Namespaces](#namespaces)
- [5. 📦 Pods](#pods)
- [6. 🚀 Deployments / ReplicaSets / StatefulSets](#workload-controllers)
- [7. 🌐 Services](#services)
- [8. 🚪 Ingress](#ingress)
- [9. 💾 Persistent Volumes and Persistent Volume Claims](#persistent-storage)
- [10. 🔐 Secrets and ConfigMaps](#configuration-and-secrets)
- [11. 🧩 Project — Microservices](#microservices-project)
- [12. 🛠️ Hands-on Projects and Revision](#hands-on-projects)
- [🧠 Final Revision Checklist](#final-revision-checklist)

---


## 🗺️ Kubernetes at a Glance

```text
Developer writes YAML manifests
             |
             v
       Kubernetes API
             |
             v
   Control Plane makes decisions
             |
             v
 Worker Nodes run application Pods
             |
             v
 Services / Ingress expose applications
```

> **💡 Easy Memory:** You declare the desired state; Kubernetes controllers continuously work to make the real state match it.

---

<a id="introduction"></a>

## 1. 🌟 Introduction

### 🌐 What Is Kubernetes?

**Kubernetes** (K8s) is an open-source **container orchestration** platform used to deploy, manage, scale, and maintain containerized applications.

When an application runs inside a container, we need a system to manage multiple containers, replace failed containers, distribute workloads across machines, and expose applications to users. Kubernetes automates many of these tasks.

**Example:** Suppose an application has a frontend, backend, and database. Kubernetes can manage their **deployment**, networking, scaling, and recovery.

### 🔄 What Is Container Orchestration?

Container orchestration is the automated management of containerized applications.

It helps with:

- Deploying containers across machines.
- Maintaining the required number of application instances.
- Restarting or replacing failed workloads.
- Scaling applications up or down.
- Connecting applications through networking.
- Managing configuration and persistent storage.
- Performing controlled application updates.

### ❓ Why Do We Need Kubernetes?

Consider an application running inside a Docker container on one server.

If the server fails, the application may become unavailable. If traffic increases, one container might not handle all requests. Managing many containers manually also becomes difficult.

Kubernetes helps solve these problems by managing application workloads through a **cluster**.

Important benefits:

- **Self-healing:** Restarts failed containers when appropriate and replaces failed **Pods** managed by workload controllers.
- **Scaling:** Increases or decreases the number of application replicas.
- **Service discovery:** Allows applications to discover and communicate with **Services**.
- **Load distribution:** Distributes **Service** traffic across eligible backend endpoints.
- **Rolling updates:** Updates applications gradually.
- **Configuration management:** Provides **ConfigMaps** and **Secrets** for application configuration.
- **Storage orchestration:** Connects workloads to persistent storage.
- **Declarative management:** Allows users to specify the **desired state**.

Kubernetes does not automatically fix every application error. For example, it cannot correct faulty application code or guarantee that a database can recover from corrupted data.

### ⚖️ Kubernetes vs Docker

| Docker | Kubernetes |
|---|---|
| Builds and runs containers | Orchestrates containerized workloads |
| Docker Engine runs containers | A cluster coordinates workloads across nodes |
| Can run containers on a single machine | Can manage workloads across multiple machines |
| Provides container images and runtime tools | Provides scheduling, reconciliation, Services, and workload management |
| Docker Compose can manage multi-container applications | Kubernetes manages distributed application workloads |

Docker and Kubernetes are not direct replacements for each other. Kubernetes needs a **container runtime** on its nodes, but that runtime does not have to be Docker Engine.

### 📚 Important Kubernetes Terminology

- **Cluster:** A group of machines managed as one Kubernetes environment.
- **Node:** A machine that participates in the cluster.
- **Control Plane:** Components responsible for cluster management and decision-making.
- **Pod:** The smallest deployable unit in Kubernetes.
- **Container:** The packaged application process running inside a container runtime.
- **Deployment:** Manages stateless application replicas and updates.
- **Service:** Provides a stable network endpoint for a group of Pods.
- **Manifest:** A configuration file describing a Kubernetes resource.
- **Namespace:** A way to organize namespaced resources inside a cluster.

---

<a id="kubernetes-architecture"></a>

## 2. 🏗️ Kubernetes Architecture & Components

### 🏗️ Kubernetes Cluster

A **Kubernetes** **cluster** consists of the **control plane** and **worker nodes**.

The control plane manages the cluster, while worker nodes run application workloads.

```text
                 Kubernetes Cluster
                         |
             +-----------+-----------+
             |                       |
        Control Plane            Worker Nodes
             |                       |
      +------+------+          +-----+------+
      | API Server  |          |   Node 1   |
      | etcd        |          | Pods       |
      | Scheduler   |          | Containers |
      | Controllers |          +------------+
      +-------------+          +------------+
                               |   Node 2   |
                               | Pods       |
                               +------------+
```

In local environments such as Kind, Kubernetes nodes may themselves run as containers on a single machine. Therefore, a cluster does not necessarily require multiple physical servers.

### 🧠 Control Plane Components

#### A. API Server

The **API Server** is the main entry point to the Kubernetes API.

When you execute:

```bash
kubectl get pods
```

`kubectl` communicates with the API Server to retrieve information about **Pods**.

Responsibilities:

- Receives Kubernetes API requests.
- Authenticates and authorizes requests.
- Applies admission control.
- Validates resource configurations.
- Coordinates persistence of cluster state through **etcd**.
- Provides the API used by controllers, schedulers, and other clients.

Most cluster operations interact with the API Server.

#### B. etcd

etcd is a distributed key-value store that stores Kubernetes cluster state and configuration.

It stores information about Kubernetes objects, such as **Deployments**, Pods, **Services**, and other cluster resources.

Important points:

- It is critical to the control plane.
- It stores cluster state, not application container images.
- Losing access to etcd can seriously affect cluster management.
- Backups are important for clusters that manage their own etcd.

#### C. Scheduler

The **Scheduler** decides which eligible **worker node** should run a newly created **Pod**.

It considers factors such as:

- **Resource requests**.
- Node availability.
- Node **selectors** and affinity.
- Taints and tolerations.
- Scheduling constraints.

Example: If a Pod requests 500 millicores of CPU and 512 MiB of memory, the scheduler evaluates nodes that can satisfy its resource and placement requirements.

The Scheduler selects a node; the **Kubelet** on that node then works to make the Pod run.

#### D. Controller Manager

The **Controller Manager** runs control loops that continuously compare the **desired state** with the observed state.

Example:

You create a **Deployment** with three replicas.

If one managed Pod disappears, the relevant controllers work to restore the required replica count.

Common controllers manage:

- Deployments and **ReplicaSets**.
- Nodes.
- Jobs.
- Endpoints and related resources.
- Other Kubernetes objects.

#### E. Cloud Controller Manager

The **Cloud Controller Manager** integrates Kubernetes with supported cloud-provider functionality.

Depending on the provider and configuration, it can manage:

- Cloud node information.
- Load balancers.
- Cloud routes.
- Integration with cloud infrastructure.

It is not present in every Kubernetes setup.

### 🖥️ Worker Node Components

#### A. Kubelet

The Kubelet is the node agent responsible for ensuring that the Pods assigned to its node run as specified.

Responsibilities:

- Receives Pod specifications.
- Works with the **container runtime**.
- Starts and monitors containers.
- Reports Pod and node status.
- Executes configured **health probes**.

#### B. Kube-proxy

**Kube-proxy** implements **Service** networking rules on many Kubernetes clusters.

Depending on the cluster networking implementation, it helps direct traffic toward the appropriate Service endpoints.

Some networking implementations replace or omit kube-proxy, so it is not mandatory in every cluster architecture.

#### C. Container Runtime

The container runtime runs containers.

Examples include:

- containerd
- CRI-O

Kubernetes communicates with compatible runtimes through the Container Runtime Interface (CRI).

### 🔄 What Happens When We Create a Deployment?

Suppose we apply this command:

```bash
kubectl apply -f deployment.yaml
```

The general workflow is:

1. `kubectl` sends the resource configuration to the API Server.
2. The API Server validates the request and processes admission controls.
3. The desired resource state is persisted.
4. The Deployment controller works toward the requested replica count.
5. A **ReplicaSet** is created or updated as needed.
6. The ReplicaSet controller creates Pods.
7. The Scheduler assigns unscheduled Pods to eligible nodes.
8. The Kubelet on each selected node works with the container runtime to start the containers.
9. Kubernetes reports the observed status of the resources.

This is a simplified workflow; several components may operate concurrently.

### 🎯 Desired State and Reconciliation

Kubernetes uses declarative configuration and **reconciliation** loops.

**Desired state:** What you want the cluster to maintain.

**Observed state:** What is currently happening in the cluster.

Example:

```yaml
spec:
  replicas: 3
```

This requests three replicas for the relevant Deployment.

If the actual number of managed Pods drops below the required number, Kubernetes controllers work to restore the desired state.

The exact recovery depends on the resource type, node conditions, available resources, and other constraints.

---

## 🔄 From YAML to a Running Application

```text
YAML Manifest
     |
     v
kubectl apply
     |
     v
API Server validates the request
     |
     v
Desired state is stored in etcd
     |
     v
Scheduler selects a node for a Pod
     |
     v
Kubelet asks the container runtime to run it
     |
     v
Controllers keep checking and reconciling state
```

---

<a id="yaml-manifests"></a>

## 3. 📝 YAML Manifests — Everything in Kubernetes Is a Manifest File

**Kubernetes** resources can be described using declarative **manifests**. However, not every operation or Kubernetes object is itself a **manifest** file.

### 🔹 What Is YAML?

**YAML** is a human-readable data serialization format used to represent structured configuration.

Kubernetes manifests commonly use `.yaml` or `.yml` extensions.

Example:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod

spec:
  containers:
    - name: nginx
      image: nginx:stable
      ports:
        - containerPort: 80
```

### 📚 Understanding the Main Fields

| Field | Purpose |
|---|---|
| `apiVersion` | Specifies the API group and version for the resource |
| `kind` | Specifies the resource type |
| `metadata` | Contains the name, namespace, labels, and annotations |
| `spec` | Describes the desired configuration |
| `status` | Reports the observed state, usually maintained by Kubernetes |

Most manifests you write specify `apiVersion`, `kind`, `metadata`, and `spec`. The `status` field is generally populated by Kubernetes.

### 📐 YAML Indentation

YAML uses indentation to represent structure. Use spaces consistently, not tabs.

Correct:

```yaml
spec:
  containers:
    - name: nginx
      image: nginx:stable
```

Incorrect indentation may cause YAML parsing errors or create an unintended structure.

### ⌨️ Essential kubectl Commands

Check the **cluster**:

```bash
kubectl cluster-info
kubectl get nodes
kubectl get namespaces
```

Create or update resources from a manifest:

```bash
kubectl apply -f pod.yaml
```

List resources:

```bash
kubectl get pods
kubectl get deployments
kubectl get services
```

Get detailed information:

```bash
kubectl describe pod nginx-pod
```

View logs:

```bash
kubectl logs nginx-pod
```

Delete resources described in a manifest:

```bash
kubectl delete -f pod.yaml
```

View the resource definition:

```bash
kubectl get pod nginx-pod -o yaml
```

Explain a resource field:

```bash
kubectl explain pod.spec
kubectl explain deployment.spec
```

### ⚖️ Imperative vs Declarative Management

**Imperative:** You directly specify the action to perform.

```bash
kubectl create deployment nginx --image=nginx:stable
kubectl scale deployment nginx --replicas=3
```

**Declarative:** You describe the **desired state** in a manifest.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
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

Apply it:

```bash
kubectl apply -f deployment.yaml
```

Declarative manifests are especially useful for version control, repeatability, and **CI/CD** workflows.

---

<a id="namespaces"></a>

## 4. 🗂️ Namespaces

### 🗂️ What Is a Namespace?

A **Namespace** logically organizes namespaced **Kubernetes** resources within a **cluster**.

**Namespaces** are useful for separating environments, teams, or application components.

For example:

```text
Kubernetes Cluster
|
+-- default
|   +-- nginx-pod
|
+-- development
|   +-- frontend
|   +-- backend
|
+-- production
    +-- frontend
    +-- backend
```

Namespaces do not automatically provide complete security isolation or separate physical infrastructure.

### 👀 View Namespaces

```bash
kubectl get namespaces
kubectl get ns
```

Common built-in namespaces include:

- `default`
- `kube-system`
- `kube-public`
- `kube-node-lease`

### 🛠️ Create a Namespace

```bash
kubectl create namespace development
```

Verify:

```bash
kubectl get namespaces
```

### 📦 Create a Resource in a Namespace

Using a command:

```bash
kubectl create deployment nginx \
  --image=nginx:stable \
  --namespace=development
```

Using a **manifest**:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: development
spec:
  containers:
    - name: nginx
      image: nginx:stable
```

Apply:

```bash
kubectl apply -f pod.yaml
```

### 🔎 Access Resources in a Namespace

```bash
kubectl get pods -n development
kubectl get deployments -n development
kubectl describe pod nginx-pod -n development
```

List **Pods** across all namespaces:

```bash
kubectl get pods --all-namespaces
```

Set the current context's default namespace:

```bash
kubectl config set-context --current --namespace=development
```

### ⚖️ Namespace-Scoped vs Cluster-Scoped Resources

Examples of namespace-scoped resources:

- Pods
- **Deployments**
- **Services**
- **ConfigMaps**
- **Secrets**

Examples of cluster-scoped resources:

- Nodes
- PersistentVolumes
- StorageClasses
- Namespaces
- ClusterRoles

Deleting a Namespace deletes the namespaced resources it contains. Do not delete a Namespace unless you intend to remove those resources.

---

<a id="pods"></a>

## 5. 📦 Pods

### 📦 What Is a Pod?

A **Pod** is the smallest deployable unit in **Kubernetes**.

A Pod contains one or more containers that share certain resources, including a network **namespace** and, when configured, shared volumes.

Containers in the same Pod can communicate through `localhost`.

A Pod receives a Pod IP, but this IP is not a stable application endpoint. **Pods** can be replaced, so **Services** are commonly used for stable networking.

### 🛠️ Create a Pod

Create `pod.yaml`:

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

Apply:

```bash
kubectl apply -f pod.yaml
```

Verify:

```bash
kubectl get pods
kubectl describe pod nginx-pod
```

### 🔄 Pod Lifecycle and Phases

Important Pod phases:

- **Pending:** The Pod has been accepted but is not yet running all required containers. It may be waiting for scheduling, image downloads, or other setup.
- **Running:** The Pod has been bound to a node and at least one container is running or starting/restarting.
- **Succeeded:** All containers have terminated successfully and will not be restarted.
- **Failed:** All containers have terminated, and at least one failed.
- **Unknown:** Kubernetes cannot determine the Pod's state, commonly due to communication problems.

`CrashLoopBackOff` is a container waiting reason, not a Pod phase.

### 🧩 Single-Container and Multi-Container Pods

A single-container Pod runs one application container.

A multi-container Pod can run closely related containers that need to share resources or lifecycle.

Examples:

- An application container and a logging sidecar.
- An application container and a proxy sidecar.

Do not put unrelated applications into the same Pod just because they can share a network namespace.

### ⌨️ Useful Pod Commands

```bash
kubectl get pods
kubectl get pods -o wide
kubectl describe pod nginx-pod
kubectl logs nginx-pod
kubectl logs nginx-pod -f
kubectl exec -it nginx-pod -- /bin/sh
kubectl delete pod nginx-pod
```

If a Pod has multiple containers, specify the container:

```bash
kubectl logs nginx-pod -c nginx
```

For a restarted container, view previous logs:

```bash
kubectl logs nginx-pod --previous
```

Not every image contains `/bin/sh` or diagnostic tools. A minimal container image may require a separate debugging approach.

### 🏷️ Labels and Selectors

**Labels** are key-value pairs attached to resources.

Example:

```yaml
metadata:
  labels:
    app: nginx
    environment: development
```

Select Pods by label:

```bash
kubectl get pods -l app=nginx
kubectl get pods -l environment=development
```

Services and workload controllers use **selectors** to identify related resources.

---

<a id="workload-controllers"></a>

## 6. 🚀 Deployments / ReplicaSets / StatefulSets

### ❓ Why Do We Need Workload Controllers?

Creating **Pods** directly is useful for learning, but standalone Pods are not automatically recreated by a **Deployment** or **ReplicaSet** controller if they disappear.

Workload controllers help maintain application workloads and their **desired state**.

### 🔁 ReplicaSet

A ReplicaSet maintains a specified number of matching **Pod** replicas.

If a ReplicaSet requires three replicas and one disappears, the controller works to create a replacement.

In normal application **deployments**, you usually create a Deployment rather than managing **ReplicaSets** directly.

### 🚀 Deployment

A Deployment manages ReplicaSets and provides controlled updates for stateless applications.

It supports:

- Replica management.
- **Rolling updates**.
- Rollbacks.
- Scaling.
- Declarative configuration.

Create `deployment.yaml`:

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

Important: The Deployment selector must match the **labels** in the Pod template.

Apply:

```bash
kubectl apply -f deployment.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get replicasets
kubectl get pods -l app=nginx
```

### 📈 Scaling a Deployment

Scale using a command:

```bash
kubectl scale deployment nginx-deployment --replicas=5
```

Check:

```bash
kubectl get deployment nginx-deployment
kubectl get pods -l app=nginx
```

You can also change `spec.replicas` in the **manifest** and apply it.

If a continuously running autoscaler manages the Deployment, manual replica changes may be overwritten by the autoscaler's desired state.

### 🔄 Rolling Updates

Update the container image:

```bash
kubectl set image deployment/nginx-deployment \
  nginx=nginx:1.28
```

Monitor the rollout:

```bash
kubectl rollout status deployment/nginx-deployment
kubectl rollout history deployment/nginx-deployment
```

The update strategy controls how old and new Pods are replaced.

A **rolling update** can help reduce downtime, but it does not guarantee zero downtime. Application readiness, available capacity, and the update configuration matter.

### ↩️ Rollback

```bash
kubectl rollout undo deployment/nginx-deployment
```

Check:

```bash
kubectl rollout history deployment/nginx-deployment
```

A rollback restores a previous Deployment revision when one is available. It does not reverse external database changes or application data migrations.

### 🗃️ StatefulSet

A **StatefulSet** manages applications that need stable identities or persistent storage associations.

Common use cases include certain database and clustered applications.

Features include:

- Stable Pod names.
- Ordered deployment and scaling behavior, depending on the configuration.
- Stable network identity when used with a suitable headless **Service**.
- **PersistentVolumeClaim** associations for storage.

Example:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: database
spec:
  clusterIP: None
  selector:
    app: database
  ports:
    - port: 5432
      targetPort: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: database
spec:
  serviceName: database
  replicas: 1
  selector:
    matchLabels:
      app: database
  template:
    metadata:
      labels:
        app: database
    spec:
      containers:
        - name: database
          image: postgres:17
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_DB
              value: appdb
            - name: POSTGRES_USER
              value: appuser
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: database-secret
                  key: password
          volumeMounts:
            - name: database-data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: database-data
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 5Gi
```

This example requires a `database-secret` **Secret** containing a `password` key and a suitable **StorageClass** or compatible storage provisioning configuration. A local Kind **cluster** does not automatically provide production-grade persistent storage.

The example demonstrates StatefulSet structure, not a complete production database configuration.

### ⏱️ DaemonSet, Job and CronJob

**DaemonSet:** Runs a Pod on each eligible node, commonly for logging or monitoring agents.

**Job:** Runs a task until it completes successfully according to the **Job**'s completion requirements.

**CronJob:** Creates Jobs on a scheduled basis.

Example **CronJob**:

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: hello-cron
spec:
  schedule: "*/5 * * * *"
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: hello
              image: busybox:1.36
              command:
                - /bin/sh
                - -c
                - echo "Hello from Kubernetes"
```

This schedule requests a Job every five minutes. Scheduling behavior and missed runs can be affected by cluster availability and CronJob settings.

---

## 🚦 How Application Traffic Reaches a Pod

```text
External Client
      |
      v
Ingress (HTTP/HTTPS routing, when configured)
      |
      v
Service (stable endpoint and traffic distribution)
      |
      v
Matching Pod IPs
      |
      v
Application Container
```

> **🧠 Remember:** **Ingress** handles configured HTTP/HTTPS routing; a Service provides a stable endpoint for a set of Pods. Ingress normally routes to a Service, not directly to individual Pods.

---

<a id="services"></a>

## 7. 🌐 Services

### 🌐 What Is a Service?

**Pods** can be replaced, and their IP addresses can change. A **Service** provides a stable network endpoint for accessing a group of Pods.

A Service typically selects Pods using **labels** and routes connections to eligible backend endpoints.

### 📚 Service Types

**ClusterIP**

- Default Service type.
- Exposes the Service on an internal **cluster** IP.
- Suitable for communication within the cluster.

**NodePort**

- Exposes a Service through a port on eligible cluster nodes.
- The usual default allocation range is 30000–32767, although it can be configured differently.

**LoadBalancer**

- Requests an external load balancer through supported infrastructure or a load-balancer implementation.
- Commonly used in cloud environments.

**ExternalName**

- Maps a Service name to an external **DNS** name using a CNAME response.
- Does not create the usual **Pod**-backed proxy endpoint.

### ClusterIP Example

Assume a **Deployment** has Pods labelled `app: nginx`.

Create `service.yaml`:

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

Apply:

```bash
kubectl apply -f service.yaml
```

Check:

```bash
kubectl get services
kubectl describe service nginx-service
kubectl get endpointslices
```

The selector must match the intended Pod labels. Otherwise, the Service may have no usable backend endpoints.

### NodePort Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-nodeport
spec:
  type: NodePort
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

Apply:

```bash
kubectl apply -f service-nodeport.yaml
```

In a conventional cluster with accessible node networking, traffic can be sent to an appropriate node address and port.

In Kind, a NodePort is not necessarily accessible from your host without appropriate port mappings or network configuration.

### LoadBalancer Example

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-loadbalancer
spec:
  type: LoadBalancer
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

A suitable cloud integration or load-balancer implementation must be present to provide external access. Otherwise, the external IP may remain pending.

### 🔎 Service Discovery and DNS

**Kubernetes** provides DNS-based Service discovery through cluster DNS.

A Service in the same **Namespace** can often be accessed by its Service name:

```text
http://nginx-service
```

A fully qualified Service DNS name follows this pattern:

```text
<service>.<namespace>.svc.cluster.local
```

For example:

```text
nginx-service.development.svc.cluster.local
```

The cluster domain may differ from `cluster.local`.

### ➡️ Service Traffic Flow

A simplified request path is:

```text
Client
  |
  v
Service
  |
  v
Service Networking
  |
  v
Eligible Pod Endpoint
```

The actual networking implementation depends on the cluster's CNI and Service dataplane.

---

<a id="ingress"></a>

## 8. 🚪 Ingress

### 🚪 What Is Ingress?

**Ingress** is a **Kubernetes** API resource that defines HTTP and HTTPS routing rules for external access to **Services**.

It can route traffic based on hostnames and URL paths.

Example:

```text
https://example.com/frontend  --> Frontend Service
https://example.com/backend   --> Backend Service
```

**Important:** Creating an Ingress resource alone does not provide routing. An **Ingress Controller** must implement the rules.

### 🧩 Ingress Components

- **Ingress resource:** Contains the desired routing configuration.
- **Ingress Controller:** Watches Ingress resources and configures the actual routing infrastructure.
- **Service:** Provides the backend endpoint for the application **Pods**.

### Example Ingress Manifest

The following example uses the widely supported `networking.k8s.io/v1` API. It assumes an Ingress Controller is installed and the `frontend-service` exists.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: frontend-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: example.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend-service
                port:
                  number: 80
```

Apply:

```bash
kubectl apply -f ingress.yaml
```

Verify:

```bash
kubectl get ingress
kubectl describe ingress frontend-ingress
```

The class name must match the installed controller's configuration.

### 🛣️ Host-Based and Path-Based Routing

Host-based routing:

```text
frontend.example.local --> Frontend
backend.example.local  --> Backend
```

Path-based routing:

```text
example.local/frontend --> Frontend
example.local/backend  --> Backend
```

Path-based routing may require application-aware path handling or rewriting, depending on the application and controller.

### ⚖️ Ingress vs Service

| Service | Ingress |
|---|---|
| Provides a stable endpoint for a group of Pods | Defines HTTP/HTTPS routing rules |
| Supports different Service types | Requires an Ingress Controller |
| Can support TCP or UDP Services depending on type and implementation | Standard Ingress focuses on HTTP and HTTPS |
| Commonly used for internal application communication | Commonly used for external web application routing |

Gateway API is a newer, more expressive option for many traffic-management use cases, but it is not required for the basic Ingress practical.

---

## 💾 Persistent Storage Relationship

```text
Application Pod
      |
      v
PersistentVolumeClaim (PVC)
      |
      v
PersistentVolume (PV)
      |
      v
Underlying Storage
```

> **📌 Easy Memory:** The **Pod** uses a **PVC**; the PVC requests storage; the **PV** represents the storage resource made available to the **cluster**.

---

<a id="persistent-storage"></a>

## 9. 💾 Persistent Volumes and Persistent Volume Claims

### ❓ Why Do We Need Persistent Storage?

A container's writable filesystem is not a reliable place for data that must survive replacement of the container or **Pod**.

Databases and stateful applications often require persistent storage.

Example:

If a database stores important records inside a container's writable layer and that container is replaced, the data may be lost.

Persistent storage allows data to survive beyond the lifecycle of an individual container or Pod, depending on the storage system and configuration.

### 💾 Volumes

A Volume makes storage available to containers in a Pod.

Common Volume types include:

- `emptyDir`: Temporary storage associated with a Pod's lifetime.
- `hostPath`: Mounts a path from the node's filesystem; requires special care and is generally unsuitable as a portable production-storage solution.
- **PersistentVolume**-backed storage: Provides storage managed through **Kubernetes**' storage abstractions.

### 📦 PersistentVolume (PV)

A PersistentVolume represents a piece of storage made available to the **cluster**.

It may be provisioned statically by an administrator or dynamically through a **StorageClass** and compatible storage provisioner.

### 📝 PersistentVolumeClaim (PVC)

A **PersistentVolumeClaim** is a request for storage.

A workload references the **PVC**, and Kubernetes attempts to bind it to suitable storage.

### 🗄️ StorageClass

A StorageClass defines a class of storage and may specify a provisioner and storage parameters.

Dynamic provisioning allows Kubernetes to request storage automatically when a matching PVC is created.

### 🔗 PV and PVC Relationship

```text
Application Pod
      |
      v
PersistentVolumeClaim (PVC)
      |
      v
PersistentVolume (PV)
      |
      v
Actual Storage System
```

### Example PVC

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

Apply:

```bash
kubectl apply -f pvc.yaml
```

Check:

```bash
kubectl get pvc
kubectl get pv
kubectl describe pvc app-data
kubectl get storageclass
```

The PVC may remain `Pending` if no suitable **PV** or dynamic provisioner is available.

### Important Storage Concepts

**Access modes:**

- `ReadWriteOnce` (RWO): The volume can be mounted read-write by a single node at a time, subject to driver behavior.
- `ReadOnlyMany` (ROX): The volume can be mounted read-only by multiple nodes, if supported.
- `ReadWriteMany` (RWX): The volume can be mounted read-write by multiple nodes, if supported.
- `ReadWriteOncePod` (RWOP): Restricts read-write mounting to a single Pod, when supported by the driver and Kubernetes version.

These modes do not guarantee that every storage backend supports the requested behavior.

**Reclaim policies:**

- `Retain`: Preserves the PV and underlying storage for manual recovery or cleanup.
- `Delete`: Allows the associated provisioner to delete the storage asset when the PV is released, if supported.

The policy and storage implementation determine what happens to the underlying data. Always verify retention and backup requirements before deleting storage resources.

---

<a id="configuration-and-secrets"></a>

## 10. 🔐 Secrets and ConfigMaps

### ⚙️ What Is a ConfigMap?

A **ConfigMap** stores non-confidential configuration separately from an application image.

Examples:

- Application settings.
- Feature flags.
- Environment names.
- Non-sensitive configuration files.

This allows configuration to change without rebuilding the container image.

### Create a ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "development"
  LOG_LEVEL: "info"
```

Apply:

```bash
kubectl apply -f configmap.yaml
```

Verify:

```bash
kubectl get configmaps
kubectl describe configmap app-config
```

### Use a ConfigMap in a Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: config-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["/bin/sh", "-c", "env && sleep 3600"]
      envFrom:
        - configMapRef:
            name: app-config
```

Apply and inspect:

```bash
kubectl apply -f config-pod.yaml
kubectl logs config-demo
```

**ConfigMaps** can also be mounted as files. Environment variables in existing containers do not automatically update when the ConfigMap changes; a restart or rollout may be required.

### 🔐 What Is a Secret?

A **Secret** stores sensitive configuration, such as credentials or tokens, separately from an application image.

**Kubernetes** **Secrets** are not automatically secure merely because they are a separate resource. By default, their values are base64-encoded in **YAML** representation, not encrypted by base64.

Use appropriate RBAC, encryption at rest, restricted access, and secret-management practices.

### Create a Secret

```bash
kubectl create secret generic database-secret \
  --from-literal=password='replace-with-a-strong-password'
```

Verify its metadata:

```bash
kubectl get secrets
kubectl describe secret database-secret
```

Avoid exposing secret values through terminal recordings, source control, logs, or command histories.

### Use a Secret in a Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: secret-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["/bin/sh", "-c", "echo 'Application started' && sleep 3600"]
      env:
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: database-secret
              key: password
```

Apply:

```bash
kubectl apply -f secret-pod.yaml
```

Do not print the password into application logs as a way of verifying it.

### ⚖️ ConfigMap vs Secret

| ConfigMap | Secret |
|---|---|
| Stores non-sensitive configuration | Stores sensitive configuration |
| Values are stored as ordinary data | Values are often represented using base64 encoding |
| Used for application settings | Used for passwords, tokens, and credentials |
| Requires appropriate access controls | Requires strict access controls and additional security measures |

---

<a id="microservices-project"></a>

## 11. 🧩 Project — Microservices (3-tier / 4 microservices)

### 🎯 Project Objective

Deploy a multi-tier or microservices application on **Kubernetes** and understand how its components communicate.

A typical three-tier architecture contains:

1. Presentation layer (frontend).
2. Application layer (backend).
3. Data layer (database).

A four-microservice project may contain a frontend, API **service**, authentication service, and database service, depending on the application design.

The exact architecture depends on the application; not every project needs a database per microservice or the same number of **Services**.

### 🏗️ Example Architecture

```text
                    User
                     |
                     v
               Ingress Controller
                     |
                     v
              Frontend Service
                     |
                     v
              Frontend Deployment
                     |
                     v
                Backend Service
                     |
                     v
               Backend Deployment
                 /          \
                v            v
       Authentication     Database
          Service          Service
                             |
                             v
                       Persistent Storage
```

This is an illustrative architecture. A real project may use separate Services for each microservice and a different database arrangement.

### 🔄 Implementation Workflow

**Step 1: Prepare the cluster**

```bash
kubectl cluster-info
kubectl get nodes
kubectl get namespaces
```

**Step 2: Organize the application**

Create a dedicated **Namespace**:

```bash
kubectl create namespace microservices
```

**Step 3: Prepare application images**

Build and test the frontend and backend images.

Push them to an accessible container registry, or load the images into a local Kind **cluster**.

Ensure Kubernetes nodes can pull the images.

**Step 4: Create configuration resources**

Use **ConfigMaps** for non-sensitive settings and **Secrets** for credentials.

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=development \
  -n microservices
```

Create the database **Secret** using a secure method appropriate for your environment.

**Step 5: Deploy application components**

Create **Deployments** for the frontend and backend, with suitable replica counts, image names, ports, resource settings, and **health probes**.

For a stateful database, select a suitable database **deployment** strategy and persistent storage configuration.

**Step 6: Create Services**

Create internal Services for components that need stable endpoints.

For example:

```text
frontend-service
backend-service
auth-service
database-service
```

Service names should match the names used by the application configuration.

**Step 7: Configure Ingress**

Install a suitable **Ingress Controller** and configure external HTTP/HTTPS routing to the frontend or other intended entry points.

Do not expose databases publicly unless there is a specific, carefully secured requirement.

**Step 8: Configure persistent storage**

Create PVCs and verify that they bind successfully before relying on the database storage.

**Step 9: Verify communication**

```bash
kubectl get all -n microservices
kubectl get pvc -n microservices
kubectl get ingress -n microservices
kubectl get endpointslices -n microservices
```

Test application connectivity from the appropriate **Pods** or through the intended external endpoint.

**Step 10: Troubleshoot**

```bash
kubectl get pods -n microservices
kubectl describe pod <pod-name> -n microservices
kubectl logs <pod-name> -n microservices
kubectl get events -n microservices --sort-by=.metadata.creationTimestamp
```

Confirm that the application can start, reach its dependencies, and serve requests correctly.

### ✅ Project Completion Checklist

- [ ] All required **Pods** are running and ready.
- [ ] **Services** have the expected endpoints.
- [ ] Frontend and backend communicate successfully.
- [ ] Database connectivity works.
- [ ] Persistent data survives the intended **Pod** replacement test.
- [ ] **ConfigMaps** and **Secrets** are correctly referenced.
- [ ] **Ingress** routing works from the intended client network.
- [ ] **Health probes** behave correctly.
- [ ] Logs and events can be used to diagnose errors.
- [ ] The project can be redeployed from version-controlled **manifests**.

---

<a id="hands-on-projects"></a>

## 12. 🛠️ Hands-on Projects and Revision

### ☸️ Create a Kind Cluster

Kind (**Kubernetes** in Docker) runs Kubernetes nodes as containers. It is useful for local development, learning, and repeatable testing.

Install Docker, **kubectl**, and Kind according to their official installation instructions.

Check the tools:

```bash
docker --version
kubectl version --client
kind version
```

Create a **cluster**:

```bash
kind create cluster --name kubernetes-cluster
```

Verify:

```bash
kind get clusters
kubectl cluster-info --context kind-kubernetes-cluster
kubectl get nodes
```

Kind uses Docker containers as nodes. Its networking and **LoadBalancer** behavior differ from a typical cloud-hosted Kubernetes cluster.

### 🚀 Deploy a Containerized Application

Create `deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 2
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

Apply:

```bash
kubectl apply -f deployment.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get replicasets
kubectl get pods -o wide
```

The **Deployment** controller maintains the desired replica count.

### 🌐 Expose the Application Through a Service

Create `service.yaml`:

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

Apply and verify:

```bash
kubectl apply -f service.yaml
kubectl get service nginx-service
kubectl get endpointslices
```

Test access locally using port forwarding:

```bash
kubectl port-forward service/nginx-service 8080:80
```

While the command runs, open `http://localhost:8080` on the same machine where the port-forward is running.

### 🚪 Configure Ingress

Install an **Ingress Controller** compatible with your Kind cluster and follow its documented installation and networking instructions.

Create an **Ingress** resource that routes a hostname to `nginx-service`.

Verify:

```bash
kubectl get ingress
kubectl describe ingress <ingress-name>
```

Configure local hostname resolution and any required Kind port mappings according to your chosen controller. An Ingress resource without a working controller and network path will not make the application accessible by itself.

### 🔐 Use ConfigMaps and Secrets

Create a **ConfigMap**:

```bash
kubectl create configmap app-config \
  --from-literal=APP_ENV=development
```

Create a **Secret**:

```bash
kubectl create secret generic app-secret \
  --from-literal=APP_PASSWORD='replace-with-a-strong-password'
```

Reference them from a **Pod** or Deployment using `env`, `envFrom`, or volume mounts.

Do not commit real credentials to a Git repository.

### 💾 Deploy a Database With Persistent Storage

The steps are:

1. Confirm that a suitable **StorageClass** or **PV** is available.
2. Create a **PVC** or a **StatefulSet** with `volumeClaimTemplates`.
3. Create a Secret for the database credentials.
4. Deploy the database using a suitable database image and configuration.
5. Create an internal **Service** for database access.
6. Verify that the PVC is bound and mounted.
7. Insert test data.
8. Test data persistence across the intended Pod replacement scenario.

Useful commands:

```bash
kubectl get statefulsets
kubectl get pods
kubectl get pvc
kubectl get pv
kubectl describe pvc <pvc-name>
kubectl logs <database-pod>
```

For a Kind learning environment, confirm that a compatible storage provisioner is available. A PVC can remain pending if the cluster has no suitable storage provisioner or PV.

### 🩺 Configure Health Probes and Resource Limits

A probe example:

```yaml
readinessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 5
  periodSeconds: 10

livenessProbe:
  httpGet:
    path: /
    port: 80
  initialDelaySeconds: 10
  periodSeconds: 20

resources:
  requests:
    cpu: "100m"
    memory: "64Mi"
  limits:
    cpu: "500m"
    memory: "128Mi"
```

Place these fields under the appropriate container in the Pod template.

- **Readiness probe:** Determines whether the container should receive traffic through readiness-aware endpoints.
- **Liveness probe:** Determines whether Kubernetes should restart the container after repeated probe failures.
- **Startup probe:** Gives slow-starting applications additional time to initialize before liveness checks take effect.
- **Requests:** Used for scheduling and resource allocation decisions.
- **Limits:** Restrict resource consumption according to the resource and runtime behavior.

Incorrect probes can cause unnecessary restarts or prevent an otherwise healthy application from receiving traffic.

### 📈 Implement Scaling and Rolling Updates

Scale:

```bash
kubectl scale deployment nginx-deployment --replicas=4
```

Update:

```bash
kubectl set image deployment/nginx-deployment \
  nginx=nginx:1.28
```

Monitor:

```bash
kubectl rollout status deployment/nginx-deployment
kubectl rollout history deployment/nginx-deployment
```

Rollback:

```bash
kubectl rollout undo deployment/nginx-deployment
```

Verify the number and readiness of the resulting **Pods**.

### 🛠️ Troubleshoot Intentionally Broken Workloads

**Pod remains Pending**

```bash
kubectl describe pod <pod-name>
kubectl get events --sort-by=.metadata.creationTimestamp
```

Investigate scheduling constraints, insufficient resources, unbound PVCs, and other events.

**ImagePullBackOff**

```bash
kubectl describe pod <pod-name>
```

Check the image name, tag, registry access, and image pull credentials.

**CrashLoopBackOff**

```bash
kubectl logs <pod-name>
kubectl logs <pod-name> --previous
kubectl describe pod <pod-name>
```

Check application errors, startup commands, configuration, permissions, and probe failures.

**Service has no endpoints**

```bash
kubectl get service <service-name> -o yaml
kubectl get pods --show-labels
kubectl get endpointslices
```

Check the Service selector, Pod **labels**, readiness, and port configuration.

**Ingress does not work**

```bash
kubectl get ingress
kubectl describe ingress <ingress-name>
kubectl get services
kubectl get pods -A
```

Check the Ingress Controller, IngressClass, hostname resolution, network access, backend Service, and endpoint readiness.

**Pod is OOMKilled**

```bash
kubectl describe pod <pod-name>
kubectl top pod
kubectl top node
```

Investigate memory usage, configured limits, and application behavior. The Metrics Server must be installed and working for `kubectl top` to return resource metrics.

### 🔁 Build an End-to-End CI/CD Deployment

A typical workflow:

```text
Developer
   |
   v
Git Repository
   |
   v
CI Pipeline
   |
   +--> Test Application
   |
   +--> Build Container Image
   |
   +--> Scan and Tag Image
   |
   v
Container Registry
   |
   v
Deployment Pipeline / GitOps
   |
   v
Kubernetes Cluster
   |
   v
Application Verification
```

Typical steps:

1. Commit code and Kubernetes **manifests** to Git.
2. Run automated tests.
3. Build the container image.
4. Scan the image and its dependencies.
5. Tag the image with a traceable version.
6. Push the image to a registry.
7. Update the Kubernetes manifests or Helm values.
8. Deploy using a controlled pipeline or GitOps controller.
9. Verify rollout status and application health.
10. Roll back or remediate if verification fails.

Use scoped credentials and least-privilege permissions for the pipeline.

### 🎤 Interview Questions and Concept Comparisons

**Q1. What is Kubernetes?**

An open-source **container orchestration** platform for managing containerized workloads.

**Q2. What is a Pod?**

The smallest deployable Kubernetes unit, containing one or more closely related containers.

**Q3. What is the difference between a Pod and a Deployment?**

A Pod represents a workload instance. A Deployment manages **ReplicaSets** and maintains a desired number of application replicas with update and rollback capabilities.

**Q4. What is the difference between a Deployment and a StatefulSet?**

**Deployments** are commonly used for stateless applications. **StatefulSets** are designed for workloads that need stable Pod identities and storage associations.

**Q5. Why do we need a Service?**

A Service provides a stable network endpoint for a set of Pods, whose individual IP addresses can change.

**Q6. What is the difference between ClusterIP, NodePort, and LoadBalancer?**

**ClusterIP** provides an internal endpoint; **NodePort** exposes a Service through a node port; LoadBalancer requests an external load-balancing implementation when supported.

**Q7. What is Ingress?**

An API resource defining HTTP/HTTPS routing rules. It requires a compatible Ingress Controller to implement those rules.

**Q8. What is the difference between PV and PVC?**

A PV represents storage available to the cluster. A PVC requests storage for a workload.

**Q9. What is the difference between ConfigMap and Secret?**

**ConfigMaps** store non-sensitive configuration. **Secrets** are intended for sensitive configuration and require appropriate security controls.

**Q10. What is a Namespace?**

A logical grouping mechanism for namespaced Kubernetes resources.

**Q11. What happens when a Pod managed by a Deployment fails?**

The relevant controllers attempt to restore the desired replica count, assuming the cluster has the necessary resources and can schedule a replacement.

**Q12. What is a rolling update?**

A Deployment update strategy that gradually replaces old Pods with new ones according to its rollout settings.

**Q13. What is self-healing in Kubernetes?**

Kubernetes controllers and node agents work to restore the declared workload state when supported failures occur.

**Q14. What is the difference between readiness and liveness probes?**

Readiness determines whether a container is ready to receive traffic. Liveness detects certain unhealthy conditions that can trigger a container restart.

**Q15. What is CrashLoopBackOff?**

A waiting condition indicating that a container has repeatedly failed and Kubernetes is delaying another restart attempt.

**Q16. What is a StatefulSet used for?**

Managing workloads that need stable identities, predictable Pod naming, or persistent storage associations.

**Q17. What is a ReplicaSet?**

A controller that maintains a specified number of matching Pod replicas.

**Q18. What is the role of etcd?**

It stores Kubernetes cluster state and configuration as a key-value store.

**Q19. What does the Scheduler do?**

It selects an eligible node for an unscheduled Pod.

**Q20. What is the difference between imperative and declarative management?**

**Imperative management** specifies an action to perform. **Declarative management** specifies the desired resource state, which Kubernetes works to maintain.

---

---

<a id="final-revision-checklist"></a>

## 🧠 Final Revision Checklist

Before considering these notes complete, make sure you can explain and practically use:

- [ ] **Kubernetes** architecture and components.
- [ ] **YAML** **manifests** and **kubectl** commands.
- [ ] **Namespaces**, **Pods**, **Deployments**, **ReplicaSets**, and **StatefulSets**.
- [ ] **Services** and **Ingress**.
- [ ] PVs, PVCs, and StorageClasses.
- [ ] **ConfigMaps** and **Secrets**.
- [ ] **Health probes** and resource management.
- [ ] **Rolling updates**, scaling, and rollbacks.
- [ ] Basic troubleshooting with logs, events, and `describe`.
- [ ] A multi-tier or microservices **deployment**.
- [ ] An end-to-end **CI/CD** workflow.

**Study rule:** For every topic, understand what it is, why it is needed, how it works, how to configure it, and how to troubleshoot it. Being able to reproduce the practicals independently is more valuable than memorizing the notes alone.
