# 🚀 Kubernetes Mastery — Beginner to Pro SRE Course

> **A Complete, Hands-On Kubernetes Course designed for aspiring Site Reliability Engineers (SREs)**

---

## 📋 Course Overview

This course takes you from **zero to production-ready SRE** with Kubernetes. Every module contains:

- 📖 **Deep conceptual explanations** — understand the *why* behind every component
- ⌨️ **Every important kubectl command** — with detailed flags and real output examples
- 🔬 **Hands-on labs** — real exercises you run yourself on your own cluster
- 🔥 **SRE scenarios** — simulate and fix real-world production incidents
- 📊 **Monitoring & observability** — detect issues before they become outages
- 🔧 **Troubleshooting runbooks** — step-by-step recovery procedures

---

## 🗂️ Course Modules

### Part 1: Foundations

| # | Module | Description |
|---|--------|-------------|
| 01 | [Kubernetes Fundamentals](./01-kubernetes-fundamentals.md) | What is K8s, why it exists, architecture deep dive, control plane & worker nodes |
| 02 | [Environment Setup](./02-environment-setup.md) | Install Minikube, kind, kubectl — get your cluster running |
| 03 | [Core Objects — Pods & Containers](./03-pods-and-containers.md) | Pods, multi-container patterns, init containers, lifecycle hooks |
| 04 | [Workload Controllers](./04-workload-controllers.md) | ReplicaSets, Deployments, DaemonSets, StatefulSets, Jobs, CronJobs |
| 05 | [Services & Networking](./05-services-and-networking.md) | ClusterIP, NodePort, LoadBalancer, Ingress, DNS, Network Policies |

### Part 2: Configuration & Storage

| # | Module | Description |
|---|--------|-------------|
| 06 | [Configuration Management](./06-configuration-management.md) | ConfigMaps, Secrets, Environment Variables, downward API |
| 07 | [Storage & Persistence](./07-storage-and-persistence.md) | Volumes, PVs, PVCs, StorageClasses, CSI drivers |

### Part 3: Security & Access Control

| # | Module | Description |
|---|--------|-------------|
| 08 | [RBAC & Security](./08-rbac-and-security.md) | Roles, ClusterRoles, ServiceAccounts, Pod Security, Network Policies |

### Part 4: kubectl Mastery

| # | Module | Description |
|---|--------|-------------|
| 09 | [kubectl Command Bible](./09-kubectl-command-bible.md) | Every important kubectl command with examples, flags, and tips |

### Part 5: Observability & Monitoring (SRE Core)

| # | Module | Description |
|---|--------|-------------|
| 10 | [Monitoring & Metrics](./10-monitoring-and-metrics.md) | metrics-server, Prometheus, Grafana, alerting, SLIs/SLOs |
| 11 | [Logging & Log Analysis](./11-logging-and-log-analysis.md) | kubectl logs, log aggregation, EFK stack, structured logging |

### Part 6: Troubleshooting & Incident Response (SRE Critical)

| # | Module | Description |
|---|--------|-------------|
| 12 | [Troubleshooting Masterclass](./12-troubleshooting-masterclass.md) | Systematic debugging, common issues, step-by-step recovery |
| 13 | [Common Cluster Issues & Recovery](./13-common-cluster-issues.md) | Node failures, OOM kills, CrashLoopBackOff, networking issues |

### Part 7: Production & Advanced Topics

| # | Module | Description |
|---|--------|-------------|
| 14 | [Helm & Package Management](./14-helm-and-package-management.md) | Helm charts, Kustomize, managing complex deployments |
| 15 | [Production Best Practices](./15-production-best-practices.md) | Resource management, HPA, PDB, affinity, taints, production checklist |

### Part 8: Real-World SRE Practice

| # | Module | Description |
|---|--------|-------------|
| 16 | [SRE Hands-On Labs](./16-sre-hands-on-labs.md) | 15 real-world scenarios — break things, fix things, become an SRE |

---

## 🎯 How to Use This Course

1. **Follow the modules in order** — each builds on the previous
2. **Type every command yourself** — don't copy-paste blindly
3. **Complete every lab exercise** — muscle memory is key
4. **Break things intentionally** — SREs learn by fixing
5. **Take notes** — document what surprises you

## 🛠️ Prerequisites

- A computer with at least **8 GB RAM** and **20 GB free disk space**
- **Docker Desktop** installed (Windows/Mac) or Docker Engine (Linux)
- Basic Linux command-line knowledge
- Basic understanding of containers (Docker basics)
- A text editor (VS Code recommended)

## ⏱️ Estimated Time

| Level | Modules | Time |
|-------|---------|------|
| Beginner | 01–05 | ~15–20 hours |
| Intermediate | 06–09 | ~12–15 hours |
| Advanced | 10–13 | ~15–20 hours |
| Pro/SRE | 14–16 | ~15–20 hours |
| **Total** | **All** | **~60–75 hours** |

---

> 💡 **SRE Mindset**: *"Hope is not a strategy."* — Every module teaches you to anticipate, detect, and resolve issues systematically.

**Let's begin → [Module 01: Kubernetes Fundamentals](./01-kubernetes-fundamentals.md)**
