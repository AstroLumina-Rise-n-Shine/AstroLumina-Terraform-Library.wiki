# `aws_eks`

Creates one EKS cluster and its managed worker node group per module call.
The module is available in `AstroLumina-Terraform-Library` release `1.0.5`.

[← Wiki Home](Home)

## Purpose

Each call creates an AWS-managed EKS control plane and one Managed Node
Group. Use separate calls, names, and sizing for separate environments.
The caller supplies subnet IDs and a KMS key for Kubernetes secret
envelope encryption.

## Cluster Autoscaler support

When `enable_cluster_autoscaler = true`, the module provisions the AWS
side of Cluster Autoscaler:

- An IAM OIDC provider for this EKS cluster.
- An IRSA role trusted only by the configured Cluster Autoscaler service
  account in this cluster.
- A least-privilege policy that can describe scaling/EC2/EKS resources and
  change desired capacity or terminate instances only in Auto Scaling
  Groups tagged for this cluster.
- The discovery tags on the managed node group:
  `k8s.io/cluster-autoscaler/enabled=true` and
  `k8s.io/cluster-autoscaler/<cluster-name>=owned`.

The Cluster Autoscaler controller itself is not installed by this Terraform
module. Install it separately (for example, using a maintained Helm chart),
configure its cluster auto-discovery name, and annotate its Kubernetes
service account with the `cluster_autoscaler_role_arn` output. The role trust
defaults to namespace `kube-system` and service account
`cluster-autoscaler`; if the chart uses different names, set the matching
Terraform inputs.

Cluster Autoscaler reacts to unschedulable pods by increasing node-group
capacity up to `max_size`; it can also scale down eligible underutilized
nodes toward `min_size`. It scales worker nodes, not application pod
replicas; workload replica scaling is a separate concern.

When enabled, the module sets the node group's Terraform-managed initial
`desired_size` to `min_size`. This avoids Terraform repeatedly overwriting
the live size that Cluster Autoscaler controls. Set `min_size` and
`max_size` to the bounds you actually want.

### Enable it

```hcl
module "eks_dev" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_eks?ref=1.0.5"

  name                       = "astrolumina-development"
  kubernetes_version         = "1.29"
  subnet_ids                 = module.network.private_subnet_ids
  cluster_encryption_key_arn = module.security_baseline.kms_key_arn

  instance_types = ["t3.small"]
  desired_size   = 1
  min_size       = 1
  max_size       = 4

  enable_cluster_autoscaler = true
  environment               = "development"
}

output "cluster_autoscaler_role_arn" {
  value = module.eks_dev.cluster_autoscaler_role_arn
}
```

Pass that output as the `eks.amazonaws.com/role-arn` annotation on the
controller's service account. The output is `null` when autoscaler support
is disabled.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | required | Cluster name and resource-name prefix |
| `kubernetes_version` | string | `1.29` | EKS control-plane version |
| `subnet_ids` | list(string) | required | Explicit subnet IDs for the cluster and nodes |
| `cluster_encryption_key_arn` | string | required | KMS key ARN for Kubernetes secret envelope encryption |
| `instance_types` | list(string) | `[t3.small]` | Managed worker instance types |
| `desired_size` | number | `1` | Initial desired node count; the module uses `min_size` when autoscaling is enabled |
| `min_size` | number | `1` | Minimum worker count |
| `max_size` | number | `1` | Maximum worker count |
| `enable_cluster_autoscaler` | bool | `false` | Create the OIDC provider, IRSA role/policy, and discovery tags |
| `cluster_autoscaler_service_account_namespace` | string | `kube-system` | Namespace trusted by the IRSA role |
| `cluster_autoscaler_service_account_name` | string | `cluster-autoscaler` | Service account trusted by the IRSA role |
| `tags` | map(string) | `{}` | Additional tags |
| `environment` | string | required | Environment tag |

## Outputs

| Name | Description |
| --- | --- |
| `cluster_name` | EKS cluster name |
| `cluster_endpoint` | EKS API server endpoint |
| `cluster_arn` | EKS cluster ARN |
| `node_group_name` | Managed node group name |
| `cluster_autoscaler_role_arn` | IRSA role ARN, or `null` when disabled |

## Validation

Repository CI runs Terraform formatting, initialization and validation,
TFLint, and Trivy configuration scanning. The module creates AWS resources
only; the caller installs and configures the in-cluster controller.
