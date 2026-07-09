---
principle: principles.kb/protect-through-action.md
priority: medium
metrics:
  - name: failing CI on owned repos
    target: "0 failures on main branch"
    source: "lib/gh/notifications | filter reason=ci_activity"
---

# CI Stays Green

Main branch CI should pass on all owned repositories.

## Response to Failures

1. Investigate same day
2. Fix, revert, or disable flaky test
3. Don't let failures persist > 48 hours

## Known Issue

bukzor/template.python-project has failing workflows (as of 2025-11-05).
