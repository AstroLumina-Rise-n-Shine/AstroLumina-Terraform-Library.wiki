# aws_budget

AWS Budget with percentage thresholds and an SNS email notification path.

[← Wiki Home](Home)

## Purpose

Creates a Budget that publishes threshold alerts to an SNS topic and
subscribes the caller's email addresses to it. Use it as the cheap safety
net under every environment so runaway spend (or usage) is caught at
50/80/100% of the limit instead of at the end-of-month bill.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | Budget name (also the notification SNS topic name) |
| `limit_amount` | string | `"100"` | Budget limit as a decimal string (the API treats the amount as text) |
| `time_unit` | string | `"MONTHLY"` | `DAILY`, `MONTHLY`, `QUARTERLY` or `ANNUALLY` (validated) |
| `budget_type` | string | `"COST"` | What the budget tracks: `COST`, `USAGE`, `RI_UTILIZATION`, `RI_COVERAGE`, `SAVINGS_PLANS_UTILIZATION`, `SAVINGS_PLANS_COVERAGE` (validated) |
| `notification_thresholds` | list(number) | `[50, 80, 100]` | Alert trigger points as percentages of `limit_amount` |
| `notification_emails` | list(string) | `[]` | Emails subscribed to the notification topic (each gets one SNS confirmation to click) |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `budget_name` | Name of the created budget |
| `budget_id` | AWS Budget identifier |
| `sns_topic_arn` | ARN of the notification SNS topic |

## Minimal usage

```hcl
module "budget" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_budget?ref=1.0.4"

  name                = "lab-monthly-cost"
  limit_amount        = "100"
  budget_type         = "COST"
  notification_emails = ["you@example.com"]

  environment = "lab"
}
```

## Safety notes

- Each subscribed address receives an SNS confirmation email that must be
  clicked once before alerts flow — subscribe addresses you actually read.
- The limit is a string by design of the AWS API (`"100"`, not `100`).
- `thresholds` are percentages, not absolute amounts; `[50, 80, 100]`
  means alerts at 50%, 80% and 100% of `limit_amount`.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate).
`time_unit` and `budget_type` are validated at plan time.
