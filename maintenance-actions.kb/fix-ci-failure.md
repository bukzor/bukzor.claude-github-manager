---
goal: goals.kb/ci-stays-green.md
frequency: as-needed
duration: "varies"
---

# Fix CI Failure

Response procedure for CI failures on owned repos.

## Procedure

1. Identify failure from notifications or `lib/gh/notifications | grep ci_activity`
2. Determine failure type:

### Flaky Test
- Re-run to confirm flakiness
- Fix flakiness or skip with issue reference
- Don't let flaky tests block main for > 24h

### Legitimate Failure
- Revert breaking commit if quick
- Otherwise fix forward
- Don't let main stay red > 48h

### Infrastructure/External
- Document in issue
- Add retry logic or skip if appropriate
- Monitor for resolution

## Current Known Issues

- bukzor/template.python-project: workflow failures since 2025-11-05
