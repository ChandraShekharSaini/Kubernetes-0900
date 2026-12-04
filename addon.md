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
