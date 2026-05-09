# Module 02: Environment Setup — Get Your Cluster Running

> **Goal**: Set up a local Kubernetes cluster on your machine with multiple tools, and verify everything works.

---

## 📖 Table of Contents

1. [Choose Your Local Cluster Tool](#1-choose-your-local-cluster-tool)
2. [Install kubectl](#2-install-kubectl)
3. [Option A: Minikube Setup](#3-option-a-minikube-setup)
4. [Option B: kind (Kubernetes in Docker) Setup](#4-option-b-kind-setup)
5. [Understanding kubeconfig](#5-understanding-kubeconfig)
6. [Verify Your Cluster](#6-verify-your-cluster)
7. [kubectl Autocomplete & Aliases](#7-kubectl-autocomplete--aliases)
8. [Lab Exercises](#8-lab-exercises)

---

## 1. Choose Your Local Cluster Tool

| Feature | Minikube | kind | Docker Desktop K8s |
|---------|----------|------|-------------------|
| **Best for** | Learning, single-node | Multi-node testing, CI/CD | Quick Docker users |
| **Multi-node** | Yes (experimental) | Yes (native) | No |
| **Speed** | Medium | Fast | Fast |
| **Resource usage** | Medium | Low | Low |
| **Addons** | Built-in (dashboard, ingress) | Manual | Limited |
| **Recommendation** | ✅ Start here | ✅ Use for advanced labs | Skip |

**My recommendation:** Install **BOTH Minikube and kind**. Use Minikube for daily learning, kind for multi-node labs.

---

## 2. Install kubectl

kubectl (pronounced "kube-control" or "kube-C-T-L") is the CLI tool for interacting with Kubernetes.

### Windows (Using Chocolatey)
```powershell
# Install Chocolatey first if you don't have it
# Then:
choco install kubernetes-cli

# Verify
kubectl version --client
```

### Windows (Using winget)
```powershell
winget install -e --id Kubernetes.kubectl

# Verify
kubectl version --client
```

### Windows (Manual Download)
```powershell
# Download the latest kubectl
curl -LO "https://dl.k8s.io/release/v1.31.0/bin/windows/amd64/kubectl.exe"

# Move to a directory in your PATH
# For example, create C:\kubectl and add it to PATH
mkdir C:\kubectl
move kubectl.exe C:\kubectl\

# Add C:\kubectl to your system PATH environment variable
# Then verify:
kubectl version --client
```

### macOS
```bash
brew install kubectl
kubectl version --client
```

### Linux
```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client
```

### Verify kubectl Installation
```
$ kubectl version --client

Client Version: v1.31.0
Kustomize Version: v5.4.2
```

If you see this output, kubectl is installed correctly! ✅

---

## 3. Option A: Minikube Setup

### What is Minikube?
Minikube runs a **single-node Kubernetes cluster** on your local machine. It creates a VM or container that acts as both the control plane and a worker node.

### Install Minikube

#### Windows (Chocolatey)
```powershell
choco install minikube
```

#### Windows (winget)
```powershell
winget install -e --id Kubernetes.minikube
```

#### Windows (Manual)
```powershell
# Download and run the installer from:
# https://minikube.sigs.k8s.io/docs/start/

# Or use PowerShell:
New-Item -Path 'c:\' -Name 'minikube' -ItemType Directory -Force
Invoke-WebRequest -OutFile 'c:\minikube\minikube.exe' -Uri 'https://github.com/kubernetes/minikube/releases/latest/download/minikube-windows-amd64.exe'

# Add to PATH
$oldPath = [Environment]::GetEnvironmentVariable('Path', [EnvironmentVariableTarget]::Machine)
if ($oldPath.Split(';') -inotcontains 'C:\minikube'){
  [Environment]::SetEnvironmentVariable('Path', $('{0};C:\minikube' -f $oldPath), [EnvironmentVariableTarget]::Machine)
}
```

#### macOS
```bash
brew install minikube
```

#### Linux
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
```

### Start Minikube

```bash
# Start with default settings (uses Docker driver)
minikube start

# Start with specific resources
minikube start --cpus=4 --memory=4096 --driver=docker

# Start with a specific Kubernetes version
minikube start --kubernetes-version=v1.31.0

# Start with a specific container runtime
minikube start --container-runtime=containerd
```

### Expected Output:
```
😄  minikube v1.33.0 on Microsoft Windows 11
✨  Using the docker driver based on existing profile
👍  Starting "minikube" primary control-plane node in "minikube" cluster
🚜  Pulling base image v0.0.44 ...
🔄  Restarting existing docker container for "minikube" ...
🐳  Preparing Kubernetes v1.31.0 on Docker 27.2.0 ...
🔎  Verifying Kubernetes components...
    ▪ Using image gcr.io/k8s-minikube/storage-provisioner:v5
🌟  Enabled addons: storage-provisioner, default-storageclass
🏄  Done! kubectl is now configured to use "minikube" cluster and "default" namespace
```

### Important Minikube Commands

```bash
# Check status
minikube status

# Stop the cluster (preserves state)
minikube stop

# Delete the cluster completely
minikube delete

# SSH into the minikube node
minikube ssh

# Open the Kubernetes Dashboard
minikube dashboard

# Get the IP address of the minikube node
minikube ip

# Enable addons
minikube addons list                    # List all available addons
minikube addons enable ingress          # Enable NGINX Ingress
minikube addons enable metrics-server   # Enable metrics (needed for monitoring)
minikube addons enable dashboard        # Enable Dashboard

# Access a service (since minikube doesn't have a real LoadBalancer)
minikube service <service-name>

# Mount a local directory into minikube
minikube mount /path/on/host:/path/in/minikube

# View minikube logs (useful for debugging)
minikube logs
```

---

## 4. Option B: kind Setup

### What is kind?
**kind** (Kubernetes IN Docker) runs Kubernetes clusters using Docker containers as nodes. It's fast, lightweight, and supports **multi-node clusters**.

### Install kind

#### Windows
```powershell
choco install kind

# Or download directly:
curl -Lo kind-windows-amd64.exe https://kind.sigs.k8s.io/dl/v0.24.0/kind-windows-amd64
Move-Item .\kind-windows-amd64.exe c:\kind\kind.exe
# Add c:\kind to PATH
```

#### macOS
```bash
brew install kind
```

#### Linux
```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.24.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

### Create a Cluster

```bash
# Simple single-node cluster
kind create cluster --name my-cluster

# Multi-node cluster (recommended for realistic labs)
# First create a config file:
```

### Multi-Node Cluster Config

Create a file called `kind-config.yaml`:

```yaml
# kind-config.yaml
# This creates a cluster with 1 control plane + 3 worker nodes
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: sre-lab
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
  - role: worker
  - role: worker
  - role: worker
```

```bash
# Create multi-node cluster from config
kind create cluster --config kind-config.yaml

# Expected output:
# Creating cluster "sre-lab" ...
#  ✓ Ensuring node image (kindest/node:v1.31.0) 🖼
#  ✓ Preparing nodes 📦 📦 📦 📦
#  ✓ Writing configuration 📜
#  ✓ Starting control-plane 🕹️
#  ✓ Installing CNI 🔌
#  ✓ Installing StorageClass 💾
#  ✓ Joining worker nodes 🚜
# Set kubectl context to "kind-sre-lab"
```

### Important kind Commands

```bash
# List clusters
kind get clusters

# Delete a cluster
kind delete cluster --name sre-lab

# Load a local Docker image into kind (important!)
kind load docker-image my-app:v1 --name sre-lab

# Get cluster info
kind get kubeconfig --name sre-lab

# Get nodes (as Docker containers)
docker ps    # You'll see kind nodes as Docker containers
```

---

## 5. Understanding kubeconfig

### What is kubeconfig?

kubeconfig is a YAML file that tells kubectl **how to connect to your cluster(s)**. It's located at:
- Windows: `%USERPROFILE%\.kube\config`
- Linux/Mac: `~/.kube/config`

### Structure of kubeconfig

```yaml
apiVersion: v1
kind: Config
current-context: minikube          # Which cluster kubectl talks to right now

clusters:                          # List of clusters you can connect to
- cluster:
    certificate-authority: /path/to/ca.crt
    server: https://192.168.49.2:8443    # API Server URL
  name: minikube

- cluster:
    certificate-authority-data: LS0tLS1...
    server: https://127.0.0.1:46443
  name: kind-sre-lab

contexts:                          # Cluster + User + Namespace combinations
- context:
    cluster: minikube
    user: minikube
    namespace: default
  name: minikube

- context:
    cluster: kind-sre-lab
    user: kind-sre-lab
    namespace: default
  name: kind-sre-lab

users:                             # Authentication credentials
- name: minikube
  user:
    client-certificate: /path/to/client.crt
    client-key: /path/to/client.key

- name: kind-sre-lab
  user:
    client-certificate-data: LS0tLS1...
    client-key-data: LS0tLS1...
```

### Managing Contexts

```bash
# View your kubeconfig
kubectl config view

# See current context (which cluster you're connected to)
kubectl config current-context

# List all available contexts
kubectl config get-contexts

# Switch to a different context/cluster
kubectl config use-context minikube
kubectl config use-context kind-sre-lab

# Set the default namespace for current context
kubectl config set-context --current --namespace=my-namespace
```

---

## 6. Verify Your Cluster

After starting your cluster, run these verification commands:

```bash
# 1. Check cluster info
kubectl cluster-info
# OUTPUT:
# Kubernetes control plane is running at https://192.168.49.2:8443
# CoreDNS is running at https://192.168.49.2:8443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

# 2. Check nodes
kubectl get nodes
# OUTPUT:
# NAME                    STATUS   ROLES           AGE   VERSION
# sre-lab-control-plane   Ready    control-plane   5m    v1.31.0
# sre-lab-worker          Ready    <none>          4m    v1.31.0
# sre-lab-worker2         Ready    <none>          4m    v1.31.0
# sre-lab-worker3         Ready    <none>          4m    v1.31.0

# 3. Check system pods
kubectl get pods -n kube-system
# OUTPUT:
# NAME                                            READY   STATUS    RESTARTS   AGE
# coredns-6d4b75cb6d-2jtch                       1/1     Running   0          5m
# coredns-6d4b75cb6d-xfj8n                       1/1     Running   0          5m
# etcd-sre-lab-control-plane                     1/1     Running   0          5m
# kindnet-4k8nj                                  1/1     Running   0          5m
# kindnet-7lqmv                                  1/1     Running   0          4m
# kindnet-mxd5f                                  1/1     Running   0          4m
# kindnet-rl8pn                                  1/1     Running   0          4m
# kube-apiserver-sre-lab-control-plane            1/1     Running   0          5m
# kube-controller-manager-sre-lab-control-plane   1/1     Running   0          5m
# kube-proxy-4n7wh                                1/1     Running   0          5m
# kube-proxy-6dpjk                                1/1     Running   0          4m
# kube-proxy-7bxhz                                1/1     Running   0          4m
# kube-proxy-z5n4v                                1/1     Running   0          4m
# kube-scheduler-sre-lab-control-plane            1/1     Running   0          5m

# 4. Check all namespaces
kubectl get namespaces
# OUTPUT:
# NAME                 STATUS   AGE
# default              Active   5m
# kube-node-lease      Active   5m
# kube-public          Active   5m
# kube-system          Active   5m
# local-path-storage   Active   5m

# 5. Run a quick test deployment
kubectl run test-nginx --image=nginx --port=80
kubectl get pods
# OUTPUT:
# NAME         READY   STATUS    RESTARTS   AGE
# test-nginx   1/1     Running   0          30s

# Clean up the test
kubectl delete pod test-nginx
```

### What Each System Pod Does

| Pod | Purpose |
|-----|---------|
| `coredns-*` | DNS server — resolves service names to IPs |
| `etcd-*` | The key-value store (only on control plane) |
| `kindnet-*` / `calico-*` | CNI plugin — provides pod networking |
| `kube-apiserver-*` | The API Server (only on control plane) |
| `kube-controller-manager-*` | Controller Manager (only on control plane) |
| `kube-proxy-*` | Network proxy (runs on every node) |
| `kube-scheduler-*` | Scheduler (only on control plane) |

---

## 7. kubectl Autocomplete & Aliases

### Set Up Autocomplete (HUGE time saver)

#### Bash
```bash
echo 'source <(kubectl completion bash)' >> ~/.bashrc
source ~/.bashrc
```

#### Zsh
```bash
echo 'source <(kubectl completion zsh)' >> ~/.zshrc
source ~/.zshrc
```

#### PowerShell
```powershell
kubectl completion powershell | Out-String | Invoke-Expression

# To make it permanent, add to your PowerShell profile:
kubectl completion powershell >> $PROFILE
```

### Essential Aliases

Add these to your shell profile (`.bashrc`, `.zshrc`, or PowerShell `$PROFILE`):

```bash
# Bash/Zsh aliases
alias k='kubectl'
alias kgp='kubectl get pods'
alias kgs='kubectl get svc'
alias kgd='kubectl get deployments'
alias kgn='kubectl get nodes'
alias kga='kubectl get all'
alias kgaa='kubectl get all --all-namespaces'
alias kdp='kubectl describe pod'
alias kds='kubectl describe svc'
alias kdd='kubectl describe deployment'
alias kl='kubectl logs'
alias klf='kubectl logs -f'
alias kex='kubectl exec -it'
alias kaf='kubectl apply -f'
alias kdf='kubectl delete -f'
alias kcgc='kubectl config get-contexts'
alias kcuc='kubectl config use-context'
alias kns='kubectl config set-context --current --namespace'
```

```powershell
# PowerShell aliases (add to $PROFILE)
Set-Alias -Name k -Value kubectl
function kgp { kubectl get pods @args }
function kgs { kubectl get svc @args }
function kgd { kubectl get deployments @args }
function kgn { kubectl get nodes @args }
function kga { kubectl get all @args }
function kdp { kubectl describe pod @args }
function kl { kubectl logs @args }
function kaf { kubectl apply -f @args }
```

---

## 8. Lab Exercises

### Lab 2.1: Install Everything

1. Install kubectl and verify with `kubectl version --client`
2. Install Minikube and start a cluster with `minikube start`
3. Verify with `kubectl get nodes`
4. Open the dashboard with `minikube dashboard`
5. Stop the cluster with `minikube stop`

### Lab 2.2: Create a Multi-Node Cluster with kind

1. Install kind
2. Create the `kind-config.yaml` file from section 4
3. Create the cluster: `kind create cluster --config kind-config.yaml`
4. Verify all 4 nodes are Ready: `kubectl get nodes`
5. List all system pods: `kubectl get pods -n kube-system`
6. Identify which pods run on which nodes: `kubectl get pods -n kube-system -o wide`

### Lab 2.3: Explore kubeconfig

1. View your kubeconfig: `kubectl config view`
2. List contexts: `kubectl config get-contexts`
3. If you have both Minikube and kind, switch between them:
   ```bash
   kubectl config use-context minikube
   kubectl get nodes
   
   kubectl config use-context kind-sre-lab
   kubectl get nodes
   ```
4. Notice how the output changes!

### Lab 2.4: Explore the Cluster

```bash
# What Kubernetes version are you running?
kubectl version

# What resources does each node have?
kubectl describe node <node-name>   # Look for "Capacity" and "Allocatable"

# What API resources are available?
kubectl api-resources | head -30

# How many API resources are there?
kubectl api-resources | wc -l

# Explore a resource's documentation
kubectl explain pod
kubectl explain pod.spec.containers
kubectl explain pod.spec.containers.ports
```

### Lab 2.5: Set Up Aliases

1. Set up kubectl autocomplete for your shell
2. Add the aliases from section 7
3. Practice using them:
   ```bash
   k get nodes
   kgp -n kube-system
   kga --all-namespaces
   ```

---

## ✅ Module 2 Checklist

- [ ] kubectl is installed and working
- [ ] Minikube OR kind cluster is running
- [ ] You can see nodes with `kubectl get nodes`
- [ ] You understand what kubeconfig is
- [ ] You can switch between contexts
- [ ] Autocomplete and aliases are set up

---

**Next → [Module 03: Core Objects — Pods & Containers](./03-pods-and-containers.md)**
