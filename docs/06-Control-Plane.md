# Chapter 06: Control Plane Initialization

> **Objective:** Initialize the Kubernetes control plane using kubeadm — this is the moment your cluster comes to life.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Initialize the cluster and verify control plane components |
| **Prerequisites** | Kubernetes tools installed from [Chapter 05](05-Kubernetes-Installation.md) |
| **Background Concepts** | Control plane components, etcd, PKI, pod network CIDR |
| **Architecture** | Complete control plane architecture |
| **Step-by-Step** | kubeadm init, kubeconfig setup, cluster verification |
| **Verification** | Node status, component pods, cluster info |
| **Common Mistakes** | Wrong CIDR, port conflicts, missing prerequisites |
| **Troubleshooting** | Init failures, certificate issues, timeout errors |
| **Best Practices** | Static IP, pod CIDR planning, backup certs |
| **Next Chapter** | Calico CNI Installation |

---

## 🎯 Objective

By the end of this chapter, you will:

1. ✅ Run **`kubeadm init`** to bootstrap the control plane
2. ✅ Understand **every component** that gets deployed
3. ✅ Set up **kubeconfig** for cluster access
4. ✅ Verify **all control plane pods** are running
5. ✅ Save the **join command** for adding worker nodes
6. ✅ Understand **what happened behind the scenes**

---

## 📝 Prerequisites

| Requirement | Reference | Status |
|-------------|-----------|--------|
| EC2 instance with static private IP | [Chapter 03](03-EC2-Setup.md) | ✅ |
| ContainerD installed and configured | [Chapter 04](04-Containerd.md) | ✅ |
| kubeadm, kubelet, kubectl installed | [Chapter 05](05-Kubernetes-Installation.md) | ✅ |
| System preparation (swap off, modules) | [Chapter 03 — Step 8](03-EC2-Setup.md#step-8-system-preparation-run-on-all-nodes) | ✅ |
| Security group allows port 6443 | [Chapter 02 — Step 5](02-AWS-Architecture.md#step-5-create-security-groups) | ✅ |

---

## 🧠 Background Concepts

### What Happens During `kubeadm init`?

```mermaid
sequenceDiagram
    participant A as kubeadm
    participant B as Certificates
    participant C as etcd
    participant D as kube-apiserver
    participant E as kube-controller-manager
    participant F as kube-scheduler
    participant G as Kubernetes Client
    
    A->>B: Generate CA + certificates
    Note over B: apiserver.crt, apiserver-kubelet-client.crt,<br/>ca.crt, front-proxy-ca.crt, sa.key/pair
    
    A->>C: Start etcd (local pod)
    Note over C: Key-value store on port 2379
    
    A->>D: Start kube-apiserver (static pod)
    Note over D: REST API on port 6443<br/>All cluster communication
    
    A->>E: Start kube-controller-manager (static pod)
    Note over E: Watches desired vs actual state
    
    A->>F: Start kube-scheduler (static pod)
    Note over F: Assigns pods to nodes
    
    A->>G: Generate admin kubeconfig
    Note over G: /etc/kubernetes/admin.conf
    
    A->>G: Generate join tokens
    Note over G: kubeadm token create
    
    G-->>A: Ready! Cluster initialized
```

### Control Plane Components

```mermaid
graph TB
    subgraph "Control Plane Node"
        subgraph "Static Pods (kube-system)"
            API[kube-apiserver<br/>:6443]
            CM[kube-controller-manager<br/>:10257]
            SCH[kube-scheduler<br/>:10259]
            ETCD[etcd<br/>:2379]
        end
        
        KUBELET[kubelet<br/>:10250]
        PROXY[kube-proxy<br/>DaemonSet]
        
        API -->|Store & Watch| ETCD
        CM -->|Watch| API
        SCH -->|Watch| API
        API -->|Register| KUBELET
    end
    
    subgraph "External Access"
        USER[kubectl]
        WEB[Web Dashboard]
    end
    
    USER -->|6443| API
    WEB -->|6443| API
    
    style API fill:#326CE5,color:white
    style CM fill:#326CE5,color:white
    style SCH fill:#326CE5,color:white
    style ETCD fill:#FF9900,color:white
```

### Component Roles

| Component | Function | Port | Protocol | Data Store |
|-----------|----------|------|----------|------------|
| **kube-apiserver** | Central API — all communication goes through it | 6443 | HTTPS (REST) | etcd |
| **etcd** | Distributed key-value store — cluster state | 2379-2380 | gRPC | Local storage |
| **kube-controller-manager** | Watches desired vs actual state, reconciles | 10257 | HTTPS | API Server |
| **kube-scheduler** | Assigns pods to nodes based on resources | 10259 | HTTPS | API Server |

### What is a Static Pod?

Static pods are **pods managed directly by kubelet**, not through the API server. kubeadm creates manifest files in `/etc/kubernetes/manifests/` that kubelet watches and automatically starts.

```bash
# Static pod manifests are here
ls /etc/kubernetes/manifests/
# Expected:
# etcd.yaml
# kube-apiserver.yaml
# kube-controller-manager.yaml
# kube-scheduler.yaml
```

> 💡 **Note:** If you modify a static pod manifest, kubelet automatically restarts the pod with new config. This is how control plane components are managed.

### Understanding `--pod-network-cidr`

The `--pod-network-cidr` flag defines the IP range for pod IPs:

| CIDR | IP Range | Pods Supported | Notes |
|------|----------|----------------|-------|
| `10.244.0.0/16` | 10.244.0.0 — 10.244.255.255 | ~65,000 | Default for Flannel |
| `10.32.0.0/12` | 10.32.0.0 — 10.47.255.255 | ~1M | Common for Calico |
| `192.168.0.0/16` | 192.168.0.0 — 192.168.255.255 | ~65,000 | Alternative |

> ⚠️ **Critical:** The pod CIDR must **not overlap** with your VPC CIDR (10.0.0.0/16). We use `10.244.0.0/16` because it's in the private range and won't conflict.

---

## 🏗 Architecture Diagram

### Full Control Plane Layout

```mermaid
graph TB
    subgraph "EC2 Instance (k8s-master)"
        subgraph "OS Layer"
            OS[Ubuntu 22.04]
            CTD[ContainerD]
            KUBELET[kubelet]
        end
        
        subgraph "Static Pods"
            MANIFESTS[/etc/kubernetes/manifests/]
            MANIFESTS --> ETCD_POD[etcd]
            MANIFESTS --> API_POD[kube-apiserver]
            MANIFESTS --> CM_POD[kube-controller-manager]
            MANIFESTS --> SCH_POD[kube-scheduler]
        end
        
        subgraph "Kubernetes Config"
            ADMIN_CONF[admin.conf]
            KUBELET_CONF[kubelet.conf]
            CERTS[Certificates]
            SERVICE_ACCT[Service Account Keys]
        end
    end
    
    subgraph "Network"
        PUBLIC_IP[Public IP<br/>SSH:22, API:6443]
        PRIVATE_IP[Private IP<br/>10.0.1.10]
    end
    
    PUBLIC_IP --> API_POD
    PRIVATE_IP --> API_POD
    KUBELET --> MANIFESTS
    OS --> CTD
    CTD --> KUBELET
    
    style API_POD fill:#326CE5,color:white
    style ETCD_POD fill:#FF9900,color:white
    style CERTS fill:#4CAF50,color:white
```

### Certificate Architecture

```mermaid
graph LR
    subgraph "PKI Infrastructure"
        CA[CA Certificate<br/>ca.crt]
        
        API_CERT[API Server<br/>apiserver.crt]
        KUBELET_CERT[API Server → Kubelet<br/>apiserver-kubelet-client.crt]
        SA_KEY[Service Account<br/>sa.key / sa.pub]
        FP_CA[Front Proxy CA<br/>front-proxy-ca.crt]
        FP_CLIENT[Front Proxy Client<br/>front-proxy-client.crt]
        
        CA --> API_CERT
        CA --> KUBELET_CERT
        CA --> SA_KEY
        CA --> FP_CA
        FP_CA --> FP_CLIENT
    end
    
    style CA fill:#4CAF50,color:white
    style API_CERT fill:#326CE5,color:white
```

---

## 📝 Step-by-Step Guide

### Step 1: Verify Prerequisites on Master

```bash
# SSH into master
ssh k8s-master

# Verify containerd is running
sudo systemctl status containerd --no-pager | head -3

# Verify swap is off
free -h | grep Swap
# Swap:            0B          0B          0B

# Verify required ports are available
sudo ss -tlnp | grep -E "6443|2379|2380|10250|10257|10259"
# Should show NO output (ports should be free)

# Check kubelet status (will be restarting - that's OK)
sudo systemctl status kubelet --no-pager | head -3

# Note the private IP
ip addr show | grep "10.0.1.10"
```

### Step 2: Initialize the Cluster

```bash
# Initialize the control plane
sudo kubeadm init \
    --pod-network-cidr=10.244.0.0/16 \
    --apiserver-advertise-address=10.0.1.10

# Expected output (last lines):
# Your Kubernetes control-plane has been initialized successfully!
#
# To start using your cluster, you need to run the following as a regular user:
#
#   mkdir -p $HOME/.kube
#   sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
#   sudo chown $(id -u):$(id -g) $HOME/.kube/config
#
# You can now join any number of worker nodes by running the following on each as root:
# 
# kubeadm join 10.0.1.10:6443 --token abcdef.1234567890abcdef \
#         --discovery-token-ca-cert-hash sha256:1234567890abcdef...
```

**Command Parameter Breakdown:**

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `kubeadm init` | — | Bootstrap the control plane |
| `--pod-network-cidr` | `10.244.0.0/16` | IP range for pods (must not overlap VPC) |
| `--apiserver-advertise-address` | `10.0.1.10` | IP address other nodes use to reach API |

> ⚠️ **Critical:** The `--apiserver-advertise-address` must be the **private IP** of your master node. Using the public IP will cause connectivity issues because AWS doesn't route public-to-public within the same instance.

### Step 3: Understanding the kubeadm init Output

Let's examine what each part of the output means:

```mermaid
graph TB
    subgraph "kubeadm init Phases"
        P1[1. Preflight Checks<br/>Verify system meets requirements]
        P2[2. Certificate Generation<br/>CA, server, client certs]
        P3[3. Kubeconfig Generation<br/>Admin, kubelet, controller-manager, scheduler]
        P4[4. Static Pod Manifests<br/>etcd, api-server, controller-manager, scheduler]
        P5[5. Control Plane Pods<br/>Deploy manifests as static pods]
        P6[6. Bootstrap Tokens<br/>Create join token]
        P7[7. Add-ons<br/>CoreDNS, kube-proxy]
        
        P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P7
    end
    
    style P7 fill:#4CAF50,color:white
```

Each phase can be run independently:
```bash
# Run specific phases
sudo kubeadm init phase certs all
sudo kubeadm init phase kubeconfig admin
sudo kubeadm init phase control-plane all
```

> 💡 **Pro Tip:** Understanding phases helps during troubleshooting. If init fails at phase 5, you know certificates and configs are fine — the issue is with pod startup.

### Step 4: Set Up kubeconfig

```bash
# Run these commands as your regular user (not sudo)

# Create .kube directory
mkdir -p $HOME/.kube

# Copy the admin configuration
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

# Change ownership to your user
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Verify the config
kubectl config view

# Expected:
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: DATA+OMITTED
    server: https://10.0.1.10:6443
  name: kubernetes
contexts:
- context:
    cluster: kubernetes
    user: kubernetes-admin
  name: kubernetes-admin@kubernetes
current-context: kubernetes-admin@kubernetes
kind: Config
...
```

**What's in kubeconfig?**
| Field | Value | Purpose |
|-------|-------|---------|
| `server` | `https://10.0.1.10:6443` | API server endpoint |
| `certificate-authority-data` | CA cert (base64) | Verify server identity |
| `client-certificate-data` | Client cert (base64) | Authentication |
| `client-key-data` | Client key (base64) | Authentication |

### Step 5: Verify the Cluster

```bash
# Check node status
kubectl get nodes

# Expected:
# NAME         STATUS     ROLES           AGE     VERSION
# k8s-master   NotReady   control-plane   1m      v1.28.3

# Note: STATUS is "NotReady" — this is expected until we install a CNI plugin

# Check all pods in kube-system
kubectl get pods -n kube-system

# Expected:
# NAME                                       READY   STATUS    RESTARTS   AGE
# coredns-5dd5756b68-7h8ng                   0/1     Pending   0          1m
# coredns-5dd5756b68-9k2rn                   0/1     Pending   0          1m
# etcd-k8s-master                            1/1     Running   0          1m
# kube-apiserver-k8s-master                  1/1     Running   0          1m
# kube-controller-manager-k8s-master         1/1     Running   0          1m
# kube-proxy-8v7xm                           1/1     Running   0          1m
# kube-scheduler-k8s-master                  1/1     Running   0          1m

# Note: CoreDNS pods are Pending — this is normal without CNI

# Check control plane health
kubectl get componentstatuses
# Warning: componentstatuses is deprecated, but still works
# Expected:
# NAME                 STATUS    MESSAGE   ERROR
# controller-manager   Healthy   ok        
# scheduler            Healthy   ok        
# etcd-0               Healthy   ok        

# Check cluster info
kubectl cluster-info

# Expected:
# Kubernetes control plane is running at https://10.0.1.10:6443
# CoreDNS is running at https://10.0.1.10:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
```

### Step 6: Check CoreDNS Status (Expected to be Pending)

```bash
# Why are CoreDNS pods Pending?
kubectl describe pod -n kube-system coredns-5dd5756b68-7h8ng

# The describe output will show:
# Events:
#   Type     Reason            Age   From               Message
#   ----     ------            ----  ----               -------
#   Warning  FailedScheduling  1m    default-scheduler  0/1 nodes are available: 1 node(s) had untolerated taint "node.kubernetes.io/not-ready". preemption: 0/1 nodes available: 1 node(s) had untolerated taint.

# This means: CoreDNS can't run because no nodes are ready
# Why no ready nodes? Because we haven't installed a CNI plugin yet!
```

> 💡 **Understanding:** The master node has a **taint** `node-role.kubernetes.io/control-plane:NoSchedule` that prevents regular pods from scheduling. CoreDNS is an add-on that needs to run, but it requires the node to be ready. The node is NotReady because there's no CNI. We'll fix this in Chapter 07.

### Step 7: Save the Join Command

```bash
# Save the join command from kubeadm output
# Copy this EXACTLY as shown in your output:
# kubeadm join 10.0.1.10:6443 --token abcdef.1234567890abcdef \
#         --discovery-token-ca-cert-hash sha256:1234567890abcdef...

# Save to a file on your local machine
echo 'kubeadm join 10.0.1.10:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>' > ~/k8s-join-command.txt

# Or generate a new join command later (if token expires)
kubeadm token create --print-join-command
```

> ⚠️ **Token Expiry:** The token from `kubeadm init` expires after **24 hours**. If you need to join worker nodes after that, generate a new one.

### Step 8: View Static Pod Manifests

```bash
# The control plane components are running as static pods
ls -la /etc/kubernetes/manifests/

# Expected:
# -rw------- 1 root root 2900 Jan 15 10:30 etcd.yaml
# -rw------- 1 root root 4000 Jan 15 10:30 kube-apiserver.yaml
# -rw------- 1 root root 3500 Jan 15 10:30 kube-controller-manager.yaml
# -rw------- 1 root root 1500 Jan 15 10:30 kube-scheduler.yaml

# View the API server manifest (to understand its configuration)
sudo cat /etc/kubernetes/manifests/kube-apiserver.yaml
```

### Step 9: Explore Certificate Files

```bash
# All certificate files
ls -la /etc/kubernetes/pki/

# Expected:
# apiserver.crt                  # API server certificate
# apiserver.key                  # API server key
# apiserver-kubelet-client.crt   # Kubelet client certificate
# apiserver-kubelet-client.key   # Kubelet client key
# ca.crt                         # CA certificate (trust anchor)
# ca.key                         # CA key (keep SAFE)
# front-proxy-ca.crt             # Front proxy CA
# front-proxy-ca.key
# front-proxy-client.crt         # Front proxy client cert
# front-proxy-client.key
# sa.key                         # Service account signing key
# sa.pub                         # Service account verification key

# Check certificate expiry
sudo kubeadm certs check-expiration

# Expected:
# CERTIFICATE                EXPIRES                  RESIDUAL TIME   EXTRA
# admin.conf                 Jan 14, 2025 10:30 UTC   364d
# apiserver                  Jan 14, 2025 10:30 UTC   364d
# apiserver-kubelet-client   Jan 14, 2025 10:30 UTC   364d
# ...
```

---

## ✅ Verification Checklist

| # | Check | Command | Expected | Status |
|---|-------|---------|----------|--------|
| 1 | **Node exists** | `kubectl get nodes` | `k8s-master` listed | ⬜ |
| 2 | **API server** | `kubectl get --raw=/healthz` | `ok` | ⬜ |
| 3 | **etcd running** | `kubectl get pods -n kube-system \| grep etcd` | `Running` | ⬜ |
| 4 | **API server pod** | `kubectl get pods -n kube-system \| grep apiserver` | `Running` | ⬜ |
| 5 | **Controller manager** | `kubectl get pods -n kube-system \| grep controller` | `Running` | ⬜ |
| 6 | **Scheduler** | `kubectl get pods -n kube-system \| grep scheduler` | `Running` | ⬜ |
| 7 | **Components healthy** | `kubectl get componentstatuses` | All `Healthy` | ⬜ |
| 8 | **Static manifests** | `ls /etc/kubernetes/manifests/` | 4 YAML files | ⬜ |
| 9 | **kubeconfig works** | `kubectl config view` | Cluster + context | ⬜ |
| 10 | **Certificates valid** | `sudo kubeadm certs check-expiration` | All valid | ⬜ |

---

## ❌ Common Mistakes

| Mistake | Symptom | Solution |
|---------|---------|----------|
| **Wrong advertise address** | Nodes can't connect to API | Use **private IP**, not public IP |
| **CIDR overlaps VPC** | Pod networking issues | Use `10.244.0.0/16` (doesn't overlap `10.0.0.0/16`) |
| **Swap not disabled** | kubelet fails with "swap is on" | `sudo swapoff -a` and comment out `/etc/fstab` |
| **Not running as root** | Init fails with permission errors | Use `sudo kubeadm init` |
| **Wrong kubeconfig permissions** | kubectl shows connection refused | Copy admin.conf as shown in Step 4 |
| **Port already in use** | Static pod fails to start | Check with `sudo ss -tlnp \| grep 6443` |
| **Containerd not running** | kubelet can't start containers | Check `sudo systemctl status containerd` |

---

## 🔧 Troubleshooting

### Issue: kubeadm init Fails at Preflight Checks

**Symptom:**
```
[preflight] Running pre-flight checks
error execution phase preflight: [preflight] Some fatal errors occurred:
    [ERROR Port-6443]: Port 6443 is in use
```

**Root Cause:** Another process is using port 6443.

**Resolution:**
```bash
# Find what's using the port
sudo ss -tlnp | grep 6443

# Kill the process or stop the service
sudo systemctl stop <service-name>

# Try init again
```

### Issue: kubeadm init Hangs or Times Out

**Symptom:**
```
[wait-control-plane] Waiting for the kubelet to boot...
```

**Root Cause:** ContainerD not running, or kubelet can't start.

**Resolution:**
```bash
# In another terminal (SSH session)
sudo systemctl status containerd
sudo journalctl -u kubelet -f --no-pager

# Common fix:
sudo systemctl restart containerd
sudo systemctl restart kubelet
```

### Issue: API Server Pod in CrashLoopBackOff

**Symptom:**
```bash
kubectl get pods -n kube-system
# kube-apiserver-k8s-master   0/1   CrashLoopBackOff
```

**Diagnosis:**
```bash
# Check API server logs
sudo crictl logs $(sudo crictl ps --name kube-apiserver -q)

# Common issues:
# 1. Certificate mismatch — check certs in /etc/kubernetes/pki/
# 2. etcd not reachable — check etcd pod status
# 3. Resource constraints — t2.micro has only 1GB RAM
```

### Issue: Node Stays in NotReady State After Init

**Symptom:**
```bash
kubectl get nodes
# NAME         STATUS     ROLES
# k8s-master   NotReady   control-plane
```

**Root Cause:** No CNI plugin installed (this is **expected** before Chapter 07).

**Resolution:**
```bash
# Verify this is the issue
kubectl describe node k8s-master | grep -A5 Conditions

# If you see "node.kubernetes.io/network-unavailable"
# Proceed to Chapter 07 to install Calico
```

### Issue: Can't Run kubectl Commands

**Symptom:**
```bash
kubectl get nodes
# The connection to the server localhost:8080 was refused
```

**Root Cause:** kubeconfig not set up correctly.

**Resolution:**
```bash
# Set kubeconfig explicitly
export KUBECONFIG=/etc/kubernetes/admin.conf
kubectl get nodes

# Or copy config as shown in Step 4
```

---

## ✅ Best Practices

| Practice | Implementation | Why |
|----------|---------------|-----|
| **Static private IP** | `--apiserver-advertise-address=<private-ip>` | Prevents cluster breakage if instance restarts |
| **Pod CIDR planning** | Use range outside VPC CIDR | Avoid routing conflicts |
| **Backup certificates** | Copy `/etc/kubernetes/pki/` | Required for disaster recovery |
| **Save join command** | Store token and hash | Worker nodes need it to join |
| **Check cert expiry** | `kubeadm certs check-expiration` | Renew before they expire (1 year) |
| **Resource monitoring** | Watch system resources | t2.micro has limited memory |
| **Multi-AZ control plane** | Not in this guide | Production requirement |

---

## 📝 FAQ

**Q: Why is the node NotReady after init?**
A: The node is NotReady because there's no Container Network Interface (CNI) plugin installed. The CNI provides pod networking. We'll install Calico in the next chapter.

**Q: Why do CoreDNS pods stay Pending?**
A: CoreDNS pods are Pending because the node has a taint `node.kubernetes.io/not-ready`. They'll automatically start when CNI is installed and the node becomes Ready.

**Q: What happens if I use a public IP for `--apiserver-advertise-address`?**
A: AWS doesn't route traffic from a public IP to the same instance internally. Worker nodes (on private IPs) won't reach the API server. Always use the private IP.

**Q: Can I change the pod network CIDR after initialization?**
A: No, changing it after init requires reinitializing the cluster. Choose wisely the first time.

**Q: How often do Kubernetes certificates expire?**
A: Default is **1 year**. You can set `--certificate-ttl` in kubeadm init (e.g., `--certificate-ttl=87600h` for 10 years for learning).

---

## 🎯 Interview Questions

**Q1: Explain what happens during `kubeadm init` step by step.**

<details>
<summary>Click for Answer</summary>

1. **Preflight checks**: Verify system meets requirements (swap off, ports free, container runtime running)
2. **Certificate generation**: Create CA, server, and client certificates for secure communication
3. **Kubeconfig generation**: Create configuration files for admin, kubelet, and control plane components
4. **Static pod manifests**: Generate YAML manifests for etcd, API server, controller manager, scheduler
5. **Control plane startup**: kubelet watches manifests directory and starts static pods
6. **Bootstrap token**: Create join token for worker nodes (24-hour expiry)
7. **Add-ons**: Deploy CoreDNS and kube-proxy as regular pods
</details>

**Q2: What is the difference between static pods and regular pods?**

<details>
<summary>Click for Answer</summary>

| Feature | Static Pod | Regular Pod |
|---------|------------|-------------|
| **Managed by** | kubelet (watching manifest files) | API server + controller manager |
| **Manifest location** | `/etc/kubernetes/manifests/` | etcd (via API) |
| **Self-healing** | kubelet restarts if process dies | ReplicaSet/Deployment controller |
| **Use case** | Control plane components | Application workloads |
| **API server needed** | No (kubelet creates directly) | Yes |

Static pods are used for critical system components that must start before the API server is available.
</details>

**Q3: How does the API server authenticate and authorize requests?**

<details>
<summary>Click for Answer</summary>

**Authentication** (who you are):
- TLS client certificates (most common for components)
- Bearer tokens (service accounts)
- Basic auth (username/password — deprecated)
- OpenID Connect (OIDC) for external identity providers

**Authorization** (what you can do):
- RBAC (Role-Based Access Control) — most common
- ABAC (Attribute-Based Access Control)
- Node authorization — for kubelet
- Webhook — external authorization

The request flow is: Client → TLS → Authentication → Authorization → Admission Controllers → etcd
</details>

**Q4: What is etcd and why is it critical to Kubernetes?**

<details>
<summary>Click for Answer</summary>

etcd is a distributed, consistent key-value store that serves as Kubernetes' **source of truth**. It stores:
- All cluster state (nodes, pods, configmaps, secrets)
- Cluster configuration
- Resource specifications and status

If etcd is lost, the cluster loses its state. etcd requires:
- Regular backups (snapshot via `etcdctl`)
- Quorum (majority of nodes must be healthy)
- Low latency (disk IOPS matter — use SSDs)
- Secure access (TLS encryption)
</details>

**Q5: What are taints and tolerations? Why does the control plane have a taint?**

<details>
<summary>Click for Answer</summary>

**Taints** are node properties that repel pods that don't have matching **tolerations**.

The control plane node has a default taint:
```
node-role.kubernetes.io/control-plane:NoSchedule
```

This prevents regular application pods from scheduling on the control plane, ensuring:
- Application workloads run on worker nodes
- Control plane resources are reserved for system components
- Better resource isolation

CoreDNS and other system add-ons have tolerations that allow them to run on the control plane node (until worker nodes join).
</details>

---

## 📚 Summary

In this chapter, you've brought your Kubernetes cluster to life:

| Task | Details | Status |
|------|---------|--------|
| **kubeadm init** | Control plane initialized successfully | ✅ |
| **Certificates** | PKI infrastructure created | ✅ |
| **Static pods** | etcd, API server, controller manager, scheduler running | ✅ |
| **kubeconfig** | Admin config set up for cluster access | ✅ |
| **Components healthy** | All control plane components verified | ✅ |
| **Join command saved** | Ready for worker nodes | ✅ |

**Current Status:** Control plane is running but node is **NotReady** — this is expected and will be resolved in the next chapter when we install the CNI plugin.

**What we have running:**
- ✅ kube-apiserver — REST API
- ✅ etcd — Key-value store
- ✅ kube-controller-manager — State reconciliation
- ✅ kube-scheduler — Pod placement
- ✅ kube-proxy — Network proxy
- ❌ CoreDNS — DNS (Pending, needs CNI)
- ❌ Node Ready — (Needs CNI)

---

## ➡️ Next Chapter

**[07 — Calico](07-Calico.md)**: Install Calico as the Container Network Interface (CNI) plugin to enable pod networking and make the node Ready.

---

## 🔗 Cross-References

- [Chapter 05: Kubernetes Installation](05-Kubernetes-Installation.md) — Preceding installation
- [Chapter 07: Calico](07-Calico.md) — Next step: CNI installation
- [Chapter 08: Worker Node](08-Worker-Node.md) — Joining worker nodes
- [Command Reference: Master Node](../commands/master.md#5--control-plane-initialization)
- [Troubleshooting Guide](12-Troubleshooting.md)

