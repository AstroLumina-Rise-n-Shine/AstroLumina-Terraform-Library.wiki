# aws_ecs_fargate

ECS cluster + Fargate task definition and service in one call.

[← Wiki Home](Home)

## Purpose

One module call gives you a running Fargate workload: a cluster to live
in, the execution IAM role so the task can pull images and write logs, a
task definition (image + cpu/memory + port), and a service that keeps
`desired_count` copies alive. No EC2 instances to patch, size or pay for
while idle. Point an [aws_alb](aws_alb) target group at the service
(targets of type `ip`) to put it behind a load balancer.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | Name used for the cluster, task-definition family, service and execution role |
| `image` | string | — | Container image, e.g. `nginx:alpine` |
| `cpu` | string | `"256"` | Task-level CPU units **as a string** (Fargate valid combos: 256/512, 512/1024, …) |
| `memory` | string | `"512"` | Task-level memory in MiB as a string (must pair with `cpu` per Fargate size table) |
| `desired_count` | number | `1` | Tasks the service keeps running |
| `subnet_ids` | list(string) | — | Subnets for the task ENIs (explicit IDs, no lookup) |
| `security_group_ids` | list(string) | `[]` | Security groups on the task ENIs |
| `container_port` | number | `80` | Port the container listens on |
| `assign_public_ip` | bool | `true` | Public IP on each task ENI (needed for image pulls from private subnets with no NAT) |
| `environment_variables` | map(string) | `{}` | Environment variables injected into the container |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `cluster_arn` | ARN of the ECS cluster |
| `cluster_name` | Name of the ECS cluster |
| `service_name` | Name of the ECS service |
| `task_definition_arn` | ARN of the task definition revision the service runs |

## Minimal usage

```hcl
module "ecs_web" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_ecs_fargate?ref=1.0.5"

  name  = "lab-ecs-web"
  image = "nginx:alpine"

  cpu           = "256"
  memory        = "512"
  desired_count = 1

  subnet_ids         = module.network.private_subnet_ids
  security_group_ids = [module.network.app_sg_id]
  container_port     = 80

  environment = "lab"
}
```

Then set `target_type = "ip"` on an [aws_alb](aws_alb) and pass its
`target_group_arn` to the ECS service attachment on the caller side.

## Safety notes

- `cpu`/`memory` are strings because the Fargate API expects that; they
  must form a valid Fargate size combination.
- `awsvpc` networking gives every task its own ENI: without NAT in
  private subnets, keep `assign_public_ip = true` or image pulls from ECR
  fail.
- Exactly one container per task definition is created.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate).
