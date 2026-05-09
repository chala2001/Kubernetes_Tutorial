# Module 08: RBAC & Security

> **Goal**: Understand Role-Based Access Control, ServiceAccounts, Pod Security, and how to secure your Kubernetes cluster.

---

## 📖 Table of Contents

1. [Authentication vs Authorization](#1-authentication-vs-authorization)
2. [ServiceAccounts](#2-serviceaccounts)
3. [RBAC Deep Dive](#3-rbac-deep-dive)
4. [Roles & RoleBindings (Namespace-scoped)](#4-roles--rolebindings)
5. [ClusterRoles & ClusterRoleBindings (Cluster-scoped)](#5-clusterroles--clusterrolebindings)
6. [Pod Security](#6-pod-security)
7. [Security Best Practices](#7-security-best-practices)
8. [Essential Commands](#8-essential-commands)
9. [Lab Exercises](#9-lab-exercises)

---

## 1. Authentication vs Authorization

```
User/ServiceAccount → API Server
                         │
                    1. Authentication  →  "WHO are you?"
                         │                   (certificates, tokens, OIDC)
                    2. Authorization   →  "WHAT can you do?"
                         │                   (RBAC, ABAC, Webhook)
                    3. Admission       →  "Any policies to apply?"
                         │                   (Mutating/Validating webhooks)
                    4. Execute         →  Process the request
```

---

## 2. ServiceAccounts

Every pod runs as a **ServiceAccount**. It determines what the pod can do within the cluster.

```bash
# Every namespace has a "default" ServiceAccount
kubectl get serviceaccounts
kubectl get sa                     # shorthand

# Create a custom ServiceAccount
kubectl create serviceaccount app-sa

# View token (auto-created secret in older K8s versions)
kubectl describe sa app-sa
```

### Using ServiceAccount in a Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  serviceAccountName: app-sa       # Use custom ServiceAccount
  automountServiceAccountToken: false  # Don't mount token if not needed (security!)
  containers:
  - name: app
    image: my-app:v1
```

---

## 3. RBAC Deep Dive

RBAC has four key objects:

```
Role / ClusterRole         →  WHAT can be done (verbs on resources)
RoleBinding / ClusterRoleBinding  →  WHO can do it (subjects)

Role + RoleBinding = namespace-scoped permissions
ClusterRole + ClusterRoleBinding = cluster-wide permissions
```

### Verbs (Actions)

| Verb | HTTP Method | Description |
|------|------------|-------------|
| `get` | GET | Read a specific resource |
| `list` | GET (collection) | List resources |
| `watch` | GET (streaming) | Watch for changes |
| `create` | POST | Create a resource |
| `update` | PUT | Update a resource |
| `patch` | PATCH | Partially update |
| `delete` | DELETE | Delete a resource |
| `deletecollection` | DELETE | Delete multiple resources |

---

## 4. Roles & RoleBindings (Namespace-scoped)

### Role — Defines Permissions

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: default
rules:
- apiGroups: [""]                    # "" = core API group (pods, services, etc.)
  resources: ["pods"]
  verbs: ["get", "list", "watch"]

- apiGroups: [""]
  resources: ["pods/log"]            # Sub-resource: pod logs
  verbs: ["get"]

- apiGroups: ["apps"]               # apps API group (deployments, etc.)
  resources: ["deployments"]
  verbs: ["get", "list"]
```

### RoleBinding — Grants Permissions to a Subject

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: default
subjects:
- kind: ServiceAccount
  name: app-sa
  namespace: default
# OR:
# - kind: User
#   name: jane
# - kind: Group
#   name: developers
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

---

## 5. ClusterRoles & ClusterRoleBindings (Cluster-scoped)

For cluster-wide resources (nodes, namespaces, PVs) or permissions across all namespaces:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: node-viewer
rules:
- apiGroups: [""]
  resources: ["nodes"]
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources: ["namespaces"]
  verbs: ["get", "list"]

---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: view-nodes-binding
subjects:
- kind: ServiceAccount
  name: monitoring-sa
  namespace: monitoring
roleRef:
  kind: ClusterRole
  name: node-viewer
  apiGroup: rbac.authorization.k8s.io
```

### Built-in ClusterRoles

| ClusterRole | Permissions |
|-------------|-------------|
| `cluster-admin` | Full access to everything |
| `admin` | Full access within a namespace |
| `edit` | Read/write most resources in a namespace |
| `view` | Read-only access to a namespace |

```bash
kubectl get clusterroles | grep -E "^(cluster-admin|admin|edit|view)"
```

---

## 6. Pod Security

### Security Context (Pod/Container level)

```yaml
spec:
  securityContext:               # Pod-level
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000
    runAsNonRoot: true
  containers:
  - name: app
    image: my-app:v1
    securityContext:             # Container-level
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop:
        - ALL                   # Drop all Linux capabilities
        add:
        - NET_BIND_SERVICE      # Only add what's needed
```

### Pod Security Standards (PSS)

Kubernetes defines three security profiles:

| Profile | Description |
|---------|-------------|
| **Privileged** | No restrictions (default) |
| **Baseline** | Prevents known privilege escalations |
| **Restricted** | Heavily restricted, best practices |

```bash
# Apply security standard to a namespace
kubectl label namespace production \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted
```

---

## 7. Security Best Practices

1. **Use RBAC** — Always enable and configure RBAC
2. **Principle of least privilege** — Grant minimal permissions
3. **Don't use default ServiceAccount** — Create dedicated ones
4. **Set `automountServiceAccountToken: false`** when token isn't needed
5. **Run as non-root** — Always set `runAsNonRoot: true`
6. **Read-only root filesystem** — `readOnlyRootFilesystem: true`
7. **Drop all capabilities** — Then add only what's needed
8. **Use Network Policies** — Restrict pod-to-pod traffic
9. **Scan images** — Use Trivy, Snyk, etc.
10. **Keep Kubernetes updated** — Patch security vulnerabilities

---

## 8. Essential Commands

```bash
# ═══════════ SERVICE ACCOUNTS ═══════════
kubectl get sa
kubectl create sa my-sa
kubectl describe sa my-sa

# ═══════════ RBAC ═══════════
kubectl get roles
kubectl get rolebindings
kubectl get clusterroles
kubectl get clusterrolebindings

kubectl describe role pod-reader
kubectl describe rolebinding read-pods

# ═══════════ TESTING PERMISSIONS ═══════════
# "Can I do X?" — check your own permissions
kubectl auth can-i create deployments
kubectl auth can-i delete pods --namespace=production

# Check what a ServiceAccount can do
kubectl auth can-i list pods --as=system:serviceaccount:default:app-sa
kubectl auth can-i create deployments --as=system:serviceaccount:default:app-sa

# List all permissions for a user/SA
kubectl auth can-i --list --as=system:serviceaccount:default:app-sa
```

---

## 9. Lab Exercises

### Lab 8.1: RBAC in Practice

```bash
# 1. Create a namespace
kubectl create namespace rbac-lab

# 2. Create a ServiceAccount
kubectl create sa dev-sa -n rbac-lab

# 3. Create a Role (can only view pods)
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-viewer
  namespace: rbac-lab
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list", "watch"]
EOF

# 4. Bind the Role
cat <<EOF | kubectl apply -f -
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-pod-viewer
  namespace: rbac-lab
subjects:
- kind: ServiceAccount
  name: dev-sa
  namespace: rbac-lab
roleRef:
  kind: Role
  name: pod-viewer
  apiGroup: rbac.authorization.k8s.io
EOF

# 5. Test permissions
kubectl auth can-i list pods --as=system:serviceaccount:rbac-lab:dev-sa -n rbac-lab
# → yes

kubectl auth can-i create pods --as=system:serviceaccount:rbac-lab:dev-sa -n rbac-lab
# → no

kubectl auth can-i delete pods --as=system:serviceaccount:rbac-lab:dev-sa -n rbac-lab
# → no

# 6. Clean up
kubectl delete namespace rbac-lab
```

### Lab 8.2: Security Context

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: secure-pod
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    runAsNonRoot: true
  containers:
  - name: app
    image: busybox:1.36
    command: ['sh', '-c', 'id && sleep 3600']
    securityContext:
      allowPrivilegeEscalation: false
      readOnlyRootFilesystem: true
      capabilities:
        drop: ["ALL"]
EOF

kubectl logs secure-pod   # Should show uid=1000, gid=3000
kubectl exec secure-pod -- touch /test   # Should FAIL (read-only filesystem)
kubectl delete pod secure-pod
```

---

## ✅ Module 8 Checklist

- [ ] You understand authentication vs authorization
- [ ] You can create ServiceAccounts
- [ ] You can create Roles, ClusterRoles, and their bindings
- [ ] You can test permissions with `kubectl auth can-i`
- [ ] You understand Pod Security contexts
- [ ] You know the security best practices

---

**Next → [Module 09: kubectl Command Bible](./09-kubectl-command-bible.md)**
