# aws_eks

One EKS cluster per call, workers included.

[← Wiki Home](Home)

## Purpose

Each call creates a complete, independent cluster: an AWS-managed control
plane (version pinned via `kubernetes_version`) plus one Managed Node
Group (EC2 workers EKS maintains for you). For per-environment clusters,
call the module once per env with a different `name` and sizing — nothing
is shared between the calls.

> **Pending PR:** Cluster Autoscaler support (OIDC provider + IRSA role +
> least-privilege autoscaling policy scoped by cluster tag, `enable_cluster_autoscaler`
> variable, `cluster_autoscaler_role_arn` output, ASG tags for
> auto-discovery) is being added by a separate pull request. This page
> documents the interface at tag `1.0.4`; the PR will be reflected here
> and via a new release tag once merged.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | Cluster name (also prefixes the IAM roles and node group) |
| `kubernetes_version` | string | `"1.29"` | Kubernetes control-plane version managed by EKS |
| `subnet_ids` | list(string) | — | Explicit subnet IDs for cluster and nodes (no data-source lookup) |
| `cluster_encryption_key_arn` | string | — | KMS key ARN for secrets envelope encryption — no default on purpose so every caller consciously picks a key |
| `instance_types` | list(string) | `["t3.small"]` | EC2 types for the managed worker nodes |
| `desired_size` / `min_size` / `max_size` | number | `1` / `1` / `1` | Worker node counts |
| `tags` | map(string) | `{}` | Tags merged underneath the standard tagging |
| `environment` | string | — | Stamped as the `Environment` tag on every object; no default |

## Outputs

| Name | Description |
| --- | --- |
| `cluster_name` | Name of the EKS cluster |
| `cluster_endpoint` | API server endpoint of the control plane |
| `cluster_arn` | ARN of the cluster |
| `node_group_name` | Name of the managed worker node group |

## Minimal usage

```hcl
module "eks_dev" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_eks?ref=1.0.4"

  name               = "astrolumina-development"
  kubernetes_version = "1.29"
  subnet_ids         = module.network.private_subnet_ids

  cluster_encryption_key_arn = module.security_baseline.kms_key_arn

  instance_types = ["t3.small"]
  desired_size   = 1
  min_size       = 1
  max_size       = 1

  environment = "development"
}
```

## Safety notes

- `cluster_encryption_key_arn` has no default on purpose: envelope
  encryption for Kubernetes secrets is a conscious caller decision.
- Workers are a Managed Node Group, not hand-made EC2: EKS owns the AMI,
  the bootstrap and rolling updates.
- With the pending autoscaler PR, `desired_size` should equal `min_size`
  when `enable_cluster_autoscaler` is on, so Terraform and the Cluster
  Autoscaler do not fight over the same knob (the PR documents this and
  scopes the autoscaling policy by cluster tag for least privilege).

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate).
Tested against the Floci emulator (`eks`, `ec2`, `iam`, `autoscaling`
services); on real AWS the same code works unchanged, only provider
endpoints and credentials differ.
