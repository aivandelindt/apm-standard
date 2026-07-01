---
description: Standards for authoring and reviewing Azure Bicep modules
applyTo: "**/*.bicep"
---

# Azure Bicep Standards

## Module structure
- Every module must declare `targetScope` explicitly at the top of the file.
- Use `@description()` on all parameters and outputs — no undocumented surface area.
- Do not use untyped `object` parameters without an inline `@discriminator` or schema comment explaining the expected shape.
- Prefer named types (`type` keyword, Bicep 0.21+) over inline object literals for reused shapes.

## Naming
- Resource names must follow the org naming convention: `<workload>-<env>-<region>-<resType>`.
  - Example: `payments-prod-eastus2-kv` for a Key Vault.
- Use `uniqueString()` only as a suffix to avoid global-namespace collisions, never as the primary name.

## Tagging
- All resources must include the standard tag object:
  ```bicep
  tags: {
    CostCenter: costCenter   // required param
    Owner:      owner        // required param — email address
    Environment: env         // required param — dev | staging | prod
    ManagedBy:  'bicep'
  }
  ```
- Child resources inherit parent tags automatically; do not re-declare unless overriding.

## Secrets
- Secrets must come from Key Vault references via `existing` resource + `getSecret()`.
- Never accept secrets as plain `string` parameters — use `@secure()` and document in the module README that the value must come from a KV reference.
- Never output secrets: `output` of `@secure()` values is forbidden.

## Module sourcing
- Prefer Azure Verified Modules (AVM) over hand-rolled resource blocks where an AVM exists.
- Reference AVM modules via the public registry: `br/public:avm/res/<provider>/<type>:<version>`.
- Pin module versions explicitly — no floating semver ranges.

## Linting
- All Bicep files must pass `az bicep lint` with zero warnings before merge.
- Enable the `no-hardcoded-env-urls`, `no-unused-params`, and `use-recent-api-versions` linter rules in `bicepconfig.json`.
