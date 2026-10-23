# aws_ec2_instance

Single EC2 instance in a caller-named subnet.

[← Wiki Home](Home)

## Purpose

Creates exactly one EC2 instance with all infrastructure inputs (AMI,
subnet, security groups) passed in explicitly — the module performs zero
data-source lookups. Defaults assume a simple learning setup: `t3.micro`
with an auto-assigned public IP; drop the public IP for anything that
should only be reachable privately.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | Instance name — also stamped as the `Name` tag |
| `ami` | string | — | AMI ID (Floci maps any AMI ID to its local runtime image; real AWS needs a real AMI) |
| `instance_type` | string | `"t3.micro"` | EC2 size/shape |
| `subnet_id` | string | — | Subnet the instance launches into (no lookup) |
| `security_group_ids` | list(string) | `[]` | Security groups on the primary network interface |
| `key_name` | string | `null` | SSH key pair name; `null` (fine on Floci) means no SSH key |
| `user_data` | string | `null` | cloud-init / shell script for first boot |
| `associate_public_ip_address` | bool | `true` | Public IP on the primary interface — requires a public subnet when `true` |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `instance_id` | ID of the instance (`i-...`) |
| `instance_arn` | ARN of the instance |
| `private_ip` | Private IP inside its subnet |
| `public_ip` | Public IP (empty string when `associate_public_ip_address` is false) |

## Minimal usage

```hcl
module "workhorse" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_ec2_instance?ref=1.0.5"

  name          = "lab-build-box"
  ami           = "ami-00000000"
  subnet_id     = module.network.public_subnet_ids[0]
  instance_type = "t3.micro"

  environment = "lab"
}
```

## Safety notes

- `associate_public_ip_address = true` assumes a public subnet; in
  private subnets the address assignment silently differs — pass instances
  that must be internet-reachable only in public subnets.
- No SSH key is attached by default (`key_name = null`); on real AWS
  supply a key pair when you need shell access.
- `user_data` runs only on first boot (for AWS's classic data source
  semantics); it is not re-executed on subsequent applies.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate).
