---
goal: goals.kb/fast-review-turnaround.md
frequency: daily
duration: "5-15 min"
---

# Triage Review Requests

Daily check for pending review requests.

## Procedure

1. Run `lib/gh/review-requests`
2. For each request older than 1 day:
   - If familiar with codebase: review now or schedule
   - If unfamiliar: delegate or decline with explanation
   - If large PR: acknowledge, give timeline
3. Mark notifications as read

## Decision Tree

```
Is this in my area of expertise?
├─ Yes → Can I review in < 30 min?
│        ├─ Yes → Review now
│        └─ No  → Schedule, acknowledge in PR
└─ No  → Is there a better reviewer?
         ├─ Yes → Suggest them, remove self
         └─ No  → Do best effort review, note limitations
```
