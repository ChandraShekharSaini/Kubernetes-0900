# Amazon EKS Kubernetes Cluster Upgrade – 1.36

This guide explains how to upgrade an Amazon Elastic Kubernetes Service (EKS) cluster to Kubernetes version **1.36** using the AWS CLI.

The upgrade process covers cluster version verification, EKS add-on checks, control-plane upgrade, upgrade monitoring, and post-upgrade validation.

---

## 1. Upgrade Overview

| Configuration | Value |
|---|---|
| Cloud Provider | AWS |
| Service | Amazon EKS |
| Cluster Name | `chandra` |
| AWS Region | `us-east-1` |
| Target Kubernetes Version | `1.36` |
| Upgrade Method | AWS CLI |
| Validation Tool | kubectl |

### Upgrade Workflow

1. Configure AWS environment variables.
2. Verify AWS CLI and cluster connectivity.
3. Check the current Kubernetes version.
4. Verify target Kubernetes version availability.
5. Check installed EKS add-ons.
6. Initiate the control-plane upgrade.
7. Monitor the upgrade status.
8. Validate the upgraded control plane.
9. Update kubeconfig.
10. Verify Kubernetes nodes and workloads.
11. Upgrade node groups and add-ons as required.

---

## 2. Prerequisites

Before starting the upgrade, ensure the following requirements are met:

- AWS CLI is installed and configured.
- kubectl is installed.
- AWS credentials have sufficient EKS permissions.
- The target Kubernetes version is supported in your AWS region.
- You have reviewed Kubernetes API deprecations and breaking changes.
- Your workloads and deployment configurations are compatible with Kubernetes 1.36.
- You have a backup or recovery plan for important cluster resources.

### Verify AWS CLI

```bash
aws --version
```

### Verify kubectl

```bash
kubectl version --client
```

### Verify AWS Identity

```bash
aws sts get-caller-identity
```

---

## 3. Configure Environment Variables

Set the AWS region, EKS cluster name, and target Kubernetes version.

```bash
export AWS_REGION="us-east-1"

export CLUSTER_NAME="chandra"

export TARGET_VERSION="1.36"
```

Verify the configuration:

```bash
echo "AWS Region: $AWS_REGION"

echo "Cluster Name: $CLUSTER_NAME"

echo "Target Version: $TARGET_VERSION"
```

---

## 4. Check the Current EKS Cluster Version

Before upgrading, identify the currently installed Kubernetes version.

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query "cluster.version" \
  --output text
```

Check the cluster status:

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query "cluster.status" \
  --output text
```

**Expected status:**

```text
ACTIVE
```

Make sure the cluster is active before proceeding.

---

## 5. Check Target Kubernetes Version Availability

Verify that Kubernetes version 1.36 is available for your AWS region.

```bash
aws eks describe-cluster-versions \
  --region "$AWS_REGION" \
  --query "clusters[?clusterVersion=='1.36']" \
  --output table
```

If the command or API is unavailable in your installed AWS CLI version, check the supported EKS Kubernetes versions in the AWS documentation.

**Important:** Do not initiate the upgrade until the target version is supported in `us-east-1`.

---

## 6. Check Installed EKS Add-ons

EKS add-ons provide essential Kubernetes functionality.

Common add-ons include:

- kube-proxy
- vpc-cni
- coredns

### 6.1 List Installed Add-ons

```bash
aws eks list-addons \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

### 6.2 Check Installed Add-on Versions

```bash
for ADDON in kube-proxy vpc-cni coredns aws-ebs-csi-driver eks-pod-identity-agent metrics-server; do

  echo "Checking $ADDON"

  aws eks describe-addon \
    --cluster-name "$CLUSTER_NAME" \
    --addon-name "$ADDON" \
    --region "$AWS_REGION" \
    --query "addon.{Name:addonName,Version:addonVersion,Status:status}" \
    --output table 2>/dev/null || true

done
```

Review the installed versions and confirm that compatible add-on versions are available for Kubernetes 1.36.

### 6.3 Check Available Add-on Versions

Example for CoreDNS:

```bash
aws eks describe-addon-versions \
  --addon-name coredns \
  --kubernetes-version "$TARGET_VERSION" \
  --region "$AWS_REGION" \
  --output table
```

Repeat for other add-ons:

```bash
aws eks describe-addon-versions \
  --addon-name kube-proxy \
  --kubernetes-version "$TARGET_VERSION" \
  --region "$AWS_REGION"

aws eks describe-addon-versions \
  --addon-name vpc-cni \
  --kubernetes-version "$TARGET_VERSION" \
  --region "$AWS_REGION"
```

---

## 7. Initiate the EKS Control-Plane Upgrade

Once the prerequisites and version compatibility checks are complete, initiate the upgrade.

```bash
aws eks update-cluster-version \
  --name "$CLUSTER_NAME" \
  --kubernetes-version "$TARGET_VERSION" \
  --region "$AWS_REGION"
```

The command returns an update ID.

Example response:

```json
{
  "update": {
    "id": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "status": "InProgress",
    "type": "VersionUpdate"
  }
}
```

Save the update ID for monitoring.

**Important:** This command upgrades only the EKS control plane. It does not automatically upgrade your worker nodes or all installed add-ons.

---

## 8. Monitor the Upgrade Status

Monitor the cluster while AWS performs the control-plane upgrade.

### Method 1: Using Watch

```bash
watch -n 30 \
  "aws eks describe-cluster \
  --name $CLUSTER_NAME \
  --region $AWS_REGION \
  --query cluster.status \
  --output text"
```

The command refreshes the cluster status every 30 seconds.

### Method 2: Using AWS CLI Waiter

```bash
aws eks wait cluster-active \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

This command waits until the cluster becomes active.

### Method 3: Check Upgrade Details

```bash
export YOUR_UPDATE_ID=""


```

```bash
aws eks describe-update \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --update-id "$YOUR_UPDATE_ID"
```

Replace `YOUR_UPDATE_ID` with the ID returned during the upgrade.

---

## 9. Verify the Final Control-Plane Version

After the upgrade completes, verify the Kubernetes version and cluster status.

```bash
aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query "cluster.{Version:version,Status:status}" \
  --output table
```

**Expected result:**

```text
--------------------------
|     DescribeCluster    |
+------------------------+
|  Version |  1.36       |
|  Status  |  ACTIVE     |
+------------------------+
```

The cluster should report:

- Version: `1.36`
- Status: `ACTIVE`

---

## 10. Update kubeconfig

Update the local Kubernetes configuration to connect to the upgraded EKS cluster.

```bash
aws eks update-kubeconfig \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

Verify connectivity:

```bash
kubectl cluster-info
```

Check the Kubernetes client and server versions:

```bash
kubectl version
```

---

## 11. Verify Kubernetes Nodes

Check whether your worker nodes are connected to the cluster.

```bash
kubectl get nodes
```

Check node details:

```bash
kubectl get nodes -o wide
```

Check Kubernetes node versions:

```bash
kubectl get nodes \
  -o custom-columns=NAME:.metadata.name,VERSION:.status.nodeInfo.kubeletVersion,STATUS:.status.conditions[-1].type
```

**Important:** The control-plane upgrade does not automatically upgrade worker-node Kubernetes versions.

Upgrade managed node groups separately, and follow AWS guidance for self-managed nodes.

---

## 12. Upgrade EKS Add-ons

After the control-plane upgrade, upgrade the installed add-ons to versions compatible with Kubernetes 1.36.

First, identify the compatible versions using the `describe-addon-versions` commands in Section 6.

Then update each add-on with its selected compatible version.

Example:

```bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name vpc-cni \
  --addon-version "COMPATIBLE_ADDON_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

Repeat for CoreDNS:

```bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name coredns \
  --addon-version "COMPATIBLE_ADDON_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

And kube-proxy:

```bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name kube-proxy \
  --addon-version "COMPATIBLE_ADDON_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

Replace the placeholder with the actual compatible add-on version returned by AWS.

Monitor add-on status:

```bash
aws eks list-addons \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

```bash
for ADDON in kube-proxy vpc-cni coredns; do

  aws eks describe-addon \
    --cluster-name "$CLUSTER_NAME" \
    --addon-name "$ADDON" \
    --region "$AWS_REGION" \
    --query "addon.{Name:addonName,Version:addonVersion,Status:status}" \
    --output table 2>/dev/null || true

done
```

---



## 14. Validate Kubernetes Workloads

After upgrading the control plane, add-ons, and worker nodes, validate the cluster workloads.

### Check All Nodes

```bash
kubectl get nodes
```

### Check All Pods

```bash
kubectl get pods -A
```

### Check Deployments

```bash
kubectl get deployments -A
```

### Check Services

```bash
kubectl get services -A
```

### Check Events

```bash
kubectl get events -A --sort-by=.metadata.creationTimestamp
```

### Check Pods That Are Not Running

```bash
kubectl get pods -A \
  --field-selector=status.phase!=Running,status.phase!=Succeeded
```

Investigate any pods in `Pending`, `CrashLoopBackOff`, or `ImagePullBackOff` states.

---

## 15. Troubleshooting

| Issue | Possible Cause | Recommended Action |
|---|---|---|
| Cluster upgrade fails | Unsupported Kubernetes version | Verify regional version availability |
| Access denied | Insufficient IAM permissions | Review AWS IAM policies |
| Cluster remains UPDATING | Upgrade still in progress | Monitor update details |
| Nodes show NotReady | Node or networking issue | Check kubelet, CNI and node health |
| Pods remain Pending | Insufficient resources | Check scheduling events and capacity |
| CoreDNS unavailable | Add-on compatibility issue | Check add-on version and pod logs |
| kubectl connection fails | Incorrect kubeconfig or IAM access | Run `aws eks update-kubeconfig` |
| Node group upgrade fails | Insufficient capacity or unhealthy nodes | Review node group health and update errors |

### Check Cluster Upgrade Errors

```bash
aws eks describe-update \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --update-id "YOUR_UPDATE_ID" \
  --query "update.{Status:status,Errors:errors}" \
  --output json
```

### Check CoreDNS Logs

```bash
kubectl logs -n kube-system \
  -l k8s-app=kube-dns \
  --tail=100
```

### Check Node Conditions

```bash
kubectl describe nodes
```

---

## 16. Final Verification Checklist

Use this checklist to verify the upgrade.

- [ ] AWS CLI configured successfully.
- [ ] Correct AWS region selected.
- [ ] EKS cluster status is ACTIVE.
- [ ] Target Kubernetes version is available.
- [ ] Add-on compatibility checked.
- [ ] Control-plane upgrade completed.
- [ ] Final cluster version is 1.36.
- [ ] kubeconfig updated successfully.
- [ ] kubectl connectivity verified.
- [ ] Worker nodes upgraded.
- [ ] EKS add-ons upgraded.
- [ ] All important pods are healthy.
- [ ] Deployments and services verified.
- [ ] Cluster events reviewed.

---

