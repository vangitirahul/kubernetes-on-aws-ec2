# Chapter 01: Prerequisites

> **Objective:** Set up everything you need before building your Kubernetes cluster — AWS account, IAM user, key pair, and local tools.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Prepare AWS environment and local workstation |
| **Prerequisites** | Web browser, email, internet connection |
| **Background Concepts** | AWS IAM, key pairs, regions, Free Tier |
| **Architecture** | AWS account structure and toolchain |
| **Step-by-Step** | Account creation, IAM setup, key pair, AWS CLI |
| **Verification** | Confirm all tools are installed and configured |
| **Common Mistakes** | Region mismatches, permission issues |
| **Troubleshooting** | AWS CLI errors, permission denied |
| **Best Practices** | MFA, billing alerts, credential management |
| **Next Chapter** | AWS Architecture & VPC Design |

---

## 🎯 Objective

By the end of this chapter, you will have:

1. ✅ An **AWS Account** with Free Tier enabled
2. ✅ An **IAM User** with programmatic access
3. ✅ An **EC2 Key Pair** for SSH access
4. ✅ **AWS CLI** installed and configured on your local machine
5. ✅ **SSH client** ready to connect to EC2 instances
6. ✅ **Cost awareness** — billing alerts and budget setup

---

## 📝 Prerequisites

| Requirement | Details | How to Check |
|-------------|---------|--------------|
| **Email account** | For AWS account registration | You're reading this, so you have one! |
| **Credit/Debit card** | Required for AWS account verification | AWS Free Tier covers 750 hours/month of EC2 |
| **Web browser** | Chrome, Firefox, or Edge recommended | — |
| **Terminal (macOS/Linux)** or **PowerShell (Windows)** | For CLI commands | `echo "Hello Kubernetes"` |
| **Administrative access** | To install software on your computer | Check with your IT department |
| **10 GB free disk space** | For Docker images and tools | `df -h` on Linux/macOS |

> 💡 **Note:** If you don't have administrative access on your work computer, consider using a personal machine or a cloud-based IDE like AWS Cloud9.

---

## 🧠 Background Concepts

### What is AWS IAM?

**IAM (Identity and Access Management)** is AWS's service for managing users, groups, roles, and permissions. Think of it as the security guard at the entrance of your AWS account.

```
┌──────────────────────────────────────────────────────────────┐
│                     AWS Account (Root)                       │
│                                                              │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  │
│   │   IAM User   │    │   IAM User   │    │   IAM User   │  │
│   │  (you)       │    │  (teammate)  │    │  (CI/CD)     │  │
│   └──────┬───────┘    └──────┬───────┘    └──────┬───────┘  │
│          │                   │                   │           │
│          └───────────────────┼───────────────────┘           │
│                              │                               │
│                    ┌─────────▼─────────┐                     │
│                    │   IAM Policies    │                     │
│                    │  (Permissions)    │                     │
│                    └─────────┬─────────┘                     │
│                              │                               │
│                    ┌─────────▼─────────┐                     │
│                    │  AWS Resources    │                     │
│                    │ (EC2, S3, VPC...) │                     │
│                    └───────────────────┘                     │
└──────────────────────────────────────────────────────────────┘
```

**Why not use the Root User?** The root user has unrestricted access to your account. IAM users allow you to:
- Grant **least privilege** (only needed permissions)
- Use **access keys** for programmatic access
- **Audit** who did what via CloudTrail
- **Rotate credentials** without affecting the root account

### What are EC2 Key Pairs?

AWS uses **key pairs** for SSH authentication instead of passwords.

| Component | Purpose | Analogy |
|-----------|---------|---------|
| **Private Key** (`.pem` file) | Your secret key — keep it safe! | Like your house key |
| **Public Key** (stored in AWS) | Used by EC2 to verify your identity | Like the lock on your door |
| **SSH** | Protocol for secure remote access | Like using your key to unlock the door |

### What is AWS Free Tier?

The **AWS Free Tier** includes:
- **750 hours/month** of EC2 `t2.micro` or `t3.micro` instances (enough for 1 instance running 24/7)
- **5 GB** of Amazon S3 storage
- **30 GB** of Amazon EBS storage
- **1 GB** of data transfer

> ⚠️ **Warning:** Some services are only free for 12 months. Always check [aws.amazon.com/free](https://aws.amazon.com/free) for current terms.

### What is AWS CLI?

The **AWS Command Line Interface (CLI)** is a tool that lets you interact with AWS services from your terminal. Instead of clicking through the web console, you can run commands:

```bash
# Instead of clicking through the console to launch an EC2 instance...
aws ec2 run-instances --image-id ami-0c55b159cbfafe1f0 --instance-type t2.micro
```

---

## 🏗 Architecture Overview (Prerequisites)

```mermaid
graph TB
    subgraph "Your Local Machine"
        AWS_CLI[AWS CLI]
        SSH[SSH Client]
        TERM[Terminal]
    end
    
    subgraph "AWS Cloud"
        subgraph "AWS Account"
            IAM[IAM User]
            KP[Key Pair]
            BILLING[Billing Alerts]
        end
    end
    
    subgraph "What We'll Build"
        EC2[EC2 Instances]
        VPC[VPC Network]
        EBS[EBS Volumes]
    end
    
    TERM --> AWS_CLI
    AWS_CLI -->|API Calls| IAM
    AWS_CLI -->|Create| KP
    AWS_CLI -->|Launch| EC2
    SSH -->|Connect to| EC2
    EC2 --> VPC
    EC2 --> EBS
    
    style AWS_CLI fill:#FF9900,color:white
    style EC2 fill:#232F3E,color:white
    style SSH fill:#4CAF50,color:white
```

---

## 📝 Step-by-Step Guide

### Step 1: Create an AWS Account

If you don't already have an AWS account:

1. Go to [aws.amazon.com](https://aws.amazon.com)
2. Click **"Create an AWS Account"**
3. Follow the registration process:
   - Provide email address and password
   - Choose account name (e.g., "kubernetes-learning")
   - Enter contact information
   - Provide payment information (for identity verification)
   - Verify your identity via phone call or SMS
4. Select **Basic (Free)** support plan

> ⏱ **Time:** 5-10 minutes
> 
> 💡 **Tip:** Use a dedicated email address for your AWS account if possible.

### Step 2: Set Up Billing Alerts (Highly Recommended)

> ⚠️ **Warning:** Even with Free Tier, you can incur charges if you exceed limits. Billing alerts prevent surprises.

1. Log in to the **AWS Management Console**
2. Go to **Billing Dashboard**
3. Click **"Budgets"** → **"Create budget"**
4. Select **"Cost budget"**
5. Configure:
   - **Name:** `MonthlyFreeTierBudget`
   - **Period:** Monthly
   - **Budget amount:** $5.00 (or any amount you're comfortable with)
   - **Email recipients:** your email address
6. Click **"Create budget"**

```mermaid
graph LR
    A[AWS Usage] -->|Exceeds Budget| B[Budget Alert]
    B --> C[Email Notification]
    C --> D[Review Resources]
    D --> E[Clean Up]
    E --> F[No Surprises]
```

### Step 3: Create an IAM User

> ⚠️ **Security:** Never use your root user for daily tasks. Create an IAM user with limited permissions.

1. In the AWS Console, search for **"IAM"**
2. Click **"Users"** → **"Create user"**
3. Configure:
   - **User name:** `k8s-admin`
   - **"Provide user access to the AWS Management Console":** Unchecked (we'll use programmatic access)
   - **"Enable console password":** Unchecked
4. Click **"Next"**
5. **Attach policies directly:**
   - Search for and select **"AdministratorAccess"** (for learning purposes)
   - In production, you would use more restrictive policies

> 💡 **Note for production:** Instead of AdministratorAccess, you should create a custom policy with only the permissions needed for EC2, VPC, and related services.

6. Click **"Next"** → **"Create user"**
7. **CRITICAL:** Select the user, go to **"Security credentials"** tab, and click **"Create access key"**
8. Choose **"Command Line Interface (CLI)"**
9. Click **"Create access key"**
10. **Download or copy** the following:
    - **Access Key ID** (e.g., `AKIAIOSFODNN7EXAMPLE`)
    - **Secret Access Key** (e.g., `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`)

> ⚠️ **Warning:** This is the **only time** you can view or download the Secret Access Key. Store it securely (e.g., password manager). Never share it or commit it to code.

### Step 4: Create an EC2 Key Pair

A key pair allows you to SSH into your EC2 instances securely.

1. In AWS Console, search for **"EC2"**
2. In the left sidebar, click **"Key Pairs"** under **"Network & Security"**
3. Click **"Create key pair"**
4. Configure:
   - **Name:** `k8s-key`
   - **Key pair type:** RSA
   - **Private key file format:** `.pem` (for macOS/Linux) or `.ppk` (for PuTTY on Windows)
5. Click **"Create key pair"**
6. The `.pem` file will **automatically download** to your computer

> ⚠️ **Warning:** Keep this file safe! Without it, you cannot SSH into your EC2 instances.
> 
> 💡 **Tip:** Move the `.pem` file to `~/.ssh/` directory and set proper permissions:

```bash
# Move key to SSH directory (macOS/Linux)
mv ~/Downloads/k8s-key.pem ~/.ssh/

# Set proper permissions (macOS/Linux)
chmod 400 ~/.ssh/k8s-key.pem

# Verify permissions
ls -la ~/.ssh/k8s-key.pem
# Should show: -r-------- (only owner can read)
```

**Permission Explanation:**

| Permission | Value | Meaning |
|------------|-------|---------|
| `chmod 400` | `r--------` | Owner read only — SSH rejects keys with overly permissive settings |
| `chmod 600` | `rw-------` | Owner read/write — also acceptable |
| `chmod 644` | `rw-r--r--` | ❌ SSH will reject this key |
| `chmod 777` | `rwxrwxrwx` | ❌ Extremely insecure, SSH will reject |

### Step 5: Install AWS CLI

#### macOS

```bash
# Using Homebrew
brew install awscli

# Or using the official installer
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o "AWSCLIV2.pkg"
sudo installer -pkg AWSCLIV2.pkg -target /
```

#### Linux (Ubuntu/Debian)

```bash
# Install using apt
sudo apt-get update
sudo apt-get install -y awscli

# Or install the latest version
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

#### Windows

```powershell
# Download the MSI installer
# Visit: https://aws.amazon.com/cli/
# Run the downloaded MSI file

# Or using winget
winget install -e --id Amazon.AWSCLI

# Verify installation
aws --version
```

**Verify Installation:**

```bash
aws --version
# Expected output: aws-cli/2.x.x Python/3.x.x ...
```

### Step 6: Configure AWS CLI

```bash
# Configure AWS CLI with your IAM user credentials
aws configure

# You will be prompted for:
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE          # Your access key
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/... # Your secret key
Default region name [None]: us-east-1                    # Your preferred region
Default output format [None]: json                        # JSON, table, or text
```

**Region Selection Guide:**

| Region | Name | Good For |
|--------|------|----------|
| `us-east-1` | N. Virginia | Default, most services |
| `us-east-2` | Ohio | Lower latency for US East |
| `us-west-2` | Oregon | Lower latency for US West |
| `eu-west-1` | Ireland | Lower latency for Europe |
| `ap-southeast-1` | Singapore | Lower latency for SE Asia |
| `ap-northeast-1` | Tokyo | Lower latency for Japan |

> 💡 **Tip:** Choose the region closest to you or your users. All regions work for this guide, but `us-east-1` is the safest choice.

### Step 7: Test AWS CLI Configuration

```bash
# Test that your credentials work
aws sts get-caller-identity

# Expected output:
{
    "UserId": "AIDAXXXXXXXXXXXXXXX",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/k8s-admin"
}

# List available EC2 regions
aws ec2 describe-regions --output table

# Test EC2 permissions
aws ec2 describe-instances --output table
# Should show no instances (empty) — that's fine!
```

### Step 8: Install kubectl (Optional Now, Required Later)

While we'll cover this in detail in [Chapter 05](05-Kubernetes-Installation.md), you can pre-install it:

```bash
# macOS
brew install kubectl

# Linux
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# Windows (PowerShell as Admin)
curl.exe -LO "https://dl.k8s.io/release/v1.28.0/bin/windows/amd64/kubectl.exe"

# Verify
kubectl version --client
```

### Step 9: Create a Budget Billing Alert

```bash
# Set a monthly budget of $10
aws budgets create-budget \
    --account-id $(aws sts get-caller-identity --query Account --output text) \
    --budget '{"BudgetName":"MonthlyK8sBudget","BudgetLimit":{"Amount":"10","Unit":"USD"},"TimeUnit":"MONTHLY","BudgetType":"COST"}' \
    --notifications-with-subscribers '[{"Notification":{"NotificationType":"ACTUAL","ComparisonOperator":"GREATER_THAN","Threshold":80,"ThresholdType":"PERCENTAGE"},"Subscribers":[{"SubscriptionType":"EMAIL","Address":"your-email@example.com"}]}]'
```

---

## ✅ Verification Checklist

Run each command and confirm the output:

| # | Command | Expected Result | Status |
|---|---------|----------------|--------|
| 1 | `aws --version` | `aws-cli/2.x.x` | ⬜ |
| 2 | `aws sts get-caller-identity` | Your IAM user ARN | ⬜ |
| 3 | `ls -la ~/.ssh/k8s-key.pem` | File exists, permissions `-r--------` | ⬜ |
| 4 | `ssh-keygen -y -f ~/.ssh/k8s-key.pem` | Public key output (no error) | ⬜ |
| 5 | `kubectl version --client` | `Client Version: v1.28.x` | ⬜ |
| 6 | `echo $SHELL` | Your shell path | ⬜ |

> 💡 **Tip:** Copy this checklist and mark items as you complete them.

---

## ❌ Common Mistakes

| Mistake | Consequence | Solution |
|---------|-------------|----------|
| **Using root user** | Security risk, no audit trail | Create and use IAM user |
| **Storing keys in code** | Credential leak | Use `.gitignore`, environment variables |
| **Wrong region** | Can't find resources | Always specify `--region` or use `aws configure` |
| **Key pair permissions** | SSH key rejected | `chmod 400` your `.pem` file |
| **Missing `.pem` file** | Can't SSH into EC2 | Download key pair again (new key) |
| **Free Tier expired** | Unexpected charges | Check your account age at `aws billing` |
| **Access key exposed** | Unauthorized access | Delete key in IAM, create new one |

---

## 🔧 Troubleshooting

### Issue: `aws: command not found`

**Symptom:**
```bash
aws: command not found
```

**Root Cause:** AWS CLI is not installed or not in your PATH.

**Resolution:**
```bash
# Check if installed
which aws
/usr/local/bin/aws    # Good — it's in the PATH
# No output         ⚠️ Not installed

# Install it (see Step 5 above)
# Verify installation path
export PATH=$PATH:/usr/local/bin
aws --version
```

### Issue: `Unable to locate credentials`

**Symptom:**
```bash
aws sts get-caller-identity
# Unable to locate credentials
```

**Root Cause:** AWS CLI is not configured.

**Resolution:**
```bash
# Check if config files exist
cat ~/.aws/credentials
cat ~/.aws/config

# Reconfigure if empty
aws configure

# Or set environment variables (temporary)
export AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
export AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/...
export AWS_DEFAULT_REGION=us-east-1
```

### Issue: `Permissions 0644 for '.ssh/k8s-key.pem' are too open`

**Symptom:**
```bash
ssh -i ~/.ssh/k8s-key.pem ec2-user@<IP>
# Permissions 0644 for '.ssh/k8s-key.pem' are too open.
# It is required that your private key files are NOT accessible by others.
```

**Root Cause:** The `.pem` file has overly permissive permissions.

**Resolution:**
```bash
chmod 400 ~/.ssh/k8s-key.pem
# Try SSH again
```

---

## ✅ Best Practices

| Practice | Why | How |
|----------|-----|-----|
| **Enable MFA** | Extra security layer | Use Google Authenticator or hardware key |
| **Rotate access keys** | Limit exposure if keys leak | Every 90 days in IAM |
| **Use IAM groups** | Manage permissions at scale | Group users by role (admin, dev, readonly) |
| **Set billing alerts** | Avoid surprise charges | Budget of $5-$10, 80% threshold alert |
| **Tag resources** | Track costs and ownership | `Project: k8s-learning`, `Owner: your-name` |
| **Use CloudTrail** | Audit all API calls | Enabled by default in most regions |
| **Least privilege** | Minimize security risk | Start with read-only, add as needed |
| **Region selection** | Lower latency, lower cost | Choose the nearest region |

---

## 📝 FAQ

**Q: Can I use my existing AWS account?**
A: Yes, just ensure you have IAM permissions to create VPCs, EC2 instances, and security groups.

**Q: I already have a key pair. Can I reuse it?**
A: Yes! Use your existing key pair name when launching EC2 instances.

**Q: How do I check my Free Tier status?**
A: Go to AWS Console → Billing → Free Tier. Or run: `aws billing --help`

**Q: What if I exceed Free Tier limits?**
A: You'll be charged standard rates. Set billing alerts to stay informed.

**Q: Can I follow this guide on Windows?**
A: Yes, but commands may differ slightly. We provide Windows alternatives where needed.

**Q: What if `kubectl` version mismatches with the cluster?**
A: Minor version skew (e.g., 1.28 client with 1.29 server) is usually fine. Major skew can cause issues.

---

## 🎯 Interview Questions

**Q1: Why should you avoid using the AWS root user for daily operations?**

<details>
<summary>Click for Answer</summary>

The root user has unrestricted access to your AWS account. There's no way to limit its permissions or audit its actions. IAM users allow you to:
- Apply the principle of least privilege
- Use access keys for automation
- Audit all actions via CloudTrail
- Rotate credentials without affecting the account
- Implement MFA for specific users
</details>

**Q2: What is the difference between a public key and a private key in EC2?**

<details>
<summary>Click for Answer</summary>

- **Private key** (`.pem` file): You keep this on your local machine. It's used to prove your identity when connecting to EC2 instances. It must be kept secret and have restricted permissions (`chmod 400`).
- **Public key**: AWS stores this on the EC2 instance during launch. When you SSH, the keys are mathematically matched to authenticate you.

Think of it like a lock (public key) that only your specific key (private key) can open.
</details>

**Q3: What is IAM and why is it important for AWS security?**

<details>
<summary>Click for Answer</summary>

IAM (Identity and Access Management) is AWS's service for managing access to resources. It's important because:
- It allows granular permission control (who can do what)
- Supports multi-factor authentication
- Enables audit logging of all actions
- Facilitates cross-account access
- Follows security best practices (least privilege, separation of duties)
</details>

**Q4: Explain the AWS Shared Responsibility Model.**

<details>
<summary>Click for Answer</summary>

AWS is responsible for security **OF** the cloud (physical data centers, hardware, network infrastructure). Customers are responsible for security **IN** the cloud (data encryption, OS patching, IAM permissions, network configurations). In our Kubernetes setup, we're responsible for securing EC2 instances, configuring security groups, and managing Kubernetes RBAC.
</details>

**Q5: What happens when your Free Tier expires or you exceed Free Tier limits?**

<details>
<summary>Click for Answer</summary>

When Free Tier expires (12 months from account creation) or you exceed limits:
- You start being charged at standard rates for any resources used
- You'll receive an email notification when your bill exceeds certain thresholds
- Setting billing alerts ($0.01 thresholds) helps prevent surprise charges
- Always clean up resources (EC2, EBS volumes, etc.) when done learning
</details>

---

## 📚 Summary

In this chapter, you've laid the foundation for your Kubernetes journey:

| Task | Status | Purpose |
|------|--------|---------|
| AWS Account | ✅ | Cloud infrastructure provider |
| IAM User | ✅ | Secure access management |
| Key Pair | ✅ | SSH authentication |
| AWS CLI | ✅ | Command-line AWS management |
| Billing Alerts | ✅ | Cost monitoring |
| kubectl | ✅ | Kubernetes CLI (ready for later) |

**Key Takeaways:**
- Always use IAM users, not the root account
- Protect your `.pem` file with strict permissions
- Set billing alerts before creating resources
- Choose a region and stick with it
- Test your configuration before proceeding

---

## ➡️ Next Chapter

**[02 — AWS Architecture](02-AWS-Architecture.md)**: Design your VPC, understand subnetting, and plan your network architecture for the Kubernetes cluster.

---

## 🔗 Cross-References

- [Command Reference: Master Node](../commands/master.md)
- [Command Reference: Worker Node](../commands/worker.md)
- [Chapter 03: EC2 Setup](03-EC2-Setup.md)
- [Chapter 05: Kubernetes Installation](05-Kubernetes-Installation.md)
- [Troubleshooting Guide](12-Troubleshooting.md)

