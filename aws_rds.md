# aws_rds

Managed RDS database instance inside a dedicated DB subnet group.

[← Wiki Home](Home)

## Purpose

One module call creates the DB subnet group (where in the VPC RDS may
place instances) and the RDS instance itself: engine, class, storage,
credentials and networking in one place. RDS handles the boring parts
(provisioning, patching, restart-on-crash); you only decide where it
lives, how big it is, and who may connect.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | DB instance identifier (also prefixes the subnet-group name; the `Name` tag) |
| `engine` | string | `"postgres"` | e.g. `postgres`, `mysql` |
| `engine_version` | string | `null` | `null` lets AWS/Floci pick the default |
| `instance_class` | string | `"db.t3.micro"` | DB instance class |
| `allocated_storage` | number | `20` | Storage in gibibytes |
| `db_name` | string | `"astrolumina"` | Initial database created inside the instance |
| `username` | string | `"astrolumina"` | Master username |
| `password` | string (sensitive) | — | Master password — pass via tfvars/CLI, never commit to git |
| `port` | number | `5432` | Database port (5432 postgres, 3306 mysql) |
| `subnet_ids` | list(string) | — | ≥ 2 subnets for the DB subnet group (explicit IDs) |
| `security_group_ids` | list(string) | `[]` | Who can reach the database port |
| `publicly_accessible` | bool | `false` | Keep false; reach it inside the VPC |
| `storage_encrypted` | bool | `true` | Encrypt storage at rest |
| `backup_retention_period` | number | `7` | Days of automatic backups (0 disables) |
| `iam_database_authentication_enabled` | bool | `true` | Short-lived IAM tokens instead of the master password |
| `deletion_protection` | bool | `true` | Blocks accidental destroy; labs set `false` for one-command teardown |
| `performance_insights_enabled` | bool | `true` | Query-level monitoring (7-day retention is free tier) |
| `performance_insights_retention_period` | number | `7` | Days of PI data |
| `create_kms_key` | bool | `true` | Dedicated rotating CMK for Performance Insights (Trivy AWS-0078); `false` re-introduces the finding |
| `kms_key_arn` | string | `null` | Bring your own key |
| `skip_final_snapshot` | bool | `true` | Skip final snapshot on destroy (fast, cheap teardown) |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `db_instance_id` | Identifier of the RDS instance |
| `db_instance_arn` | ARN of the RDS instance |
| `db_instance_address` | Connection endpoint hostname |
| `db_instance_port` | Port the database listens on |
| `db_name` | Name of the initial database |
| `performance_insights_kms_key_arn` | CMK encrypting PI data (null when PI off or key opted out) |

## Minimal usage

```hcl
module "rds_lab" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_rds?ref=1.0.4"

  name    = "lab-db"
  engine  = "postgres"
  db_name = "astrolumina"

  instance_class     = "db.t3.micro"
  subnet_ids         = module.network.private_subnet_ids
  security_group_ids = [module.network.db_sg_id]

  password    = "change-me-via-tfvars"   # dedicated tfvars file outside git

  deletion_protection = false            # lab stack: one-command destroy
  environment         = "lab"
}
```

## Safety notes

- `password` is required and sensitive — terraform keeps it out of plan
  output, but **state is still plaintext**: keep state remote and locked
  down; in production switch to a secrets manager.
- IAM database authentication is on by default so applications can use
  short-lived tokens rather than the master password.
- Performance Insights encryption uses a customer-managed, rotating KMS
  key by default (Trivy AWS-0078). No key is created when PI is disabled.
- `skip_final_snapshot = true` keeps lab teardown cheap; flip it for real
  databases.

## Floci note

With default key creation add `kms = "http://localhost:4566"` to the
provider `endpoints` block.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate). This module
is the style reference for new data modules (e.g. the pending
`aws_elasticache_redis`).

## Wiki

See [Redis](Redis) for the pending sibling module in the same style.
