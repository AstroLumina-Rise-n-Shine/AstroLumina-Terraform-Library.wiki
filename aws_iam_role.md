# aws_iam_role

IAM role with a trust policy and managed/inline policies.

[← Wiki Home](Home)

## Purpose

Creates a single IAM role with a trust policy (who may assume it) and a
set of permissions (managed policy attachments plus inline policies). The
trust policy defaults to a service-principal one (e.g. EC2), which is the
shape most lab roles need; pass `assume_role_policy_json` for anything
custom. This keeps role plumbing to a few lines instead of hand-writing
JSON for every service that needs an execution or instance role.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | IAM role name (globally unique within the account) |
| `assume_role_service` | string | `"ec2.amazonaws.com"` | AWS service that may assume the role when `assume_role_policy_json` is null |
| `assume_role_policy_json` | string | `null` | Full custom trust policy — overrides `assume_role_service` (for accounts, federated friends, wildcards) |
| `managed_policy_arns` | list(string) | `[]` | ARNs of managed policies to attach |
| `inline_policies` | map(string) | `{}` | Inline policies: name ⇒ JSON policy document |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `role_name` | Name of the created role (for services referencing roles by name) |
| `role_arn` | ARN of the created role (pass as execution/instance role to Lambda, ECS, etc.) |

## Minimal usage

```hcl
module "iam_role" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_iam_role?ref=1.0.4"

  name                = "lab-s3-reader"
  assume_role_service = "lambda.amazonaws.com"
  managed_policy_arns = ["arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess"]

  environment = "lab"
}
```

Typical pairing: this module produces `role_arn` which is passed into
[aws_lambda_function](aws_lambda_function).

## Safety notes

- Attach only least-privilege policies; everything here becomes the
  effective permission set of the principal that assumes the role.
- Custom trust policy JSON is applied verbatim — review `Principal`
  entries carefully (no broad wildcards unless intended).
- For cross-account trust (human or CI principals in another account), use
  [aws_cross_account_role](aws_cross_account_role) instead, which models
  the external ID and session duration.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate).
