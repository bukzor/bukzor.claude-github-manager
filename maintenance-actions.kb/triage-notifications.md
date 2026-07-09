---
goal: goals.kb/filtered-notifications.md
frequency: daily
duration: "5-10 min"
---

# Triage Notifications

Daily processing of GitHub notifications.

## Procedure

1. Run `lib/gh/notifications`
2. Process by priority:

### High Priority (act immediately)
- `review_requested` → triage-review-requests.md
- `mention` → respond or acknowledge
- `author` on important repos → check status

### Medium Priority (batch process)
- `author` on less important repos
- `comment` on threads you're in

### Low Priority (bulk dismiss)
- `ci_activity` → glance, dismiss unless failure on owned repo
- `subscribed` → evaluate if subscription is valuable

3. Mark processed notifications as read
4. If noise ratio high, run configure-notification-settings.md
