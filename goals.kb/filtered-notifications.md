---
principle: principles.kb/signal-over-noise.md
priority: low
metrics:
  - name: notification volume
    target: "< 20 unread at any time"
    source: lib/gh/notifications
  - name: noise ratio
    target: "< 30% ci_activity or subscribed"
    source: "lib/gh/notifications | group by reason"
---

# Filtered Notifications

Keep notification volume manageable by filtering noise.

## High Signal (keep)

- review_requested
- mention
- author (on important repos)

## Low Signal (filter aggressively)

- ci_activity (configure per-repo)
- subscribed (unsubscribe liberally)
- team_mention (evaluate team membership)

## Actions

- Unsubscribe from noisy repos
- Configure notification settings per-repo
- Use GitHub's custom routing rules
