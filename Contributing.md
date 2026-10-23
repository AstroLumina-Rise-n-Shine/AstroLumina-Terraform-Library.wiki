# Contributing to AstroLumina-Terraform-Library

This repository holds reusable Terraform modules. Everything here is
library code: it is consumed by `?ref=`-pinned module sources from
AstroLumina-Terraform (live environments) and AstroLumina-AWS (labs), so
changes to this repo must be cut as new release tags and validated before
they reach consumers.

## Module conventions

Every module lives in `modules/<module_name>/` and contains:

- `main.tf` (plus optional extra files such as `flow_logs.tf`,
  `logging.tf`, `cloudtrail_logging.tf` when a concern deserves its own
  file)
- `variables.tf`
- `outputs.tf`
- `README.md`

Conventions enforced across the suite:

- **No data-source lookups.** Infrastructure inputs (subnet IDs, security
  group IDs, VPC IDs, KMS key ARNs) are passed explicitly by the caller.
  The caller stays in control and the Floci emulator never surprises the
  module with a diverging default VPC.
- **`environment` is always required, with no default.** Every caller must
  consciously name its environment; the value is always stamped as the
  `Environment` tag on every created object, merged with `tags` under the
  standard `Project`/`ManagedBy` tagging.
- **Secure defaults.** Public exposure, non-encrypted storage and
  permissive flags default to the safe value (e.g. `publicly_accessible =
  false`, `storage_encrypted = true`, public-access block forced on).
  Learning/lab-friendly trade-offs are explicit variables with comments
  naming the Trivy finding (e.g. AWS-0089, AWS-0178).
- **Variable validation** with `validation { ... }` blocks wherever a
  value has a fixed vocabulary (engine choices, billing modes, target
  types, flow-log traffic types).
- **Sensitive outputs** are declared `sensitive = true` (e.g. IAM user
  secret keys, RDS password variables), with comments about state
  remaining plaintext.
- **README per module** with purpose, usage snippet, input/output tables
  and Floci notes (extra provider endpoints such as `kms`, `logs`, `sts`,
  `iam` at `http://localhost:4566` when a module needs them).
- **Addendum in tables may lag code.** When a README input table and
  `variables.tf` disagree, `variables.tf` and `outputs.tf` win. Fixing the
  README tables is part of any module change.

## Adding or changing a module

1. Create or modify the module under `modules/<name>/`, following the
   conventions above. Security-sensitive modules are usually built by
   following the style of an existing one (for example, the
   `aws_elasticache_redis` module follows `aws_rds` conventions).
2. Keep Trivy clean: the pipeline fails on new `CRITICAL`/`HIGH`
   misconfigurations. Justified exceptions are recorded as path-scoped
   entries in `.trivyignore.yaml` at the repo root with a comment
   explaining why (the only current case is the S3 log-destination
   bucket, which AWS forbids logging recursively).
3. Run the local validation suite before pushing:

   ```bash
   terraform fmt -check -recursive -diff
   for d in modules/*/; do terraform -chdir="$d" init -backend=false; terraform -chdir="$d" validate; done
   tflint --recursive
   trivy config --severity CRITICAL,HIGH .
   ```

4. Open a pull request. CI must pass `fmt`, `validate`, `tflint` and
   `trivy` — **and wait for the auto-tag workflow to cut the new tag**
   before bumping consumers.

## Validation-only CI

`.github/workflows/library-ci.yml` runs on every push to any branch and on
pull requests that touch `*.tf` (plus workflow/config files):

- **fmt** — `terraform fmt -check -recursive -diff`
- **validate** — `terraform init -backend=false` (no real backend, no
  state, no cloud access) then `terraform validate` per module directory
- **tflint** — `tflint --recursive` with the terraform `recommended`
  preset (`.tflint.hcl`); no cloud provider presets
- **trivy** — IaC config scan gating on `CRITICAL,HIGH` with
  `.trivyignore.yaml` exceptions, plus a separate all-severities SARIF
  report uploaded to code scanning

The pipeline is strictly validation-only: there is no plan, apply, or
credential use. Least privilege `GITHUB_TOKEN` everywhere except the Trivy
SARIF upload (`security-events: write`).

## Auto-tag release flow

`.github/workflows/release-tag.yml` runs on every push (merge) to `main`.
The deliverable of a library release is the git tag itself — that is what
consumers pin.

```mermaid
flowchart TD
    A[PR merged to main] --> B[library-ci.yml<br/>fmt · validate · tflint · trivy]
    B -- passes --> C[release-tag.yml runs on push]
    C --> D{"Any file in the merge<br/>that is NOT *.md, .github/*,<br/>.gitignore?"}
    D -- "yes (Terraform code)" --> E{"HEAD already tagged?"}
    D -- "no (docs / pipeline / meta only)" --> F[Reuse latest tag<br/>cut nothing]
    E -- yes --> F
    E -- no -->     G[Cut tag:<br/>patch-increment latest semver<br/>e.g. 1.0.5 -> 1.0.6]
    G --> H[git push origin tag]
    F --> I[Consumers keep pinning<br/>the existing ref]
    H --> J[Consumers bump their<br/>module source refs]
```

Rules encoded in the workflow:

- Tags are **bare semver without a `v` prefix**; the first release is
  `1.0.0`, and later code changes auto-increment the patch
  (`1.0.1`, `1.0.2`, … — currently at `1.0.5`).
- Only Terraform code changes cut a tag. Merges touching only `*.md`,
  `.github/*` or `.gitignore` reuse the latest tag.
- An idempotent re-run of an already-tagged commit reuses that tag.
- The tag push is never cancelled mid-flight (`cancel-in-progress:
  false`), so a run can never leave a half-created local-only tag.

## Consuming modules: the `?ref=` pattern

Consumers pin module sources to a released tag, not to `main`:

```hcl
module "network" {
  source = "git::https://github.com/AstroLumina-Rise-n-Shine/AstroLumina-Terraform-Library.git//modules/aws_network?ref=1.0.5"
}
```

- `?ref=1.0.5` is the current released tag. Pinning means a Library merge
  cannot change your environment until you deliberately bump the ref.
- When a Library PR lands, the tag is cut by the auto-tag workflow
  (see above); consumer repos (e.g. AstroLumina-AWS labs) bump their
  `?ref=` **only after the new tag exists** — their CI fails if the
  referenced tag is missing.
- `//modules/<name>` selects the module directory inside the repository.

## Do-not list

- Never commit `.terraform/` directories, `.terraform.lock.hcl`, or any
  state file.
- Never run `terraform apply` against a module in this repo; validation
  only.
- Never widen a Trivy exception beyond its path-scoped purpose.
- Never bump a consumer `?ref=` before the automatic tag exists.
