# Master Node Commands — Quick Reference

> A consolidated reference of all commands executed on the **Control Plane (Master)** node.
> Use this for quick copy-paste after understanding each step in the documentation.

---

## 📋 Table of Contents

- [System Preparation](#1-system-preparation)
- [Network Configuration](#2-network-configuration)
- [ContainerD Installation](#3-containerd-installation)
- [Kubernetes Installation](#4-kubernetes-installation)
- [Control Plane Initialization](#5-control-plane-initialization)
- [Calico CNI Installation](#6-calico-cni-installation)
- [Cluster Verification](#7-cluster-verification)
- [Token Management](#8-token-management)
- [Useful Commands](#9-useful-commands)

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
```

---

## 2️⃣ Network Configuration

```bash
# Check hostname
hostnamectl

# Set hostname (replace with your instance IP/hostname)
sudo hostnamectl set-hostname master

# Check IP address
ip addr show

# Check DNS
resolvectl status
```

---

## 3️⃣ ContainerD Installation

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
sudo crictl version
```

---

## 4️⃣ Kubernetes Installation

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
kubectl version --client
```

---

## 5️⃣ Control Plane Initialization

```bash
# Initialize the cluster
sudo kubeadm init --pod-network-cidr=10.244.0.0/16 --apiserver-advertise-address=<PRIVATE_IP>

# Set up kubeconfig for regular user
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config

# Verify
kubectl get nodes
kubectl get pods -n kube-system

# Save the join command (output from kubeadm init)
# kubeadm join <PRIVATE_IP>:6443 --token <TOKEN> --discovery-token-ca-cert-hash sha256:<HASH>
```

---

## 6️⃣ Calico CNI Installation

```bash
# Download Calico manifest
curl https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml -O

# Apply Calico
kubectl apply -f calico.yaml

# Verify Calico pods
kubectl get pods -n kube-system

# Wait for all pods to be Running
kubectl wait --namespace kube-system --for=condition=Ready pods --all --timeout=300s

# Check node status
kubectl get nodes
```

---

## 7️⃣ Cluster Verification

```bash
# Node status
kubectl get nodes -o wide

# Pods in kube-system
kubectl get pods -n kube-system -o wide

# Component status
kubectl get componentstatuses

# Cluster info
kubectl cluster-info

# API server health
kubectl get --raw=/healthz

# All resources
kubectl api-resources

# Namespaces
kubectl get namespaces
```

---

## 8️⃣ Token Management

```bash
# List tokens
kubeadm token list

# Create new token
kubeadm token create

# Get join command with new token
kubeadm token create --print-join-command

# Check certificate expiry
kubeadm certs check-expiration

# Renew certificates
kubeadm certs renew all
```

---

## 9️⃣ Useful Commands

```bash
# Watch pods
kubectl get pods --watch

# Describe node
kubectl describe node <node-name>

# Node details
kubectl get nodes -o yaml

# Pod logs
kubectl logs <pod-name>

# Execute command in pod
kubectl exec -it <pod-name> -- /bin/bash

# Get events
kubectl get events --sort-by='.lastTimestamp'

# Cordon/Uncordon node
kubectl cordon <node-name>
kubectl uncordon <node-name>

# Drain node
kubectl drain <node-name> --ignore-daemonsets

# Delete node
kubectl delete node <node-name>
```

---

> **Next:** [Worker Node Commands →](worker.md)
> **Back to:** [Documentation Index →](../README.md#-documentation-index)

