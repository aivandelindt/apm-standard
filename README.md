# Azure Platform Agent Standards

Shared AI agent context for teams working on Azure Infrastructure-as-Code (Bicep/Terraform) and Cloud Service Support. Distributed as an [APM](https://github.com/microsoft/apm) package — fork this repo and adapt the primitives to your org's conventions.

## Quick start

```bash
# Install APM (one-time per machine)
curl -sSL https://aka.ms/apm-unix | sh

# Add this package to a consuming repo
apm install <your-org>/azure-platform-agent-standards

# After git clone on a machine that already has APM
apm install
```

> **First-time setup:** this repository runs in strict source-only mode.
> Use `apm install --target copilot,claude,cursor --root ./local` for local iteration
> so deployed artifacts stay outside the repo root.

## Local playground workflow

This repository includes a `local/` playground to mirror the local-iteration strategy in `INTRODUCTION.md`.

```bash
apm install --target copilot,claude,cursor --root ./local
```

Use `local/` as the active VS Code workspace (or add it as a multi-root entry) when validating behavior. This keeps source primitives in the repo root separate from deployed primitives generated during testing.

## What's inside

| Type        | Name                           | Purpose                                           |
| ----------- | ------------------------------ | ------------------------------------------------- |
| Instruction | `azure-bicep-standards`        | Coding rules for `.bicep` files                   |
| Instruction | `azure-terraform-standards`    | Coding rules for `.tf` files                      |
| Instruction | `azure-naming-tagging`         | Org-wide resource naming and tag policy           |
| Instruction | `cloud-support-triage`         | Severity definitions and first-response checklist |
| Skill       | `bicep-module-review`          | Structured review of Bicep modules                |
| Skill       | `terraform-plan-review`        | Risk analysis of `terraform plan` output          |
| Skill       | `azure-cost-guardrails`        | Cost impact review for IaC changes                |
| Skill       | `incident-postmortem`          | Blameless postmortem / RCA template               |
| Prompt      | `generate-bicep-module`        | Scaffold a Bicep module from a description        |
| Prompt      | `generate-terraform-stack`     | Scaffold a Terraform stack from a description     |
| Prompt      | `raise-support-ticket-summary` | Generate an Azure support ticket body             |
| Prompt      | `draft-rca`                    | Draft an RCA from incident notes                  |
| Agent       | `@iac-reviewer`                | PR review agent for Bicep/Terraform changes       |
| Agent       | `@oncall-support`              | On-call triage and incident management agent      |
| MCP         | Azure MCP server               | Live Azure resource queries from agents           |
| MCP         | GitHub MCP server              | PR/issue context for review and support workflows |

## Governance

This package is subject to `<your-org>/.github/apm-policy.yml`. Before every merge, the CI gate runs:

```bash
apm install --frozen   # lockfile integrity check
apm audit --ci --policy org   # policy compliance
```

Current enforcement mode is `warn`. When the org is ready to harden (zero policy violations for 5 consecutive business days across all repos), update `apm-policy.yml` to `enforcement: block`.

### MCP security note

The Azure MCP server is pinned to `@azure/mcp-server@0.6.0` in `apm.yml`. When upgrading, pin the new version explicitly and regenerate `apm.lock.yaml` — do not use `latest`.

## Contributing

1. Edit source files under `.apm/` only.
2. Run `apm install --target copilot,claude,cursor --root ./local` after edits to validate deployed behavior in the playground.
3. Commit source files only (`.apm/`, `apm.yml`, `apm.lock.yaml`, docs, workflows). Do not commit deployed outputs.
4. Update `includes:` in `apm.yml` when adding new primitives — `includes: auto` is disabled to prevent WIP files from shipping.
5. Bump `version:` in `apm.yml` on every release following semver: breaking changes = major, new primitives = minor, fixes = patch.

## Adapting to your org

| File                                                     | What to change                                                     |
| -------------------------------------------------------- | ------------------------------------------------------------------ |
| `apm.yml`                                                | `name`, `version`, MCP version pins, consuming repo script paths   |
| `apm-policy.yml`                                         | Replace `<your-org>` slug, review the `awesome-copilot` allow-list |
| `.apm/instructions/azure-naming-tagging.instructions.md` | Adjust the naming pattern and abbreviation table                   |
| `.apm/hooks/pre-install-notice.json`                     | Update the GitHub URLs to your fork                                |
| `.github/workflows/apm-refresh.yml`                      | Add reviewer handles to the `reviewers:` field                     |
