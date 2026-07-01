---
description: Guidelines for triaging and responding to Azure cloud support incidents
applyTo: "**"
---

# Cloud Support Triage Guidelines

## Severity definitions
| Severity | Criteria | Initial response SLA | Escalation after |
|----------|----------|---------------------|-----------------|
| Sev1     | Production outage — customers impacted, revenue at risk | 15 min | 30 min |
| Sev2     | Degraded production — partial impact, workaround exists | 30 min | 2 h |
| Sev3     | Non-production environment affected, or minor prod issue | 4 h | Next business day |
| Sev4     | Informational / question | Next business day | — |

## First-response checklist
1. Confirm blast radius: which subscriptions, resource groups, and services are affected.
2. Check Azure Service Health (`az rest --method get --url "https://management.azure.com/subscriptions/<id>/providers/Microsoft.ResourceHealth/..."`) before assuming a bug — it may be a platform incident.
3. Pull recent deployments in the affected scope (last 24 h) as the primary root-cause hypothesis.
4. Identify the last known-good state (previous deployment, last clean health-check timestamp).
5. Assign an incident commander for Sev1/Sev2; all comms go through them.

## Communication standards
- Post a Sev1/Sev2 status update every 30 minutes until mitigated, even if there is nothing new to report ("investigating, no update yet").
- Use the `raise-support-ticket-summary` prompt to generate the initial ticket body.
- Tag `@platform-oncall` in the incident channel for Sev1/Sev2.

## Remediation guardrails
- Do not delete resources or redeploy production infrastructure without explicit sign-off from the incident commander.
- Prefer disabling a feature flag or routing traffic away from the affected region over destructive actions.
- All remediation steps must be logged in the incident thread before execution.

## Post-incident
- Every Sev1 and Sev2 requires an RCA within 5 business days. Use the `draft-rca` prompt.
- Every Sev3 requires a brief retro note in the incident ticket within 2 weeks.
- Action items from the RCA must be tracked in the team backlog with an owner and due date.
