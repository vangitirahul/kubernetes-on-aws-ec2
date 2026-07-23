# Chapter 12: Troubleshooting

> **Objective:** A comprehensive guide to diagnosing and resolving the most common Kubernetes issues — from node problems to application debugging.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Resolve common Kubernetes issues systematically |
| **Prerequisites** | Running cluster from previous chapters |
| **Troubleshooting Methodology** | Systematic approach to debugging |
| **Issue Catalog** | 20+ common issues with solutions |
| **Commands Reference** | Diagnostic commands and their usage |
| **Debugging Workflow** | Step-by-step debugging processes |
| **Prevention** | How to avoid common issues |

---

## 🎯 Objective

By the end of this chapter, you will:

1. ✅ Master a **systematic troubleshooting methodology**
2. ✅ Diagnose and fix **20+ common Kubernetes issues**
3. ✅ Use **debugging commands** effectively
4. ✅ Understand **root causes** behind failures
5. ✅ Implement **prevention strategies**

---

## 🧠 Troubleshooting Methodology

### The Kubernetes Debugging Pyramid

```mermaid
graph TB
    subgraph "Debugging Approach"
        L7[Layer 7: Application<br/>Logs, crash, performance]
        L6[Layer 6: Service/Ingress<br/>DNS, routing, SSL]
        L5[Layer 5: Pod/Container<br/>Readiness, liveness, resources]
        L4[Layer 4: kubelet<br/>Node agent, registration]
        L3[Layer 3: CNI/Networking<br/>Calico, iptables, DNS]
        L2[Layer 2: Container Runtime<br/>containerd, CRI]
        L1[Layer 1: Infrastructure<br/>EC2, VPC, security groups]
    end
    
    style L1 fill:#f44336,color:white
    style L2 fill:#FF9800,color:white
    style L3 fill:#FFEB3B,color:black
    style L4 fill:#4CAF50,color:white
    style L5 fill:#2196F3,color:white
    style L6 fill:#9C27B0,color:white
    style L7 fill:#4A148C,color:white
```

**Debugging Order:** Start from the bottom (infrastructure) and work up.

### Troubleshooting Flowchart

```mermaid
graph TD
    A[Problem Detected] --> B{Is it a node issue?}
    B -->|Yes| C[Check node status<br/>kubectl get nodes]
    C --> D{Node Ready?}
    D -->|No| E[Check kubelet<br/>Check containerd<br/>Check resources]
    D -->|Yes| F{Is it a pod issue?}
    
    B -->|No| F
    
    F --> G[Check pod status<br/>kubectl get pods]
    G --> H{Pod Running?}
    H -->|No| I[kubectl describe pod<br/>kubectl logs]
    I --> J{Image Pull?}
    J -->|Yes| K[Check image name<br/>Check registry access]
    J -->|No| L{CrashLoop?}
    L -->|Yes| M[Check app logs<br/>Check probes<br/>Check resources]
    L -->|No| N{Pending?}
    N -->|Yes| O[Check resources<br/>Check taints<br/>Check scheduler]
    
    H -->|Yes| P{Network issue?}
    P -->|Yes| Q[Check services<br/>Check DNS<br/>Check Calico]
    P -->|No| R[Check application<br/>kubectl exec<br/>kubectl port-forward]
    
    style A fill:#f44336,color:white
    style R fill:#4CAF50,color:white
```

---

## 📋 Issue Catalog

### A. Node Issues

---

#### Issue 1: Node NotReady

**Symptom:**
```bash
kubectl get nodes
# NAME           STATUS     ROLES           AGE   VERSION
# k8s-master     NotReady   control-plane   1h    v1.28.3
```

**Root Cause:** kubelet can't report status to API server.

**Diagnosis:**
```bash
# Check node conditions
kubectl describe node k8s-master | grep -A10 Conditions

# Check kubelet status on the node
ssh k8s-master "sudo systemctl status kubelet"

# Check kubelet logs
ssh k8s-master "sudo journalctl -u kubelet --no-pager -n 50"

# Check containerd
ssh k8s-master "sudo systemctl status containerd"
```

**Common Causes & Resolutions:**

| Cause | Diagnosis | Resolution |
|-------|-----------|------------|
| kubelet stopped | `systemctl status kubelet` shows inactive | `sudo systemctl restart kubelet` |
| Disk full | `df -h` shows 100% | Clean up: `docker system prune` or remove old images |
| CNI not installed | No Calico pods | Install Calico from Chapter 07 |
| Resource pressure | `kubectl describe node` shows pressure | Reduce load, add resources |
| Certificate expired | `sudo kubeadm certs check-expiration` | `sudo kubeadm certs renew all` |
| Containerd down | `systemctl status containerd` shows failed | `sudo systemctl restart containerd` |

---

#### Issue 2: Node in MemoryPressure / DiskPressure

**Symptom:**
```bash
kubectl describe node k8s-worker-1 | grep Pressure
# Conditions:
#   Type                 Status  ...
#   MemoryPressure       True    ...

kubectl get nodes
# k8s-worker-1   Ready,SchedulingDisabled
```

**Root Cause:** Node has less than ~100MB free memory or disk space.

**Diagnosis:**
```bash
# Check resource usage
ssh k8s-worker-1 "free -h; df -h"

# Check what's consuming resources
ssh k8s-worker-1 "sudo crictl stats"
ssh k8s-worker-1 "sudo journalctl -u kubelet | grep -i pressure"
```

**Resolution:**
```bash
# Remove unused images
ssh k8s-worker-1 "sudo crictl rmi --prune"

# Evict pods and uncordon
kubectl drain k8s-worker-1 --ignore-daemonsets
kubectl uncordon k8s-worker-1

# For persistent issues, add more nodes or reduce pod density
```

---

#### Issue 3: Node Authentication Failure

**Symptom:**
```bash
sudo journalctl -u kubelet -n 20
# "Unauthorized" or "certificate has expired"
```

**Root Cause:** Node certificate expired or invalid.

**Resolution:**
```bash
# On the affected node
sudo kubeadm reset
# Then rejoin with fresh token
```

---

### B. Pod Issues

---

#### Issue 4: Pod in Pending State

**Symptom:**
```bash
kubectl get pods
# web-app-xxx   0/1   Pending
```

**Root Cause:** Scheduler can't find a node that meets pod requirements.

**Diagnosis:**
```bash
kubectl describe pod web-app-xxx
# Events:
#   0/3 nodes available: 1 node(s) had untolerated taint, 2 Insufficient cpu

# Check node resources
kubectl top nodes

# Check taints
kubectl describe nodes | grep Taints
```

**Resolutions:**

| Cause | Resolution |
|-------|------------|
| Insufficient CPU/memory | Reduce resource requests, add nodes |
| Taints/tolerations | Add tolerations to pod, or remove taint |
| NodeSelector mismatch | Fix `nodeSelector` labels |
| PersistentVolume not bound | Check PVC/PV status |
| Resource quota exceeded | Check `kubectl describe quota` |

---

#### Issue 5: Pod in CrashLoopBackOff

**Symptom:**
```bash
kubectl get pods
# web-app-xxx   0/1   CrashLoopBackOff
```

**Root Cause:** Container starts but keeps crashing.

**Diagnosis:**
```bash
# Check logs from current and previous instance
kubectl logs web-app-xxx
kubectl logs web-app-xxx --previous

# Check pod events
kubectl describe pod web-app-xxx

# Get exit code
kubectl get pod web-app-xxx -o jsonpath='{.status.containerStatuses[0].lastState.terminated.exitCode}'
```

**Common Exit Codes:**

| Exit Code | Meaning | Common Cause |
|-----------|---------|--------------|
| 0 | Success | App completed (not for long-running apps) |
| 1 | General error | Application error |
| 137 | SIGKILL | OOMKilled (out of memory) |
| 139 | SIGSEGV | Segmentation fault (code bug) |
| 143 | SIGTERM | Graceful shutdown |

**Resolutions:**
```bash
# Check resource limits - was it OOM killed?
kubectl get pod web-app-xxx -o yaml | grep -A5 "lastState"

# If OOMKilled: increase memory limit
kubectl edit deployment web-app
# Increase resources.limits.memory

# If app error: fix app code or configuration
# Check ConfigMap/Secret mounts
```

---

#### Issue 6: ImagePullBackOff / ErrImagePull

**Symptom:**
```bash
kubectl get pods
# web-app-xxx   0/1   ImagePullBackOff
```

**Root Cause:** Container runtime can't pull the image.

**Diagnosis:**
```bash
kubectl describe pod web-app-xxx
# Events:
#   Failed to pull image "nginx:wrong-tag": rpc error: code = NotFound

# Check image availability
sudo crictl pull nginx:wrong-tag
```

**Resolutions:**

| Cause | Resolution |
|-------|------------|
| Wrong image name/tag | Fix image name in deployment |
| Registry needs auth | Create ImagePullSecret |
| Network issue | Check internet, DNS, proxy |
| Rate limiting (Docker Hub) | Use authenticated pulls or mirror |
| Private registry cert | Add CA cert to containerd config |

---

#### Issue 7: OOMKilled

**Symptom:**
```bash
kubectl get pods
# web-app-xxx   0/1   OOMKilled
```

**Root Cause:** Container exceeded memory limit.

**Diagnosis:**
```bash
# Check memory limits
kubectl get pod web-app-xxx -o yaml | grep -A3 resources

# Check actual memory usage (before kill)
kubectl top pods | grep web-app
```

**Resolution:**
```bash
# Increase memory limit
kubectl set resources deployment/web-app --limits=memory=256Mi

# Or remove limit (not recommended for production)
# Better: set appropriate limit based on monitoring
```

---

### C. Network Issues

---

#### Issue 8: CoreDNS Stuck in Pending

**Symptom:**
```bash
kubectl get pods -n kube-system | grep coredns
# coredns-xxx   0/1   Pending
```

**Root Cause:** CNI plugin not installed.

**Resolution:**
```bash
# Install CNI (Calico)
kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.1/manifests/calico.yaml

# Or check if already installed
kubectl get pods -n calico-system
```

---

#### Issue 9: DNS Resolution Fails Inside Pods

**Symptom:**
```bash
kubectl exec test-pod -- nslookup kubernetes.default.svc
# ;; connection timed out; no servers could be reached
```

**Diagnosis:**
```bash
# Check CoreDNS pods
kubectl get pods -n kube-system -l k8s-app=kube-dns

# Check CoreDNS logs
kubectl logs -n kube-system -l k8s-app=kube-dns

# Check if CoreDNS service exists
kubectl get svc -n kube-system kube-dns

# Test DNS from node
ssh k8s-worker-1 "nslookup kubernetes.default.svc.cluster.local <cluster-dns-ip>"
```

**Resolution:**
```bash
# Restart CoreDNS
kubectl rollout restart -n kube-system deployment/coredns

# Or check CoreDNS configuration
kubectl get configmap -n kube-system coredns -o yaml
```

---

#### Issue 10: Cannot Reach Service from Another Pod

**Symptom:**
```bash
kubectl exec pod-a -- curl http://web-service:80
# curl: (7) Failed to connect to web-service port 80: Connection refused
```

**Diagnosis:**
```bash
# Verify service exists
kubectl get svc web-service

# Check endpoints
kubectl get endpoints web-service
# If endpoints empty: selector mismatch

# Check if pods are running
kubectl get pods -l app=web-app

# Check kube-proxy
kubectl get pods -n kube-system -l k8s-app=kube-proxy
```

**Resolution:**
```bash
# Fix selector
kubectl edit svc web-service
# Update spec.selector to match pod labels

# Restart kube-proxy if needed
kubectl rollout restart -n kube-system daemonset/kube-proxy
```

---

#### Issue 11: NodePort Not Accessible from Outside

**Symptom:**
```bash
curl http://<public-ip>:30080
# connection timed out
```

**Diagnosis:**
```bash
# Check security group
aws ec2 describe-security-groups \
    --filters "Name=group-name,Values=k8s-worker-sg" \
    --query 'SecurityGroups[0].IpPermissions[?FromPort>=`30000`]'

# Check NodePort assigned
kubectl get svc web-nodeport
```

**Resolution:**
```bash
# Add security group rule
aws ec2 authorize-security-group-ingress \
    --group-id $WORKER_SG_ID \
    --protocol tcp \
    --port 30000-32767 \
    --cidr 0.0.0.0/0
```

---

### D. Control Plane Issues

---

#### Issue 12: API Server Unhealthy

**Symptom:**
```bash
kubectl get nodes
# The connection to the server <ip>:6443 was refused
```

**Diagnosis:**
```bash
# Check API server pod
kubectl get pods -n kube-system | grep apiserver

# Check API server logs
ssh k8s-master "sudo crictl logs \$(sudo crictl ps --name kube-apiserver -q)"

# Check static pod manifest
ssh k8s-master "sudo cat /etc/kubernetes/manifests/kube-apiserver.yaml"
```

**Resolutions:**

| Cause | Resolution |
|-------|------------|
| etcd not available | Check etcd pod, ensure etcd is healthy |
| Certificate expired | `sudo kubeadm certs renew all` |
| Out of memory | Check node resources, add swap (no!) |
| Static manifest corrupted | Regenerate with `kubeadm init phase control-plane` |

---

#### Issue 13: etcd Unhealthy

**Symptom:**
```bash
kubectl get pods -n kube-system | grep etcd
# etcd-master   0/1   CrashLoopBackOff
```

**Diagnosis:**
```bash
# Check etcd logs
ssh k8s-master "sudo crictl logs \$(sudo crictl ps --name etcd -q)"

# Check etcd health
sudo ETCDCTL_API=3 etcdctl \
    --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    endpoint health
```

**Resolutions:**
```bash
# Check disk space (etcd requires low latency IO)
df -h /var/lib/etcd

# Defragment etcd (if fragmented)
sudo ETCDCTL_API=3 etcdctl defrag

# Restore from backup if corrupted
# sudo etcdctl snapshot restore /backup/etcd-snapshot.db
```

---

#### Issue 14: Certificate Expired

**Symptom:**
```bash
kubectl get nodes
# error: x509: certificate has expired or is not yet valid
```

**Diagnosis:**
```bash
sudo kubeadm certs check-expiration
```

**Resolution:**
```bash
# Renew all certificates
sudo kubeadm certs renew all

# Restart control plane pods
sudo systemctl restart kubelet

# Update admin kubeconfig
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
```

---

### E. Container Runtime Issues

---

#### Issue 15: ContainerD Not Running

**Symptom:**
```bash
sudo crictl ps
# FATA[0000] connect: no such file or directory
```

**Resolution:**
```bash
sudo systemctl restart containerd
sudo systemctl enable containerd
sudo systemctl status containerd
```

---

#### Issue 16: ContainerD cgroup Driver Mismatch

**Symptom:**
```bash
sudo journalctl -u kubelet | grep "cgroup"
# "cgroup driver: systemd" vs "cgroupfs"
```

**Resolution:**
```bash
# Check containerd config
grep SystemdCgroup /etc/containerd/config.toml

# If false, change to true
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
sudo systemctl restart containerd
```

---

### F. Worker Join Issues

---

#### Issue 17: Token Expired

**Symptom:**
```bash
sudo kubeadm join ...
# error: failed to request boostrap token: token id "abcdef" is invalid
```

**Resolution:**
```bash
# On master: generate new token
sudo kubeadm token create --print-join-command
# Run the output on worker
```

---

#### Issue 18: Worker Cannot Reach API Server

**Symptom:**
```bash
sudo kubeadm join ...
# error: couldn't connect to "10.0.1.10:6443": dial tcp 10.0.1.10:6443: i/o timeout
```

**Diagnosis:**
```bash
# From worker, test connectivity
ssh k8s-worker-1 "curl -k https://10.0.1.10:6443/healthz"

# Check security group
aws ec2 describe-security-groups \
    --filters "Name=group-name,Values=k8s-master-sg"
```

---

## 🛠 Diagnostic Commands Reference

### Quick Diagnostic Commands

```bash
# Cluster-level diagnostics
kubectl cluster-info                     # Basic cluster info
kubectl cluster-info dump                # Full cluster dump
kubectl get nodes -o wide                # Node details
kubectl get all --all-namespaces         # Everything in cluster

# Pod diagnostics
kubectl describe pod <pod-name>          # Full pod details
kubectl logs <pod-name>                  # Container logs
kubectl logs -f <pod-name>               # Follow logs
kubectl logs --previous <pod-name>       # Previous instance logs
kubectl exec -it <pod-name> -- /bin/sh   # Interactive shell

# Node diagnostics
kubectl describe node <node-name>        # Node details
kubectl top nodes                        # Node resource usage
kubectl top pods                         # Pod resource usage

# Network diagnostics
kubectl get svc --all-namespaces         # All services
kubectl get endpoints <svc-name>         # Service endpoints
kubectl get networkpolicies              # Network policies

# Event diagnostics
kubectl get events                       # All events
kubectl get events --sort-by='.lastTimestamp'  # Sorted events
kubectl get events -w                    # Watch events

# API diagnostics
kubectl api-resources                    # All API resources
kubectl api-versions                     # API versions
kubectl get --raw=/healthz               # API health
```

### Node-Level Diagnostic Commands

```bash
# SSH into a node and run:
sudo systemctl status kubelet            # kubelet status
sudo systemctl status containerd          # containerd status
sudo journalctl -u kubelet -f             # Follow kubelet logs
sudo journalctl -u containerd -f          # Follow containerd logs
sudo crictl ps                           # List containers
sudo crictl images                       # List images
sudo crictl stats                        # Container stats
sudo iptables -L -n -t nat               # NAT rules
ip addr show                             # Network interfaces
ip route show                            # Routing table
free -h                                  # Memory
df -h                                    # Disk space
```

---

## ✅ Prevention Strategies

| Category | Strategy | Implementation |
|----------|----------|----------------|
| **Monitoring** | Resource monitoring | Prometheus + Grafana |
| **Alerting** | Proactive alerts | AlertManager rules |
| **Backup** | etcd backups | Automated etcd snapshots |
| **Updates** | Regular updates | Plan upgrade windows |
| **Testing** | Pre-production | Staging cluster |
| **Documentation** | Runbooks | Troubleshooting guides |
| **Capacity** | Resource planning | Regular capacity reviews |
| **Security** | Regular audits | kube-bench, kube-hunter |

---

## 📚 Summary

In this chapter, you've learned:

| Area | Skills | Status |
|------|--------|--------|
| **Troubleshooting methodology** | Systematic debugging approach | ✅ |
| **Node issues** | 3 common node problems resolved | ✅ |
| **Pod issues** | 4 common pod problems resolved | ✅ |
| **Network issues** | 4 common network problems resolved | ✅ |
| **Control plane issues** | 3 critical issues resolved | ✅ |
| **Runtime issues** | 2 containerd problems resolved | ✅ |
| **Join issues** | 2 worker join problems resolved | ✅ |
| **Diagnostic commands** | Complete reference | ✅ |

**Key Takeaways:**
- Start debugging from infrastructure (bottom) up to applications (top)
- `kubectl describe` and `kubectl logs` are your primary tools
- Most issues have specific error messages that guide resolution
- Prevention through monitoring is better than reactive debugging
- Store diagnostic commands in a runbook for quick reference

---

## ➡️ Next Chapter

**[13 — Best Practices](13-Best-Practices.md)**: Production-ready configurations, security best practices, and cluster maintenance.

---

## 🔗 Cross-References

- [Chapter 06: Control Plane](06-Control-Plane.md) — Certificate management
- [Chapter 07: Calico](07-Calico.md) — Network troubleshooting
- [Chapter 08: Worker Node](08-Worker-Node.md) — Node joining issues
- [Chapter 13: Best Practices](13-Best-Practices.md) — Prevention strategies
- [Command Reference: Master](../commands/master.md)

