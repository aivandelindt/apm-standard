---
description: Org-wide Azure resource naming and tagging conventions
applyTo: "**/*.bicep,**/*.tf,**/infra/**"
---

# Azure Naming & Tagging Conventions

## Naming pattern
```
<workload>-<env>-<region>-<resType>
```

| Segment    | Values / Notes |
|------------|---------------|
| workload   | Short lowercase slug for the system or team, e.g. `payments`, `identity`, `platform` |
| env        | `dev` · `staging` · `prod` |
| region     | Azure short name: `eastus2`, `westeu`, `uksouth`, etc. |
| resType    | Abbreviation from the Microsoft CAF resource abbreviation list |

**Examples**
- Key Vault: `payments-prod-eastus2-kv`
- Storage account (28-char max, no hyphens): `stpaymentseastus2prod`
- AKS cluster: `payments-prod-eastus2-aks`
- Resource group: `rg-payments-prod-eastus2`

## Resource-type abbreviations (most common)
| Resource               | Abbreviation |
|------------------------|-------------|
| Resource Group         | rg           |
| Virtual Network        | vnet         |
| Subnet                 | snet         |
| Network Security Group | nsg          |
| Key Vault              | kv           |
| Storage Account        | st           |
| App Service Plan       | asp          |
| App Service / Web App  | app          |
| Container App          | ca           |
| AKS Cluster            | aks          |
| SQL Server             | sql          |
| Cosmos DB Account      | cosmos       |
| Log Analytics Workspace| law          |
| Application Insights   | appi         |

Full list: https://learn.microsoft.com/azure/cloud-adoption-framework/ready/azure-best-practices/resource-abbreviations

## Required tags
Every resource must carry these tags. Missing tags fail the `apm audit` policy check.

| Tag         | Type   | Notes |
|-------------|--------|-------|
| CostCenter  | string | Finance cost-centre code, e.g. `CC-1234` |
| Owner       | string | Team email address or distribution list |
| Environment | string | `dev` · `staging` · `prod` |
| ManagedBy   | string | `bicep` · `terraform` · `manual` (manual triggers a warning) |
| Workload    | string | Same value as the `<workload>` segment of the name |

## Tagging exceptions
- Child resources that inherit tags from their parent resource group do not need to re-declare tags unless overriding.
- Azure-managed resources (created by AKS, Azure Backup, etc.) are exempt from the Owner tag requirement.
