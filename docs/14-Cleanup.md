# Chapter 14: Cleanup

> **Objective:** Properly tear down your Kubernetes cluster and AWS resources to avoid unnecessary charges.

---

## 📋 Chapter Overview

| Section | Description |
|---------|-------------|
| **Objective** | Destroy all resources and prevent ongoing costs |
| **Prerequisites** | AWS CLI configured, cluster access |
| **Cleanup Steps** | Pods, services, nodes, AWS resources |
| **Verification** | Confirm all resources are deleted |
| **Cost Prevention** | Billing checks, region sweep |

---

## 🎯 Objective

By the end of this chapter, you will:

1. ✅ **Delete** all Kubernetes resources
2. ✅ **Drain and reset** nodes
3. ✅ **Destroy** AWS resources (EC2, VPC, SGs)
4. ✅ **Verify** no resources remain
5. ✅ **Confirm** no ongoing AWS charges

---

## ⚠️ Warning

This chapter will **permanently delete** your cluster and all associated AWS resources. Ensure you have:
- Backed up any important data
- Checked no other resources share the same VPC
- Communicated with your team if this is shared infrastructure

---

## 📝 Step-by-Step Cleanup

### Step 1: Delete Kubernetes Resources

```bash
# Delete all deployments, services, pods
kubectl delete deployments --all
kubectl delete services --all
kubectl delete pods --all

# Delete all resources in all namespaces
kubectl delete all --all --all-namespaces

# Delete HPA, NetworkPolicies, etc.
kubectl delete hpa --all
kubectl delete networkpolicies --all

# Delete Calico
kubectl delete -f calico.yaml
```

### Step 2: Drain and Delete Worker Nodes

```bash
# Drain worker 1 (evict pods gracefully)
kubectl drain k8s-worker-1 --ignore-daemonsets --delete-emptydir-data

# Delete worker 1 from cluster
kubectl delete node k8s-worker-1

# Drain and delete worker 2
kubectl drain k8s-worker-2 --ignore-daemonsets --delete-emptydir-data
kubectl delete node k8s-worker-2
```

### Step 3: Reset the Control Plane

```bash
# SSH into master
ssh k8s-master

# Reset kubeadm (removes all Kubernetes components)
sudo kubeadm reset --force

# Remove Kubernetes configuration
sudo rm -rf /etc/kubernetes/
sudo rm -rf /var/lib/etcd/
sudo rm -rf /var/lib/kubelet/
sudo rm -rf $HOME/.kube/

# Remove leftover CNI configuration
sudo rm -rf /etc/cni/net.d/
sudo rm -rf /var/lib/cni/

# Exit
exit
```

### Step 4: Reset Worker Nodes

```bash
# SSH into each worker and reset
for worker in k8s-worker-1 k8s-worker-2; do
    ssh $worker "sudo kubeadm reset --force"
    ssh $worker "sudo rm -rf /etc/kubernetes/ /var/lib/kubelet/ \$HOME/.kube/"
done
```

### Step 5: Delete EC2 Instances

```bash
# Get instance IDs
INSTANCE_IDS=$(aws ec2 describe-instances \
    --filters "Name=tag:Name,Values=k8s-master,k8s-worker-1,k8s-worker-2" \
    --query 'Reservations[].Instances[].InstanceId' \
    --output text)

echo "Terminating instances: $INSTANCE_IDS"

# Terminate instances
aws ec2 terminate-instances --instance-ids $INSTANCE_IDS

# Wait for termination
aws ec2 wait instance-terminated --instance-ids $INSTANCE_IDS
echo "✅ Instances terminated"
```

### Step 6: Delete Security Groups

```bash
# Security groups can only be deleted after instances are terminated
aws ec2 delete-security-group --group-name k8s-master-sg
aws ec2 delete-security-group --group-name k8s-worker-sg
aws ec2 delete-security-group --group-name k8s-shared-sg
```

### Step 7: Delete VPC and Associated Resources

```bash
# Get VPC ID
VPC_ID=$(aws ec2 describe-vpcs \
    --filters "Name=tag:Name,Values=k8s-vpc" \
    --query 'Vpcs[0].VpcId' \
    --output text)

# Delete subnets
for subnet in $(aws ec2 describe-subnets \
    --filters "Name=vpc-id,Values=$VPC_ID" \
    --query 'Subnets[].SubnetId' \
    --output text); do
    aws ec2 delete-subnet --subnet-id $subnet
done

# Detach and delete Internet Gateway
IGW_ID=$(aws ec2 describe-internet-gateways \
    --filters "Name=attachment.vpc-id,Values=$VPC_ID" \
    --query 'InternetGateways[0].InternetGatewayId' \
    --output text)
aws ec2 detach-internet-gateway --internet-gateway-id $IGW_ID --vpc-id $VPC_ID
aws ec2 delete-internet-gateway --internet-gateway-id $IGW_ID

# Delete route tables (non-main)
for rt in $(aws ec2 describe-route-tables \
    --filters "Name=vpc-id,Values=$VPC_ID" \
    --query 'RouteTables[?Associations[0].Main==`false`].RouteTableId' \
    --output text); do
    aws ec2 delete-route-table --route-table-id $rt
done

# Finally, delete the VPC
aws ec2 delete-vpc --vpc-id $VPC_ID
echo "✅ VPC deleted"
```

### Step 8: Delete Key Pair (Optional)

```bash
# Only delete if you won't use this key again
aws ec2 delete-key-pair --key-name k8s-key
```

### Step 9: Verify Complete Cleanup

```bash
# Check no instances remain
aws ec2 describe-instances --query 'Reservations[].Instances[?State.Name!=`terminated`].[InstanceId,State.Name]'

# Check no VPCs with our tag
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=k8s-vpc"

# Check security groups
aws ec2 describe-security-groups --group-names k8s-master-sg 2>&1 || echo "✅ SG deleted"

# Check billing
aws ce get-cost-and-usage --time-period Start=$(date +%Y-%m-01),End=$(date +%Y-%m-%d) --granularity MONTHLY --metrics "BlendedCost"
```

---

## ✅ Cleanup Verification Checklist

| # | Resource | Command | Expected | Status |
|---|----------|---------|----------|--------|
| 1 | **EC2 Instances** | `aws ec2 describe-instances --filters "Name=tag:Name,Values=k8s-*"` | Empty or `terminated` | ⬜ |
| 2 | **Security Groups** | `aws ec2 describe-security-groups --group-names "k8s-*"` | Error (not found) | ⬜ |
| 3 | **VPC** | `aws ec2 describe-vpcs --filters "Name=tag:Name,Values=k8s-vpc"` | Empty | ⬜ |
| 4 | **Internet Gateway** | `aws ec2 describe-internet-gateways --filters "Name=tag:Name,Values=k8s-igw"` | Empty | ⬜ |
| 5 | **Subnets** | `aws ec2 describe-subnets --filters "Name=tag:Name,Values=k8s-*"` | Empty | ⬜ |
| 6 | **Key Pair** | `aws ec2 describe-key-pairs --key-names k8s-key` | Error (not found) | ⬜ |
| 7 | **Local files** | `ls ~/.ssh/k8s-key.pem` | If deleted, should not exist | ⬜ |
| 8 | **Billing** | Check AWS Billing Dashboard | No EC2 charges | ⬜ |

---

## 💰 AWS Cost Summary

| Resource | Estimated Monthly Cost (24/7) | Cost if Stopped |
|----------|------------------------------|-----------------|
| 3x t2.micro EC2 | ~$25.00 | EBS storage only (~$3) |
| 3x 20GB EBS gp2 | ~$6.00 | ~$6.00 |
| Load Balancer | ~$18.00 | $0 |
| **Total** | **~$49.00** | **~$6.00** |

> 💡 **Tip:** To save costs: terminate instances when not in use. EBS volumes will still incur charges, but much less than running instances.

---

## 📚 Summary

In this chapter, you've cleaned up all resources:

| Task | Details | Status |
|------|---------|--------|
| **K8s resources** | Deployments, services, pods deleted | ✅ |
| **Nodes drained** | Workers drained and removed | ✅ |
| **Control plane reset** | kubeadm reset, config removed | ✅ |
| **EC2 terminated** | All 3 instances terminated | ✅ |
| **SGs deleted** | All security groups removed | ✅ |
| **VPC deleted** | VPC and all components removed | ✅ |
| **Verification** | Confirmed no resources remain | ✅ |

**You've successfully completed the Kubernetes on AWS EC2 journey! 🎉**

---

## 🔗 Cross-References

- [Chapter 01: Prerequisites](01-Prerequisites.md) — Where you started
- [Chapter 02: AWS Architecture](02-AWS-Architecture.md) — What you built
- [All Chapters](../README.md) — Full documentation index
- [Command Reference: Master](../commands/master.md)

