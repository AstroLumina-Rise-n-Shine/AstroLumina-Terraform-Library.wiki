# aws_s3_bucket

Private S3 bucket with the safe baseline baked in.

[← Wiki Home](Home)

## Purpose

Creates a private S3 bucket with versioning, server-side encryption at
rest, server access logging and the four public-access-block flags all
forced on. Nothing here is ever reachable from the internet by accident —
shared access is an IAM policy decision made on the calling side.
Pairs naturally with [aws_security_baseline](aws_security_baseline), whose
KMS key can be referenced for SSE-KMS.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | Bucket name (global uniqueness enforced by real AWS; any DNS-safe name works on Floci). 63 chars max; **58 max** when the module creates the derived `<name>-logs` destination (failed at plan time otherwise) |
| `versioning_enabled` | bool | `true` | Keep (Enabled) or pause (Suspended) object versions |
| `sse_algorithm` | string | `"AES256"` | `AES256` or `aws:kms` |
| `kms_key_arn` | string | `null` | Key for SSE — only used with `aws:kms` |
| `enable_access_logging` | bool | `true` | S3 server access logging (Trivy AWS-0089) |
| `logging_target_bucket` | string | `null` | Existing destination bucket. `null` ⇒ module creates `<name>-logs`, grants `logging.s3.amazonaws.com` write access. A supplied bucket must already allow that principal |
| `access_logs_prefix` | string | `"access-logs/"` | Key prefix for log objects (must not start with a slash — validated) |
| `force_destroy` | bool | `true` | Destroy the bucket even when it still holds objects (learning-friendly) |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `bucket_id` | Bucket name (S3 emits the name as the resource ID) |
| `bucket_arn` | ARN of the bucket — for IAM policy references |
| `bucket_domain_name` | Regional endpoint hostname |
| `logging_target_bucket` | Bucket receiving access logs (null when logging disabled) |
| `logging_bucket_created` | Whether the module created its own destination bucket |

## Minimal usage

```hcl
module "artifacts" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_s3_bucket?ref=1.0.4"

  name        = "lab-astrolumina-artifacts"
  environment = "lab"

  versioning_enabled = true
  force_destroy      = true
}
```

## Safety notes

- Public access is permanently blocked (4 flags) — expose anything only
  via IAM policies added by the caller, with a comment explaining why.
- The auto-created `-logs` destination bucket is deliberately **not**
  logged itself: AWS documents that logging a log destination recurses
  forever. That exception is recorded path-scoped in `.trivyignore.yaml`.
- `force_destroy = true` matches lab expectations but deletes content on
  destroy — switch it off for anything you care about.
- Sharing one log destination across several buckets? Use
  `logging_target_bucket` and skip the derived-name length limit.

## Floci note

The access-logging path needs `s3` and `sts` endpoints (the STS caller
identity lookup feeds the destination bucket policy). With
`enable_access_logging = false` or a caller-supplied target, no STS call
is made.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate). The bucket
name length check runs at plan time.
