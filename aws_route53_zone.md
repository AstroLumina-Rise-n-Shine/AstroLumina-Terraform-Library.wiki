# aws_route53_zone

Route 53 hosted zone (public or private) plus optional plain DNS records.

[← Wiki Home](Home)

## Purpose

Use it whenever a stack needs its own domain: the zone gives you
authoritative name servers, and the `records` input keeps simple
A/TXT/MX-style entries in one table instead of one resource block per
record. Private zones attach to a VPC for internal-only names.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | Domain name of the zone, e.g. `lab.astrolumina.ro` (record names build on top of it) |
| `comment` | string | `"Managed by Terraform"` | Free-form comment stored on the zone |
| `private_zone` | bool | `false` | When `true`, the zone answers only inside the attached VPC |
| `vpc_id` | string | `null` | Required when `private_zone = true` |
| `vpc_region` | string | `null` | Optional VPC-region association |
| `records` | map(object) | `{}` | Relative name (`@` for the zone apex) ⇒ `{ type, ttl, values }` |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `zone_id` | Hosted zone ID (pass to record/alias resources) |
| `zone_name` | Domain name of the zone |
| `name_servers` | Authoritative name servers (public zones: set these NS records at your registrar) |

## Minimal usage

```hcl
module "route53_zone" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_route53_zone?ref=1.0.5"

  name        = "lab.astrolumina.ro"
  environment = "lab"

  records = {
    "www" = { type = "A", ttl = 300, values = ["203.0.113.10"] }
    "@"   = { type = "TXT", ttl = 300, values = ["v=spf1 -all"] }
  }
}
```

## Safety notes

- Records are intentionally plain (`type/ttl/values`); routing policies,
  aliases and health checks are out of scope — create those on the caller
  side using the `zone_id` output.
- Deleting a hosted zone in Route 53 requires emptying it first; keep
  record sets managed here when you plan to destroy the zone.
- For private zones, `vpc_id` becomes mandatory — the module will not
  guess.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate).
