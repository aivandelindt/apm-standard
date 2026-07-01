---
description: Generate a root-cause-analysis document from an incident summary
---

Given the incident notes below, produce an RCA with the following sections.
Write in a blameless tone — focus on systems and processes, not individuals.

Incident notes:
{{input}}

Sections to produce:

**Summary**
One paragraph suitable for a non-technical audience.

**Timeline**
| Time (UTC) | Event |
|-----------|-------|
| ... | ... |

**Root Cause**
Use a "5 Whys" structure where the cause is non-obvious. Identify both the
proximate cause (the immediate trigger) and contributing conditions (system
design, process gaps, tooling limitations).

**Impact**
- Services affected:
- Customer impact:
- Duration:
- Estimated scope (requests/users affected):

**Detection Gap**
Why wasn't this caught before it reached production or before customers were affected?

**What went well**
Bullet list of things that helped limit impact or speed up resolution.

**What could be improved**
Bullet list of gaps in detection, response, or prevention.

**Action Items**
| Action | Owner | Due date |
|--------|-------|----------|
| ... | @handle | YYYY-MM-DD |

All Sev1 action items are due within 2 weeks. Sev2 within 4 weeks.
Link action items to backlog tickets once created.
