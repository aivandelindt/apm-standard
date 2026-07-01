---
name: incident-postmortem
description: >
  Activate when a user asks to write a postmortem, RCA, or "lessons learned" document,
  or after an incident is marked resolved and they need to capture what happened.
---

# Incident Postmortem

This skill produces a blameless postmortem document following the org standard.
Blameless means: focus on systems, processes, and conditions — not individuals.

## Input expected
Ask the user to provide (or paste):
- Incident title and severity
- Detection time and resolution time
- A rough timeline of events (bullet points are fine)
- Services / resource groups affected
- Any known contributing factors

If information is missing, produce placeholder text clearly marked `[TBC]` and note
what the on-call team should fill in.

## Output structure

### {Incident title} — Postmortem

**Severity:** Sev{N}
**Status:** Resolved
**Detected:** {datetime UTC}
**Mitigated:** {datetime UTC}
**Resolved:** {datetime UTC}
**Total duration:** {HH:MM}

---

#### Summary
One paragraph: what happened, who was affected, and how it was resolved. Write for a
non-technical stakeholder audience.

#### Impact
- Customer impact: {description or "none"}
- Services affected: {list}
- Error rate / availability during incident: {metric if known}
- Estimated revenue impact: {$ or "under investigation"}

#### Timeline
| Time (UTC) | Event |
|-----------|-------|
| HH:MM | Monitoring alert fired |
| HH:MM | On-call acknowledged |
| ... | ... |
| HH:MM | Root cause identified |
| HH:MM | Mitigation applied |
| HH:MM | Incident resolved |

#### Root Cause
Describe the proximate cause and any contributing conditions. Use "5 Whys" structure
if the cause is non-obvious.

#### Detection Gap
Why wasn't this caught before it reached production? (Missing test, alert threshold
too high, lack of canary deployment, etc.)

#### What went well
- ...

#### What could be improved
- ...

#### Action Items
| Action | Owner | Due date | Status |
|--------|-------|----------|--------|
| ... | @handle | YYYY-MM-DD | Open |

Track all action items in the team backlog. Sev1 actions are due within 2 weeks.
