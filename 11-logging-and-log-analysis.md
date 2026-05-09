# Module 11: Logging & Log Analysis

> **Goal**: Master Kubernetes logging — kubectl logs, log architecture, centralized logging with EFK stack, and troubleshooting with logs.

---

## 📖 Table of Contents

1. [Kubernetes Logging Architecture](#1-logging-architecture)
2. [kubectl logs — Master the Commands](#2-kubectl-logs)
3. [Where Do Logs Actually Go?](#3-where-logs-go)
4. [Centralized Logging — The EFK Stack](#4-centralized-logging)
5. [Structured Logging Best Practices](#5-structured-logging)
6. [SRE Log Investigation Workflow](#6-sre-log-investigation-workflow)
7. [Lab Exercises](#7-lab-exercises)

---

## 1. Logging Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Worker Node                       │
│                                                     │
│  ┌──────────┐    stdout/stderr     ┌──────────────┐ │
│  │Container │ ──────────────────► │ /var/log/     │ │
│  │  (app)   │                     │ containers/   │ │
│  └──────────┘                     │ <id>.log      │ │
│                                   └──────┬────────┘ │
│                                          │          │
│  ┌──────────────────────┐                │          │
│  │  Log Agent           │ ◄──────────────┘          │
│  │  (Fluentd/Filebeat)  │                           │
│  │  (runs as DaemonSet) │                           │
│  └──────────┬───────────┘                           │
└─────────────┼───────────────────────────────────────┘
              │
              ▼
   ┌─────────────────────┐     ┌────────────────┐
   │  Elasticsearch /    │ ──► │    Kibana /     │
   │  Loki               │     │    Grafana      │
   │  (Storage)          │     │    (Dashboard)  │
   └─────────────────────┘     └────────────────┘
```

### Three Levels of Logging

| Level | Source | Example |
|-------|--------|---------|
| **Container logs** | Application stdout/stderr | App errors, request logs |
| **Node logs** | kubelet, container runtime | System events, container lifecycle |
| **Cluster logs** | API server, scheduler, etcd | Auth failures, scheduling decisions |

---

## 2. kubectl logs — Master the Commands

### Basic Usage

```bash
# View logs of a pod
kubectl logs my-pod

# View logs of a specific container in a multi-container pod
kubectl logs my-pod -c sidecar

# View logs from ALL containers in a pod
kubectl logs my-pod --all-containers=true
```

### Filtering & Streaming

```bash
# Follow logs in real-time (like tail -f)
kubectl logs my-pod -f

# Last N lines
kubectl logs my-pod --tail=100

# Logs from the last hour
kubectl logs my-pod --since=1h

# Logs from the last 30 minutes
kubectl logs my-pod --since=30m

# Logs since a specific time
kubectl logs my-pod --since-time='2024-01-15T10:00:00Z'

# Add timestamps to each line
kubectl logs my-pod --timestamps=true

# Combine flags
kubectl logs my-pod -f --tail=50 --timestamps --since=10m
```

### Previous Container Logs (CRITICAL for debugging crashes)

```bash
# When a container crashes and restarts, you lose its logs
# Use --previous to get logs from the CRASHED container
kubectl logs my-pod --previous
kubectl logs my-pod -c my-container --previous

# This is essential for debugging CrashLoopBackOff!
```

### Logs from Multiple Pods

```bash
# Logs from ALL pods with a specific label
kubectl logs -l app=web

# Follow logs from all pods with a label
kubectl logs -l app=web -f

# Logs from all containers in all matching pods
kubectl logs -l app=web --all-containers

# Logs from a Deployment
kubectl logs deployment/web

# Logs from a Job
kubectl logs job/my-job

# Logs from a StatefulSet
kubectl logs statefulset/postgres
```

### Saving Logs

```bash
# Save to file
kubectl logs my-pod > pod-logs.txt

# Save with timestamps
kubectl logs my-pod --timestamps > pod-logs.txt

# Save all containers
kubectl logs my-pod --all-containers > all-containers.txt

# Follow and save simultaneously
kubectl logs my-pod -f | tee live-logs.txt
```

---

## 3. Where Logs Go

### Container Logs on the Node

```bash
# SSH into the node (minikube or kind)
minikube ssh
# OR
docker exec -it kind-worker bash

# Container logs are stored at:
ls /var/log/containers/
# my-pod_default_nginx-abc123.log → symlink to:
# /var/log/pods/<namespace>_<pod-name>_<uid>/<container-name>/0.log

# View directly:
cat /var/log/containers/my-pod_default_nginx-*.log
```

### System Component Logs

```bash
# API Server logs
kubectl logs -n kube-system kube-apiserver-<node-name>

# Scheduler logs
kubectl logs -n kube-system kube-scheduler-<node-name>

# Controller Manager logs
kubectl logs -n kube-system kube-controller-manager-<node-name>

# etcd logs
kubectl logs -n kube-system etcd-<node-name>

# kubelet logs (on the node itself)
journalctl -u kubelet               # systemd-based systems
journalctl -u kubelet --since="1 hour ago"
journalctl -u kubelet -f            # Follow

# kube-proxy logs
kubectl logs -n kube-system -l k8s-app=kube-proxy

# CoreDNS logs
kubectl logs -n kube-system -l k8s-app=kube-dns
```

---

## 4. Centralized Logging — The EFK Stack

### What is EFK?

| Component | Role |
|-----------|------|
| **Elasticsearch** | Stores and indexes logs |
| **Fluentd** | Collects and ships logs (DaemonSet on each node) |
| **Kibana** | Web UI for searching and visualizing logs |

### Alternative: Loki + Promtail + Grafana

A lighter-weight alternative (recommended for smaller clusters):

```bash
# Install Loki stack with Helm
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm install loki grafana/loki-stack \
  --namespace monitoring \
  --set grafana.enabled=true \
  --set promtail.enabled=true

# Access Grafana (already has Loki as data source)
kubectl port-forward -n monitoring svc/loki-grafana 3000:80
```

### Install EFK with Helm

```bash
# Install Elasticsearch
helm repo add elastic https://helm.elastic.co
helm install elasticsearch elastic/elasticsearch \
  --namespace logging --create-namespace \
  --set replicas=1 \
  --set minimumMasterNodes=1 \
  --set resources.requests.memory=1Gi

# Install Kibana
helm install kibana elastic/kibana \
  --namespace logging

# Install Fluentd (or Fluent Bit — lighter alternative)
helm repo add fluent https://fluent.github.io/helm-charts
helm install fluent-bit fluent/fluent-bit \
  --namespace logging

# Access Kibana
kubectl port-forward -n logging svc/kibana-kibana 5601:5601
# Open http://localhost:5601
```

---

## 5. Structured Logging Best Practices

### Use JSON Logs

```json
{
  "timestamp": "2024-01-15T10:30:00Z",
  "level": "ERROR",
  "message": "Failed to connect to database",
  "service": "user-api",
  "trace_id": "abc-123-def",
  "error": "connection refused",
  "host": "postgres:5432",
  "retry_count": 3
}
```

### Why Structured Logging?

- **Searchable** in Elasticsearch/Loki
- **Filterable** by level, service, trace_id
- **Parseable** automatically by log agents
- **Correlatable** across services using trace_id

---

## 6. SRE Log Investigation Workflow

### Step-by-Step: When Something Goes Wrong

```
🚨 Alert fires: "Pod CrashLoopBackOff"
│
├── Step 1: Check pod status
│   kubectl get pods -o wide
│   kubectl describe pod <name>    # Check Events section!
│
├── Step 2: Check current container logs
│   kubectl logs <pod-name>
│   kubectl logs <pod-name> --tail=100
│
├── Step 3: Check PREVIOUS container logs (if restarting)
│   kubectl logs <pod-name> --previous
│
├── Step 4: Check events
│   kubectl get events --sort-by='.lastTimestamp' | tail -20
│   kubectl get events --field-selector involvedObject.name=<pod-name>
│
├── Step 5: Check node health
│   kubectl describe node <node-name>    # Conditions section
│   kubectl top nodes                     # Resource exhaustion?
│
├── Step 6: Check related resources
│   kubectl describe deployment <name>
│   kubectl get rs                        # ReplicaSet issues?
│   kubectl describe svc <name>           # Service misconfigured?
│
├── Step 7: Check centralized logs (Kibana/Grafana)
│   Search by pod name, namespace, time range
│   Look for ERROR, FATAL, PANIC log levels
│   Check correlated services (same trace_id)
│
└── Step 8: Check system logs (if needed)
    kubectl logs -n kube-system <apiserver>
    kubectl logs -n kube-system <scheduler>
    # On the node: journalctl -u kubelet
```

### Log Patterns to Watch For

| Pattern | Meaning | Action |
|---------|---------|--------|
| `OOMKilled` | Container exceeded memory limit | Increase limits or fix memory leak |
| `CrashLoopBackOff` | Container keeps crashing | Check `--previous` logs |
| `ImagePullBackOff` | Can't pull container image | Check image name, registry auth |
| `FailedScheduling` | No node can run the pod | Check resources, taints, selectors |
| `connection refused` | Can't reach a service | Check service exists, DNS, network policy |
| `permission denied` | RBAC or filesystem issue | Check RBAC, security context |
| `timeout` | Downstream service slow | Check target service health |

---

## 7. Lab Exercises

### Lab 11.1: Log Investigation Practice

```bash
# 1. Create a pod that logs continuously
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: log-demo
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ['sh', '-c', 'i=0; while true; do i=$((i+1)); if [ $((i % 10)) -eq 0 ]; then echo "ERROR: Something went wrong at count $i"; else echo "INFO: Processing item $i"; fi; sleep 1; done']
EOF

# 2. Practice log commands
kubectl logs log-demo                    # View all logs
kubectl logs log-demo --tail=5           # Last 5 lines
kubectl logs log-demo -f                 # Follow (Ctrl+C to stop)
kubectl logs log-demo --since=30s        # Last 30 seconds
kubectl logs log-demo --timestamps       # With timestamps

# 3. Search for errors
kubectl logs log-demo | grep ERROR
kubectl logs log-demo | grep -c ERROR    # Count errors

# 4. Clean up
kubectl delete pod log-demo
```

### Lab 11.2: Debugging a Crashing Pod

```bash
# 1. Create a pod that crashes
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: crash-demo
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ['sh', '-c', 'echo "Starting app..."; echo "Loading config..."; echo "ERROR: Config file /etc/app/config.yaml not found!"; exit 1']
EOF

# 2. Observe the crash loop
kubectl get pods -w                      # Watch status change
# STATUS will cycle: Running → Error → CrashLoopBackOff

# 3. Investigate
kubectl describe pod crash-demo          # Check Events and State
kubectl logs crash-demo                  # Current (might be empty if just restarted)
kubectl logs crash-demo --previous       # PREVIOUS container — shows the error!

# 4. The error tells us: missing config file
# FIX: Create a ConfigMap and mount it

# 5. Clean up
kubectl delete pod crash-demo
```

### Lab 11.3: Multi-Container Log Analysis

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: multi-log
spec:
  containers:
  - name: web
    image: busybox:1.36
    command: ['sh', '-c', 'while true; do echo "[WEB] Serving request"; sleep 2; done']
  - name: worker
    image: busybox:1.36
    command: ['sh', '-c', 'while true; do echo "[WORKER] Processing job"; sleep 3; done']
  - name: monitor
    image: busybox:1.36
    command: ['sh', '-c', 'while true; do echo "[MONITOR] Health check OK"; sleep 5; done']
EOF

# View logs from each container
kubectl logs multi-log -c web
kubectl logs multi-log -c worker
kubectl logs multi-log -c monitor

# View all containers
kubectl logs multi-log --all-containers

# Follow specific container
kubectl logs multi-log -c web -f

kubectl delete pod multi-log
```

---

## ✅ Module 11 Checklist

- [ ] You can use all `kubectl logs` variations
- [ ] You know about `--previous` for crash debugging
- [ ] You understand where logs are stored on nodes
- [ ] You know the EFK/Loki logging stacks
- [ ] You can follow the SRE log investigation workflow
- [ ] You know common error log patterns

---

**Next → [Module 12: Troubleshooting Masterclass](./12-troubleshooting-masterclass.md)**
