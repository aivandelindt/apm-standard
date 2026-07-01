---
name: bicep-module-review
description: >
  Activate when a user asks to review a Bicep file or module, opens a PR touching
  files matching **/*.bicep, or asks "is this Bicep correct / production-ready".
---

# Bicep Module Review

## Step 1 — Structural check
- Confirm `targetScope` is declared.
- Verify all parameters have `@description()` and explicit types.
- Check that no `object` parameters lack inline documentation of expected keys.
- Confirm each output is documented and no `@secure()` value is output.

## Step 2 — Naming and tagging
- Validate resource names match the org pattern `<workload>-<env>-<region>-<resType>`.
- Confirm all resources include the required tag set: CostCenter, Owner, Environment, ManagedBy, Workload.
- Flag any hardcoded environment names or region strings that should be parameters.

## Step 3 — Secrets and security
- Confirm secrets use Key Vault references (`existing` + `getSecret()`), not `param` strings.
- Check for any hardcoded connection strings, passwords, or keys.
- Verify RBAC assignments use principle of least privilege (no Owner role unless justified).

## Step 4 — Module sourcing
- For each resource block, check whether an AVM module exists at `br/public:avm/res/...`.
- If an AVM exists and the hand-rolled block duplicates its functionality, recommend switching.
- Ensure AVM references pin a specific version tag.

## Step 5 — Linting signals
- Flag any pattern that would fail `az bicep lint` with the org ruleset:
  - Hardcoded env URLs (`management.azure.com` embedded as a string literal)
  - Unused parameters
  - API versions older than 2 years from today

## Output format
Provide a summary table:

| Area | Status | Finding |
|------|--------|---------|
| Structure | ✅ / ⚠️ / ❌ | ... |
| Naming & Tagging | ✅ / ⚠️ / ❌ | ... |
| Secrets | ✅ / ⚠️ / ❌ | ... |
| Module sourcing | ✅ / ⚠️ / ❌ | ... |
| Linting | ✅ / ⚠️ / ❌ | ... |

Then list actionable items grouped by severity: **Blockers** (must fix before merge) and **Recommendations** (should fix soon).
