# aws_iam_user

IAM user with policies and an optional (default-off) access key.

[← Wiki Home](Home)

## Purpose

Creates a single IAM user with optional managed/inline policy attachments
and an optional programmatic access key. Intended for learning and demo
setups where a named identity with its own credentials is the simplest way
to experiment with callers and permissions.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | IAM user name (globally unique within the account) |
| `managed_policy_arns` | list(string) | `[]` | ARNs of managed policies to attach |
| `inline_policies` | map(string) | `{}` | Inline policies: name ⇒ JSON policy document |
| `create_access_key` | bool | `false` | Programmatic access key — learning/demo only |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `user_name` | Name of the created user |
| `user_arn` | ARN of the created user |
| `access_key_id` | Access key id (null when `create_access_key` is false) |
| `secret_access_key` | Secret access key — **sensitive** output; null when no key was created |

## Minimal usage

```hcl
module "iam_user" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_iam_user?ref=1.0.5"

  name = "lab-deploy-bot"
  managed_policy_arns = ["arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess"]

  environment = "lab"
}
```

## Safety notes

- The access key defaults to **off** because real-world best practice is
  federation, SSO or roles instead of static user keys.
- `secret_access_key` is declared `sensitive` — Terraform keeps it out of
  plan output, but **state remains plaintext**: keep state remote and
  locked down, never commit or log the value, pass it into a secret
  manager within the apply.
- Prefer [aws_iam_role](aws_iam_role) for anything that runs inside AWS.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate).
