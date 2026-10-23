# aws_lambda_function

Lambda function from a local zip; execution role is caller-provided.

[← Wiki Home](Home)

## Purpose

Creates a single Lambda function from a local zip file, wired to the
execution role the caller provides. It has no IAM trappings of its own —
deliberately: this module is just the "function" half of a serverless
pair, and the IAM design is the caller's decision. Pair it with
[aws_iam_role](aws_iam_role) and [aws_dynamodb_table](aws_dynamodb_table)
for the classic demo stack.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | Function name (also the `Name` tag) |
| `filename` | string | — | Path to the deployment zip |
| `source_code_hash` | string | `null` | Hash of the zip — change it so Terraform re-uploads (e.g. `filebase64sha256(file(var.filename))`) |
| `handler` | string | `"index.handler"` | Entry point `file.function` |
| `runtime` | string | `"python3.12"` | Lambda runtime identifier |
| `role_arn` | string | — | Execution role ARN (caller-provided) |
| `memory_size` | number | `128` | Memory in MB (also scales CPU share) |
| `timeout` | number | `3` | Max seconds per invocation |
| `environment_variables` | map(string) | `{}` | Exposed to the function code |
| `publish` | bool | `false` | Create an immutable numbered version on each deploy |
| `tracing_mode` | string | `"Active"` | X-Ray tracing: `Active` (default) or `PassThrough` |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `function_name` | Name of the created function |
| `function_arn` | ARN of the function — for IAM policies and event sources |
| `invoke_arn` | ARN to invoke the function (for `aws_lambda_invocation` or API Gateway) |

## Minimal usage

```hcl
module "greet" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_lambda_function?ref=1.0.4"

  name      = "lab-greeter"
  filename  = "${path.module}/../../lambdas/greeter.zip"
  role_arn  = module.role.role_arn
  handler   = "index.handler"
  runtime   = "python3.12"

  environment_variables = {
    TABLE = module.sessions.table_name
  }

  environment = "lab"
}
```

## Safety notes

- The execution role is everything: scope its policy to the table, bucket
  or queue the function touches — nothing broader.
- Set `source_code_hash` when code changes; without it, Terraform will not
  notice that the zip content changed.
- `tracing_mode = "Active"` costs X-Ray trace fees on real AWS; it is the
  default here so learning runs produce traces, but pass
  `PassThrough` when cost matters.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate).
