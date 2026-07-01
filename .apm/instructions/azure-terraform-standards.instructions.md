---
description: Standards for authoring and reviewing Azure Terraform configurations
applyTo: "**/*.tf"
---

# Azure Terraform Standards

## Provider and backend
- Always pin the `azurerm` provider to a minor version range: `~> 3.110` (or current stable).
  Do not use `>= x` without an upper bound in shared modules.
- Remote state backend must use `azurerm` with `use_oidc = true` and container-level locking.
  No local state in shared or production configs.
  ```hcl
  terraform {
    backend "azurerm" {
      resource_group_name  = "rg-tfstate-prod"
      storage_account_name = "sttfstateprod"
      container_name       = "tfstate"
      key                  = "<workload>.tfstate"
      use_oidc             = true
    }
  }
  ```

## Module structure
- Root modules live in `infra/` (entry point for `terraform plan/apply`).
- Child modules live in `modules/<name>/` and are called from root.
- Each module must have `variables.tf`, `outputs.tf`, and `main.tf` at minimum.
- All variables must have `description` and `type` — no bare `variable "x" {}`.

## Resource naming and tagging
- Follow the org convention: `<workload>-<env>-<region>-<resType>`.
- Use a `local.common_tags` map and merge it into every resource:
  ```hcl
  locals {
    common_tags = {
      CostCenter  = var.cost_center
      Owner       = var.owner
      Environment = var.environment
      ManagedBy   = "terraform"
    }
  }
  ```

## State protection
- Production data-plane resources (databases, storage, key vaults) must declare:
  ```hcl
  lifecycle {
    prevent_destroy = true
  }
  ```
- Never hardcode subscription IDs, tenant IDs, or secrets in `.tf` files or `terraform.tfvars`.
  Use `data "azurerm_client_config"` for subscription/tenant and Key Vault data sources for secrets.

## Variable defaults
- Do not set defaults on environment-specific variables (subscription ID, resource group, region).
  Force callers to be explicit.
- Sensitive variables must be marked `sensitive = true`.

## Formatting and linting
- All `.tf` files must pass `terraform fmt -check` and `terraform validate` in CI.
- Run `tflint --enable-plugin=azurerm` as part of the PR gate.
