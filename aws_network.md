# aws_network

Complete VPC network scaffold: VPC, internet gateway, public/private
subnets, route tables, optional NAT, VPC Flow Logs.

[← Wiki Home](Home)

## Purpose

The "ground floor" that other AstroLumina modules
([aws_ec2_instance](aws_ec2_instance), [aws_ecs_fargate](aws_ecs_fargate),
[aws_eks](aws_eks), [aws_rds](aws_rds), [aws_alb](aws_alb),
[aws_vpn](aws_vpn), and the pending ElastiCache Redis module) expect to
stand on. Call it once per environment and hand the subnet IDs to
everything built on top.

It creates:

- one VPC,
- an internet gateway,
- public and private subnets with matching route tables and default routes,
- an optional single NAT gateway (cost-conscious default: off), and
- VPC Flow Logs to CloudWatch Logs by default (Trivy AWS-0178), with a
  scoped IAM role, a dedicated rotating KMS key for the log group
  (Trivy AWS-0017) and a configurable retention.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | VPC name; also prefixes subnet and route-table names |
| `cidr_block` | string | `10.0.0.0/16` | CIDR for the whole VPC |
| `availability_zones` | list(string) | `[]` | Optional AZ names, assigned positionally; empty lets the emulator/region pick. On real AWS pass enough AZs for subnet HA |
| `public_subnet_cidrs` | list(string) | `["10.0.1.0/24", "10.0.2.0/24"]` | Internet-facing tier |
| `private_subnet_cidrs` | list(string) | `["10.0.11.0/24", "10.0.12.0/24"]` | Internal tier |
| `enable_nat_gateway` | bool | `false` | One shared NAT gateway for all private subnets |
| `map_public_ip_on_launch` | bool | `false` | Secure default; opt in only for deliberately internet-facing stacks (Trivy AWS-0164) |
| `enable_flow_logs` | bool | `true` | Capture all flows to CloudWatch Logs (Trivy AWS-0178); ingestion billed on real AWS |
| `flow_logs_traffic_type` | string | `"ALL"` | `ALL`, `ACCEPT` or `REJECT` (validated) |
| `flow_logs_retention_days` | number | `7` | CloudWatch Logs retention for flow records |
| `create_flow_logs_kms_key` | bool | `true` | Dedicated rotating CMK for the flow-log group; `false` re-introduces Trivy AWS-0017 |
| `flow_logs_kms_key_arn` | string | `null` | Bring your own CMK instead |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `vpc_id` | ID of the VPC |
| `vpc_cidr_block` | CIDR block of the VPC |
| `public_subnet_ids` | Public subnet IDs |
| `private_subnet_ids` | Private subnet IDs |
| `internet_gateway_id` | ID of the attached internet gateway |
| `nat_gateway_ids` | NAT gateway IDs (one entry when enabled, empty otherwise) |
| `flow_log_id` | Flow Log ID (null when disabled) |
| `flow_logs_log_group_name` | CloudWatch Logs group receiving flows (null when disabled) |
| `flow_logs_role_arn` | IAM role VPC Flow Logs assumes (null when disabled) |
| `flow_logs_kms_key_arn` | CMK encrypting the flow-log group (null when disabled or opted out) |

## Minimal usage

```hcl
module "network" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_network?ref=1.0.4"

  name        = "lab-network"
  cidr_block  = "10.0.0.0/16"

  availability_zones = ["us-east-1a", "us-east-1b"]
  enable_nat_gateway = true

  environment = "lab"
}
```

## Safety notes

- Flow-log role trust policy pins `aws:SourceAccount` plus the
  `vpc-flow-log/*` ARN for this account/region (the flow-log ID does not
  exist at policy creation; AWS documents the wildcard fallback for
  exactly that case). `CreateLogStream`/`PutLogEvents` are scoped to the
  one log group; the `DescribeLogGroups`/`DescribeLogStreams` pair is
  granted on `*`, matching AWS's own flow-log role policy.
- CloudWatch Logs ingestion and the optional CMK are billed services on
  real AWS; both have variables to opt out explicitly.
- Public IPs are NOT auto-assigned in public subnets
  (`map_public_ip_on_launch = false` by default).

## Floci note

The flow-log path needs `logs`, `iam` and `kms` endpoints in addition to
`ec2`: all at `http://localhost:4566` in the provider `endpoints` block.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate).
`flow_logs_traffic_type` is validated at plan time.
