## 4. Upgrade EKS Managed Add-ons

After the control plane reaches 1.36, upgrade compatible add-ons.

The main add-ons are:

| Add-on | Responsibility |
|---|---|
| kube-proxy | Kubernetes service networking |
| vpc-cni | Pod networking and IP allocation |
| coredns | Internal cluster DNS |

### 4.1 Discover compatible add-on versions

Do not blindly use old hardcoded build numbers.

Run:

```bash
for ADDON in kube-proxy vpc-cni coredns aws-ebs-csi-driver eks-pod-identity-agent metrics-server; do

  echo "Available versions for $ADDON"

  aws eks describe-addon-versions \
    --kubernetes-version "$TARGET_VERSION" \
    --addon-name "$ADDON" \
    --region "$AWS_REGION" \
    --query "addons[].addonVersions[].{Version:addonVersion,Default:compatibilities[0].defaultVersion}" \
    --output table

done
```

Review the available versions and select a compatible recommended version.



### 4.3 Update kube-proxy

Set the version after checking compatibility:

```bash
export KUBE_PROXY_VERSION="REPLACE_WITH_COMPATIBLE_VERSION"
```

Update:

```bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name kube-proxy \
  --addon-version "$KUBE_PROXY_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

### 4.4 Update VPC CNI

Set the compatible version:

```bash
export VPC_CNI_VERSION="REPLACE_WITH_COMPATIBLE_VERSION"
```

Update:

```bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name vpc-cni \
  --addon-version "$VPC_CNI_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

Check VPC CNI pods:

```bash
kubectl get pods -n kube-system -l k8s-app=aws-node
```

### 4.5 Update CoreDNS

Set the compatible version:

```bash
export COREDNS_VERSION="REPLACE_WITH_COMPATIBLE_VERSION"
```

Update:

```bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name coredns \
  --addon-version "$COREDNS_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```



---

```bash
export EBS_CSI_VERSION="REPLACE_WITH_COMPATIBLE_VERSION"
```

### 2.4 Update EBS CSI Driver

```bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name aws-ebs-csi-driver \
  --addon-version "$EBS_CSI_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

### 2.5 IAM Permissions

The EBS CSI Driver requires AWS IAM permissions to create and manage EBS volumes.

Recommended AWS managed policy:

```text
AmazonEBSCSIDriverPolicyV2
```

The controller must have an appropriate IAM role configured through EKS Pod Identity or IAM Roles for Service Accounts (IRSA).

### 2.6 Verify Installation

```bash
kubectl get pods -n kube-system | grep ebs-csi
```

```bash
kubectl get csidriver
```

Check add-on status:

```bash
aws eks describe-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name aws-ebs-csi-driver \
  --region "$AWS_REGION"
```

---

## 3. EKS Pod Identity Agent

### 3.1 Overview



### 3.3 Set Compatible Version

```bash
export POD_IDENTITY_VERSION="REPLACE_WITH_COMPATIBLE_VERSION"
```

### 3.4 Update Pod Identity Agent

```bash
aws eks update-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name eks-pod-identity-agent \
  --addon-version "$POD_IDENTITY_VERSION" \
  --resolve-conflicts PRESERVE \
  --region "$AWS_REGION"
```

### 3.5 Verify Installation

```bash
kubectl get pods -n kube-system | grep pod-identity
```

Check DaemonSet:

```bash
kubectl get daemonset -n kube-system \
  eks-pod-identity-agent
```

Check add-on status:

```bash
aws eks describe-addon \
  --cluster-name "$CLUSTER_NAME" \
  --addon-name eks-pod-identity-agent \
  --region "$AWS_REGION"
```

**Note:** The Pod Identity Agent itself does not require a dedicated IAM role. It uses permissions from the EKS node IAM role.

---

## 4. Metrics Server



### 4.2 Add Helm Repository

```bash
helm repo add metrics-server \
  https://kubernetes-sigs.github.io/metrics-server/

helm repo update
```

### 4.3 Install or Upgrade Metrics Server

```bash
helm upgrade --install metrics-server \
  metrics-server/metrics-server \
  --namespace kube-system
```

### 4.4 Verify Installation

Check deployment:

```bash
kubectl get deployment metrics-server \
  -n kube-system
```

Check pods:

```bash
kubectl get pods -n kube-system | grep metrics-server
```

Check API availability:

```bash
kubectl get apiservices v1beta1.metrics.k8s.io
```

Check node metrics:

```bash
kubectl top nodes
```

Check pod metrics:

```bash
kubectl top pods -A
```

---

## 5. Verify All Three Add-ons

### 5.1 List Installed EKS Add-ons

```bash
aws eks list-addons \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

### 5.2 Check EKS Add-on Status

```bash
for ADDON in aws-ebs-csi-driver eks-pod-identity-agent; do

  echo "Checking $ADDON"

  aws eks describe-addon \
    --cluster-name "$CLUSTER_NAME" \
    --addon-name "$ADDON" \
    --region "$AWS_REGION" \
    --query "addon.{Name:addonName,Version:addonVersion,Status:status}" \
    --output table

done
```

### 5.3 Verify Kubernetes Resources

```bash
kubectl get pods -n kube-system
```

```bash
kubectl get nodes
```

```bash
kubectl top nodes
```

```bash
helm list -n kube-system
```

---


### View EBS CSI Driver Logs

```bash
kubectl logs -n kube-system \
  deployment/ebs-csi-controller \
  -c ebs-plugin
```

### View Pod Identity Agent Logs

```bash
kubectl logs -n kube-system \
  -l app.kubernetes.io/name=eks-pod-identity-agent
```

### View Metrics Server Logs

```bash
kubectl logs -n kube-system \
  deployment/metrics-server
```

---


### 4.6 Wait for add-ons

```bash
for ADDON in kube-proxy vpc-cni coredns; do

  echo "Waiting for $ADDON"

  aws eks wait addon-active \
    --cluster-name "$CLUSTER_NAME" \
    --addon-name "$ADDON" \
    --region "$AWS_REGION"

done
```

Verify:

```bash
aws eks list-addons \
  --cluster-name "$CLUSTER_NAME" \
  --region "$AWS_REGION"
```

```bash
kubectl get pods -n kube-system
```

**Important:** `PRESERVE` is appropriate when you want to retain existing custom add-on settings. Review the add-on configuration schema and any conflicts before updating. Use `OVERWRITE` only when you have intentionally chosen to replace conflicting settings with AWS defaults.
