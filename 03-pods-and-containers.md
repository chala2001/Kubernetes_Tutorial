# Module 03: Core Objects — Pods & Containers

> **Goal**: Master Pods — the atomic unit of Kubernetes. Understand single-container, multi-container patterns, init containers, lifecycle hooks, and resource management.

---

## 📖 Table of Contents

1. [What is a Pod?](#1-what-is-a-pod)
2. [Creating Pods — Imperative vs Declarative](#2-creating-pods)
3. [Pod YAML Deep Dive](#3-pod-yaml-deep-dive)
4. [Multi-Container Pod Patterns](#4-multi-container-pod-patterns)
5. [Init Containers](#5-init-containers)
6. [Container Lifecycle & Hooks](#6-container-lifecycle--hooks)
7. [Resource Requests & Limits](#7-resource-requests--limits)
8. [Health Checks (Probes)](#8-health-checks-probes)
9. [Pod Phases & Conditions](#9-pod-phases--conditions)
10. [Restart Policies](#10-restart-policies)
11. [Essential kubectl Commands for Pods](#11-essential-kubectl-commands-for-pods)
12. [Lab Exercises](#12-lab-exercises)

---

## 1. What is a Pod?

A **Pod** is the **smallest deployable unit** in Kubernetes. It's NOT a container — it's a **wrapper around one or more containers** that share:

- **Network namespace** — All containers in a pod share the same IP address and port space
- **Storage volumes** — Containers can share mounted volumes
- **Lifecycle** — All containers in a pod are scheduled together and die together

```
┌─────────────────── Pod ───────────────────┐
│                                           │
│  ┌───────────┐  ┌───────────┐             │
│  │Container 1│  │Container 2│             │
│  │  (nginx)  │  │  (fluentd)│             │
│  └───────────┘  └───────────┘             │
│                                           │
│  Shared Network: 10.244.1.5               │
│  Shared Volume: /var/log                  │
│                                           │
└───────────────────────────────────────────┘
```

### Why Pods and Not Just Containers?

Some applications need tightly coupled helper processes:
- A web server + a log shipper (they need the same filesystem)
- An app + a proxy sidecar (they need the same network)
- A main process + a config reloader

**Pods group containers that MUST run together.**

> 🔑 **Rule of thumb:** 90% of pods have exactly ONE container. Multi-container pods are for specific patterns.

---

## 2. Creating Pods

### Imperative Way (Quick, for testing)

```bash
# Create a pod running nginx
kubectl run my-nginx --image=nginx:1.25

# Create with a specific port exposed
kubectl run my-nginx --image=nginx:1.25 --port=80

# Create and immediately see its YAML (dry-run)
kubectl run my-nginx --image=nginx:1.25 --dry-run=client -o yaml

# Create with environment variables
kubectl run my-app --image=busybox --env="DB_HOST=postgres" --env="DB_PORT=5432" -- sleep 3600

# Create with labels
kubectl run my-nginx --image=nginx:1.25 --labels="app=web,tier=frontend"

# Create with resource limits
kubectl run my-nginx --image=nginx:1.25 --requests="cpu=100m,memory=128Mi" --limits="cpu=200m,memory=256Mi"
```

### Declarative Way (Production, recommended)

Create a file `pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-nginx
  namespace: default
  labels:
    app: web
    tier: frontend
    version: v1
  annotations:
    description: "My first nginx pod"
spec:
  containers:
  - name: nginx
    image: nginx:1.25
    ports:
    - containerPort: 80
      protocol: TCP
```

```bash
# Apply the YAML
kubectl apply -f pod.yaml

# Check if it's running
kubectl get pods

# See detailed info
kubectl describe pod my-nginx
```

---

## 3. Pod YAML Deep Dive

Every field explained:

```yaml
apiVersion: v1                    # API version (v1 for core resources like Pod)
kind: Pod                         # Object type
metadata:
  name: complete-pod              # Pod name (must be unique in namespace)
  namespace: default              # Which namespace (defaults to "default")
  labels:                         # Key-value pairs for selection/filtering
    app: my-app
    environment: production
    team: backend
  annotations:                    # Non-selecting metadata
    build: "2024-01-15"
    owner: "team-alpha"
spec:
  restartPolicy: Always           # Always | OnFailure | Never
  terminationGracePeriodSeconds: 30  # Time to wait before force-killing
  
  # Node selection
  nodeSelector:                   # Simple node selection by label
    disk: ssd
  
  # DNS settings
  dnsPolicy: ClusterFirst         # ClusterFirst | Default | None
  
  # Service account
  serviceAccountName: default     # Which ServiceAccount to use
  
  # Security
  securityContext:                # Pod-level security settings
    runAsUser: 1000               # Run as user ID 1000
    runAsGroup: 3000              # Run as group ID 3000
    fsGroup: 2000                 # Filesystem group
  
  containers:
  - name: app                    # Container name (unique within pod)
    image: my-app:v2.1           # Container image
    imagePullPolicy: IfNotPresent  # Always | IfNotPresent | Never
    
    command: ["./start.sh"]      # Override ENTRYPOINT
    args: ["--port", "8080"]     # Override CMD
    
    ports:
    - name: http                 # Port name (for services to reference)
      containerPort: 8080        # Port the container listens on
      protocol: TCP              # TCP | UDP
    
    env:                         # Environment variables
    - name: DB_HOST
      value: "postgres.default.svc.cluster.local"
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-secret
          key: password
    
    envFrom:                     # Load all keys from ConfigMap/Secret
    - configMapRef:
        name: app-config
    
    resources:                   # Resource requests and limits
      requests:
        cpu: "100m"             # 100 millicores = 0.1 CPU
        memory: "128Mi"         # 128 Mebibytes
      limits:
        cpu: "500m"             # Max 0.5 CPU
        memory: "512Mi"         # Max 512 MiB (OOM killed if exceeded)
    
    volumeMounts:                # Mount volumes into this container
    - name: data-volume
      mountPath: /data
      readOnly: false
    - name: config-volume
      mountPath: /etc/config
      readOnly: true
    
    livenessProbe:               # "Is this container alive?"
      httpGet:
        path: /healthz
        port: 8080
      initialDelaySeconds: 15
      periodSeconds: 10
      failureThreshold: 3
    
    readinessProbe:              # "Is this container ready to serve traffic?"
      httpGet:
        path: /ready
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
      failureThreshold: 3
    
    startupProbe:                # "Has this container started yet?"
      httpGet:
        path: /healthz
        port: 8080
      failureThreshold: 30
      periodSeconds: 10
  
  volumes:                       # Volumes available to containers
  - name: data-volume
    emptyDir: {}                 # Temporary, deleted when pod dies
  - name: config-volume
    configMap:
      name: app-config
```

---

## 4. Multi-Container Pod Patterns

### Pattern 1: Sidecar

A helper container that enhances the main container.

```yaml
# Example: Log shipping sidecar
apiVersion: v1
kind: Pod
metadata:
  name: app-with-log-shipper
spec:
  containers:
  - name: app                    # Main application
    image: my-app:v1
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
  
  - name: log-shipper            # Sidecar: ships logs to central system
    image: fluentd:latest
    volumeMounts:
    - name: logs
      mountPath: /var/log/app
      readOnly: true
  
  volumes:
  - name: logs
    emptyDir: {}                 # Shared between both containers
```

### Pattern 2: Ambassador

A proxy container that handles external connections.

```yaml
# Example: Database connection proxy
apiVersion: v1
kind: Pod
metadata:
  name: app-with-proxy
spec:
  containers:
  - name: app
    image: my-app:v1
    env:
    - name: DB_HOST
      value: "localhost"        # Connects to ambassador on localhost
    - name: DB_PORT
      value: "5432"
  
  - name: db-proxy              # Ambassador: proxies DB connections
    image: cloud-sql-proxy:latest
    args: ["--instances=my-project:us-central1:my-db=tcp:5432"]
```

### Pattern 3: Adapter

A container that transforms the output of the main container.

```yaml
# Example: Metrics format adapter
apiVersion: v1
kind: Pod
metadata:
  name: app-with-adapter
spec:
  containers:
  - name: app
    image: legacy-app:v1        # Outputs metrics in custom format
    volumeMounts:
    - name: metrics
      mountPath: /metrics
  
  - name: metrics-adapter       # Converts metrics to Prometheus format
    image: prom-adapter:v1
    ports:
    - containerPort: 9090
    volumeMounts:
    - name: metrics
      mountPath: /metrics
      readOnly: true
  
  volumes:
  - name: metrics
    emptyDir: {}
```

---

## 5. Init Containers

Init containers run **before** the main containers start. They run **sequentially** and must complete successfully.

**Use cases:**
- Wait for a dependency to be available
- Download configuration files
- Set up database schemas
- Clone a git repository

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-init
spec:
  initContainers:
  - name: wait-for-db           # Init 1: Wait for database
    image: busybox:1.36
    command: ['sh', '-c', 'until nslookup postgres.default.svc.cluster.local; do echo waiting for db; sleep 2; done']
  
  - name: download-config       # Init 2: Download config (runs after init 1)
    image: busybox:1.36
    command: ['wget', '-O', '/config/app.conf', 'http://config-server/app.conf']
    volumeMounts:
    - name: config
      mountPath: /config
  
  containers:
  - name: app                   # Main container (runs after ALL inits succeed)
    image: my-app:v1
    volumeMounts:
    - name: config
      mountPath: /etc/app
  
  volumes:
  - name: config
    emptyDir: {}
```

---

## 6. Container Lifecycle & Hooks

### Lifecycle Hooks

```yaml
spec:
  containers:
  - name: app
    image: my-app:v1
    lifecycle:
      postStart:                # Runs immediately after container starts
        exec:
          command: ["/bin/sh", "-c", "echo 'Container started' > /tmp/started"]
      preStop:                  # Runs before container is terminated
        exec:
          command: ["/bin/sh", "-c", "nginx -s quit"]   # Graceful shutdown
```

### Container States

| State | Description |
|-------|-------------|
| **Waiting** | Container is not running yet (pulling image, init containers running) |
| **Running** | Container is executing |
| **Terminated** | Container finished execution (successfully or with error) |

---

## 7. Resource Requests & Limits

### CPU Units
```
1 CPU = 1000m (millicores)
100m = 0.1 CPU = 10% of one core
500m = 0.5 CPU = 50% of one core
```

### Memory Units
```
128Mi = 128 Mebibytes (1 MiB = 1,048,576 bytes)
1Gi = 1 Gibibyte
256M = 256 Megabytes (1 MB = 1,000,000 bytes)
```

### What Happens When Limits Are Exceeded?

| Resource | Over Request | Over Limit |
|----------|-------------|------------|
| **CPU** | Can use more if available | **Throttled** (slowed down, not killed) |
| **Memory** | Can use more if available | **OOM Killed** (container is terminated!) |

```yaml
resources:
  requests:                   # Minimum guaranteed resources
    cpu: "250m"              # Scheduler uses this to place the pod
    memory: "256Mi"          # Node must have this much free
  limits:                     # Maximum allowed resources
    cpu: "500m"              # Throttled if exceeded
    memory: "512Mi"          # OOM killed if exceeded
```

> 🚨 **SRE Critical:** Always set resource requests AND limits. Without them, a single pod can consume all node resources and crash everything else.

---

## 8. Health Checks (Probes)

### Three Types of Probes

| Probe | Question | Failure Action |
|-------|----------|----------------|
| **Liveness** | "Is the container alive?" | Container is **restarted** |
| **Readiness** | "Can it serve traffic?" | Container is **removed from Service endpoints** |
| **Startup** | "Has it finished starting?" | Container is **restarted** (after failureThreshold) |

### Probe Methods

```yaml
# Method 1: HTTP GET
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
    httpHeaders:
    - name: Custom-Header
      value: HealthCheck

# Method 2: TCP Socket
livenessProbe:
  tcpSocket:
    port: 3306                # Just checks if the port is open

# Method 3: Exec Command
livenessProbe:
  exec:
    command:
    - cat
    - /tmp/healthy            # Returns 0 = healthy, non-zero = unhealthy

# Method 4: gRPC (Kubernetes 1.24+)
livenessProbe:
  grpc:
    port: 50051
```

### Probe Timing Parameters

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 15    # Wait 15s after container starts before first check
  periodSeconds: 10          # Check every 10 seconds
  timeoutSeconds: 3          # Each check times out after 3 seconds
  successThreshold: 1        # 1 success = healthy
  failureThreshold: 3        # 3 failures in a row = unhealthy → restart
```

---

## 9. Pod Phases & Conditions

### Pod Phases

| Phase | Description |
|-------|-------------|
| **Pending** | Pod accepted but not running (scheduling, image pull) |
| **Running** | At least one container is running |
| **Succeeded** | All containers completed successfully (exit code 0) |
| **Failed** | All containers terminated, at least one failed |
| **Unknown** | Pod state cannot be determined (node communication error) |

### Pod Conditions

```bash
kubectl describe pod my-pod
# Look for "Conditions:" section

# Conditions:
#   Type              Status
#   Initialized       True     # All init containers completed
#   Ready             True     # Pod can serve traffic
#   ContainersReady   True     # All containers are ready
#   PodScheduled      True     # Pod has been assigned to a node
```

---

## 10. Restart Policies

| Policy | Behavior | Use Case |
|--------|----------|----------|
| `Always` | Always restart (default) | Web servers, APIs, long-running services |
| `OnFailure` | Restart only on failure (non-zero exit) | Jobs, batch processing |
| `Never` | Never restart | One-shot tasks, debugging |

---

## 11. Essential kubectl Commands for Pods

```bash
# ═══════════ CREATE ═══════════
kubectl run nginx --image=nginx                      # Create a pod
kubectl apply -f pod.yaml                            # Create from YAML
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml   # Generate YAML

# ═══════════ READ ═══════════
kubectl get pods                                     # List pods in default namespace
kubectl get pods -n kube-system                      # List pods in specific namespace
kubectl get pods --all-namespaces                    # List pods in ALL namespaces
kubectl get pods -o wide                             # Show more details (IP, Node)
kubectl get pods -o yaml                             # Full YAML output
kubectl get pods -o json                             # Full JSON output
kubectl get pods --show-labels                       # Show labels
kubectl get pods -l app=web                          # Filter by label
kubectl get pods -l 'app in (web,api)'               # Filter by label set
kubectl get pods --field-selector status.phase=Running  # Filter by field
kubectl get pods --sort-by='.metadata.creationTimestamp' # Sort by creation time
kubectl get pods -w                                  # Watch for changes (live)

# ═══════════ DESCRIBE (detailed info) ═══════════
kubectl describe pod nginx                           # Full details + events
kubectl describe pod nginx | grep -A5 "Events"       # Just the events

# ═══════════ LOGS ═══════════
kubectl logs nginx                                   # View logs
kubectl logs nginx -c sidecar                        # Logs from specific container
kubectl logs nginx --previous                        # Logs from previous (crashed) container
kubectl logs nginx -f                                # Follow/stream logs (like tail -f)
kubectl logs nginx --tail=50                         # Last 50 lines
kubectl logs nginx --since=1h                        # Logs from last hour
kubectl logs nginx --timestamps                      # Add timestamps

# ═══════════ EXEC (run commands inside) ═══════════
kubectl exec nginx -- ls /usr/share/nginx/html       # Run a command
kubectl exec -it nginx -- /bin/bash                  # Interactive shell
kubectl exec -it nginx -c sidecar -- /bin/sh         # Shell into specific container

# ═══════════ PORT FORWARD ═══════════
kubectl port-forward pod/nginx 8080:80               # Forward local:8080 → pod:80

# ═══════════ COPY FILES ═══════════
kubectl cp nginx:/etc/nginx/nginx.conf ./nginx.conf  # Copy FROM pod
kubectl cp ./index.html nginx:/usr/share/nginx/html/ # Copy TO pod

# ═══════════ DELETE ═══════════
kubectl delete pod nginx                             # Delete by name
kubectl delete pod nginx --grace-period=0 --force    # Force delete immediately
kubectl delete -f pod.yaml                           # Delete from YAML
kubectl delete pods --all                            # Delete ALL pods in namespace
kubectl delete pods -l app=web                       # Delete by label
```

---

## 12. Lab Exercises

### Lab 3.1: Create and Explore Pods

```bash
# 1. Create a simple nginx pod
kubectl run lab-nginx --image=nginx:1.25

# 2. Check it's running
kubectl get pods -o wide

# 3. Get detailed information
kubectl describe pod lab-nginx

# 4. View the logs
kubectl logs lab-nginx

# 5. Execute a command inside
kubectl exec lab-nginx -- cat /etc/nginx/nginx.conf

# 6. Get an interactive shell
kubectl exec -it lab-nginx -- /bin/bash
# Inside: curl localhost:80
# Inside: exit

# 7. Port forward and access from browser
kubectl port-forward pod/lab-nginx 8080:80
# Open http://localhost:8080 in your browser

# 8. Clean up
kubectl delete pod lab-nginx
```

### Lab 3.2: Create a Pod from YAML

Create `lab-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: lab-app
  labels:
    app: lab
    tier: frontend
spec:
  containers:
  - name: web
    image: nginx:1.25
    ports:
    - containerPort: 80
    resources:
      requests:
        cpu: "50m"
        memory: "64Mi"
      limits:
        cpu: "100m"
        memory: "128Mi"
    livenessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 10
    readinessProbe:
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 3
      periodSeconds: 5
```

```bash
kubectl apply -f lab-pod.yaml
kubectl get pods
kubectl describe pod lab-app    # Check the probe configuration
kubectl delete -f lab-pod.yaml
```

### Lab 3.3: Multi-Container Pod

Create `multi-container-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: multi-pod
spec:
  containers:
  - name: writer
    image: busybox:1.36
    command: ['sh', '-c', 'while true; do echo "$(date) - Hello from writer" >> /shared/output.log; sleep 5; done']
    volumeMounts:
    - name: shared-data
      mountPath: /shared
  
  - name: reader
    image: busybox:1.36
    command: ['sh', '-c', 'tail -f /shared/output.log']
    volumeMounts:
    - name: shared-data
      mountPath: /shared
  
  volumes:
  - name: shared-data
    emptyDir: {}
```

```bash
kubectl apply -f multi-container-pod.yaml
kubectl get pods                           # Both containers should be 2/2
kubectl logs multi-pod -c writer           # Writer's logs
kubectl logs multi-pod -c reader           # Reader sees writer's output!
kubectl exec multi-pod -c writer -- cat /shared/output.log  # View shared file
kubectl delete -f multi-container-pod.yaml
```

### Lab 3.4: Init Containers

Create `init-container-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: init-demo
spec:
  initContainers:
  - name: init-create-file
    image: busybox:1.36
    command: ['sh', '-c', 'echo "Initialized at $(date)" > /work/init-status.txt && sleep 5']
    volumeMounts:
    - name: workdir
      mountPath: /work
  
  containers:
  - name: app
    image: busybox:1.36
    command: ['sh', '-c', 'cat /work/init-status.txt && sleep 3600']
    volumeMounts:
    - name: workdir
      mountPath: /work
  
  volumes:
  - name: workdir
    emptyDir: {}
```

```bash
kubectl apply -f init-container-pod.yaml
kubectl get pods                            # Watch it go through Init → Running
kubectl logs init-demo -c init-create-file  # Init container logs
kubectl logs init-demo                      # Main container shows init message
kubectl delete -f init-container-pod.yaml
```

### Lab 3.5: Break Things (SRE Practice)

```bash
# 1. Create a pod with a bad image
kubectl run broken --image=nginx:nonexistent
kubectl get pods     # STATUS: ErrImagePull or ImagePullBackOff
kubectl describe pod broken   # Check Events for the error
kubectl delete pod broken

# 2. Create a pod that crashes
kubectl run crasher --image=busybox -- /bin/sh -c "exit 1"
kubectl get pods     # STATUS: CrashLoopBackOff
kubectl describe pod crasher  # See the restart count and events
kubectl logs crasher --previous   # Logs from crashed container
kubectl delete pod crasher

# 3. Create a pod with failing liveness probe
# Create failing-probe.yaml:
# spec.containers[0].livenessProbe.exec.command: ["cat", "/tmp/nonexistent"]
# Watch it get restarted continuously
```

---

## ✅ Module 3 Checklist

- [ ] You understand what a Pod is and why it exists
- [ ] You can create pods imperatively and declaratively
- [ ] You understand multi-container patterns (sidecar, ambassador, adapter)
- [ ] You know what init containers are and when to use them
- [ ] You can set resource requests and limits
- [ ] You understand all three probe types
- [ ] You can view logs, exec into pods, and port-forward
- [ ] You've practiced breaking pods and diagnosing issues

---

**Next → [Module 04: Workload Controllers](./04-workload-controllers.md)**
