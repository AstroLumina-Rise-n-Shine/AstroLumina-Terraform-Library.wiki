# aws_alb

Application Load Balancer + target group + HTTP(S) listener — the "ingress"
front door.

[← Wiki Home](Home)

## Purpose

One module call gives you the three pieces every ALB needs:

1. the load balancer itself (spread over at least two subnets),
2. a target group that decides how traffic reaches your app (EC2 by
   instance, Fargate tasks by `ip`, or Lambda), and
3. the listener that forwards accepted traffic into that group.

The module extends as needed for HTTPS: the listener protocol defaults to
`HTTPS` with a TLS 1.3 security policy and an ACM certificate ARN, and can
be switched to plain `HTTP` explicitly (typical for Floci labs without
certificates). No extra listeners or routing rules are created — extend
from here rather than fighting defaults.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | Name for the load balancer and target group (real AWS: ≤ 32 chars, per-region unique) |
| `vpc_id` | string | — | VPC the target group lives in |
| `subnet_ids` | list(string) | — | At least two subnets (different AZs), explicit IDs |
| `security_group_ids` | list(string) | — | Security groups controlling who can reach the listener |
| `internal` | bool | `true` | Secure default: internal LB. Set `false` only for deliberately internet-facing entry points (Trivy AWS-0053) |
| `listener_port` | number | `443` | Port the listener accepts traffic on |
| `listener_protocol` | string | `HTTPS` | `HTTPS` or `HTTP` (validated). Labs/emulators without certificates pass `HTTP` explicitly (Trivy AWS-0054) |
| `certificate_arn` | string | `null` | ACM/imported certificate ARN; required when `listener_protocol = HTTPS` |
| `ssl_policy` | string | `ELBSecurityPolicy-TLS13-1-2-2021-06` | TLS policy for the HTTPS listener |
| `target_port` | number | `80` | Port targets receive traffic on |
| `target_protocol` | string | `"HTTP"` | Protocol used to talk to targets |
| `target_type` | string | `"ip"` | `instance`, `ip` or `lambda` (validated) |
| `health_check_path` | string | `"/"` | HTTP path probed for target health |
| `tags` | map(string) | `{}` | Extra tags on every created object |
| `environment` | string | — | Stamped as the `Environment` tag; no default — every caller must name its env |

## Outputs

| Name | Description |
| --- | --- |
| `alb_arn` | ARN of the Application Load Balancer |
| `alb_dns_name` | DNS name to point traffic at (ALBs have no fixed IP) |
| `alb_zone_id` | Route 53 hosted-zone ID of the ALB (for alias records) |
| `target_group_arn` | ARN of the target group — register targets here or hand it to an ECS service |
| `listener_arn` | ARN of the forward listener |

## Minimal usage

```hcl
module "alb_lab" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_alb?ref=1.0.5"

  name    = "lab-alb"
  vpc_id  = module.network.vpc_id

  subnet_ids         = module.network.public_subnet_ids
  security_group_ids = [module.network.alb_sg_id]

  listener_protocol = "HTTP"   # Floci lab: no certificates; omit for HTTPS + certificate_arn
  target_type       = "ip"     # Fargate targets; EC2: "instance"
  health_check_path = "/"

  environment = "lab"
}
```

With `ip` targets nothing is registered here — hand `target_group_arn` to
the ECS service (or attach targets where they are created).

## Safety notes

- `internal = true` is the secure default; keep internet-facing load
  balancers a deliberate choice.
- The stock listener is HTTPS with a modern TLS policy; dropping to
  `HTTP` must be an explicit per-caller decision.
- Production front doors should add extra HTTPS/TLS listeners and
  path/host rules on top of this module rather than expecting them
  built-in.

## Validation

Covered by repository CI: `terraform fmt -check`, `terraform init
-backend=false` + `validate`, `tflint --recursive`, and Trivy config scan
(CRITICAL/HIGH gate). `target_type` and `listener_protocol` are validated
at plan time.
