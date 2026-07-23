# Chapter 04: ContainerD Installation & Configuration

> **Objective:** Install and configure ContainerD — the container runtime that will run and manage your Kubernetes pods.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Install ContainerD as the container runtime |
| **Prerequisites** | EC2 instances prepared from [Chapter 03](03-EC2-Setup.md) |
| **Background Concepts** | Container runtimes, CRI, OCI, containerd vs Docker |
| **Architecture** | ContainerD integration with Kubernetes |
| **Step-by-Step** | Install, configure, verify ContainerD |
| **Verification** | `crictl`, `ctr` commands, runtime functionality |
| **Common Mistakes** | SystemdCgroup not enabled, wrong config |
| **Troubleshooting** | ContainerD service issues, config errors |
| **Best Practices** | Runtime configuration, logging, performance |
| **Next Chapter** | Kubernetes Installation |

---

## 🎯 Objective

By the end of this chapter, you will:

1. ✅ Understand **what a container runtime is** and why Kubernetes needs one
2. ✅ Install **ContainerD** on all nodes
3. ✅ Configure **SystemdCgroup** for proper resource management
4. ✅ Verify **ContainerD is running** and functional
5. ✅ Understand **why containerd over Docker**
6. ✅ Test container runtime with `ctr` and `crictl`

---

## 📝 Prerequisites

| Requirement | Reference | Status |
|-------------|-----------|--------|
| EC2 instances running | [Chapter 03](03-EC2-Setup.md) | ✅ |
| SSH access configured | [Chapter 03 — Step 6](03-EC2-Setup.md#step-6-configure-local-ssh-access) | ✅ |
| Swap disabled | [Chapter 03 — Step 8](03-EC2-Setup.md#step-8-system-preparation-run-on-all-nodes) | ✅ |
| Kernel modules loaded | [Chapter 03 — Step 8](03-EC2-Setup.md#step-8-system-preparation-run-on-all-nodes) | ✅ |

---

## 🧠 Background Concepts

### What is a Container Runtime?

A **container runtime** is software that runs containers. It handles:
- Pulling container images from registries
- Creating container filesystems (layers)
- Managing container processes
- Isolating containers (namespaces, cgroups)
- Networking for containers

```mermaid
graph TB
    subgraph "Container Runtime Responsibilities"
        PULL[Pull Image<br/>docker pull nginx]
        CREATE[Create Container<br/>from image layers]
        START[Start Process<br/>run nginx in namespace]
        MANAGE[Manage Lifecycle<br/>start, stop, restart]
        NET[Network Setup<br/>veth pair, IP allocation]
        
        PULL --> CREATE
        CREATE --> START
        START --> MANAGE
        MANAGE --> NET
    end
```

### Container Runtime Evolution

```
2013: Docker → The original container runtime, everything built in
2015: OCI Spec → Open Container Initiative standardizes container format
2016: CRI → Container Runtime Interface (Kubernetes plugin model)
2017: containerd → Docker's runtime extracted as standalone
2019: Docker deprecated → Kubernetes removes Docker support
2021: containerd → Default runtime in Kubernetes 1.24+
```

### containerd vs Docker

| Feature | Docker | containerd |
|---------|--------|------------|
| **Purpose** | Full developer platform | Lightweight runtime |
| **Architecture** | Docker CLI → Docker Engine → containerd → runc | containerd → runc |
| **Memory Footprint** | ~100 MB+ | ~30 MB |
| **Startup Time** | Seconds | Milliseconds |
| **Kubernetes CRI** | Requires `dockershim` (removed) | Native CRI support |
| **API** | Docker API (REST) | gRPC API |
| **Image Build** | ✅ Built-in | ❌ (Use buildkit or nerdctl) |
| **CLI Tools** | `docker` | `ctr`, `crictl`, `nerdctl` |

> 💡 **Why containerd matters:** Since Kubernetes v1.24, Docker support was removed. containerd is now the default and recommended runtime. Learning containerd is essential for modern Kubernetes.

### Architecture: How ContainerD Works

```mermaid
graph TB
    subgraph "Kubernetes Node"
        subgraph "Kubernetes"
            KUBELET[kubelet]
        end
        
        subgraph "Container Runtime (containerd)"
            CRI[CRI Plugin<br/>gRPC endpoint]
            CT[containerd<br/>Core Daemon]
            TASK[Task Manager]
            SNAP[Snapshotter<br/>overlayfs]
            IMG[Image Store]
            
            CRI --> CT
            CT --> TASK
            CT --> SNAP
            CT --> IMG
        end
        
        subgraph "Low-level Runtime"
            RUNC[runc<br/>OCI Runtime]
        end
        
        subgraph "Container Namespace"
            NS[PID Namespace]
            NETNS[Net Namespace]
            MNT[Mount Namespace]
        end
        
        KUBELET -->|CRI gRPC| CRI
        TASK --> RUNC
        RUNC --> NS
        RUNC --> NETNS
        RUNC --> MNT
    end
    
    REGISTRY[Docker Hub<br/>Quay.io<br/>ECR] -.->|Pull Images| IMG
```

**Component Breakdown:**

| Component | Function |
|-----------|----------|
| **kubelet** | Kubernetes node agent — sends CRI requests |
| **containerd** | Core daemon — manages containers, images, snapshots |
| **CRI Plugin** | Translates Kubernetes CRI requests to containerd operations |
| **Snapshotter** | Manages filesystem layers (overlayfs) for containers |
| **runc** | OCI-compliant low-level runtime — creates actual containers |
| **Namespace** | Linux kernel isolation (PID, network, filesystem) |

### The CRI (Container Runtime Interface)

```mermaid
sequenceDiagram
    participant A as kubelet
    participant B as CRI Plugin
    participant C as containerd
    participant D as runc
    participant E as Container
    
    A->>B: RunPodSandbox (create pod)
    B->>C: Create sandbox
    C->>D: Create container namespace
    D->>E: Setup network namespace
    E-->>D: Namespace ready
    D-->>C: Sandbox created
    C-->>B: Sandbox ID
    B-->>A: Pod sandbox ready
    
    A->>B: CreateContainer (create container)
    B->>C: Pull image (if needed)
    C->>C: Download from registry
    C->>D: Create container from image
    D->>E: Run container process
    E-->>D: Container running
    D-->>C: Container started
    C-->>B: Container ready
    B-->>A: Container running
```

---

## 🏗 Architecture Diagram

### Container Runtime Layer

```mermaid
graph TB
    subgraph "Application Layer"
        APP[Pods & Containers]
    end
    
    subgraph "Orchestration Layer"
        K8S[Kubernetes]
        KUBELET[kubelet]
    end
    
    subgraph "CRI Layer"
        CRI[Container Runtime Interface]
        CRI_SHIM[CRI Plugin for containerd]
    end
    
    subgraph "Runtime Layer"
        CTD[containerd]
        RUNC[runc (OCI)]
    end
    
    subgraph "OS Layer"
        KERNEL[Linux Kernel<br/>cgroups, namespaces, overlayfs]
        HARDWARE[CPU | Memory | Disk | Network]
    end
    
    APP --> K8S
    K8S --> KUBELET
    KUBELET --> CRICRI
    CRI --> CRI_SHIM
    CRI_SHIM --> CTD
    CTD --> RUNC
    RUNC --> KERNEL
    KERNEL --> HARDWARE
    
    style CTD fill:#231E1A,color:white
    style RUNC fill:#231E1A,color:white
    style CRI fill:#326CE5,color:white
```

---

## 📝 Step-by-Step Guide

> **Run these steps on ALL nodes** (master and workers).

### Step 1: Install ContainerD

```bash
# SSH into one node (repeat for all)
ssh k8s-master

# Update package index
sudo apt-get update

# Install containerd
sudo apt-get install -y containerd

# Verify installation
sudo systemctl status containerd
```

**Command Explanation:**
- `apt-get install -y containerd`: Installs containerd from Ubuntu's repository
- `systemctl status containerd`: Shows if the service is active and running

**Expected Output:**
```
● containerd.service - containerd container runtime
     Loaded: loaded (/lib/systemd/system/containerd.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2024-01-15 10:30:45 UTC
       Docs: https://containerd.io
   Main PID: 12345 (containerd)
      Tasks: 10
     Memory: 30.1M
        CPU: 1.234s
     CGroup: /system.slice/containerd.service
             └─12345 /usr/bin/containerd
```

> 💡 **Note:** If containerd is already installed (common on Ubuntu 22.04), the command will just ensure it's the latest version.

### Step 2: Create ContainerD Configuration

```bash
# Create the containerd configuration directory
sudo mkdir -p /etc/containerd

# Generate default configuration
sudo containerd config default | sudo tee /etc/containerd/config.toml
```

**Command Explanation:**
- `containerd config default`: Generates the default configuration as TOML output
- `tee /etc/containerd/config.toml`: Writes the output to the config file
- **`SystemdCgroup = false`**: This is the default — we'll change it in Step 3

### Step 3: Enable SystemdCgroup

This is the **most critical configuration step** for Kubernetes compatibility:

```bash
# Use sed to change SystemdCgroup to true
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# Verify the change
grep SystemdCgroup /etc/containerd/config.toml

# Expected output:
#             SystemdCgroup = true
```

**Why is SystemdCgroup important?**

```mermaid
graph LR
    subgraph "SystemdCgroup = true ✅"
        A1[kubelet creates pod]
        A2[Uses systemd cgroups]
        A3[Pod resource limits work]
        A4[Stable under pressure]
        
        A1 --> A2 --> A3 --> A4
    end
    
    subgraph "SystemdCgroup = false ❌"
        B1[kubelet creates pod]
        B2[Uses cgroupfs cgroups]
        B3[Risk of resource conflicts]
        B4[Pod eviction issues]
        
        B1 --> B2 --> B3 --> B4
    end
    
    style SystemdCgroup true fill:#4CAF50,color:white
    style SystemdCgroup false fill:#f44336,color:white
```

**Technical Explanation:**

Linux has **two cgroup drivers**: `cgroupfs` and `systemd`.

- **`cgroupfs`** (default in containerd): Uses the raw cgroup filesystem
- **`systemd`** (recommended for Kubernetes): Uses systemd's cgroup management

When systemd is the init system (which it is in Ubuntu 22.04), using `cgroupfs` creates **two separate cgroup managers** — systemd and containerd — which can conflict during resource pressure. Using `systemd` ensures only one manager controls cgroups.

### Step 4: Also Configure the Sandbox Image (Optional but Recommended)

```bash
# Check the current sandbox image
grep sandbox_image /etc/containerd/config.toml

# The default is:
# sandbox_image = "registry.k8s.io/pause:3.8"

# If you need to change it (e.g., for air-gapped environments):
# sudo sed -i 's|sandbox_image = "registry.k8s.io/pause:3.8"|sandbox_image = "registry.k8s.io/pause:3.9"|' /etc/containerd/config.toml
```

> 💡 **What is the pause image?** The `pause` container is the "pod sandbox" — it holds the network and PID namespaces for all containers in a pod. It's the first container started when a pod is created.

### Step 5: Restart and Enable ContainerD

```bash
# Restart containerd to apply new configuration
sudo systemctl restart containerd

# Enable containerd to start on boot
sudo systemctl enable containerd

# Verify it's running with new config
sudo systemctl status containerd --no-pager -l
```

**Expected Output:**
```
● containerd.service - containerd container runtime
     Loaded: loaded (/lib/systemd/system/containerd.service; enabled; vendor preset: enabled)
     Active: active (running) since Mon 2024-01-15 10:35:00 UTC
```

### Step 6: Verify ContainerD Functionality

```bash
# Check containerd version
sudo ctr version

# Expected:
Client:
  Version:  1.6.21
  Revision: 1234567890abcdef

Server:
  Version:  1.6.21
  Revision: 1234567890abcdef

# List containerd namespaces
sudo ctr namespace list

# Expected:
NAME   LABELS 
default        

# Pull a test image using ctr (low-level containerd CLI)
sudo ctr image pull docker.io/library/hello-world:latest

# Expected:
# docker.io/library/hello-world:latest:  resolved       |++++++++++++++++++++++++++++++++++++++| 
# manifest-sha256:123...:               done           |++++++++++++++++++++++++++++++++++++++| 
# layer-sha256:456...:                  done           |++++++++++++++++++++++++++++++++++++++| 
# Elapsed time: 1.234s
# Total:   1.234 KiB (avg: 1.000 KiB/s)

# Run a test container
sudo ctr container create docker.io/library/hello-world:latest test-hello
sudo ctr task start test-hello

# Expected:
# Hello from Docker!
# This message shows that your installation appears to be working correctly.
# ...

# Clean up
sudo ctr container delete test-hello
sudo ctr image rm docker.io/library/hello-world:latest
```

### Step 7: Install and Test crictl

`crictl` is the CRI-compatible CLI for debugging container runtimes. Kubernetes uses CRI, so `crictl` is more useful than `ctr`:

```bash
# Install crictl (part of cri-tools)
VERSION="v1.28.0"
wget https://github.com/kubernetes-sigs/cri-tools/releases/download/$VERSION/crictl-$VERSION-linux-amd64.tar.gz
sudo tar zxvf crictl-$VERSION-linux-amd64.tar.gz -C /usr/local/bin
rm -f crictl-$VERSION-linux-amd64.tar.gz

# Verify
crictl --version

# Expected:
# crictl version v1.28.0

# Test crictl
sudo crictl ps
# Expected: (empty — no containers running)

sudo crictl images
# Expected: (empty — no images pulled yet)

# Pull an image using crictl
sudo crictl pull nginx:alpine

# Expected:
# Image is up to date for sha256:123...

# List images
sudo crictl images

# Expected:
# IMAGE                 TAG                 IMAGE ID            SIZE
# nginx                 alpine              abc123def456        10.2MB

# Run a pod sandbox (for testing)
cat <<EOF | sudo crictl runp -
{
  "metadata": {
    "name": "test-sandbox"
  }
}
EOF

# List pods
sudo crictl pods

# Expected:
# POD ID              CREATED             STATE               NAME
# abc123def456        2 seconds ago       Ready               test-sandbox

# Clean up test resources
sudo crictl stopp $(sudo crictl pods -q)
sudo crictl rmp $(sudo crictl pods -q)
sudo crictl rmi nginx:alpine
```

> 💡 **crictl vs ctr:** `ctr` is containerd's native CLI (not CRI-aware). `crictl` communicates via CRI (what Kubernetes uses). Always prefer `crictl` for Kubernetes debugging.

### Step 8: Repeat on Worker Nodes

Repeat Steps 1-7 on each worker node:

```bash
# SSH into worker 1
ssh k8s-worker-1
# Run all steps above...

# SSH into worker 2
ssh k8s-worker-2
# Run all steps above...
```

---

## 📊 Configuration Reference

### Complete ContainerD Config (`/etc/containerd/config.toml`)

Key sections to understand:

```toml
# ==========================================
# ContainerD Configuration Reference
# ==========================================

version = 2                          # Configuration format version

# ==========================================
# Root directory for containerd data
# ==========================================
root = "/var/lib/containerd"         # Images, snapshots, metadata

# ==========================================
# State directory for containerd runtime
# ==========================================
state = "/run/containerd"            # Runtime state (ephemeral)

# ==========================================
# gRPC configuration
# ==========================================
[grpc]
  address = "/run/containerd/containerd.sock"  # CRI endpoint

# ==========================================
# Debug and metrics
# ==========================================
[debug]
  level = "info"                     # Log level (trace, debug, info, warn, error, fatal, panic)

# ==========================================
# Metrics (for Prometheus)
# ==========================================
[metrics]
  address = ""                       # Enable for monitoring: "0.0.0.0:1338"

# ==========================================
# Plugins - CRI configuration
# ==========================================
[plugins]
  [plugins."io.containerd.grpc.v1.cri"]
    sandbox_image = "registry.k8s.io/pause:3.8"  # Pod sandbox image
    
    # ==========================================
    # Container runtime configuration
    # ==========================================
    [plugins."io.containerd.grpc.v1.cri".containerd]
      default_runtime_name = "runc"   # Default OCI runtime
      snapshotter = "overlayfs"       # Filesystem snapshotter
      
      [plugins."io.containerd.grpc.v1.cri".containerd.runtimes]
        [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc]
          runtime_type = "io.containerd.runc.v2"
          
          [plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
            SystemdCgroup = true       # ⚡ CRITICAL for Kubernetes!
```

---

## ✅ Verification Checklist

| # | Check | Command | Expected | Status |
|---|-------|---------|----------|--------|
| 1 | **Service Running** | `sudo systemctl is-active containerd` | `active` | ⬜ |
| 2 | **Service Enabled** | `sudo systemctl is-enabled containerd` | `enabled` | ⬜ |
| 3 | **SystemdCgroup** | `grep SystemdCgroup /etc/containerd/config.toml` | `SystemdCgroup = true` | ⬜ |
| 4 | **ctr version** | `sudo ctr version` | Client/Server versions | ⬜ |
| 5 | **crictl version** | `crictl --version` | `crictl version v1.28.0` | ⬜ |
| 6 | **Pull image** | `sudo crictl pull nginx:alpine` | Image pulled successfully | ⬜ |
| 7 | **List images** | `sudo crictl images` | Images listed | ⬜ |
| 8 | **All nodes** | Check master + all workers | Consistent output | ⬜ |

---

## ❌ Common Mistakes

| Mistake | Symptom | Solution |
|---------|---------|----------|
| **SystemdCgroup not enabled** | kubelet fails with cgroup driver errors | Set `SystemdCgroup = true` and restart containerd |
| **Config file not created** | containerd uses defaults, SystemdCgroup not set | `containerd config default > /etc/containerd/config.toml` |
| **Wrong config syntax** | containerd fails to start | Validate with `containerd config dump` |
| **Not restarted after config** | Old config still in use | `sudo systemctl restart containerd` |
| **Firewall blocking** | Can't pull images | Check internet access, DNS, proxy settings |
| **Disk full** | containerd fails to pull images | `df -h` and clean up old images |
| **Missing `crictl`** | Can't debug runtime issues | Install cri-tools from GitHub releases |

---

## 🔧 Troubleshooting

### Issue: containerd Service Fails to Start

**Symptom:**
```bash
sudo systemctl status containerd
# ● containerd.service - containerd container runtime
#      Active: failed (Result: exit-code)
```

**Diagnosis:**
```bash
# Check logs
sudo journalctl -u containerd -n 50 --no-pager

# Common errors:
# - "failed to load cri plugin" → Config syntax error
# - "overlayfs is not supported" → Missing kernel module
# - "address already in use" → Port conflict
```

**Resolution:**
```bash
# Check kernel modules
lsmod | grep overlay
# If empty: sudo modprobe overlay

# Validate config syntax
containerd config dump > /dev/null

# Reset to default config
sudo mv /etc/containerd/config.toml /etc/containerd/config.toml.bak
sudo containerd config default | sudo tee /etc/containerd/config.toml
sudo systemctl restart containerd
```

### Issue: `crictl` Can't Connect

**Symptom:**
```bash
sudo crictl ps
# E connect: no such file or directory
```

**Root Cause:** containerd socket not found.

**Resolution:**
```bash
# Check socket exists
ls -la /run/containerd/containerd.sock

# Set crictl endpoint
sudo crictl --runtime-endpoint unix:///run/containerd/containerd.sock ps

# Make it permanent
cat <<EOF | sudo tee /etc/crictl.yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
EOF
```

### Issue: Image Pull Fails

**Symptom:**
```bash
sudo crictl pull nginx
# Error: image pull failed: ...
```

**Diagnosis:**
```bash
# Check DNS
nslookup registry.k8s.io

# Check internet connectivity
curl -s https://registry.k8s.io/v2/

# Check proxy (if behind corporate proxy)
echo $HTTP_PROXY
echo $HTTPS_PROXY
```

---

## ✅ Best Practices

| Practice | Implementation | Why |
|----------|---------------|-----|
| **SystemdCgroup** | `SystemdCgroup = true` | Required for Kubernetes compatibility |
| **Monitor metrics** | Enable metrics endpoint | Prometheus integration |
| **Regular cleanup** | `crictl rmi --prune` | Prevent disk space issues |
| **Log rotation** | Configure journald limits | Avoid filling disk with logs |
| **Version pinning** | Hold containerd version | Prevent breaking updates |
| **Use overlay2** | Default snapshotter | Best performance on Ubuntu |
| **Private registry** | Mirror config in `/etc/containerd/config.toml` | Air-gapped environments |

---

## 📝 FAQ

**Q: Why not use Docker as the runtime?**
A: Kubernetes removed Docker support in v1.24 (via dockershim removal). containerd is now the default CRI-compliant runtime. Docker still works but requires extra components (cri-dockerd).

**Q: What's the difference between `ctr`, `crictl`, and `nerdctl`?**

| Tool | Protocol | Use Case |
|------|----------|----------|
| `ctr` | containerd native | Low-level debugging |
| `crictl` | CRI (Kubernetes) | Kubernetes runtime debugging |
| `nerdctl` | Docker-compatible CLI | Drop-in replacement for `docker` |

**Q: What is the `pause` image?**
A: The `pause` image is an "infrastructure container" that holds the network namespace and PID namespace for each pod. It starts first, then application containers join its namespaces.

**Q: Can I use a different runtime like CRI-O?**
A: Yes, Kubernetes supports containerd, CRI-O, and cri-dockerd. containerd is the most widely adopted.

**Q: How do I configure containerd for a private registry?**
A: Add mirror config in `/etc/containerd/config.toml` under `[plugins."io.containerd.grpc.v1.cri".registry.mirrors]`.

---

## 🎯 Interview Questions

**Q1: Explain the difference between CRI, OCI, and containerd.**

<details>
<summary>Click for Answer</summary>

- **CRI (Container Runtime Interface)**: Kubernetes API for runtime plugins. Defines how kubelet communicates with container runtimes.
- **OCI (Open Container Initiative)**: Industry standards for container formats (image-spec) and runtimes (runtime-spec).
- **containerd**: An OCI-compliant container runtime that implements CRI. It manages container lifecycle, image storage, and networking.

**Layering:** Kubernetes → CRI → containerd → OCI runtime (runc)
</details>

**Q2: Why did Kubernetes deprecate Docker support?**

<details>
<summary>Click for Answer</summary>

Kubernetes deprecated Docker because:
1. **Direct CRI implementation**: Docker doesn't implement CRI natively; it required `dockershim` (a CRI adapter).
2. **Maintenance burden**: `dockershim` was a separate component maintained by Kubernetes community (~600k lines of code).
3. **Performance**: containerd is lighter and faster than the full Docker stack.
4. **Standardization**: Direct CRI support aligns with industry direction (OCI standards).
</details>

**Q3: What happens when you run `kubectl run nginx --image=nginx`? (Runtime view)**

<details>
<summary>Click for Answer</summary>

1. kubelet receives the pod spec from the API server
2. kubelet calls CRI's `RunPodSandbox` to create the pause container
3. pause container acquires PID and network namespaces
4. kubelet calls CRI's `CreateContainer` for nginx
5. containerd pulls the nginx image (if not cached)
6. containerd creates the container using overlayfs for layers
7. runc spawns the nginx process in the container's cgroup
8. nginx starts, connects to the pod network via pause's namespace
9. kubelet reports "Running" to the API server
</details>

**Q4: What is SystemdCgroup and why is it important?**

<details>
<summary>Click for Answer</summary>

SystemdCgroup controls which cgroup driver containerd uses:
- **`systemd`** (recommended): Uses systemd's cgroup management. Ensures single cgroup manager when systemd is the init system.
- **`cgroupfs`** (default): Uses raw cgroup filesystem directly.

Using `cgroupfs` with systemd creates **two cgroup managers**, which can:
- Cause resource accounting conflicts
- Lead to pod eviction under pressure
- Result in "cgroup driver mismatch" errors in kubelet

Kubernetes documentation strongly recommends using systemd cgroup driver.
</details>

**Q5: How does containerd handle image layers and storage?**

<details>
<summary>Click for Answer</summary>

1. **Image pull**: containerd downloads manifest + layers from registry
2. **Layer caching**: Each layer is stored in `/var/lib/containerd/io.containerd.snapshotter.v1.overlayfs/`
3. **OverlayFS**: Layers are stacked using overlay mounts (lowerdir = parent layers, upperdir = writable layer)
4. **Copy-on-write**: Container writes go to the top writable layer, base layers stay read-only
5. **Garbage collection**: containerd GC periodically removes unused layers and images

This approach enables:
- Fast container startup (shared base layers)
- Efficient storage (common layers stored once)
- Small image footprint (only unique layers per container)
</details>

---

## 📚 Summary

In this chapter, you've installed and configured the container runtime for your Kubernetes cluster:

| Task | Details | Status |
|------|---------|--------|
| **ContainerD Installed** | Latest version from Ubuntu repos | ✅ |
| **Config Generated** | Default config with critical modification | ✅ |
| **SystemdCgroup** | Enabled for Kubernetes compatibility | ✅ |
| **Runtime Tested** | `ctr` and `crictl` working | ✅ |
| **Image Pulled** | Test images from registries | ✅ |
| **All Nodes** | Master + Workers have containerd | ✅ |

**Key Takeaways:**
- containerd is the standard Kubernetes container runtime
- SystemdCgroup must be `true` for Kubernetes compatibility
- `crictl` is your primary tool for runtime debugging
- The `pause` image provides the pod sandbox namespace
- ContainerD configuration lives at `/etc/containerd/config.toml`

---

## ➡️ Next Chapter

**[05 — Kubernetes Installation](05-Kubernetes-Installation.md)**: Install kubeadm, kubelet, and kubectl — the tools that will bootstrap your cluster.

---

## 🔗 Cross-References

- [Chapter 03: EC2 Setup](03-EC2-Setup.md) — System preparation for containerd
- [Chapter 05: Kubernetes Installation](05-Kubernetes-Installation.md) — Next step
- [Chapter 06: Control Plane](06-Control-Plane.md) — kubeadm init uses containerd
- [Command Reference: Master Node](../commands/master.md#3--containerd-installation)
- [Troubleshooting Guide](12-Troubleshooting.md)

