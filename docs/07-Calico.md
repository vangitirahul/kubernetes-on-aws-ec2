# Chapter 07: Calico CNI Installation

> **Objective:** Install Calico as the Container Network Interface (CNI) plugin to enable pod networking, making the node Ready and CoreDNS operational.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Install Calico CNI for pod-to-pod networking |
| **Prerequisites** | Running control plane from [Chapter 06](06-Control-Plane.md) |
| **Background Concepts** | CNI, overlay networking, BGP, Calico architecture |
| **Architecture** | Calico components and data flow |
| **Step-by-Step** | Download manifest, apply to cluster, verify |
| **Verification** | Node Ready, CoreDNS running, pod networking |
| **Common Mistakes** | Wrong version, CIDR mismatch, missing resources |
| **Troubleshooting** | Calico pods stuck, networking issues |
| **Best Practices** | Version compatibility, resource sizing, network policies |
| **Next Chapter** | Worker Node Joining |

---

## 🎯 Objective

By the end of this chapter, you will:

1. ✅ Understand **what a CNI plugin is** and why Kubernetes needs one
2. ✅ Understand **Calico's architecture** (BGP, overlay, iptables)
3. ✅ Install **Calico** as the cluster CNI
4. ✅ Verify **node becomes Ready**
5. ✅ Verify **CoreDNS starts running**
6. ✅ Test **pod-to-pod networking**

---

## 📝 Prerequisites

| Requirement | Reference | Status |
|-------------|-----------|--------|
| Control plane initialized | [Chapter 06](06-Control-Plane.md) | ✅ |
| kubeconfig set up | [Chapter 06 — Step 4](06-Control-Plane.md#step-4-set-up-kubeconfig) | ✅ |
| Node is NotReady (expected) | `kubectl get nodes` | ✅ |

---

## 🧠 Background Concepts

### What is a CNI Plugin?

The **Container Network Interface (CNI)** is a specification that defines how container runtimes configure networking. A CNI plugin:

- Allocates **IP addresses** to pods
- Sets up **network interfaces** (veth pairs)
- Configures **routing** between pods across nodes
- Enforces **network policies** (firewall rules)

```mermaid
graph TB
    subgraph "Without CNI"
        POD1[Pod A<br/>No IP]
        POD2[Pod B<br/>No IP]
        POD1 -.-|Can't communicate| POD2
    end
    
    subgraph "With CNI (Calico)"
        POD3[Pod A<br/>10.244.1.2]
        POD4[Pod B<br/>10.244.2.2]
        POD3 -->|Calico network| POD4
    end
    
    style Without CNI fill:#f44336,color:white
    style With CNI fill:#4CAF50,color:white
```

### Why Kubernetes Needs a CNI

```mermaid
sequenceDiagram
    participant K as kubelet
    participant CRI as ContainerD
    participant CNI as Calico CNI
    participant POD as Pod
    
    K->>CRI: Create pod
    CRI->>CNI: ADD pod to network
    CNI->>CNI: Allocate IP from pool
    CNI->>CNI: Create veth pair
    CNI->>CNI: Configure routes
    CNI->>CNI: Set up iptables
    CNI-->>CRI: Pod has IP: 10.244.1.2
    CRI-->>K: Pod ready
```

### Calico Architecture

Calico is a **CNI plugin** that provides both networking and network policy enforcement. It uses:

| Technology | Purpose | Alternatives |
|------------|---------|--------------|
| **BGP (Border Gateway Protocol)** | Route distribution between nodes | Flannel (overlay only) |
| **IPIP or VXLAN overlay** | Encapsulation for cross-node traffic | Weave, Cilium |
| **iptables / eBPF** | Network policy enforcement | Cilium (eBPF native) |
| **etcd or Kubernetes API** | Data store for network state | Kubernetes API (default) |

### How Calico Works

```mermaid
graph TB
    subgraph "Calico Architecture"
        subgraph "Control Plane"
            CALICOCTL[calicoctl]
            TYPHA[calico-typha<br/>Optional scale proxy]
        end
        
        subgraph "Node 1"
            CALICONODE1[calico-node<br/>DaemonSet]
            FELIX1[Felix Agent]
            BIRD1[BIRD BGP daemon]
            CONF1[confd]
            
            FELIX1 -->|iptables| KERNEL1[Kernel]
            BIRD1 -->|BGP| BIRD2
        end
        
        subgraph "Node 2"
            CALICONODE2[calico-node<br/>DaemonSet]
            FELIX2[Felix Agent]
            BIRD2[BIRD BGP daemon]
            CONF2[confd]
            
            FELIX2 -->|iptables| KERNEL2[Kernel]
        end
    end
    
    subgraph "Data Flow: Pod to Pod"
        SRC[Pod A<br/>10.244.1.2] -->|veth| LINUX1[Linux Bridge/NIC]
        LINUX1 -->|IPIP Tunnel| AWS_NET[AWS Network]
        AWS_NET --> LINUX2[Linux Bridge/NIC]
        LINUX2 -->|veth| DST[Pod B<br/>10.244.2.2]
    end
    
    style FELIX1 fill:#2962FF,color:white
    style FELIX2 fill:#2962FF,color:white
    style BIRD1 fill:#FF9900,color:white
    style BIRD2 fill:#FF9900,color:white
```

**Calico Components:**

| Component | Function | Deployment |
|-----------|----------|------------|
| **calico-node** | Main daemon (Felix + BIRD + confd) | DaemonSet (runs on every node) |
| **calico-kube-controllers** | Policy + endpoint controllers | Deployment |
| **calico-typha** | Scale proxy (reduces API server load) | Optional Deployment |
| **Felix** | Programs iptables rules for endpoints | Inside calico-node |
| **BIRD** | BGP daemon for route distribution | Inside calico-node |

### Why Calico Instead of Flannel or Weave?

| Feature | Calico | Flannel | Weave |
|---------|--------|---------|-------|
| **Network Policies** | ✅ Full support | ❌ Not supported | ✅ Basic |
| **Performance** | ⚡ High (iptables/eBPF) | Moderate (overlay) | Moderate (overlay) |
| **BGP Routing** | ✅ Native | ❌ | ❌ |
| **Encapsulation** | IPIP/VXLAN (optional) | VXLAN, host-gw | VXLAN |
| **Scalability** | 1000+ nodes | 100+ nodes | 100+ nodes |
| **Complexity** | Medium | Low | Low |
| **Production Use** | ✅ Very common | ✅ Common | Niche |

> 💡 **Why we chose Calico:** Network Policies are critical for production Kubernetes. Flannel doesn't support them. Calico gives us both networking AND security policy in one solution.

---

## 🏗 Architecture Diagram

### Pod Networking with Calico

```mermaid
graph TB
    subgraph "Master Node (10.0.1.10)"
        POD_M[Pod: 10.244.1.2]
        VETH_M[veth0]
        CALICO_M[calico-node]
        
        POD_M --> VETH_M
        VETH_M --> CALICO_M
    end
    
    subgraph "Worker Node 1 (10.0.2.10)"
        POD_W1[Pod: 10.244.2.2]
        VETH_W1[veth0]
        CALICO_W1[calico-node]
        
        POD_W1 --> VETH_W1
        VETH_W1 --> CALICO_W1
    end
    
    subgraph "Worker Node 2 (10.0.2.11)"
        POD_W2[Pod: 10.244.3.2]
        VETH_W2[veth0]
        CALICO_W2[calico-node]
        
        POD_W2 --> VETH_W2
        VETH_W2 --> CALICO_W2
    end
    
    CALICO_M -->|BGP| CALICO_W1
    CALICO_M -->|BGP| CALICO_W2
    
    style POD_M fill:#4CAF50,color:white
    style POD_W1 fill:#4CAF50,color:white
    style POD_W2 fill:#4CAF50,color:white
    style CALICO_M fill:#2962FF,color:white
    style CALICO_W1 fill:#2962FF,color:white
    style CALICO_W2 fill:#2962FF,color:white
```

---

## 📝 Step-by-Step Guide

### Step 1: Download the Calico Manifest

```bash
# SSH into master node
ssh k8s-master

# Download the Calico manifest
curl -O https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml

# Check file size
ls -lh calico.yaml
# Expected: -rw-rw-r-- 1 ubuntu ubuntu 280K Jan 15 10:35 calico.yaml
```

> 💡 **Why download first?** Downloading the manifest gives you a chance to review and modify it before applying. This is a best practice — never apply manifests you haven't reviewed.

### Step 2: Examine the Manifest (Optional but Recommended)

```bash
# Look at the ConfigMap section
grep -A 30 "kind: ConfigMap" calico.yaml | head -35

# Look for the CIDR setting
grep -i "cidr\|CALICO_IPV4POOL_CIDR" calico.yaml

# Expected (default is 192.168.0.0/16):
# - name: CALICO_IPV4POOL_CIDR
#   value: "192.168.0.0/16"

# But we specified --pod-network-cidr=10.244.0.0/16 in kubeadm init
# Calico automatically detects the pod CIDR from the cluster config
```

**Understanding the Calico Manifest Sections:**

| Section | Purpose |
|---------|---------|
| **Namespace** | Creates `calico-system` namespace |
| **ServiceAccount** | RBAC permissions for Calico |
| **ConfigMap** | Calico configuration (typha, etc.) |
| **DaemonSet** | calico-node on every node |
| **Deployment** | calico-kube-controllers |
| **K8S API access** | RBAC ClusterRoles and Bindings |

### Step 3: Apply Calico to the Cluster

```bash
# Apply the Calico manifest
kubectl apply -f calico.yaml

# Expected output (many resources created):
# namespace/calico-system created
# serviceaccount/calico-node created
# serviceaccount/calico-kube-controllers created
# configmap/calico-config created
# customresourcedefinition.apiextensions.k8s.io/felixconfigurations.crd.projectcalico.org created
# customresourcedefinition.apiextensions.k8s.io/ipamblocks.crd.projectcalico.org created
# ...
# daemonset.apps/calico-node created
# deployment.apps/calico-kube-controllers created
```

**What `kubectl apply -f` does:**
1. Sends the manifest YAML to the API server
2. API server validates the resources
3. Creates all resources (Namespace, ServiceAccount, DaemonSet, etc.)
4. kubelet on each node picks up the DaemonSet and starts calico-node pods

> ⚡ **This is the magic moment:** Calico pods will start, configure networking, and the node should become Ready within 1-2 minutes.

### Step 4: Watch Calico Pods Start

```bash
# Watch Calico pods being created
kubectl get pods -n calico-system --watch

# You'll see:
# NAME                                       READY   STATUS              RESTARTS   AGE
# calico-kube-controllers-xxxxxxxxxx-yyyyy   0/1     ContainerCreating   0          5s
# calico-node-xxxxx                          0/1     Init:0/1           0          5s
# calico-node-xxxxx                          0/1     PodInitializing     0          20s
# calico-node-xxxxx                          1/1     Running             0          30s
# calico-kube-controllers-xxxxxxxxxx-yyyyy   1/1     Running             0          35s

# Press Ctrl+C to stop watching

# Verify all pods are Running
kubectl get pods -n calico-system

# Expected:
# NAME                                       READY   STATUS    RESTARTS   AGE
# calico-kube-controllers-5d8d8c5d8f-abcde   1/1     Running   0          1m
# calico-node-7x8x9                          1/1     Running   0          1m
```

### Step 5: Verify Node Becomes Ready

```bash
# Watch the node status
kubectl get nodes --watch

# You'll see:
# NAME         STATUS     ROLES           AGE     VERSION
# k8s-master   NotReady   control-plane   5m      v1.28.3  ← Before Calico
# k8s-master   Ready      control-plane   5m      v1.28.3  ← After Calico! 🎉

# Press Ctrl+C to stop watching

# Show detailed node info
kubectl get nodes -o wide

# Expected:
# NAME         STATUS   ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP
# k8s-master   Ready    control-plane   5m    v1.28.3   10.0.1.10     <none>
```

### Step 6: Check CoreDNS Status

```bash
# CoreDNS should now be Running
kubectl get pods -n kube-system

# Expected:
# NAME                                       READY   STATUS    RESTARTS   AGE
# coredns-5dd5756b68-7h8ng                   1/1     Running   0          5m     ← Now Running!
# coredns-5dd5756b68-9k2rn                   1/1     Running   0          5m     ← Now Running!
# etcd-k8s-master                            1/1     Running   0          5m
# kube-apiserver-k8s-master                  1/1     Running   0          5m
# kube-controller-manager-k8s-master         1/1     Running   0          5m
# kube-proxy-8v7xm                           1/1     Running   0          5m
# kube-scheduler-k8s-master                  1/1     Running   0          5m
```

### Step 7: Test Pod Networking

```bash
# Create a test pod
kubectl run test-pod --image=nginx --restart=Never

# Wait for it to be Running
kubectl get pods test-pod --watch

# Get the pod's IP address
kubectl get pod test-pod -o wide

# Expected:
# NAME       READY   STATUS    RESTARTS   AGE   IP             NODE
# test-pod   1/1     Running   0          1m    10.244.1.193   k8s-master

# Note: Pod IP is in the 10.244.0.0/16 range!

# Test DNS resolution
kubectl exec test-pod -- nslookup kubernetes.default.svc.cluster.local

# Expected:
# Server:    10.96.0.10
# Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local
# Name:      kubernetes.default.svc.cluster.local
# Address 1: 10.96.0.1 kubernetes.default.svc.cluster.local

# Clean up
kubectl delete pod test-pod
```

### Step 8: Verify Complete Cluster Health

```bash
# Full cluster status
kubectl get all -n kube-system
kubectl get all -n calico-system

# Check Calico IP pool
kubectl describe ippools.crd.projectcalico.org

# Verify node conditions
kubectl describe node k8s-master | grep -A5 Conditions

# Expected:
# Conditions:
#   Type                 Status  LastHeartbeatTime...
#   NetworkUnavailable   False   ...   ← Network is configured!
#   Ready                True    ...   ← Node is Ready!
```

---

## ✅ Verification Checklist

| # | Check | Command | Expected | Status |
|---|-------|---------|----------|--------|
| 1 | **Node Ready** | `kubectl get nodes` | `Ready` | ⬜ |
| 2 | **Calico pods** | `kubectl get pods -n calico-system` | All `Running` | ⬜ |
| 3 | **CoreDNS running** | `kubectl get pods -n kube-system \| grep coredns` | `Running` | ⬜ |
| 4 | **Pod IP in correct range** | `kubectl run test --image=nginx --restart=Never -- kubectl get pod test -o wide` | IP starts with `10.244.` | ⬜ |
| 5 | **DNS working** | `kubectl exec test-pod -- nslookup kubernetes` | Resolves `10.96.0.1` | ⬜ |
| 6 | **NetworkUnavailable=False** | `kubectl describe node k8s-master \| grep NetworkUnavailable` | `False` | ⬜ |
| 7 | **IPTables rules** | `sudo iptables -L -n -t nat \| grep KUBE` | KUBE-SERVICES chain exists | ⬜ |

---

## ❌ Common Mistakes

| Mistake | Symptom | Solution |
|---------|---------|----------|
| **Wrong Calico version** | Calico pods CrashLoopBackOff | Use Calico v3.26+ for K8s 1.28 |
| **CIDR mismatch** | Pods get wrong IP or no IP | Ensure `--pod-network-cidr` matches Calico IP pool |
| **Missing network plugin** | Node stays NotReady | Verify `kubectl apply -f calico.yaml` succeeded |
| **RBAC issues** | Calico can't list resources | Check Calico service account permissions |
| **Firewall blocking** | BGP peering fails | Allow port 179 (BGP) in security group |
| **Dual-stack issues** | IPv6/IPv4 confusion | Use single-stack IPv4 for simplicity |
| **Insufficient resources** | Calico pods OOMKilled | t2.micro has limited memory; watch with `kubectl top` |

---

## 🔧 Troubleshooting

### Issue: Node Stays NotReady After Calico Installation

**Symptom:**
```bash
kubectl get nodes
# NAME         STATUS     ROLES
# k8s-master   NotReady   control-plane
```

**Diagnosis:**
```bash
# Check node conditions
kubectl describe node k8s-master | grep -A10 Conditions

# Check Calico pod logs
kubectl logs -n calico-system daemonset/calico-node

# Check if Calico pods are running
kubectl get pods -n calico-system

# Check kubelet logs
sudo journalctl -u kubelet --no-pager -n 50 | grep -i calico
```

**Resolution:**
```bash
# Re-apply Calico manifest (sometimes needed)
kubectl delete -f calico.yaml
kubectl apply -f calico.yaml

# Or check if IP pool needs manual creation
cat <<EOF | kubectl apply -f -
apiVersion: crd.projectcalico.org/v1
kind: IPPool
metadata:
  name: default-ipv4-ippool
spec:
  cidr: 10.244.0.0/16
  ipipMode: Always
  natOutgoing: true
EOF
```

### Issue: Calico Pods in CrashLoopBackOff

**Symptom:**
```bash
kubectl get pods -n calico-system
# calico-node-xxxxx   0/1   CrashLoopBackOff
```

**Diagnosis:**
```bash
# Check pod logs
kubectl logs -n calico-system calico-node-xxxxx

# Common error: "Failed to auto-detect host address"
# Fix: Set IP_AUTODETECTION_METHOD explicitly
kubectl set env daemonset/calico-node -n calico-system IP_AUTODETECTION_METHOD=interface=eth0
```

**Resolution:**
```bash
# Edit the Calico DaemonSet to add autodetection
kubectl edit daemonset/calico-node -n calico-system

# Add env var:
# - name: IP_AUTODETECTION_METHOD
#   value: interface=eth0

# Or use the AWS ENI label
# - name: IP_AUTODETECTION_METHOD
#   value: can-reach=8.8.8.8
```

### Issue: CoreDNS Stays Pending After Calico

**Symptom:**
```bash
kubectl get pods -n kube-system | grep coredns
# coredns-xxx   0/1   Pending
```

**Diagnosis:**
```bash
# Check why it's pending
kubectl describe pod -n kube-system coredns-xxx

# Likely: "0/1 nodes are available: 1 node(s) had untolerated taint"
# This means the control plane taint is blocking it
# But CoreDNS has tolerations — so this shouldn't happen
```

**Resolution:**
```bash
# Check if Calico is actually running
kubectl get pods -n calico-system

# Remove the control plane taint (not recommended, but works for debugging)
kubectl taint nodes --all node-role.kubernetes.io/control-plane-

# Or restart kubelet
sudo systemctl restart kubelet
```

---

## ✅ Best Practices

| Practice | Implementation | Why |
|----------|---------------|-----|
| **Version compatibility** | Check Calico docs for K8s version | Prevents compatibility issues |
| **IPIP mode** | Use IPIP for AWS (default) | Works across VPC subnets |
| **Network Policies** | Enable after basic networking | Security isolation |
| **Typha proxy** | Enable for clusters >50 nodes | Reduces API server load |
| **IP autodetection** | Set explicitly for AWS | Prevents wrong IP detection |
| **Resource limits** | Set CPU/memory for calico-node | Stability under load |
| **Regular updates** | Update Calico with cluster | Bug fixes and security patches |

---

## 📝 FAQ

**Q: Why did the node become Ready immediately after Calico was installed?**
A: Calico creates a network interface for pods and programs iptables rules. When kubelet detects that the network is configured (via the CNI plugin), it removes the `NetworkUnavailable` condition, and the node transitions to Ready state.

**Q: What happens to existing pods when Calico is installed?**
A: Existing pods (like CoreDNS) are already in the Pending state. Once Calico configures the network, CoreDNS automatically gets scheduled and starts running.

**Q: Can I use a different CNI plugin like Flannel?**
A: Yes, but Flannel doesn't support Network Policies. Calico is recommended for production. You can use Flannel for simple clusters, but you'll lose security policy features.

**Q: Does Calico replace kube-proxy?**
A: No, but Calico can replace kube-proxy's iptables rules in some configurations. By default, they work together — kube-proxy handles Service networking, Calico handles pod networking.

**Q: Is Calico free for production use?**
A: Yes, Calico is open source (Apache 2.0 license). Only Calico Enterprise (with advanced features) requires a license.

---

## 🎯 Interview Questions

**Q1: What is a CNI plugin and why does Kubernetes need one?**

<details>
<summary>Click for Answer</summary>

A CNI plugin implements the Container Network Interface specification, providing network connectivity for pods. Kubernetes needs a CNI plugin because:
1. **Pod IP allocation**: Each pod needs a unique IP address across the cluster
2. **Cross-node networking**: Pods on different nodes must communicate
3. **Network policy enforcement**: Firewall rules for pod traffic
4. **Interface management**: Creating/deleting veth pairs for each pod

Without a CNI plugin, pods can't communicate and remain in NotReady state.
</details>

**Q2: Explain how Calico achieves pod-to-pod networking across nodes.**

<details>
<summary>Click for Answer</summary>

Calico uses a combination of techniques:
1. **BGP route distribution**: Each node runs BIRD (BGP daemon) that advertises the pod CIDRs to other nodes via BGP peering
2. **IPIP encapsulation**: Pod IPs are encapsulated in IPIP tunnels when crossing node boundaries (works across different subnets/VPCs)
3. **Felix iptables management**: Each node runs Felix that programs iptables rules for:
   - Pod network interface creation
   - NAT rules for outgoing traffic
   - Network policy rules for security

When Pod A (node 1, IP 10.244.1.2) sends to Pod B (node 2, IP 10.244.2.2):
1. Packet goes through veth to node's eth0
2. Node's routing table (populated by BIRD) sends it via IPIP tunnel
3. IPIP tunnel encapsulates original packet in outer IP header
4. Node 2 receives, decapsulates, routes to Pod B
</details>

**Q3: What is BGP and why does Calico use it?**

<details>
<summary>Click for Answer</summary>

BGP (Border Gateway Protocol) is the protocol used by internet routers to exchange routing information. Calico uses BGP to:
1. **Distribute pod routes**: Each node advertises its pod CIDR to other nodes
2. **Direct routing**: No overlay overhead (in pure BGP mode)
3. **Dynamic topology**: Nodes automatically discover and peer with each other
4. **Scalability**: Can scale to thousands of nodes using route reflectors

BGP is a departure from overlay-based CNIs (Flannel, Weave) and provides better performance at the cost of more complex setup in some environments.
</details>

**Q4: What's the difference between IPIP and VXLAN encapsulation?**

<details>
<summary>Click for Answer</summary>

Both IPIP and VXLAN are tunneling protocols:

| Feature | IPIP | VXLAN |
|---------|------|-------|
| **Header overhead** | 20 bytes (simple IP header) | 50 bytes (UDP + VXLAN header) |
| **MTU requirement** | 1480 bytes | 1450 bytes |
| **Performance** | Slightly better | Slightly worse |
| **Protocol** | IP Protocol 4 | UDP port 8472 |
| **AWS support** | ✅ Works in VPC | ✅ Works in VPC |

Calico defaults to IPIP on AWS. VXLAN is better in environments that block IP Protocol 4.
</details>

**Q5: How do Kubernetes Network Policies work with Calico?**

<details>
<summary>Click for Answer</summary>

Network Policies are Kubernetes resources that define firewall rules for pods:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
spec:
  podSelector:
    matchLabels:
      app: frontend
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: ingress
    ports:
    - port: 80
```

Calico's Felix agent translates these into iptables rules:
1. Each pod is assigned an "endpoint" in Calico
2. NetworkPolicy rules are converted to iptables chains
3. Packets are filtered at the node level before reaching pods
4. Default policy: allow all (if no policies, traffic is allowed)
5. Once any policy applies to a pod, default becomes deny

Calico also extends Kubernetes Network Policies with:
- GlobalNetworkPolicy (cluster-wide)
- GlobalNetworkSet (external CIDRs)
- Service-based policies
</details>

---

## 📚 Summary

In this chapter, you've enabled pod networking and made your cluster functional:

| Task | Details | Status |
|------|---------|--------|
| **Calico installed** | CNI plugin deployed as DaemonSet | ✅ |
| **Node Ready** | Master node now in Ready state | ✅ |
| **CoreDNS running** | Cluster DNS operational | ✅ |
| **Pod networking working** | Pods get IPs in 10.244.0.0/16 range | ✅ |
| **DNS resolution working** | nslookup resolves cluster services | ✅ |
| **Calico components** | calico-node, calico-kube-controllers running | ✅ |

**Before vs After Calico:**

| Metric | Before Calico | After Calico |
|--------|---------------|--------------|
| Node Status | `NotReady` | `Ready` |
| CoreDNS | `Pending` | `Running` |
| Pod IPs | None | 10.244.x.x |
| DNS | Not available | Working (10.96.0.10) |
| Pod-to-pod | Broken | Working |
| Network Policies | N/A | Available |

---

## ➡️ Next Chapter

**[08 — Worker Node](08-Worker-Node.md)**: Join worker nodes to the cluster and verify multi-node functionality.

---

## 🔗 Cross-References

- [Chapter 06: Control Plane](06-Control-Plane.md) — Prerequisite initialization
- [Chapter 08: Worker Node](08-Worker-Node.md) — Next step: add worker nodes
- [Chapter 10: Services](10-Services.md) — Exposing applications
- [Chapter 12: Troubleshooting](12-Troubleshooting.md) — Network issue resolution
- [Command Reference: Master Node](../commands/master.md#6--calico-cni-installation)
- [Troubleshooting Guide](12-Troubleshooting.md)

