# Chapter 13: Best Practices

> **Objective:** Learn production-ready Kubernetes best practices — security, resource management, cluster maintenance, and operational excellence.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Implement production-grade Kubernetes practices |
| **Prerequisites** | Understanding from previous chapters |
| **Security** | RBAC, Network Policies, secrets management |
| **Resource Management** | Requests, limits, quotas |
| **Cluster Maintenance** | Upgrades, backups, monitoring |
| **Application Best Practices** | Pod design, config management |
| **Operational Excellence** | Logging, monitoring, alerting |

---

## 🎯 Objective

By the end of this chapter, you will understand:

1. ✅ **Security best practices** for Kubernetes
2. ✅ **Resource management** strategies
3. ✅ **Cluster maintenance** procedures
4. ✅ **Application design** best practices
5. ✅ **Monitoring and observability** setup

---

## 🔒 Security Best Practices

### 1. RBAC (Role-Based Access Control)

```yaml
# Principle of least privilege - example RBAC
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: development
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods", "pods/log"]
  verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: development
subjects:
- kind: User
  name: developer
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

**RBAC Best Practices:**
| Practice | Implementation |
|----------|---------------|
| Least privilege | Grant minimum permissions needed |
| Namespace isolation | Use Roles (namespace-scoped) instead of ClusterRoles |
| Service accounts | One per application, not shared |
| Regular audits | `kubectl auth can-i --list` to check permissions |
| Avoid cluster-admin | Only for cluster operators |

### 2. Network Policies

```yaml
# Default deny all ingress traffic
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
spec:
  podSelector: {}
  policyTypes:
  - Ingress
---
# Allow frontend to backend communication
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend
spec:
  podSelector:
    matchLabels:
      app: backend
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - port: 80
```

### 3. Secrets Management

```yaml
# ❌ Bad practice - hardcoded secrets
apiVersion: v1
kind: Pod
metadata:
  name: bad-pod
spec:
  containers:
  - env:
    - name: DB_PASSWORD
      value: "password123"     # NEVER do this!

# ✅ Good practice - use Secrets
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  password: cGFzc3dvcmQxMjM=  # base64 encoded
---
apiVersion: v1
kind: Pod
metadata:
  name: good-pod
spec:
  containers:
  - env:
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: db-credentials
          key: password
```

> ⚠️ **Warning:** `base64` is not encryption! Use external secrets management (HashiCorp Vault, AWS Secrets Manager, Sealed Secrets) for production.

### 4. Pod Security Standards

```yaml
# Pod Security Admission (PSA) - v1.25+
apiVersion: v1
kind: Namespace
metadata:
  name: production
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: baseline
    pod-security.kubernetes.io/warn: restricted
```

---

## 📊 Resource Management

### 1. Resource Requests and Limits

```yaml
# ✅ Good resource configuration
resources:
  requests:
    cpu: "250m"        # Guaranteed minimum: 1/4 CPU
    memory: "256Mi"    # Guaranteed minimum: 256 MB
  limits:
    cpu: "500m"        # Maximum: 1/2 CPU
    memory: "512Mi"    # Maximum: 512 MB
```

**Resource Guidelines:**

| Workload Type | CPU Request/Limit | Memory Request/Limit |
|---------------|-------------------|---------------------|
| Web server | 100m / 200m | 128Mi / 256Mi |
| API server | 250m / 500m | 256Mi / 512Mi |
| Data processing | 500m / 1000m | 512Mi / 1Gi |
| Database | 500m / 1000m | 1Gi / 2Gi |

### 2. Resource Quotas

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: development
spec:
  hard:
    requests.cpu: "4"       # Total CPU requests: 4 cores
    requests.memory: "8Gi"  # Total memory requests: 8 GB
    limits.cpu: "8"         # Total CPU limits: 8 cores
    limits.memory: "16Gi"   # Total memory limits: 16 GB
    pods: "20"              # Maximum pods: 20
    services: "10"          # Maximum services: 10
    configmaps: "10"        # Maximum ConfigMaps: 10
```

### 3. Limit Ranges

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: dev-limits
  namespace: development
spec:
  limits:
  - max:
      cpu: "2"
      memory: "2Gi"
    min:
      cpu: "50m"
      memory: "64Mi"
    default:
      cpu: "200m"
      memory: "256Mi"
    defaultRequest:
      cpu: "100m"
      memory: "128Mi"
    type: Container
```

---

## 🔧 Cluster Maintenance

### 1. Backup etcd

```bash
# Backup etcd
sudo ETCDCTL_API=3 etcdctl snapshot save \
    --endpoints=https://127.0.0.1:2379 \
    --cacert=/etc/kubernetes/pki/etcd/ca.crt \
    --cert=/etc/kubernetes/pki/etcd/server.crt \
    --key=/etc/kubernetes/pki/etcd/server.key \
    /backup/etcd-snapshot-$(date +%Y%m%d).db

# Verify backup
sudo ETCDCTL_API=3 etcdctl snapshot status /backup/etcd-snapshot-$(date +%Y%m%d).db
```

**Backup Strategy:**

| Component | Method | Frequency |
|-----------|--------|-----------|
| etcd | Snapshot via etcdctl | Daily + before upgrades |
| Kubernetes manifests | Git repository | Git push |
| Application data | CSI snapshot | Application-specific |
| Certificates | Backup /etc/kubernetes/pki | After renewal |

### 2. Cluster Upgrades

```bash
# Upgrade plan
sudo kubeadm upgrade plan

# Upgrade kubeadm
sudo apt-mark unhold kubeadm
sudo apt-get update && sudo apt-get install -y kubeadm=1.29.0-1.1
sudo apt-mark hold kubeadm

# Upgrade control plane
sudo kubeadm upgrade apply v1.29.0

# Upgrade kubelet and kubectl
sudo apt-mark unhold kubelet kubectl
sudo apt-get update && sudo apt-get install -y kubelet=1.29.0-1.1 kubectl=1.29.0-1.1
sudo apt-mark hold kubelet kubectl
sudo systemctl restart kubelet
```

**Upgrade Order:**

```mermaid
graph LR
    A[Plan upgrade] --> B[Backup etcd]
    B --> C[Drain master]
    C --> D[Upgrade kubeadm]
    D --> E[Upgrade control plane]
    E --> F[Upgrade kubelet]
    F --> G[Uncordon master]
    G --> H[Upgrade workers one by one]
    
    style A fill:#4CAF50,color:white
    style H fill:#2196F3,color:white
```

### 3. Certificate Management

```bash
# Check certificate expiry
sudo kubeadm certs check-expiration

# Renew all certificates
sudo kubeadm certs renew all

# Renew specific certificate
sudo kubeadm certs renew apiserver

# Update kubeconfig after renewal
sudo cp /etc/kubernetes/admin.conf $HOME/.kube/config
```

---

## 🏗 Application Design Best Practices

### 1. Twelve-Factor App Principles

| Factor | Kubernetes Implementation |
|--------|--------------------------|
| Codebase | One deployment per microservice |
| Dependencies | Container images, explicit versions |
| Config | ConfigMaps, environment variables |
| Backing services | External via Service + Endpoints |
| Build/release/run | CI/CD pipeline, image tags |
| Processes | Stateless, horizontal scaling |
| Port binding | `containerPort`, Service |
| Concurrency | `replicas`, HPA |
| Disposability | Graceful shutdown, health probes |
| Dev/prod parity | Namespace isolation |
| Logs | stdout/stderr → logging system |
| Admin processes | Jobs, CronJobs, `kubectl exec` only for debugging |

### 2. Pod Design Patterns

```yaml
# Sidecar pattern
apiVersion: v1
kind: Pod
metadata:
  name: web-with-sidecar
spec:
  containers:
  - name: nginx
    image: nginx:alpine
    ports:
    - containerPort: 80
  - name: sidecar
    image: alpine:latest
    command: ["tail", "-f", "/var/log/nginx/access.log"]
    volumeMounts:
    - name: logs
      mountPath: /var/log/nginx
  
  volumes:
  - name: logs
    emptyDir: {}
```

### 3. Health Probes

```yaml
# Production-ready probes
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 10   # Wait for app to start
  periodSeconds: 10         # Check every 10s
  timeoutSeconds: 5         # Max response time
  failureThreshold: 3       # 3 failures = restart
  successThreshold: 1       # 1 success = healthy

readinessProbe:
  httpGet:
    path: /readyz
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
  timeoutSeconds: 3
  failureThreshold: 2

startupProbe:
  httpGet:
    path: /startupz
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 2
  failureThreshold: 30      # Give 60 seconds to start
```

---

## 📈 Monitoring & Observability

### Recommended Stack

| Component | Tool | Purpose |
|-----------|------|---------|
| Metrics | Prometheus + Metrics Server | Resource metrics |
| Dashboards | Grafana | Visualization |
| Logging | ELK/EFK (Elasticsearch, Fluentd, Kibana) | Log aggregation |
| Tracing | Jaeger | Distributed tracing |
| Alerting | AlertManager | Notification |
| Uptime | Kubernetes Dashboard | UI for cluster |

### Key Metrics to Monitor

```yaml
# Critical alerts
- Node NotReady > 5 minutes
- Pod CrashLoopBackOff
- Disk usage > 80%
- Memory pressure
- Certificate expiring < 30 days
- API server latency > 1s
- etcd leader changes
- Pending pods > 5
```

---

## ✅ Best Practices Checklist

| Category | Practice | Status |
|----------|----------|--------|
| **Security** | RBAC with least privilege | ⬜ |
| **Security** | Network Policies implemented | ⬜ |
| **Security** | Secrets in external store | ⬜ |
| **Resources** | All pods have requests/limits | ⬜ |
| **Resources** | ResourceQuotas per namespace | ⬜ |
| **Maintenance** | etcd backups configured | ⬜ |
| **Maintenance** | Upgrade plan documented | ⬜ |
| **Applications** | Health probes configured | ⬜ |
| **Applications** | Graceful shutdown | ⬜ |
| **Monitoring** | Prometheus + Grafana | ⬜ |
| **Monitoring** | Logging aggregation | ⬜ |
| **Operations** | CI/CD pipeline | ⬜ |

---

## 📚 Summary

In this chapter, you've learned production-ready best practices:

| Area | Key Takeaways | Status |
|------|---------------|--------|
| **Security** | RBAC, Network Policies, Secrets management | ✅ |
| **Resource Management** | Requests, limits, quotas | ✅ |
| **Cluster Maintenance** | Backups, upgrades, certificates | ✅ |
| **Application Design** | 12-factor, sidecars, probes | ✅ |
| **Monitoring** | Observability stack | ✅ |

---

## ➡️ Next Chapter

**[14 — Cleanup](14-Cleanup.md)**: Properly tear down your cluster and AWS resources to avoid unnecessary charges.

---

## 🔗 Cross-References

- [Chapter 07: Calico](07-Calico.md) — Network Policies
- [Chapter 12: Troubleshooting](12-Troubleshooting.md) — Issue resolution
- [Chapter 14: Cleanup](14-Cleanup.md) — Resource cleanup
- [Command Reference: Master](../commands/master.md)

