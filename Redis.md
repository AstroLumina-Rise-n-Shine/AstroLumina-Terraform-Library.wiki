# aws_elasticache_redis (pending)

ElastiCache Redis module — **pending pull request**.

[← Wiki Home](Home)

## Status

> ⚠️ **This module is being added by a separate pull request** to
> `AstroLumina-Terraform-Library` (`modules/aws_elasticache_redis/`). It is
> not yet part of any release tag, and every interface below should be
> re-checked against the module's `variables.tf`/`outputs.tf` once the PR
> merges and a tag is cut. Do not reference it from consumers until the
> tag exists (consumer CI fails if the `?ref=` is missing).

This page documents the module's planned contract so the AWS lab
(`AstroLumina-AWS/labs/16-elasticache-redis`, also pending) and reviewers
can verify the implementation against it.

## Purpose

Creates a managed ElastiCache Redis cache cluster: subnet group from
caller-provided subnets, optional dedicated security group, encryption and
auth token support. Scope is deliberately **AWS/Terraform only — there is
no Kubernetes integration**; consuming the endpoint from applications is a
caller concern (see the AWS lab, not this wiki).

## Planned interface

Built in the style of [aws_rds](aws_rds): explicit IDs, secure defaults,
required `environment`.

- `name` — cluster name
- `subnet_ids` — subnets for the cache subnet group (explicit, no lookup)
- `security_group_ids` / `create_security_group` — reuse or create the
  security group
- `environment` — required, stamped as the `Environment` tag
- `node_type` — default `cache.t3.micro`
- `port` — `6379`
- Encryption defaults on (in-transit and at-rest flags default `true`)
- `auth_token` — optional, sensitive
- `tags` — extra tags

Planned outputs: replication/cluster endpoint, `port`, ARN, and the
security group id of the created group (when created).

## Intended usage shape

```hcl
module "redis" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_elasticache_redis?ref=<new-tag-expected>"

  name        = "lab-redis"
  environment = "lab"

  subnet_ids           = module.network.private_subnet_ids
  create_security_group = true
}
```

## Safety notes (planned defaults to verify at review)

- In-transit and at-rest encryption default to enabled; auth token
  optional but recommended.
- No public accessibility by design — reachability comes from the
  security groups and the private subnets.
- No Kubernetes integration: endpoints are documented for
  Terraform/lab-only consumption.

## Validation planned for the PR

`terraform fmt -check`, `terraform init -backend=false` + `validate`,
`tflint`, `trivy config` — no plan/apply — matching the repository's
validation-only CI described in [Contributing](Contributing).

## Dependency flow

```mermaid
graph LR
    NET[aws_network] -- subnet_ids / security groups --> REDIS["aws_elasticache_redis<br/>(pending PR)"]
    REDIS -- endpoint / port --> APP["AWS lab<br/>labs/16-elasticache-redis (pending PR)"]
    style REDIS stroke-dasharray: 5 5
    style APP stroke-dasharray: 5 5
```

No Kubernetes integration is planned for this module.
