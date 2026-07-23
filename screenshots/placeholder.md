# Screenshots

> 📸 This directory contains placeholders for screenshots to be captured while following the guide.
> Capture your own screenshots at each step and add them here for a complete portfolio.

---

## Screenshot List

| # | Chapter | Screenshot | Description | Status |
|---|---------|------------|-------------|--------|
| 1 | 02 | `01-aws-console.png` | AWS Management Console | 📝 |
| 2 | 03 | `02-ec2-dashboard.png` | EC2 Instance Dashboard | 📝 |
| 3 | 03 | `03-security-groups.png` | Security Group Configuration | 📝 |
| 4 | 03 | `04-ssh-session.png` | SSH into EC2 Instance | 📝 |
| 5 | 04 | `05-containerd-status.png` | ContainerD Service Running | 📝 |
| 6 | 06 | `06-kubeadm-init.png` | kubeadm init Output | 📝 |
| 7 | 06 | `07-kubectl-get-nodes.png` | Cluster Nodes Status | 📝 |
| 8 | 07 | `08-calico-pods.png` | Calico Running Pods | 📝 |
| 9 | 08 | `09-worker-join.png` | Worker Node Joining | 📝 |
| 10 | 08 | `10-multi-node-cluster.png` | Multi-node Cluster Ready | 📝 |
| 11 | 09 | `11-nginx-deployment.png` | NGINX Deployment Running | 📝 |
| 12 | 09 | `12-kubectl-get-pods.png` | Running Pods (All Nodes) | 📝 |
| 13 | 10 | `13-services.png` | Service Types Listing | 📝 |
| 14 | 11 | `14-scaling.png` | Scaled Deployments | 📝 |
| 15 | 12 | `15-troubleshooting.png` | Troubleshooting in Action | 📝 |

---

## How to Capture Screenshots

### AWS Console
```bash
# Open AWS Console in browser
# Take a screenshot of the relevant page
# Save to: screenshots/01-aws-console.png
```

### Terminal Output
```bash
# Run commands and capture output
# Example:
kubectl get nodes
# Capture the terminal output
```

---

## Recommended Tools

| Tool | Platform | Use |
|------|----------|-----|
| **Snipping Tool** | Windows | Quick screenshots |
| **Command+Shift+4** | macOS | Area screenshot |
| **Flameshot** | Linux | Advanced screenshots |
| **Terminal Screenshot** | All | Just select and copy terminal text |
| **Asciinema** | All | Record terminal sessions |

---

## Replacing Placeholder in README

Once you have screenshots, update the screenshot table in README.md:

```markdown
| 02 | ![AWS Console](screenshots/01-aws-console.png) | AWS Management Console |
```

---

## Portfolio Tips

For a professional portfolio README:

1. **Consistent sizing**: Crop all screenshots to same width
2. **Annotations**: Add arrows or text to highlight key areas
3. **Order**: Follow the chapter flow
4. **Quality**: Use high-resolution captures
5. **Privacy**: Blur any sensitive information (IPs, account numbers)

