# Module 07: Storage & Persistence

> **Goal**: Understand Volumes, PersistentVolumes (PV), PersistentVolumeClaims (PVC), StorageClasses, and how data persists beyond pod lifecycle.

---

## 📖 Table of Contents

1. [The Storage Problem](#1-the-storage-problem)
2. [Volume Types](#2-volume-types)
3. [emptyDir](#3-emptydir)
4. [hostPath](#4-hostpath)
5. [PersistentVolumes (PV) and PersistentVolumeClaims (PVC)](#5-persistent-volumes)
6. [StorageClasses (Dynamic Provisioning)](#6-storageclasses)
7. [Access Modes](#7-access-modes)
8. [Reclaim Policies](#8-reclaim-policies)
9. [Lab Exercises](#9-lab-exercises)

---

## 1. The Storage Problem

**Containers are ephemeral.** When a container restarts, all data inside is LOST.

```
Container starts → writes data to /data → Container crashes → Restarts
     └── Data GONE! 💀
```

**Volumes** attach storage to pods that persists beyond container restarts.

---

## 2. Volume Types

| Type | Lifetime | Shared | Use Case |
|------|----------|--------|----------|
| `emptyDir` | Same as pod | Between containers in pod | Temp files, caches |
| `hostPath` | Same as node | No | Single-node testing |
| `PersistentVolume` | Independent | Yes | Databases, file storage |
| `configMap` | Same as ConfigMap | Read-only | Config files |
| `secret` | Same as Secret | Read-only | Credentials |
| `nfs` | Independent | Yes | Shared file storage |
| `awsElasticBlockStore` | Independent | No | AWS EBS |
| `gcePersistentDisk` | Independent | No | GCP PD |
| `azureDisk` | Independent | No | Azure Disk |

---

## 3. emptyDir

An **emptyDir** volume is created when a pod is assigned to a node. It starts empty and exists as long as the pod runs. When the pod is **removed**, emptyDir is **deleted permanently**.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: shared-vol-pod
spec:
  containers:
  - name: writer
    image: busybox:1.36
    command: ['sh', '-c', 'echo "Hello from writer" > /data/message.txt && sleep 3600']
    volumeMounts:
    - name: shared-data
      mountPath: /data

  - name: reader
    image: busybox:1.36
    command: ['sh', '-c', 'cat /data/message.txt && sleep 3600']
    volumeMounts:
    - name: shared-data
      mountPath: /data

  volumes:
  - name: shared-data
    emptyDir: {}              # Created empty, deleted when pod dies
    # emptyDir:
    #   medium: Memory        # Use RAM-backed storage (tmpfs) — faster but uses RAM
    #   sizeLimit: 100Mi      # Limit size
```

---

## 4. hostPath

Mounts a file or directory from the **host node's filesystem** into the pod.

> ⚠️ **Dangerous in production!** Only use for single-node clusters (Minikube, kind). Data is tied to the specific node.

```yaml
volumes:
- name: host-data
  hostPath:
    path: /data/app          # Path on the host node
    type: DirectoryOrCreate  # Create if doesn't exist
```

---

## 5. PersistentVolumes (PV) and PersistentVolumeClaims (PVC)

This is the **production storage model** in Kubernetes.

### The Concept

```
Cluster Admin creates:                Developer requests:
┌─────────────────────┐              ┌─────────────────────┐
│  PersistentVolume   │  ◄── bound ──│  PersistentVolume   │
│  (PV)               │              │  Claim (PVC)        │
│                     │              │                     │
│  capacity: 100Gi    │              │  request: 50Gi      │
│  NFS/EBS/GCE/etc    │              │  accessMode: RWO    │
└─────────────────────┘              └─────────────────────┘
                                              │
                                              │ used by
                                              ▼
                                     ┌─────────────────────┐
                                     │       Pod           │
                                     │  volumeMount:       │
                                     │    /data             │
                                     └─────────────────────┘
```

### PersistentVolume (PV) — The Actual Storage

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: my-pv
spec:
  capacity:
    storage: 10Gi                    # Size
  accessModes:
  - ReadWriteOnce                    # RWO: one node read-write
  persistentVolumeReclaimPolicy: Retain  # What happens when PVC is deleted
  storageClassName: manual
  hostPath:                          # For local testing
    path: /mnt/data
```

### PersistentVolumeClaim (PVC) — The Request

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi                   # Request 5Gi (PV has 10Gi — it'll work)
  storageClassName: manual
```

### Using PVC in a Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: db-pod
spec:
  containers:
  - name: postgres
    image: postgres:16
    volumeMounts:
    - name: db-storage
      mountPath: /var/lib/postgresql/data
  volumes:
  - name: db-storage
    persistentVolumeClaim:
      claimName: my-pvc              # Reference the PVC
```

---

## 6. StorageClasses (Dynamic Provisioning)

Instead of manually creating PVs, **StorageClasses automatically provision storage** when a PVC is created.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/aws-ebs    # Cloud provider provisioner
parameters:
  type: gp3                           # AWS EBS type
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
```

```yaml
# PVC with StorageClass — PV is created AUTOMATICALLY
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: auto-pvc
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: fast-ssd          # References the StorageClass
  resources:
    requests:
      storage: 20Gi
```

```bash
# Check default StorageClass
kubectl get storageclass

# In Minikube, there's a default "standard" StorageClass
# In kind, there's a "standard" StorageClass backed by local-path-provisioner
```

---

## 7. Access Modes

| Mode | Short | Description |
|------|-------|-------------|
| ReadWriteOnce | RWO | Mounted read-write by **one node** |
| ReadOnlyMany | ROX | Mounted read-only by **many nodes** |
| ReadWriteMany | RWX | Mounted read-write by **many nodes** |
| ReadWriteOncePod | RWOP | Mounted read-write by **one pod** (K8s 1.22+) |

---

## 8. Reclaim Policies

What happens to the PV when the PVC is deleted?

| Policy | Behavior |
|--------|----------|
| **Retain** | PV kept, data preserved — admin must manually reclaim |
| **Delete** | PV and underlying storage are deleted |
| **Recycle** | (Deprecated) Basic `rm -rf` on the volume |

---

## 9. Lab Exercises

### Lab 7.1: emptyDir Shared Volume

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: vol-demo
spec:
  containers:
  - name: writer
    image: busybox:1.36
    command: ['sh', '-c', 'while true; do date >> /shared/log.txt; sleep 5; done']
    volumeMounts:
    - name: shared
      mountPath: /shared
  - name: reader
    image: busybox:1.36
    command: ['sh', '-c', 'tail -f /shared/log.txt']
    volumeMounts:
    - name: shared
      mountPath: /shared
  volumes:
  - name: shared
    emptyDir: {}
EOF

kubectl logs vol-demo -c reader -f   # See writer's output!
kubectl delete pod vol-demo
```

### Lab 7.2: PV and PVC

```bash
# 1. Create PV
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolume
metadata:
  name: lab-pv
spec:
  capacity:
    storage: 1Gi
  accessModes:
  - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /tmp/lab-data
EOF

# 2. Create PVC
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: lab-pvc
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: manual
  resources:
    requests:
      storage: 500Mi
EOF

# 3. Check binding
kubectl get pv
kubectl get pvc    # Status should be "Bound"

# 4. Use in a Pod
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: pvc-pod
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ['sh', '-c', 'echo "Persistent data!" > /data/hello.txt && sleep 3600']
    volumeMounts:
    - name: storage
      mountPath: /data
  volumes:
  - name: storage
    persistentVolumeClaim:
      claimName: lab-pvc
EOF

# 5. Verify data persists
kubectl exec pvc-pod -- cat /data/hello.txt
kubectl delete pod pvc-pod
# Recreate the pod — data should still be there!

# 6. Clean up
kubectl delete pvc lab-pvc
kubectl delete pv lab-pv
```

### Lab 7.3: Dynamic Provisioning

```bash
# Check available StorageClasses
kubectl get sc

# Create a PVC using the default StorageClass
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: dynamic-pvc
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
EOF
# Note: No storageClassName specified — uses default

kubectl get pvc    # Should auto-bind
kubectl get pv     # PV was created automatically!

kubectl delete pvc dynamic-pvc
```

---

## ✅ Module 7 Checklist

- [ ] You understand why volumes are needed
- [ ] You know the difference between emptyDir, hostPath, and PV/PVC
- [ ] You can create PersistentVolumes and PersistentVolumeClaims
- [ ] You understand StorageClasses and dynamic provisioning
- [ ] You know the access modes and reclaim policies

---

**Next → [Module 08: RBAC & Security](./08-rbac-and-security.md)**
