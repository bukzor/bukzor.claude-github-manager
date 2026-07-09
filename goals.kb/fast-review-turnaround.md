---
principle: principles.kb/reciprocity.md
priority: high
metrics:
  - name: review request age
    target: "< 3 days"
    source: lib/gh/review-requests
---

# Fast Review Turnaround

Respond to review requests within 3 days.

Response means: approve, request changes, or comment substantively. "I'll look
at this later" doesn't count.

## Edge Cases

- Large PRs: acknowledge receipt, give timeline
- Unfamiliar codebase: delegate or decline promptly
- Vacation: set GitHub status, let requests age gracefully

## Tradeoffs

Fast but shallow reviews harm more than they help. Take time needed for quality,
but don't let requests sit unacknowledged.
