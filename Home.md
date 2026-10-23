# AstroLumina-Terraform-Library — Wiki

Reusable Terraform modules for the AstroLumina platform: AWS resources
developed against the [Floci](https://github.com/siderolabs/...) emulator and
KVM virtual machines on libvirt. The live infrastructure composition
(development / staging / production) lives in
[AstroLumina-Terraform](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform);
hands-on labs and the Floci setup guides live in
[AstroLumina-AWS](https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-AWS).

**This wiki documents the module interfaces. The `variables.tf` and
`outputs.tf` files in each module directory are the source of truth; where
a module README and the code disagree, the code wins.**

## Consuming a module

All consumers pin module sources to a released tag. Tags are bare semver
without a `v` prefix, and the current release is **`1.0.4`**:

```hcl
module "network" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_network?ref=1.0.4"
}
```

See [Contributing](Contributing) for how tags are cut automatically.

## Module index

| Module | Purpose |
| --- | --- |
| [aws_alb](aws_alb) | Application Load Balancer + target group + listener (HTTP by default, HTTPS-ready) |
| [aws_budget](aws_budget) | AWS Budget with percentage thresholds and an SNS email notification path |
| [aws_cross_account_role](aws_cross_account_role) | Role trusting another AWS account (cross-account AssumeRole, optional external ID) |
| [aws_dynamodb_table](aws_dynamodb_table) | DynamoDB table with optional range key and TTL, customer-managed KMS key by default |
| [aws_ec2_instance](aws_ec2_instance) | Single EC2 instance in a caller-named subnet (no data-source lookups) |
| [aws_ecs_fargate](aws_ecs_fargate) | ECS cluster + Fargate task definition + service in one call |
| [aws_eks](aws_eks) | EKS cluster with a managed node group; control plane managed by AWS |
| [aws_iam_role](aws_iam_role) | IAM role with a service trust policy (or custom JSON) + managed/inline policies |
| [aws_iam_user](aws_iam_user) | IAM user with policies and an optional (default-off) access key |
| [aws_lambda_function](aws_lambda_function) | Lambda function from a local zip; execution role is caller-provided |
| [aws_network](aws_network) | VPC, public/private subnets, internet gateway, optional NAT, VPC Flow Logs |
| [aws_rds](aws_rds) | RDS instance inside a dedicated DB subnet group |
| [aws_route53_zone](aws_route53_zone) | Route 53 hosted zone (public or private) + plain DNS records |
| [aws_s3_bucket](aws_s3_bucket) | Private S3 bucket: versioning, SSE, public-access block, server access logging |
| [aws_security_baseline](aws_security_baseline) | KMS key, GuardDuty, Security Hub and a full multi-region CloudTrail stack |
| [aws_vpn](aws_vpn) | Site-to-site VPN: VPN gateway, customer gateway, dual tunnels, static routes |
| [kvm_vm](kvm_vm) | Single KVM virtual machine on libvirt with cloud-init first-boot provisioning |
| [Redis (aws_elasticache_redis)](Redis) | **Pending** — ElastiCache Redis module being added by a separate PR |

## Typical module composition

Modules never call each other; the composition happens in the caller
(AstroLumina-Terraform environments or AstroLumina-AWS labs), which wires
outputs of one module into inputs of the next:

```mermaid
graph TD
    subgraph Foundation
        NET[aws_network<br/>VPC + subnets + IGW + NAT]
        BASE[aws_security_baseline<br/>KMS + GuardDuty + CloudTrail]
    end

    subgraph Compute
        EC2[aws_ec2_instance]
        ECS[aws_ecs_fargate]
        EKS[aws_eks]
        KVM[kvm_vm<br/>libvirt, no AWS dependency]
    end

    subgraph Data & Access
        RDS[aws_rds]
        DDB[aws_dynamodb_table]
        S3[aws_s3_bucket]
        REDIS["aws_elasticache_redis<br/>(pending PR)"]
    end

    subgraph Edge & IAM
        ALB[aws_alb]
        VPN[aws_vpn]
        IAMROLE[aws_iam_role]
        IAMUSER[aws_iam_user]
        XACC[aws_cross_account_role]
        LAMBDA[aws_lambda_function]
        R53[aws_route53_zone]
        RDSDB2[aws_budget]
    end

    NET -- subnet_ids / vpc_id / security groups --> EC2
    NET -- subnet_ids --> ECS
    NET -- subnet_ids --> EKS
    NET -- subnet_ids --> RDS
    NET -- subnet_ids / vpc_id --> ALB
    NET -- vpc_id --> VPN
    NET -- subnet_ids --> REDIS

    IAMROLE -- role_arn --> LAMBDA
    ECS -- target_group registration (ip targets) --> ALB
    R53 -- DNS --> ALB
    DDB -- table_arn via IAM policy --> LAMBDA
    S3 -- bucket_arn via IAM policy --> LAMBDA
    BASE -- kms_key_arn --> DDB
    BASE -- kms_key_arn --> S3

    style KVM stroke-dasharray: 5 5
    style REDIS stroke-dasharray: 5 5
```

`kvm_vm` is independent of AWS (libvirt provider) and shown dashed;
`aws_elasticache_redis` is being added by a separate PR — see [Redis](Redis).

## Validation

Every push and pull request runs the validation-only CI pipeline
(`.github/workflows/library-ci.yml`):

1. `terraform fmt -check -recursive -diff`
2. `terraform init -backend=false` + `terraform validate` for every `modules/*`
3. `tflint --recursive` (terraform "recommended" preset)
4. Trivy IaC config scan — fails on new `CRITICAL`/`HIGH` findings, plus a
   SARIF report for code scanning

No plan or apply is ever run by this repository. See
[Contributing](Contributing) for module conventions and the auto-tag flow.

## Wiki pages

- [Contributing](Contributing) — module conventions, auto-tag release flow, `?ref=` consumption
- One page per module — see the index above
- [Redis](Redis) — the pending `aws_elasticache_redis` module
