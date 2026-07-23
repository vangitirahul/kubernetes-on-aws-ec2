![Kubernetes on AWS EC2](assets/banner.png)

<p align="center">
  <strong>Build a Production-Ready Kubernetes Cluster on AWS EC2 — From Scratch, the Right Way</strong>
</p>

<p align="center">
  <a href="https://github.com/your-username/kubernetes-on-aws-ec2"><img src="https://img.shields.io/github/stars/your-username/kubernetes-on-aws-ec2?style=for-the-badge&logo=github" alt="GitHub Stars"/></a>
  <a href="https://github.com/your-username/kubernetes-on-aws-ec2/blob/main/LICENSE"><img src="https://img.shields.io/github/license/your-username/kubernetes-on-aws-ec2?style=for-the-badge" alt="License"/></a>
  <a href="https://github.com/your-username/kubernetes-on-aws-ec2/issues"><img src="https://img.shields.io/github/issues/your-username/kubernetes-on-aws-ec2?style=for-the-badge" alt="GitHub Issues"/></a>
  <a href="https://github.com/your-username/kubernetes-on-aws-ec2/network"><img src="https://img.shields.io/github/forks/your-username/kubernetes-on-aws-ec2?style=for-the-badge" alt="GitHub Forks"/></a>
  <br/>
  <a href="https://kubernetes.io"><img src="https://img.shields.io/badge/Kubernetes-1.28+-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes"/></a>
  <a href="https://aws.amazon.com"><img src="https://img.shields.io/badge/AWS-EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS"/></a>
  <a href="https://containerd.io"><img src="https://img.shields.io/badge/ContainerD-1.7+-231E1A?style=for-the-badge&logo=containerd&logoColor=white" alt="ContainerD"/></a>
  <a href="https://www.tigera.io/project-calico/"><img src="https://img.shields.io/badge/Calico-3.26+-2962FF?style=for-the-badge&logo=calico&logoColor=white" alt="Calico"/></a>
  <a href="https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/"><img src="https://img.shields.io/badge/kubeadm-1.28+-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="kubeadm"/></a>
</p>

<p align="center">
  <a href="#-table-of-contents">Table of Contents</a> •
  <a href="#-quick-start">Quick Start</a> •
  <a href="#-documentation">Documentation</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-learning-roadmap">Learning Roadmap</a> •
  <a href="#-contribution">Contribution</a>
</p>

---

## 📖 Table of Contents

- [Why This Project Exists](#-why-this-project-exists)
- [Why Not Amazon EKS?](#-why-not-amazon-eks)
- [Who Should Use This Repository](#-who-should-use-this-repository)
- [Features](#-features)
- [Learning Outcomes](#-learning-outcomes)
- [Architecture Overview](#-architecture-overview)
- [Repository Structure](#-repository-structure)
- [Documentation Index](#-documentation-index)
- [Quick Start](#-quick-start)
- [Prerequisites](#-prerequisites)
- [Technologies Used](#-technologies-used)
- [Concepts Covered](#-concepts-covered)
- [Learning Roadmap](#-learning-roadmap)
- [Screenshots](#-screenshots)
- [Troubleshooting](#-troubleshooting)
- [Future Enhancements](#-future-enhancements)
- [Contribution Guide](#-contribution-guide)
- [License](#-license)
- [Support the Project](#-support-the-project)
- [Contact](#-contact)

---

## 🎯 Why This Project Exists

Kubernetes has become the de facto standard for container orchestration. However, most tutorials either:

1. **Use managed services** like Amazon EKS, which abstract away the underlying complexity — you never truly understand how Kubernetes works.
2. **Rush through commands** without explaining *why* each step is necessary.
3. **Skip fundamental concepts**, leaving readers with a running cluster but zero understanding of how it actually functions.

This repository exists to bridge that gap.

We believe that **true mastery comes from building things from scratch**. By the time you complete this guide, you will not only have a working Kubernetes cluster on AWS EC2, but you will deeply understand:

- How Kubernetes components interact
- Why container runtimes matter
- How networking works in a cluster
- What happens when you deploy an application
- How to troubleshoot real-world issues
- How to make production-ready decisions

> 💡 **Philosophy:** We don't just teach you *how* to run commands. We teach you *why* those commands exist and what happens when you run them.

---

## ❌ Why Not Amazon EKS?

| Aspect | Amazon EKS | This Project (kubeadm on EC2) |
|--------|-----------|-------------------------------|
| **Learning** | Abstracted — you learn AWS APIs, not Kubernetes internals | Hands-on — you build and configure every component |
| **Cost** | $0.10/hour per cluster control plane + worker node costs | Only EC2 instance costs (AWS Free Tier eligible) |
| **Control** | Limited to AWS-managed configurations | Full control over every aspect of the cluster |
| **Customization** | Restricted by AWS implementation | Unlimited — any CNI, any config, any version |
| **Troubleshooting** | AWS support handles control plane issues | You learn to diagnose and fix issues yourself |
| **Skill Building** | Vendor-specific knowledge | Transferable Kubernetes skills |
| **Interview Prep** | Limited depth | Deep understanding of architecture |
| **Production Migration** | Hard to migrate off EKS | Skills apply to any Kubernetes distribution |

**When you should use EKS:** Production workloads where uptime SLAs, managed control planes, and AWS integration are critical.

**When you should use this guide:** Learning, experimentation, skill building, cost-sensitive environments, and building a deep understanding of Kubernetes.

---

## 👥 Who Should Use This Repository

| Role | What You'll Gain |
|------|------------------|
| **Beginners** | First working Kubernetes cluster with full understanding |
| **DevOps Engineers** | Hands-on AWS + Kubernetes automation skills |
| **Cloud Engineers** | Deep understanding of cloud-native infrastructure |
| **Students** | Real-world DevOps project for your portfolio |
| **AWS Learners** | How to use EC2 for container orchestration |
| **Platform Engineers** | Foundation for building internal platforms |
| **Interview Candidates** | Deep knowledge for Kubernetes interviews |
| **Developers transitioning to DevOps** | Practical operational experience |

---

## ✨ Features

- ✅ **AWS Free Tier Compatible** — Build the entire cluster at no cost (within Free Tier limits)
- ✅ **kubeadm-based** — The official Kubernetes bootstrap tool
- ✅ **ContainerD Runtime** — The industry-standard container runtime (not Docker)
- ✅ **Calico CNI** — Production-grade container networking with network policies
- ✅ **Step-by-Step** — Every command explained in detail
- ✅ **Why Explanations** — Understanding over memorization
- ✅ **Mermaid Diagrams** — Visual architecture throughout
- ✅ **Troubleshooting Guide** — Real-world issue resolution
- ✅ **Interview Questions** — Chapter-by-chapter interview prep
- ✅ **Best Practices** — Production-ready configurations
- ✅ **Portfolio Ready** — Professional documentation
- ✅ **Cross-Referenced** — Every chapter links to related content

---

## 🧠 Learning Outcomes

By the end of this guide, you will be able to:

### Architecture & Design
- Design a multi-node Kubernetes cluster on AWS
- Understand VPC design, subnetting, and security groups
- Plan resource allocation for control plane and worker nodes

### Installation & Configuration
- Install and configure ContainerD runtime
- Bootstrap a cluster with kubeadm
- Install Calico CNI for pod networking
- Join worker nodes to the cluster

### Cluster Operations
- Deploy applications using Deployments
- Expose applications using Services
- Scale applications horizontally
- Manage cluster certificates and tokens
- Upgrade Kubernetes components

### Troubleshooting
- Diagnose Node NotReady issues
- Fix CoreDNS Pending states
- Resolve CNI plugin errors
- Debug API server crashes
- Troubleshoot network connectivity

### Security & Best Practices
- Configure RBAC (Role-Based Access Control)
- Implement Network Policies
- Secure container workloads
- Follow Kubernetes security best practices

---

## 🏗 Architecture Overview

### AWS Architecture

```mermaid
graph TB
    subgraph "AWS Cloud"
        subgraph "VPC (10.0.0.0/16)"
            subgraph "Public Subnet (10.0.1.0/24)"
                IG[Internet Gateway]
                IGW[Internet Gateway]
                
                subgraph "Control Plane Node"
                    CP1[kube-apiserver]
                    CP2[kube-controller-manager]
                    CP3[kube-scheduler]
                    CP4[kubelet]
                    CP5[containerD]
                end
                
                subgraph "Worker Node 1"
                    W1[kubelet]
                    W2[kube-proxy]
                    W3[containerD]
                end
                
                subgraph "Worker Node 2"
                    W4[kubelet]
                    W5[kube-proxy]
                    W6[containerD]
                end
            end
            
            SG[Security Groups]
            ALB[Application Load Balancer - Optional]
        end
    end
    
    USER[User/Developer] --> IG
    IG --> IGW
    IGW --> CP1
    CP1 --> W1
    CP1 --> W4
```

### Cluster Architecture (Control Plane)

```mermaid
graph LR
    subgraph "Control Plane Node"
        API[kube-apiserver]
        Scheduler[kube-scheduler]
        CM[kube-controller-manager]
        ETCD[etcd]
        
        Scheduler --> API
        CM --> API
        API --> ETCD
    end
    
    subgraph "Worker Node 1"
        K1[kubelet]
        P1[Pod]
        P2[Pod]
        K1 --> P1
        K1 --> P2
    end
    
    subgraph "Worker Node 2"
        K2[kubelet]
        P3[Pod]
        P4[Pod]
        K2 --> P3
        K2 --> P4
    end
    
    API --> K1
    API --> K2
    ETCD -.->|Watch| Scheduler
    ETCD -.->|Watch| CM
```

### Networking Architecture

```mermaid
graph TB
    subgraph "Pod-to-Pod Communication"
        Pod1[Pod A<br/>10.244.1.2] -->|Calico| Pod2[Pod B<br/>10.244.2.2]
        
        subgraph "Node 1"
            N1_Pod1[Pod A]
            N1_Calico[calico-node]
            N1_eth0[eth0]
            N1_NIC[eth0 AWS NIC]
        end
        
        subgraph "Node 2"
            N2_Pod2[Pod B]
            N2_Calico[calico-node]
            N2_eth0[eth0]
            N2_NIC[eth0 AWS NIC]
        end
        
        N1_Pod1 -->|veth| N1_Calico
        N1_Calico -->|Overlay| N1_NIC
        N1_NIC -->|AWS Network| N2_NIC
        N2_NIC --> N2_Calico
        N2_Calico -->|veth| N2_Pod2
    end
```

---

## 📁 Repository Structure

```
kubernetes-on-aws-ec2/
├── README.md                 # Project overview (you are here)
├── LICENSE                   # MIT License
├── .gitignore                # Git ignore rules
├── TODO.md                   # Progress tracker
│
├── docs/                     # Complete documentation
│   ├── 01-Prerequisites.md           # AWS setup, tools, concepts
│   ├── 02-AWS-Architecture.md        # VPC, networking, security
│   ├── 03-EC2-Setup.md               # EC2 instance creation
│   ├── 04-Containerd.md              # Container runtime setup
│   ├── 05-Kubernetes-Installation.md # kubeadm, kubelet, kubectl
│   ├── 06-Control-Plane.md           # Control plane initialization
│   ├── 07-Calico.md                  # CNI plugin installation
│   ├── 08-Worker-Node.md             # Worker node joining
│   ├── 09-Deploying-Applications.md  # Deployments & apps
│   ├── 10-Services.md                # Service types & networking
│   ├── 11-Scaling.md                 # Horizontal & vertical scaling
│   ├── 12-Troubleshooting.md         # Comprehensive troubleshooting
│   ├── 13-Best-Practices.md          # Production best practices
│   └── 14-Cleanup.md                 # Cluster teardown
│
├── commands/                 # Quick reference command sheets
│   ├── master.md             # All master node commands
│   └── worker.md             # All worker node commands
│
├── diagrams/                 # Mermaid diagram source files
│   └── README.md             # Diagram documentation
│
├── screenshots/              # Image assets
│   └── placeholder.md        # Screenshot guide
│
└── assets/                   # Logos, banners, etc.
```

---

## 📚 Documentation Index

| # | Chapter | Description | Est. Time |
|---|---------|-------------|-----------|
| 01 | [Prerequisites](docs/01-Prerequisites.md) | AWS account, IAM, key pairs, local tools | 30 min |
| 02 | [AWS Architecture](docs/02-AWS-Architecture.md) | VPC design, subnets, security groups, networking | 45 min |
| 03 | [EC2 Setup](docs/03-EC2-Setup.md) | Launch instances, SSH access, system prep | 45 min |
| 04 | [ContainerD](docs/04-Containerd.md) | Container runtime installation & configuration | 30 min |
| 05 | [Kubernetes Installation](docs/05-Kubernetes-Installation.md) | kubeadm, kubelet, kubectl setup | 30 min |
| 06 | [Control Plane](docs/06-Control-Plane.md) | Initialize cluster with kubeadm | 30 min |
| 07 | [Calico](docs/07-Calico.md) | CNI plugin for pod networking | 20 min |
| 08 | [Worker Node](docs/08-Worker-Node.md) | Join worker nodes to cluster | 20 min |
| 09 | [Deploying Applications](docs/09-Deploying-Applications.md) | First deployment with NGINX | 30 min |
| 10 | [Services](docs/10-Services.md) | ClusterIP, NodePort, LoadBalancer | 30 min |
| 11 | [Scaling](docs/11-Scaling.md) | Horizontal & vertical scaling | 20 min |
| 12 | [Troubleshooting](docs/12-Troubleshooting.md) | 20+ common issues resolved | 60 min |
| 13 | [Best Practices](docs/13-Best-Practices.md) | Production configurations | 30 min |
| 14 | [Cleanup](docs/14-Cleanup.md) | Destroy cluster and AWS resources | 10 min |

---

## ⚡ Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/your-username/kubernetes-on-aws-ec2.git
cd kubernetes-on-aws-ec2

# 2. Review the prerequisites
cat docs/01-Prerequisites.md

# 3. Launch EC2 instances (follow docs/02-AWS-Architecture.md and docs/03-EC2-Setup.md)
# For quick reference, use the command sheets:
cat commands/master.md    # Setup commands for control plane node
cat commands/worker.md    # Setup commands for worker nodes

# 4. Follow each chapter sequentially:
#    04-Containerd.md → 05-Kubernetes-Installation.md → 06-Control-Plane.md
#    07-Calico.md → 08-Worker-Node.md → 09-Deploying-Applications.md

# 5. Deploy your first application
kubectl create deployment nginx --image=nginx
kubectl expose deployment nginx --port=80 --type=NodePort
```

---

## 📋 Prerequisites

Before starting, ensure you have:

| Requirement | Details | Check |
|-------------|---------|-------|
| **AWS Account** | [Create Free Tier Account](https://aws.amazon.com/free/) | ✅ |
| **AWS CLI** | Installed and configured (`aws configure`) | ✅ |
| **SSH Client** | OpenSSH (built into macOS/Linux) or PuTTY (Windows) | ✅ |
| **Text Editor** | VS Code, Vim, or any code editor | ✅ |
| **Basic Linux** | File navigation, package management, sudo | ✅ |
| **kubectl** | Will be installed during setup | ⏳ |
| **3-4 hours** | Total time for complete setup | ⏳ |

> ⚠️ **Cost Warning:** While this guide uses AWS Free Tier, you may incur charges if you exceed Free Tier limits. Always monitor your AWS billing dashboard.

---

## 🛠 Technologies Used

| Technology | Version | Purpose |
|------------|---------|---------|
| **Kubernetes** | v1.28+ | Container orchestration |
| **kubeadm** | v1.28+ | Cluster bootstrap tool |
| **kubelet** | v1.28+ | Node agent |
| **kubectl** | v1.28+ | CLI tool |
| **ContainerD** | v1.7+ | Container runtime |
| **Calico** | v3.26+ | CNI plugin & Network Policies |
| **AWS EC2** | t2.micro (Free Tier) | Compute instances |
| **Ubuntu** | 22.04 LTS | Operating system |
| **Linux Kernel** | 5.x+ | Host OS kernel |

---

## 📘 Concepts Covered

### Kubernetes Fundamentals
- Pods, Deployments, Services, Namespaces
- Control plane components (API Server, Scheduler, Controller Manager, etcd)
- kubelet and kube-proxy
- Container runtime interface (CRI)

### Networking
- Container Network Interface (CNI)
- Calico overlay networking
- Pod-to-pod communication
- Service networking (ClusterIP, NodePort, LoadBalancer)
- Network Policies

### AWS Infrastructure
- VPC design and subnetting
- Security Groups and NACLs
- EC2 instance lifecycle
- Elastic IPs and networking
- IAM roles and policies

### Operations
- Cluster lifecycle management
- Certificate management
- Node joining and taints/tolerations
- Application deployment patterns
- Rolling updates and rollbacks
- Horizontal Pod Autoscaler

### Troubleshooting
- Diagnostic commands
- Log analysis
- Common failure modes
- Recovery procedures

---

## 🗺 Learning Roadmap

```mermaid
graph LR
    A[Start Here] --> B[01-Prerequisites]
    B --> C[02-AWS-Architecture]
    C --> D[03-EC2-Setup]
    D --> E[04-Containerd]
    E --> F[05-Kubernetes-Installation]
    F --> G[06-Control-Plane]
    G --> H[07-Calico]
    H --> I[08-Worker-Node]
    I --> J[09-Deploying-Applications]
    J --> K[10-Services]
    K --> L[11-Scaling]
    L --> M[12-Troubleshooting]
    M --> N[13-Best-Practices]
    N --> O[14-Cleanup]
    
    style A fill:#4CAF50,color:white
    style O fill:#f44336,color:white
```

### Learning Path Options

| Path | Chapters | For Whom |
|------|----------|----------|
| 🟢 **Complete Journey** | 01 → 14 | Beginners, comprehensive learning |
| 🔵 **Quick Cluster** | 01 → 08 | Experienced users, fast setup |
| 🟡 **Application Focus** | 06 → 11 | Developers, application deployment |
| 🔴 **Troubleshooting** | 12 | Everyone (reference) |
| 🟣 **Best Practices** | 13 | Production preparation |

---

## 📸 Screenshots

> Screenshots are placeholders. Capture your own screenshots as you follow the guide.

| Chapter | Screenshot | Description |
|---------|------------|-------------|
| 02 | ![AWS Console](screenshots/placeholder.md) | AWS Management Console |
| 03 | ![EC2 Dashboard](screenshots/placeholder.md) | EC2 Instance Dashboard |
| 03 | ![Security Groups](screenshots/placeholder.md) | Security Group Configuration |
| 03 | ![SSH Session](screenshots/placeholder.md) | SSH into EC2 Instance |
| 06 | ![kubeadm init](screenshots/placeholder.md) | kubeadm init Output |
| 06 | ![kubectl get nodes](screenshots/placeholder.md) | Cluster Nodes Status |
| 07 | ![Calico Pods](screenshots/placeholder.md) | Calico Running Pods |
| 08 | ![Worker Join](screenshots/placeholder.md) | Worker Node Joining |
| 09 | ![NGINX Deployment](screenshots/placeholder.md) | NGINX Deployment Running |
| 09 | ![kubectl get pods](screenshots/placeholder.md) | Running Pods |
| 10 | ![Services](screenshots/placeholder.md) | Service Types |
| 11 | ![Scaling](screenshots/placeholder.md) | Scaled Deployments |
| 12 | ![Troubleshooting](screenshots/placeholder.md) | Troubleshooting in Action |

---

## 🔧 Troubleshooting

Encountering issues? We've got you covered with a dedicated [Troubleshooting Chapter](docs/12-Troubleshooting.md) covering:

| Issue | Symptom | Quick Fix |
|-------|---------|-----------|
| Node NotReady | `kubectl get nodes` shows NotReady | Check kubelet status, verify CNI |
| CoreDNS Pending | CoreDNS pods stuck in Pending | Install Calico CNI plugin |
| Containerd Errors | `crictl ps` fails | Restart containerd service |
| Certificate Expired | API server not responding | Regenerate certificates |
| Token Expired | Worker join fails | Generate new join token |
| Network Issues | Pods can't communicate | Check Calico, security groups |
| Security Groups | SSH timeout | Verify inbound rules |

---

## 🚀 Future Enhancements

- [ ] **Ingress Controller** — Add NGINX Ingress controller guide
- [ ] **Helm Charts** — Package management with Helm
- [ ] **Monitoring** — Prometheus + Grafana stack
- [ ] **Logging** — EFK/ELK stack setup
- [ ] **CI/CD** — GitOps with ArgoCD
- [ ] **Storage** — Dynamic volume provisioning with EBS
- [ ] **Auto-scaling** — Cluster Autoscaler
- [ ] **Service Mesh** — Istio or Linkerd integration
- [ ] **Terraform** — Infrastructure as Code module
- [ ] **Ansible** — Configuration management playbooks
- [ ] **Security** — OPA/Gatekeeper policies
- [ ] **Backup** — Velero backup and restore

---

## 🤝 Contribution Guide

We welcome contributions! Here's how you can help:

### How to Contribute

1. **Fork** the repository
2. **Create** a feature branch: `git checkout -b feature/amazing-feature`
3. **Commit** your changes: `git commit -m 'Add amazing feature'`
4. **Push** to the branch: `git push origin feature/amazing-feature`
5. **Open** a Pull Request

### Contribution Guidelines

| Area | Guidelines |
|------|------------|
| **Documentation** | Follow existing style, include diagrams, test commands |
| **Code** | Add comments, follow best practices, test thoroughly |
| **Diagrams** | Use Mermaid, keep them simple and clear |
| **Issues** | Use templates, include reproduction steps |
| **PRs** | Reference related issues, keep changes focused |

### Code of Conduct

Please read our [Code of Conduct](CODE_OF_CONDUCT.md) before contributing.

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

## ⭐ Support the Project

If this repository helped you:

- ⭐ **Star** the repository
- 🍴 **Fork** it to share with others
- 📢 **Share** it on LinkedIn, Twitter, or with your team
- 🐛 **Report** issues you encounter
- 📝 **Contribute** improvements

---

## 📬 Contact

- **Project Maintainer:** [Your Name](https://github.com/your-username)
- **Email:** your.email@example.com
- **LinkedIn:** [Your LinkedIn](https://linkedin.com/in/your-profile)
- **Twitter:** [@yourhandle](https://twitter.com/yourhandle)

---

<p align="center">
  <strong>Built with ❤️ for the Kubernetes Community</strong>
  <br/>
  <sub>If you found this valuable, consider ⭐ starring the repository!</sub>
</p>

---

**Next Chapter:** [📖 01 - Prerequisites →](docs/01-Prerequisites.md)

