# aws_security_baseline

Account-level security baseline: rotating KMS key, GuardDuty, Security
Hub, full CloudTrail write path.

[← Wiki Home](Home)

## Purpose

Creates the account-level baseline:

- a rotating KMS key with a friendly alias,
- a GuardDuty detector,
- Security Hub enablement, and
- a full CloudTrail stack: dedicated S3 bucket (versioned, public-access
  block, tight CloudTrail-only policy), a multi-region trail, a scoped
  IAM role streaming trail events to CloudWatch Logs (Trivy AWS-0162),
  and server access logging on the trail bucket into a separate hardened
  destination bucket (Trivy AWS-0089).

Every component can be toggled off individually so lab runs can strip the
baseline down to just the pieces they need. Its KMS key output is a good
input for other modules ([aws_dynamodb_table](aws_dynamodb_table),
[aws_s3_bucket](aws_s3_bucket)) that need a CMK.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | Prefixes the KMS alias and defaults the CloudTrail bucket name |
| `enable_guardduty` | bool | `true` | GuardDuty detector |
| `enable_security_hub` | bool | `true` | Security Hub account enablement |
| `enable_cloudtrail` | bool | `true` | Full CloudTrail stack (bucket + policy + trail) |
| `enable_cloudtrail_cloudwatch_logs` | bool | `true` | Stream trail events to CloudWatch Logs (Trivy AWS-0162); ingestion billed on real AWS |
| `cloudtrail_log_retention_days` | number | `30` | CloudWatch retention for trail events (S3 archive unaffected) |
| `enable_cloudtrail_access_logging` | bool | `true` | Access logging on the trail bucket (Trivy AWS-0089) |
| `cloudtrail_access_logs_bucket_name` | string | `null` | Destination bucket for trail-bucket access logs (defaults to `<cloudtrail bucket>-access-logs`) |
| `cloudtrail_bucket_name` | string | `null` | Trail bucket name; **≤ 51 chars** when access logging derives the `+12`-char `-access-logs` destination (default `<name>-cloudtrail` ⇒ `name` ≤ 40) |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `kms_key_arn` | ARN of the customer-managed key (point other resources' encryption at it) |
| `kms_alias_name` | Alias referring to the baseline key (`alias/<name>`) |
| `guardduty_detector_id` | GuardDuty detector ID (null when disabled) |
| `cloudtrail_arn` | Trail ARN (null when disabled) |
| `cloudtrail_log_group_arn` / `cloudtrail_log_group_name` | CloudWatch group receiving trail events (null when disabled) |
| `cloudtrail_logging_role_arn` | Role CloudTrail assumes for CloudWatch Logs (null when disabled) |
| `cloudtrail_access_logs_bucket` | Bucket receiving trail-bucket access logs (null when disabled) |

## Minimal usage

```hcl
module "security_baseline" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_security_baseline?ref=1.0.5"

  name        = "lab-baseline"

  enable_guardduty   = true
  enable_security_hub = true
  enable_cloudtrail  = true

  environment = "lab"
}
```

## Safety notes

- The access-log destination is deliberately **not logged itself** (AWS
  documents that a logged log destination recurses forever). The single
  exception lives as a path-scoped entry in `.trivyignore.yaml`.
- Name length checks (`cloudtrail_bucket_name` → derived `-access-logs`
  destination) fail at plan time with a clear message.
- GuardDuty and CloudWatch Logs ingestion are billed services on real
  AWS; each has an explicit toggle.

## Floci note

The CloudTrail→CloudWatch path needs `logs` and `iam` endpoints in
addition to `cloudtrail`, `kms` and `s3`. An `iam` entry is required even
if nothing else in the stack uses IAM directly, because the module
creates the trail role.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate).
