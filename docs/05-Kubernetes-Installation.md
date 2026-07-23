# Chapter 05: Kubernetes Installation

> **Objective:** Install kubeadm, kubelet, and kubectl — the three core tools that bootstrap and manage your Kubernetes cluster.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Install Kubernetes tools on all nodes |
| **Prerequisites** | ContainerD installed from [Chapter 04](04-Containerd.md) |
| **Background Concepts** | kubeadm, kubelet, kubectl — roles and responsibilities |
| **Architecture** | How the three tools interact in cluster lifecycle |
| **Step-by-Step** | Add K8s repo, install tools, hold versions |
| **Verification** | Version checks, tool functionality |
| **Common Mistakes** | Wrong repo, version mismatches, hold not set |
| **Troubleshooting** | Package install errors, repository issues |
| **Best Practices** | Version pinning, checksum verification |
| **Next Chapter** | Control Plane Initialization |

---

## 🎯 Objective

By the end of this chapter, you will:

1. ✅ Understand the **roles of kubeadm, kubelet, and kubectl**
2. ✅ Add the **official Kubernetes repository** to your nodes
3. ✅ Install **kubeadm, kubelet, and kubectl** on all nodes
4. ✅ **Hold package versions** to prevent accidental updates
5. ✅ Verify **all tools are installed and functional**
6. ✅ Understand **version compatibility** and why it matters

---

## 📝 Prerequisites

| Requirement | Reference | Status |
|-------------|-----------|--------|
| EC2 instances running | [Chapter 03](03-EC2-Setup.md) | ✅ |
| ContainerD installed | [Chapter 04](04-Containerd.md) | ✅ |
| SystemdCgroup enabled | [Chapter 04 — Step 3](04-Containerd.md#step-3-enable-systemdcgroup) | ✅ |
| SSH access configured | [Chapter 03 — Step 6](03-EC2-Setup.md#step-6-configure-local-ssh-access) | ✅ |

---

## 🧠 Background Concepts

### The Three Musketeers: kubeadm, kubelet, kubectl

```mermaid
graph TB
    subgraph "Kubernetes Toolchain"
        KUBEADM[kubeadm<br/>Cluster Bootstrap]
        KUBELET[kubelet<br/>Node Agent]
        KUBECTL[kubectl<br/>CLI Tool]
    end
    
    subgraph "Responsibilities"
        KUBEADM --> I[Initialize cluster]
        KUBEADM --> J[Join nodes]
        KUBEADM --> K[Upgrade cluster]
        KUBEADM --> L[Certificate management]
        
        KUBELET --> M[Pod lifecycle]
        KUBELET --> N[Node registration]
        KUBELET --> O[Resource management]
        KUBELET --> P[Health monitoring]
        
        KUBECTL --> Q[Deploy apps]
        KUBECTL --> R[Inspect resources]
        KUBECTL --> S[Debug issues]
        KUBECTL --> T[Manage cluster]
    end
    
    style KUBEADM fill:#326CE5,color:white
    style KUBELET fill:#326CE5,color:white
    style KUBECTL fill:#326CE5,color:white
```

| Tool | Function | When It's Used | Analogy |
|------|----------|----------------|---------|
| **kubeadm** | Cluster bootstrapping | First-time cluster setup, upgrades | The construction crew that builds the house |
| **kubelet** | Node-level agent | Always running on every node | The building manager |
| **kubectl** | User CLI | When you interact with the cluster | The remote control |

### kubeadm: The Cluster Bootstrap Tool

kubeadm is the official Kubernetes tool for bootstrapping clusters. It:
- Handles **PKI** (certificate generation)
- Sets up **etcd** (key-value store) or connects to external etcd
- Configures the **API server**, **controller manager**, **scheduler**
- Generates **join tokens** for worker nodes
- Manages **cluster upgrades**

```mermaid
sequenceDiagram
    participant U as Admin
    participant K as kubeadm
    participant C as Certificates
    participant E as etcd
    participant A as API Server
    participant W as Worker
    
    U->>K: kubeadm init
    K->>C: Generate CAs & certs
    K->>E: Install or connect etcd
    K->>A: Configure API server
    K->>A: Deploy controller manager
    K->>A: Deploy scheduler
    K-->>U: Join command output
    
    U->>K: kubeadm token create
    K-->>U: New token
    
    W->>K: kubeadm join
    K->>K: Verify token & cert hash
    K->>A: Register node with API
    K->>W: Deploy kubelet config
    W-->>U: Node joined
```

### kubelet: The Node Agent

kubelet runs on **every node** and is the primary "node agent" that:
- Registers the node with the cluster
- Watches the API server for pod assignments
- Pulls container images via CRI (containerd)
- Starts/restarts containers
- Reports node and pod status
- Runs health checks (liveness, readiness, startup probes)

```mermaid
graph LR
    subgraph "kubelet Responsibilities"
        API[API Server] -->|Watch Pods| K[kubelet]
        K -->|Status Reports| API
        
        K -->|CRI| C[ContainerD]
        K -->|CNI| N[Calico/CNI]
        K -->|CSI| S[Storage Plugin]
        
        K --> L[Pod Lifecycle]
        K --> H[Health Checks]
        K --> R[Resource Metrics]
    end
```

### kubectl: Your Command Center

kubectl is the command-line tool for interacting with the Kubernetes API server. It's the primary tool you'll use to:

```bash
# Common kubectl command categories
kubectl get           # List resources (pods, nodes, deployments)
kubectl describe      # Detailed information about a resource
kubectl logs          # View container logs
kubectl exec          # Execute commands in containers
kubectl apply         # Create/update resources from files
kubectl delete        # Remove resources
kubectl port-forward  # Forward ports to pods
```

### Version Compatibility

| Component | Compatible Versions | Notes |
|-----------|-------------------|-------|
| **kubeadm** | 1.28.x | Must match API server version |
| **kubelet** | 1.27.x, 1.28.x, 1.29.x | Minor version skew of ±1 allowed |
| **kubectl** | 1.27.x, 1.28.x, 1.29.x | Minor version skew of ±1 allowed |
| **containerd** | 1.6.x, 1.7.x | No version dependency on Kubernetes |
| **Calico** | 3.26+ | Compatible with K8s 1.28+ |

> ⚠️ **Critical**: All three tools (kubeadm, kubelet, kubectl) should be the **same minor version**. Mixing versions can cause unexpected behavior.

---

## 🏗 Architecture Diagram

### Tool Interaction Flow

```mermaid
graph TB
    subgraph "Control Plane"
        KUBEADM_CP[kubeadm]
        KUBELET_CP[kubelet]
        KUBECTL_CP[kubectl]
    end
    
    subgraph "Worker Node 1"
        KUBELET_W1[kubelet]
    end
    
    subgraph "Worker Node 2"
        KUBELET_W2[kubelet]
    end
    
    subgraph "Your Local Machine"
        KUBECTL_LOCAL[kubectl]
    end
    
    KUBEADM_CP -->|init| API_SERVER[kube-apiserver]
    KUBEADM_CP -->|join| KUBELET_W1
    KUBEADM_CP -->|join| KUBELET_W2
    
    KUBECTL_LOCAL -->|kubectl get pods| API_SERVER
    KUBECTL_CP -->|kubectl get nodes| API_SERVER
    
    style KUBEADM_CP fill:#FF9900,color:white
    style KUBELET_CP fill:#326CE5,color:white
    style KUBELET_W1 fill:#326CE5,color:white
    style KUBELET_W2 fill:#326CE5,color:white
    style KUBECTL_LOCAL fill:#4CAF50,color:white
```

---

## 📝 Step-by-Step Guide

> **Run these steps on ALL nodes** (master and workers).

### Step 1: Add the Kubernetes Repository

```bash
# SSH into any node (repeat for all)
ssh k8s-master

# Download the Kubernetes signing key
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# Add the Kubernetes repository
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```

**Command Explanation:**

| Part | What It Does |
|------|--------------|
| `curl -fsSL` | Downloads the GPG key silently |
| `gpg --dearmor` | Converts GPG key from ASCII to binary format |
| `/etc/apt/keyrings/` | Standard location for apt repository keys |
| `signed-by=` | Ensures apt verifies packages with this key |
| `https://pkgs.k8s.io/` | Official Kubernetes package repository |

> 💡 **Why this repository?** The `pkgs.k8s.io` repository is the **official** Kubernetes package repository, replacing the older `apt.kubernetes.io` which was deprecated.

### Step 2: Install kubeadm, kubelet, and kubectl

```bash
# Update package index with the new repository
sudo apt-get update

# Install the three tools
sudo apt-get install -y kubelet kubeadm kubectl

# Mark them as held to prevent accidental updates
sudo apt-mark hold kubelet kubeadm kubectl

# Verify
kubeadm version
kubelet --version
kubectl version --client
```

**Command Explanation:**
- `apt-get install -y kubelet kubeadm kubectl`: Installs all three tools at once
- `apt-mark hold`: Prevents `apt upgrade` from updating these packages

**Expected Output:**
```
kubeadm version: &version.Info{Major:"1", Minor:"28", GitVersion:"v1.28.3"}
Kubernetes v1.28.3
Client Version: v1.28.3
Kustomize Version: v5.0.4-0.20230601165947-6ce0bf390ce3
```

> ⚠️ **Important:** The `kubelet --version` command may show your kernel version if kubelet isn't running yet. This is normal — kubelet will show the correct version once it's registered with the cluster.

### Step 3: Enable and Start kubelet

```bash
# Enable kubelet to start on boot
sudo systemctl enable kubelet

# Start kubelet
sudo systemctl start kubelet

# Check status (will show activating or not healthy — that's OK for now)
sudo systemctl status kubelet --no-pager -l
```

**Expected Status:**
```
● kubelet.service - kubelet: The Kubernetes Node Agent
     Loaded: loaded (/lib/systemd/system/kubelet.service; enabled; vendor preset: enabled)
     Active: activating (auto-restart) ...  since ...
```

> 💡 **Note:** kubelet will be in a restart loop until the cluster is initialized. This is **normal** and expected behavior. kubelet is waiting for a configuration file that kubeadm init will create.

### Step 4: Verify Installation

```bash
# Check kubeadm version
kubeadm version
# Expected: kubeadm version: &version.Info{Major:"1", Minor:"28", ...}

# Check kubectl version
kubectl version --client
# Expected: Client Version: v1.28.3

# Check where tools are installed
which kubeadm kubelet kubectl
# Expected:
# /usr/bin/kubeadm
# /usr/bin/kubelet
# /usr/bin/kubectl

# List installed versions
dpkg -l | grep -E "kubeadm|kubelet|kubectl"
# Expected:
# ii  kubeadm  1.28.3-1  amd64  Kubernetes Cluster Bootstrapper
# ii  kubectl  1.28.3-1  amd64  Kubernetes Command-Line Tool
# ii  kubelet  1.28.3-1  amd64  Kubernetes Node Agent
```

### Step 5: Repeat on Worker Nodes

```bash
# SSH into each worker and repeat steps 1-4
ssh k8s-worker-1
# Run all steps above...

ssh k8s-worker-2
# Run all steps above...

# Verify all nodes have the same versions
ssh k8s-master "kubeadm version"
ssh k8s-worker-1 "kubeadm version"
ssh k8s-worker-2 "kubeadm version"
```

### Step 6: Install kubectl on Your Local Machine (Optional)

While we'll mainly use kubectl from the master node, having it locally is useful:

```bash
# macOS
brew install kubectl

# Linux
curl -LO "https://dl.k8s.io/release/v1.28.0/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl

# Windows (PowerShell as Admin)
curl.exe -LO "https://dl.k8s.io/release/v1.28.0/bin/windows/amd64/kubectl.exe"

# Verify
kubectl version --client
```

> 💡 **Tip:** Having kubectl locally allows you to manage the cluster without SSH'ing into the master node (once kubeconfig is copied).

---

## 📊 Version Information

### Package Details

| Package | Version (this guide) | Repository | Size |
|---------|---------------------|------------|------|
| kubeadm | 1.28.3-1 | pkgs.k8s.io | ~30 MB |
| kubelet | 1.28.3-1 | pkgs.k8s.io | ~150 MB |
| kubectl | 1.28.3-1 | pkgs.k8s.io | ~50 MB |

### Available Versions

```bash
# Check all available versions
apt-cache madison kubeadm
# Expected:
#   kubeadm | 1.29.0-1.1 | https://pkgs.k8s.io/core:/stable:/v1.29/deb  Packages
#   kubeadm | 1.28.3-1.1 | https://pkgs.k8s.io/core:/stable:/v1.28/deb  Packages
#   kubeadm | 1.28.2-1.1 | https://pkgs.k8s.io/core:/stable:/v1.28/deb  Packages
```

### Version Compatibility Matrix

| Kubernetes | kubeadm | kubelet | kubectl | containerd | Calico |
|------------|---------|---------|---------|------------|--------|
| 1.27.x | 1.27.x | 1.27.x | 1.27.x | 1.6+ | 3.25+ |
| **1.28.x** | **1.28.x** | **1.28.x** | **1.28.x** | **1.7+** | **3.26+** |
| 1.29.x | 1.29.x | 1.29.x | 1.29.x | 1.7+ | 3.27+ |

---

## ✅ Verification Checklist

| # | Check | Command | Expected | Status |
|---|-------|---------|----------|--------|
| 1 | **kubeadm version** | `kubeadm version` | `v1.28.x` | ⬜ |
| 2 | **kubelet version** | `kubelet --version` | `Kubernetes v1.28.x` | ⬜ |
| 3 | **kubectl version** | `kubectl version --client` | `Client Version: v1.28.x` | ⬜ |
| 4 | **Packages held** | `apt-mark showhold` | `kubeadm kubectl kubelet` | ⬜ |
| 5 | **kubelet enabled** | `sudo systemctl is-enabled kubelet` | `enabled` | ⬜ |
| 6 | **All nodes consistent** | Check all 3 nodes | Same versions | ⬜ |
| 7 | **Repository configured** | `ls /etc/apt/sources.list.d/kubernetes.list` | File exists | ⬜ |

---

## ❌ Common Mistakes

| Mistake | Symptom | Solution |
|---------|---------|----------|
| **Wrong repository** | Package not found or wrong version | Use `pkgs.k8s.io`, not deprecated repos |
| **Packages not held** | Tools update unexpectedly | Run `sudo apt-mark hold kubeadm kubectl kubelet` |
| **Missing GPG key** | apt-get update fails with GPG error | Re-download and install the signing key |
| **kubelet not started** | Node won't register | `sudo systemctl enable --now kubelet` |
| **Version mismatch** | Unexpected behavior | Use same minor version for all tools |
| **Running kubectl before init** | `kubectl` commands fail | Needs cluster or `--client` flag |
| **Not run on all nodes** | Workers can't join cluster | Install on ALL nodes before proceeding |

---

## 🔧 Troubleshooting

### Issue: `apt-get update` Fails with GPG Error

**Symptom:**
```bash
W: GPG error: https://pkgs.k8s.io/core:/stable:/v1.28/deb  Release:
The following signatures couldn't be verified because the public key is not available
```

**Root Cause:** GPG key not properly installed.

**Resolution:**
```bash
# Remove and re-add the key
sudo rm /etc/apt/keyrings/kubernetes-apt-keyring.gpg
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# Verify
ls -la /etc/apt/keyrings/kubernetes-apt-keyring.gpg
# Should show a file, not a directory
```

### Issue: `apt-get install` Can't Find Package

**Symptom:**
```bash
E: Unable to locate package kubeadm
```

**Root Cause:** Repository not updated after adding.

**Resolution:**
```bash
# Update package lists
sudo apt-get update

# Check if packages are available
apt-cache search kubeadm
```

### Issue: kubelet in `activating` State

**Symptom:**
```bash
sudo systemctl status kubelet
# Active: activating (auto-restart) since ...
```

**Root Cause:** This is **normal** before cluster initialization. kubelet is waiting for `/etc/kubernetes/kubelet.conf`.

**Resolution:**
```bash
# Check kubelet logs for confirmation
sudo journalctl -u kubelet --no-pager -n 20 | tail

# If you see this, it's fine:
# "failed to run Kubelet: no kubeconfig file found"
# Proceed to Chapter 06 to initialize the cluster
```

### Issue: `kubelet --version` Shows Kernel Version

**Symptom:**
```bash
kubelet --version
# Kubernetes v5.15.0-...  (unexpected kernel-like version)
```

**Root Cause:** kubelet binary may be from a different source.

**Resolution:**
```bash
# Check where kubelet is installed
which kubelet

# Should be /usr/bin/kubelet
# If it's /snap/bin/kubelet, remove and reinstall from the correct repo

# Verify the package source
dpkg -l kubelet | grep kubelet
```

---

## ✅ Best Practices

| Practice | Implementation | Why |
|----------|---------------|-----|
| **Version pinning** | `apt-mark hold` | Prevent breaking changes from updates |
| **Same minor version** | All tools v1.28.x | Version compatibility guarantee |
| **Official repository** | `pkgs.k8s.io` | Signed packages, reliable distribution |
| **Verify signatures** | GPG key check | Ensure package integrity |
| **Install on all nodes** | Before joining | Consistent tooling across cluster |
| **Regular updates** | Check for patch versions | Security fixes |
| **Document version** | Save in a file | Know what you deployed |

---

## 📝 FAQ

**Q: Why do I need kubelet on every node?**
A: kubelet is the node agent that manages pod lifecycle. Without it, the node can't register with the cluster, receive pod assignments, or report status. Every node (including the control plane) runs kubelet.

**Q: Can I use different versions of kubeadm, kubelet, and kubectl?**
A: They should be the **same minor version** (e.g., all 1.28.x). kubectl can be ±1 minor version from the API server. kubelet can be ±1 minor version from the API server.

**Q: What happens if packages aren't held?**
A: Running `apt upgrade` could update Kubernetes components to a newer version, potentially breaking your cluster or creating version incompatibilities.

**Q: Why does kubelet restart repeatedly before cluster init?**
A: kubelet needs a configuration file (`/etc/kubernetes/kubelet.conf`) that's created by `kubeadm init`. Until then, it restarts in a loop trying to connect to an API server that doesn't exist yet.

**Q: Can I install kubectl without kubeadm and kubelet?**
A: Yes. kubectl is just a CLI tool that can be installed anywhere. kubeadm and kubelet are only needed on nodes that participate in the cluster.

---

## 🎯 Interview Questions

**Q1: Explain the differences between kubeadm, kubelet, and kubectl.**

<details>
<summary>Click for Answer</summary>

- **kubeadm**: Bootstrap tool for creating clusters. Handles certificates, etcd setup, control plane component deployment, and upgrade automation. Used once per cluster lifecycle event (init, join, upgrade).
- **kubelet**: Node agent that runs continuously on every node. Manages pod lifecycle, reports status, and ensures containers are running as desired.
- **kubectl**: User-facing CLI tool for interacting with the Kubernetes API. Used for deploying apps, inspecting resources, debugging, and managing the cluster.

**Analogy**: kubeadm = construction crew (builds the house), kubelet = building manager (maintains daily operations), kubectl = remote control (what you use to interact with the house).
</details>

**Q2: Why is version pinning important in Kubernetes clusters?**

<details>
<summary>Click for Answer</summary>

Version pinning via `apt-mark hold` prevents accidental upgrades during system updates. In Kubernetes:
1. **Version skew policy**: Kubectl can be ±1 version from the API server, but breaking changes occur at minor version boundaries.
2. **Upgrade process**: Kubernetes upgrades are deliberate, tested processes, not something you want happening randomly.
3. **Node compatibility**: All nodes should run the same kubelet version for consistent behavior.
4. **Rollback difficulty**: Accidental upgrades are hard to roll back.
</details>

**Q3: What happens when kubelet starts on a fresh node without a cluster?**

<details>
<summary>Click for Answer</summary>

When kubelet starts without a cluster:
1. It looks for `/etc/kubernetes/kubelet.conf` (kubeconfig)
2. The file doesn't exist yet, so kubelet can't find the API server
3. kubelet enters a crash loop, restarting every few seconds
4. It logs: "failed to run Kubelet: no kubeconfig file found"
5. This is **normal** — after `kubeadm init`, the config file is created and kubelet connects successfully
</details>

**Q4: How does the Kubernetes version skew policy work?**

<details>
<summary>Click for Answer</summary>

The Kubernetes version skew policy allows:
- **kubectl**: ±1 minor version from API server (kubectl 1.27 works with API server 1.28)
- **kubelet**: ±1 minor version from API server (kubelet 1.27 can join a 1.28 cluster, but not 1.29)
- **kubeadm**: Must match the API server version (kubeadm 1.28 initializes API server 1.28)
- **Control plane components**: All must be the same version

This allows rolling updates of nodes without requiring all components to update simultaneously.
</details>

**Q5: What is the difference between `kubectl version` (without flags) and `kubectl version --client`?**

<details>
<summary>Click for Answer</summary>

- `kubectl version`: Tries to connect to a cluster and shows both client (kubectl) and server (API server) versions. Fails if no cluster is available.
- `kubectl version --client`: Shows only the kubectl client version. Works offline. Useful for checking kubectl version before cluster setup.
</details>

---

## 📚 Summary

In this chapter, you've installed the Kubernetes toolchain on all nodes:

| Task | Details | Status |
|------|---------|--------|
| **K8s Repository** | Added official pkgs.k8s.io repository | ✅ |
| **kubeadm installed** | v1.28.x on all nodes | ✅ |
| **kubelet installed** | v1.28.x on all nodes | ✅ |
| **kubectl installed** | v1.28.x on all nodes | ✅ |
| **Version pinning** | All packages held to prevent updates | ✅ |
| **kubelet enabled** | Starts on boot | ✅ |

**Key Takeaways:**
- All three tools must be the same minor version (1.28.x)
- Version pinning prevents accidental cluster-breaking updates
- kubelet's crash loop before init is normal
- The Kubernetes repository provides signed, official packages
- kubelet is the only tool that runs as a service (kubeadm and kubectl are CLI commands)

---

## ➡️ Next Chapter

**[06 — Control Plane](06-Control-Plane.md)**: Initialize your Kubernetes control plane using kubeadm — the moment your cluster comes to life.

---

## 🔗 Cross-References

- [Chapter 04: ContainerD](04-Containerd.md) — Container runtime prerequisite
- [Chapter 06: Control Plane](06-Control-Plane.md) — Next step: cluster initialization
- [Chapter 08: Worker Node](08-Worker-Node.md) — Joining workers to cluster
- [Command Reference: Master Node](../commands/master.md#4--kubernetes-installation)
- [Troubleshooting Guide](12-Troubleshooting.md)

