# Module 16: SRE Hands-On Labs

> **Goal**: 15 real-world scenarios to practice — break things, detect issues, and fix them like a production SRE.

---

## 🔥 How to Use These Labs

1. **Set up a multi-node cluster** (kind with 1 control-plane + 3 workers)
2. **Read the scenario** — understand what's happening
3. **Try to fix it BEFORE reading the solution**
4. **Time yourself** — SREs need to be fast

---

## Lab 1: The Crashing Application

### Scenario
Your team deployed a new version and pods keep restarting.

```bash
kubectl create deployment crasher --image=busybox -- /bin/sh -c "echo starting; sleep 2; exit 1"
kubectl scale deployment crasher --replicas=3
```

### Task
1. Identify why pods are crashing
2. Check restart count and exit codes
3. View the logs from crashed containers
4. Fix the issue (change command to keep running)

### Solution Steps
```bash
kubectl get pods                           # See CrashLoopBackOff
kubectl describe pod <name>                # Exit Code: 1
kubectl logs <name> --previous             # See "starting" then exit
kubectl set image deployment/crasher busybox=busybox -- /bin/sh -c "echo started; sleep 3600"
# OR fix with:
kubectl edit deployment crasher            # Change command to: sleep infinity
kubectl delete deployment crasher
```

---

## Lab 2: The Missing Service Endpoints

### Scenario
Frontend can't reach the backend. Service shows no endpoints.

```bash
kubectl create deployment backend --image=nginx --replicas=3
kubectl label deployment backend app=backend --overwrite
# Intentionally wrong selector
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: backend-svc
spec:
  selector:
    app: backnd
  ports:
  - port: 80
EOF
```

### Task
1. Check why the service has no endpoints
2. Find the label mismatch
3. Fix it

### Solution Steps
```bash
kubectl get endpoints backend-svc          # <none>
kubectl get svc backend-svc -o yaml | grep -A2 selector  # app: backnd (TYPO!)
kubectl get pods --show-labels             # app: backend
kubectl patch svc backend-svc -p '{"spec":{"selector":{"app":"backend"}}}'
kubectl get endpoints backend-svc          # Now shows pod IPs!
kubectl run test --image=busybox:1.36 --rm -it -- wget -qO- http://backend-svc
kubectl delete deployment backend && kubectl delete svc backend-svc
```

---

## Lab 3: Node Under Pressure

### Scenario
A node is running out of resources. Pods are getting evicted.

```bash
# Create resource-hungry pods
kubectl create deployment memory-hog --image=polinux/stress --replicas=3 -- stress --vm 1 --vm-bytes 200M --vm-hang 0
kubectl set resources deployment/memory-hog --limits=memory=300Mi --requests=memory=250Mi
```

### Task
1. Monitor node resource usage
2. Identify the resource-hungry pods
3. Scale down or set proper limits
4. Check for evicted pods

### Solution Steps
```bash
kubectl top nodes
kubectl top pods --sort-by=memory
kubectl get pods -o wide                   # Check node distribution
kubectl describe node <node> | grep -A10 "Allocated resources"
kubectl scale deployment memory-hog --replicas=1
kubectl get pods --field-selector status.phase=Failed   # Evicted pods
kubectl delete pods --field-selector status.phase=Failed
kubectl delete deployment memory-hog
```

---

## Lab 4: Rolling Update Gone Wrong

### Scenario
A deployment update deployed a broken image.

```bash
kubectl create deployment web --image=nginx:1.25 --replicas=5
kubectl rollout status deployment/web
# Deploy a broken version
kubectl set image deployment/web nginx=nginx:99.99.99
```

### Task
1. Detect the failed rollout
2. Check what image was deployed
3. Rollback to the working version
4. Verify recovery

### Solution Steps
```bash
kubectl rollout status deployment/web      # Stuck!
kubectl get pods                           # ImagePullBackOff on new pods
kubectl get rs                             # Old RS has pods, new RS stuck at 0
kubectl rollout history deployment/web
kubectl rollout undo deployment/web        # Rollback!
kubectl rollout status deployment/web      # Verify
kubectl get pods                           # All Running
kubectl delete deployment web
```

---

## Lab 5: DNS Resolution Failure

### Scenario
Pods can't resolve service names.

```bash
kubectl create deployment web --image=nginx --replicas=2
kubectl expose deployment web --port=80
# Simulate DNS issue - scale down CoreDNS
kubectl scale deployment coredns -n kube-system --replicas=0
```

### Task
1. Test DNS from a pod — confirm it fails
2. Identify the root cause
3. Fix it
4. Verify DNS works again

### Solution Steps
```bash
kubectl run test --image=busybox:1.36 --rm -it -- nslookup web  # FAILS
kubectl get pods -n kube-system -l k8s-app=kube-dns             # 0 pods!
kubectl scale deployment coredns -n kube-system --replicas=2
kubectl get pods -n kube-system -l k8s-app=kube-dns             # Running
kubectl run test --image=busybox:1.36 --rm -it -- nslookup web  # Works!
kubectl delete deployment web && kubectl delete svc web
```

---

## Lab 6: Secret Misconfiguration

### Scenario
App can't start because it's missing required secrets.

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: secret-app
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ['sh', '-c', 'echo "DB_PASS=$DB_PASS" && sleep 3600']
    env:
    - name: DB_PASS
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
EOF
```

### Task
1. Find why the pod won't start
2. Create the missing secret
3. Verify the pod starts and has the env var

### Solution Steps
```bash
kubectl get pods                           # Pending or CreateContainerConfigError
kubectl describe pod secret-app            # "secret 'db-credentials' not found"
kubectl create secret generic db-credentials --from-literal=password=MySecretPass
kubectl delete pod secret-app              # Recreate it
kubectl apply -f <same-yaml>
kubectl exec secret-app -- env | grep DB_PASS
kubectl delete pod secret-app && kubectl delete secret db-credentials
```

---

## Lab 7: Investigate High Pod Restarts

### Scenario
Monitoring alert: Pod restart count > 10.

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: flaky-app
spec:
  containers:
  - name: app
    image: busybox:1.36
    command: ['sh', '-c', 'echo "Running..."; sleep $((RANDOM % 10 + 1)); exit $((RANDOM % 2))']
EOF
```

### Task
1. Monitor the restart count
2. Check logs from current and previous containers
3. Determine the pattern (random failures)
4. Document your findings

### Solution Steps
```bash
kubectl get pods -w                        # Watch restarts increment
kubectl describe pod flaky-app             # Check restart count, exit codes
kubectl logs flaky-app                     # Current run
kubectl logs flaky-app --previous          # Previous crashed run
# Pattern: Random sleep + random exit code (0 or 1)
# Fix: Fix the application code or add proper error handling
kubectl delete pod flaky-app
```

---

## Lab 8: PVC Stuck in Pending

### Scenario
A database pod can't start because its storage isn't provisioning.

```bash
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: non-existent-class
  resources:
    requests:
      storage: 5Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: db-pod
spec:
  containers:
  - name: postgres
    image: postgres:16
    env:
    - name: POSTGRES_PASSWORD
      value: test123
    volumeMounts:
    - name: data
      mountPath: /var/lib/postgresql/data
  volumes:
  - name: data
    persistentVolumeClaim:
      claimName: db-data
EOF
```

### Task
1. Find why the pod is Pending
2. Identify the PVC issue
3. Fix it (change to a valid StorageClass)

### Solution Steps
```bash
kubectl get pods                           # Pending
kubectl describe pod db-pod                # "unbound PersistentVolumeClaims"
kubectl get pvc                            # Pending!
kubectl describe pvc db-data               # StorageClass not found
kubectl get sc                             # See available classes
kubectl delete pvc db-data
# Recreate with correct storageClassName (or remove it for default)
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: db-data
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
EOF
kubectl get pvc                            # Bound!
kubectl get pods                           # Running!
kubectl delete pod db-pod && kubectl delete pvc db-data
```

---

## Lab 9: RBAC — Unauthorized Access

### Scenario
A developer's ServiceAccount can't list pods.

```bash
kubectl create namespace dev-team
kubectl create sa dev-user -n dev-team
```

### Task
1. Verify the SA can't list pods
2. Create appropriate Role and RoleBinding
3. Verify access works

### Solution Steps
```bash
kubectl auth can-i list pods --as=system:serviceaccount:dev-team:dev-user -n dev-team
# no

kubectl create role pod-reader -n dev-team --verb=get,list,watch --resource=pods
kubectl create rolebinding dev-pod-reader -n dev-team --role=pod-reader --serviceaccount=dev-team:dev-user

kubectl auth can-i list pods --as=system:serviceaccount:dev-team:dev-user -n dev-team
# yes!

kubectl auth can-i delete pods --as=system:serviceaccount:dev-team:dev-user -n dev-team
# no (correct — principle of least privilege)

kubectl delete namespace dev-team
```

---

## Lab 10: Full Application Stack Deployment

### Scenario
Deploy a complete 3-tier application: Frontend → Backend API → Database.

### Task
Deploy all components with proper Services, ConfigMaps, and health checks.

```bash
# 1. Create namespace
kubectl create namespace fullstack

# 2. Database (PostgreSQL)
cat <<'EOF' | kubectl apply -n fullstack -f -
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
stringData:
  POSTGRES_PASSWORD: dbpass123
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: database
spec:
  replicas: 1
  selector:
    matchLabels:
      app: database
  template:
    metadata:
      labels:
        app: database
    spec:
      containers:
      - name: postgres
        image: postgres:16-alpine
        ports:
        - containerPort: 5432
        envFrom:
        - secretRef:
            name: db-secret
        resources:
          requests:
            cpu: 100m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
        readinessProbe:
          tcpSocket:
            port: 5432
          initialDelaySeconds: 5
          periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: database
spec:
  selector:
    app: database
  ports:
  - port: 5432
EOF

# 3. Backend API
cat <<'EOF' | kubectl apply -n fullstack -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: api
        image: nginx:1.25-alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 50m
            memory: 64Mi
          limits:
            cpu: 200m
            memory: 128Mi
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 3
---
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector:
    app: backend
  ports:
  - port: 80
EOF

# 4. Frontend
cat <<'EOF' | kubectl apply -n fullstack -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
spec:
  replicas: 2
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: web
        image: nginx:1.25-alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 50m
            memory: 64Mi
          limits:
            cpu: 100m
            memory: 128Mi
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  type: NodePort
  selector:
    app: frontend
  ports:
  - port: 80
    nodePort: 30080
EOF

# 5. Verify everything
kubectl get all -n fullstack
kubectl get endpoints -n fullstack

# 6. Test connectivity
kubectl run test -n fullstack --image=busybox:1.36 --rm -it -- sh
# Inside: wget -qO- http://frontend
# Inside: wget -qO- http://backend
# Inside: nslookup database

# 7. Clean up
kubectl delete namespace fullstack
```

---

## Lab 11: Cluster Health Check Automation

Create and run the health check script:

```bash
cat <<'SCRIPT' > health-check.sh
#!/bin/bash
echo "======================================"
echo "  K8s CLUSTER HEALTH CHECK"
echo "  $(date)"
echo "======================================"
echo ""
echo "[NODES]"
kubectl get nodes -o wide
echo ""
echo "[NODE RESOURCES]"
kubectl top nodes 2>/dev/null || echo "  metrics-server not available"
echo ""
echo "[NON-RUNNING PODS]"
NOT_RUNNING=$(kubectl get pods -A --no-headers --field-selector 'status.phase!=Running,status.phase!=Succeeded' 2>/dev/null | wc -l)
if [ "$NOT_RUNNING" -gt 0 ]; then
  echo "  ⚠️  $NOT_RUNNING pods not running:"
  kubectl get pods -A --field-selector 'status.phase!=Running,status.phase!=Succeeded'
else
  echo "  ✅ All pods running"
fi
echo ""
echo "[HIGH RESTART PODS]"
kubectl get pods -A --sort-by='.status.containerStatuses[0].restartCount' --no-headers 2>/dev/null | tail -5
echo ""
echo "[RECENT WARNINGS]"
kubectl get events -A --field-selector type=Warning --sort-by='.lastTimestamp' --no-headers 2>/dev/null | tail -10
echo ""
echo "[SYSTEM PODS]"
kubectl get pods -n kube-system
echo ""
echo "======================================"
echo "  CHECK COMPLETE"
echo "======================================"
SCRIPT

chmod +x health-check.sh
./health-check.sh
```

---

## Lab 12: Incident Response Simulation

### Scenario: Production is Down!

Run this setup (creates multiple problems):

```bash
kubectl create namespace incident

# Problem 1: Deployment with wrong image
kubectl create deployment web -n incident --image=nginx:doesnt-exist --replicas=3

# Problem 2: Service with wrong selector
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: web-svc
  namespace: incident
spec:
  selector:
    app: wrong-label
  ports:
  - port: 80
EOF

# Problem 3: Pod requesting too much memory
kubectl run heavy-pod -n incident --image=nginx --requests='memory=100Gi'
```

### Task
1. Start a timer ⏱️
2. Identify ALL three problems
3. Fix each one
4. Verify everything is healthy
5. Stop the timer — aim for under 10 minutes!

### Solution
```bash
# Find problems
kubectl get all -n incident
kubectl get pods -n incident           # ImagePullBackOff + Pending
kubectl get endpoints -n incident      # No endpoints

# Fix 1: Correct image
kubectl set image deployment/web -n incident nginx=nginx:1.25

# Fix 2: Correct service selector
kubectl patch svc web-svc -n incident -p '{"spec":{"selector":{"app":"web"}}}'

# Fix 3: Fix resource request
kubectl delete pod heavy-pod -n incident
kubectl run heavy-pod -n incident --image=nginx --requests='memory=64Mi'

# Verify
kubectl get pods -n incident           # All Running
kubectl get endpoints web-svc -n incident  # Has IPs

kubectl delete namespace incident
```

---

## Lab 13: Monitoring Alert Response

### Scenario
Set up monitoring alerts and respond to them.

```bash
# 1. Ensure metrics-server is running
minikube addons enable metrics-server  # or equivalent

# 2. Create a deployment with HPA
kubectl create deployment monitored-app --image=nginx --replicas=2
kubectl set resources deployment/monitored-app --requests=cpu=50m,memory=64Mi --limits=cpu=100m,memory=128Mi
kubectl autoscale deployment monitored-app --min=2 --max=10 --cpu-percent=50

# 3. Monitor
kubectl get hpa -w &
kubectl top pods -w &

# 4. Generate load
kubectl run load-gen --image=busybox:1.36 --rm -it -- /bin/sh -c "while true; do wget -q -O- http://monitored-app 2>/dev/null; done"

# 5. Watch HPA scale up
# 6. Stop load, watch scale down

kubectl delete deployment monitored-app
kubectl delete hpa monitored-app
```

---

## Lab 14: Backup and Disaster Recovery

### Scenario
Practice backing up and restoring cluster resources.

```bash
# 1. Create important resources
kubectl create namespace important
kubectl create deployment critical-app -n important --image=nginx --replicas=3
kubectl expose deployment critical-app -n important --port=80
kubectl create configmap app-config -n important --from-literal=env=production
kubectl create secret generic app-secret -n important --from-literal=key=value123

# 2. Export all resources (backup)
kubectl get all -n important -o yaml > backup-all.yaml
kubectl get configmap -n important -o yaml > backup-cm.yaml
kubectl get secret -n important -o yaml > backup-secrets.yaml

# 3. Simulate disaster
kubectl delete namespace important

# 4. Restore from backup
kubectl create namespace important
kubectl apply -f backup-all.yaml
kubectl apply -f backup-cm.yaml
# Note: Some resources may need manual adjustment

# 5. Verify
kubectl get all -n important

kubectl delete namespace important
```

---

## Lab 15: Complete SRE Day Simulation

### The Final Boss Lab 🏆

Spend 2 hours simulating a day as an SRE:

**Hour 1: Morning Setup**
1. Run cluster health check
2. Deploy a 3-tier application (Lab 10)
3. Set up monitoring (metrics-server + HPA)
4. Create PDBs for all deployments
5. Set up ResourceQuotas for the namespace

**Hour 2: Incident Response**
1. Have a friend (or yourself) introduce 3 random problems:
   - Kill a node (`docker stop`)
   - Deploy a broken image
   - Delete a ConfigMap that a pod depends on
   - Scale CoreDNS to 0
   - Apply a Network Policy that blocks traffic
2. Detect and fix each issue
3. Write a post-mortem document for each incident:
   - What happened?
   - Impact?
   - Root cause?
   - How was it fixed?
   - How to prevent it in the future?

---

## 🎓 Course Completion

**Congratulations!** If you've completed all 16 modules, you now have:

- ✅ Deep understanding of Kubernetes architecture
- ✅ Mastery of kubectl commands
- ✅ Hands-on experience with all major Kubernetes objects
- ✅ Monitoring and observability skills
- ✅ Troubleshooting and incident response capabilities
- ✅ Production best practices knowledge
- ✅ Real-world SRE scenario experience

### Next Steps on Your SRE Journey

1. **Get Certified**: Study for the **CKA** (Certified Kubernetes Administrator) exam
2. **Read**: *"Site Reliability Engineering"* by Google (free online)
3. **Practice**: Set up a home lab with a real multi-node cluster
4. **Contribute**: Join Kubernetes Slack, contribute to open-source
5. **Stay Current**: Follow Kubernetes release notes, SRE blogs

> *"The key to SRE is not knowing everything — it's knowing how to find out and fix anything."*

---

**← Back to [Course Index](./README.md)**
