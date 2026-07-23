# Chapter 08: Worker Node Joining

> **Objective:** Join worker nodes to the Kubernetes cluster, verify multi-node functionality, and understand the node join process.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Add worker nodes to the cluster |
| **Prerequisites** | Control plane initialized, Calico installed ([Chapters 06-07](06-Control-Plane.md)) |
| **Background Concepts** | Node registration, TLS bootstrapping, token lifecycle |
| **Architecture** | Multi-node cluster topology |
| **Step-by-Step** | Run join command on workers, verify, label nodes |
| **Verification** | Multi-node cluster, pod distribution |
| **Common Mistakes** | Expired token, wrong IP, firewall issues |
| **Troubleshooting** | Join failures, TLS errors, token issues |
| **Best Practices** | Node naming, labels, taints |
| **Next Chapter** | Deploying Applications |

---

## 🎯 Objective

By the end of this chapter, you will:

1. ✅ Join **worker nodes** to the Kubernetes cluster
2. ✅ Verify **multi-node cluster** functionality
3. ✅ Understand **TLS bootstrapping** process
4. ✅ Manage **node tokens** (create, list, expire)
5. ✅ Label nodes for **workload placement**
6. ✅ Test **cross-node pod scheduling**

---

## 📝 Prerequisites

| Requirement | Reference | Status |
|-------------|-----------|--------|
| Control plane Ready | [Chapter 06](06-Control-Plane.md) | ✅ |
| Calico installed | [Chapter 07](07-Calico.md) | ✅ |
| Worker EC2 instances prepared | [Chapter 03 — Step 3](03-EC2-Setup.md#step-3-launch-worker-node-1) | ✅ |
| ContainerD + K8s tools on workers | [Chapters 04-05](04-Containerd.md) | ✅ |

---

## 🧠 Background Concepts

### The Node Join Process

```mermaid
sequenceDiagram
    participant A as Worker kubelet
    participant B as API Server
    participant C as Controller Manager
    participant D as Calico
    participant E as etcd
    
    A->>B: kubeadm join (with token)
    Note over A,B: Authenticate with token
    
    B->>B: Verify token & CA hash
    B-->>A: TLS bootstrap certificate
    
    A->>B: Register node (CSR)
    B->>C: Approve CSR
    C-->>A: Node certificate
    
    A->>B: Send node info
    B->>E: Store node object
    E-->>B: Node stored
    
    B-->>A: Node registered
    Note over A: Node registered, but NotReady
    
    D->>A: Calico DaemonSet scheduled
    D->>D: Configure networking
    D-->>B: Network configured
    
    B->>B: Update node status
    B-->>A: Node Ready 🎉
```

### TLS Bootstrapping Explained

When a worker node joins, it doesn't have a certificate initially. The process:

```mermaid
graph TB
    subgraph "TLS Bootstrapping"
        STEP1[Worker has bootstrap token<br/>Limited permission]
        STEP2[Worker requests certificate<br/>via CSR]
        STEP3[Controller Manager<br/>approves CSR]
        STEP4[Worker receives<br/>node certificate]
        STEP5[Worker authenticates<br/>as a real node]
        
        STEP1 --> STEP2 --> STEP3 --> STEP4 --> STEP5
    end
    
    style STEP1 fill:#FF9900,color:white
    style STEP5 fill:#4CAF50,color:white
```

### Token Types and Lifecycle

| Token Type | Created By | Default TTL | Purpose |
|------------|------------|-------------|---------|
| **Bootstrap Token** | `kubeadm init` | 24 hours | Initial node join |
| **New Token** | `kubeadm token create` | 24 hours | After original expires |
| **Permanent Token** | `kubeadm token create --ttl=0` | Never expires | Automation (less secure) |

> ⚠️ **Security:** Default 24-hour token expiry is a security feature. In production, rotate tokens regularly.

### What Happens on the Worker After Join

```mermaid
graph LR
    subgraph "Worker Node After Join"
        KUBELET[kubelet]
        PROXY[kube-proxy<br/>DaemonSet pod]
        CALICO[calico-node<br/>DaemonSet pod]
        
        KUBELET --> REGISTER[Registered with API]
        KUBELET --> CONFIG[Got kubelet-config]
        KUBELET --> TOKEN[Stored bootstrap token]
        KUBELET --> CERT[Got node certificate]
        
        PROXY --> IPTABLES[iptables rules for Services]
        CALICO --> NET[Pod networking configured]
    end
    
    style KUBELET fill:#326CE5,color:white
    style PROXY fill:#FF9900,color:white
    style CALICO fill:#2962FF,color:white
    style REGISTER fill:#4CAF50,color:white
    style NET fill:#4CAF50,color:white
```

---

## 🏗 Architecture Diagram

### Multi-Node Cluster

```mermaid
graph TB
    subgraph "Kubernetes Cluster"
        subgraph "Control Plane (k8s-master)"
            API[API Server<br/>10.0.1.10:6443]
            CM[Controller<br/>Manager]
            SCH[Scheduler]
            ETCD[etcd]
        end
        
        subgraph "Worker 1 (k8s-worker-1)"
            K1[kubelet]
            P1[Pods]
            PROXY1[kube-proxy]
            CALICO1[calico-node]
        end
        
        subgraph "Worker 2 (k8s-worker-2)"
            K2[kubelet]
            P2[Pods]
            PROXY2[kube-proxy]
            CALICO2[calico-node]
        end
        
        API -->|Register| K1
        API -->|Register| K2
        SCH -->|Schedule pods| K1
        SCH -->|Schedule pods| K2
        CM -->|Monitor| K1
        CM -->|Monitor| K2
        
        CALICO1 -->|BGP| CALICO2
    end
    
    style API fill:#326CE5,color:white
    style K1 fill:#4CAF50,color:white
    style K2 fill:#4CAF50,color:white
```

---

## 📝 Step-by-Step Guide

### Step 1: Verify Master Node is Ready

```bash
# SSH into master and check status
ssh k8s-master

kubectl get nodes
# Expected:
# NAME         STATUS   ROLES           AGE   VERSION
# k8s-master   Ready    control-plane   10m   v1.28.3

kubectl get pods -n kube-system -o wide
# Verify CoreDNS is Running
```

### Step 2: Get the Join Token

If the token from `kubeadm init` is still valid (within 24 hours), use it. Otherwise create a new one:

```bash
# List existing tokens
sudo kubeadm token list

# Expected:
# TOKEN                     TTL         EXPIRES                     USAGES                   DESCRIPTION
# abcdef.1234567890abcdef   23h         2024-01-16T10:30:45Z        authentication,signing   The default bootstrap token generated by 'kubeadm init'.

# If no token exists or expired, create a new one
sudo kubeadm token create

# Get the full join command (including CA hash)
sudo kubeadm token create --print-join-command

# Expected:
# kubeadm join 10.0.1.10:6443 --token abcdef.1234567890abcdef --discovery-token-ca-cert-hash sha256:1234567890abcdef...

# Copy this entire command
```

**Token Management Commands:**

```bash
# Create token with specific TTL
sudo kubeadm token create --ttl 2h

# Create permanent token (for automation)
sudo kubeadm token create --ttl 0

# Get CA hash without creating token
openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt | \
    openssl rsa -pubin -outform der 2>/dev/null | \
    openssl dgst -sha256 -hex | sed 's/^.* //'
```

> 💡 **Note:** The `--print-join-command` flag is the easiest way — it gives you the exact command to run on workers.

### Step 3: Join Worker Node 1

```bash
# SSH into worker 1
ssh k8s-worker-1

# Verify prerequisites
sudo systemctl status containerd --no-pager | head -3
# ● containerd.service - containerd container runtime
#      Active: active (running)

# Verify swap is off
free -h | grep Swap
# Swap:            0B          0B          0B

# Run the join command (replace with your actual command)
sudo kubeadm join 10.0.1.10:6443 --token abcdef.1234567890abcdef \
    --discovery-token-ca-cert-hash sha256:1234567890abcdef...

# Expected output:
# [preflight] Running pre-flight checks
# [preflight] Reading configuration from the cluster...
# [preflight] FYI: You can look at this config file with 'kubectl -n kube-system get cm kubeadm-config -o yaml'
# [kubelet-start] Writing kubelet configuration to file "/var/lib/kubelet/config.yaml"
# [kubelet-start] Starting the kubelet
# [tls-bootstrap] Waiting for the kubelet to perform the TLS Bootstrap...
# [patchnode] Uploading the CRI Socket information "/var/run/containerd/containerd.sock" to the node API
# 
# This node has joined the cluster:
# * Certificate signing request was sent to apiserver and a response was received.
# * The kubelet was informed of the new secure connection details.
# 
# Run 'kubectl get nodes' on the control-plane to see this node join the cluster.
```

### Step 4: Join Worker Node 2

```bash
# SSH into worker 2
ssh k8s-worker-2

# Same prerequisites check
sudo systemctl status containerd --no-pager | head -3

# Run the join command
sudo kubeadm join 10.0.1.10:6443 --token abcdef.1234567890abcdef \
    --discovery-token-ca-cert-hash sha256:1234567890abcdef...
```

### Step 5: Verify Nodes on Master

```bash
# Back on master
ssh k8s-master

# Watch nodes become Ready
kubectl get nodes --watch

# Expected progression:
# NAME           STATUS     ROLES           AGE     VERSION
# k8s-master     Ready      control-plane   15m     v1.28.3
# k8s-worker-1   NotReady   <none>          10s     v1.28.3   ← Just joined
# k8s-worker-2   NotReady   <none>          5s      v1.28.3   ← Just joined
# k8s-worker-1   Ready      <none>          30s     v1.28.3   ← Calico configured
# k8s-worker-2   Ready      <none>          25s     v1.28.3   ← Calico configured

# Press Ctrl+C

# Show detailed node info
kubectl get nodes -o wide

# Expected:
# NAME           STATUS   ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP
# k8s-master     Ready    control-plane   15m   v1.28.3   10.0.1.10     <none>
# k8s-worker-1   Ready    <none>          1m    v1.28.3   10.0.2.10     <none>
# k8s-worker-2   Ready    <none>          1m    v1.28.3   10.0.2.11     <none>
```

### Step 6: Verify Pods on Worker Nodes

```bash
# Check all pods across the cluster
kubectl get pods -n kube-system -o wide
kubectl get pods -n calico-system -o wide

# Expected: Calico and kube-proxy pods on ALL nodes
# NAME                                       READY   STATUS    RESTARTS   AGE   IP             NODE
# calico-node-xxxxx                          1/1     Running   0          2m    10.0.1.10      k8s-master
# calico-node-yyyyy                          1/1     Running   0          1m    10.0.2.10      k8s-worker-1
# calico-node-zzzzz                          1/1     Running   0          1m    10.0.2.11      k8s-worker-2
# kube-proxy-xxxxx                           1/1     Running   0          2m    10.0.1.10      k8s-master
# kube-proxy-yyyyy                           1/1     Running   0          1m    10.0.2.10      k8s-worker-1
# kube-proxy-zzzzz                           1/1     Running   0          1m    10.0.2.11      k8s-worker-2
```

### Step 7: Label Worker Nodes

```bash
# Label workers for workload organization
kubectl label node k8s-worker-1 node-role.kubernetes.io/worker=worker
kubectl label node k8s-worker-2 node-role.kubernetes.io/worker=worker

# Also add functional labels
kubectl label node k8s-worker-1 topology.kubernetes.io/zone=us-east-1a
kubectl label node k8s-worker-2 topology.kubernetes.io/zone=us-east-1b

# Verify labels
kubectl get nodes --show-labels
```

### Step 8: Describe a Worker Node

```bash
# Detailed node information
kubectl describe node k8s-worker-1

# Key sections to look at:
# 
# Conditions:
#   Type                 Status  LastHeartbeatTime                 Reason
#   ----                 ------  -----------------                 ------
#   NetworkUnavailable   False   ...                               CalicoIsUp
#   Ready                True    ...                               KubeletReady
#
# Capacity:
#   cpu:                1
#   memory:             975812Ki
#   pods:               110
#
# Allocatable:
#   cpu:                1
#   memory:             975812Ki
#   pods:               110
#
# System Info:
#   Machine ID:                 ...
#   System UUID:                ...
#   Boot ID:                    ...
#   Kernel Version:             5.15.0-1053-aws
#   OS Image:                   Ubuntu 22.04.3 LTS
#   Operating System:           linux
#   Architecture:               amd64
#   Container Runtime Version:  containerd://1.6.21
#   Kubelet Version:            v1.28.3
```

### Step 9: Test Multi-Node Scheduling

```bash
# Create a deployment with 3 replicas
kubectl create deployment multi-node-test --image=nginx --replicas=3

# Wait for pods
kubectl get pods -o wide --watch

# Expected: pods spread across nodes
# NAME                                READY   STATUS    RESTARTS   AGE   IP              NODE
# multi-node-test-xxxxxxxxxx-yyyyy    1/1     Running   0          30s   10.244.1.195    k8s-master
# multi-node-test-xxxxxxxxxx-zzzzz    1/1     Running   0          30s   10.244.2.1      k8s-worker-1
# multi-node-test-xxxxxxxxxx-aaaaa    1/1     Running   0          30s   10.244.3.1      k8s-worker-2

# Note: Pods are distributed across all 3 nodes automatically!

# Clean up
kubectl delete deployment multi-node-test
```

---

## ✅ Verification Checklist

| # | Check | Command | Expected | Status |
|---|-------|---------|----------|--------|
| 1 | **3 nodes Ready** | `kubectl get nodes` | All `Ready` | ⬜ |
| 2 | **Calico on workers** | `kubectl get pods -n calico-system -o wide` | pod on each node | ⬜ |
| 3 | **kube-proxy on workers** | `kubectl get pods -n kube-system -o wide \| grep proxy` | pod on each node | ⬜ |
| 4 | **Node details** | `kubectl describe node k8s-worker-1` | Conditions: Ready | ⬜ |
| 5 | **Labels applied** | `kubectl get nodes --show-labels \| grep worker` | `worker` label exists | ⬜ |
| 6 | **Cross-node scheduling** | `kubectl run test --image=nginx --restart=Never ; kubectl get pod test -o wide` | Pod on any node | ⬜ |
| 7 | **Pod IP unique** | `kubectl get pod test -o wide` | IP in `10.244.x.x` | ⬜ |
| 8 | **ContainerD active** | `ssh k8s-worker-1 "sudo systemctl is-active containerd"` | `active` | ⬜ |

---

## ❌ Common Mistakes

| Mistake | Symptom | Solution |
|---------|---------|----------|
| **Token expired** | Join fails with authentication error | `sudo kubeadm token create --print-join-command` on master |
| **Wrong API server IP** | Connection timed out | Use private IP (`10.0.1.10`), not public IP |
| **Wrong CA hash** | TLS handshake error | Get correct hash from master |
| **Security group blocks** | Can't connect to port 6443 | Add rule allowing VPC CIDR on 6443 |
| **Hostname conflict** | Node with same name already exists | Delete old node, use different hostname |
| **Containerd not running** | kubelet can't start pods | `sudo systemctl restart containerd` |
| **kubelet not installed** | `kubeadm: command not found` | Install kubelet/kubeadm on workers first |

---

## 🔧 Troubleshooting

### Issue: Worker Node Join Fails

**Symptom:**
```bash
sudo kubeadm join ...
# error execution phase preflight: couldn't validate the identity of the API Server
# could not find a JWS signature in the cluster-info ConfigMap
```

**Root Cause:** Token expired or CA hash mismatch.

**Resolution:**
```bash
# On master, generate fresh join command
sudo kubeadm token create --print-join-command

# Copy the output and run on worker
```

### Issue: Node Stays NotReady After Join

**Symptom:**
```bash
kubectl get nodes
# k8s-worker-1   NotReady   <none>
```

**Diagnosis:**
```bash
# Check node conditions
kubectl describe node k8s-worker-1 | grep -A10 Conditions

# Check kubelet logs on worker
ssh k8s-worker-1 "sudo journalctl -u kubelet --no-pager -n 50 | tail"

# Check containerd status
ssh k8s-worker-1 "sudo systemctl status containerd"
```

**Resolution:**
```bash
# Restart kubelet on worker
ssh k8s-worker-1 "sudo systemctl restart kubelet"

# Check Calico pod status
kubectl get pods -n calico-system -o wide | grep worker-1

# If Calico pod is not running on worker, it may need time
# Check if Calico DaemonSet has the node
kubectl get daemonset -n calico-system calico-node
```

### Issue: Certificate Signing Request Not Approved

**Symptom:**
```bash
kubectl get csr
# csr-xxxxx   Pending
```

**Root Cause:** CSR not auto-approved (rare, but can happen).

**Resolution:**
```bash
# Manually approve the CSR
kubectl get csr
kubectl certificate approve csr-xxxxx
```

---

## ✅ Best Practices

| Practice | Implementation | Why |
|----------|---------------|-----|
| **Node naming** | Consistent hostname pattern | Easy identification |
| **Labels** | Role, zone, environment labels | Organize workloads |
| **Token rotation** | Regenerate before expiry | Security |
| **Resource limits** | Set node allocatable resources | Prevent resource exhaustion |
| **Regular health checks** | Monitor node conditions | Catch issues early |
| **Taints for isolation** | Add taints to dedicated nodes | Separate workloads |
| **Node maintenance** | `kubectl drain` before taking node down | Graceful pod migration |

---

## 📝 FAQ

**Q: Can a worker node join without a public IP?**
A: Yes, as long as the worker can reach the master's private IP. In AWS, instances in the same VPC can communicate via private IPs regardless of public IP assignment.

**Q: How many worker nodes can I add?**
A: Kubernetes supports up to 5,000 nodes per cluster. For learning purposes, 2-3 workers are sufficient.

**Q: What happens if a worker node goes offline?**
A: The API server marks the node as `NotReady` after a timeout (~40 seconds). Pods on that node are rescheduled to other nodes after `pod-eviction-timeout` (default 5 minutes).

**Q: Can I remove a worker node from the cluster?**
A: Yes: `kubectl drain <node> --ignore-daemonsets --delete-emptydir-data` then `kubectl delete node <node>`.

**Q: Do worker nodes need kubectl installed?**
A: They don't need it to function, but it's useful for debugging. kubelet is the only required component on workers.

---

## 🎯 Interview Questions

**Q1: Explain the TLS bootstrapping process when a worker node joins a cluster.**

<details>
<summary>Click for Answer</summary>

1. Worker runs `kubeadm join` with a bootstrap token (pre-shared secret)
2. Worker authenticates to API server using the token
3. API server returns cluster CA certificate
4. Worker creates a Certificate Signing Request (CSR) for its node certificate
5. Controller Manager auto-approves the CSR (if configured)
6. Worker receives signed certificate and kubelet configuration
7. Worker stores certificate locally (`/var/lib/kubelet/pki/`)
8. Worker now has a valid identity and can communicate securely with API server
</details>

**Q2: What is the difference between `kubectl cordon`, `drain`, and `delete node`?**

<details>
<summary>Click for Answer</summary>

| Command | Effect | Use Case |
|---------|--------|----------|
| `cordon` | Marks node as unschedulable (no new pods) | Maintenance preparation |
| `drain` | Evicts pods gracefully, then cordons | Taking node out of service |
| `delete node` | Removes node from cluster entirely | Permanent node removal |

**Flow:** `cordon` → `drain` → maintenance → `uncordon` (or → `delete node` for permanent removal)
</details>

**Q3: How does the scheduler decide which node to place a pod on?**

<details>
<summary>Click for Answer</summary>

The scheduler uses a two-phase process:
1. **Filtering** (predicates): Find nodes that meet pod requirements (resource requests, node selectors, taints/tolerations, affinity rules)
2. **Scoring** (priorities): Rank qualifying nodes based on resource availability, pod spread, and custom scoring

The node with the highest score gets the pod. If multiple nodes tie, a random selection is made.
</details>

**Q4: What happens to pods when a node becomes unreachable?**

<details>
<summary>Click for Answer</summary>

1. Node controller detects unreachable node (default: 40 seconds)
2. Node status changes to `Unknown`
3. Node controller waits for `pod-eviction-timeout` (default: 5 minutes)
4. After timeout, pods with owner references (Deployments, ReplicaSets) are rescheduled to other nodes
5. DaemonSet pods stay on the node (they're tied to nodes)
6. Static pods are removed from the API but continue running on the node (if it comes back)
</details>

**Q5: How do taints and tolerations prevent pods from scheduling on certain nodes?**

<details>
<summary>Click for Answer</summary>

**Taints** are node properties that repel pods without matching **tolerations**.

Example taint effect types:
- `NoSchedule`: Don't schedule new pods (existing pods stay)
- `PreferNoSchedule`: Try not to schedule (soft constraint)
- `NoExecute`: Evict existing pods without toleration

The control plane has `node-role.kubernetes.io/control-plane:NoSchedule` to prevent regular pods from scheduling on it. System components (CoreDNS, Calico) have tolerations for this taint.
</details>

---

## 📚 Summary

In this chapter, you've built a multi-node Kubernetes cluster:

| Task | Details | Status |
|------|---------|--------|
| **Worker 1 joined** | k8s-worker-1 registered and Ready | ✅ |
| **Worker 2 joined** | k8s-worker-2 registered and Ready | ✅ |
| **Multi-node cluster** | 3 nodes (1 control plane + 2 workers) | ✅ |
| **Calico on all nodes** | Network configured everywhere | ✅ |
| **Labels applied** | Worker roles and zones labeled | ✅ |
| **Pod distribution** | Pods scheduled across nodes | ✅ |

**You now have a fully functional multi-node Kubernetes cluster on AWS EC2! 🎉**

---

## ➡️ Next Chapter

**[09 — Deploying Applications](09-Deploying-Applications.md)**: Deploy your first applications using Deployments, understand pod lifecycle, and manage containerized workloads.

---

## 🔗 Cross-References

- [Chapter 05: Kubernetes Installation](05-Kubernetes-Installation.md) — Tool installation on workers
- [Chapter 06: Control Plane](06-Control-Plane.md) — Cluster initialization
- [Chapter 07: Calico](07-Calico.md) — CNI networking
- [Chapter 09: Deploying Applications](09-Deploying-Applications.md) — Next step
- [Command Reference: Worker Node](../commands/worker.md)
- [Troubleshooting Guide](12-Troubleshooting.md)

