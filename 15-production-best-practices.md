# Module 15: Production Best Practices

> **Goal**: Learn the essential practices for running Kubernetes in production — resource management, high availability, pod disruption budgets, affinity, taints, and the production readiness checklist.

---

## 📖 Table of Contents

1. [Resource Management](#1-resource-management)
2. [ResourceQuotas & LimitRanges](#2-resourcequotas--limitranges)
3. [Horizontal Pod Autoscaler (HPA)](#3-horizontal-pod-autoscaler)
4. [Vertical Pod Autoscaler (VPA)](#4-vertical-pod-autoscaler)
5. [Pod Disruption Budgets (PDB)](#5-pod-disruption-budgets)
6. [Affinity & Anti-Affinity](#6-affinity--anti-affinity)
7. [Taints & Tolerations](#7-taints--tolerations)
8. [Topology Spread Constraints](#8-topology-spread-constraints)
9. [Priority & Preemption](#9-priority--preemption)
10. [Production Readiness Checklist](#10-production-readiness-checklist)
11. [Lab Exercises](#11-lab-exercises)

---

## 1. Resource Management

### Always Set Resource Requests AND Limits

```yaml
resources:
  requests:                    # Minimum guaranteed
    cpu: "250m"               # Used by scheduler for placement
    memory: "256Mi"           # Used by scheduler for placement
  limits:                      # Maximum allowed
    cpu: "500m"               # Throttled if exceeded
    memory: "512Mi"           # OOMKilled if exceeded
```

### Quality of Service (QoS) Classes

Kubernetes assigns QoS based on resource settings:

| QoS Class | Condition | Eviction Priority |
|-----------|-----------|-------------------|
| **Guaranteed** | requests == limits for ALL containers | Last to be evicted |
| **Burstable** | At least one container has requests or limits | Middle |
| **BestEffort** | No requests or limits set | First to be evicted |

```yaml
# Guaranteed QoS (best for critical services)
resources:
  requests:
    cpu: "500m"
    memory: "512Mi"
  limits:
    cpu: "500m"        # Same as request
    memory: "512Mi"     # Same as request
```

> 🚨 **SRE Rule:** Critical services (databases, API gateways) should always be **Guaranteed** QoS.

---

## 2. ResourceQuotas & LimitRanges

### ResourceQuota — Limit total resources per namespace

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-quota
  namespace: team-a
spec:
  hard:
    requests.cpu: "10"
    requests.memory: 20Gi
    limits.cpu: "20"
    limits.memory: 40Gi
    pods: "50"
    services: "20"
    persistentvolumeclaims: "10"
    configmaps: "50"
    secrets: "50"
```

### LimitRange — Set defaults and limits for individual pods/containers

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: team-a
spec:
  limits:
  - type: Container
    default:                    # Default limits (if not specified)
      cpu: "500m"
      memory: "256Mi"
    defaultRequest:             # Default requests (if not specified)
      cpu: "100m"
      memory: "128Mi"
    max:                        # Maximum allowed
      cpu: "2"
      memory: "2Gi"
    min:                        # Minimum allowed
      cpu: "50m"
      memory: "64Mi"
  - type: Pod
    max:
      cpu: "4"
      memory: "4Gi"
```

---

## 3. Horizontal Pod Autoscaler (HPA)

Auto-scales the number of pod replicas based on metrics.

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
  maxReplicas: 20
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
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 10
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
      - type: Percent
        value: 100
        periodSeconds: 30
```

```bash
kubectl get hpa
kubectl describe hpa web-hpa
```

---

## 4. Vertical Pod Autoscaler (VPA)

Auto-adjusts resource requests/limits based on actual usage.

```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: web-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web
  updatePolicy:
    updateMode: "Auto"       # Off | Initial | Auto
  resourcePolicy:
    containerPolicies:
    - containerName: web
      minAllowed:
        cpu: 100m
        memory: 128Mi
      maxAllowed:
        cpu: 2
        memory: 2Gi
```

> ⚠️ VPA requires the VPA controller to be installed separately.

---

## 5. Pod Disruption Budgets (PDB)

A PDB ensures a minimum number of pods remain available during **voluntary disruptions** (node drains, rolling updates, cluster upgrades).

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  selector:
    matchLabels:
      app: web
  minAvailable: 2              # Always keep at least 2 pods running
  # OR
  # maxUnavailable: 1          # At most 1 pod can be down
```

```bash
kubectl get pdb
kubectl describe pdb web-pdb

# Without PDB: kubectl drain can evict ALL pods at once
# With PDB: kubectl drain respects the budget
```

> 🚨 **SRE Rule:** Every production deployment MUST have a PDB!

---

## 6. Affinity & Anti-Affinity

### Node Affinity — Schedule pods on specific nodes

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:    # Hard requirement
        nodeSelectorTerms:
        - matchExpressions:
          - key: disk-type
            operator: In
            values: ["ssd"]
      preferredDuringSchedulingIgnoredDuringExecution:   # Soft preference
      - weight: 80
        preference:
          matchExpressions:
          - key: zone
            operator: In
            values: ["us-east-1a"]
```

### Pod Anti-Affinity — Spread pods across nodes

```yaml
spec:
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app: web
        topologyKey: kubernetes.io/hostname    # One pod per node
```

This ensures no two pods with `app=web` run on the same node — critical for high availability!

---

## 7. Taints & Tolerations

**Taints** repel pods from nodes. **Tolerations** allow pods to be scheduled on tainted nodes.

```bash
# Taint a node
kubectl taint nodes gpu-node gpu=true:NoSchedule

# Only pods with this toleration can run on it:
```

```yaml
spec:
  tolerations:
  - key: "gpu"
    operator: "Equal"
    value: "true"
    effect: "NoSchedule"
```

### Taint Effects

| Effect | Behavior |
|--------|----------|
| `NoSchedule` | Don't schedule new pods (existing stay) |
| `PreferNoSchedule` | Try not to schedule (soft) |
| `NoExecute` | Evict existing pods + don't schedule new |

---

## 8. Topology Spread Constraints

Distribute pods evenly across zones, nodes, or other topology domains:

```yaml
spec:
  topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app: web
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels:
        app: web
```

---

## 9. Priority & Preemption

Higher priority pods can **preempt** (evict) lower priority pods when resources are scarce.

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: critical
value: 1000000
globalDefault: false
description: "For critical production services"

---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: low-priority
value: 100
description: "For batch jobs and non-critical workloads"
```

```yaml
spec:
  priorityClassName: critical
```

---

## 10. Production Readiness Checklist

### ✅ Every Pod/Deployment MUST Have:

```
□ Resource requests AND limits set
□ Liveness probe configured
□ Readiness probe configured
□ Pod Disruption Budget
□ Anti-affinity for HA (spread across nodes/zones)
□ Security context (runAsNonRoot, readOnlyRootFilesystem)
□ Dedicated ServiceAccount (not default)
□ Labels for organization and selection
```

### ✅ Every Namespace MUST Have:

```
□ ResourceQuota configured
□ LimitRange configured
□ Network Policies
□ RBAC (Roles and RoleBindings)
```

### ✅ Cluster Level:

```
□ Monitoring installed (Prometheus + Grafana)
□ Centralized logging (EFK or Loki)
□ Alerting configured
□ etcd backup scheduled
□ Node autoscaling configured (cloud)
□ Ingress controller installed
□ TLS certificates managed (cert-manager)
□ Image scanning in CI/CD pipeline
□ Pod Security Standards enforced
□ Audit logging enabled
```

---

## 11. Lab Exercises

### Lab 15.1: Production-Ready Deployment

Create a deployment that follows ALL best practices:

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: production-web
  labels:
    app: web
    env: production
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: web
        env: production
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              labelSelector:
                matchLabels:
                  app: web
              topologyKey: kubernetes.io/hostname
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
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
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 10
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 5
        securityContext:
          allowPrivilegeEscalation: false
---
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: web-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: web
---
apiVersion: v1
kind: Service
metadata:
  name: web-svc
spec:
  selector:
    app: web
  ports:
  - port: 80
EOF

# Verify
kubectl get deployment production-web
kubectl get pdb web-pdb
kubectl describe deployment production-web

# Clean up
kubectl delete deployment production-web
kubectl delete pdb web-pdb
kubectl delete svc web-svc
```

### Lab 15.2: ResourceQuota

```bash
# 1. Create namespace with quotas
kubectl create namespace quota-test

cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ResourceQuota
metadata:
  name: test-quota
  namespace: quota-test
spec:
  hard:
    pods: "5"
    requests.cpu: "1"
    requests.memory: 1Gi
    limits.cpu: "2"
    limits.memory: 2Gi
---
apiVersion: v1
kind: LimitRange
metadata:
  name: test-limits
  namespace: quota-test
spec:
  limits:
  - default:
      cpu: "200m"
      memory: "256Mi"
    defaultRequest:
      cpu: "100m"
      memory: "128Mi"
    type: Container
EOF

# 2. Try to exceed the quota
kubectl create deployment test -n quota-test --image=nginx --replicas=10
kubectl get pods -n quota-test    # Only 5 should be created!
kubectl describe quota -n quota-test

# 3. Clean up
kubectl delete namespace quota-test
```

### Lab 15.3: Taints and Tolerations

```bash
# 1. Taint a node
kubectl taint nodes <worker-name> env=special:NoSchedule

# 2. Try to schedule a pod (it should stay Pending)
kubectl run test-pod --image=nginx
kubectl get pods   # Pending!
kubectl describe pod test-pod   # Check Events

# 3. Add toleration (delete and recreate with toleration)
kubectl delete pod test-pod
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: tolerant-pod
spec:
  tolerations:
  - key: "env"
    operator: "Equal"
    value: "special"
    effect: "NoSchedule"
  containers:
  - name: nginx
    image: nginx
EOF

kubectl get pods   # Running!

# 4. Clean up
kubectl delete pod tolerant-pod
kubectl taint nodes <worker-name> env=special:NoSchedule-
```

---

## ✅ Module 15 Checklist

- [ ] You set resource requests and limits on every container
- [ ] You understand QoS classes
- [ ] You can create ResourceQuotas and LimitRanges
- [ ] You can set up HPA for auto-scaling
- [ ] You use PDBs for all production deployments
- [ ] You understand affinity, taints, and topology spread
- [ ] You can follow the production readiness checklist

---

**Next → [Module 16: SRE Hands-On Labs](./16-sre-hands-on-labs.md)**
