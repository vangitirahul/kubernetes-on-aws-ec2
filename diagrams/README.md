# Diagrams

This directory contains Mermaid.js diagram source code used throughout the documentation. Mermaid renders directly in GitHub Markdown.

---

## 📊 Diagram Index

| # | Diagram | File/Location | Description |
|---|---------|---------------|-------------|
| 1 | **AWS Architecture** | [README.md](../README.md#aws-architecture) | VPC, subnets, EC2 instances, internet gateway |
| 2 | **Cluster Architecture** | [README.md](../README.md#cluster-architecture-control-plane) | Control plane components |
| 3 | **Networking** | [README.md](../README.md#networking-architecture) | Pod-to-pod communication via Calico |
| 4 | **Control Plane** | [docs/06-Control-Plane.md](../docs/06-Control-Plane.md) | kubeadm init sequence diagram |
| 5 | **Pod Lifecycle** | [docs/09-Deploying-Applications.md](../docs/09-Deploying-Applications.md) | Pod states and transitions |
| 6 | **Deployment Workflow** | [docs/09-Deploying-Applications.md](../docs/09-Deploying-Applications.md) | Deployment creation process |
| 7 | **Node Join Process** | [docs/08-Worker-Node.md](../docs/08-Worker-Node.md) | TLS bootstrapping sequence |
| 8 | **Service Routing** | [docs/10-Services.md](../docs/10-Services.md) | Traffic flow through services |
| 9 | **Troubleshooting Flow** | [docs/12-Troubleshooting.md](../docs/12-Troubleshooting.md) | Decision tree for debugging |
| 10 | **Cluster Communication** | [docs/06-Control-Plane.md](../docs/06-Control-Plane.md) | API server to kubelet flow |
| 11 | **ContainerD Architecture** | [docs/04-Containerd.md](../docs/04-Containerd.md) | Container runtime stack |
| 12 | **Learning Roadmap** | [README.md](../README.md#-learning-roadmap) | Chapter progression path |
| 13 | **Scaling Flow** | [docs/11-Scaling.md](../docs/11-Scaling.md) | HPA auto-scaling workflow |
| 14 | **VPC Design** | [docs/02-AWS-Architecture.md](../docs/02-AWS-Architecture.md) | VPC subnet and routing layout |

---

## 🛠 Usage

These diagrams are embedded directly in Markdown using Mermaid syntax:

```markdown
```mermaid
graph TB
    A[Start] --> B[End]
```
```

### To View Diagrams

1. **GitHub**: Mermaid is natively supported (since 2022)
2. **VS Code**: Install "Markdown Preview Mermaid Support" extension
3. **Local rendering**: Use mermaid-cli or mermaid.live

### Creating New Diagrams

Templates for common diagram types:

#### Sequence Diagram
```mermaid
sequenceDiagram
    participant A as Client
    participant B as Server
    A->>B: Request
    B-->>A: Response
```

#### Flowchart
```mermaid
graph LR
    A[Start] --> B{Decision}
    B -->|Yes| C[Action 1]
    B -->|No| D[Action 2]
```

#### Architecture Diagram
```mermaid
graph TB
    subgraph "Component"
        A[Service A]
        B[Service B]
    end
    A --> B
```

---

## 🔗 Cross-References

- [README.md](../README.md) — Architecture overview
- [All Chapters](../docs/) — Purpose-specific diagrams

