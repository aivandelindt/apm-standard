---
name: terraform-plan-review
description: >
  Activate when a user asks to review a `terraform plan` output, a PR touching
  files under **/*.tf, or asks "will this change break prod / what does this plan do".
---

# Terraform Plan Review

## Step 1 — Destructive action scan
Parse the plan output for the following action types on stateful resources
(SQL servers, storage accounts, key vaults, AKS clusters, Cosmos DB, Log Analytics):

| Action | Risk level |
|--------|-----------|
| `destroy` | 🔴 CRITICAL — block merge, require explicit sign-off |
| `replace` (forces new resource) | 🔴 HIGH — confirm data migration path exists |
| `update in-place` on auth/identity attributes | 🟡 MEDIUM — verify no access break |
| `create` | 🟢 LOW — standard review |

## Step 2 — Lifecycle guard check
- Confirm that production data-plane resources have `lifecycle { prevent_destroy = true }`.
- If a `destroy` action appears on a resource that lacks `prevent_destroy`, flag it as a
  configuration gap in addition to the plan risk.

## Step 3 — State backend validation
- Verify the remote state backend is `azurerm` with:
  - `use_oidc = true` (no storage account key in env vars)
  - A named container key following the pattern `<workload>.tfstate`
- Flag any local state (`terraform.tfstate` in the working directory) as a blocker.

## Step 4 — Variable safety
- Check that no variable defaults contain subscription IDs, tenant IDs, or secrets.
- Confirm sensitive variables are marked `sensitive = true` in the plan output.

## Step 5 — Blast radius summary
Produce:
- Total resource count by action type (create / update / replace / destroy).
- List of affected resource groups.
- Estimated downtime for replace/destroy actions (state "unknown" if not determinable).
- Whether the change is reversible without data loss.

## Output format
```
## Terraform Plan Review

### Risk: 🔴 HIGH / 🟡 MEDIUM / 🟢 LOW

| Action | Count | Resources |
|--------|-------|-----------|
| create | n | ... |
| update | n | ... |
| replace | n | ⚠️ list them |
| destroy | n | 🚨 list them |

### Blast radius
- Resource groups affected: ...
- Estimated downtime: ...
- Reversible without data loss: yes / no / unknown

### Blockers (must resolve before apply)
1. ...

### Recommendations
1. ...
```
