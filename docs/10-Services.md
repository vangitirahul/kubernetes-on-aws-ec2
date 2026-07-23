# Chapter 10: Kubernetes Services

> **Objective:** Expose applications using Kubernetes Services — ClusterIP, NodePort, and LoadBalancer — and understand how service networking works.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Understand and implement Kubernetes Services |
| **Prerequisites** | Running deployment from [Chapter 09](09-Deploying-Applications.md) |
| **Background Concepts** | Service types, endpoints, kube-proxy, DNS |
| **Architecture** | Service traffic flow, iptables rules |
| **Step-by-Step** | Create ClusterIP, NodePort, LoadBalancer services |
| **Verification** | Access apps via service IP, DNS, node port |
| **Common Mistakes** | Wrong selector, port mismatch, type confusion |
| **Troubleshooting** | Service not reachable, endpoint issues |
| **Best Practices** | Service naming, port conventions, headless services |
| **Next Chapter** | Scaling |

---

## 🎯 Objective

By the end of this chapter, you will:

1. ✅ Understand **Service types** and when to use each
2. ✅ Create **ClusterIP** services for internal communication
3. ✅ Create **NodePort** services for external access
4. ✅ Understand **kube-proxy** and **iptables** magic
5. ✅ Use **DNS** for service discovery
6. ✅ Create a **LoadBalancer** service

---

## 🧠 Background Concepts

### What is a Service?

A **Service** is an abstraction that defines a logical set of Pods and a policy for accessing them. Since Pods are ephemeral (they can be created/destroyed, have dynamic IPs), a Service provides a **stable endpoint** (IP + port) to access them.

```mermaid
graph TB
    subgraph "Without Service"
        CLIENT1[Client] --> POD1[Pod A<br/>10.244.1.2]
        CLIENT1 -.-|Pod crashes| X[💥]
        POD2[Pod B<br/>10.244.2.5 new IP]
        CLIENT1 -.-|New IP unknown| NO
        
        style X fill:#f44336,color:white
    end
    
    subgraph "With Service"
        CLIENT2[Client] --> SVC[Service<br/>10.96.0.1:80]
        SVC --> POD3[Pod A<br/>10.244.1.2]
        SVC --> POD4[Pod B<br/>10.244.2.5]
        POD3 -.-|Pod crashes| RESTART[New pod<br/>same label]
        RESTART --> SVC
        
        style SVC fill:#4CAF50,color:white
    end
```

### Service Types

```mermaid
graph LR
    subgraph "ClusterIP (Default)"
        CI[10.96.0.1:80] -->|Internal only| P1[Pod]
        CIC[Client in cluster] -->|Cluster DNS| CI
    end
    
    subgraph "NodePort"
        NP[NodePort<br/>30000-32767] -->|External| P2[Pod]
        EXT[External Client] -->|NodeIP:NodePort| NP
    end
    
    subgraph "LoadBalancer"
        LB[CLB/NLB] -->|Internet| P3[Pod]
        INTERNET[Internet] -->|Public IP| LB
    end
    
    style CI fill:#326CE5,color:white
    style NP fill:#FF9900,color:white
    style LB fill:#4CAF50,color:white
```

### Service Type Comparison

| Feature | ClusterIP | NodePort | LoadBalancer |
|---------|-----------|----------|--------------|
| **Accessibility** | Internal only | External (node IP) | External (public IP) |
| **Port range** | Any | 30000-32767 | Any |
| **Use case** | Microservices communication | Development, testing | Production |
| **AWS LB** | ❌ | ❌ | ✅ (NLB/ALB) |
| **Cost** | Free | Free | ~$20/month |
| **Complexity** | Simple | Simple | Moderate |

### How Service Networking Works

```mermaid
sequenceDiagram
    participant C as Client Pod
    participant DNS as CoreDNS
    participant SVC as Service IP
    participant IPT as iptables (Node)
    participant P as Target Pod
    
    C->>DNS: DNS lookup: my-service
    DNS-->>C: ClusterIP: 10.96.0.50
    
    C->>SVC: HTTP GET 10.96.0.50:80
    Note over SVC: Packet intercepted by iptables
    
    IPT->>IPT: DNAT to pod IP
    Note over IPT: iptables -t nat -A PREROUTING -d 10.96.0.50 -j DNAT --to-destination 10.244.1.2
    
    IPT->>P: Forward to pod: 10.244.1.2:80
    P-->>C: HTTP Response
    
    Note over C,P: Client sees Service IP,<br/>never knows actual pod IP
```

### kube-proxy and iptables

kube-proxy runs on every node and maintains network rules for Services:

```bash
# View kube-proxy iptables rules for Services
sudo iptables -t nat -L -n | grep KUBE-SERVICES

# Expected:
# Chain KUBE-SERVICES (2 references)
# target     prot opt source               destination
# KUBE-SVC-XXXX  tcp  --  0.0.0.0/0            10.96.0.10           /* kube-system/kube-dns:dns-tcp */
# KUBE-SVC-YYYY  tcp  --  0.0.0.0/0            10.96.0.50           /* default/nginx-service:http */
```

---

## 🏗 Architecture Diagram

### Service Traffic Flow

```mermaid
graph TB
    subgraph "Client Perspective"
        APP[Application] --> DNS[CoreDNS]
        DNS -->|kube-dns.kube-system.svc.cluster.local| SVC_IP[Service: 10.96.0.50]
    end
    
    subgraph "Node 1 (Master)"
        IPT1[iptables DNAT]
        IPT1 -->|30%| POD1[Pod: 10.244.1.2]
        IPT1 -->|30%| POD2[Pod: 10.244.1.3]
    end
    
    subgraph "Node 2 (Worker 1)"
        IPT2[iptables DNAT]
        IPT2 -->|20%| POD3[Pod: 10.244.2.2]
    end
    
    subgraph "Node 3 (Worker 2)"
        IPT3[iptables DNAT]
        IPT3 -->|20%| POD4[Pod: 10.244.3.2]
    end
    
    SVC_IP --> IPT1
    SVC_IP --> IPT2
    SVC_IP --> IPT3
    
    style POD1 fill:#4CAF50,color:white
    style POD2 fill:#4CAF50,color:white
    style POD3 fill:#4CAF50,color:white
    style POD4 fill:#4CAF50,color:white
    style SVC_IP fill:#326CE5,color:white
```

---

## 📝 Step-by-Step Guide

### Step 1: Create a Deployment (If Not Already Running)

```bash
# Create a test deployment
kubectl create deployment web-app --image=nginx:alpine --replicas=3

# Verify
kubectl get pods -l app=web-app
```

### Step 2: Create a ClusterIP Service

```bash
# Create service YAML
cat > clusterip-service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web-service
  labels:
    app: web-app
spec:
  selector:
    app: web-app
  ports:
  - port: 80            # Service port
    targetPort: 80       # Container port
    protocol: TCP
  type: ClusterIP        # Default type
EOF

# Apply the service
kubectl apply -f clusterip-service.yaml

# Verify service
kubectl get services

# Expected:
# NAME          TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
# kubernetes    ClusterIP   10.96.0.1    <none>        443/TCP   1h
# web-service   ClusterIP   10.96.0.50   <none>        80/TCP    10s

# Describe the service
kubectl describe service web-service

# Expected:
# Name:              web-service
# Namespace:         default
# Labels:            app=web-app
# Annotations:       <none>
# Selector:          app=web-app
# Type:              ClusterIP
# IP Family Policy:  SingleStack
# IP Families:       IPv4
# IP:                10.96.0.50
# IPs:               10.96.0.50
# Port:              <unset>  80/TCP
# TargetPort:        80/TCP
# Endpoints:         10.244.1.2:80, 10.244.1.3:80, 10.244.2.2:80
```

### Step 3: Test Internal Service Access

```bash
# Create a test pod to access the service
kubectl run test-pod --image=alpine:latest --restart=Never -- sleep 3600

# Access service via ClusterIP
kubectl exec test-pod -- wget -qO- http://10.96.0.50 | head -3

# Access service via DNS
kubectl exec test-pod -- wget -qO- http://web-service:80 | head -3

# Access service via full DNS name
kubectl exec test-pod -- wget -qO- http://web-service.default.svc.cluster.local | head -3

# Expected: Nginx HTML response

# Clean up test pod
kubectl delete pod test-pod
```

### Step 4: Create a NodePort Service

```bash
cat > nodeport-service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web-nodeport
spec:
  selector:
    app: web-app
  ports:
  - port: 80
    targetPort: 80
    nodePort: 30080           # Optional: specific port (30000-32767)
  type: NodePort
EOF

kubectl apply -f nodeport-service.yaml

# Verify
kubectl get services web-nodeport

# Expected:
# NAME           TYPE       CLUSTER-IP   EXTERNAL-IP   PORT(S)        AGE
# web-nodeport   NodePort   10.96.0.51   <none>        80:30080/TCP   10s

# Get node IPs
kubectl get nodes -o wide

# Access via any node's public IP
# http://<any-node-public-ip>:30080
```

### Step 5: Access NodePort Service from Outside

```bash
# Get public IPs
MASTER_PUBLIC_IP=$(aws ec2 describe-instances \
    --filters "Name=tag:Name,Values=k8s-master" \
    --query 'Reservations[0].Instances[0].PublicIpAddress' \
    --output text)

WORKER1_PUBLIC_IP=$(aws ec2 describe-instances \
    --filters "Name=tag:Name,Values=k8s-worker-1" \
    --query 'Reservations[0].Instances[0].PublicIpAddress' \
    --output text)

# Test from your local machine
curl http://$MASTER_PUBLIC_IP:30080
curl http://$WORKER1_PUBLIC_IP:30080

# Expected: Nginx HTML (from any node IP!)
```

> ⚠️ **Security:** Ensure your security group allows inbound traffic on NodePort range (30000-32767). We configured this in [Chapter 02](02-AWS-Architecture.md#step-5-create-security-groups).

### Step 6: Create a LoadBalancer Service

```bash
cat > loadbalancer-service.yaml << 'EOF'
apiVersion: v1
kind: Service
metadata:
  name: web-lb
spec:
  selector:
    app: web-app
  ports:
  - port: 80
    targetPort: 80
  type: LoadBalancer
EOF

kubectl apply -f loadbalancer-service.yaml

# Watch for the Load Balancer to be provisioned
kubectl get services web-lb --watch

# Expected (after ~2 minutes):
# NAME     TYPE           CLUSTER-IP   EXTERNAL-IP    PORT(S)        AGE
# web-lb   LoadBalancer   10.96.0.52   a1234-5678...  80:30123/TCP   2m

# Get the Load Balancer hostname
kubectl get service web-lb -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'

# Test from your local machine
curl http://<LOAD_BALANCER_HOSTNAME>
```

> 💡 **Note:** AWS provisions an actual Classic Load Balancer, which incurs costs (~$20/month). Delete it when not in use.

### Step 7: Service Discovery with DNS

```bash
# Create a second deployment that connects to the first
kubectl create deployment backend --image=nginx:alpine --replicas=2

# Test DNS resolution
kubectl run dns-test --image=alpine:latest --restart=Never -- sleep 3600

kubectl exec dns-test -- nslookup web-service

# Expected:
# Server:    10.96.0.10
# Address 1: 10.96.0.10 kube-dns.kube-system.svc.cluster.local
# 
# Name:      web-service
# Address 1: 10.96.0.50 web-service.default.svc.cluster.local

# DNS naming convention:
# <service-name>.<namespace>.svc.cluster.local
# web-service.default.svc.cluster.local
```

### Step 8: Verify Endpoints

```bash
# List endpoints
kubectl get endpoints web-service

# Expected:
# NAME          ENDPOINTS                                            AGE
# web-service   10.244.1.2:80,10.244.1.3:80,10.244.2.2:80           30m

# When pods change, endpoints update automatically
kubectl delete pod -l app=web-app --force
# ...wait for new pods...
kubectl get endpoints web-service
# Endpoints updated without any action needed!
```

### Step 9: Clean Up

```bash
# Delete all services
kubectl delete -f loadbalancer-service.yaml
kubectl delete -f nodeport-service.yaml
kubectl delete -f clusterip-service.yaml

# Delete deployments
kubectl delete deployment web-app backend

# Verify
kubectl get services
kubectl get pods
```

---

## 📊 Service Configuration Reference

### Complete Service YAML Template

```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
  labels:
    app: my-app
    tier: frontend
spec:
  type: ClusterIP          # ClusterIP, NodePort, LoadBalancer, ExternalName
  selector:
    app: my-app            # Label selector for target pods
    tier: frontend           # Multiple labels require ALL to match
  ports:
  - name: http
    port: 80               # Service port
    targetPort: 8080       # Container port (can be string for named port)
    nodePort: 30080        # NodePort (only for NodePort/LoadBalancer)
    protocol: TCP          # TCP, UDP, or SCTP
  - name: https
    port: 443
    targetPort: 8443
  externalTrafficPolicy: Local  # Preserve client IP (only NodePort/LB)
  sessionAffinity: ClientIP     # Route same client to same pod
  sessionAffinityConfig:
    clientIP:
      timeoutSeconds: 10800     # 3 hours
```

### Port Configuration Matrix

| Service Field | HTTP API | Web App | Database | Notes |
|---------------|----------|---------|----------|-------|
| `port` | 80 | 80 | 5432 | Service port |
| `targetPort` | 8080 | 80 | 5432 | Container port |
| `nodePort` | 30080 | 30080 | 30432 | 30000-32767 range |
| `protocol` | TCP | TCP | TCP | UDP for DNS |

---

## ✅ Verification Checklist

| # | Check | Command | Expected | Status |
|---|-------|---------|----------|--------|
| 1 | **ClusterIP created** | `kubectl get svc web-service` | CLUSTER-IP assigned | ⬜ |
| 2 | **Endpoints populated** | `kubectl get endpoints web-service` | Pod IPs listed | ⬜ |
| 3 | **Internal DNS works** | `kubectl run test --image=alpine -- sleep 3600 && kubectl exec test -- nslookup web-service` | Resolves to ClusterIP | ⬜ |
| 4 | **NodePort accessible** | `curl http://<node-ip>:30080` | Nginx response | ⬜ |
| 5 | **LoadBalancer works** | `curl http://<lb-hostname>` | Nginx response | ⬜ |
| 6 | **Endpoints update** | Delete pods, check endpoints | Automatically updated | ⬜ |

---

## ❌ Common Mistakes

| Mistake | Symptom | Solution |
|---------|---------|----------|
| **Wrong selector** | Endpoints list is empty | Match labels exactly as defined in pods |
| **Port mismatch** | Connection refused | Ensure `targetPort` matches container port |
| **NodePort out of range** | Service creation fails | Use port 30000-32767 |
| **Missing security group** | NodePort unreachable | Open port range in AWS SG |
| **Forgetting to delete LB** | AWS charges accumulate | Delete LoadBalancer service |
| **Wrong protocol** | UDP services fail | Use correct protocol (TCP vs UDP) |

---

## 🔧 Troubleshooting

### Issue: Service Has No Endpoints

**Symptom:**
```bash
kubectl get endpoints web-service
# NAME          ENDPOINTS   AGE
# web-service   <none>      1m
```

**Diagnosis:**
```bash
# Check selector matches pod labels
kubectl get service web-service -o jsonpath='{.spec.selector}'
kubectl get pods --show-labels

# Compare labels — they must match exactly
```

**Resolution:**
```bash
# Fix the service selector
kubectl edit service web-service
# Update spec.selector to match pod labels
```

### Issue: NodePort Not Accessible

**Symptom:** `curl http://<public-ip>:30080` times out.

**Diagnosis:**
```bash
# Check if NodePort service exists
kubectl get svc web-nodeport

# Check security group
aws ec2 describe-security-groups \
    --filters "Name=group-name,Values=k8s-worker-sg" \
    --query 'SecurityGroups[0].IpPermissions[?FromPort==`30080`]'
```

**Resolution:**
```bash
# Add security group rule
aws ec2 authorize-security-group-ingress \
    --group-id $WORKER_SG_ID \
    --protocol tcp \
    --port 30080 \
    --cidr 0.0.0.0/0
```

---

## ✅ Best Practices

| Practice | Implementation | Why |
|----------|---------------|-----|
| **Named ports** | `ports.name: http` | Clear intent, easier to reference |
| **Service naming** | Descriptive names | Service discovery clarity |
| **ExternalTrafficPolicy: Local** | Preserve client IP | Better logging, analytics |
| **Headless services** | `clusterIP: None` | Stateful applications (databases) |
| **Session affinity** | `sessionAffinity: ClientIP` | Stateful sessions if needed |
| **Multiple ports** | Define all ports | One service for HTTP + HTTPS |
| **Delete unused LB** | Monitor services | Avoid AWS charges |

---

## 📝 FAQ

**Q: Why does my service have a ClusterIP even when it's NodePort?**
A: NodePort actually creates two ports: ClusterIP (internal) + NodePort (external). The ClusterIP is always created.

**Q: How do I use a fixed NodePort?**
A: Set `spec.ports[].nodePort` to your desired port (must be 30000-32767 and not in use).

**Q: What's the difference between a Service and an Ingress?**
A: Services operate at Layer 4 (TCP/UDP). Ingress operates at Layer 7 (HTTP/HTTPS) and provides host/path routing, SSL termination, etc.

**Q: How does Service load balancing work?**
A: By default, kube-proxy uses iptables random selection. Each connection is randomly routed to a pod. Session affinity can make it consistent.

---

## 🎯 Interview Questions

**Q1: Explain the three main Service types and when to use each.**

<details>
<summary>Click for Answer</summary>

| Type | Use Case | Example |
|------|----------|---------|
| **ClusterIP** | Internal microservice communication | Backend API communicating with database |
| **NodePort** | Development testing, small demos | Accessing app on dev server |
| **LoadBalancer** | Production traffic | Public-facing web application |

Each type builds on the previous: NodePort includes ClusterIP, LoadBalancer includes NodePort.
</details>

**Q2: How does kube-proxy implement Service networking?**

<details>
<summary>Click for Answer</summary>

kube-proxy watches the API server for Service and Endpoint changes. It then programs the node's network rules. Modes:
1. **iptables** (default): Creates DNAT rules for each Service. Random selection per connection.
2. **IPVS**: Uses Linux IP Virtual Server. More scalable, supports more algorithms.
3. **userspace**: Legacy mode, routes through kube-proxy process.

For each Service, kube-proxy creates:
- A ClusterIP DNAT rule (map service IP to pod IP)
- NodePort rules (map node port to pod IP)
- Health check rules
</details>

**Q3: What are Endpoints and how do they work?**

<details>
<summary>Click for Answer</summary>

Endpoints are Kubernetes resources that track which pod IPs belong to a Service. When a pod matches a Service's selector:
1. Its IP and port are added to the Endpoints object
2. When the pod is deleted, its IP is removed
3. kube-proxy watches Endpoints changes and updates iptables rules

The flow: Pod (with label) → Service (selector matches) → Endpoints (track IPs) → kube-proxy (programs rules)
</details>

**Q4: What is a headless Service and when would you use it?**

<details>
<summary>Click for Answer</summary>

A headless Service has `clusterIP: None`. It doesn't get a ClusterIP or load balancing. Instead:
- DNS returns all pod IPs (A records) instead of a single ClusterIP
- Client performs its own load balancing
- Used for stateful applications (databases) where each pod needs a stable identity

Use cases: StatefulSets (Cassandra, MySQL Galera, ZooKeeper), custom service discovery.
</details>

**Q5: How does DNS-based service discovery work in Kubernetes?**

<details>
<summary>Click for Answer</summary>

CoreDNS runs as a DNS server in the cluster (Service: `kube-dns`, IP: `10.96.0.10`). For each Service, it creates DNS records:
```
<service>.<namespace>.svc.cluster.local  →  ClusterIP
```

Pods discover services using:
- **Environment variables**: `<NAME>_SERVICE_HOST`, `<NAME>_SERVICE_PORT` (set automatically)
- **DNS**: `web-service.default.svc.cluster.local` or just `web-service` (same namespace)

CoreDNS watches the API server for Service changes and updates DNS records dynamically.
</details>

---

## 📚 Summary

In this chapter, you've learned how to expose applications using Kubernetes Services:

| Task | Details | Status |
|------|---------|--------|
| **ClusterIP** | Internal service with stable IP | ✅ |
| **NodePort** | External access via node IP | ✅ |
| **LoadBalancer** | AWS load balancer integration | ✅ |
| **DNS discovery** | Service name resolution | ✅ |
| **Endpoints** | Dynamic pod tracking | ✅ |
| **Cleanup** | Resources removed | ✅ |

**Key Takeaways:**
- Services provide stable networking for ephemeral pods
- ClusterIP is for internal, NodePort for external dev, LoadBalancer for production
- kube-proxy translates Service IPs to Pod IPs via iptables
- DNS-based service discovery is built-in
- Always match selectors exactly

---

## ➡️ Next Chapter

**[11 — Scaling](11-Scaling.md)**: Scale your applications horizontally, understand pod autoscaling, and manage cluster capacity.

---

## 🔗 Cross-References

- [Chapter 09: Deploying Applications](09-Deploying-Applications.md) — Creating deployments
- [Chapter 11: Scaling](11-Scaling.md) — Advanced scaling
- [Chapter 12: Troubleshooting](12-Troubleshooting.md) — Network issues
- [Command Reference: Master](../commands/master.md)
- [AWS Architecture: Security Groups](../docs/02-AWS-Architecture.md)

