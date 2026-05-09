# Module 04: Workload Controllers

> **Goal**: Master Deployments, ReplicaSets, DaemonSets, StatefulSets, Jobs, and CronJobs — the controllers that manage your pods.

---

## 📖 Table of Contents

1. [Why Controllers?](#1-why-controllers)
2. [ReplicaSets](#2-replicasets)
3. [Deployments (The Star of K8s)](#3-deployments)
4. [Deployment Strategies](#4-deployment-strategies)
5. [DaemonSets](#5-daemonsets)
6. [StatefulSets](#6-statefulsets)
7. [Jobs](#7-jobs)
8. [CronJobs](#8-cronjobs)
9. [Choosing the Right Controller](#9-choosing-the-right-controller)
10. [Essential kubectl Commands](#10-essential-kubectl-commands)
11. [Lab Exercises](#11-lab-exercises)

---

## 1. Why Controllers?

**You should NEVER create bare pods in production.** Why?

- If a pod crashes, nobody recreates it
- You can't scale bare pods
- No rolling updates possible
- No self-healing

**Controllers watch over pods and ensure the desired state is maintained.**

```
You (human): "I want 3 replicas of my web app"
     │
     ▼
Controller: "I'll make sure there are always exactly 3 running"
     │
     ├── Pod dies? → Controller creates a new one
     ├── Node fails? → Controller reschedules pods to healthy nodes
     ├── Scale up to 5? → Controller creates 2 more pods
     └── New version? → Controller does a rolling update
```

---

## 2. ReplicaSets

A **ReplicaSet** ensures a specified number of pod replicas are running at any given time.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-rs
  labels:
    app: nginx
spec:
  replicas: 3                    # Desired number of pods
  selector:                      # How to find pods this RS manages
    matchLabels:
      app: nginx
  template:                      # Pod template (what pods look like)
    metadata:
      labels:
        app: nginx               # MUST match selector
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
```

> ⚠️ **You rarely create ReplicaSets directly.** Use Deployments instead — they create and manage ReplicaSets for you.

### How ReplicaSet Works

```
ReplicaSet (desired: 3)
    │
    ├── Observes: 3 pods running ✅ → do nothing
    ├── Observes: 2 pods running ❌ → create 1 more pod
    ├── Observes: 4 pods running ❌ → delete 1 pod
    └── Pod label removed → RS doesn't see it anymore, creates new one
```

---

## 3. Deployments (The Star of K8s)

A **Deployment** manages ReplicaSets and provides:
- Rolling updates
- Rollbacks
- Scaling
- Pause/resume updates

```
Deployment
    └── ReplicaSet (manages pod replicas)
         ├── Pod 1
         ├── Pod 2
         └── Pod 3
```

### Creating a Deployment

#### Imperative
```bash
kubectl create deployment nginx-deploy --image=nginx:1.25 --replicas=3
```

#### Declarative (Production)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  labels:
    app: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1               # Max pods above desired during update
      maxUnavailable: 1         # Max pods that can be unavailable during update
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: nginx:1.25
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "100m"
            memory: "128Mi"
          limits:
            cpu: "200m"
            memory: "256Mi"
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
```

### Scaling

```bash
# Scale to 5 replicas
kubectl scale deployment web-app --replicas=5

# Scale to 0 (stop all pods but keep the deployment)
kubectl scale deployment web-app --replicas=0

# Auto-scale (Horizontal Pod Autoscaler)
kubectl autoscale deployment web-app --min=3 --max=10 --cpu-percent=80
```

### Updating

```bash
# Update the image (triggers rolling update)
kubectl set image deployment/web-app web=nginx:1.26

# Or edit the YAML directly
kubectl edit deployment web-app

# Or update via YAML file
kubectl apply -f deployment.yaml

# Check rollout status
kubectl rollout status deployment/web-app

# View rollout history
kubectl rollout history deployment/web-app

# View details of a specific revision
kubectl rollout history deployment/web-app --revision=2
```

### Rollbacks

```bash
# Undo the last update (rollback to previous version)
kubectl rollout undo deployment/web-app

# Rollback to a specific revision
kubectl rollout undo deployment/web-app --to-revision=3

# Pause a rollout (for canary-like testing)
kubectl rollout pause deployment/web-app

# Resume the rollout
kubectl rollout resume deployment/web-app
```

---

## 4. Deployment Strategies

### RollingUpdate (Default)

Gradually replaces old pods with new ones:

```
Time 0:  [v1] [v1] [v1]                     ← All old
Time 1:  [v1] [v1] [v1] [v2]                ← New pod starting (maxSurge=1)
Time 2:  [v1] [v1] [v2] [v2]                ← Old pod terminated
Time 3:  [v1] [v2] [v2] [v2]                ← Another old terminated
Time 4:  [v2] [v2] [v2]                     ← All new ✅
```

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%              # Can have 25% more pods than desired during update
    maxUnavailable: 25%        # Max 25% of pods can be unavailable during update
```

### Recreate

Kill all old pods first, then create new ones. **Causes downtime.**

```
Time 0:  [v1] [v1] [v1]                     ← All old
Time 1:  [   ] [   ] [   ]                  ← All killed (DOWNTIME!)
Time 2:  [v2] [v2] [v2]                     ← All new
```

```yaml
strategy:
  type: Recreate               # Use when you can't have two versions running
```

---

## 5. DaemonSets

A **DaemonSet** ensures that **every node** (or selected nodes) runs a copy of a pod.

**Use cases:**
- Log collectors (Fluentd, Filebeat) on every node
- Monitoring agents (Prometheus Node Exporter) on every node
- Network plugins (kube-proxy, Calico) on every node
- Storage plugins on every node

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-monitor
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: node-monitor
  template:
    metadata:
      labels:
        app: node-monitor
    spec:
      tolerations:               # Allows running on control-plane nodes too
      - key: node-role.kubernetes.io/control-plane
        operator: Exists
        effect: NoSchedule
      containers:
      - name: monitor
        image: prom/node-exporter:latest
        ports:
        - containerPort: 9100
        resources:
          requests:
            cpu: "50m"
            memory: "64Mi"
          limits:
            cpu: "100m"
            memory: "128Mi"
```

```bash
# Create
kubectl apply -f daemonset.yaml

# Check — should show one pod per node
kubectl get daemonset -n monitoring
kubectl get pods -n monitoring -o wide   # See which node each runs on
```

---

## 6. StatefulSets

A **StatefulSet** is for applications that need:
- **Stable, unique network identifiers** (pod-0, pod-1, pod-2)
- **Stable, persistent storage** (each pod gets its own PVC)
- **Ordered deployment and scaling** (pod-0 before pod-1 before pod-2)

**Use cases:** Databases (MySQL, PostgreSQL), message queues (Kafka, RabbitMQ), distributed systems (ZooKeeper, etcd)

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres-headless    # Required: headless service name
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:16
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_PASSWORD
          value: "mysecretpassword"
        volumeMounts:
        - name: data
          mountPath: /var/lib/postgresql/data
  
  volumeClaimTemplates:            # Each pod gets its OWN PVC
  - metadata:
      name: data
    spec:
      accessModes: ["ReadWriteOnce"]
      resources:
        requests:
          storage: 10Gi
```

### Key Differences: Deployment vs StatefulSet

| Feature | Deployment | StatefulSet |
|---------|-----------|-------------|
| Pod names | Random (web-abc123) | Ordered (web-0, web-1, web-2) |
| Storage | Shared or none | Each pod gets unique PVC |
| Scaling | All at once | One by one, in order |
| Deletion | All at once | Reverse order (2, 1, 0) |
| DNS | Via Service only | Each pod gets DNS: `pod-0.service.namespace` |

---

## 7. Jobs

A **Job** runs pods to **completion**. The pod runs, does its work, and exits.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: data-migration
spec:
  completions: 1                 # How many times to run successfully
  parallelism: 1                 # How many pods to run in parallel
  backoffLimit: 4                # Max retries on failure
  activeDeadlineSeconds: 600     # Timeout (10 minutes)
  ttlSecondsAfterFinished: 300   # Auto-delete 5 min after completion
  template:
    spec:
      restartPolicy: OnFailure   # REQUIRED: Never or OnFailure
      containers:
      - name: migrate
        image: my-migration:v1
        command: ["python", "migrate.py"]
```

### Parallel Jobs

```yaml
# Process 10 items with 3 workers at a time
spec:
  completions: 10       # Need 10 successful completions
  parallelism: 3        # Run 3 pods at a time
```

```bash
kubectl create job test-job --image=busybox -- echo "Hello from Job"
kubectl get jobs
kubectl get pods          # Job creates a pod
kubectl logs <job-pod>    # See the output
kubectl delete job test-job
```

---

## 8. CronJobs

A **CronJob** creates Jobs on a schedule (like Linux cron).

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: db-backup
spec:
  schedule: "0 2 * * *"          # At 2:00 AM every day
  concurrencyPolicy: Forbid       # Don't start new if previous still running
  successfulJobsHistoryLimit: 3   # Keep last 3 successful jobs
  failedJobsHistoryLimit: 1       # Keep last 1 failed job
  startingDeadlineSeconds: 200    # If missed by 200s, skip this run
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
          - name: backup
            image: postgres:16
            command: ["pg_dump", "-h", "postgres", "-U", "admin", "mydb"]
```

### Cron Schedule Format
```
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of month (1 - 31)
│ │ │ ┌───────────── month (1 - 12)
│ │ │ │ ┌───────────── day of week (0 - 6, Sun=0)
│ │ │ │ │
* * * * *

Examples:
  "*/5 * * * *"     Every 5 minutes
  "0 * * * *"       Every hour
  "0 2 * * *"       Daily at 2 AM
  "0 0 * * 0"       Weekly on Sunday midnight
  "0 0 1 * *"       Monthly on the 1st
```

```bash
kubectl create cronjob test-cron --image=busybox --schedule="*/1 * * * *" -- echo "Tick"
kubectl get cronjobs
kubectl get jobs --watch    # Watch jobs being created every minute
kubectl delete cronjob test-cron
```

---

## 9. Choosing the Right Controller

```
Is the workload long-running? (web servers, APIs, databases)
├── Yes → Is it stateless?
│   ├── Yes → Does it need to run on every node?
│   │   ├── Yes → DaemonSet
│   │   └── No → Deployment ⭐ (most common)
│   └── No → StatefulSet (databases, distributed systems)
└── No → Is it a one-time task?
    ├── Yes → Job
    └── No → CronJob (scheduled tasks)
```

---

## 10. Essential kubectl Commands

```bash
# ═══════════ DEPLOYMENTS ═══════════
kubectl create deployment nginx --image=nginx --replicas=3
kubectl get deployments
kubectl describe deployment nginx
kubectl scale deployment nginx --replicas=5
kubectl set image deployment/nginx nginx=nginx:1.26
kubectl rollout status deployment/nginx
kubectl rollout history deployment/nginx
kubectl rollout undo deployment/nginx
kubectl rollout undo deployment/nginx --to-revision=2
kubectl rollout pause deployment/nginx
kubectl rollout resume deployment/nginx
kubectl delete deployment nginx

# ═══════════ REPLICASETS ═══════════
kubectl get replicasets
kubectl describe rs <rs-name>
kubectl scale rs <rs-name> --replicas=5    # Usually done via deployment

# ═══════════ DAEMONSETS ═══════════
kubectl get daemonsets -A
kubectl describe daemonset <name>
kubectl rollout status daemonset/<name>

# ═══════════ STATEFULSETS ═══════════
kubectl get statefulsets
kubectl scale statefulset <name> --replicas=5
kubectl rollout status statefulset/<name>

# ═══════════ JOBS ═══════════
kubectl create job test --image=busybox -- echo "Hello"
kubectl get jobs
kubectl describe job test
kubectl logs job/test
kubectl delete job test

# ═══════════ CRONJOBS ═══════════
kubectl create cronjob test --image=busybox --schedule="*/5 * * * *" -- echo "Tick"
kubectl get cronjobs
kubectl create job manual-run --from=cronjob/test    # Trigger manually
kubectl delete cronjob test
```

---

## 11. Lab Exercises

### Lab 4.1: Deployment Lifecycle

```bash
# 1. Create deployment
kubectl create deployment web --image=nginx:1.24 --replicas=3
kubectl get deployment,rs,pods

# 2. Scale up
kubectl scale deployment web --replicas=5
kubectl get pods   # Should see 5

# 3. Update image (rolling update)
kubectl set image deployment/web nginx=nginx:1.25
kubectl rollout status deployment/web
kubectl get rs     # Notice OLD and NEW ReplicaSet

# 4. Check history
kubectl rollout history deployment/web

# 5. Update again (to trigger another revision)
kubectl set image deployment/web nginx=nginx:1.26
kubectl rollout status deployment/web

# 6. Rollback!
kubectl rollout undo deployment/web
kubectl describe deployment web | grep Image   # Should be 1.25 again

# 7. Clean up
kubectl delete deployment web
```

### Lab 4.2: DaemonSet

```bash
# Create a monitoring DaemonSet
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: monitor-agent
spec:
  selector:
    matchLabels:
      app: monitor
  template:
    metadata:
      labels:
        app: monitor
    spec:
      containers:
      - name: agent
        image: busybox:1.36
        command: ['sh', '-c', 'while true; do echo "Node: \$(hostname) is alive"; sleep 30; done']
        resources:
          requests:
            cpu: "10m"
            memory: "16Mi"
EOF

# Check — one pod per worker node
kubectl get daemonset
kubectl get pods -o wide    # Note which node each runs on
kubectl logs <any-pod-name>
kubectl delete daemonset monitor-agent
```

### Lab 4.3: Jobs

```bash
# Create a job that calculates pi
cat <<EOF | kubectl apply -f -
apiVersion: batch/v1
kind: Job
metadata:
  name: pi-calc
spec:
  completions: 5
  parallelism: 2
  template:
    spec:
      restartPolicy: Never
      containers:
      - name: pi
        image: perl:5.34
        command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(2000)"]
EOF

kubectl get jobs --watch   # Watch completions increment
kubectl get pods           # See parallel pods
kubectl logs <pod-name>    # See pi digits!
kubectl delete job pi-calc
```

---

## ✅ Module 4 Checklist

- [ ] You understand why you should never create bare pods
- [ ] You can create, scale, update, and rollback Deployments
- [ ] You understand rolling update vs recreate strategy
- [ ] You know when to use DaemonSets, StatefulSets, Jobs, and CronJobs
- [ ] You can check rollout status and history
- [ ] You've practiced rollbacks

---

**Next → [Module 05: Services & Networking](./05-services-and-networking.md)**
