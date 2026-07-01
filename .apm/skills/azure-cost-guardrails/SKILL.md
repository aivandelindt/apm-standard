---
name: azure-cost-guardrails
description: >
  Activate when a user asks "will this be expensive", "what will this cost",
  "how can we reduce Azure spend", or shares an IaC change that adds new
  billable resources. Also activates on PRs that add SKU, tier, or capacity parameters.
---

# Azure Cost Guardrails

## Step 1 — Identify billable resources in scope
From the Bicep/Terraform code or plan output, list every new or modified resource that
carries metered cost. Focus on high-impact categories:

| Category | Key cost drivers |
|----------|-----------------|
| Compute | VM SKU, AKS node pool size/count, App Service plan tier |
| Storage | Replication type (LRS/ZRS/GRS), access tier, capacity |
| Databases | SQL DTU/vCore tier, Cosmos RU/s, retention days |
| Networking | NAT Gateway hours, VPN/ExpressRoute bandwidth, data egress |
| Monitoring | Log Analytics GB/day ingestion, retention beyond 31 days |
| AI/ML | OpenAI token throughput, AML compute hours |

## Step 2 — Flag over-provisioning patterns
- VM/AKS SKUs with >8 vCPUs in dev or staging environments → recommend smaller SKU.
- GRS or RAGRS replication for non-prod storage → recommend LRS.
- Always-on App Service plans in dev → recommend consumption or Basic tier.
- Log Analytics retention >90 days without a compliance justification → flag.
- Cosmos DB with autoscale max RU/s > 4000 in dev → flag.

## Step 3 — Savings recommendations
For each flagged resource, suggest:
1. A lower-cost alternative SKU/tier appropriate for the environment.
2. Whether a Reserved Instance or Savings Plan applies (production workloads running >1 year).
3. Whether Azure Hybrid Benefit is applicable (Windows/SQL workloads).

## Step 4 — Estimated monthly delta
Provide a rough estimate of monthly cost impact:
- Use public Azure Pricing Calculator rates (acknowledge estimates may differ from EA/CSP pricing).
- Show: current estimated cost (if modifying) → new estimated cost → delta.
- Label as "rough estimate — validate in Azure Pricing Calculator before budgeting."

## Output format
```
## Cost Guardrail Review

### New/modified billable resources
| Resource | SKU/Tier | Est. monthly cost |
|----------|----------|------------------|
| ... | ... | ~$... |

### Flags
- ⚠️ [resource]: reason → recommendation

### Estimated monthly delta
Before: ~$X/mo → After: ~$Y/mo → Delta: +$Z/mo

All estimates are rough; validate at https://azure.microsoft.com/pricing/calculator/
```
