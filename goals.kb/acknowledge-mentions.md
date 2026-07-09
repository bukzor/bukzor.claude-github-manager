---
principle: principles.kb/protect-through-action.md
priority: medium
metrics:
  - name: unacknowledged mention age
    target: "< 7 days"
    source: "lib/gh/notifications | filter reason=mention"
---

# Acknowledge Mentions

Respond to @mentions within 7 days.

Acknowledgment means: reply, react, or take requested action. Silence signals
disengagement.

## Triage

- Direct questions: answer or redirect
- FYI mentions: react to acknowledge
- Request for help: respond with timeline or decline
