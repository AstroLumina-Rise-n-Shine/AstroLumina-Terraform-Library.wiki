# kvm_vm

Single KVM virtual machine on libvirt with cloud-init first-boot
provisioning.

[← Wiki Home](Home)

## Purpose

Creates one libvirt domain from a base QCOW2 image with a cloud-init ISO
attached for first-boot provisioning: user + SSH key, packages, optional
Tailscale join and an optional read-only 9p share of a host directory.
This is the module behind the AstroLumina RKE2 cluster nodes.

## Key inputs

| Name | Type | Default | Description |
| --- | --- | --- | --- |
| `vm_name` | string | — | Domain, disk and hostname |
| `vcpu` / `memory_mb` / `disk_gb` | number | `2` / `2048` / `20` | Sizing |
| `network_name` | string | `"default"` | libvirt network |
| `disk_pool` | string | `"default"` | Storage pool |
| `base_image_path` | string | — | Base QCOW2 image on the host |
| `ssh_username` | string | `"ubuntu"` | SSH/sudo user |
| `ssh_pub_key` | string | — | Public key (required) |
| `ssh_password` | string | `""` | Hashed SHA-512 password (empty disables password auth) |
| `running` | bool | `false` | Start the domain after creation |
| `mac_address` | string | `""` | MAC that must match a libvirt DHCP reservation (stable LAN IP); empty = no reservation |
| `host_share_path` | string | `""` | Host directory shared read-only via 9p |
| `guest_mountpoint` | string | `"/mnt/k8s"` | Guest path for the shared directory |
| `mount_tag` | string | `"k8s_repo"` | 9p mount tag — must match between domain and cloud-init |
| `tailscale_auth_key` | string (sensitive) | `""` | Reusable auth key; empty disables Tailscale setup |
| `tailnet_dns_zone` | string | `""` | Split-DNS zone served by dnsmasq with the node's tailnet IP (requires the auth key) |
| `tags` | map(string) | `{}` | Extra labels merged with `Environment` |
| `environment` | string | — | Required; written into the guest at `/etc/astrolumina-environment` and merged into `labels` |

## Outputs

| Name | Description |
| --- | --- |
| `vm_name` / `vcpu` / `memory_mb` / `disk_gb` | Echo of the sizing inputs |
| `ip_address` | First lease IP (`"N/A"` when stopped) |
| `environment` | Echo of the `environment` input |
| `labels` | Effective label set from the guest file |

## Minimal usage

```hcl
module "vm" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/kvm_vm?ref=1.0.5"

  vm_name         = "rke2-cp-01"
  vcpu            = 2
  memory_mb       = 4096
  disk_gb         = 40
  base_image_path = "/var/lib/libvirt/images/ubuntu-24.04.qcow2"
  ssh_pub_key     = file("~/.ssh/id_ed25519.pub")
  mac_address     = "52:54:00:a1:b2:c3"  # must match a DHCP reservation
  running         = true

  environment = "development"
}
```

## Safety notes

- libvirt domains have no native tags; the `environment` + `tags` merge is
  persisted into `/etc/astrolumina-environment` so environments stay
  distinguishable from inside the guest.
- Pair `tailnet_dns_zone` with `tailscale_auth_key` on **exactly one**
  node per cluster to serve split-DNS for that zone.
- Every tailnet-joined VM also gets the `tailnet-pod-routing` unit, which
  steers tailnet-bound traffic to table 52 (works around Calico's fwmark
  colliding with Tailscale policy routing; harmless on non-RKE2 VMs).
- The `mount_tag` must match between the domain definition and cloud-init,
  otherwise the guest mount fails at boot.
- `ssh_password` and `tailscale_auth_key` are sensitive inputs — never
  commit real values.

## Validation

Covered by repository CI (`terraform fmt`, `init -backend=false` +
`validate`, `tflint --recursive`, Trivy CRITICAL/HIGH gate).
