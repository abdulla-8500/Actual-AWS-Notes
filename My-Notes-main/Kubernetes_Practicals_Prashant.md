# Kubernetes Hands-On Practicals — Complete Setup to Storage

A step-by-step practical README following the learning sequence of **Kubernetes for Beginners in One Video — MPrashant**.

This version keeps the setup details as well as the practical commands: **what you need, why you need it, how to install it on Windows, how to verify it, and how to run each Kubernetes practical**.

> **Important**
> - The main setup instructions below are for **Windows 10/11 with PowerShell**.
> - Run installation commands in **PowerShell as Administrator** where mentioned.
> - Replace placeholders such as `<your-dockerhub-username>` and `<pod-name>` with your actual values.
> - Keep Docker Desktop running when using Minikube with the Docker driver.
> - These are learning-lab steps, not a production-ready Kubernetes setup.

## Table of Contents

1. [What we are setting up](#1-what-we-are-setting-up)
2. [Requirements before installation](#2-requirements-before-installation)
3. [Install Chocolatey](#3-install-chocolatey)
4. [Install Docker Desktop](#4-install-docker-desktop)
5. [Install kubectl using Chocolatey](#5-install-kubectl-using-chocolatey)
6. [Install Minikube using Chocolatey](#6-install-minikube-using-chocolatey)
7. [Install Node.js, npm, and an editor](#7-install-nodejs-npm-and-an-editor)
8. [Verify all installations](#8-verify-all-installations)
9. [Start Kubernetes with Minikube](#9-start-kubernetes-with-minikube)
10. [Practical 1 — Deploy Nginx and expose it](#10-practical-1--deploy-nginx-and-expose-it)
11. [Practical 2 — Create a React app and Docker image](#11-practical-2--create-a-react-app-and-docker-image)
12. [Practical 3 — Deploy the custom app to Kubernetes](#12-practical-3--deploy-the-custom-app-to-kubernetes)
13. [Practical 4 — Rolling updates and rollback](#13-practical-4--rolling-updates-and-rollback)
14. [Practical 5 — Self-healing and scaling](#14-practical-5--self-healing-and-scaling)
15. [Practical 6 — Deployment and Service using YAML](#15-practical-6--deployment-and-service-using-yaml)
16. [Practical 7 — Multi-container Pod: Node.js and MongoDB](#16-practical-7--multi-container-pod-nodejs-and-mongodb)
17. [Practical 8 — Separate app and database with ConfigMap](#17-practical-8--separate-app-and-database-with-configmap)
18. [Practical 9 — PersistentVolume and PersistentVolumeClaim](#18-practical-9--persistentvolume-and-persistentvolumeclaim)
19. [Practical 10 — Direct hostPath storage](#19-practical-10--direct-hostpath-storage)
20. [Troubleshooting checklist](#20-troubleshooting-checklist)
21. [Quick command reference](#21-quick-command-reference)
22. [Official documentation](#22-official-documentation)

---

## 1. What we are setting up

The local learning environment uses these tools:

| Tool | Why it is needed |
|---|---|
| **Chocolatey** | Windows package manager; makes it easier to install tools from PowerShell. |
| **Docker Desktop** | Runs Docker containers and can provide the container runtime Minikube uses locally. |
| **kubectl** | Command-line tool used to communicate with the Kubernetes API server. |
| **Minikube** | Runs a local Kubernetes cluster on your computer for practice. |
| **Node.js and npm** | Needed to create and run the React demo application used in the Docker practical. |
| **Visual Studio Code** (optional) | Convenient editor for `Dockerfile`, JavaScript, and Kubernetes YAML files. |
| **Docker Hub account** | Stores the custom image so Kubernetes can pull it. |

### How the pieces work together

1. You create an application.
2. Docker packages it into an **image**.
3. You push the image to **Docker Hub**.
4. Minikube runs a local **Kubernetes cluster**.
5. `kubectl` sends commands to that cluster.
6. Kubernetes runs the image in a **Pod**; a **Deployment** manages Pods and a **Service** provides a network endpoint.

## 2. Requirements before installation

Before starting, check the following:

- A supported Windows 10/11 64-bit computer.
- Administrator access for installing Windows software and Chocolatey.
- Internet access to download installers and container images.
- Virtualization enabled in BIOS/UEFI if required by your chosen local runtime.
- Enough free disk space for Docker images, Node dependencies, and the local cluster.
- A Docker Hub account for pushing your custom image.

**Recommended order:** Chocolatey → Docker Desktop → `kubectl` → Minikube → Node.js/npm → verification → start the cluster.

> Docker Desktop setup can require WSL 2 and/or Windows virtualization features. Follow the official Docker installation guide for your Windows edition and current system state. Do not blindly enable or change BIOS/Windows settings if you are unsure.

## 3. Install Chocolatey

### What is Chocolatey?

**Chocolatey** is a package manager for Windows. Instead of downloading and installing every tool manually, you can use commands such as `choco install kubernetes-cli` to install software.

### Step 1 — Open Administrator PowerShell

1. Open the Windows Start menu.
2. Search for **PowerShell**.
3. Right-click **Windows PowerShell** or **PowerShell**.
4. Select **Run as administrator**.

### Step 2 — Check whether Chocolatey is already installed

```powershell
choco --version
```

If it prints a version number, Chocolatey is already available; move to the next section.

If PowerShell says `choco` is not recognized, install Chocolatey using its official instructions:

**Official guide:** https://chocolatey.org/install

The official install process may require a PowerShell command that downloads and runs the installer. Use the command currently shown on the official page rather than copying an old command from an unrelated website.

### Step 3 — Reopen PowerShell and verify

After installation, close and reopen **Administrator PowerShell**, then run:

```powershell
choco --version
```

You should see the installed version. If not, check the official installation troubleshooting instructions before continuing.

## 4. Install Docker Desktop

### Why do we need Docker?

Docker builds and runs container images. In this tutorial, you will build a custom React image and Minikube will run application images as Kubernetes workloads.

### Install

1. Open the official page: https://docs.docker.com/desktop/setup/install/windows-install/
2. Download the correct Docker Desktop installer for your system.
3. Run the installer and follow its prompts.
4. Use the WSL 2 backend if it is supported and recommended for your machine.
5. Restart Windows if the installer asks you to.
6. Open **Docker Desktop** and wait until it reports that Docker is running.

If Docker asks you to install or update WSL, follow Microsoft's official instructions: https://learn.microsoft.com/windows/wsl/install

### Verify Docker

Open a new PowerShell window:

```powershell
docker --version
docker version
docker info
```

- `docker --version` prints the client version.
- `docker version` should show client and server information.
- `docker info` shows details about the Docker engine.

If `docker version` cannot connect to the daemon, make sure Docker Desktop is open and fully started.

## 5. Install kubectl using Chocolatey

### What is kubectl?

`kubectl` is the command-line client used to create, inspect, update, and delete Kubernetes resources. It talks to the Kubernetes API server using the cluster configuration in your kubeconfig file.

In **Administrator PowerShell**, run:

```powershell
choco install kubernetes-cli
```

Confirm the installation if prompted. Then open a new PowerShell window and verify:

```powershell
kubectl version --client
```

The command should print the client version.

Official documentation: https://kubernetes.io/docs/tasks/tools/

## 6. Install Minikube using Chocolatey

### What is Minikube?

Minikube creates a Kubernetes cluster locally on your computer. It is useful for learning and testing without needing a cloud cluster.

In **Administrator PowerShell**, run:

```powershell
choco install minikube
```

Confirm the installation if prompted. Open a new PowerShell window and verify:

```powershell
minikube version
```

Official documentation: https://minikube.sigs.k8s.io/docs/start/

> **Driver note:** This guide uses Docker Desktop as the local container runtime. Minikube's driver choice depends on your system and current setup. If Minikube recommends or requires a specific driver, consult the official Minikube driver documentation instead of guessing.

## 7. Install Node.js, npm, and an editor

### Why Node.js and npm?

The tutorial uses a React application as an example workload. Node.js runs the development server, and npm installs the JavaScript dependencies.

1. Open https://nodejs.org/
2. Download and install a current **LTS** release suitable for your system.
3. Reopen PowerShell.
4. Verify:

```powershell
node -v
npm -v
npx -v
```

`node -v` prints the Node.js version; `npm -v` prints npm's version.

Install Visual Studio Code if you want a convenient editor: https://code.visualstudio.com/

Create a Docker Hub account if you do not already have one: https://hub.docker.com/

## 8. Verify all installations

Open a new PowerShell window and run:

```powershell
choco --version
docker --version
docker version
kubectl version --client
minikube version
node -v
npm -v
```

Do not proceed until the required commands work. Docker Desktop must also be running.

## 9. Start Kubernetes with Minikube

### Start the local cluster

```powershell
minikube start --driver=docker
```

This explicitly asks Minikube to use Docker as its driver. If your installation uses a different supported driver, follow the configuration recommended by the Minikube documentation.

Check the cluster:

```powershell
minikube status
kubectl cluster-info
kubectl get nodes
kubectl get pods -A
```

Expected results:
- Minikube components show as running.
- `kubectl cluster-info` displays Kubernetes control-plane information.
- `kubectl get nodes` lists the local node, usually with `Ready` status.
- `kubectl get pods -A` lists system Pods across namespaces.

### Open the Kubernetes Dashboard (optional)

```powershell
minikube dashboard
```

Minikube may open the dashboard in your browser.

### Important kubeconfig note

`kubectl` uses a kubeconfig file (normally `%USERPROFILE%\.kube\config` on Windows) to find the cluster and credentials. Starting Minikube normally creates or updates the relevant configuration. An empty config file does **not** mean the cluster is correctly configured.

### Stop or restart the local cluster

```powershell
minikube stop
minikube start
```

`minikube delete` removes the local Minikube cluster and its cluster resources. Do **not** use it as a routine troubleshooting command unless you intentionally want to delete the lab cluster.

---

## 10. Practical 1 — Deploy Nginx and expose it

### Step 1 — Create a Deployment

```powershell
kubectl create deployment nginx --image=nginx
kubectl get deployments
kubectl get pods
```

A **Deployment** manages the desired number of application Pods. The Nginx image is pulled from its public registry if it is not already available locally.

### Step 2 — Inspect the Deployment

```powershell
kubectl describe deployment nginx
kubectl get pods -o wide
```

### Step 3 — Expose Nginx with a Service

```powershell
kubectl expose deployment nginx --type=LoadBalancer --port=80
kubectl get services
```

Open the service through Minikube:

```powershell
minikube service nginx
```

This command can open the browser at the address Minikube provides. Do not assume that a `LoadBalancer` Service automatically becomes available at `http://localhost:80` on every local setup.

### Step 4 — Clean up this practical

```powershell
kubectl delete deployment nginx
kubectl delete service nginx
```

**Remember:** A Deployment manages Pods; a Service provides a stable way to reach the application.

## 11. Practical 2 — Create a React app and Docker image

### Step 1 — Create the application

Run these commands in the folder where you want the project:

```powershell
npx create-react-app test-app
cd test-app
npm start
```

The app should open in your browser. Stop the development server with `Ctrl+C` before continuing.

### Step 2 — Change the displayed text

Edit `src/App.js` and change the relevant paragraph to:

```jsx
<p>This is a demo project for docker</p>
```

Save the file.

### Step 3 — Create a Dockerfile

Create a file named **`Dockerfile`** inside the `test-app` folder (the same folder as `package.json`):

```dockerfile
FROM node:20
WORKDIR /my-app
COPY . .
RUN npm install
EXPOSE 3000
CMD ["npm", "start"]
```

What the instructions mean:

| Instruction | Meaning |
|---|---|
| `FROM node:20` | Uses a Node.js 20 base image. |
| `WORKDIR /my-app` | Sets the working directory inside the container. |
| `COPY . .` | Copies the build-context files into that directory. |
| `RUN npm install` | Installs project dependencies during image build. |
| `EXPOSE 3000` | Documents the intended application port. |
| `CMD ["npm", "start"]` | Runs the app when the container starts. |

### Step 4 — Remove local `node_modules` before building

This helps avoid copying Windows-installed dependencies into a Linux container image. Ensure `node_modules` is excluded from the Docker build context; a `.dockerignore` file is recommended.

Create `.dockerignore` in the project directory:

```text
node_modules
build
.git
```

If you need to remove `node_modules` from the local project, PowerShell command:

```powershell
Remove-Item -Recurse -Force node_modules
```

Only run that command from the `test-app` directory and only if the folder exists. You can reinstall dependencies later with `npm install`.

### Step 5 — Build the image

Replace `<your-dockerhub-username>` with your actual Docker Hub username:

```powershell
docker build -t <your-dockerhub-username>/web-app-demo:02 .
docker images
```

The final `.` means the current directory is the Docker build context. Run this from the folder containing the Dockerfile.

### Step 6 — Sign in to Docker Hub and push the image

```powershell
docker login
docker push <your-dockerhub-username>/web-app-demo:02
```

Check Docker Hub to confirm the repository and tag are available: https://hub.docker.com/

> **Learning-demo limitation:** This Dockerfile runs the React development server. It is suitable for following this tutorial, but it is not the recommended production image design. A production React deployment normally builds static assets and serves them through a production web server.

## 12. Practical 3 — Deploy the custom app to Kubernetes

### Step 1 — Create the Deployment

Use the same image you pushed:

```powershell
kubectl create deployment my-web-app --image=<your-dockerhub-username>/web-app-demo:02
kubectl get deployments
kubectl get pods
```

### Step 2 — Check the Pod

```powershell
kubectl describe pod <pod-name>
kubectl logs <pod-name>
```

Replace `<pod-name>` with a real Pod name from `kubectl get pods`.

You can also view logs through the Deployment:

```powershell
kubectl logs deployment/my-web-app
```

### Step 3 — Expose the application

```powershell
kubectl expose deployment my-web-app --type=LoadBalancer --port=3000
kubectl get services
minikube service my-web-app
```

The browser should show the custom React page.

If the Pod is not running, inspect `kubectl get pods`, `kubectl describe pod <pod-name>`, and `kubectl logs <pod-name>` before changing anything.

## 13. Practical 4 — Rolling updates and rollback

A **rolling update** changes the application image while Kubernetes gradually replaces old Pods. A **rollback** returns the Deployment to an earlier revision.

### Step 1 — Create a new image version

Edit `src/App.js` to show a new version label, for example `Version 5`. Build and push the new tag from the React project folder:

```powershell
docker build -t <your-dockerhub-username>/web-app-demo:05 .
docker push <your-dockerhub-username>/web-app-demo:05
```

### Step 2 — Update the Deployment image

First check the actual container name:

```powershell
kubectl get deployment my-web-app -o jsonpath="{.spec.template.spec.containers[*].name}"
```

Then set the image. In the command below, `web-app-demo` is the container name expected by the tutorial; use the actual name returned by the command above if it differs.

```powershell
kubectl set image deployment/my-web-app web-app-demo=<your-dockerhub-username>/web-app-demo:05
kubectl rollout status deployment/my-web-app
kubectl get pods
kubectl rollout history deployment/my-web-app
```

### Step 3 — Practice a further update

Build and push another tag (for example `06`) after changing the app text again:

```powershell
docker build -t <your-dockerhub-username>/web-app-demo:06 .
docker push <your-dockerhub-username>/web-app-demo:06
kubectl set image deployment/my-web-app web-app-demo=<your-dockerhub-username>/web-app-demo:06
kubectl rollout status deployment/my-web-app
```

Only update to a tag that actually exists in the registry.

### Step 4 — Roll back

```powershell
kubectl rollout undo deployment/my-web-app
kubectl rollout status deployment/my-web-app
kubectl rollout history deployment/my-web-app
kubectl get pods
```

## 14. Practical 5 — Self-healing and scaling

This practical uses the tutorial's sample Node.js image, which provides an `/exit` endpoint for demonstrating a container restart. It is a third-party tutorial image, not an image built in the earlier React practical.

### Step 1 — Create the Deployment

```powershell
kubectl create deployment node-app --image=philipppaul/node-demo-app:01
kubectl get deployment
kubectl get pods
```

### Step 2 — Expose and open the application

```powershell
kubectl expose deployment node-app --type=LoadBalancer --port=3000
kubectl get services
minikube service node-app
```

Open the service URL in your browser and visit `/exit` on that URL (for example, `http://<service-url>/exit`) to trigger the sample app's exit endpoint.

Check the Pod again:

```powershell
kubectl get pods
kubectl describe pod <pod-name>
```

Observe the Pod's restart count. Kubernetes restarts a failed container in a managed Pod to try to maintain the desired state.

### Step 3 — Scale up

```powershell
kubectl scale deployment/node-app --replicas=4
kubectl get deployment
kubectl get pods
```

### Step 4 — Scale down

```powershell
kubectl scale deployment/node-app --replicas=2
kubectl get deployment
kubectl get pods
```

**Key idea:** Self-healing and replicas improve resilience, but they do not guarantee zero downtime for every failure or application design.

## 15. Practical 6 — Deployment and Service using YAML

Imperative commands such as `kubectl create deployment` create resources directly. YAML lets you describe the desired state in files and apply it repeatedly.

### Step 1 — Create `deployment-node-app.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-node-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: node-app
  template:
    metadata:
      labels:
        app: node-app
    spec:
      containers:
        - name: node-app
          image: philipppaul/node-demo-app:01
          ports:
            - containerPort: 3000
```

### Step 2 — Create `service-node-app.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: service-my-node-app
spec:
  type: LoadBalancer
  selector:
    app: node-app
  ports:
    - port: 8080
      targetPort: 3000
```

The Service listens on port `8080` and forwards traffic to container port `3000`. Its selector must match the Pod label `app: node-app`.

### Step 3 — Apply the files

Run from the folder containing both YAML files:

```powershell
kubectl apply -f deployment-node-app.yaml
kubectl apply -f service-node-app.yaml
kubectl get deployments
kubectl get pods
kubectl get services
minikube service service-my-node-app
```

You can also put both resources in one YAML file separated by a line containing `---`.

### Step 4 — Delete the resources created by these files

```powershell
kubectl delete -f service-node-app.yaml
kubectl delete -f deployment-node-app.yaml
```

## 16. Practical 7 — Multi-container Pod: Node.js and MongoDB

This demonstration places a Node.js application container and a MongoDB container in the same Pod. Containers in a Pod share the Pod network and can communicate over `localhost`.

Create the tutorial's `deployment-node-app.yaml` with the following structure:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-node-db-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: node-db-app
  template:
    metadata:
      labels:
        app: node-db-app
    spec:
      containers:
        - name: node-db-app
          image: philipppaul/node-mongodb:02
          ports:
            - containerPort: 3000
        - name: mongodb
          image: mongo:latest
          ports:
            - containerPort: 27017
---
apiVersion: v1
kind: Service
metadata:
  name: service-node-db-app
spec:
  type: LoadBalancer
  selector:
    app: node-db-app
  ports:
    - port: 8080
      targetPort: 3000
```

Apply and check:

```powershell
kubectl apply -f deployment-node-app.yaml
kubectl get pods
kubectl get services
minikube service service-node-db-app
```

Each Pod has its own MongoDB container. With two replicas, that means two separate MongoDB instances; this does **not** automatically replicate or share their database data. This is a useful learning demonstration, but it is not a recommended production database architecture.

Delete the resources when finished:

```powershell
kubectl delete -f deployment-node-app.yaml
```

## 17. Practical 8 — Separate app and database with ConfigMap

This pattern separates the application and MongoDB into different Deployments. A ConfigMap supplies the database host and port to the application.

### Step 1 — Create `mongo-config.yaml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mongo-config
data:
  MONGO_HOST: "service-mongodb"
  MONGO_PORT: "27017"
```

### Step 2 — Create `mongo-db.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongo-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mongo-app
  template:
    metadata:
      labels:
        app: mongo-app
    spec:
      containers:
        - name: mongodb
          image: mongo:latest
          ports:
            - containerPort: 27017
---
apiVersion: v1
kind: Service
metadata:
  name: service-mongodb
spec:
  type: ClusterIP
  selector:
    app: mongo-app
  ports:
    - port: 27017
      targetPort: 27017
```

The `ClusterIP` Service is intended for communication from inside the cluster. The name `service-mongodb` is resolvable by other Pods in the same namespace.

### Step 3 — Create `node-app.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: node-app
spec:
  replicas: 1
  selector:
    matchLabels:
      app: node-app
  template:
    metadata:
      labels:
        app: node-app
    spec:
      containers:
        - name: node-app
          image: philipppaul/node-mongodb:04
          ports:
            - containerPort: 3000
          env:
            - name: MONGO_HOST
              valueFrom:
                configMapKeyRef:
                  name: mongo-config
                  key: MONGO_HOST
            - name: MONGO_PORT
              valueFrom:
                configMapKeyRef:
                  name: mongo-config
                  key: MONGO_PORT
---
apiVersion: v1
kind: Service
metadata:
  name: service-node-app
spec:
  type: LoadBalancer
  selector:
    app: node-app
  ports:
    - port: 8080
      targetPort: 3000
```

The app image must be programmed to read `process.env.MONGO_HOST` and `process.env.MONGO_PORT`; a ConfigMap only provides configuration and does not modify application code.

### Step 4 — Apply in order

```powershell
kubectl apply -f mongo-db.yaml
kubectl get all
kubectl apply -f mongo-config.yaml
kubectl get configmaps
kubectl apply -f node-app.yaml
kubectl get pods
kubectl get services
minikube service service-node-app
```

Check logs if the app cannot connect:

```powershell
kubectl logs deployment/node-app
kubectl describe pod <pod-name>
```

## 18. Practical 9 — PersistentVolume and PersistentVolumeClaim

A **PersistentVolume (PV)** represents storage available to the cluster. A **PersistentVolumeClaim (PVC)** requests storage for a workload. The MongoDB Pod mounts the claimed storage so database files can survive replacement of the container/Pod, subject to the storage implementation and lifecycle.

### Step 1 — Check available StorageClasses

```powershell
kubectl get storageclass
```

### Step 2 — Create `host-pv.yaml`

The tutorial demonstrates a local `hostPath` volume of 1 GiB. Example:

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: host-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /mnt/data
```

### Step 3 — Create `host-pvc.yaml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: host-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

### Step 4 — Connect the claim to MongoDB

Update the MongoDB container spec in `mongo-db.yaml` to include the claim and mount:

```yaml
spec:
  containers:
    - name: mongodb
      image: mongo:latest
      ports:
        - containerPort: 27017
      volumeMounts:
        - name: mongo-storage
          mountPath: /data/db
  volumes:
    - name: mongo-storage
      persistentVolumeClaim:
        claimName: host-pvc
```

**Placement matters:** `volumeMounts` belongs inside the MongoDB container definition; `volumes` belongs under the Pod template's `spec`, alongside `containers`. Merge these sections into the existing Deployment instead of replacing the whole manifest with this partial snippet.

### Step 5 — Apply and verify

```powershell
kubectl apply -f host-pv.yaml
kubectl apply -f host-pvc.yaml
kubectl apply -f mongo-db.yaml
kubectl get pv
kubectl get pvc
kubectl get pods
```

Use the application to create test records, then recreate the MongoDB Pod/Deployment and check whether the records remain:

```powershell
kubectl delete pod <mongo-pod-name>
kubectl get pods
```

After the replacement Pod is running, verify the records in the application.

You can also test stopping and restarting Minikube:

```powershell
minikube stop
minikube start
kubectl get pv
kubectl get pvc
kubectl get pods
```

> **Storage warning:** `hostPath` is a local lab technique, not portable production storage. The path exists on the Kubernetes node, and behavior depends on the node and Minikube storage lifecycle. Do not assume this setup provides reliable backups, replication, or production-grade durability.

## 19. Practical 10 — Direct hostPath storage

The final storage demonstration mounts a host file into a Pod using `hostPath` with `FileOrCreate`. Use the **actual path and resource names from the tutorial's `node-file-demo.yaml`** if they differ from the illustrative snippet below.

Example of the relevant volume configuration:

```yaml
volumes:
  - name: host-file
    hostPath:
      path: /tmp/node-demo.txt
      type: FileOrCreate
```

The corresponding container must mount that volume:

```yaml
volumeMounts:
  - name: host-file
    mountPath: /app/node-demo.txt
```

These are snippets to merge into the Pod template, not a complete Deployment by themselves. The container must use the mounted path if it is expected to read or write the file.

Apply and inspect the actual manifest:

```powershell
kubectl apply -f node-file-demo.yaml
kubectl get pods
kubectl describe pod <pod-name>
kubectl get services
minikube service service-node-file-app
```

Delete/recreate the workload only when you intentionally want to test the effect of the host-mounted file:

```powershell
kubectl delete -f node-file-demo.yaml
kubectl apply -f node-file-demo.yaml
```

**Important:** `/tmp/node-demo.txt` is a Linux node path inside the Minikube environment; it is not automatically a Windows path such as `C:\...`.

## 20. Troubleshooting checklist

### `choco` is not recognized

- Confirm Chocolatey was installed successfully.
- Close and reopen PowerShell.
- Follow the official Chocolatey troubleshooting guide: https://chocolatey.org/install

### Docker cannot connect to the daemon

- Open Docker Desktop and wait until it is running.
- Check `docker version` and `docker info`.
- Follow the official Docker Desktop Windows guide.

### `kubectl` cannot connect to the cluster

```powershell
minikube status
kubectl config current-context
kubectl cluster-info
kubectl get nodes
```

If the cluster is stopped, start it with `minikube start --driver=docker` (if Docker is your configured driver).

### A Pod is `Pending`, `ImagePullBackOff`, or `CrashLoopBackOff`

```powershell
kubectl get pods
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl get events --sort-by=.metadata.creationTimestamp
```

- `Pending`: inspect scheduling, resources, and storage claims.
- `ImagePullBackOff`: check the image name/tag and registry access.
- `CrashLoopBackOff`: inspect logs and the application start command.

### Service is not opening

```powershell
kubectl get services
kubectl get endpoints
minikube service <service-name>
```

Check the Service selector, Pod labels, service port, and `targetPort`.

### Image changes do not appear

- Build and push the new tag.
- Confirm the Deployment references that exact tag.
- Check rollout status and Pod events.
- Avoid reusing a tag without understanding image caching and pull policy.

## 21. Quick command reference

| Task | Command |
|---|---|
| Start cluster | `minikube start --driver=docker` |
| Cluster status | `minikube status` |
| List nodes | `kubectl get nodes` |
| List Pods | `kubectl get pods` |
| List resources | `kubectl get all` |
| Describe resource | `kubectl describe pod <pod-name>` |
| View logs | `kubectl logs <pod-name>` |
| Apply YAML | `kubectl apply -f file.yaml` |
| Delete YAML resources | `kubectl delete -f file.yaml` |
| Scale Deployment | `kubectl scale deployment/<name> --replicas=3` |
| Check rollout | `kubectl rollout status deployment/<name>` |
| View rollout history | `kubectl rollout history deployment/<name>` |
| Roll back | `kubectl rollout undo deployment/<name>` |
| List Services | `kubectl get services` |
| Open Minikube Service | `minikube service <service-name>` |
| Open Dashboard | `minikube dashboard` |
| Stop cluster | `minikube stop` |
| Start cluster again | `minikube start` |

## 22. Official documentation

- **Chocolatey installation:** https://chocolatey.org/install
- **Docker Desktop for Windows:** https://docs.docker.com/desktop/setup/install/windows-install/
- **WSL installation:** https://learn.microsoft.com/windows/wsl/install
- **Kubernetes tools / kubectl:** https://kubernetes.io/docs/tasks/tools/
- **Minikube start guide:** https://minikube.sigs.k8s.io/docs/start/
- **Deployments:** https://kubernetes.io/docs/concepts/workloads/controllers/deployment/
- **Services:** https://kubernetes.io/docs/concepts/services-networking/service/
- **ConfigMaps:** https://kubernetes.io/docs/concepts/configuration/configmap/
- **PersistentVolumes:** https://kubernetes.io/docs/concepts/storage/persistent-volumes/
- **Build, tag, and publish Docker images:** https://docs.docker.com/get-started/docker-concepts/building-images/build-tag-and-publish-an-image/

---

## Practical completion checklist

- [ ] Install Chocolatey and verify `choco --version`.
- [ ] Install and start Docker Desktop.
- [ ] Install `kubectl` and Minikube.
- [ ] Install Node.js and npm.
- [ ] Start Minikube and verify the node is `Ready`.
- [ ] Deploy and expose Nginx.
- [ ] Create the React app and build/push its Docker image.
- [ ] Deploy the custom image to Kubernetes.
- [ ] Practice rolling updates and rollback.
- [ ] Practice self-healing and scaling.
- [ ] Create resources using YAML.
- [ ] Compare a multi-container Pod with separate app/database Deployments.
- [ ] Configure a ConfigMap.
- [ ] Practice PV/PVC and hostPath storage.

**Learning order:** Complete the installation and verify the cluster first. Then work through the practicals from top to bottom. Keep the YAML files in a dedicated folder so they can be reused and reviewed.
