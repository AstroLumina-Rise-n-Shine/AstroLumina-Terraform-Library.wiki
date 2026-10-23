# `aws_elasticache_redis`

Private, encrypted-by-default Redis on AWS, managed through Terraform. The
module is available in `AstroLumina-Terraform-Library` release `1.0.5`.
It creates a single-node ElastiCache replication group; it does not create
Kubernetes resources or integrate with Helm.

[← Wiki Home](Home)

## What it creates

- An ElastiCache subnet group from caller-provided subnet IDs.
- A single-node Redis replication group (`num_cache_clusters = 1`).
- Optionally, a dedicated security group and parameter group.
- A primary endpoint for writes and a reader endpoint for read-only clients.

The cache is not publicly accessible by design. Supply at least two private
subnets, ideally in different Availability Zones. The module does not create
network infrastructure; compose it with [aws_network](aws_network) or another
VPC module in the caller.

## Usage

Pin consumers to a released tag:

```hcl
module "redis" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_elasticache_redis?ref=1.0.5"

  name        = "lab-redis"
  environment = "lab"
  subnet_ids  = module.network.private_subnet_ids
  vpc_id      = module.network.vpc_id

  # Prefer security-group references over broad CIDR rules.
  allowed_security_group_ids = [aws_security_group.application.id]
}
```

The module-created security group starts with no ingress. Add only the
application security groups or private CIDR ranges that need access to the
configured Redis port.

## Connectivity and security

- At-rest encryption and TLS in transit are enabled by default. TLS clients
  should use `rediss://` or the equivalent TLS configuration.
- An optional customer-managed KMS key can be supplied with `kms_key_id`;
  otherwise AWS manages the encryption key.
- `auth_token` is optional, sensitive, and requires transit encryption. It
  must be 16-128 characters. Supply it through a protected variable source,
  never commit it to source control. Terraform state contains the value, so
  secure, encrypt, and restrict access to state.
- `create_security_group` defaults to `true`. Its ingress is closed unless
  `allowed_security_group_ids` or `allowed_cidr_blocks` are set. Keep CIDRs
  private and scoped; never use `0.0.0.0/0`.
- Daily snapshots are retained for one day by default; set
  `snapshot_retention_limit = 0` to disable them.
- This configuration is intentionally a single node without Multi-AZ
  automatic failover. Treat it as a learning/small-cache setup, not a
  highly available production design.

## Inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | required | Replication group identifier and resource-name prefix |
| `subnet_ids` | list(string) | required | At least two subnet IDs for the cache subnet group |
| `environment` | string | required | Environment tag, such as `lab`, `development`, or `staging` |
| `vpc_id` | string | `null` | VPC for the module-created security group; required when that group is created |
| `security_group_ids` | list(string) | `[]` | Existing security groups to attach |
| `create_security_group` | bool | `true` | Create a dedicated, initially closed security group |
| `allowed_cidr_blocks` | list(string) | `[]` | CIDRs allowed to reach the cache port; keep private |
| `allowed_security_group_ids` | list(string) | `[]` | Peer security groups allowed to reach the cache port |
| `node_type` | string | `cache.t3.micro` | ElastiCache node type |
| `engine_version` | string | `7.1` | Redis engine version |
| `parameter_group_family` | string | `redis7` | Parameter group family matching the engine version |
| `create_parameter_group` | bool | `true` | Create a parameter group pinned to the selected family |
| `port` | number | `6379` | Redis port |
| `at_rest_encryption_enabled` | bool | `true` | Encrypt cache storage at rest |
| `kms_key_id` | string | `null` | Optional customer-managed KMS key |
| `transit_encryption_enabled` | bool | `true` | Encrypt client connections with TLS |
| `auth_token` | string | `null` | Optional sensitive 16-128 character Redis AUTH token; requires TLS |
| `snapshot_retention_limit` | number | `1` | Days of daily snapshots to retain; `0` disables backups |
| `tags` | map(string) | `{}` | Additional tags applied to created resources |

## Outputs

| Name | Description |
| --- | --- |
| `id` | Replication group identifier |
| `arn` | Replication group ARN |
| `primary_endpoint_address` | Endpoint hostname for writes |
| `reader_endpoint_address` | Endpoint hostname for read-only clients |
| `port` | Redis port |
| `security_group_id` | Created security group ID, or `null` when not created |
| `configuration_endpoint_address` | Cluster-mode endpoint; `null` because cluster mode is disabled |

## Relationship to other infrastructure

Terraform callers pass network identifiers into the module, then consume
the returned endpoint from an application or lab. Kubernetes session
affinity is unrelated: this cache module is AWS/Terraform-only.

```mermaid
graph LR
    NET["VPC and private subnets<br/>aws_network"] -->|"subnet_ids, vpc_id"| REDIS["aws_elasticache_redis<br/>release 1.0.5"]
    SG["Application security group"] -->|"allowed_security_group_ids"| REDIS
    REDIS -->|"primary / reader endpoint, port"| APP["Caller-managed application or lab"]
```

See [Contributing](Contributing) for module conventions and release-tag
consumption guidance.
