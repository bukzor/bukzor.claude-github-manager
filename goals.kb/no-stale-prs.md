---
principle: principles.kb/momentum.md
priority: high
metrics:
  - name: PR age
    target: "< 30 days without activity"
    source: lib/gh/my-prs
  - name: stale PR count
    target: "0"
    source: "lib/gh/my-prs | filter age > 30d"
---

# No Stale PRs

Every open PR should have activity within 30 days, or be closed.

Activity means: commits, rebases, review responses, or pinging reviewers.

## Actions for Stale PRs

1. Rebase if behind main
2. Address outstanding feedback
3. Ping reviewers if waiting
4. Close with explanation if abandoned

## Exceptions

- Waiting on upstream dependency: document in PR, set reminder
- Intentionally parked: close and reopen when ready
