# Module 06: Configuration Management

> **Goal**: Master ConfigMaps, Secrets, Environment Variables, and the Downward API for managing application configuration in Kubernetes.

---

## 📖 Table of Contents

1. [Why External Configuration?](#1-why-external-configuration)
2. [ConfigMaps](#2-configmaps)
3. [Secrets](#3-secrets)
4. [Environment Variables](#4-environment-variables)
5. [Downward API](#5-downward-api)
6. [Best Practices](#6-best-practices)
7. [Lab Exercises](#7-lab-exercises)

---

## 1. Why External Configuration?

**The 12-Factor App principle:** Store config in the environment, NOT in the code.

Why?
- Same container image works in dev, staging, production — only config changes
- No secrets hardcoded in source code
- Configuration can be updated without rebuilding images

---

## 2. ConfigMaps

A **ConfigMap** stores **non-sensitive** configuration data as key-value pairs.

### Creating ConfigMaps

```bash
# From literal values
kubectl create configmap app-config \
  --from-literal=DB_HOST=postgres \
  --from-literal=DB_PORT=5432 \
  --from-literal=LOG_LEVEL=info

# From a file
kubectl create configmap nginx-config --from-file=nginx.conf

# From a directory (each file becomes a key)
kubectl create configmap app-configs --from-file=./config-dir/

# From env file
kubectl create configmap app-env --from-env-file=app.env

# View it
kubectl get configmap app-config -o yaml
```

### Declarative ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  # Simple key-value pairs
  DB_HOST: "postgres.default.svc.cluster.local"
  DB_PORT: "5432"
  LOG_LEVEL: "info"
  
  # Multi-line config file
  app.properties: |
    server.port=8080
    server.timeout=30
    cache.enabled=true
    cache.ttl=300
  
  nginx.conf: |
    server {
      listen 80;
      server_name localhost;
      location / {
        root /usr/share/nginx/html;
      }
    }
```

### Using ConfigMaps in Pods

#### Method 1: Environment Variables (Individual Keys)

```yaml
spec:
  containers:
  - name: app
    image: my-app:v1
    env:
    - name: DATABASE_HOST
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: DB_HOST
    - name: DATABASE_PORT
      valueFrom:
        configMapKeyRef:
          name: app-config
          key: DB_PORT
```

#### Method 2: Environment Variables (All Keys at Once)

```yaml
spec:
  containers:
  - name: app
    image: my-app:v1
    envFrom:
    - configMapRef:
        name: app-config       # All keys become env vars
```

#### Method 3: Volume Mount (as Files)

```yaml
spec:
  containers:
  - name: nginx
    image: nginx:1.25
    volumeMounts:
    - name: config-volume
      mountPath: /etc/nginx/conf.d
      readOnly: true
  volumes:
  - name: config-volume
    configMap:
      name: nginx-config
```

> 💡 **Volume-mounted ConfigMaps auto-update** when you change the ConfigMap (takes ~1 minute). Environment variables do NOT auto-update — you need to restart the pod.

---

## 3. Secrets

A **Secret** stores **sensitive** data (passwords, tokens, keys).

> ⚠️ Kubernetes Secrets are base64-encoded, NOT encrypted by default. For real security, enable encryption at rest or use external secret managers (Vault, AWS Secrets Manager).

### Creating Secrets

```bash
# From literal values
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal=password=s3cr3tP@ssw0rd

# From file
kubectl create secret generic tls-cert \
  --from-file=cert.pem \
  --from-file=key.pem

# TLS Secret (special type)
kubectl create secret tls my-tls --cert=cert.pem --key=key.pem

# Docker registry Secret
kubectl create secret docker-registry regcred \
  --docker-server=https://index.docker.io/v1/ \
  --docker-username=myuser \
  --docker-password=mypass \
  --docker-email=me@example.com
```

### Declarative Secret

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  # Values MUST be base64 encoded
  username: YWRtaW4=                    # echo -n "admin" | base64
  password: czNjcjN0UEBzc3cwcmQ=       # echo -n "s3cr3tP@ssw0rd" | base64

---
# Or use stringData (plain text, auto-encoded)
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
stringData:
  username: admin
  password: s3cr3tP@ssw0rd
```

### Using Secrets in Pods

```yaml
spec:
  containers:
  - name: app
    image: my-app:v1
    env:
    - name: DB_USERNAME
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: username
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
    
    # Or mount as files
    volumeMounts:
    - name: secret-volume
      mountPath: /etc/secrets
      readOnly: true
  
  volumes:
  - name: secret-volume
    secret:
      secretName: db-credentials
      defaultMode: 0400           # Read-only for owner
```

### Secret Types

| Type | Usage |
|------|-------|
| `Opaque` | Default, arbitrary data |
| `kubernetes.io/tls` | TLS certificates |
| `kubernetes.io/dockerconfigjson` | Docker registry credentials |
| `kubernetes.io/service-account-token` | ServiceAccount tokens |
| `kubernetes.io/basic-auth` | Basic authentication |

---

## 4. Environment Variables

### Direct Values

```yaml
env:
- name: APP_ENV
  value: "production"
- name: APP_PORT
  value: "8080"
```

### From ConfigMap or Secret

```yaml
env:
- name: DB_HOST
  valueFrom:
    configMapKeyRef:
      name: app-config
      key: DB_HOST
- name: DB_PASS
  valueFrom:
    secretKeyRef:
      name: db-creds
      key: password
```

### From Downward API (Pod/Container info)

```yaml
env:
- name: POD_NAME
  valueFrom:
    fieldRef:
      fieldPath: metadata.name
- name: POD_IP
  valueFrom:
    fieldRef:
      fieldPath: status.podIP
- name: NODE_NAME
  valueFrom:
    fieldRef:
      fieldPath: spec.nodeName
- name: CPU_LIMIT
  valueFrom:
    resourceFieldRef:
      containerName: app
      resource: limits.cpu
```

---

## 5. Downward API

The **Downward API** lets you expose pod and container metadata to the pod itself.

### Available Fields

| Field | Description |
|-------|-------------|
| `metadata.name` | Pod name |
| `metadata.namespace` | Pod namespace |
| `metadata.uid` | Pod UID |
| `metadata.labels` | Pod labels |
| `metadata.annotations` | Pod annotations |
| `spec.nodeName` | Node the pod runs on |
| `spec.serviceAccountName` | ServiceAccount name |
| `status.podIP` | Pod IP address |
| `status.hostIP` | Node IP address |
| `limits.cpu`, `requests.memory` | Resource info |

---

## 6. Best Practices

1. **Never put secrets in ConfigMaps** — use Secrets
2. **Never hardcode config in container images** — use ConfigMaps/Secrets
3. **Use volume mounts for config files** — they auto-update
4. **Enable encryption at rest** for Secrets
5. **Use RBAC** to control who can read Secrets
6. **Consider external secret managers** for production (HashiCorp Vault, AWS Secrets Manager)
7. **Use immutable ConfigMaps/Secrets** for performance in large clusters

---

## 7. Lab Exercises

### Lab 6.1: ConfigMaps

```bash
# 1. Create a ConfigMap
kubectl create configmap web-config \
  --from-literal=BG_COLOR=blue \
  --from-literal=TITLE="My K8s App"

# 2. View it
kubectl get configmap web-config -o yaml

# 3. Create a pod that uses it
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: config-demo
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ['sh', '-c', 'echo "Color: \$BG_COLOR, Title: \$TITLE" && sleep 3600']
    envFrom:
    - configMapRef:
        name: web-config
EOF

# 4. Verify env vars are set
kubectl exec config-demo -- env | grep -E "BG_COLOR|TITLE"

# 5. Clean up
kubectl delete pod config-demo
kubectl delete configmap web-config
```

### Lab 6.2: Secrets

```bash
# 1. Create a Secret
kubectl create secret generic app-secret \
  --from-literal=API_KEY=abc123 \
  --from-literal=DB_PASS=supersecret

# 2. Check — values are base64 encoded
kubectl get secret app-secret -o yaml

# 3. Decode a value
kubectl get secret app-secret -o jsonpath='{.data.API_KEY}' | base64 -d

# 4. Use in a pod
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: secret-demo
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ['sh', '-c', 'echo "Key: \$API_KEY" && ls /secrets && cat /secrets/DB_PASS && sleep 3600']
    env:
    - name: API_KEY
      valueFrom:
        secretKeyRef:
          name: app-secret
          key: API_KEY
    volumeMounts:
    - name: secret-vol
      mountPath: /secrets
      readOnly: true
  volumes:
  - name: secret-vol
    secret:
      secretName: app-secret
EOF

# 5. Verify
kubectl exec secret-demo -- env | grep API_KEY
kubectl exec secret-demo -- cat /secrets/DB_PASS

# 6. Clean up
kubectl delete pod secret-demo
kubectl delete secret app-secret
```

---

## ✅ Module 6 Checklist

- [ ] You can create and use ConfigMaps (literals, files, volumes)
- [ ] You can create and use Secrets
- [ ] You understand the difference between env vars and volume mounts for config
- [ ] You know about the Downward API
- [ ] You understand Secret security limitations

---

**Next → [Module 07: Storage & Persistence](./07-storage-and-persistence.md)**
