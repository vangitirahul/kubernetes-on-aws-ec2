# Chapter 09: Deploying Applications

> **Objective:** Deploy your first containerized applications using Kubernetes Deployments, understand pod lifecycle, and manage application updates.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Deploy, manage, and update applications on Kubernetes |
| **Prerequisites** | Multi-node cluster from [Chapter 08](08-Worker-Node.md) |
| **Background Concepts** | Pods, Deployments, ReplicaSets, rolling updates |
| **Architecture** | Deployment workflow and pod lifecycle |
| **Step-by-Step** | Create deployments, expose pods, scale, update |
| **Verification** | Application accessibility, readiness checks |
| **Common Mistakes** | Image pull errors, port mismatches, resource limits |
| **Troubleshooting** | Pod crash loops, image pull failures |
| **Best Practices** | Health probes, resource requests, declarative configs |
| **Next Chapter** | Services |

---

## 🎯 Objective

By the end of this chapter, you will:

1. ✅ Understand **Pods, ReplicaSets, and Deployments**
2. ✅ Create **declarative YAML configurations**
3. ✅ Deploy applications using **`kubectl apply`**
4. ✅ Perform **rolling updates** and **rollbacks**
5. ✅ Configure **health probes** (liveness, readiness, startup)
6. ✅ View **logs** and **debug** running containers

---

## 📝 Prerequisites

| Requirement | Reference | Status |
|-------------|-----------|--------|
| 3-node cluster running | [Chapter 08](08-Worker-Node.md) | ✅ |
| kubectl configured | [Chapter 06 — Step 4](06-Control-Plane.md#step-4-set-up-kubeconfig) | ✅ |
| Basic Docker knowledge | Know what `nginx` and `alpine` are | ⏳ |

---

## 🧠 Background Concepts

### Kubernetes Resource Hierarchy

```mermaid
graph TB
    subgraph "Kubernetes Resources"
        DEP[Deployment<br/>apiVersion: apps/v1]
        RS[ReplicaSet<br/>auto-created]
        POD[Pod<br/>smallest unit]
        CONTAINER[Container<br/>in pod]
        
        DEP -->|manages| RS
        RS -->|manages| POD
        POD -->|runs| CONTAINER
    end
    
    subgraph "Supporting Resources"
        SVC[Service<br/>networking]
        CM[ConfigMap<br/>configuration]
        SEC[Secret<br/>sensitive data]
        PVC[PersistentVolumeClaim<br/>storage]
    end
    
    DEP --> SVC
    DEP --> CM
    DEP --> SEC
    DEP --> PVC
    
    style DEP fill:#326CE5,color:white
    style RS fill:#4CAF50,color:white
    style POD fill:#FF9900,color:white
    style CONTAINER fill:#2962FF,color:white
```

### Deployment Workflow

```mermaid
sequenceDiagram
    participant A as kubectl
    participant B as API Server
    participant C as Controller Manager
    participant D as Scheduler
    participant E as kubelet
    participant F as ContainerD
    
    A->>B: kubectl apply -f deployment.yaml
    B->>B: Store Deployment in etcd
    B->>C: Watch for new Deployment
    C->>C: Create ReplicaSet
    B->>D: Pod needs scheduling
    D->>D: Find best node
    D->>B: Bind pod to node
    B->>E: Pod assigned to node
    E->>F: Pull image (nginx)
    F-->>E: Image pulled
    E->>F: Create container
    F-->>E: Container running
    E-->>B: Pod status: Running
    B-->>A: Deployment complete
```

### Pod Lifecycle

```mermaid
graph LR
    A[Pending] --> B[ContainerCreating]
    B --> C[Running]
    C --> D[Succeeded]
    C --> E[Failed]
    C --> F[CrashLoopBackOff]
    
    A --> G[PodScheduled=False]
    A --> H[Initialized=False]
    B --> I[Images being pulled]
    C --> J[All containers running]
    D --> K[Exit code 0]
    E --> L[Exit code != 0]
    F --> M[Container restarts repeatedly]
    
    style C fill:#4CAF50,color:white
    style D fill:#2196F3,color:white
    style F fill:#f44336,color:white
```

### Why Deployments Instead of Pods?

| Feature | Bare Pod | Deployment |
|---------|----------|------------|
| **Self-healing** | ❌ Pod dies, stays dead | ✅ Creates new pod |
| **Scaling** | ❌ Manual only | ✅ `kubectl scale` |
| **Rolling updates** | ❌ | ✅ Zero-downtime updates |
| **Rollback** | ❌ | ✅ `kubectl rollout undo` |
| **Replicas** | ❌ Single instance | ✅ Multiple replicas |

---

## 🏗 Architecture Diagram

### Deployment Architecture

```mermaid
graph TB
    subgraph "Deployment: nginx-deployment"
        LABEL[app: nginx]
        REPLICAS[replicas: 3]
        
        subgraph "ReplicaSet: nginx-xxxxxxxxxx"
            POD1[Pod<br/>10.244.1.2]
            POD2[Pod<br/>10.244.2.2]
            POD3[Pod<br/>10.244.3.2]
        end
        
        LABEL --> REPLICAS
        REPLICAS --> POD1
        REPLICAS --> POD2
        REPLICAS --> POD3
    end
    
    subgraph "Nodes"
        N1[k8s-master]
        N2[k8s-worker-1]
        N3[k8s-worker-2]
    end
    
    POD1 --> N1
    POD2 --> N2
    POD3 --> N3
    
    style POD1 fill:#4CAF50,color:white
    style POD2 fill:#4CAF50,color:white
    style POD3 fill:#4CAF50,color:white
    style LABEL fill:#326CE5,color:white
```

---

## 📝 Step-by-Step Guide

### Step 1: Create Your First Deployment (Imperative)

```bash
# Quick deployment using kubectl run (imperative)
kubectl create deployment nginx-deploy --image=nginx:alpine --replicas=3

# Watch pods come up
kubectl get pods --watch

# Expected:
# NAME                             READY   STATUS              RESTARTS   AGE
# nginx-deploy-xxxxxxxxxx-yyyyy    0/1     ContainerCreating   0          3s
# nginx-deploy-xxxxxxxxxx-zzzzz    0/1     ContainerCreating   0          3s
# nginx-deploy-xxxxxxxxxx-aaaaa    0/1     ContainerCreating   0          3s
# nginx-deploy-xxxxxxxxxx-yyyyy    1/1     Running             0          10s
# nginx-deploy-xxxxxxxxxx-zzzzz    1/1     Running             0          12s
# nginx-deploy-xxxxxxxxxx-aaaaa    1/1     Running             0          15s

# Check where pods are scheduled
kubectl get pods -o wide
```

### Step 2: Create a Declarative Deployment (YAML)

```bash
# Create a deployment YAML file
cat > nginx-deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
    tier: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 5
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /
            port: 80
          initialDelaySeconds: 3
          periodSeconds: 5
EOF

# Apply the deployment
kubectl apply -f nginx-deployment.yaml
```

**YAML Explanation:**

| Field | Value | Purpose |
|-------|-------|---------|
| `apiVersion: apps/v1` | API version for Deployment | Must match Kubernetes version |
| `replicas: 3` | Number of pod copies | High availability |
| `selector.matchLabels` | Which pods belong to this deployment | Links ReplicaSet to pods |
| `template.spec.containers` | Container definition | What runs in the pod |
| `resources.requests` | Minimum resources guaranteed | Scheduling decisions |
| `resources.limits` | Maximum resources allowed | Prevents resource hogging |
| `livenessProbe` | Health check for restart | Restarts if unhealthy |
| `readinessProbe` | Traffic readiness check | Only send traffic when ready |

### Step 3: Verify the Deployment

```bash
# List deployments
kubectl get deployments

# Expected:
# NAME               READY   UP-TO-DATE   AVAILABLE   AGE
# nginx-deployment   3/3     3            3           1m

# Detailed deployment info
kubectl describe deployment nginx-deployment

# Expected sections:
# Replicas:               3 desired | 3 updated | 3 total | 3 available | 0 unavailable
# StrategyType:           RollingUpdate
# RollingUpdateStrategy:  25% max unavailable, 25% max surge
# Conditions:
#   Type           Status  Reason
#   ----           ------  ------
#   Available      True    MinimumReplicasAvailable
#   Progressing    True    NewReplicaSetAvailable

# List ReplicaSets
kubectl get replicasets

# Expected:
# NAME                          DESIRED   CURRENT   READY   AGE
# nginx-deployment-xxxxxxxxxx   3         3         3       2m

# Show pods with labels
kubectl get pods --show-labels
```

### Step 4: Access the Application

Since we don't have a Service yet (that's Chapter 10), let's access Nginx directly:

```bash
# Port-forward to a pod (test access)
kubectl port-forward deployment/nginx-deployment 8080:80 &

# In another terminal (or after background process)
curl http://localhost:8080

# Expected: HTML from Nginx
# <!DOCTYPE html>
# <html>
# <head>
# <title>Welcome to nginx!</title>
# ...

# Kill port-forward
kill %1

# Or exec into a pod
POD_NAME=$(kubectl get pods -l app=nginx -o jsonpath='{.items[0].metadata.name}')
kubectl exec -it $POD_NAME -- /bin/sh -c " curl -s http://localhost | head -5"
```

### Step 5: View Logs

```bash
# Get logs from a specific pod
kubectl logs $POD_NAME

# Expected:
# /docker-entrypoint.sh: /docker-entrypoint.d/ is not empty...
# /docker-entrypoint.sh: Looking for shell scripts...
# ...
# 2024/01/15 10:30:45 [notice] 1#1: start worker processes
# 2024/01/15 10:30:45 [notice] 1#1: start worker process 33

# Follow logs in real-time
kubectl logs -f $POD_NAME

# Get logs from all pods with label
kubectl logs -l app=nginx

# Last 100 lines
kubectl logs --tail=100 $POD_NAME

# Previous instance logs (if restart happened)
kubectl logs -p $POD_NAME
```

### Step 6: Execute Commands in Pods

```bash
# Interactive shell
kubectl exec -it $POD_NAME -- /bin/sh

# Inside the pod:
# ls /usr/share/nginx/html/
# index.html
# cat /etc/nginx/nginx.conf
# exit

# Run a single command
kubectl exec $POD_NAME -- ps aux

# Copy files to/from pod
kubectl cp $POD_NAME:/usr/share/nginx/html/index.html ./index.html
kubectl cp ./index.html $POD_NAME:/usr/share/nginx/html/index.html
```

### Step 7: Perform Rolling Update

```bash
# Update the image (imperative)
kubectl set image deployment/nginx-deployment nginx=nginx:1.25-alpine

# Watch the rollout
kubectl rollout status deployment/nginx-deployment

# Expected:
# Waiting for deployment "nginx-deployment" rollout to finish: 0 out of 3 new replicas have been updated...
# Waiting for deployment "nginx-deployment" rollout to finish: 1 out of 3 new replicas have been updated...
# ...
# deployment "nginx-deployment" successfully rolled out

# Or update via YAML
kubectl edit deployment nginx-deployment
# Change image: nginx:alpine → nginx:1.25-alpine, save and exit

# Verify new image
kubectl describe deployment nginx-deployment | grep Image
#     Image:      nginx:1.25-alpine
```

**How Rolling Updates Work:**

```mermaid
sequenceDiagram
    participant A as Old RS
    participant B as New RS
    participant C as Pods
    
    Note over A: 3 pods running
    Note over B: 0 pods
    B->>B: Scale up to 1 (25% max surge)
    C->>C: New pod starts with new image
    C-->>C: Ready
    A->>A: Scale down to 2
    C->>C: Old pod terminates
    B->>B: Scale up to 2
    C->>C: New pod starts
    C-->>C: Ready
    A->>A: Scale down to 1
    ...continues until...
    Note over A: 0 pods (terminated)
    Note over B: 3 pods running
```

### Step 8: Rollback a Deployment

```bash
# Check rollout history
kubectl rollout history deployment/nginx-deployment

# Expected:
# REVISION  CHANGE-CAUSE
# 1         <none>
# 2         <none>

# Undo the last rollout
kubectl rollout undo deployment/nginx-deployment

# Watch rollback
kubectl rollout status deployment/nginx-deployment

# Rollback to specific revision
kubectl rollout undo deployment/nginx-deployment --to-revision=1
```

### Step 9: Scale the Deployment

```bash
# Scale up to 5 replicas
kubectl scale deployment/nginx-deployment --replicas=5

# Watch new pods appear
kubectl get pods --watch

# Scale down to 2 replicas
kubectl scale deployment/nginx-deployment --replicas=2

# Verify
kubectl get deployments
# NAME               READY   UP-TO-DATE   AVAILABLE   AGE
# nginx-deployment   2/2     2            2           15m

# Horizontal autoscaling (requires metrics server)
# kubectl autoscale deployment/nginx-deployment --min=2 --max=10 --cpu-percent=50
```

### Step 10: Delete the Deployment

```bash
# Delete by file
kubectl delete -f nginx-deployment.yaml

# Delete by name
kubectl delete deployment nginx-deployment

# Verify cleanup
kubectl get pods
# No resources found in default namespace.
```

---

## 📊 Deployment Configuration Reference

### Complete Deployment YAML Template

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  namespace: default
  labels:
    app: my-app
    version: "1.0"
spec:
  replicas: 3                    # Number of pod instances
  revisionHistoryLimit: 10       # Keep last 10 rollouts for rollback
  strategy:
    type: RollingUpdate          # RollingUpdate or Recreate
    rollingUpdate:
      maxSurge: 25%              # Max extra pods during update
      maxUnavailable: 25%        # Max unavailable pods during update
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: app
        image: nginx:alpine      # Container image
        imagePullPolicy: IfNotPresent  # Always, IfNotPresent, Never
        ports:
        - containerPort: 80
          protocol: TCP
        env:
        - name: ENVIRONMENT
          value: "production"
        resources:
          requests:
            cpu: "250m"          # 1/4 CPU core minimum
            memory: "64Mi"       # 64 MB memory minimum
          limits:
            cpu: "500m"          # 1/2 CPU core max
            memory: "128Mi"      # 128 MB memory max
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /readyz
            port: 8080
          initialDelaySeconds: 3
          periodSeconds: 5
---
# Service for the deployment
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
```

---

## ✅ Verification Checklist

| # | Check | Command | Expected | Status |
|---|-------|---------|----------|--------|
| 1 | **Deployment created** | `kubectl get deployments` | `READY: 3/3` | ⬜ |
| 2 | **Pods running** | `kubectl get pods` | All `Running` | ⬜ |
| 3 | **Pods distributed** | `kubectl get pods -o wide` | Spread across nodes | ⬜ |
| 4 | **Port-forward works** | `kubectl port-forward deploy/nginx-deployment 8080:80 & curl localhost:8080` | HTML response | ⬜ |
| 5 | **Logs available** | `kubectl logs deployment/nginx-deployment` | Standard output | ⬜ |
| 6 | **Exec works** | `kubectl exec deploy/nginx-deployment -- nginx -v` | `nginx version:` | ⬜ |
| 7 | **Rolling update** | `kubectl rollout status deployment/nginx-deployment` | `successfully rolled out` | ⬜ |
| 8 | **Rollback** | `kubectl rollout undo deployment/nginx-deployment` | Rolled back | ⬜ |

---

## ❌ Common Mistakes

| Mistake | Symptom | Solution |
|---------|---------|----------|
| **Wrong image name** | `ErrImagePull` or `ImagePullBackOff` | Check image name and tag |
| **Missing port** | Probe fails, pod restarts | Specify `containerPort` |
| **No resource limits** | Pod uses all node resources | Always set `resources.limits` |
| **Wrong probe path** | Readiness fails, pod never ready | Use correct health endpoint |
| **ImagePullPolicy: Always** | Unnecessary pulls | Use `IfNotPresent` for stability |
| **No selector match** | ReplicaSet can't find pods | Labels must match `matchLabels` |
| **Too many replicas** | Node resource exhaustion | Use `requests` for scheduling |

---

## 🔧 Troubleshooting

### Issue: Pod in ImagePullBackOff

**Symptom:**
```bash
kubectl get pods
# nginx-deploy-xxx   0/1   ImagePullBackOff
```

**Diagnosis:**
```bash
kubectl describe pod nginx-deploy-xxx
# Events:
#   Failed to pull image "nginx:wrong-tag": rpc error: code = NotFound
```

**Resolution:**
```bash
# Check image name spelling
kubectl edit deployment nginx-deployment
# Fix image: nginx:wrong-tag → nginx:alpine

# Or manually pull to verify
ssh k8s-worker-1 "sudo crictl pull nginx:alpine"
```

### Issue: Pod in CrashLoopBackOff

**Symptom:**
```bash
kubectl get pods
# nginx-deploy-xxx   0/1   CrashLoopBackOff
```

**Diagnosis:**
```bash
# Check logs from previous instance
kubectl logs nginx-deploy-xxx --previous

# Check pod events
kubectl describe pod nginx-deploy-xxx
```

**Resolution:**
```bash
# Common causes:
# 1. Application error (check logs)
# 2. Probe failure (check probe config)
# 3. OOMKilled (check resource limits)
kubectl get pod nginx-deploy-xxx -o yaml | grep -A5 lastState
```

### Issue: Pod Stays Pending

**Symptom:**
```bash
kubectl get pods
# nginx-deploy-xxx   0/1   Pending
```

**Diagnosis:**
```bash
kubectl describe pod nginx-deploy-xxx
# Events:
#   0/3 nodes are available: 1 node(s) had untolerated taint, 2 Insufficient cpu
```

**Resolution:**
```bash
# Check node resources
kubectl top nodes
# If unavailable: kubectl describe nodes | grep -A5 "Capacity"

# Add more nodes or reduce resource requests
kubectl edit deployment nginx-deployment
# Reduce resources.requests.cpu
```

---

## ✅ Best Practices

| Practice | Implementation | Why |
|----------|---------------|-----|
| **Health probes** | liveness + readiness probes | Auto-recovery + traffic management |
| **Resource limits** | Always set requests and limits | Prevents noisy neighbor issues |
| **Declarative YAML** | Store in Git | Version control + review |
| **Replicas > 1** | Minimum 2 for HA | Tolerate node failures |
| **Graceful shutdown** | Implement SIGTERM handler | Zero-downtime deployments |
| **Readiness gate** | Use readinessProbes | Don't send traffic to unhealthy pods |
| **Rolling updates** | Default strategy | Zero-downtime updates |

---

## 📝 FAQ

**Q: What's the difference between a Pod and a Deployment?**
A: A Pod is the smallest deployable unit (one or more containers). A Deployment manages ReplicaSets, which manage pods. Deployments provide rolling updates, rollbacks, and self-healing.

**Q: How do I run a one-time task?**
A: Use Jobs (`kind: Job`) for tasks that run to completion. Use CronJobs (`kind: CronJob`) for scheduled tasks.

**Q: How do I pass environment variables to containers?**
A: Use `env` in the container spec, ConfigMaps for non-sensitive data, and Secrets for sensitive data.

**Q: Why should I use YAML instead of `kubectl run`?**
A: YAML is declarative, version-controllable, and reproducible. Imperative commands are useful for testing but shouldn't be used for production.

**Q: How do I debug a pod that won't start?**
A: Use `kubectl describe pod`, `kubectl logs`, `kubectl get events`, and `kubectl get pod -o yaml` to diagnose.

---

## 🎯 Interview Questions

**Q1: Explain the relationship between Deployment, ReplicaSet, and Pod.**

<details>
<summary>Click for Answer</summary>

- **Deployment**: Declares desired state (replicas, image, strategy). Manages ReplicaSets.
- **ReplicaSet**: Ensures correct number of pod replicas. Created automatically by Deployment.
- **Pod**: Actual running instance of a container. Created by ReplicaSet.

When you update a Deployment's image:
1. New ReplicaSet is created with 0 replicas
2. Old ReplicaSet is scaled down slowly
3. New ReplicaSet is scaled up (rolling update)
4. Old ReplicaSet remains for rollback capability
</details>

**Q2: What are liveness, readiness, and startup probes?**

<details>
<summary>Click for Answer</summary>

| Probe | Purpose | Action if Fails |
|-------|---------|-----------------|
| **livenessProbe** | Is the app still running? | Restart container |
| **readinessProbe** | Is the app ready to serve traffic? | Remove from Service endpoints |
| **startupProbe** | Has the app started? | Delays liveness/readiness checks |

Use cases:
- **Liveness**: Kill and restart deadlocked apps
- **Readiness**: Don't route traffic to warming-up apps
- **Startup**: Protect slow-starting apps from being killed during initialization

Probe types: HTTP (`httpGet`), TCP (`tcpSocket`), Command (`exec`)
</details>

**Q3: How do rolling updates work in Kubernetes?**

<details>
<summary>Click for Answer</summary>

Rolling updates replace pods gradually to achieve zero-downtime updates:
1. **Max surge**: Maximum extra pods allowed beyond desired count (default 25%)
2. **Max unavailable**: Maximum pods that can be unavailable during update (default 25%)

**Process:**
1. Create new ReplicaSet with updated configuration
2. Scale up new RS (one pod at a time, respecting max surge)
3. Wait for new pods to become ready
4. Scale down old RS (respecting max unavailable)
5. Repeat until all pods are updated

If the update fails, `kubectl rollout undo` reverts to the previous ReplicaSet.
</details>

**Q4: What happens when a container runs out of memory?**

<details>
<summary>Click for Answer</summary>

1. Linux OOM killer terminates the process
2. Container exits with code 137 (SIGKILL)
3. kubelet detects container exit (OOMKilled)
4. If restart policy is Always (default for Deployment), kubelet restarts the container
5. Pod status shows `OOMKilled` with restart count incremented
6. If OOM persists, pod enters CrashLoopBackOff

To prevent: Set appropriate `resources.limits.memory` and use monitoring.
</details>

**Q5: What is the `imagePullPolicy` and when should you use each value?**

<details>
<summary>Click for Answer</summary>

| Policy | Behavior | Use Case |
|--------|----------|----------|
| `Always` | Pull image every time | :latest tags, testing |
| `IfNotPresent` | Pull only if not cached | Production, versioned tags |
| `Never` | Never pull, use local | Air-gapped environments |

Best practice: Use versioned tags (e.g., `nginx:1.25.3`) with `IfNotPresent` for production. Use `Always` with `:latest` for development.
</details>

---

## 📚 Summary

In this chapter, you've learned how to deploy and manage applications on Kubernetes:

| Task | Details | Status |
|------|---------|--------|
| **Deployment created** | Imperative and declarative methods | ✅ |
| **Health probes** | Liveness + readiness configured | ✅ |
| **Port forwarding** | Direct pod access for testing | ✅ |
| **Logs and exec** | Debugging via logs and shell access | ✅ |
| **Rolling update** | Zero-downtime image update | ✅ |
| **Rollback** | Reverted to previous version | ✅ |
| **Scaling** | Increased and decreased replicas | ✅ |

**Key Takeaways:**
- Deployments are the standard way to run containerized apps
- Always use health probes for self-healing
- Resource requests/limits prevent resource starvation
- Rolling updates provide zero-downtime deployments
- Declarative YAML is preferred over imperative commands

---

## ➡️ Next Chapter

**[10 — Services](10-Services.md)**: Expose your applications to internal and external traffic using Kubernetes Services (ClusterIP, NodePort, LoadBalancer).

---

## 🔗 Cross-References

- [Chapter 08: Worker Node](08-Worker-Node.md) — Multi-node cluster
- [Chapter 10: Services](10-Services.md) — Exposing applications
- [Chapter 11: Scaling](11-Scaling.md) — Advanced scaling concepts
- [Command Reference: Master](../commands/master.md)
- [Troubleshooting Guide](12-Troubleshooting.md)

