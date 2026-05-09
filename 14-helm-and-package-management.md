# Module 14: Helm & Package Management

> **Goal**: Learn Helm charts and Kustomize for managing complex Kubernetes deployments.

---

## 📖 Table of Contents

1. [Why Package Management?](#1-why-package-management)
2. [Helm — The Kubernetes Package Manager](#2-helm)
3. [Installing Helm](#3-installing-helm)
4. [Using Helm Charts](#4-using-helm-charts)
5. [Creating Your Own Helm Chart](#5-creating-your-own-chart)
6. [Helm Values & Templating](#6-helm-values--templating)
7. [Kustomize — Patch-Based Customization](#7-kustomize)
8. [Helm vs Kustomize](#8-helm-vs-kustomize)
9. [Essential Helm Commands](#9-essential-helm-commands)
10. [Lab Exercises](#10-lab-exercises)

---

## 1. Why Package Management?

A single microservice might need: Deployment + Service + ConfigMap + Secret + Ingress + HPA + PDB + ServiceAccount + Role + RoleBinding = **10+ YAML files**.

With 20 microservices = **200+ YAML files**. Managing this manually is madness.

**Helm** packages all related YAMLs into a single **chart** with configurable values.

---

## 2. Helm — The Kubernetes Package Manager

### Concepts

| Term | Definition |
|------|-----------|
| **Chart** | A package of Kubernetes resource templates |
| **Release** | An installed instance of a chart |
| **Repository** | A collection of charts |
| **Values** | Configuration parameters for a chart |
| **Template** | YAML files with Go template placeholders |

```
Chart Repository (like npm registry)
    └── Chart (like an npm package)
         ├── templates/          # YAML templates with {{ .Values.xxx }}
         ├── values.yaml         # Default configuration
         ├── Chart.yaml          # Chart metadata
         └── charts/             # Dependencies
```

---

## 3. Installing Helm

```bash
# Windows
choco install kubernetes-helm
# OR
winget install Helm.Helm

# macOS
brew install helm

# Linux
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify
helm version
```

---

## 4. Using Helm Charts

### Adding Repositories

```bash
# Add popular repos
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx

# Update repos
helm repo update

# Search for charts
helm search repo nginx
helm search repo prometheus
helm search hub wordpress         # Search Artifact Hub
```

### Installing a Chart

```bash
# Install nginx
helm install my-nginx bitnami/nginx

# Install with custom values
helm install my-nginx bitnami/nginx --set replicaCount=3

# Install with a values file
helm install my-nginx bitnami/nginx -f my-values.yaml

# Install in a specific namespace
helm install my-nginx bitnami/nginx -n web --create-namespace

# Dry-run (see what would be created)
helm install my-nginx bitnami/nginx --dry-run

# Show the rendered templates
helm template my-nginx bitnami/nginx
```

### Managing Releases

```bash
# List installed releases
helm list
helm list -A                     # All namespaces

# Get release status
helm status my-nginx

# Get release values
helm get values my-nginx
helm get values my-nginx --all   # Including defaults

# Get rendered manifests
helm get manifest my-nginx

# Upgrade a release
helm upgrade my-nginx bitnami/nginx --set replicaCount=5
helm upgrade my-nginx bitnami/nginx -f new-values.yaml

# Rollback
helm rollback my-nginx 1         # Rollback to revision 1
helm history my-nginx             # View revision history

# Uninstall
helm uninstall my-nginx
```

### Inspecting Charts Before Installing

```bash
# Show chart info
helm show chart bitnami/nginx

# Show default values (IMPORTANT — see what's configurable)
helm show values bitnami/nginx

# Show all info
helm show all bitnami/nginx

# Show README
helm show readme bitnami/nginx
```

---

## 5. Creating Your Own Chart

```bash
# Create chart scaffold
helm create my-app

# Structure:
my-app/
├── Chart.yaml            # Chart metadata (name, version, description)
├── values.yaml            # Default values
├── charts/                # Dependencies
├── templates/             # Kubernetes manifests (with templates)
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   ├── serviceaccount.yaml
│   ├── _helpers.tpl       # Template helper functions
│   ├── NOTES.txt          # Post-install message
│   └── tests/
│       └── test-connection.yaml
└── .helmignore
```

### Chart.yaml
```yaml
apiVersion: v2
name: my-app
description: My awesome application
type: application
version: 0.1.0           # Chart version
appVersion: "1.0.0"       # Application version
```

---

## 6. Helm Values & Templating

### values.yaml (Default Values)
```yaml
replicaCount: 3
image:
  repository: my-app
  tag: "1.0.0"
  pullPolicy: IfNotPresent
service:
  type: ClusterIP
  port: 80
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 200m
    memory: 256Mi
ingress:
  enabled: false
  host: myapp.example.com
```

### Template Example (templates/deployment.yaml)
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "my-app.fullname" . }}
  labels:
    {{- include "my-app.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "my-app.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "my-app.selectorLabels" . | nindent 8 }}
    spec:
      containers:
      - name: {{ .Chart.Name }}
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
        imagePullPolicy: {{ .Values.image.pullPolicy }}
        ports:
        - containerPort: 80
        resources:
          {{- toYaml .Values.resources | nindent 12 }}
```

### Overriding Values

```bash
# Method 1: --set flag
helm install my-app ./my-app --set replicaCount=5 --set image.tag=2.0.0

# Method 2: Values file
# Create production-values.yaml:
# replicaCount: 10
# image:
#   tag: "2.0.0"
# ingress:
#   enabled: true
helm install my-app ./my-app -f production-values.yaml

# Method 3: Multiple value files (later files override earlier)
helm install my-app ./my-app -f base.yaml -f production.yaml
```

---

## 7. Kustomize — Patch-Based Customization

Kustomize is built into kubectl. No templates — it uses **patches** to customize base manifests.

### Directory Structure
```
my-app/
├── base/                    # Common resources
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   └── service.yaml
├── overlays/
│   ├── dev/                 # Dev customizations
│   │   ├── kustomization.yaml
│   │   └── replica-patch.yaml
│   └── prod/                # Prod customizations
│       ├── kustomization.yaml
│       └── replica-patch.yaml
```

### base/kustomization.yaml
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- deployment.yaml
- service.yaml
```

### overlays/prod/kustomization.yaml
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
- ../../base
namePrefix: prod-
namespace: production
patches:
- path: replica-patch.yaml
```

### overlays/prod/replica-patch.yaml
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 10
```

### Using Kustomize

```bash
# Preview what would be applied
kubectl kustomize overlays/prod/

# Apply
kubectl apply -k overlays/prod/

# Delete
kubectl delete -k overlays/prod/
```

---

## 8. Helm vs Kustomize

| Feature | Helm | Kustomize |
|---------|------|-----------|
| Approach | Templating | Patching |
| Learning curve | Higher | Lower |
| Complexity | Better for complex apps | Better for simple customizations |
| Ecosystem | Huge chart repository | No central repo |
| Versioning | Built-in release management | Git-based |
| Rollback | Built-in | Manual (via Git) |
| Best for | Third-party apps, complex configs | Internal apps, simple overrides |

**Use Helm** for: Installing third-party software (Prometheus, Grafana, databases).
**Use Kustomize** for: Managing your own application across environments.

---

## 9. Essential Helm Commands

```bash
# ═══ REPO MANAGEMENT ═══
helm repo add <name> <url>
helm repo update
helm repo list
helm repo remove <name>
helm search repo <keyword>
helm search hub <keyword>

# ═══ CHART INSPECTION ═══
helm show chart <chart>
helm show values <chart>
helm show readme <chart>
helm template <release> <chart>

# ═══ INSTALL / UPGRADE ═══
helm install <release> <chart>
helm install <release> <chart> --set key=value
helm install <release> <chart> -f values.yaml
helm install <release> <chart> -n <namespace> --create-namespace
helm install <release> <chart> --dry-run
helm upgrade <release> <chart>
helm upgrade --install <release> <chart>    # Install if not exists

# ═══ MANAGE RELEASES ═══
helm list
helm list -A
helm status <release>
helm history <release>
helm get values <release>
helm get manifest <release>
helm rollback <release> <revision>
helm uninstall <release>

# ═══ CREATE CHARTS ═══
helm create <name>
helm package <chart-dir>
helm lint <chart-dir>
```

---

## 10. Lab Exercises

### Lab 14.1: Install Apps with Helm

```bash
# 1. Add bitnami repo
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# 2. Search for nginx
helm search repo nginx

# 3. Check default values
helm show values bitnami/nginx | head -50

# 4. Install with custom values
helm install my-web bitnami/nginx \
  --set replicaCount=3 \
  --set service.type=ClusterIP

# 5. Check release
helm list
helm status my-web
kubectl get pods
kubectl get svc

# 6. Upgrade
helm upgrade my-web bitnami/nginx --set replicaCount=5

# 7. History and rollback
helm history my-web
helm rollback my-web 1

# 8. Clean up
helm uninstall my-web
```

### Lab 14.2: Create Your Own Chart

```bash
# 1. Create scaffold
helm create my-first-chart

# 2. Edit values.yaml (change image, replicas, etc.)

# 3. Lint
helm lint my-first-chart

# 4. Dry-run
helm install test my-first-chart --dry-run

# 5. Install
helm install test my-first-chart

# 6. Verify
kubectl get all

# 7. Clean up
helm uninstall test
rm -rf my-first-chart
```

---

## ✅ Module 14 Checklist

- [ ] You can install, upgrade, and rollback Helm releases
- [ ] You can search for and inspect Helm charts
- [ ] You understand Helm chart structure
- [ ] You can create a basic Helm chart
- [ ] You know how Kustomize works
- [ ] You know when to use Helm vs Kustomize

---

**Next → [Module 15: Production Best Practices](./15-production-best-practices.md)**
