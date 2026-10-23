# aws_vpn

Site-to-site VPN: VPN gateway, customer gateway, dual tunnels, static
routes.

[← Wiki Home](Home)

## Purpose

One module call wires up the classic hybrid-cloud story:

1. an AWS-side VPN gateway attached to your VPC,
2. a customer gateway identified by the on-prem firewall's public IP, and
3. an IPsec connection that brings up **two** redundant tunnels between
   them.

With `static_routes_only = true` (the learning-friendly default) you list
the on-prem CIDRs yourself; optional route propagation pushes those
routes into your VPC route tables so traffic actually flows through the
VPN.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | string | — | Name prefix for the VPN objects (also the `Name` tags) |
| `vpc_id` | string | — | VPC the VPN gateway attaches to |
| `customer_gateway_ip` | string | — | Public IP of the on-prem router/firewall |
| `bgp_asn` | string | `"65000"` | BGP ASN of the customer gateway (kept as a string — API accepts it that way; required even with static routes) |
| `static_routes_only` | bool | `true` | Declare destination CIDRs manually instead of BGP learning |
| `destination_cidrs` | list(string) | `["10.0.0.0/16"]` | On-prem CIDRs routed through the VPN (static mode) |
| `route_table_ids` | list(string) | `[]` | Route tables the VPN routes are propagated into |
| `tags` | map(string) | `{}` | Extra tags |
| `environment` | string | — | Stamped as the `Environment` tag; no default |

## Outputs

| Name | Description |
| --- | --- |
| `vpn_connection_id` | ID of the IPsec connection |
| `vpn_gateway_id` | ID of the VPN gateway attached to the VPC |
| `customer_gateway_id` | ID of the customer gateway (on-prem side object) |
| `tunnel1_address` | Public IP of the first tunnel endpoint — configure it on-prem |
| `tunnel2_address` | Public IP of the second (redundant) tunnel |

## Minimal usage

```hcl
module "vpn_lab" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_vpn?ref=1.0.4"

  name    = "lab-vpn"
  vpc_id  = module.network.vpc_id

  customer_gateway_ip = "203.0.113.10"      # documentation-range example
  destination_cidrs   = ["192.168.0.0/16"]  # on-prem networks
  route_table_ids     = []                  # optional propagation

  environment = "lab"
}
```

## Safety notes

- Bring-up is **two-sided**: after apply, configure the on-prem device
  with the `tunnel1_address`/`tunnel2_address` outputs plus shared keys —
  a tunnel is only UP once both ends talk.
- The module provisions the AWS side only; nothing here reaches into your
  network.
- On Floci there is no real on-prem device, so the tunnel object is
  validated/created without live connectivity.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate).
