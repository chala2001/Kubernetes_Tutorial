# Module 09: kubectl Command Bible

> **Goal**: A comprehensive reference of EVERY important kubectl command an SRE needs, with flags, examples, and real-world tips.

---

## 📖 Table of Contents

1. [Getting Information](#1-getting-information)
2. [Creating Resources](#2-creating-resources)
3. [Updating Resources](#3-updating-resources)
4. [Deleting Resources](#4-deleting-resources)
5. [Debugging & Troubleshooting](#5-debugging--troubleshooting)
6. [Cluster Management](#6-cluster-management)
7. [Advanced Output & Filtering](#7-advanced-output--filtering)
8. [JSONPath & Custom Columns](#8-jsonpath--custom-columns)
9. [Imperative Quick Reference](#9-imperative-quick-reference)
10. [Pro Tips & Tricks](#10-pro-tips--tricks)

---

## 1. Getting Information

### kubectl get — List Resources

```bash
# ════════ BASIC LISTING ════════
kubectl get pods                         # Pods in default namespace
kubectl get pods -n kube-system          # Pods in specific namespace
kubectl get pods --all-namespaces        # Pods in ALL namespaces (same as -A)
kubectl get pods -A                      # Shorthand for --all-namespaces

kubectl get nodes                        # List nodes
kubectl get svc                          # List services
kubectl get deployments                  # List deployments  
kubectl get rs                           # List replicasets
kubectl get ds                           # List daemonsets
kubectl get sts                          # List statefulsets
kubectl get jobs                         # List jobs
kubectl get cronjobs                     # List cronjobs
kubectl get cm                           # List configmaps
kubectl get secrets                      # List secrets
kubectl get pv                           # List persistent volumes
kubectl get pvc                          # List persistent volume claims
kubectl get ns                           # List namespaces
kubectl get ingress                      # List ingresses
kubectl get sa                           # List service accounts
kubectl get roles                        # List roles
kubectl get rolebindings                 # List role bindings
kubectl get events                       # List events
kubectl get all                          # List most common resources
kubectl get all -A                       # ALL resources in ALL namespaces

# ════════ OUTPUT FORMATS ════════
kubectl get pods -o wide                 # Extra columns (IP, Node, etc.)
kubectl get pods -o yaml                 # Full YAML output
kubectl get pods -o json                 # Full JSON output
kubectl get pods -o name                 # Just resource names
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase

# ════════ FILTERING ════════
kubectl get pods --show-labels                         # Show all labels
kubectl get pods -l app=web                            # Filter by label
kubectl get pods -l 'app in (web,api)'                 # Label in set
kubectl get pods -l 'app!=web'                         # Label not equal
kubectl get pods -l 'app,tier=frontend'                # Multiple labels (AND)
kubectl get pods --field-selector status.phase=Running # Filter by field
kubectl get pods --field-selector spec.nodeName=node1  # Pods on specific node
kubectl get events --field-selector type=Warning       # Warning events only

# ════════ SORTING ════════
kubectl get pods --sort-by='.status.phase'
kubectl get pods --sort-by='.metadata.creationTimestamp'
kubectl get events --sort-by='.lastTimestamp'
kubectl get pv --sort-by='.spec.capacity.storage'

# ════════ WATCHING ════════
kubectl get pods -w                      # Watch for changes (live updates)
kubectl get pods -w --output-watch-events # Show event type (ADDED/MODIFIED/DELETED)
```

### kubectl describe — Detailed Information

```bash
kubectl describe pod nginx               # Detailed pod info
kubectl describe node worker-1           # Detailed node info (capacity, conditions, pods)
kubectl describe svc my-service          # Service details + endpoints
kubectl describe deployment web          # Deployment details + events
kubectl describe pvc my-pvc             # PVC binding info
kubectl describe ingress my-ingress     # Ingress routing details

# Key sections in describe output:
# - Name, Namespace, Labels, Annotations
# - Status, Conditions
# - Containers (image, ports, env, mounts, probes)
# - Volumes
# - Events (CRITICAL for troubleshooting!)
```

### kubectl explain — Built-in Documentation

```bash
kubectl explain pod                      # Top-level pod fields
kubectl explain pod.spec                 # Pod spec fields
kubectl explain pod.spec.containers      # Container spec
kubectl explain pod.spec.containers.resources
kubectl explain deployment.spec.strategy
kubectl explain service.spec.type

# Show ALL fields recursively
kubectl explain pod --recursive | head -100
```

---

## 2. Creating Resources

```bash
# ════════ IMPERATIVE ════════
kubectl run nginx --image=nginx                          # Create a pod
kubectl create deployment web --image=nginx --replicas=3 # Create deployment
kubectl expose deployment web --port=80 --type=NodePort  # Create service
kubectl create namespace dev                             # Create namespace
kubectl create configmap my-config --from-literal=key=val
kubectl create secret generic my-secret --from-literal=pass=secret123
kubectl create serviceaccount my-sa                      # Create SA
kubectl create job test --image=busybox -- echo "done"   # Create job
kubectl create cronjob backup --image=busybox --schedule="0 2 * * *" -- echo "backup"

# ════════ DECLARATIVE ════════
kubectl apply -f pod.yaml                # Create/update from file
kubectl apply -f directory/              # Apply all files in directory
kubectl apply -f https://url/to/file.yaml  # Apply from URL
kubectl apply -k ./kustomization/        # Apply kustomization

# ════════ DRY-RUN (Generate YAML without creating) ════════
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml
kubectl create deployment web --image=nginx --replicas=3 --dry-run=client -o yaml > deploy.yaml
kubectl expose deployment web --port=80 --dry-run=client -o yaml > svc.yaml

# ════════ CREATE FROM STDIN ════════
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: test
spec:
  containers:
  - name: test
    image: busybox
    command: ["sleep", "3600"]
EOF
```

---

## 3. Updating Resources

```bash
# ════════ EDIT (opens in editor) ════════
kubectl edit deployment web              # Edit live in $EDITOR
kubectl edit svc my-service
# Changes take effect immediately upon saving

# ════════ SET (quick field changes) ════════
kubectl set image deployment/web web=nginx:1.26   # Update container image
kubectl set resources deployment/web -c=web --requests=cpu=200m,memory=256Mi
kubectl set env deployment/web DB_HOST=new-db      # Set environment variable
kubectl set sa deployment/web my-service-account   # Change service account

# ════════ PATCH (JSON/YAML patch) ════════
kubectl patch deployment web -p '{"spec":{"replicas":5}}'
kubectl patch node node1 -p '{"spec":{"unschedulable":true}}'
kubectl patch svc my-svc --type='json' -p='[{"op":"replace","path":"/spec/type","value":"NodePort"}]'

# ════════ SCALE ════════
kubectl scale deployment web --replicas=5
kubectl scale statefulset db --replicas=3
kubectl autoscale deployment web --min=3 --max=10 --cpu-percent=80

# ════════ ROLLOUTS ════════
kubectl rollout status deployment/web
kubectl rollout history deployment/web
kubectl rollout history deployment/web --revision=2
kubectl rollout undo deployment/web
kubectl rollout undo deployment/web --to-revision=3
kubectl rollout pause deployment/web
kubectl rollout resume deployment/web
kubectl rollout restart deployment/web    # Force restart all pods

# ════════ LABELS & ANNOTATIONS ════════
kubectl label pod nginx env=production              # Add label
kubectl label pod nginx env-                        # Remove label
kubectl label pod nginx env=staging --overwrite      # Update label
kubectl annotate pod nginx description="My pod"
kubectl annotate pod nginx description-              # Remove annotation
```

---

## 4. Deleting Resources

```bash
kubectl delete pod nginx                              # Delete by name
kubectl delete -f pod.yaml                            # Delete from file
kubectl delete pods --all                             # Delete ALL pods
kubectl delete pods -l app=web                        # Delete by label
kubectl delete pod nginx --grace-period=0 --force     # Force immediate delete
kubectl delete namespace dev                          # Delete namespace (and ALL resources in it!)
kubectl delete deployment,svc web                     # Delete multiple resource types

# ════════ DANGEROUS ════════
kubectl delete all --all -n my-namespace             # Delete EVERYTHING in namespace
kubectl delete all --all --all-namespaces            # ☠️ NEVER DO THIS IN PRODUCTION
```

---

## 5. Debugging & Troubleshooting

### Logs

```bash
kubectl logs pod-name                                 # Container logs
kubectl logs pod-name -c container-name               # Specific container
kubectl logs pod-name --all-containers                # All containers in pod
kubectl logs pod-name --previous                      # Previous crashed container
kubectl logs pod-name -f                              # Follow/stream (like tail -f)
kubectl logs pod-name --tail=100                      # Last 100 lines
kubectl logs pod-name --since=1h                      # Last hour
kubectl logs pod-name --since-time='2024-01-15T10:00:00Z'
kubectl logs pod-name --timestamps                    # Add timestamps

kubectl logs -l app=web                               # Logs from ALL pods with label
kubectl logs -l app=web --all-containers              # All containers, all matching pods
kubectl logs deployment/web                           # Logs from a deployment's pods
kubectl logs job/my-job                               # Logs from a job's pod
```

### Exec — Run Commands Inside Containers

```bash
kubectl exec pod-name -- ls /app                      # Run command
kubectl exec pod-name -- cat /etc/hosts               # View file
kubectl exec pod-name -- env                          # View env vars
kubectl exec pod-name -- whoami                       # Current user
kubectl exec pod-name -- df -h                        # Disk usage
kubectl exec pod-name -- free -m                      # Memory usage
kubectl exec pod-name -- ps aux                       # Running processes

kubectl exec -it pod-name -- /bin/bash                # Interactive bash shell
kubectl exec -it pod-name -- /bin/sh                  # Interactive sh shell
kubectl exec -it pod-name -c container-name -- /bin/bash  # Specific container
```

### Port Forward

```bash
kubectl port-forward pod/nginx 8080:80                # pod port 80 → localhost:8080
kubectl port-forward svc/my-service 8080:80           # service port forward
kubectl port-forward deployment/web 8080:80           # deployment port forward
kubectl port-forward pod/nginx 8080:80 --address 0.0.0.0  # Listen on all interfaces
```

### Copy Files

```bash
kubectl cp pod-name:/path/to/file ./local-file        # Copy FROM pod
kubectl cp ./local-file pod-name:/path/to/dest         # Copy TO pod
kubectl cp pod-name:/path/to/dir ./local-dir           # Copy directory
kubectl cp ns/pod-name:/file ./file                    # With namespace
```

### Debug — Ephemeral Debug Containers (K8s 1.25+)

```bash
# Attach a debug container to a running pod
kubectl debug pod-name -it --image=busybox -- sh

# Debug a node
kubectl debug node/worker-1 -it --image=busybox

# Create a copy of a pod with a debug container
kubectl debug pod-name -it --image=busybox --copy-to=debug-pod
```

### Events

```bash
kubectl get events                                    # All events
kubectl get events --sort-by='.lastTimestamp'          # Sorted by time
kubectl get events -n kube-system                     # System events
kubectl get events --field-selector type=Warning       # Only warnings
kubectl get events --field-selector involvedObject.name=nginx  # Events for specific object
kubectl get events -w                                  # Watch live
```

---

## 6. Cluster Management

### Nodes

```bash
kubectl get nodes                                     # List nodes
kubectl get nodes -o wide                             # With more details
kubectl describe node worker-1                        # Full node details

kubectl top nodes                                     # Resource usage (needs metrics-server)
kubectl top pods                                      # Pod resource usage
kubectl top pods -A --sort-by=memory                  # Sort by memory usage
kubectl top pods --containers                         # Per-container usage

# Cordon — Mark node as unschedulable (no new pods)
kubectl cordon worker-1
kubectl uncordon worker-1

# Drain — Evict all pods from node (for maintenance)
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data
kubectl drain worker-1 --ignore-daemonsets --force

# Taint — Repel pods from node
kubectl taint nodes worker-1 key=value:NoSchedule
kubectl taint nodes worker-1 key=value:NoSchedule-      # Remove taint
```

### Namespaces

```bash
kubectl get namespaces
kubectl create namespace staging
kubectl delete namespace staging

# Set default namespace for context
kubectl config set-context --current --namespace=production
```

### Contexts

```bash
kubectl config get-contexts                           # List all contexts
kubectl config current-context                        # Current context
kubectl config use-context my-cluster                 # Switch context
kubectl config set-context --current --namespace=dev  # Set default namespace
kubectl config view                                   # View full kubeconfig
kubectl config view --minify                          # View current context only
```

---

## 7. Advanced Output & Filtering

### Custom Columns

```bash
# Custom columns
kubectl get pods -o custom-columns=\
NAME:.metadata.name,\
STATUS:.status.phase,\
NODE:.spec.nodeName,\
IP:.status.podIP

# Pods with their images
kubectl get pods -o custom-columns=\
POD:.metadata.name,\
IMAGE:.spec.containers[0].image

# Nodes with capacity
kubectl get nodes -o custom-columns=\
NAME:.metadata.name,\
CPU:.status.capacity.cpu,\
MEMORY:.status.capacity.memory
```

### JSONPath

```bash
# Get all pod names
kubectl get pods -o jsonpath='{.items[*].metadata.name}'

# Get all pod IPs
kubectl get pods -o jsonpath='{.items[*].status.podIP}'

# Get pod name and IP, formatted
kubectl get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.podIP}{"\n"}{end}'

# Get node internal IPs
kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalIP")].address}'

# Get all container images in cluster
kubectl get pods -A -o jsonpath='{range .items[*]}{range .spec.containers[*]}{.image}{"\n"}{end}{end}' | sort -u

# Decode a secret
kubectl get secret my-secret -o jsonpath='{.data.password}' | base64 -d
```

---

## 8. JSONPath & Custom Columns

### Useful JSONPath Queries

```bash
# Pods not in Running state
kubectl get pods --field-selector 'status.phase!=Running'

# Pods on a specific node
kubectl get pods --field-selector spec.nodeName=worker-1

# Get restart count for a pod
kubectl get pod my-pod -o jsonpath='{.status.containerStatuses[0].restartCount}'

# Get all images used across the cluster
kubectl get pods -A -o jsonpath="{.items[*].spec.containers[*].image}" | tr ' ' '\n' | sort -u

# Get pods sorted by restart count
kubectl get pods --sort-by='.status.containerStatuses[0].restartCount'
```

---

## 9. Imperative Quick Reference

```bash
# Generate YAML templates quickly (EXAM TIP!)
kubectl run nginx --image=nginx --dry-run=client -o yaml
kubectl create deployment web --image=nginx --dry-run=client -o yaml
kubectl expose deployment web --port=80 --dry-run=client -o yaml
kubectl create job test --image=busybox --dry-run=client -o yaml -- echo hi
kubectl create cronjob test --image=busybox --schedule="*/5 * * * *" --dry-run=client -o yaml -- echo hi
kubectl create configmap my-cm --from-literal=key=val --dry-run=client -o yaml
kubectl create secret generic my-sec --from-literal=pass=123 --dry-run=client -o yaml
kubectl create sa my-sa --dry-run=client -o yaml
kubectl create role pod-reader --verb=get,list --resource=pods --dry-run=client -o yaml
kubectl create rolebinding read-pods --role=pod-reader --serviceaccount=default:my-sa --dry-run=client -o yaml
```

---

## 10. Pro Tips & Tricks

### Tip 1: Use `--record` for Better History
```bash
kubectl set image deployment/web web=nginx:1.26 --record
kubectl rollout history deployment/web   # Shows the command used
```

### Tip 2: Quick Pod for Debugging
```bash
# One-liner debug pod
kubectl run debug --image=busybox:1.36 --rm -it -- sh
kubectl run debug --image=curlimages/curl --rm -it -- sh
kubectl run debug --image=nicolaka/netshoot --rm -it -- bash  # Full networking tools
```

### Tip 3: Watch Multiple Resources
```bash
# In separate terminals:
kubectl get pods -w
kubectl get events -w
kubectl get deployments -w
```

### Tip 4: Diff Before Apply
```bash
kubectl diff -f deployment.yaml          # See what would change
kubectl apply -f deployment.yaml         # Then apply
```

### Tip 5: Resource Shortnames

| Full Name | Short |
|-----------|-------|
| pods | po |
| services | svc |
| deployments | deploy |
| replicasets | rs |
| daemonsets | ds |
| statefulsets | sts |
| configmaps | cm |
| persistentvolumes | pv |
| persistentvolumeclaims | pvc |
| namespaces | ns |
| serviceaccounts | sa |
| nodes | no |
| ingresses | ing |
| networkpolicies | netpol |
| horizontalpodautoscalers | hpa |
| poddisruptionbudgets | pdb |
| events | ev |

---

## ✅ Module 9 Checklist

- [ ] You know the major kubectl verbs (get, describe, explain, logs, exec)
- [ ] You can filter and sort output
- [ ] You can use custom-columns and jsonpath
- [ ] You know dry-run to generate YAML
- [ ] You can debug pods, check events, and port-forward
- [ ] You know resource shortnames

---

**Next → [Module 10: Monitoring & Metrics](./10-monitoring-and-metrics.md)**
