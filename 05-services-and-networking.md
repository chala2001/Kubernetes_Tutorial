# Module 05: Services & Networking

> **Goal**: Master Kubernetes networking — Services (ClusterIP, NodePort, LoadBalancer), Ingress, DNS, and Network Policies.

---

## 📖 Table of Contents

1. [Kubernetes Networking Model](#1-kubernetes-networking-model)
2. [Services — The Gateway to Pods](#2-services)
3. [ClusterIP (Default)](#3-clusterip)
4. [NodePort](#4-nodeport)
5. [LoadBalancer](#5-loadbalancer)
6. [ExternalName](#6-externalname)
7. [Headless Services](#7-headless-services)
8. [Ingress](#8-ingress)
9. [DNS in Kubernetes](#9-dns-in-kubernetes)
10. [Network Policies](#10-network-policies)
11. [Essential Commands](#11-essential-commands)
12. [Lab Exercises](#12-lab-exercises)

---

## 1. Kubernetes Networking Model

### The Four Requirements

Kubernetes networking follows these rules:

1. **Every Pod gets its own IP address** — No NAT between pods
2. **Pods on any node can talk to pods on any other node** without NAT
3. **Agents on a node can talk to all pods on that node**
4. **Pods in the host network can talk to all pods** without NAT

### The Problem Services Solve

Pods are **ephemeral** — they come and go. Their IP addresses change constantly:

```
Time 0: Pod "web-abc" → IP 10.244.1.5
Time 1: Pod crashes, new Pod "web-xyz" → IP 10.244.2.8  ← DIFFERENT IP!

How does another service find the web app?
Answer: Through a SERVICE — a stable endpoint.
```

---

## 2. Services

A **Service** is a stable network endpoint that routes traffic to a set of pods.

```
                    Service
                 (stable IP: 10.96.100.50)
                        │
           ┌────────────┼────────────┐
           │            │            │
        Pod-1        Pod-2        Pod-3
    10.244.1.5    10.244.2.8    10.244.3.2
```

Services find pods using **label selectors**.

---

## 3. ClusterIP (Default)

**Internal only.** Accessible within the cluster. Not reachable from outside.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  type: ClusterIP              # Default type
  selector:
    app: backend               # Routes to pods with label app=backend
  ports:
  - name: http
    port: 80                   # Service port (what clients connect to)
    targetPort: 8080           # Pod port (where the app listens)
    protocol: TCP
```

```bash
# Create imperatively
kubectl expose deployment backend --port=80 --target-port=8080

# Access from within the cluster:
# From any pod: curl http://backend-service:80
# Full DNS: curl http://backend-service.default.svc.cluster.local:80
```

**When to use:** Internal microservice-to-microservice communication.

---

## 4. NodePort

Exposes the service on a **static port on each node's IP**. Accessible from outside.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  type: NodePort
  selector:
    app: web
  ports:
  - port: 80                   # ClusterIP port
    targetPort: 8080           # Pod port
    nodePort: 30080            # External port (range: 30000-32767)
```

```
External Traffic → NodeIP:30080 → Service:80 → Pod:8080

Access: http://<any-node-ip>:30080
```

```bash
kubectl expose deployment web --type=NodePort --port=80 --target-port=8080

# In Minikube:
minikube service web-nodeport
```

**When to use:** Development/testing. Not recommended for production.

---

## 5. LoadBalancer

Provisions an **external cloud load balancer** (AWS ELB, GCP LB, Azure LB).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-lb
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
  - port: 80
    targetPort: 8080
```

```
Internet → Cloud Load Balancer → NodePort → Service → Pod

EXTERNAL-IP will be assigned by the cloud provider.
```

```bash
kubectl expose deployment web --type=LoadBalancer --port=80 --target-port=8080
kubectl get svc web-lb   # Wait for EXTERNAL-IP
```

> **Note:** In Minikube, use `minikube tunnel` to simulate a LoadBalancer. In kind, LoadBalancer stays "Pending" unless you install MetalLB.

---

## 6. ExternalName

Maps a service to an **external DNS name** (no proxying).

```yaml
apiVersion: v1
kind: Service
metadata:
  name: external-db
spec:
  type: ExternalName
  externalName: db.example.com     # Returns CNAME record
```

Pods can access `external-db` and it resolves to `db.example.com`.

---

## 7. Headless Services

A service with `clusterIP: None`. Used with StatefulSets to get **individual pod DNS names**.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
spec:
  clusterIP: None               # Makes it headless
  selector:
    app: postgres
  ports:
  - port: 5432
```

This creates DNS records for each pod:
```
postgres-0.postgres-headless.default.svc.cluster.local
postgres-1.postgres-headless.default.svc.cluster.local
postgres-2.postgres-headless.default.svc.cluster.local
```

---

## 8. Ingress

An **Ingress** manages external HTTP/HTTPS access to services. It provides:
- Path-based routing
- Host-based routing (virtual hosts)
- TLS/SSL termination

### Prerequisites

You need an **Ingress Controller** installed:
```bash
# Minikube
minikube addons enable ingress

# kind — install NGINX Ingress Controller
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
```

### Ingress Resource

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - host: myapp.example.com        # Host-based routing
    http:
      paths:
      - path: /                     # Path-based routing
        pathType: Prefix
        backend:
          service:
            name: frontend-svc
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: backend-svc
            port:
              number: 80

  - host: admin.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: admin-svc
            port:
              number: 80

  tls:                              # HTTPS
  - hosts:
    - myapp.example.com
    secretName: myapp-tls-secret
```

```
Internet Traffic Flow:
  myapp.example.com/       → frontend-svc → frontend pods
  myapp.example.com/api    → backend-svc  → backend pods
  admin.example.com/       → admin-svc    → admin pods
```

---

## 9. DNS in Kubernetes

CoreDNS provides DNS resolution inside the cluster.

### Service DNS

```
<service-name>.<namespace>.svc.cluster.local

Examples:
  backend-service                              # Within same namespace
  backend-service.default                      # Cross-namespace
  backend-service.default.svc.cluster.local    # Fully qualified
```

### Pod DNS (with Headless Service)

```
<pod-name>.<service-name>.<namespace>.svc.cluster.local

Examples:
  postgres-0.postgres-headless.default.svc.cluster.local
```

### Testing DNS

```bash
# Run a DNS test pod
kubectl run dns-test --image=busybox:1.36 --rm -it -- nslookup backend-service

# Or from an existing pod
kubectl exec -it my-pod -- nslookup kubernetes.default.svc.cluster.local
```

---

## 10. Network Policies

**Network Policies** are like firewall rules for pod-to-pod traffic.

> ⚠️ You need a CNI plugin that supports Network Policies (Calico, Cilium, Weave). The default kindnet and kubenet do NOT support them.

### Default: All Traffic Allowed

Without Network Policies, all pods can talk to all other pods.

### Deny All Ingress

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: deny-all-ingress
  namespace: production
spec:
  podSelector: {}                # Apply to ALL pods in namespace
  policyTypes:
  - Ingress                     # Block all incoming traffic
```

### Allow Specific Traffic

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
spec:
  podSelector:
    matchLabels:
      app: backend              # Apply to backend pods
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend         # Only allow from frontend pods
    ports:
    - protocol: TCP
      port: 8080
```

---

## 11. Essential Commands

```bash
# ═══════════ SERVICES ═══════════
kubectl get svc                                  # List services
kubectl get svc -o wide                          # Show selectors
kubectl describe svc my-service                  # Detailed info + endpoints
kubectl get endpoints my-service                 # See which pod IPs are behind it
kubectl expose deployment web --port=80 --target-port=8080 --type=NodePort
kubectl delete svc my-service

# ═══════════ INGRESS ═══════════
kubectl get ingress
kubectl describe ingress my-ingress
kubectl get ingressclass                         # List available ingress classes

# ═══════════ NETWORK POLICIES ═══════════
kubectl get networkpolicies
kubectl describe networkpolicy my-policy

# ═══════════ DNS TESTING ═══════════
kubectl run dns-test --image=busybox:1.36 --rm -it -- nslookup my-service
kubectl run curl-test --image=curlimages/curl --rm -it -- curl http://my-service:80

# ═══════════ ENDPOINTS ═══════════
kubectl get endpoints                            # See all service endpoints
kubectl get endpointslices                       # New: EndpointSlices
```

---

## 12. Lab Exercises

### Lab 5.1: Services in Action

```bash
# 1. Create a deployment
kubectl create deployment web --image=nginx:1.25 --replicas=3

# 2. Expose as ClusterIP
kubectl expose deployment web --port=80 --target-port=80

# 3. Check the service
kubectl get svc web
kubectl describe svc web
kubectl get endpoints web    # See 3 pod IPs

# 4. Test from inside the cluster
kubectl run test-pod --image=busybox:1.36 --rm -it -- wget -qO- http://web:80

# 5. Change to NodePort
kubectl delete svc web
kubectl expose deployment web --type=NodePort --port=80

# 6. Access externally
kubectl get svc web          # Note the NodePort (3xxxx)
# minikube service web       # If using minikube

# 7. Clean up
kubectl delete deployment web
kubectl delete svc web
```

### Lab 5.2: Ingress Routing

```bash
# 1. Enable ingress controller (Minikube)
minikube addons enable ingress

# 2. Create two deployments
kubectl create deployment frontend --image=nginx:1.25 --replicas=2
kubectl create deployment backend --image=httpd:2.4 --replicas=2

# 3. Expose them as ClusterIP services
kubectl expose deployment frontend --port=80
kubectl expose deployment backend --port=80

# 4. Create ingress (save as ingress.yaml and apply)
# Route / to frontend, /api to backend

# 5. Test
# Add hosts entry: <minikube-ip> myapp.local
# curl http://myapp.local/
# curl http://myapp.local/api

# 6. Clean up
kubectl delete ingress app-ingress
kubectl delete deployment frontend backend
kubectl delete svc frontend backend
```

### Lab 5.3: DNS Resolution

```bash
# 1. Create a service
kubectl create deployment db --image=postgres:16 --replicas=1
kubectl expose deployment db --port=5432

# 2. Test DNS from a busybox pod
kubectl run dns-debug --image=busybox:1.36 --rm -it -- sh
# Inside the pod:
  nslookup db
  nslookup db.default.svc.cluster.local
  nslookup kubernetes.default.svc.cluster.local
  cat /etc/resolv.conf    # See DNS configuration
  exit

# 3. Clean up
kubectl delete deployment db
kubectl delete svc db
```

---

## ✅ Module 5 Checklist

- [ ] You understand the four types of Services
- [ ] You can create ClusterIP, NodePort, and LoadBalancer services
- [ ] You understand Ingress and can create routing rules
- [ ] You know how DNS works inside a Kubernetes cluster
- [ ] You understand Network Policies and can create basic rules
- [ ] You can test DNS resolution from inside the cluster

---

**Next → [Module 06: Configuration Management](./06-configuration-management.md)**
