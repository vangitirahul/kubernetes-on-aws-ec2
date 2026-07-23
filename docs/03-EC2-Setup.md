# Chapter 03: EC2 Instance Setup

> **Objective:** Launch EC2 instances for the Kubernetes control plane and worker nodes, configure SSH access, and prepare the operating system for Kubernetes installation.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Launch and configure EC2 instances for Kubernetes |
| **Prerequisites** | VPC, subnets, security groups from [Chapter 02](02-AWS-Architecture.md) |
| **Background Concepts** | EC2 instance types, AMIs, user data, SSH, EBS volumes |
| **Architecture** | Instance placement in VPC, storage layout |
| **Step-by-Step** | Launch master and worker instances, SSH config, system prep |
| **Verification** | Confirm all instances are running and reachable |
| **Common Mistakes** | Instance type, AMI selection, missing SSH key |
| **Troubleshooting** | SSH issues, instance termination, EBS problems |
| **Best Practices** | Instance sizing, tagging, cost optimization |
| **Next Chapter** | ContainerD Installation |

---

## 🎯 Objective

By the end of this chapter, you will:

1. ✅ Launch **EC2 instances** for control plane and worker nodes
2. ✅ Configure **SSH access** to all instances
3. ✅ Understand **instance types** and their role in Kubernetes
4. ✅ Perform **system preparation** — disabling swap, loading modules
5. ✅ Verify **network connectivity** between nodes
6. ✅ Understand the **AMI selection** and version compatibility

---

## 📝 Prerequisites

| Requirement | Reference | Status |
|-------------|-----------|--------|
| AWS Account | [Chapter 01](01-Prerequisites.md) | ✅ |
| VPC with subnets | [Chapter 02](02-AWS-Architecture.md) | ✅ |
| Security groups | [Chapter 02](02-AWS-Architecture.md) | ✅ |
| Key pair (k8s-key.pem) | [Chapter 01 — Step 4](01-Prerequisites.md#step-4-create-an-ec2-key-pair) | ✅ |
| AWS CLI configured | [Chapter 01 — Step 6](01-Prerequisites.md#step-6-configure-aws-cli) | ✅ |

---

## 🧠 Background Concepts

### What is an EC2 Instance?

Amazon **Elastic Compute Cloud (EC2)** provides resizable virtual machines in the cloud. Each EC2 instance is a virtual server with CPU, memory, storage, and networking that you can launch in minutes.

### Instance Types for Kubernetes

| Instance Type | vCPU | RAM | Network | Cost (On-Demand) | Best For |
|---------------|------|-----|---------|-------------------|----------|
| **t2.micro** (Free Tier) | 1 | 1 GB | Low-Moderate | $0.0116/hr | Learning, small clusters |
| **t2.small** | 1 | 2 GB | Moderate | $0.023/hr | Minimal production |
| **t3.medium** | 2 | 4 GB | Moderate | $0.0416/hr | Small production |
| **t3.large** | 2 | 8 GB | High | $0.0832/hr | Production control plane |

> ⚠️ **Important:** `t2.micro` is the **minimum** for Kubernetes. It works for learning but will be slow. For a better experience, use `t3.medium` (though it's not Free Tier eligible).

### What is an AMI?

An **Amazon Machine Image (AMI)** is a template for creating EC2 instances. It includes the operating system, application server, and configurations. For Kubernetes, we use:

| AMI | Version | Why |
|-----|---------|-----|
| **Ubuntu 22.04 LTS** | 22.04 | Best Kubernetes support, up-to-date packages |
| **Ubuntu 20.04 LTS** | 20.04 | Stable, well-tested, older |
| **Amazon Linux 2** | 2.x | AWS-native, but different package manager |
| **Debian 11** | 11 | Minimal, stable |

> 💡 **Why Ubuntu 22.04?** It has the best balance of up-to-date packages, Kubernetes compatibility, and community support. `containerd` and `kubeadm` work out of the box.

### Kubernetes Node Requirements

```mermaid
graph TB
    subgraph "Kubernetes Node Requirements"
        A[2 GB RAM minimum] --> B[Can run etcd + kube-system pods]
        C[2 CPU cores] --> D[Schedule pods efficiently]
        E[20 GB disk] --> F[Container images + logs]
        G[Network connectivity] --> H[Pod-to-pod communication]
        I[Unique hostname] --> J[Avoid naming conflicts]
        K[Disabled swap] --> L[kubelet requirement]
    end
```

### System Preparation Overview

```mermaid
graph LR
    A[Fresh Ubuntu 22.04] --> B[Disable Swap]
    A --> C[Load Kernel Modules]
    A --> D[Set Sysctl Params]
    A --> E[Configure Hostname]
    A --> F[Update /etc/hosts]
    A --> G[Open Required Ports]
    
    B --> H[Ready for ContainerD]
    C --> H
    D --> H
    E --> H
    F --> H
    G --> H
    
    style H fill:#4CAF50,color:white
```

**Why disable swap?** Kubernetes relies on kubelet to manage memory. If swap is enabled, kubelet can't accurately track memory usage, leading to scheduling issues and unpredictable pod eviction.

> 📖 **Deep Dive:** The `--fail-swap-on` flag (default: true) in kubelet causes it to fail if swap is enabled. This is because Linux swap can cause the kubelet to make incorrect scheduling decisions based on available memory.

---

## 🏗 Architecture Diagram

### Instance Layout

```mermaid
graph TB
    subgraph "AWS Cloud"
        subgraph "VPC 10.0.0.0/16"
            subgraph "Public Subnet 10.0.1.0/24 (us-east-1a)"
                MASTER[Control Plane<br/>k8s-master<br/>t2.micro<br/>10.0.1.10]
            end
            
            subgraph "Public Subnet 10.0.2.0/24 (us-east-1b)"
                W1[Worker Node 1<br/>k8s-worker-1<br/>t2.micro<br/>10.0.2.10]
                W2[Worker Node 2<br/>k8s-worker-2<br/>t2.micro<br/>10.0.2.11]
            end
            
            subgraph "Security Groups"
                SG_M[k8s-master-sg<br/>SSH:22, API:6443, All Internal]
                SG_W[k8s-worker-sg<br/>SSH:22, NodePort:30000-32767, All Internal]
            end
        end
        
        IG[Internet Gateway]
    end
    
    USER[You<br/>SSH + kubectl] --> IG
    IG --> MASTER
    IG --> W1
    IG --> W2
    MASTER --> SG_M
    W1 --> SG_W
    W2 --> SG_W
    
    style MASTER fill:#326CE5,color:white
    style W1 fill:#FF9900,color:white
    style W2 fill:#FF9900,color:white
    style USER fill:#4CAF50,color:white
```

### Instance Specifications

| Node | Instance Type | vCPU | RAM | Root Volume | Private IP | Public IP |
|------|---------------|------|-----|-------------|------------|-----------|
| **k8s-master** | t2.micro | 1 | 1 GB | 20 GB gp2 | 10.0.1.10 | Auto-assigned |
| **k8s-worker-1** | t2.micro | 1 | 1 GB | 20 GB gp2 | 10.0.2.10 | Auto-assigned |
| **k8s-worker-2** | t2.micro | 1 | 1 GB | 20 GB gp2 | 10.0.2.11 | Auto-assigned |

---

## 📝 Step-by-Step Guide

### Step 1: Find the Latest Ubuntu 22.04 AMI

First, find the correct AMI ID for Ubuntu 22.04 in your region:

```bash
# Find the latest Ubuntu 22.04 LTS AMI
aws ec2 describe-images \
    --owners 099720109477 \
    --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*" \
    --query 'Images | sort_by(@, &CreationDate) | [-1]' \
    --output table

# Get just the AMI ID
AMI_ID=$(aws ec2 describe-images \
    --owners 099720109477 \
    --filters "Name=name,Values=ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*" \
    --query 'Images | sort_by(@, &CreationDate) | [-1].[ImageId]' \
    --output text)

echo "AMI ID: $AMI_ID"
# Expected: ami-0c55b159cbfafe1f0 (varies by region)
```

**Command Explanation:**
- `--owners 099720109477`: Canonical's (Ubuntu's) AWS account ID
- `--filters`: Finds Ubuntu 22.04 HVM SSD images
- `sort_by(@, &CreationDate) | [-1]`: Gets the most recent image
- `--output text`: Returns just the AMI ID as plain text

> 💡 **Note:** AMI IDs are **region-specific**. An AMI ID in `us-east-1` won't work in `us-west-2`.

### Step 2: Launch the Control Plane Instance

```bash
# Set variables (replace with your values from Chapter 02)
VPC_ID="vpc-0a1b2c3d4e5f67890"
SUBNET_PUBLIC_1A="subnet-1a2b3c4d5e6f78901"
MASTER_SG_ID="sg-0a1b2c3d4e5f67890"
KEY_NAME="k8s-key"
AMI_ID="ami-0c55b159cbfafe1f0"  # Replace with actual AMI ID from Step 1

# Launch the master node
aws ec2 run-instances \
    --image-id $AMI_ID \
    --instance-type t2.micro \
    --key-name $KEY_NAME \
    --subnet-id $SUBNET_PUBLIC_1A \
    --security-group-ids $MASTER_SG_ID \
    --private-ip-address 10.0.1.10 \
    --block-device-mappings '[{"DeviceName":"/dev/sda1","Ebs":{"VolumeSize":20,"VolumeType":"gp2"}}]' \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=k8s-master}]' \
    --user-data '#!/bin/bash
sed -i "s/127.0.0.1.*k8s-master/127.0.1.1 k8s-master/" /etc/hosts
hostnamectl set-hostname k8s-master'

# Expected output contains InstanceId
{
    "Instances": [{
        "InstanceId": "i-0a1b2c3d4e5f67890",
        ...
    }]
}

# Store instance ID
MASTER_INSTANCE_ID="i-0a1b2c3d4e5f67890"
```

**Command Explanation (each parameter):**

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `--image-id` | AMI ID | Which OS to use (Ubuntu 22.04) |
| `--instance-type` | t2.micro | Free Tier eligible, sufficient for learning |
| `--key-name` | k8s-key | SSH key pair for access |
| `--subnet-id` | subnet-xxx | Which subnet to launch in |
| `--security-group-ids` | sg-xxx | Firewall rules |
| `--private-ip-address` | 10.0.1.10 | **Static** private IP (important!) |
| `--block-device-mappings` | 20 GB gp2 | Root volume size and type |
| `--tag-specifications` | k8s-master | Name tag for identification |
| `--user-data` | Shell script | Run on first boot |

> ⚠️ **Why static private IP?** kubeadm init saves the API server address. If the IP changes, the cluster breaks. We use a static private IP to avoid this.

### Step 3: Launch Worker Node 1

```bash
# Launch worker node 1 in the second subnet
WORKER_SG_ID="sg-1b2c3d4e5f6789012"
SUBNET_PUBLIC_1B="subnet-2b3c4d5e6f789012"

aws ec2 run-instances \
    --image-id $AMI_ID \
    --instance-type t2.micro \
    --key-name $KEY_NAME \
    --subnet-id $SUBNET_PUBLIC_1B \
    --security-group-ids $WORKER_SG_ID \
    --private-ip-address 10.0.2.10 \
    --block-device-mappings '[{"DeviceName":"/dev/sda1","Ebs":{"VolumeSize":20,"VolumeType":"gp2"}}]' \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=k8s-worker-1}]' \
    --user-data '#!/bin/bash
hostnamectl set-hostname k8s-worker-1'

WORKER1_INSTANCE_ID="i-1b2c3d4e5f6789012"
```

### Step 4: Launch Worker Node 2

```bash
aws ec2 run-instances \
    --image-id $AMI_ID \
    --instance-type t2.micro \
    --key-name $KEY_NAME \
    --subnet-id $SUBNET_PUBLIC_1B \
    --security-group-ids $WORKER_SG_ID \
    --private-ip-address 10.0.2.11 \
    --block-device-mappings '[{"DeviceName":"/dev/sda1","Ebs":{"VolumeSize":20,"VolumeType":"gp2"}}]' \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=k8s-worker-2}]' \
    --user-data '#!/bin/bash
hostnamectl set-hostname k8s-worker-2'

WORKER2_INSTANCE_ID="i-2c3d4e5f678901234"
```

> 💡 **Tip:** You can run the worker launch commands in parallel (different terminal tabs) to save time.

### Step 5: Wait for Instances and Get IPs

```bash
# Wait for all instances to reach "running" state
aws ec2 wait instance-running --instance-ids $MASTER_INSTANCE_ID $WORKER1_INSTANCE_ID $WORKER2_INSTANCE_ID

# Get public IPs
aws ec2 describe-instances \
    --instance-ids $MASTER_INSTANCE_ID \
    --query 'Reservations[0].Instances[0].PublicIpAddress' \
    --output text

aws ec2 describe-instances \
    --instance-ids $WORKER1_INSTANCE_ID \
    --query 'Reservations[0].Instances[0].PublicIpAddress' \
    --output text

aws ec2 describe-instances \
    --instance-ids $WORKER2_INSTANCE_ID \
    --query 'Reservations[0].Instances[0].PublicIpAddress' \
    --output text

# Store IPs in variables
MASTER_PUBLIC_IP="54.123.45.67"  # Replace with actual
WORKER1_PUBLIC_IP="54.123.45.68"
WORKER2_PUBLIC_IP="54.123.45.69"

MASTER_PRIVATE_IP="10.0.1.10"
WORKER1_PRIVATE_IP="10.0.2.10"
WORKER2_PRIVATE_IP="10.0.2.11"
```

### Step 6: Configure Local SSH Access

Create an SSH config file for easy access to all nodes:

```bash
# Create SSH config (macOS/Linux)
cat >> ~/.ssh/config << EOF

# Kubernetes Cluster Nodes
Host k8s-master
    HostName $MASTER_PUBLIC_IP
    User ubuntu
    IdentityFile ~/.ssh/k8s-key.pem
    StrictHostKeyChecking no

Host k8s-worker-1
    HostName $WORKER1_PUBLIC_IP
    User ubuntu
    IdentityFile ~/.ssh/k8s-key.pem
    StrictHostKeyChecking no

Host k8s-worker-2
    HostName $WORKER2_PUBLIC_IP
    User ubuntu
    IdentityFile ~/.ssh/k8s-key.pem
    StrictHostKeyChecking no
EOF

# Set proper permissions
chmod 600 ~/.ssh/config
```

**Now you can SSH with just the hostname:**

```bash
# Instead of:
# ssh -i ~/.ssh/k8s-key.pem ubuntu@54.123.45.67

# You can now do:
ssh k8s-master
ssh k8s-worker-1
ssh k8s-worker-2
```

> 💡 **Why SSH config?** It saves time, reduces typos, and makes it easy to manage multiple nodes. Plus, tools like `scp` and `rsync` automatically inherit the config.

### Step 7: Test SSH Access

```bash
# Test connection to each node
ssh k8s-master "hostname && cat /etc/os-release | grep PRETTY_NAME"
ssh k8s-worker-1 "hostname && cat /etc/os-release | grep PRETTY_NAME"
ssh k8s-worker-2 "hostname && cat /etc/os-release | grep PRETTY_NAME"

# Expected output:
# k8s-master
# PRETTY_NAME="Ubuntu 22.04.3 LTS"
# k8s-worker-1
# PRETTY_NAME="Ubuntu 22.04.3 LTS"
# k8s-worker-2
# PRETTY_NAME="Ubuntu 22.04.3 LTS"
```

### Step 8: System Preparation (Run on ALL nodes)

Now SSH into each node and run these preparation steps:

```bash
# SSH into master
ssh k8s-master

# --- Run the following on ALL nodes ---

# 1. Update package index
sudo apt-get update

# 2. Install essential packages
sudo apt-get install -y apt-transport-https ca-certificates curl gpg

# 3. Disable swap
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab

# Verify swap is off
free -h
#              total        used        free      shared  buff/cache   available
# Mem:           975M        200M        300M        10M        475M        600M
# Swap:            0B          0B          0B          0B

# 4. Load required kernel modules
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# Verify modules are loaded
lsmod | grep -E "overlay|br_netfilter"
# overlay                12288  0
# br_netfilter           24576  0

# 5. Configure sysctl parameters
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

sudo sysctl --system

# Verify sysctl params
sysctl net.bridge.bridge-nf-call-iptables net.bridge.bridge-nf-call-ip6tables net.ipv4.ip_forward
# net.bridge.bridge-nf-call-iptables = 1
# net.bridge.bridge-nf-call-ip6tables = 1
# net.ipv4.ip_forward = 1

# 6. Check hostname
hostnamectl
# Static hostname: k8s-master
# ...

# Exit SSH session
exit
```

**Understanding Each System Preparation Step:**

| Step | Command | Why It's Needed |
|------|---------|-----------------|
| **Disable swap** | `swapoff -a` | kubelet requires swap to be disabled for accurate memory accounting |
| **Persist swap off** | `sed -i '/ swap /...'` | Ensures swap stays off after reboot |
| **Load overlay** | `modprobe overlay` | ContainerD needs overlay filesystem for container layers |
| **Load br_netfilter** | `modprobe br_netfilter` | Enables bridge networking for pod-to-pod communication |
| **iptables on bridge** | `net.bridge.bridge-nf-call-iptables=1` | Ensures iptables rules apply to bridged traffic (CNI requirement) |
| **IP forwarding** | `net.ipv4.ip_forward=1` | Allows packets to route between pods and services |

### Step 9: Verify Network Connectivity

```bash
# Test master to worker connectivity
ssh k8s-master "ping -c 2 10.0.2.10 && ping -c 2 10.0.2.11"

# Expected output:
# PING 10.0.2.10 (10.0.2.10) 56(84) bytes of data.
# 64 bytes from 10.0.2.10: icmp_seq=1 ttl=64 time=1.23 ms
# 64 bytes from 10.0.2.10: icmp_seq=2 ttl=64 time=1.10 ms

# Test worker to master
ssh k8s-worker-1 "ping -c 2 10.0.1.10"

# Test internet access
ssh k8s-master "curl -s https://google.com | head -1"
ssh k8s-worker-1 "curl -s https://google.com | head -1"
```

> 💡 **Note:** If ping fails, check your security group rules. Both nodes need ICMP (ping) access. If you're locked out, add the rule via AWS CLI.

---

## ✅ Verification Checklist

| # | Check | Command | Expected | Status |
|---|-------|---------|----------|--------|
| 1 | **Instance Status** | `aws ec2 describe-instances --instance-ids $MASTER_INSTANCE_ID --query 'Reservations[0].Instances[0].State.Name'` | `running` | ⬜ |
| 2 | **SSH Access** | `ssh k8s-master "echo OK"` | `OK` | ⬜ |
| 3 | **Swap Disabled** | `ssh k8s-master "free -h \| grep Swap"` | `Swap: 0B 0B 0B` | ⬜ |
| 4 | **Kernel Modules** | `ssh k8s-master "lsmod \| grep -E 'overlay\|br_netfilter'"` | Both modules listed | ⬜ |
| 5 | **Sysctl Params** | `ssh k8s-master "sysctl net.ipv4.ip_forward"` | `net.ipv4.ip_forward = 1` | ⬜ |
| 6 | **Internet Access** | `ssh k8s-master "curl -sI https://google.com \| head -1"` | `HTTP/2 200` | ⬜ |
| 7 | **Internal Ping** | `ssh k8s-master "ping -c 1 10.0.2.10"` | `1 received, 0% packet loss` | ⬜ |
| 8 | **Hostname** | `ssh k8s-master "hostname"` | `k8s-master` | ⬜ |

---

## ❌ Common Mistakes

| Mistake | Symptom | Solution |
|---------|---------|----------|
| **Wrong instance type** | Poor performance, OOM kills | Use `t3.medium` at minimum for reasonable performance |
| **SSH key permissions** | `Permissions 0644 for 'key.pem' are too open` | `chmod 400 ~/.ssh/k8s-key.pem` |
| **Missing user data** | Hostname not set | Manually run `hostnamectl set-hostname` |
| **Wrong security group** | Can't SSH or cluster can't communicate | Verify SG IDs when launching |
| **Swap not persisted** | Swap re-enables after reboot | Check `/etc/fstab` modification |
| **Wrong AMI** | Missing packages or kernel modules | Use Ubuntu 22.04 LTS (not minimal or desktop) |
| **Public IP not assigned** | Can't SSH from internet | Check subnet auto-assign public IP setting |
| **Volume too small** | Disk fills up with images | Minimum 20 GB root volume |

---

## 🔧 Troubleshooting

### Issue: SSH Connection Timeout

**Symptom:**
```bash
ssh: connect to host 54.123.45.67 port 22: Connection timed out
```

**Root Cause:** Security group doesn't allow SSH from your IP, or wrong IP address.

**Diagnosis:**
```bash
# Check instance public IP
aws ec2 describe-instances --instance-ids $MASTER_INSTANCE_ID --query 'Reservations[0].Instances[0].PublicIpAddress'

# Check security group rules
aws ec2 describe-security-groups --group-ids $MASTER_SG_ID

# Test if instance is reachable
ping -c 3 $MASTER_PUBLIC_IP
```

**Resolution:**
```bash
# Add your current IP to security group
aws ec2 authorize-security-group-ingress \
    --group-id $MASTER_SG_ID \
    --protocol tcp \
    --port 22 \
    --cidr $(curl -s http://checkip.amazonaws.com)/32
```

### Issue: `Permission denied (publickey)`

**Symptom:**
```bash
k8s-master: Permission denied (publickey).
```

**Root Cause:** Wrong key file, wrong username, or key permissions.

**Resolution:**
```bash
# Check which key you're using
ssh -v k8s-master 2>&1 | grep "Offering public key"

# Ensure correct permissions
chmod 400 ~/.ssh/k8s-key.pem

# Try with explicit key
ssh -i ~/.ssh/k8s-key.pem ubuntu@$MASTER_PUBLIC_IP
```

### Issue: Instance Terminated Immediately

**Symptom:** Instance goes from `pending` to `terminated` without reaching `running`.

**Root Cause:** Insufficient capacity, invalid AMI, or volume limit exceeded.

**Diagnosis:**
```bash
# Check termination reason
aws ec2 describe-instances --instance-ids $MASTER_INSTANCE_ID --query 'Reservations[0].Instances[0].StateReason'
```

**Resolution:**
- Switch to a different Availability Zone
- Try a different AMI ID
- Request a service quota increase

---

## ✅ Best Practices

| Practice | Implementation | Why |
|----------|---------------|-----|
| **Static private IPs** | Assign via `--private-ip-address` | Prevents cluster breakage if instances restart |
| **Tag everything** | `Name=k8s-master`, `Role=control-plane` | Easy identification in busy accounts |
| **SSH config** | `~/.ssh/config` with host aliases | Faster node access |
| **User data** | Run hostname setup in user data | Consistent naming from boot |
| **Multiple AZs** | Spread workers across AZs | High availability |
| **Volume encryption** | `--encrypted` flag | Security compliance |
| **Cost tags** | `Project=k8s-learning`, `CostCenter=engineering` | Cost allocation |
| **Termination protection** | Enable via console or CLI | Prevent accidental deletion |

---

## 📝 FAQ

**Q: Can I use Windows instances instead of Ubuntu?**
A: Technically yes, but Windows containers have limitations and higher costs. Ubuntu is the standard for Kubernetes nodes.

**Q: How many worker nodes do I need?**
A: For learning, **1 worker node** is sufficient. For high availability, use **3+ workers**. This guide uses 2 workers.

**Q: What if I can't afford 3 instances?**
A: Use 1 master + 1 worker. Kubernetes still works, you just can't demonstrate multi-node scheduling.

**Q: How do I check instance costs?**
A: Use the AWS Cost Explorer or `aws ce get-cost-and-usage` with daily granularity.

**Q: Can I use Elastic IPs instead of auto-assigned public IPs?**
A: Yes, Elastic IPs persist across instance stops/starts. They're recommended if you stop instances frequently.

---

## 🎯 Interview Questions

**Q1: Why does Kubernetes require swap to be disabled on nodes?**

<details>
<summary>Click for Answer</summary>

Kubernetes requires swap disabled because:
1. **Resource tracking**: kubelet needs accurate memory accounting to make scheduling decisions. Swap makes memory appear available when it's not.
2. **Pod quality of service (QoS)**: Kubernetes QoS classes (Guaranteed, Burstable, BestEffort) rely on predictable memory behavior.
3. **Performance**: Swapping causes severe performance degradation for containerized applications.
4. **Stability**: Memory pressure with swap leads to unpredictable OOM killer behavior.

The `--fail-swap-on` flag (default: true) in kubelet ensures this requirement is enforced.
</details>

**Q2: What are the minimum system requirements for a Kubernetes node?**

<details>
<summary>Click for Answer</summary>

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| **RAM** | 1 GB (t2.micro) | 4 GB+ |
| **CPU** | 1 vCPU | 2+ vCPUs |
| **Disk** | 20 GB | 50-100 GB SSD |
| **Network** | 1 Gbps | 10 Gbps+ |
| **OS** | Linux (Ubuntu 22.04) | Ubuntu 22.04 LTS |

These are minimums. Production clusters should use significantly more resources.
</details>

**Q3: Explain the difference between public IP, private IP, and Elastic IP in EC2.**

<details>
<summary>Click for Answer</summary>

| IP Type | Assignment | Persistence | Use Case |
|---------|------------|-------------|----------|
| **Public IP** | Auto-assigned at launch | Lost on stop/terminate | Direct internet access |
| **Private IP** | Auto-assigned or static | Persistent until termination | Internal cluster communication |
| **Elastic IP** | Manually allocated | Static until released | Fixed public endpoint |

For Kubernetes, **static private IPs** are critical because kubeadm saves the API server address. If the private IP changes, the cluster breaks.
</details>

**Q4: What is user data in EC2 and how does it help with Kubernetes setup?**

<details>
<summary>Click for Answer</summary>

User data is a script that runs on an EC2 instance at first boot. For Kubernetes:
- Sets the hostname consistently
- Can pre-install packages
- Configures system parameters
- Can join nodes to the cluster automatically

It enables **immutable infrastructure** — instances that are configured at launch and don't need manual configuration.
</details>

**Q5: Why do we load the `overlay` and `br_netfilter` kernel modules?**

<details>
<summary>Click for Answer</summary>

- **`overlay`**: Provides overlay filesystem support, which ContainerD uses for efficient container image layering. Each container layer is a separate filesystem layer that's stacked using overlay.
- **`br_netfilter`**: Enables iptables rules to apply to bridged network traffic. In Kubernetes, pod-to-pod communication happens over bridges (e.g., `cbr0`, `cnio0`). Without `br_netfilter`, NetworkPolicy rules won't apply to bridged traffic.
</details>

---

## 📚 Summary

In this chapter, you've launched and prepared your Kubernetes nodes:

| Task | Details | Status |
|------|---------|--------|
| **Instance Launching** | 3 EC2 instances (1 master, 2 workers) | ✅ |
| **SSH Configuration** | SSH config file for quick access | ✅ |
| **Swap Disabled** | `swapoff -a` + persistent config | ✅ |
| **Kernel Modules** | `overlay` and `br_netfilter` loaded | ✅ |
| **Sysctl Params** | Bridge networking and IP forwarding | ✅ |
| **Hostnames** | Static hostnames set per node | ✅ |
| **Network Test** | Connectivity verified between nodes | ✅ |

**Key Takeaways:**
- Ubuntu 22.04 LTS is the best OS for Kubernetes learning
- Swap must be disabled for kubelet to work
- Static private IPs prevent cluster configuration issues
- SSH config simplifies multi-node management
- Each node needs identical system preparation

---

## ➡️ Next Chapter

**[04 — ContainerD](04-Containerd.md)**: Install and configure the container runtime that will run your Kubernetes pods.

---

## 🔗 Cross-References

- [Chapter 01: Prerequisites](01-Prerequisites.md) — AWS account, key pair
- [Chapter 02: AWS Architecture](02-AWS-Architecture.md) — VPC and subnet design
- [Chapter 04: ContainerD](04-Containerd.md) — Next step: container runtime
- [Chapter 08: Worker Node](08-Worker-Node.md) — Complete worker setup
- [Command Reference: Master Node](../commands/master.md)
- [Troubleshooting Guide](12-Troubleshooting.md)

