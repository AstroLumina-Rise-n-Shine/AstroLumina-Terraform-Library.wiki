# aws_cross_account_role

Role trusting another AWS account — the classic cross-account
`AssumeRole` pattern.

[← Wiki Home](Home)

## Purpose

Creates a role in *this* account whose trust policy points at another AWS
account. Principals authorized in the `trusted_account_id` account can
assume this role and inherit exactly the managed/inline policies attached
here. An optional `external_id` adds confused-deputy protection, and
`max_session_duration` caps how long a single assumed session may live.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | IAM role name (globally unique in this account) |
| `trusted_account_id` | string | — | 12-digit AWS account ID allowed to assume this role |
| `external_id` | string | `null` | Optional `sts:ExternalId` condition — confused-deputy protection; share it as a secret alongside the role ARN |
| `managed_policy_arns` | list(string) | `[]` | AWS-managed or customer-managed policies the trusted account inherits |
| `inline_policies` | map(string) | `{}` | Inline policies: name ⇒ JSON policy document |
| `max_session_duration` | number | `3600` | Maximum session length in seconds (console supports up to 12 h) |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `role_arn` | ARN of the cross-account role — hand to the trusted account's caller together with the external ID |
| `role_name` | Name of the cross-account role |

## Minimal usage

```hcl
module "cross_account_role" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_cross_account_role?ref=1.0.5"

  name                = "lab-cross-account-deploy"
  trusted_account_id  = "111122223333"
  external_id         = "share-this-as-a-secret"
  managed_policy_arns = ["arn:aws:iam::aws:policy/ReadOnlyAccess"]
  max_session_duration = 3600

  environment = "lab"
}
```

## Safety notes

- Grant only the least-privileged policies the other account actually
  needs; everything attached here flows to whoever assumes the role.
- Always set `external_id` when the trust extends to an account you do not
  own outright — it prevents the confused-deputy problem where a third
  party reuses your role ARN.
- The trusted account's root principal is implicitly covered by
  account-level trust; delegate explicitly to users/roles on the trusted
  side.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate).
