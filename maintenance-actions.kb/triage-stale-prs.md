---
goal: goals.kb/no-stale-prs.md
frequency: weekly
duration: "15-30 min"
---

# Triage Stale PRs

Weekly review of open PRs for staleness.

## Procedure

1. Run `lib/gh/my-prs`
2. Sort by updatedAt ascending (oldest first)
3. For each PR older than 14 days:
   - Check PR status (waiting on review? blocked? abandoned?)
   - Take appropriate action (see below)

## Actions by Status

**Waiting on review:**
- Ping reviewers
- If no response after 2 pings, find alternate reviewers
- Consider: is this repo responsive? Worth the effort?

**Has feedback:**
- Address feedback or explain why not
- If feedback is stale/outdated, note and request re-review

**Blocked on external:**
- Document blocker in PR description
- Set calendar reminder
- Consider closing with "will reopen when X"

**Abandoned:**
- Close with explanation
- PRs can be reopened; zombie PRs cannot
