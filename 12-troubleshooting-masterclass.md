# Module 12: Troubleshooting Masterclass

> **Goal**: Learn systematic debugging of Kubernetes issues — the exact steps an SRE follows when something goes wrong.

---

## 📖 Table of Contents

1. [The SRE Troubleshooting Mindset](#1-the-sre-troubleshooting-mindset)
2. [The Universal Troubleshooting Framework](#2-the-universal-framework)
3. [Pod Troubleshooting](#3-pod-troubleshooting)
4. [Service Troubleshooting](#4-service-troubleshooting)
5. [Node Troubleshooting](#5-node-troubleshooting)
6. [Networking Troubleshooting](#6-networking-troubleshooting)
7. [Storage Troubleshooting](#7-storage-troubleshooting)
8. [RBAC Troubleshooting](#8-rbac-troubleshooting)
9. [The Debug Toolkit](#9-the-debug-toolkit)
10. [Lab Exercises](#10-lab-exercises)

---

## 1. The SRE Troubleshooting Mindset

```
1. DON'T PANIC
2. Gather data BEFORE making changes
3. Form a hypothesis
4. Test the hypothesis
5. Fix the root cause, not just the symptom
6. Document what happened (post-mortem)
```

---

## 2. The Universal Framework

For ANY Kubernetes issue, follow this flow:

```
┌──────────────────────────────────────────────┐
│  Step 1: WHAT is the symptom?                │
│    kubectl get pods / svc / nodes / events   │
├──────────────────────────────────────────────┤
│  Step 2: DESCRIBE the resource               │
│    kubectl describe <resource> <name>        │
│    → Focus on: Conditions, Events, State     │
├──────────────────────────────────────────────┤
│  Step 3: CHECK logs                          │
│    kubectl logs <pod> [--previous]           │
│    kubectl get events --sort-by=.lastTimestamp│
├──────────────────────────────────────────────┤
│  Step 4: VERIFY configuration                │
│    kubectl get <resource> -o yaml            │
│    → Check image, ports, env, volumes, labels│
├──────────────────────────────────────────────┤
│  Step 5: TEST connectivity                   │
│    kubectl exec -it debug -- curl/nslookup   │
│    kubectl port-forward                      │
├──────────────────────────────────────────────┤
│  Step 6: CHECK dependencies                  │
│    Is the database running?                  │
│    Is the config map correct?                │
│    Is the secret populated?                  │
└──────────────────────────────────────────────┘
```

---

## 3. Pod Troubleshooting

### Pod Status Reference

| Status | Meaning | First Action |
|--------|---------|-------------|
| `Pending` | Not scheduled yet | `kubectl describe pod` → check Events |
| `ContainerCreating` | Image pulling or volume mounting | Wait, then check Events |
| `Running` | Container is running | If unhealthy, check logs |
| `Completed` | Container exited successfully (Jobs) | Normal for Jobs |
| `Error` | Container exited with error | Check logs |
| `CrashLoopBackOff` | Container keeps crashing | `kubectl logs --previous` |
| `ImagePullBackOff` | Can't pull image | Check image name, registry |
| `ErrImagePull` | Image pull failed | Check image name, registry auth |
| `OOMKilled` | Out of memory | Increase memory limit or fix leak |
| `Evicted` | Kicked off node | Node under resource pressure |
| `Unknown` | Node lost contact | Check node health |
| `Terminating` | Being deleted | If stuck, check finalizers |

### Debugging: Pending Pod

```bash
kubectl describe pod my-pod

# Common Events you'll see:

# 1. Insufficient resources
# "0/3 nodes are available: 3 Insufficient cpu"
# FIX: Reduce resource requests or add nodes

# 2. No matching node selector
# "0/3 nodes are available: 3 node(s) didn't match Pod's node affinity"  
# FIX: Check nodeSelector/affinity labels match actual node labels

# 3. Taints not tolerated
# "0/3 nodes are available: 3 node(s) had taint {key=value:NoSchedule}"
# FIX: Add toleration to pod or remove taint from node

# 4. PVC not bound
# "pod has unbound immediate PersistentVolumeClaims"
# FIX: Create a matching PV or check StorageClass
```

### Debugging: CrashLoopBackOff

```bash
# Step 1: Check the pod status
kubectl get pod my-pod
# RESTARTS column will be incrementing

# Step 2: Get the exit code
kubectl describe pod my-pod
# Look for: "Last State: Terminated - Exit Code: 1" (or other code)
# Exit code 137 = OOMKilled (out of memory)
# Exit code 1 = Application error
# Exit code 0 = Normal exit (wrong for long-running apps)

# Step 3: Check PREVIOUS container logs
kubectl logs my-pod --previous
# This shows what the container printed BEFORE it crashed

# Step 4: Common causes and fixes:
# - Application error: Fix the bug in the app
# - Missing config: Create ConfigMap/Secret
# - Bad command: Check container command/args
# - Missing dependency: Check if dependent services are running
# - OOM: Increase memory limits
```

### Debugging: ImagePullBackOff

```bash
kubectl describe pod my-pod
# Events:
# "Failed to pull image "my-image:v1": rpc error: image not found"

# Common causes:
# 1. Typo in image name
# 2. Image doesn't exist in registry  
# 3. Private registry without imagePullSecrets
# 4. Tag doesn't exist

# Fix for private registry:
kubectl create secret docker-registry regcred \
  --docker-server=<registry> \
  --docker-username=<user> \
  --docker-password=<pass>

# Add to pod spec:
# spec:
#   imagePullSecrets:
#   - name: regcred
```

### Debugging: OOMKilled

```bash
kubectl describe pod my-pod
# State: Terminated
# Reason: OOMKilled
# Exit Code: 137

# Options:
# 1. Increase memory limit
kubectl set resources deployment/my-app --limits=memory=512Mi

# 2. Investigate memory leak
kubectl top pod my-pod --containers
# Watch memory grow over time

# 3. Profile the application
kubectl exec -it my-pod -- top
```

---

## 4. Service Troubleshooting

```bash
# ═══ "My service isn't working" ═══

# Step 1: Does the service exist?
kubectl get svc my-service

# Step 2: Are there endpoints?
kubectl get endpoints my-service
# If "none" → labels don't match!

# Step 3: Compare labels
kubectl get svc my-service -o yaml | grep -A5 selector
kubectl get pods --show-labels
# The selector in the Service MUST match pod labels

# Step 4: Is the pod actually listening on the right port?
kubectl exec my-pod -- ss -tlnp         # Check listening ports
kubectl exec my-pod -- curl localhost:8080  # Test inside the pod

# Step 5: Test from another pod
kubectl run test --image=busybox:1.36 --rm -it -- wget -qO- http://my-service:80

# Step 6: DNS working?
kubectl run test --image=busybox:1.36 --rm -it -- nslookup my-service

# Step 7: Check if kube-proxy is running
kubectl get pods -n kube-system -l k8s-app=kube-proxy
```

### Common Service Issues

| Problem | Symptom | Fix |
|---------|---------|-----|
| No endpoints | `kubectl get ep` shows `<none>` | Fix label selector mismatch |
| Wrong port | Connection refused | Check targetPort matches container port |
| Pod not ready | Endpoint removed | Fix readiness probe |
| DNS not resolving | `nslookup` fails | Check CoreDNS pods |
| External access fails | Can't reach from outside | Check Service type, Ingress, firewall |

---

## 5. Node Troubleshooting

```bash
# Step 1: Check node status
kubectl get nodes
# If STATUS is NotReady → problem!

# Step 2: Describe the node
kubectl describe node worker-1
# Look for Conditions:
#   Ready          True/False    ← Must be True
#   MemoryPressure False         ← Must be False
#   DiskPressure   False         ← Must be False
#   PIDPressure    False         ← Must be False

# Step 3: Check resource usage
kubectl top nodes

# Step 4: Check kubelet (on the node itself)
systemctl status kubelet
journalctl -u kubelet --since="30 minutes ago" | tail -50

# Step 5: Check disk space (on the node)
df -h

# Step 6: If node is NotReady for too long
# Pods will be evicted automatically after 5 minutes (default)
# You can check with:
kubectl get pods -o wide | grep <node-name>
```

### Node Recovery Steps

```bash
# 1. If node is unresponsive — cordon it (prevent new pods)
kubectl cordon worker-1

# 2. Drain the node (evict pods gracefully)
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data

# 3. Fix the issue (SSH into node, restart kubelet, etc.)
systemctl restart kubelet

# 4. Verify node is Ready again
kubectl get nodes

# 5. Uncordon to allow scheduling again
kubectl uncordon worker-1
```

---

## 6. Networking Troubleshooting

### DNS Issues

```bash
# 1. Check CoreDNS is running
kubectl get pods -n kube-system -l k8s-app=kube-dns

# 2. Check CoreDNS logs
kubectl logs -n kube-system -l k8s-app=kube-dns

# 3. Test DNS from a pod
kubectl run dns-test --image=busybox:1.36 --rm -it -- nslookup kubernetes
kubectl run dns-test --image=busybox:1.36 --rm -it -- nslookup my-service.default.svc.cluster.local

# 4. Check resolv.conf in a pod
kubectl exec my-pod -- cat /etc/resolv.conf
# Should show: nameserver 10.96.0.10 (ClusterIP of kube-dns service)
```

### Pod-to-Pod Connectivity

```bash
# 1. Get pod IPs
kubectl get pods -o wide

# 2. Test connectivity between pods
kubectl exec pod-a -- ping <pod-b-ip>
kubectl exec pod-a -- curl http://<pod-b-ip>:8080

# 3. Check Network Policies
kubectl get networkpolicies -A
# Network policies can block traffic!
```

---

## 7. Storage Troubleshooting

```bash
# PVC stuck in Pending?
kubectl describe pvc my-pvc
# Common events:
# "no persistent volumes available for this claim and no storage class is set"
# FIX: Create a PV or set a default StorageClass

# PVC bound but pod can't mount?
kubectl describe pod my-pod
# "Unable to attach or mount volumes: timed out waiting"
# FIX: Check if the PV is available, check access modes
```

---

## 8. RBAC Troubleshooting

```bash
# "Forbidden" errors?
# Test what a user/SA can do:
kubectl auth can-i create pods --as=system:serviceaccount:default:my-sa
kubectl auth can-i --list --as=system:serviceaccount:default:my-sa

# Check roles and bindings
kubectl get roles,rolebindings -n <namespace>
kubectl get clusterroles,clusterrolebindings | grep <name>

# Common fix: Create/update RoleBinding
kubectl create rolebinding my-binding --role=my-role --serviceaccount=default:my-sa -n <namespace>
```

---

## 9. The Debug Toolkit

### Essential Debug Images

```bash
# Full networking tools
kubectl run debug --image=nicolaka/netshoot --rm -it -- bash
# Has: curl, wget, nslookup, dig, tcpdump, iperf, traceroute, nmap, etc.

# Simple debugging
kubectl run debug --image=busybox:1.36 --rm -it -- sh
# Has: wget, nslookup, ping, traceroute, vi

# curl-focused
kubectl run debug --image=curlimages/curl --rm -it -- sh

# Ephemeral debug container (attach to existing pod)
kubectl debug my-pod -it --image=busybox -- sh
```

### Quick Diagnostic Commands

```bash
# Cluster health check
kubectl get nodes                              # All nodes Ready?
kubectl get pods -A | grep -v Running          # Non-running pods?
kubectl get events --sort-by=.lastTimestamp -A | tail -20  # Recent events?
kubectl top nodes                              # Resource pressure?
kubectl get cs                                 # Component status (deprecated but useful)

# Pod health check
kubectl get pod <name> -o wide                 # Status, node, IP
kubectl describe pod <name>                    # Full details
kubectl logs <name> --tail=50                  # Recent logs
kubectl logs <name> --previous                 # Crash logs
kubectl exec <name> -- cat /etc/hosts          # Network config
kubectl exec <name> -- env                     # Environment variables
kubectl exec <name> -- df -h                   # Disk usage
```

---

## 10. Lab Exercises

### Lab 12.1: Debug a Broken Deployment (5 Issues to Find)

Create this broken deployment and fix ALL the issues:

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: broken-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: broken
  template:
    metadata:
      labels:
        app: broken
    spec:
      containers:
      - name: web
        image: nginx:nonexistent-tag
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "10Gi"
          limits:
            memory: "20Gi"
---
apiVersion: v1
kind: Service
metadata:
  name: broken-svc
spec:
  selector:
    app: working
  ports:
  - port: 80
    targetPort: 9999
EOF
```

**Find and fix:**
1. Image doesn't exist (ImagePullBackOff)
2. Memory request too high (Pending — insufficient resources)
3. Service selector doesn't match pod labels
4. Service targetPort doesn't match container port
5. Fix all issues and verify the app works

```bash
# Investigation commands:
kubectl get pods
kubectl describe pod <pod-name>
kubectl get events
kubectl get endpoints broken-svc
kubectl describe svc broken-svc

# Fix each issue, then verify:
kubectl get pods          # All Running?
kubectl get endpoints     # Has IPs?
kubectl run test --image=busybox:1.36 --rm -it -- wget -qO- http://broken-svc:80
```

### Lab 12.2: Troubleshooting Flowchart Practice

For each scenario, write down what commands you'd run:

1. **User reports:** "The website is down"
2. **User reports:** "Database connection errors in the app"
3. **Alert fires:** "Node worker-2 is NotReady"
4. **Alert fires:** "Pod restarts > 10 in last hour"
5. **Developer says:** "My deployment isn't scaling up"

### Lab 12.3: Event Analysis

```bash
# Create some events
kubectl create deployment event-test --image=nginx
kubectl scale deployment event-test --replicas=5
kubectl set image deployment/event-test nginx=nginx:bad-image
# Wait 30 seconds
kubectl set image deployment/event-test nginx=nginx:1.25

# Now investigate:
kubectl get events --sort-by='.lastTimestamp'
kubectl get events --field-selector type=Warning
kubectl rollout history deployment/event-test
kubectl describe deployment event-test

# What happened? Can you reconstruct the timeline?
kubectl delete deployment event-test
```

---

## ✅ Module 12 Checklist

- [ ] You follow a systematic troubleshooting approach
- [ ] You can debug Pending, CrashLoopBackOff, ImagePullBackOff, and OOMKilled pods
- [ ] You can troubleshoot Services with no endpoints
- [ ] You can diagnose node issues
- [ ] You can test networking and DNS from within the cluster
- [ ] You know the essential debug images and commands

---

**Next → [Module 13: Common Cluster Issues & Recovery](./13-common-cluster-issues.md)**
