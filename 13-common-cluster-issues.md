# Module 13: Common Cluster Issues & Recovery

> **Goal**: Learn the most common Kubernetes cluster issues, how to detect them, and step-by-step recovery procedures.

---

## 📖 Table of Contents

1. [Issue: Node Failure](#1-node-failure)
2. [Issue: Pod OOMKilled](#2-pod-oomkilled)
3. [Issue: CrashLoopBackOff](#3-crashloopbackoff)
4. [Issue: Disk Pressure](#4-disk-pressure)
5. [Issue: etcd Issues](#5-etcd-issues)
6. [Issue: Certificate Expiry](#6-certificate-expiry)
7. [Issue: Resource Exhaustion](#7-resource-exhaustion)
8. [Issue: DNS Resolution Failures](#8-dns-failures)
9. [Issue: Stuck Namespace Deletion](#9-stuck-namespace-deletion)
10. [Issue: ImagePullBackOff at Scale](#10-imagepullbackoff-at-scale)
11. [Issue: PVC Stuck in Pending](#11-pvc-stuck-in-pending)
12. [Issue: Deployment Stuck in Rollout](#12-deployment-stuck-in-rollout)
13. [Cluster Recovery Runbook](#13-cluster-recovery-runbook)
14. [Lab Exercises](#14-lab-exercises)

---

## 1. Node Failure

### Detection
```bash
kubectl get nodes
# NAME       STATUS     ROLES           AGE   VERSION
# worker-1   NotReady   <none>          30d   v1.31.0  ← PROBLEM!

kubectl describe node worker-1
# Conditions:
#   Ready    False    KubeletNotReady   container runtime is down
```

### Impact
- Pods on failed node continue running for **~5 minutes** (pod eviction timeout)
- After timeout, pods are rescheduled to healthy nodes
- StatefulSet pods are NOT automatically rescheduled (requires manual intervention)

### Recovery

```bash
# 1. Cordon the node (prevent new scheduling)
kubectl cordon worker-1

# 2. Drain existing pods to other nodes
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data --force

# 3. Fix the node (SSH in, or check cloud console)
# Common fixes:
#   - Restart kubelet: systemctl restart kubelet
#   - Restart container runtime: systemctl restart containerd
#   - Reboot the node
#   - Replace the node (cloud: terminate and launch new instance)

# 4. Verify node is Ready
kubectl get nodes

# 5. Uncordon
kubectl uncordon worker-1
```

---

## 2. Pod OOMKilled

### Detection
```bash
kubectl get pods
# NAME       READY   STATUS      RESTARTS   AGE
# my-app     0/1     OOMKilled   5          10m

kubectl describe pod my-app
# Last State:     Terminated
#   Reason:       OOMKilled
#   Exit Code:    137
```

### Root Causes
1. Memory limit set too low
2. Memory leak in application
3. Unexpected traffic spike

### Recovery
```bash
# Quick fix: Increase memory limits
kubectl set resources deployment/my-app --limits=memory=1Gi --requests=memory=512Mi

# Investigate: Monitor memory usage over time
kubectl top pod my-app --containers

# Long-term: Profile the application
kubectl exec -it my-app -- top
# Watch RSS (Resident Set Size) column
```

---

## 3. CrashLoopBackOff

### Detection
```bash
kubectl get pods
# NAME       READY   STATUS             RESTARTS      AGE
# my-app     0/1     CrashLoopBackOff   8 (2m ago)    10m
```

### Diagnosis Decision Tree
```
CrashLoopBackOff
├── Check exit code (kubectl describe pod)
│   ├── Exit Code 1 → Application error
│   │   └── Check: kubectl logs <pod> --previous
│   ├── Exit Code 137 → OOMKilled (see section 2)
│   ├── Exit Code 139 → Segfault (bug in code)
│   └── Exit Code 0 → Container exits normally (wrong for long-running apps)
│       └── Check: Is the command correct? Missing "sleep" or server process?
│
├── Check events (kubectl describe pod → Events)
│   ├── "Back-off restarting failed container" → App crashes on start
│   └── "Liveness probe failed" → App starts but becomes unhealthy
│
└── Common causes:
    ├── Missing config file / environment variable
    ├── Database not reachable
    ├── Permission denied
    ├── Port already in use
    └── Bad command/arguments
```

### Recovery
```bash
# 1. Get crash logs
kubectl logs my-app --previous

# 2. Based on error, fix the issue:
# Missing config → Create ConfigMap
# Missing secret → Create Secret  
# Wrong command → Fix deployment spec
# Dependency down → Fix dependency first

# 3. If you need to debug interactively:
kubectl debug my-app -it --image=busybox --copy-to=my-app-debug -- sh
```

---

## 4. Disk Pressure

### Detection
```bash
kubectl describe node worker-1
# Conditions:
#   DiskPressure   True   KubeletHasDiskPressure   ...

# Events:
# "The node was low on resource: ephemeral-storage"
```

### Impact
- Node becomes unschedulable
- Existing pods may be evicted (lowest priority first)
- Image pulls may fail

### Recovery
```bash
# 1. Check disk usage on node
kubectl debug node/worker-1 -it --image=busybox -- df -h

# 2. Clean up unused images and containers
# On the node:
crictl rmi --prune                    # Remove unused images
docker system prune -af               # If using Docker

# 3. Clean up old log files
# On the node:
find /var/log -name "*.log" -mtime +7 -delete

# 4. Set up image garbage collection
# kubelet args: --image-gc-high-threshold=85 --image-gc-low-threshold=80

# 5. Increase disk size (cloud provider)
```

---

## 5. etcd Issues

### Detection
```bash
# Check etcd pod
kubectl get pods -n kube-system | grep etcd
kubectl logs -n kube-system etcd-<control-plane-node>

# Common error: "mvcc: database space exceeded"
# etcd has a default 2GB space quota
```

### Recovery: Compact and Defragment
```bash
# 1. Check etcd health
kubectl exec -n kube-system etcd-<node> -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint health

# 2. Check DB size
kubectl exec -n kube-system etcd-<node> -- etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  endpoint status --write-out=table
```

### etcd Backup (CRITICAL SRE Task!)
```bash
# Create backup
ETCDCTL_API=3 etcdctl snapshot save /backup/etcd-snapshot.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

# Verify backup
ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-snapshot.db --write-out=table

# Restore from backup
ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-snapshot.db \
  --data-dir=/var/lib/etcd-restored
```

---

## 6. Certificate Expiry

### Detection
```bash
# Check certificate expiration
kubeadm certs check-expiration

# Signs of expired certs:
# - kubectl commands fail with "x509: certificate has expired"
# - Nodes show NotReady
# - API server becomes unreachable
```

### Recovery
```bash
# Renew all certificates
kubeadm certs renew all

# Restart control plane components
# They run as static pods, so restart kubelet:
systemctl restart kubelet
```

---

## 7. Resource Exhaustion

### Detection
```bash
kubectl top nodes
# NAME       CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
# worker-1   3800m        95%    7400Mi          92%    ← CRITICAL!

kubectl describe node worker-1
# Allocated resources:
#   CPU Requests  3900m (97%)
#   Memory Requests  7500Mi (93%)
```

### Recovery
```bash
# 1. Identify resource-hungry pods
kubectl top pods -A --sort-by=cpu | head -10
kubectl top pods -A --sort-by=memory | head -10

# 2. Check for pods without resource limits
kubectl get pods -A -o json | jq '.items[] | select(.spec.containers[].resources.limits == null) | .metadata.name'

# 3. Options:
# a) Scale down non-critical deployments
kubectl scale deployment non-critical-app --replicas=0

# b) Reduce resource requests
kubectl set resources deployment/my-app --requests=cpu=100m,memory=128Mi

# c) Add more nodes to the cluster

# d) Enable cluster autoscaler (cloud providers)

# 4. Set up ResourceQuotas to prevent future issues
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: ResourceQuota
metadata:
  name: mem-cpu-quota
  namespace: default
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
EOF

# 5. Set up LimitRange for default limits
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limits
  namespace: default
spec:
  limits:
  - default:
      cpu: "500m"
      memory: "256Mi"
    defaultRequest:
      cpu: "100m"
      memory: "128Mi"
    type: Container
EOF
```

---

## 8. DNS Failures

### Detection
```bash
# Pods can't resolve service names
kubectl exec my-pod -- nslookup my-service
# ;; connection timed out; no servers could be reached

# Check CoreDNS
kubectl get pods -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns
```

### Recovery
```bash
# 1. Restart CoreDNS
kubectl rollout restart deployment/coredns -n kube-system

# 2. Check CoreDNS ConfigMap
kubectl get configmap coredns -n kube-system -o yaml

# 3. Verify DNS service
kubectl get svc kube-dns -n kube-system
# ClusterIP should be 10.96.0.10

# 4. Test DNS resolution
kubectl run dns-test --image=busybox:1.36 --rm -it -- nslookup kubernetes.default
```

---

## 9. Stuck Namespace Deletion

### Detection
```bash
kubectl get namespaces
# NAME         STATUS        AGE
# stuck-ns     Terminating   2h    ← Stuck!
```

### Recovery
```bash
# 1. Check what's blocking deletion
kubectl get all -n stuck-ns
kubectl get apiservices | grep False   # Unavailable API services can block

# 2. Remove finalizers (LAST RESORT)
kubectl get namespace stuck-ns -o json | \
  jq '.spec.finalizers = []' | \
  kubectl replace --raw "/api/v1/namespaces/stuck-ns/finalize" -f -
```

---

## 10. ImagePullBackOff at Scale

### Detection & Recovery
```bash
# Find all pods with ImagePullBackOff
kubectl get pods -A --field-selector status.phase!=Running | grep ImagePull

# Common causes:
# 1. Registry rate limiting (Docker Hub: 100 pulls/6h for anonymous)
#    FIX: Use a private registry or authenticated pulls
# 2. Network issues to registry
#    FIX: Check DNS, firewall rules
# 3. Wrong image name/tag
#    FIX: Verify image exists: docker pull <image>
```

---

## 11. PVC Stuck in Pending

```bash
kubectl describe pvc my-pvc
# Events:
# "no persistent volumes available for this claim"
# OR "storageclass.storage.k8s.io "fast" not found"

# Fix options:
# 1. Create a matching PV manually
# 2. Install/fix the CSI driver
# 3. Check StorageClass exists: kubectl get sc
# 4. Set a default StorageClass
kubectl patch storageclass standard -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
```

---

## 12. Deployment Stuck in Rollout

```bash
kubectl rollout status deployment/my-app
# "Waiting for deployment "my-app" rollout to finish: 1 old replicas are pending termination..."

# Causes:
# 1. New pods can't start (check pod status)
# 2. PodDisruptionBudget blocking
# 3. Readiness probe failing

# Fix:
kubectl get pods -l app=my-app    # Check pod statuses
kubectl describe deployment my-app

# If update is bad, rollback:
kubectl rollout undo deployment/my-app
```

---

## 13. Cluster Recovery Runbook

### Complete Cluster Health Check Script

```bash
#!/bin/bash
echo "═══════════════════════════════════════"
echo "       KUBERNETES CLUSTER HEALTH CHECK"
echo "═══════════════════════════════════════"

echo ""
echo "📍 Cluster Info:"
kubectl cluster-info

echo ""
echo "📍 Node Status:"
kubectl get nodes -o wide

echo ""
echo "📍 Node Resource Usage:"
kubectl top nodes 2>/dev/null || echo "(metrics-server not available)"

echo ""
echo "📍 Non-Running Pods:"
kubectl get pods -A --field-selector 'status.phase!=Running,status.phase!=Succeeded' 2>/dev/null

echo ""
echo "📍 Pods with High Restarts:"
kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount' | tail -10

echo ""
echo "📍 Recent Warning Events:"
kubectl get events -A --field-selector type=Warning --sort-by='.lastTimestamp' | tail -15

echo ""
echo "📍 System Pod Status:"
kubectl get pods -n kube-system

echo ""
echo "📍 PVCs Status:"
kubectl get pvc -A

echo ""
echo "═══════════════════════════════════════"
echo "       HEALTH CHECK COMPLETE"
echo "═══════════════════════════════════════"
```

Save this as `health-check.sh` and run whenever you need a quick cluster assessment!

---

## 14. Lab Exercises

### Lab 13.1: Simulate and Recover from Node Failure

```bash
# Using kind (multi-node cluster)

# 1. Check pods distribution
kubectl get pods -o wide

# 2. Create a deployment
kubectl create deployment resilient --image=nginx --replicas=6
kubectl get pods -o wide   # Note which nodes they're on

# 3. Simulate node failure (stop a Docker container)
docker stop sre-lab-worker2

# 4. Watch what happens
kubectl get nodes -w       # Node goes NotReady
kubectl get pods -o wide -w  # Pods get rescheduled (after ~5 min)

# 5. Bring node back
docker start sre-lab-worker2
kubectl get nodes          # Node becomes Ready

# 6. Clean up
kubectl delete deployment resilient
```

### Lab 13.2: Simulate OOMKill

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: oom-demo
spec:
  containers:
  - name: memory-hog
    image: polinux/stress
    resources:
      requests:
        memory: "50Mi"
      limits:
        memory: "100Mi"
    command: ["stress"]
    args: ["--vm", "1", "--vm-bytes", "200M", "--vm-hang", "1"]
EOF

# Watch it get OOMKilled
kubectl get pods -w
kubectl describe pod oom-demo    # Check exit code 137
kubectl delete pod oom-demo
```

### Lab 13.3: Full Cluster Health Check

```bash
# Save the health check script from section 13
# Run it on your cluster
# Identify anything that looks wrong
# Fix any issues you find
```

---

## ✅ Module 13 Checklist

- [ ] You can detect and recover from node failures
- [ ] You know how to handle OOMKilled and CrashLoopBackOff
- [ ] You can troubleshoot disk pressure and resource exhaustion
- [ ] You understand etcd backup and recovery
- [ ] You can handle stuck namespaces and deployments
- [ ] You have a cluster health check script ready

---

**Next → [Module 14: Helm & Package Management](./14-helm-and-package-management.md)**
