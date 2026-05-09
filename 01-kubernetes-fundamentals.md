# Module 01: Kubernetes Fundamentals — The Complete Deep Dive

> **Goal**: Understand *what* Kubernetes is, *why* it exists, and how every component works together at an architectural level.

---

## 📖 Table of Contents

1. [What Problem Does Kubernetes Solve?](#1-what-problem-does-kubernetes-solve)
2. [The Evolution: Bare Metal → VMs → Containers → Orchestration](#2-the-evolution)
3. [What Exactly IS Kubernetes?](#3-what-exactly-is-kubernetes)
4. [Kubernetes Architecture — The Complete Picture](#4-kubernetes-architecture)
5. [Control Plane Components Deep Dive](#5-control-plane-components-deep-dive)
6. [Worker Node Components Deep Dive](#6-worker-node-components-deep-dive)
7. [How Kubernetes Actually Works — The Request Flow](#7-how-kubernetes-actually-works)
8. [Kubernetes Objects & The Declarative Model](#8-kubernetes-objects--the-declarative-model)
9. [Key Terminology Glossary](#9-key-terminology-glossary)
10. [Lab Exercises](#10-lab-exercises)

---

## 1. What Problem Does Kubernetes Solve?

### The Nightmare Before Kubernetes

Imagine you're running a web application. You have:
- A frontend (React app)
- A backend API (Node.js)
- A database (PostgreSQL)
- A cache (Redis)
- A message queue (RabbitMQ)

**Without Kubernetes, your life looks like this:**

```
Monday 2:00 AM — Your phone rings:
  "The backend server crashed. Users can't log in."

You SSH into the server, restart the process. 
But now the cache is out of sync.
You restart Redis. But Redis was on the same server.
It corrupted the message queue connection.
Now RabbitMQ is backed up.
Users see errors. Revenue drops.

Your boss asks: "Why didn't we auto-recover?"
```

### What You Actually Need

1. **Automatic healing** — If something crashes, restart it automatically
2. **Scaling** — Handle 10 users or 10 million users without manual intervention
3. **Load balancing** — Distribute traffic evenly
4. **Rolling updates** — Deploy new versions without downtime
5. **Service discovery** — Services find each other automatically
6. **Resource management** — Efficient use of server hardware
7. **Self-healing** — Replace failed containers, reschedule, restart

**Kubernetes does ALL of this.** That's why it exists.

---

## 2. The Evolution

Understanding how we got here helps you understand *why* Kubernetes works the way it does.

### Era 1: Bare Metal (1990s–2000s)
```
┌─────────────────────────────┐
│         Application         │
├─────────────────────────────┤
│      Operating System       │
├─────────────────────────────┤
│      Physical Hardware      │
└─────────────────────────────┘
```
- **One app per server**
- Huge waste of resources (a server using 10% CPU)
- Scaling = buying more hardware
- Deployment takes weeks

### Era 2: Virtual Machines (2000s–2010s)
```
┌──────────┐ ┌──────────┐ ┌──────────┐
│   App 1  │ │   App 2  │ │   App 3  │
├──────────┤ ├──────────┤ ├──────────┤
│  Guest OS│ │  Guest OS│ │  Guest OS│
├──────────┴─┴──────────┴─┴──────────┤
│            Hypervisor               │
├─────────────────────────────────────┤
│          Physical Hardware          │
└─────────────────────────────────────┘
```
- Multiple apps per server via VMs
- Better resource usage
- BUT: Each VM runs a full OS (heavy, slow boot, wastes RAM)
- Still hard to scale and manage

### Era 3: Containers (2013+)
```
┌──────────┐ ┌──────────┐ ┌──────────┐
│   App 1  │ │   App 2  │ │   App 3  │
├──────────┤ ├──────────┤ ├──────────┤
│  Bins/   │ │  Bins/   │ │  Bins/   │
│  Libs    │ │  Libs    │ │  Libs    │
├──────────┴─┴──────────┴─┴──────────┤
│        Container Runtime            │
├─────────────────────────────────────┤
│         Host Operating System       │
├─────────────────────────────────────┤
│          Physical Hardware          │
└─────────────────────────────────────┘
```
- Containers share the host OS kernel (lightweight!)
- Start in seconds (not minutes)
- Consistent environments (works on my machine → works everywhere)
- Docker made this popular in 2013

### Era 4: Container Orchestration (2015+)
```
Problem: You have 500 containers across 50 servers.
         How do you manage them?
         
Answer:  Kubernetes.
```

**Google had been running containers internally since 2003** using a system called **Borg**. In 2014, Google open-sourced the lessons learned from Borg as **Kubernetes** (Greek for "helmsman" — the person who steers the ship).

---

## 3. What Exactly IS Kubernetes?

### The Official Definition
> Kubernetes (K8s) is an open-source container orchestration platform that automates the deployment, scaling, and management of containerized applications.

### What That Actually Means

Kubernetes is a **system that manages containers for you**. You tell it:
- "I want 3 copies of my web app running"
- "Make sure they can talk to the database"
- "If one crashes, start a new one"
- "When traffic spikes, add more copies"

And Kubernetes **makes it happen and keeps it that way**.

### The Declarative Model (CRITICAL CONCEPT)

This is the most important concept in Kubernetes:

```
IMPERATIVE (telling HOW):          DECLARATIVE (telling WHAT):
"Start container A"                 "I want 3 replicas of App X"
"Put it on Server 2"               "Each needs 256MB RAM"
"Open port 8080"                   "Expose on port 80"
"Connect it to the database"       "Connect to database service"
                                   
You manage the steps.              Kubernetes figures out the steps.
```

**You declare the DESIRED STATE → Kubernetes makes CURRENT STATE match DESIRED STATE.**

This is called the **reconciliation loop** and it runs continuously.

---

## 4. Kubernetes Architecture — The Complete Picture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        KUBERNETES CLUSTER                           │
│                                                                     │
│  ┌─────────────────────────────────────────────────┐                │
│  │              CONTROL PLANE (Master)              │                │
│  │                                                   │                │
│  │  ┌─────────────┐  ┌──────────────────┐           │                │
│  │  │ API Server   │  │ etcd             │           │                │
│  │  │ (kube-       │  │ (Key-Value       │           │                │
│  │  │  apiserver)  │  │  Store)          │           │                │
│  │  └──────┬───────┘  └──────────────────┘           │                │
│  │         │                                         │                │
│  │  ┌──────┴───────┐  ┌──────────────────┐           │                │
│  │  │ Scheduler    │  │ Controller       │           │                │
│  │  │ (kube-       │  │ Manager          │           │                │
│  │  │  scheduler)  │  │ (kube-controller │           │                │
│  │  └──────────────┘  │  -manager)       │           │                │
│  │                     └──────────────────┘           │                │
│  │  ┌──────────────────────────────────┐             │                │
│  │  │ Cloud Controller Manager         │             │                │
│  │  │ (cloud-controller-manager)       │             │                │
│  │  └──────────────────────────────────┘             │                │
│  └─────────────────────────────────────────────────┘                │
│                                                                     │
│  ┌────────────────────────┐  ┌────────────────────────┐             │
│  │    WORKER NODE 1       │  │    WORKER NODE 2       │             │
│  │                        │  │                        │             │
│  │  ┌──────────────────┐  │  │  ┌──────────────────┐  │             │
│  │  │ kubelet          │  │  │  │ kubelet          │  │             │
│  │  └──────────────────┘  │  │  └──────────────────┘  │             │
│  │  ┌──────────────────┐  │  │  ┌──────────────────┐  │             │
│  │  │ kube-proxy       │  │  │  │ kube-proxy       │  │             │
│  │  └──────────────────┘  │  │  └──────────────────┘  │             │
│  │  ┌──────────────────┐  │  │  ┌──────────────────┐  │             │
│  │  │ Container        │  │  │  │ Container        │  │             │
│  │  │ Runtime          │  │  │  │ Runtime          │  │             │
│  │  └──────────────────┘  │  │  └──────────────────┘  │             │
│  │                        │  │                        │             │
│  │  ┌──────┐ ┌──────┐    │  │  ┌──────┐ ┌──────┐    │             │
│  │  │Pod 1 │ │Pod 2 │    │  │  │Pod 3 │ │Pod 4 │    │             │
│  │  └──────┘ └──────┘    │  │  └──────┘ └──────┘    │             │
│  └────────────────────────┘  └────────────────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
```

A Kubernetes cluster has **two main parts**:
1. **Control Plane** (the brain) — Makes decisions about the cluster
2. **Worker Nodes** (the muscles) — Run your actual application containers

---

## 5. Control Plane Components Deep Dive

### 5.1 kube-apiserver — The Front Door

**What it does:** The API Server is the **ONLY** component that everything communicates through. It's the central hub.

**Think of it as:** The receptionist at a large hospital. Every request (from doctors, nurses, patients) goes through reception first.

```
kubectl ──────────┐
                   │
Dashboard ─────────┤
                   ├──► kube-apiserver ──► etcd
Other tools ───────┤                  ──► scheduler
                   │                  ──► controllers
kubelet ───────────┘
```

**Key responsibilities:**
- **Authentication & Authorization** — Who are you? Are you allowed to do this?
- **Validation** — Is this request valid? Does this YAML make sense?
- **Admission Control** — Apply policies (e.g., "all pods must have resource limits")
- **Serving the REST API** — Everything is a REST API call under the hood

**What happens when you run `kubectl get pods`:**
1. kubectl sends an HTTPS GET request to `https://<api-server>:6443/api/v1/namespaces/default/pods`
2. API Server authenticates you (checks your kubeconfig credentials)
3. API Server authorizes you (RBAC — do you have permission to list pods?)
4. API Server queries etcd for the pod data
5. API Server returns the response to kubectl
6. kubectl formats it as a table and displays it

### 5.2 etcd — The Brain's Memory

**What it does:** etcd is a **distributed key-value store** that holds ALL cluster data. It's the single source of truth.

**Think of it as:** The filing cabinet in the hospital. All patient records, schedules, and procedures are stored here.

```
Key                                          Value (JSON)
────────────────────────────────────────     ──────────────────
/registry/pods/default/nginx-abc123    →     {metadata: {name: "nginx"}, spec: {...}}
/registry/services/default/my-svc     →     {metadata: {name: "my-svc"}, spec: {...}}
/registry/deployments/default/web     →     {metadata: {name: "web"}, spec: {replicas: 3}}
```

**Critical facts about etcd:**
- **Only the API Server talks to etcd directly** — nothing else should
- Uses the **Raft consensus algorithm** for consistency
- In production, you run **3 or 5 etcd nodes** (odd numbers for quorum)
- If etcd dies and you have no backup, **you lose your entire cluster state**
- etcd stores: pods, services, secrets, configmaps, RBAC rules, and everything else

**SRE Alert 🚨:** Always back up etcd! This is one of the most critical SRE tasks.

### 5.3 kube-scheduler — The Decision Maker

**What it does:** When a new Pod is created but has no node assigned, the scheduler decides **which worker node** it should run on.

**Think of it as:** The hospital administrator who assigns patients to rooms based on available beds, equipment, and specialists.

**Scheduling algorithm (simplified):**
```
1. FILTERING: Remove nodes that can't run this pod
   ├── Not enough CPU? → Filtered out
   ├── Not enough memory? → Filtered out
   ├── Node has a taint the pod doesn't tolerate? → Filtered out
   ├── Pod requires a specific node selector? → Filter non-matching
   └── Node is unschedulable (cordoned)? → Filtered out

2. SCORING: Rank remaining nodes
   ├── Which node has the most resources free? → Higher score
   ├── Does the node already have the container image? → Higher score
   ├── Pod affinity/anti-affinity rules? → Adjust score
   └── Topology spread constraints? → Adjust score

3. BINDING: Assign pod to the highest-scoring node
```

**Example:** You request a pod that needs 512MB RAM:
- Node 1: 200MB free → ❌ Filtered out
- Node 2: 1GB free → ✅ Score: 80
- Node 3: 2GB free → ✅ Score: 95 ← Winner!

### 5.4 kube-controller-manager — The Workforce

**What it does:** Runs **controller loops** that watch the cluster state and make changes to move toward the desired state.

**Think of it as:** The hospital staff who continuously check if everything is as it should be.

**Key controllers inside kube-controller-manager:**

| Controller | What It Watches | What It Does |
|-----------|-----------------|--------------|
| **ReplicaSet Controller** | ReplicaSet objects | Ensures the right number of pod replicas are running |
| **Deployment Controller** | Deployment objects | Manages ReplicaSets for rolling updates |
| **Node Controller** | Node heartbeats | Marks nodes as unhealthy if they stop reporting |
| **Job Controller** | Job objects | Creates pods to run tasks to completion |
| **EndpointSlice Controller** | Services & Pods | Maintains the list of pod IPs behind a service |
| **ServiceAccount Controller** | Namespaces | Creates default ServiceAccounts for new namespaces |
| **Namespace Controller** | Namespaces | Cleans up resources when a namespace is deleted |

**The Reconciliation Loop (THE core concept):**
```
┌─────────────────────────────────┐
│                                 │
│  1. Observe current state       │
│         │                       │
│         ▼                       │
│  2. Compare with desired state  │
│         │                       │
│         ▼                       │
│  3. Take action to reconcile    │
│         │                       │
│         └───────────────────────┘
│              (repeat forever)
```

**Example:** You have a Deployment with `replicas: 3`
- Controller checks: "How many pods exist?" → 2 pods running
- "Desired state is 3, current is 2. Need 1 more."
- Controller creates a new pod
- Next check: 3 pods running ✅ — do nothing

### 5.5 cloud-controller-manager

**What it does:** Integrates with your cloud provider (AWS, GCP, Azure) for cloud-specific operations.

**Handles:**
- **Node Controller** — Checks if a cloud VM still exists when a node goes unresponsive
- **Route Controller** — Sets up network routes in the cloud
- **Service Controller** — Creates cloud load balancers for `type: LoadBalancer` services

> Only runs if you're on a cloud provider. Not present in Minikube/kind.

---

## 6. Worker Node Components Deep Dive

### 6.1 kubelet — The Node Agent

**What it does:** The kubelet is an agent that runs on **every worker node**. It ensures containers in pods are running and healthy.

**Think of it as:** The nurse on each hospital floor. They receive instructions from the doctor (API server) and make sure patients (pods) are taken care of.

**Key responsibilities:**
1. **Registers the node** with the API server
2. **Watches for pod assignments** — "The scheduler assigned Pod X to me"
3. **Pulls container images** via the container runtime
4. **Starts containers** as specified in the pod spec
5. **Monitors container health** via liveness and readiness probes
6. **Reports node status** back to the API server (heartbeats every 10 seconds)
7. **Restarts failed containers** according to the pod's restart policy

**kubelet does NOT manage containers that aren't created by Kubernetes.** It only manages pods.

### 6.2 kube-proxy — The Network Plumber

**What it does:** Maintains network rules on nodes to enable communication to/from pods.

**Think of it as:** The telephone system in the hospital that routes calls to the right room.

**How it works:**
```
When you create a Service:
  Service "my-web" → ClusterIP: 10.96.100.50 → Port 80

kube-proxy creates rules so that:
  Any traffic to 10.96.100.50:80 → gets forwarded to one of the actual pod IPs
  
  10.96.100.50:80 → 10.244.1.5:8080  (Pod 1)
                   → 10.244.2.8:8080  (Pod 2)  
                   → 10.244.3.2:8080  (Pod 3)
```

**Modes of operation:**
- **iptables mode** (default) — Uses Linux iptables rules for routing
- **IPVS mode** — Uses Linux IPVS (better performance for large clusters)
- **nftables mode** — Uses Linux nftables (newer alternative)

### 6.3 Container Runtime — The Engine

**What it does:** Actually runs the containers. Kubernetes doesn't run containers directly — it tells the container runtime to do it.

**Supported runtimes:**
- **containerd** — The most common (Docker's core runtime, extracted out)
- **CRI-O** — Lightweight runtime designed specifically for Kubernetes
- **Docker Engine** — Used to be supported directly, now goes through containerd

> ⚠️ **Docker vs containerd**: Kubernetes removed direct Docker support in v1.24. But Docker images still work! The images are OCI-compliant. Only the Docker daemon/shim was removed.

---

## 7. How Kubernetes Actually Works — The Request Flow

Let's trace what happens when you run:

```bash
kubectl create deployment nginx --image=nginx --replicas=3
```

### Step-by-Step Flow:

```
Step 1: kubectl
   ├── Reads your ~/.kube/config for cluster address & credentials
   ├── Converts the command to a REST API call
   └── Sends POST request to API Server

Step 2: kube-apiserver
   ├── Authenticates: "Is this user valid?" ✅
   ├── Authorizes: "Can this user create deployments?" ✅
   ├── Validates: "Is this deployment spec valid?" ✅
   ├── Runs Admission Controllers (mutating & validating webhooks)
   └── Writes the Deployment object to etcd

Step 3: Deployment Controller (inside kube-controller-manager)
   ├── Watches: "New Deployment created!"
   ├── Creates a ReplicaSet object (writes to API Server → etcd)
   └── Moves on

Step 4: ReplicaSet Controller
   ├── Watches: "New ReplicaSet! Desired replicas = 3, current = 0"
   ├── Creates 3 Pod objects (writes to API Server → etcd)
   └── Pods are in "Pending" state (no node assigned yet)

Step 5: kube-scheduler
   ├── Watches: "3 unscheduled pods!"
   ├── For each pod:
   │   ├── Filters nodes (which nodes CAN run this pod?)
   │   ├── Scores remaining nodes (which is BEST?)
   │   └── Binds pod to the winning node (writes to API Server → etcd)
   └── Pods now have nodeName set

Step 6: kubelet (on each assigned node)
   ├── Watches: "A pod was assigned to MY node!"
   ├── Pulls the nginx image (if not cached)
   ├── Tells container runtime (containerd) to start the container
   ├── Sets up networking (via CNI plugin)
   ├── Sets up volumes (if any)
   └── Reports pod status back to API Server
   
Step 7: Pod is Running! ✅
   ├── kubelet continuously monitors the container
   ├── Runs health checks (liveness/readiness probes)
   └── Reports status every 10 seconds
```

### The Key Insight

**No component talks to any other component directly (except through the API Server).** This is the hub-and-spoke model:

```
                kubelet
                  │
scheduler ────── API Server ────── controller-manager
                  │
              kube-proxy
```

This means:
- If the API Server goes down, the cluster can't make NEW decisions
- But existing pods KEEP RUNNING (kubelet already knows what to do)
- This is why the control plane needs high availability in production

---

## 8. Kubernetes Objects & The Declarative Model

### Everything is an Object

In Kubernetes, everything is represented as an **object** — a record of intent in the system.

### Object Structure (Every Object Has These)

```yaml
apiVersion: v1          # Which API version to use
kind: Pod               # What type of object
metadata:               # Data about the object
  name: my-pod          # Unique name
  namespace: default    # Which namespace it belongs to
  labels:               # Key-value pairs for organization
    app: web
    tier: frontend
  annotations:          # Non-identifying metadata
    description: "My web pod"
spec:                   # DESIRED state — what you WANT
  containers:
  - name: web
    image: nginx:1.25
    ports:
    - containerPort: 80
status:                 # CURRENT state — what IS (set by Kubernetes)
  phase: Running
  podIP: 10.244.1.5
  conditions:
  - type: Ready
    status: "True"
```

### The Big Picture: Object Relationships

```
Namespace
  └── Deployment
       └── ReplicaSet
            └── Pod
                 └── Container(s)
                 
  └── Service ──────── selects ──────► Pods (via labels)
  
  └── ConfigMap ────── mounted into ──► Pods
  
  └── Secret ──────── mounted into ──► Pods
  
  └── Ingress ─────── routes to ─────► Services
  
  └── PersistentVolumeClaim ──── bound to ──► PersistentVolume
```

### Labels & Selectors — How Everything Connects

This is how Kubernetes objects find each other:

```yaml
# Deployment creates pods with labels
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  selector:
    matchLabels:
      app: web          # "I manage pods with label app=web"
  template:
    metadata:
      labels:
        app: web        # Pods get this label
    spec:
      containers:
      - name: web
        image: nginx

---
# Service finds pods using labels
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  selector:
    app: web            # "Route traffic to pods with label app=web"
  ports:
  - port: 80
```

---

## 9. Key Terminology Glossary

| Term | Definition |
|------|-----------|
| **Cluster** | A set of machines (nodes) that run containerized applications managed by Kubernetes |
| **Node** | A physical or virtual machine in the cluster |
| **Control Plane** | The set of components that make global decisions about the cluster |
| **Pod** | The smallest deployable unit — one or more containers that share network and storage |
| **Namespace** | A virtual cluster within a cluster — for organizing and isolating resources |
| **Label** | Key-value pair attached to objects for identification and selection |
| **Selector** | A query that matches objects based on their labels |
| **Annotation** | Key-value metadata that is NOT used for selection |
| **Desired State** | What you declared you want (in your YAML) |
| **Current State** | What actually exists right now in the cluster |
| **Reconciliation** | The continuous process of making current state match desired state |
| **Controller** | A loop that watches objects and takes action to reconcile state |
| **kubelet** | Agent on each worker node that manages pods |
| **kube-proxy** | Network component on each node that manages service routing |
| **etcd** | Distributed key-value store holding all cluster data |
| **CNI** | Container Network Interface — plugin that provides pod networking |
| **CRI** | Container Runtime Interface — standard for container runtimes |
| **CSI** | Container Storage Interface — standard for storage plugins |
| **RBAC** | Role-Based Access Control — who can do what |
| **Manifest** | A YAML/JSON file declaring the desired state of an object |

---

## 10. Lab Exercises

### Lab 1.1: Explore the Kubernetes Docs

1. Go to https://kubernetes.io/docs/concepts/overview/
2. Read the "What is Kubernetes" page
3. Read the "Kubernetes Components" page
4. Write down 3 things that surprised you

### Lab 1.2: Draw the Architecture

1. On paper or a whiteboard, draw the Kubernetes architecture from memory
2. Include: API Server, etcd, Scheduler, Controller Manager, kubelet, kube-proxy
3. Draw arrows showing how components communicate
4. Label each component with its primary responsibility

### Lab 1.3: Think Through Scenarios

Answer these questions (write your answers down):

1. **What happens if the API Server goes down?**
   - Can existing pods still serve traffic?
   - Can you create new pods?
   - Can the scheduler make decisions?

2. **What happens if etcd is corrupted?**
   - Can the cluster function?
   - What data is lost?

3. **What happens if a kubelet crashes on a node?**
   - Do pods on that node stop?
   - How does the control plane find out?
   - What action does it take?

4. **What happens if the scheduler goes down?**
   - Can existing pods keep running?
   - What about new pods?

### Lab 1.4: Explore the API

Once you have a cluster running (next module), try:

```bash
# See all API resources Kubernetes knows about
kubectl api-resources

# See the API versions available
kubectl api-versions

# Explain any resource — built-in documentation!
kubectl explain pod
kubectl explain pod.spec
kubectl explain pod.spec.containers
kubectl explain deployment.spec.strategy
```

---

## ✅ Module 1 Checklist

Before moving on, make sure you can answer:

- [ ] Why does Kubernetes exist? What problems does it solve?
- [ ] What is the difference between the Control Plane and Worker Nodes?
- [ ] What does the API Server do?
- [ ] What is stored in etcd?
- [ ] How does the scheduler decide where to place a pod?
- [ ] What is the reconciliation loop?
- [ ] What is the difference between desired state and current state?
- [ ] What is a label and how is it used?
- [ ] What happens when you run `kubectl create deployment nginx --image=nginx`?

---

**Next → [Module 02: Environment Setup](./02-environment-setup.md)**
