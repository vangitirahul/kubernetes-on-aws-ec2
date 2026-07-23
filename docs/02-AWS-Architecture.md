# Chapter 02: AWS Architecture & VPC Design

> **Objective:** Design the network infrastructure for your Kubernetes cluster — VPC, subnets, routing, internet gateway, and security groups.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Design and create a VPC for Kubernetes cluster |
| **Prerequisites** | AWS account, IAM user, AWS CLI configured (see [Chapter 01](01-Prerequisites.md)) |
| **Background Concepts** | VPC, subnetting, CIDR, routing, security groups, NACLs |
| **Architecture** | Complete VPC design with public/private subnets |
| **Step-by-Step** | VPC creation, subnet creation, internet gateway, route tables, SG |
| **Verification** | Validate VPC setup |
| **Common Mistakes** | Wrong CIDR, missing IGW, incorrect routes |
| **Troubleshooting** | Connectivity issues, misconfigured SGs |
| **Best Practices** | Tagging, multi-AZ, naming conventions |
| **Next Chapter** | EC2 Instance Setup |

---

## 🎯 Objective

By the end of this chapter, you will:

1. ✅ Understand **VPC architecture** for Kubernetes
2. ✅ Create a **VPC** with proper CIDR blocks
3. ✅ Configure **public and private subnets**
4. ✅ Set up an **Internet Gateway** for external access
5. ✅ Configure **Route Tables** for traffic flow
6. ✅ Create **Security Groups** for node communication
7. ✅ Understand **why** each component is necessary

---

## 📝 Prerequisites

| Requirement | Reference | Status |
|-------------|-----------|--------|
| AWS Account | [Chapter 01 — Step 1](01-Prerequisites.md#step-1-create-an-aws-account) | ✅ |
| IAM User with EC2 permissions | [Chapter 01 — Step 3](01-Prerequisites.md#step-3-create-an-iam-user) | ✅ |
| AWS CLI configured | [Chapter 01 — Step 6](01-Prerequisites.md#step-6-configure-aws-cli) | ✅ |
| Basic networking knowledge | Read below | ⏳ |

---

## 🧠 Background Concepts

### What is a VPC?

A **Virtual Private Cloud (VPC)** is a logically isolated section of the AWS cloud where you can launch AWS resources. Think of it as your own private data center in the cloud.

```
    ┌─────────────────────────────────────────────────────────────┐
    │                     AWS Cloud                               │
    │                                                              │
    │   ┌─────────────────────────────────────────────────────┐   │
    │   │                  Your VPC (10.0.0.0/16)             │   │
    │   │                                                     │   │
    │   │   ┌────────────────┐     ┌────────────────┐        │   │
    │   │   │  Public Subnet │     │ Private Subnet  │        │   │
    │   │   │  10.0.1.0/24   │     │  10.0.2.0/24   │        │   │
    │   │   │                │     │                │        │   │
    │   │   │  [EC2]         │     │  [RDS]         │        │   │
    │   │   │  [ALB]         │     │  [Internal]    │        │   │
    │   │   └────────────────┘     └────────────────┘        │   │
    │   │                                                     │   │
    │   │              ┌──────────────────┐                   │   │
    │   │              │ Internet Gateway │                   │   │
    │   │              └──────────────────┘                   │   │
    │   └─────────────────────────────────────────────────────┘   │
    │                                                              │
    └─────────────────────────────────────────────────────────────┘
```

### What is CIDR Notation?

**CIDR (Classless Inter-Domain Routing)** defines IP address ranges. For example:

| CIDR | IP Range | Number of IPs | Use Case |
|------|----------|---------------|----------|
| `10.0.0.0/16` | 10.0.0.0 — 10.0.255.255 | 65,536 | Entire VPC |
| `10.0.1.0/24` | 10.0.1.0 — 10.0.1.255 | 256 | Public subnet |
| `10.0.2.0/24` | 10.0.2.0 — 10.0.2.255 | 256 | Private subnet |
| `10.244.0.0/16` | 10.244.0.0 — 10.244.255.255 | 65,536 | Kubernetes pods |

> 💡 **Note:** AWS reserves 5 IPs per subnet (network, gateway, reserved by AWS, broadcast). A `/24` subnet gives you 251 usable IPs.

### Why This VPC Design for Kubernetes?

```mermaid
graph TB
    subgraph "VPC Design Rationale"
        A[VPC 10.0.0.0/16] --> B[Public Subnet 10.0.1.0/24]
        A --> C[Public Subnet 10.0.2.0/24]
        
        B --> D[Control Plane Node<br/>Needs internet for images]
        C --> E[Worker Nodes<br/>Needs internet for images]
        
        D --> F[Why Public?]
        E --> F
        
        F --> G[1. Pull container images from registries]
        F --> H[2. Download tools and updates]
        F --> I[3. SSH access for management]
        F --> J[4. Simpler for learning<br/>(Production uses private subnets)]
    end
```

**Why public subnets for this guide?**
- **AWS Free Tier** doesn't support NAT Gateway (required for private subnets)
- **Simpler architecture** for beginners
- **Direct SSH access** for troubleshooting
- **All nodes** need internet to pull container images

> ⚠️ **Production Note:** In production, control plane and worker nodes should be in **private subnets** with a NAT Gateway for outbound internet access. Load balancers go in public subnets.

### What are Security Groups?

**Security Groups** act as virtual firewalls for your EC2 instances. They control inbound and outbound traffic.

| Security Group | Purpose | Rules |
|----------------|---------|-------|
| **k8s-master-sg** | Control plane access | SSH (22), API Server (6443), etc. |
| **k8s-worker-sg** | Worker node access | SSH (22), kubelet (10250), NodePort (30000-32767) |
| **k8s-shared-sg** | Inter-node communication | All internal traffic |

---

## 🏗 Architecture Diagram

### Complete VPC Architecture

```mermaid
graph TB
    IG[Internet Gateway]
    
    subgraph "VPC: 10.0.0.0/16"
        subgraph "Public RT"
            PRT[Public Route Table<br/>0.0.0.0/0 → IGW]
        end
        
        subgraph "AZ: us-east-1a"
            SN1[Public Subnet A<br/>10.0.1.0/24]
        end
        
        subgraph "AZ: us-east-1b"
            SN2[Public Subnet B<br/>10.0.2.0/24]
        end
        
        subgraph "Security Groups"
            SG_MASTER[k8s-master-sg]
            SG_WORKER[k8s-worker-sg]
            SG_SHARED[k8s-shared-sg]
        end
        
        subgraph "EC2 Instances"
            MASTER[Control Plane<br/>t2.micro]
            WORKER1[Worker Node 1<br/>t2.micro]
            WORKER2[Worker Node 2<br/>t2.micro]
        end
    end
    
    INTERNET[Internet] --> IG
    IG --> PRT
    PRT --> SN1
    PRT --> SN2
    
    SN1 --> MASTER
    SN2 --> WORKER1
    SN2 --> WORKER2
    
    MASTER --> SG_MASTER
    WORKER1 --> SG_WORKER
    WORKER2 --> SG_WORKER
    SG_MASTER -.-> SG_SHARED
    SG_WORKER -.-> SG_SHARED
    
    style IG fill:#FF9900,color:white
    style VPC fill:#232F3E,color:white
    style MASTER fill:#326CE5,color:white
    style WORKER1 fill:#326CE5,color:white
    style WORKER2 fill:#326CE5,color:white
```

### Traffic Flow Diagram

```mermaid
graph LR
    subgraph "External -> Master"
        SSH1[SSH:22] -->|Your IP| MASTER[Master]
        KUBECTL[kubectl:6443] -->|Your IP| MASTER
    end
    
    subgraph "External -> Workers"
        SSH2[SSH:22] -->|Your IP| WORKER[Worker]
        APP[App:30000-32767] -->|Any| WORKER
    end
    
    subgraph "Internal Traffic"
        MASTER -->|10250| WORKER
        MASTER -->|179,5473| WORKER
        WORKER -->|179,5473| MASTER
        WORKER1 -->|10250| WORKER2
        PODS[Pod CIDR<br/>10.244.0.0/16] -->|All| ALL_NODES[All Nodes]
    end
    
    style MASTER fill:#326CE5,color:white
    style WORKER fill:#326CE5,color:white
```

---

## 📝 Step-by-Step Guide

### Step 1: Create the VPC

```bash
# Create VPC with CIDR 10.0.0.0/16
aws ec2 create-vpc \
    --cidr-block 10.0.0.0/16 \
    --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=k8s-vpc}]'

# Expected output (note VpcId):
{
    "Vpc": {
        "VpcId": "vpc-0a1b2c3d4e5f67890",
        "CidrBlock": "10.0.0.0/16",
        ...
    }
}

# Store VPC ID in a variable (replace with your VpcId)
VPC_ID="vpc-0a1b2c3d4e5f67890"

# Enable DNS hostnames (important for Kubernetes)
aws ec2 modify-vpc-attribute \
    --vpc-id $VPC_ID \
    --enable-dns-hostnames '{"Value":true}'
```

**Command Explanation:**
- `create-vpc`: Creates a new VPC with the specified IP range
- `--cidr-block 10.0.0.0/16`: 65,536 IP addresses — plenty for our cluster
- `--tag-specifications`: Adds a `Name` tag for easy identification
- `modify-vpc-attribute --enable-dns-hostnames`: Allows EC2 instances to get DNS hostnames (required for Kubernetes)

> 💡 **Why this CIDR?** `10.0.0.0/16` is a standard private IP range that won't conflict with corporate networks (which use `10.x.x.x`, `172.x.x.x`, or `192.168.x.x`).

### Step 2: Create Subnets

We'll create two public subnets in different Availability Zones for high availability.

```bash
# Create public subnet in us-east-1a
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.1.0/24 \
    --availability-zone us-east-1a \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=k8s-subnet-public-1a}]'

# Store subnet IDs
SUBNET_PUBLIC_1A="subnet-1a2b3c4d5e6f78901"  # Replace with actual

# Create public subnet in us-east-1b
aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.2.0/24 \
    --availability-zone us-east-1b \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=k8s-subnet-public-1b}]'

SUBNET_PUBLIC_1B="subnet-2b3c4d5e6f789012"  # Replace with actual

# Enable auto-assign public IPs (so instances get public IPs automatically)
aws ec2 modify-subnet-attribute \
    --subnet-id $SUBNET_PUBLIC_1A \
    --map-public-ip-on-launch

aws ec2 modify-subnet-attribute \
    --subnet-id $SUBNET_PUBLIC_1B \
    --map-public-ip-on-launch
```

**Why two subnets?** Kubernetes can spread pods across multiple Availability Zones for high availability. If one AZ goes down, your application stays up in the other AZ.

### Step 3: Create and Attach Internet Gateway

```bash
# Create Internet Gateway
aws ec2 create-internet-gateway \
    --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=k8s-igw}]'

# Store IGW ID
IGW_ID="igw-0a1b2c3d4e5f67890"  # Replace with actual

# Attach IGW to VPC
aws ec2 attach-internet-gateway \
    --internet-gateway-id $IGW_ID \
    --vpc-id $VPC_ID
```

**Why an Internet Gateway?** Without an IGW, your EC2 instances cannot:
- Download software updates
- Pull container images from Docker Hub
- Be accessed via SSH from the internet

### Step 4: Configure Route Tables

```bash
# Create a public route table
aws ec2 create-route-table \
    --vpc-id $VPC_ID \
    --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=k8s-rt-public}]'

# Store Route Table ID
RT_PUBLIC_ID="rtb-0a1b2c3d4e5f67890"  # Replace with actual

# Add route to internet via IGW
aws ec2 create-route \
    --route-table-id $RT_PUBLIC_ID \
    --destination-cidr-block 0.0.0.0/0 \
    --gateway-id $IGW_ID

# Associate subnets with the route table
aws ec2 associate-route-table \
    --route-table-id $RT_PUBLIC_ID \
    --subnet-id $SUBNET_PUBLIC_1A

aws ec2 associate-route-table \
    --route-table-id $RT_PUBLIC_ID \
    --subnet-id $SUBNET_PUBLIC_1B
```

**Routing Logic:**
```
Destination        Target
10.0.0.0/16        local        (within VPC — stays inside)
0.0.0.0/0          igw-xxx      (internet traffic → Internet Gateway)
```

### Step 5: Create Security Groups

#### Master Node Security Group

```bash
# Create security group for master node
aws ec2 create-security-group \
    --group-name k8s-master-sg \
    --description "Security group for Kubernetes master node" \
    --vpc-id $VPC_ID

# Store SG ID
MASTER_SG_ID="sg-0a1b2c3d4e5f67890"  # Replace with actual

# SSH access from your IP (replace with YOUR public IP)
aws ec2 authorize-security-group-ingress \
    --group-id $MASTER_SG_ID \
    --protocol tcp \
    --port 22 \
    --cidr $(curl -s http://checkip.amazonaws.com)/32

# Kubernetes API Server (kubectl access)
aws ec2 authorize-security-group-ingress \
    --group-id $MASTER_SG_ID \
    --protocol tcp \
    --port 6443 \
    --cidr $(curl -s http://checkip.amazonaws.com)/32

# Allow all traffic within the VPC (for pods and services)
aws ec2 authorize-security-group-ingress \
    --group-id $MASTER_SG_ID \
    --protocol -1 \
    --port -1 \
    --cidr 10.0.0.0/16
```

#### Worker Node Security Group

```bash
# Create security group for worker nodes
aws ec2 create-security-group \
    --group-name k8s-worker-sg \
    --description "Security group for Kubernetes worker nodes" \
    --vpc-id $VPC_ID

WORKER_SG_ID="sg-1b2c3d4e5f6789012"  # Replace with actual

# SSH access from your IP
aws ec2 authorize-security-group-ingress \
    --group-id $WORKER_SG_ID \
    --protocol tcp \
    --port 22 \
    --cidr $(curl -s http://checkip.amazonaws.com)/32

# Allow all traffic within the VPC
aws ec2 authorize-security-group-ingress \
    --group-id $WORKER_SG_ID \
    --protocol -1 \
    --port -1 \
    --cidr 10.0.0.0/16

# NodePort services (applications)
aws ec2 authorize-security-group-ingress \
    --group-id $WORKER_SG_ID \
    --protocol tcp \
    --port 30000-32767 \
    --cidr 0.0.0.0/0
```

#### Shared Security Group (for cross-SG communication)

```bash
# Create shared security group
aws ec2 create-security-group \
    --group-name k8s-shared-sg \
    --description "Security group for cross-node communication" \
    --vpc-id $VPC_ID

SHARED_SG_ID="sg-2c3d4e5f678901234"  # Replace with actual

# Allow all traffic from master SG
aws ec2 authorize-security-group-ingress \
    --group-id $SHARED_SG_ID \
    --protocol -1 \
    --port -1 \
    --source-group $MASTER_SG_ID

# Allow all traffic from worker SG
aws ec2 authorize-security-group-ingress \
    --group-id $SHARED_SG_ID \
    --protocol -1 \
    --port -1 \
    --source-group $WORKER_SG_ID
```

### Security Group Port Reference

| Port | Protocol | Component | Direction | Notes |
|------|----------|-----------|-----------|-------|
| 22 | TCP | SSH | Inbound | Admin access |
| 6443 | TCP | kube-apiserver | Inbound | Kubectl access |
| 2379-2380 | TCP | etcd | Internal | Control plane only |
| 10250 | TCP | kubelet | Internal | Node metrics, exec |
| 10259 | TCP | kube-scheduler | Internal | Control plane |
| 10257 | TCP | kube-controller-manager | Internal | Control plane |
| 179 | TCP | Calico (BGP) | Internal | Pod networking |
| 5473 | TCP | Calico (Typha) | Internal | Network policy |
| 30000-32767 | TCP | NodePort Services | Inbound | Application access |

---

## ✅ Verification Checklist

| # | Command | Expected Result | Status |
|---|---------|----------------|--------|
| 1 | `aws ec2 describe-vpcs --vpc-ids $VPC_ID` | VPC with `State: "available"` | ⬜ |
| 2 | `aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID"` | 2 subnets, both `State: "available"` | ⬜ |
| 3 | `aws ec2 describe-internet-gateways` | IGW attached to VPC | ⬜ |
| 4 | `aws ec2 describe-route-tables --route-table-ids $RT_PUBLIC_ID` | Route to `0.0.0.0/0` via IGW | ⬜ |
| 5 | `aws ec2 describe-security-groups --group-ids $MASTER_SG_ID` | Correct inbound rules | ⬜ |
| 6 | `aws ec2 describe-security-groups --group-ids $WORKER_SG_ID` | Correct inbound rules | ⬜ |

> 💡 **Tip:** Save all IDs (VPC, subnet, SG, IGW) in a file or as environment variables for later use.

---

## ❌ Common Mistakes

| Mistake | Symptom | Solution |
|---------|---------|----------|
| **Wrong CIDR** | Can't connect between instances | Ensure all subnets are within VPC CIDR |
| **Missing IGW** | No internet access | Attach IGW and add route |
| **Missing route** | Traffic to internet fails | Add `0.0.0.0/0` route to IGW |
| **No DNS hostnames** | Instances get private IPs only | Enable DNS hostnames in VPC |
| **Too restrictive SG** | Can't SSH or cluster won't work | Allow VPC CIDR traffic |
| **Wrong AZ** | Subnet creation fails | Check available AZs with `aws ec2 describe-availability-zones` |
| **SG attached to wrong VPC** | Can't assign to instances | Create SG in correct VPC |

---

## 🔧 Troubleshooting

### Issue: Subnet creation fails with "InvalidSubnet.Conflict"

**Symptom:**
```bash
An error occurred (InvalidSubnet.Conflict) when calling the CreateSubnet operation:
The CIDR '10.0.1.0/24' conflicts with another subnet
```

**Root Cause:** The CIDR overlaps with an existing subnet in the VPC.

**Resolution:**
```bash
# Check existing subnets
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID"
# Use a different CIDR that doesn't overlap
```

### Issue: No internet from instances

**Symptom:** Can't `apt-get update` or `curl` external URLs.

**Root Cause:** Missing IGW, route, or SG rules.

**Diagnosis:**
```bash
# Check IGW attachment
aws ec2 describe-internet-gateways --filters "Name=attachment.vpc-id,Values=$VPC_ID"

# Check route table
aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID"

# Check SG rules
aws ec2 describe-security-groups --group-ids $MASTER_SG_ID
```

### Issue: Can't SSH into instance

**Symptom:** `ssh: connect to host <IP> port 22: Connection timed out`

**Root Cause:** SG missing SSH rule, or SSH port not open.

**Resolution:**
```bash
# Verify SG has SSH rule
aws ec2 describe-security-groups --group-ids $MASTER_SG_ID

# Add SSH rule if missing
aws ec2 authorize-security-group-ingress \
    --group-id $MASTER_SG_ID \
    --protocol tcp \
    --port 22 \
    --cidr YOUR_IP/32
```

---

## ✅ Best Practices

| Practice | Implementation | Why |
|----------|---------------|-----|
| **Tag everything** | `Key=Name,Value=...` | Easy identification in AWS console |
| **Use multiple AZs** | 2+ Availability Zones | High availability for production |
| **Document CIDR blocks** | Keep a spreadsheet | Avoid IP conflicts |
| **Least privilege SG** | Specific ports, specific sources | Security |
| **Enable VPC Flow Logs** | Capture network traffic | Troubleshooting and audit |
| **Use VPC Peering** | Connect multiple VPCs | Production multi-cluster |
| **CloudFormation/Terraform** | Infrastructure as Code | Repeatable deployments |

---

## 📝 FAQ

**Q: Why not use the default VPC?**
A: The default VPC has limited control. Creating a custom VPC gives you full control over CIDR, subnets, routing, and security groups. Plus, it's a better learning experience.

**Q: Can I use private subnets instead?**
A: Yes, but you'll need a NAT Gateway ($0.045/hour) for internet access. This guide uses public subnets for Free Tier compatibility.

**Q: How many subnets do I need?**
A: Minimum 1. For high availability, use 2 in different Availability Zones.

**Q: What if I accidentally create resources in the wrong region?**
A: Set your default region with `aws configure set region us-east-1` or always pass `--region us-east-1` in commands.

**Q: How do I delete everything when I'm done?**
A: See [Chapter 14: Cleanup](14-Cleanup.md) for complete teardown instructions.

---

## 🎯 Interview Questions

**Q1: Explain the difference between a public subnet and a private subnet.**

<details>
<summary>Click for Answer</summary>

A **public subnet** has a route to an Internet Gateway (IGW) via its route table, so instances can receive inbound traffic from the internet. A **private subnet** does not have a direct route to an IGW; instances in private subnets can only reach the internet through a NAT Gateway (outbound only). In our setup, we use public subnets for direct internet access and SSH management.
</details>

**Q2: What is the difference between Security Groups and Network ACLs?**

<details>
<summary>Click for Answer</summary>

| Feature | Security Group | Network ACL |
|---------|---------------|-------------|
| **Scope** | Instance-level | Subnet-level |
| **Rules** | Allow only | Allow and Deny |
| **State** | Stateful (return traffic automatically allowed) | Stateless (return traffic must be explicitly allowed) |
| **Evaluation** | All rules evaluated together | Rules evaluated in order (lowest number first) |
| **Use case** | Fine-grained instance security | Broad subnet boundary control |
</details>

**Q3: Why are multiple Availability Zones important for Kubernetes?**

<details>
<summary>Click for Answer</summary>

Multiple AZs provide:
- **High availability**: If one AZ fails, pods in other AZs continue running
- **Fault tolerance**: Applications survive data center failures
- **Rolling updates**: Update pods in one AZ while others serve traffic
- **Disaster recovery**: Distribute workloads across physical locations

However, for learning, a single AZ is sufficient. Multi-AZ is for production readiness.
</details>

**Q4: How does an Internet Gateway work at the network level?**

<details>
<summary>Click for Answer</summary>

An Internet Gateway (IGW) is a horizontally scaled, redundant AWS-managed service that acts as a NAT (Network Address Translation) device for your VPC. It translates the private IP of your EC2 instance to the IGW's public IP and handles the return traffic mapping. Without an IGW, instances in a VPC cannot communicate with the internet, even with a public IP assigned.
</details>

**Q5: What is the `0.0.0.0/0` route and why is it needed?**

<details>
<summary>Click for Answer</summary>

`0.0.0.0/0` represents all IPv4 addresses — it's a "default route" that catches all traffic not destined for the local VPC CIDR. In our route table, we send this traffic to the Internet Gateway so instances can reach the internet. Without this route, traffic to external IPs (like Docker Hub or Ubuntu repos) would be dropped.
</details>

---

## 📚 Summary

In this chapter, you've designed and built the network foundation for your Kubernetes cluster:

| Component | Purpose | Status |
|-----------|---------|--------|
| **VPC** | Isolated network environment | ✅ |
| **Public Subnets** | Instance placement and internet access | ✅ |
| **Internet Gateway** | External connectivity | ✅ |
| **Route Tables** | Traffic routing rules | ✅ |
| **Security Groups** | Instance-level firewalls | ✅ |
| **Network Architecture** | Traffic flow understanding | ✅ |

**Key Takeaways:**
- VPC provides network isolation for your cluster
- Public subnets give instances internet access
- Security Groups control traffic at the instance level
- Proper routing is essential for connectivity
- The architecture scales for production use

---

## ➡️ Next Chapter

**[03 — EC2 Setup](03-EC2-Setup.md)**: Launch EC2 instances for your control plane and worker nodes, configure SSH access, and prepare the operating system.

---

## 🔗 Cross-References

- [Chapter 01: Prerequisites](01-Prerequisites.md)
- [Chapter 03: EC2 Setup](03-EC2-Setup.md) — Launch instances in this VPC
- [Chapter 07: Calico](07-Calico.md) — CNI networking depends on VPC design
- [Command Reference: Master Node](../commands/master.md)
- [Troubleshooting Guide](12-Troubleshooting.md)
- [Best Practices](13-Best-Practices.md)

