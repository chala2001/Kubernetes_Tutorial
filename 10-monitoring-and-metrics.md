# Module 10: Monitoring & Metrics

> **Goal**: Set up monitoring with metrics-server, Prometheus, and Grafana. Understand SLIs, SLOs, SLAs, and alerting for SRE.

---

## 📖 Table of Contents

1. [Why Monitoring Matters for SRE](#1-why-monitoring-matters)
2. [metrics-server — Built-in Metrics](#2-metrics-server)
3. [Prometheus — The Industry Standard](#3-prometheus)
4. [Grafana — Visualization](#4-grafana)
5. [SLIs, SLOs, and SLAs](#5-slis-slos-slas)
6. [Key Kubernetes Metrics to Monitor](#6-key-metrics-to-monitor)
7. [Alerting](#7-alerting)
8. [Lab Exercises](#8-lab-exercises)

---

## 1. Why Monitoring Matters

> *"You can't fix what you can't see."* — SRE Principle

### The Four Golden Signals (Google SRE Book)

| Signal | What It Measures | Example |
|--------|-----------------|---------|
| **Latency** | Time to serve a request | API response time |
| **Traffic** | Demand on the system | Requests per second |
| **Errors** | Rate of failed requests | HTTP 5xx rate |
| **Saturation** | How "full" a resource is | CPU/memory usage |

### The Monitoring Stack

```
Application Metrics → Prometheus (collects & stores) → Grafana (visualizes)
                    → AlertManager (alerts)          → PagerDuty/Slack
Node Metrics ───────┘
K8s Metrics ────────┘
```

---

## 2. metrics-server — Built-in Metrics

metrics-server is a lightweight, in-cluster component that collects resource metrics (CPU, memory) from kubelets.

### Install

```bash
# Minikube
minikube addons enable metrics-server

# kind / other clusters
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# For kind, you may need to add this flag:
# --kubelet-insecure-tls
```

### Using kubectl top

```bash
# Node resource usage
kubectl top nodes
# NAME         CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
# worker-1     250m         12%    1024Mi          51%
# worker-2     180m         9%     890Mi           44%

# Pod resource usage
kubectl top pods
kubectl top pods -A                      # All namespaces
kubectl top pods --sort-by=cpu           # Sort by CPU
kubectl top pods --sort-by=memory        # Sort by memory
kubectl top pods --containers            # Per-container breakdown
kubectl top pods -n kube-system          # System pods
```

### Horizontal Pod Autoscaler (HPA)

HPA uses metrics-server to auto-scale deployments:

```bash
# Create HPA
kubectl autoscale deployment web --min=3 --max=10 --cpu-percent=70

# Check HPA status
kubectl get hpa
# NAME   REFERENCE        TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
# web    Deployment/web   23%/70%   3         10        3          5m
```

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  minReplicas: 3
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300    # Wait 5 min before scaling down
    scaleUp:
      stabilizationWindowSeconds: 60     # Scale up quickly
```

---

## 3. Prometheus — The Industry Standard

### What Prometheus Does

1. **Scrapes metrics** from targets (pods, nodes, services) via HTTP
2. **Stores time-series data** locally
3. **Provides PromQL** — a powerful query language
4. **Fires alerts** via AlertManager

### Install Prometheus Stack (kube-prometheus-stack)

```bash
# Install Helm first (if not installed)
# Windows:
choco install kubernetes-helm

# Add Prometheus community Helm chart
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Install the full stack (Prometheus + Grafana + AlertManager + exporters)
kubectl create namespace monitoring

helm install kube-prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set grafana.adminPassword=admin123
```

### Access Prometheus

```bash
# Port forward to Prometheus
kubectl port-forward -n monitoring svc/kube-prometheus-kube-prome-prometheus 9090:9090

# Open http://localhost:9090
```

### Key PromQL Queries for Kubernetes

```promql
# ══════ NODE METRICS ══════
# CPU usage per node
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# Memory usage per node
(1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) * 100

# Disk usage
(1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100

# ══════ POD METRICS ══════
# CPU usage per pod
sum(rate(container_cpu_usage_seconds_total{namespace="default"}[5m])) by (pod)

# Memory usage per pod
sum(container_memory_working_set_bytes{namespace="default"}) by (pod)

# Pod restart count
kube_pod_container_status_restarts_total

# Pods not in Running state
kube_pod_status_phase{phase!="Running",phase!="Succeeded"} > 0

# ══════ CLUSTER METRICS ══════
# Total pods per namespace
count(kube_pod_info) by (namespace)

# Deployment replicas available vs desired
kube_deployment_status_replicas_available / kube_deployment_spec_replicas

# Node conditions (Ready, DiskPressure, MemoryPressure)
kube_node_status_condition{condition="Ready",status="true"}
```

---

## 4. Grafana — Visualization

### Access Grafana

```bash
# Port forward to Grafana
kubectl port-forward -n monitoring svc/kube-prometheus-grafana 3000:80

# Open http://localhost:3000
# Default login: admin / admin123 (or whatever you set)
```

### Pre-built Dashboards

The kube-prometheus-stack comes with many dashboards:

| Dashboard | What It Shows |
|-----------|--------------|
| Kubernetes / Compute Resources / Cluster | Overall cluster CPU/memory |
| Kubernetes / Compute Resources / Namespace (Pods) | Per-namespace resource usage |
| Kubernetes / Compute Resources / Pod | Detailed pod metrics |
| Kubernetes / Networking / Cluster | Network traffic |
| Node Exporter / Nodes | Host-level metrics |
| CoreDNS | DNS query rates and latency |
| etcd | etcd health and performance |

### Importing Community Dashboards

Popular Grafana dashboard IDs:
- **315** — Kubernetes cluster monitoring
- **6417** — Kubernetes Cluster (Prometheus)
- **13770** — Kubernetes overview
- **1860** — Node Exporter Full

```
In Grafana: Dashboards → Import → Enter ID → Load
```

---

## 5. SLIs, SLOs, and SLAs

### Definitions

| Term | Definition | Example |
|------|-----------|---------|
| **SLI** (Service Level Indicator) | A measurement of service behavior | "99.2% of requests completed in <200ms" |
| **SLO** (Service Level Objective) | A target value for an SLI | "99.9% of requests should complete in <200ms" |
| **SLA** (Service Level Agreement) | A contract with consequences | "If uptime drops below 99.9%, customer gets credits" |

### Example SLOs for a Kubernetes Service

```
Availability SLO:
  SLI: Ratio of successful HTTP responses (non-5xx) to total responses
  Target: 99.95% over a rolling 30-day window
  
Latency SLO:  
  SLI: Ratio of requests served in <300ms to total requests
  Target: 99% over a rolling 30-day window

Error Budget:
  Budget: 100% - 99.95% = 0.05% = ~21.6 minutes/month of allowed downtime
```

### Error Budget

```
Error Budget = 1 - SLO

If SLO = 99.9% availability:
  Error Budget = 0.1% of time
  Per month: 0.001 × 30 × 24 × 60 = 43.2 minutes of allowed downtime

Burn Rate:
  If you've used 80% of your error budget with 20 days left in the month → SLOW DOWN deployments
  If you've used 5% of budget → Safe to deploy and experiment
```

---

## 6. Key Kubernetes Metrics to Monitor

### Critical SRE Metrics

| Category | Metric | Alert Threshold |
|----------|--------|-----------------|
| **Node** | CPU usage | > 80% for 5 min |
| **Node** | Memory usage | > 85% for 5 min |
| **Node** | Disk usage | > 85% |
| **Node** | Node NotReady | Any node |
| **Pod** | CrashLoopBackOff | Any pod |
| **Pod** | OOMKilled | Any pod |
| **Pod** | Restart count | > 5 in 15 min |
| **Pod** | Pending state | > 5 min |
| **Deployment** | Available replicas < desired | Any deployment |
| **API Server** | Request latency | p99 > 1s |
| **API Server** | Error rate | > 1% |
| **etcd** | Leader changes | > 3/hour |
| **etcd** | DB size | > 80% of quota |
| **PVC** | Volume usage | > 85% |

---

## 7. Alerting

### AlertManager Configuration (via kube-prometheus-stack)

```yaml
# Example: PrometheusRule for custom alerts
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: custom-alerts
  namespace: monitoring
  labels:
    release: kube-prometheus     # Must match Prometheus label selector
spec:
  groups:
  - name: pod-alerts
    rules:
    - alert: PodCrashLooping
      expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Pod {{ $labels.pod }} is crash looping"
        description: "Pod {{ $labels.pod }} in namespace {{ $labels.namespace }} has restarted {{ $value }} times in 15 minutes."

    - alert: PodNotReady
      expr: kube_pod_status_ready{condition="true"} == 0
      for: 10m
      labels:
        severity: critical
      annotations:
        summary: "Pod {{ $labels.pod }} is not ready"

    - alert: HighMemoryUsage
      expr: (sum(container_memory_working_set_bytes{namespace!=""}) by (pod, namespace) / sum(kube_pod_container_resource_limits{resource="memory"}) by (pod, namespace)) > 0.9
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "Pod {{ $labels.pod }} memory usage > 90%"
```

---

## 8. Lab Exercises

### Lab 10.1: metrics-server and kubectl top

```bash
# 1. Enable metrics-server
minikube addons enable metrics-server
# OR for kind:
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 2. Wait for it to be ready (1-2 minutes)
kubectl get pods -n kube-system | grep metrics

# 3. Create a deployment
kubectl create deployment stress-test --image=nginx --replicas=5

# 4. Check resource usage
kubectl top nodes
kubectl top pods
kubectl top pods --sort-by=cpu
kubectl top pods --sort-by=memory

# 5. Clean up
kubectl delete deployment stress-test
```

### Lab 10.2: Install Prometheus + Grafana

```bash
# 1. Install Helm
# (Follow Helm installation from Module 14, or use choco install kubernetes-helm)

# 2. Install kube-prometheus-stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring

# 3. Access Prometheus
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090 &
# Open http://localhost:9090
# Try query: kube_pod_info

# 4. Access Grafana
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80 &
# Open http://localhost:3000
# Login: admin / prom-operator
# Browse pre-installed dashboards

# 5. Explore dashboards:
# - "Kubernetes / Compute Resources / Cluster"
# - "Kubernetes / Compute Resources / Namespace (Pods)"
# - "Node Exporter / Nodes"
```

### Lab 10.3: HPA Auto-Scaling

```bash
# 1. Create a deployment with resource requests
kubectl create deployment php-apache --image=registry.k8s.io/hpa-example
kubectl set resources deployment php-apache --requests=cpu=200m
kubectl expose deployment php-apache --port=80

# 2. Create HPA
kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10
kubectl get hpa

# 3. Generate load (in a separate terminal)
kubectl run -i --tty load-generator --rm --image=busybox -- /bin/sh -c "while true; do wget -q -O- http://php-apache; done"

# 4. Watch HPA scale up (in another terminal)
kubectl get hpa -w
kubectl get pods -w

# 5. Stop the load generator (Ctrl+C) and watch it scale down

# 6. Clean up
kubectl delete deployment php-apache
kubectl delete svc php-apache
kubectl delete hpa php-apache
```

---

## ✅ Module 10 Checklist

- [ ] metrics-server is installed and `kubectl top` works
- [ ] You understand the Four Golden Signals
- [ ] You can install and access Prometheus and Grafana
- [ ] You understand SLIs, SLOs, SLAs, and Error Budgets
- [ ] You know the key metrics to monitor in a K8s cluster
- [ ] You can create HPA for auto-scaling

---

**Next → [Module 11: Logging & Log Analysis](./11-logging-and-log-analysis.md)**
