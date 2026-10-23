# aws_dynamodb_table

DynamoDB table with an optional sort (range) key and an optional TTL.

[← Wiki Home](Home)

## Purpose

The simplest persistence building block in the library. Billing defaults
to `PAY_PER_REQUEST` so an idle table costs nothing, and variable
validation catches key typos before they reach the API. Encryption uses a
dedicated customer-managed KMS key with rotation by default (Trivy
AWS-0025). Pairs naturally with [aws_lambda_function](aws_lambda_function)
for serverless demos.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | Table name (unique per account/region) |
| `hash_key` | string | `"id"` | Attribute holding the partition key |
| `hash_key_type` | string | `"S"` | `S`, `N` or `B` (validated) |
| `range_key` | string | `null` | Optional sort key; `null` for hash-key-only tables |
| `range_key_type` | string | `"S"` | `S`, `N` or `B` (validated) |
| `billing_mode` | string | `"PAY_PER_REQUEST"` | On-demand or `PROVISIONED` (validated) |
| `read_capacity` / `write_capacity` | number | `5` / `5` | Used only in `PROVISIONED` mode |
| `ttl_attribute` | string | `null` | Attribute holding epoch seconds; TTL deletion is enabled on it |
| `create_kms_key` | bool | `true` | Create a rotating customer-managed KMS key when `kms_key_arn` is null (≈ $1/month on real AWS; `false` reintroduces Trivy AWS-0025) |
| `kms_key_arn` | string | `null` | Bring your own key (share a key across tables) |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `table_name` | Name of the created table |
| `table_arn` | ARN of the table — useful for IAM policy references |
| `table_id` | ID of the table (as DynamoDB reports it) |
| `kms_key_arn` | ARN of the CMK encrypting the table (null when opted out and no key supplied) |

## Minimal usage

```hcl
module "sessions" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_dynamodb_table?ref=1.0.5"

  name          = "lab-sessions"
  hash_key      = "id"
  hash_key_type = "S"
  ttl_attribute = "expires_at"

  environment = "lab"
}
```

## Safety notes

- `create_kms_key = true` (default) is the Trivy-clean path; switching it
  off keeps the AWS-managed key and re-raises finding AWS-0025.
- On real AWS a dedicated CMK costs about $1/month — use
  `kms_key_arn` to share one key across several tables instead of baking
  the cost into each.

## Floci note

With default key creation the provider also needs a KMS endpoint: add
`kms = "http://localhost:4566"` to the provider `endpoints` block.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate). Key-type and
billing-mode variables are validated at plan time.
