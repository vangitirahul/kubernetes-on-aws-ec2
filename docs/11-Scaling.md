# Chapter 11: Scaling Applications

> **Objective:** Scale applications horizontally and vertically, understand the Horizontal Pod Autoscaler (HPA), and learn how to manage cluster capacity.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Scale applications and understand autoscaling |
| **Prerequisites** | Running deployment from [Chapter 09](09-Deploying-Applications.md) |
| **Background Concepts** | Horizontal vs vertical scaling, HPA, metrics server |
| **Architecture** | HPA workflow, scaling triggers |
| **Step-by-Step** | Manual scaling, HPA setup, stress testing |
| **Verification** | Pod count changes, autoscaler metrics |
| **Common Mistakes** | Missing metrics server, wrong target metrics |
| **Troubleshooting** | HPA not scaling, resource issues |
| **Best Practices** | Resource requests, monitoring, limits |
| **Next Chapter** | Troubleshooting |

---

## 🎯 Objective

By the end of this chapter, you will:

1. ✅ Perform **manual scaling** with `kubectl scale`
2. ✅ Install **Metrics Server** for resource monitoring
3. ✅ Configure **Horizontal Pod Autoscaler (HPA)**
4. ✅ Understand **scaling triggers and metrics**
5. ✅ Test **autoscaling under load**
6. ✅ Understand **Cluster Autoscaler** concepts

---

## 📝 Prerequisites

| Requirement | Reference | Status |
|-------------|-----------|--------|
| Running deployment | [Chapter 09](09-Deploying-Applications.md) | ✅ |
| Multi-node cluster | [Chapter 08](08-Worker-Node.md) | ✅ |

---

## 🧠 Background Concepts

### Scaling Dimensions

```mermaid
graph TB
    subgraph "Vertical Scaling (Scale Up)"
        V1[Pod: 256Mi RAM] --> V2[Pod: 1Gi RAM]
        V2 --> V3[Pod: 4Gi RAM]
        Note: "Increase resources"
    end
    
    subgraph "Horizontal Scaling (Scale Out)"
        H1[1 Pod] --> H2[3 Pods]
        H2 --> H3[10 Pods]
        Note: "Increase replicas"
    end
    
    style V2 fill:#FF9900,color:white
    style H2 fill:#4CAF50,color:white
```

### HPA Architecture

```mermaid
sequenceDiagram
    participant H as HPA Controller
    participant M as Metrics Server
    participant API as API Server
    participant D as Deployment
    participant P as Pods
    
    H->>API: Watch HPA resources
    Note over H: Every 15 seconds
    
    H->>M: Get pod metrics
    M->>M: Collect CPU/memory from kubelet
    M-->>H: Current utilization
    
    H->>H: Calculate desired replicas
    Note over H: desiredReplicas = currentReplicas * (currentMetricValue / targetMetricValue)
    
    alt Utilization > target
        H->>API: Update Deployment replicas
        API->>D: Scale up
        D->>P: Create new pods
    else Utilization < target
        H->>API: Update Deployment replicas
        API->>D: Scale down
        D->>P: Terminate excess pods
    end
```

### Scaling Metrics and Triggers

| Metric | How It Works | Use Case |
|--------|-------------|----------|
| **CPU utilization** | Average CPU across pods | Compute-intensive apps |
| **Memory utilization** | Average memory across pods | Memory-intensive apps |
| **Custom metrics** | Application-specific (e.g., queue length) | Event-driven apps |
| **External metrics** | Outside cluster (e.g., SQS queue size) | External dependencies |
| **Pod count** | Fixed number of replicas | Predictable workloads |

---

## 🏗 Architecture Diagram

### Autoscaling Flow

```mermaid
graph TB
    subgraph "Metrics Collection"
        KUBELET[kubelet<br/>cAdvisor]
        METRICS[metrics-server]
        
        KUBELET -->|Resource metrics| METRICS
    end
    
    subgraph "HPA Controller"
        HPA[HPA Resource]
        CALC[Calculate desired replicas]
        DECIDE[Scale up/down decision]
        
        METRICS -->|Current utilization| HPA
        HPA --> CALC
        CALC --> DECIDE
    end
    
    subgraph "Scaling Action"
        API[API Server]
        DEP[Deployment]
        RS[ReplicaSet]
        PODS[Pod replicas]
        
        DECIDE -->|Update| API
        API -->|Scale| DEP
        DEP -->|Create/Delete| RS
        RS -->|Manage| PODS
    end
    
    style HPA fill:#326CE5,color:white
    style METRICS fill:#FF9900,color:white
    style DEP fill:#4CAF50,color:white
```

---

## 📝 Step-by-Step Guide

### Step 1: Manual Scaling

```bash
# Create a deployment
kubectl create deployment scale-demo --image=nginx:alpine --replicas=2

# Scale to 5 replicas
kubectl scale deployment/scale-demo --replicas=5

# Watch pods increase
kubectl get pods --watch

# Verify
kubectl get deployments
# NAME          READY   UP-TO-DATE   AVAILABLE   AGE
# scale-demo    5/5     5            5           1m

# Scale down to 1
kubectl scale deployment/scale-demo --replicas=1

# Scale using YAML
cat > scale-deployment.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: scale-demo-yaml
spec:
  replicas: 3
  selector:
    matchLabels:
      app: scale-demo-yaml
  template:
    metadata:
      labels:
        app: scale-demo-yaml
    spec:
      containers:
      - name: nginx
        image: nginx:alpine
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: "100m"
            memory: "64Mi"
EOF

kubectl apply -f scale-deployment.yaml

# Scale via kubectl edit
kubectl edit deployment scale-demo
# Change spec.replicas from 1 to 3, save and exit
```

### Step 2: Install Metrics Server

The Horizontal Pod Autoscaler requires the Metrics Server to collect resource utilization:

```bash
# Download the Metrics Server manifest
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Wait for it to be ready
kubectl get pods -n kube-system --watch | grep metrics-server

# Check metrics (may take 1-2 minutes to collect data)
kubectl top nodes

# Expected:
# NAME           CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%
# k8s-master     150m         15%    450Mi           50%
# k8s-worker-1   80m          8%     300Mi           33%
# k8s-worker-2   75m          7%     280Mi           31%

kubectl top pods
# NAME                          CPU(cores)   MEMORY(bytes)
# scale-demo-xxxxxxxxxx-yyyyy   1m           7Mi
```

> ⚠️ **Note:** On `t2.micro` instances, metrics may be delayed due to resource constraints. This is normal.

### Step 3: Create a Resource-Intensive Deployment

For autoscaling to work, we need pods that actually consume CPU:

```bash
cat > cpu-intensive-app.yaml << 'EOF'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cpu-demo
spec:
  replicas: 1
  selector:
    matchLabels:
      app: cpu-demo
  template:
    metadata:
      labels:
        app: cpu-demo
    spec:
      containers:
      - name: cpu-stress
        image: containerstack/alpine-stress:latest
        command: ["/usr/bin/stress"]
        args:
          - "--cpu"
          - "1"
          - "--timeout"
          - "600s"
        resources:
          requests:
            cpu: "200m"
            memory: "64Mi"
          limits:
            cpu: "500m"
            memory: "128Mi"
EOF

kubectl apply -f cpu-intensive-app.yaml

# Check CPU usage
kubectl top pods | grep cpu-demo
# cpu-demo-xxx   200m   15Mi    ← High CPU usage
```

### Step 4: Create a Horizontal Pod Autoscaler

```bash
# Create HPA imperatively
kubectl autoscale deployment cpu-demo --cpu-percent=50 --min=1 --max=5

# Verify HPA
kubectl get hpa

# Expected:
# NAME       REFERENCE             TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
# cpu-demo   Deployment/cpu-demo   100%/50%  1         5         1          30s

# Note: TARGETS shows 100%/50% - current/utilization target
# Since current > target, HPA should scale up!

kubectl get hpa --watch

# Watch the scaling happen:
# NAME       REFERENCE             TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
# cpu-demo   Deployment/cpu-demo   100%/50%  1         5         3          1m
# cpu-demo   Deployment/cpu-demo   40%/50%   1         5         3          2m

# HPA scaled from 1 → 3 replicas!
```

### Step 5: Create HPA Declaratively

```bash
cat > hpa-demo.yaml << 'EOF'
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: hpa-demo
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: cpu-demo
  minReplicas: 1
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 100
        periodSeconds: 60
EOF

kubectl apply -f hpa-demo.yaml
```

**HPA YAML Explanation:**

| Field | Value | Purpose |
|-------|-------|---------|
| `minReplicas` | 1 | Minimum instances (even at 0 load) |
| `maxReplicas` | 10 | Maximum instances (cost control) |
| `averageUtilization: 50` | 50% CPU | Target CPU utilization |
| `scaleUp.stabilizationWindowSeconds` | 0 | Scale up immediately |
| `scaleDown.stabilizationWindowSeconds` | 300 | Wait 5 min before scaling down |

### Step 6: Test Autoscaling Under Load

```bash
# Generate more load on the deployment
kubectl run load-generator \
    --image=busybox:latest \
    --restart=Never \
    -- /bin/sh -c "while true; do wget -q -O- http://cpu-demo:80; done"

# Watch HPA respond
kubectl get hpa cpu-demo --watch

# Also watch deployment scaling
kubectl get deployment cpu-demo --watch

# In another terminal, check pods
kubectl get pods -l app=cpu-demo --watch

# You should see pods increasing as load increases!
```

### Step 7: Observing Scale-Down

```bash
# Delete the load generator
kubectl delete pod load-generator

# Watch HPA scale down (after stabilization window)
kubectl get hpa cpu-demo --watch

# Expected:
# NAME       REFERENCE             TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
# cpu-demo   Deployment/cpu-demo   5%/50%    1         5         3          2m
# ... 5 minutes later ...
# cpu-demo   Deployment/cpu-demo   5%/50%    1         5         1          7m

# Pods scale back to 1 after load subsides
```

### Step 8: Clean Up

```bash
kubectl delete hpa cpu-demo hpa-demo
kubectl delete deployment cpu-demo scale-demo scale-demo-yaml cpu-intensive-app
kubectl delete pod load-generator
```

---

## 📊 HPA Configuration Reference

### Advanced HPA with Multiple Metrics

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: advanced-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 20
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 60
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  - type: Pods
    pods:
      metric:
        name: requests-per-second
      target:
        type: AverageValue
        averageValue: 1000
  - type: Object
    object:
      metric:
        name: requests-per-second
      describedObject:
        apiVersion: networking.k8s.io/v1
        kind: Ingress
        name: my-ingress
      target:
        type: Value
        value: 10k
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Pods
        value: 1
        periodSeconds: 60
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
      - type: Pods
        value: 4
        periodSeconds: 15
      selectPolicy: Max
```

### Scaling Behavior Controls

| Parameter | Default | Description |
|-----------|---------|-------------|
| `stabilizationWindowSeconds` | 300s (down), 0s (up) | Wait time before scaling |
| `scaleUp.policies[].type` | Percent | How to calculate scale-up |
| `scaleUp.policies[].value` | 100% | Max scale-up size |
| `scaleDown.policies[].type` | Percent | How to calculate scale-down |
| `selectPolicy` | Max | Which policy to use (Max/Min/Disabled) |

---

## ✅ Verification Checklist

| # | Check | Command | Expected | Status |
|---|-------|---------|----------|--------|
| 1 | **Manual scale** | `kubectl scale deployment/scale-demo --replicas=5` | 5 pods running | ⬜ |
| 2 | **Metrics Server** | `kubectl top nodes` | CPU/memory displayed | ⬜ |
| 3 | **HPA created** | `kubectl get hpa` | HPA resource exists | ⬜ |
| 4 | **HPA targets** | `kubectl get hpa cpu-demo` | Targets current/desired | ⬜ |
| 5 | **Scale up** | Generate load | Pod count increases | ⬜ |
| 6 | **Scale down** | Stop load | Pod count decreases | ⬜ |
| 7 | **HPA events** | `kubectl describe hpa cpu-demo` | Scaling events listed | ⬜ |

---

## ❌ Common Mistakes

| Mistake | Symptom | Solution |
|---------|---------|----------|
| **No Metrics Server** | HPA shows `<unknown>/50%` | Install metrics-server |
| **No resource requests** | HPA can't calculate utilization | Set `resources.requests.cpu/memory` |
| **Too aggressive scale-up** | Pods thrash | Increase stabilization window |
| **Too conservative scale-down** | Resources wasted | Reduce scaleDown delay |
| **Wrong metric type** | HPA doesn't trigger | Check metric API version |
| **Not enough nodes** | Pending pods (insufficient capacity) | Add more worker nodes |

---

## 🔧 Troubleshooting

### Issue: HPA Shows `<unknown>` for Metrics

**Symptom:**
```bash
kubectl get hpa
# NAME     REFERENCE           TARGETS         MINPODS   MAXPODS   REPLICAS   AGE
# cpu-demo Deployment/cpu-demo <unknown>/50%   1         5         1          5m
```

**Diagnosis:**
```bash
# Check metrics server
kubectl get pods -n kube-system | grep metrics-server

# Check if pods have resource requests
kubectl describe deployment cpu-demo | grep -A2 Requests

# Check HPA events
kubectl describe hpa cpu-demo
```

**Resolution:**
```bash
# Install metrics server if missing
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Add resource requests to deployment
kubectl edit deployment cpu-demo
# Add under spec.template.spec.containers[0].resources.requests
```

### Issue: HPA Doesn't Scale Up Under Load

**Symptom:** Load is high but HPA doesn't increase replicas.

**Diagnosis:**
```bash
kubectl describe hpa cpu-demo
# Conditions:
#   Type           Status  Reason                  Message
#   ----           ------  ------                  -------
#   AbleToScale    True    ReadyForNewScale        recommended size matches current size
#   ScalingActive  True    ValidMetricFound        the HPA was able to calculate a replica count from cpu resource
#   ScalingLimited False   DesiredWithinRange      the desired count is within the acceptable range
```

**Resolution:**
```bash
# Check if maxReplicas is reached
kubectl get hpa cpu-demo

# Check if pods are actually using CPU
kubectl top pods -l app=cpu-demo

# Ensure load generator is targeting correctly
kubectl logs load-generator
```

---

## ✅ Best Practices

| Practice | Implementation | Why |
|----------|---------------|-----|
| **Always set requests** | Even for CPU | HPA can't work without them |
| **Use stabilization window** | Scale down: 5 min | Prevent flapping |
| **Set min/max bounds** | Reasonable ranges | Cost control + availability |
| **Multiple metrics** | CPU + memory + custom | Better scaling decisions |
| **Test under load** | Load testing tools | Validate HPA configuration |
| **Monitor HPA events** | `kubectl describe hpa` | Debug scaling issues |
| **Cluster Autoscaler** | Add nodes dynamically | Production requirement |

---

## 📝 FAQ

**Q: What's the minimum number of replicas should I set?**
A: At least 2 for high availability (tolerate one node failure). For development, 1 is fine.

**Q: How fast does HPA scale up?**
A: By default, every 15 seconds (HPA controller period). Scale up can add pods quickly. Scale down has a 5-minute stabilization window.

**Q: Can I scale based on custom metrics?**
A: Yes, with `autoscaling/v2` you can use Pod metrics, Object metrics, and External metrics via Prometheus Adapter or other custom metrics APIs.

**Q: What happens when all nodes are full?**
A: Pods stay Pending until resources free up. For production, combine HPA with Cluster Autoscaler to add new nodes.

**Q: Does HPA work with StatefulSets?**
A: Yes, HPA supports StatefulSets (v1.28+). It works the same as with Deployments.

---

## 🎯 Interview Questions

**Q1: Explain the difference between horizontal and vertical scaling in Kubernetes.**

<details>
<summary>Click for Answer</summary>

| Aspect | Horizontal (Scale Out) | Vertical (Scale Up) |
|--------|----------------------|---------------------|
| **What changes** | Number of pod replicas | Resources per pod |
| **Implementation** | `kubectl scale deployment --replicas=N` | Change `resources.requests/limits` |
| **Impact** | More instances, same size | Same instances, larger size |
| **Availability** | ✅ Improves (multi-replica) | ❌ No change (single pod) |
| **Cost** | Linear with replicas | Non-linear (larger instances cost more) |
| **K8s tooling** | HPA (Horizontal Pod Autoscaler) | VPA (Vertical Pod Autoscaler) |
</details>

**Q2: How does the Horizontal Pod Autoscaler calculate desired replicas?**

<details>
<summary>Click for Answer</summary>

The HPA calculates desired replicas using the formula:

```
desiredReplicas = ceil[currentReplicas * (currentMetricValue / desiredMetricValue)]
```

Example: If current = 2 replicas, CPU = 80%, target = 50%:
```
desiredReplicas = ceil[2 * (80 / 50)] = ceil[3.2] = 4
```

The HPA:
1. Collects metrics every 15 seconds
2. Averages over the last 60 seconds (configurable)
3. Only scales up every 15 seconds, down every 5 minutes (stabilization)
4. Respects minReplicas and maxReplicas bounds
</details>

**Q3: Why is the Metrics Server necessary for HPA?**

<details>
<summary>Click for Answer</summary>

The Metrics Server collects resource metrics (CPU/memory) from each node's kubelet (which embeds cAdvisor) and stores them in memory. The HPA controller queries the Metrics Server API to get current utilization metrics. Without it, HPA has no data to base scaling decisions on and shows `<unknown>` for targets.

Metrics Server is lightweight and doesn't store historical data. For custom metrics, use Prometheus Adapter or Kubernetes Metrics Adapter.
</details>

**Q4: What are the pros and cons of aggressive vs conservative autoscaling?**

<details>
<summary>Click for Answer</summary>

| Approach | Pros | Cons |
|----------|------|------|
| **Aggressive** (fast scale up, fast down) | Handles traffic spikes, minimal cost | Pod thrashing, higher API server load |
| **Conservative** (stabilized, gradual) | Stable, predictable, fewer unnecessary pods | Slow to handle spikes, may under-provision |

Best practice: **Fast scale up, slow scale down** — handle traffic spikes quickly but avoid removing pods that might still be needed.
</details>

**Q5: How does Cluster Autoscaler differ from HPA?**

<details>
<summary>Click for Answer</summary>

| Feature | HPA | Cluster Autoscaler |
|---------|-----|--------------------|
| **What it scales** | Pod replicas | Nodes (EC2 instances) |
| **Trigger** | Resource utilization | Pending pods (insufficient resources) |
| **Response time** | Seconds to minutes | 2-10 minutes (AWS) |
| **Scope** | Per workload | Entire cluster |
| **Integration** | Metrics Server | AWS Auto Scaling Groups |

HPA and Cluster Autoscaler work together: HPA adds pods, CA adds nodes when pods can't be scheduled.
</details>

---

## 📚 Summary

In this chapter, you've learned how to scale applications in Kubernetes:

| Task | Details | Status |
|------|---------|--------|
| **Manual scaling** | `kubectl scale` command | ✅ |
| **Metrics Server** | Resource monitoring installed | ✅ |
| **HPA created** | Automatic scaling configured | ✅ |
| **Scale up tested** | Under load, pods increased | ✅ |
| **Scale down observed** | After load, pods decreased | ✅ |
| **HPA YAML** | Declarative configuration | ✅ |

**Key Takeaways:**
- Manual scaling with `kubectl scale` for immediate changes
- Metrics Server is required for HPA
- HPA calculates desired replicas based on metric utilization
- Always set resource requests for autoscaling to work
- Scale up fast, scale down slow

---

## ➡️ Next Chapter

**[12 — Troubleshooting](12-Troubleshooting.md)**: Comprehensive troubleshooting guide for all common Kubernetes issues — from node problems to application debugging.

---

## 🔗 Cross-References

- [Chapter 09: Deploying Applications](09-Deploying-Applications.md) — Deployment basics
- [Chapter 10: Services](10-Services.md) — Service networking
- [Chapter 12: Troubleshooting](12-Troubleshooting.md) — Debugging scaling issues
- [Chapter 13: Best Practices](13-Best-Practices.md) — Production scaling
- [Command Reference: Master](../commands/master.md)

