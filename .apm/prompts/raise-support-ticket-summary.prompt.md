---
description: Generate a structured Azure support ticket body from incident notes
---

Given the incident notes below, produce a support ticket summary suitable for raising
with Microsoft Azure Support or for an internal escalation.

Incident notes:
{{input}}

Output the following sections:

**Issue summary** (2–3 sentences, non-technical language)

**Environment**
- Subscription ID: [from notes or TBC]
- Region: [from notes or TBC]
- Affected services / resource types: [list]
- Severity (Sev1–Sev4): [from notes]

**Symptoms**
Bullet list of observed behaviour, error messages, and metrics.

**Timeline**
| Time (UTC) | Event |
|-----------|-------|
| ... | ... |

**What we have already tried**
Bullet list of remediation steps taken before raising the ticket.

**Diagnostic data collected**
List any logs, traces, resource health checks, or metrics already gathered
(and where they are stored if attachable).

**Business impact**
Describe the customer/revenue impact to help Azure Support prioritise correctly.

**Requested action**
State clearly what you need from support: root cause confirmation, emergency quota increase, escalation to engineering, etc.
