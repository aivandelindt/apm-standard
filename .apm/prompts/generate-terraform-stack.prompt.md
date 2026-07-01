---
description: Scaffold a new Terraform stack (root module + child modules) from a description
---

Generate a production-ready Terraform stack for the following infrastructure:

{{input}}

Requirements:

**Provider and backend**
- Pin `azurerm` provider to `~> 3.110` (or current stable minor).
- Include an `azurerm` remote state backend block with `use_oidc = true`.
  Use variables for resource_group_name, storage_account_name, and key.

**File structure**
Produce separate files:
- `main.tf` — resource declarations and module calls
- `variables.tf` — all input variables with description, type, and (where appropriate) validation
- `outputs.tf` — all outputs with description
- `versions.tf` — required_providers and terraform block
- `locals.tf` — computed values and the common_tags map

**Naming and tagging**
- Follow the org convention: `<workload>-<env>-<region>-<resType>`.
- Define a `local.common_tags` map using variables for CostCenter, Owner, Environment, Workload.
  Merge into every resource: `tags = merge(local.common_tags, { ManagedBy = "terraform" })`.

**State protection**
- Add `lifecycle { prevent_destroy = true }` to all stateful resources.
- Mark sensitive variables with `sensitive = true`.
- Do not hardcode subscription/tenant IDs — use `data "azurerm_client_config" "current" {}`.

**Variable defaults**
- Do not set defaults on environment-specific variables (subscription, resource group, region, env).

After the code, include a brief explanation of any non-obvious design decisions.
