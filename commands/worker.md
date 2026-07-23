# Worker Node Commands — Quick Reference

> A consolidated reference of all commands executed on **Worker Nodes**.
> Use this for quick copy-paste after understanding each step in the documentation.

---

## 📋 Table of Contents

- [System Preparation](#1-system-preparation)
- [ContainerD Installation](#2-containerd-installation)
- [Kubernetes Installation](#3-kubernetes-installation)
- [Join the Cluster](#4-join-the-cluster)
- [Verification](#5-verification)
- [Node Management](#6-node-management)

---

## 1️⃣ System Preparation

```bash
# Update package index
sudo apt-get update

# Install essential tools
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# Disable swap (Kubernetes requirement)
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# Load kernel modules
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# Set sysctl params
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system

# Set hostname (unique for each worker)
sudo hostnamectl set-hostname worker-1   # or worker-2, worker-3 etc.
```

---

## 2️⃣ ContainerD Installation

```bash
# Install containerd
sudo apt-get update
sudo apt-get install -y containerd

# Create default config
sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml

# Enable SystemdCgroup
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

# Restart containerd
sudo systemctl restart containerd
sudo systemctl enable containerd

# Verify
sudo systemctl status containerd
sudo ctr version
```

---

## 3️⃣ Kubernetes Installation

```bash
# Add Kubernetes repository
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.28/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.28/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list

# Install kubeadm, kubelet, kubectl
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl

# Hold packages (prevent accidental updates)
sudo apt-mark hold kubelet kubeadm kubectl

# Verify installation
kubeadm version
kubelet --version
```

---

## 4️⃣ Join the Cluster

```bash
# Run the join command from master node's output
# Replace with actual token and hash from kubeadm init
sudo kubeadm join <CONTROL_PLANE_PRIVATE_IP>:6443 --token <TOKEN> \
    --discovery-token-ca-cert-hash sha256:<HASH>

# If token expired, generate a new one on the master:
# Master: kubeadm token create --print-join-command

# Verify join status (on master)
# Master: kubectl get nodes
```

---

## 5️⃣ Verification

```bash
# Check kubelet status
sudo systemctl status kubelet

# Check kubelet logs
sudo journalctl -u kubelet -f

# Check containerd status
sudo systemctl status containerd

# Check node status (run on master)
kubectl get nodes

# Check node details (run on master)
kubectl describe node worker-1
```

---

## 6️⃣ Node Management

```bash
# Check container runtime
sudo crictl ps
sudo crictl images

# Check network interfaces
ip addr show
ip route

# Check iptables rules
sudo iptables -L -n -t nat

# Restart kubelet
sudo systemctl restart kubelet

# Check kubelet configuration
kubectl describe node <node-name>  # Run on master

# View kubelet logs
sudo journalctl -u kubelet --no-pager -n 100

# Drain node for maintenance (run on master)
kubectl drain worker-1 --ignore-daemonsets --delete-emptydir-data

# Uncordon node after maintenance (run on master)
kubectl uncordon worker-1
```

---

> **Back to:** [Documentation Index →](../README.md#-documentation-index)

