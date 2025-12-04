--- # workaround: anthropics/claude-code#13003
depends:
  - skills/llm.d
---

# GitHub Manager

Tools and knowledge for managing bukzor's GitHub presence.

## Architecture

```
principles.d/           # why (stable, abstract)
    ↓ informs
goals.d/                # what (concrete, measurable)
    ↓ achieved via
maintenance-actions.d/  # how (procedures)
    ↓ operates on
github.d/               # data (live + curated)
    ↑ populated by
lib/gh/                 # scripts (fetch tools)
```

## Quick Start

```bash
# See current state
lib/gh/notifications
lib/gh/my-prs
lib/gh/review-requests

# Run triage
# → maintenance-actions.d/triage-notifications.md
# → maintenance-actions.d/triage-review-requests.md
```

## Navigation

Browse `principles.d/` for the "why". Each goal in `goals.d/` links to its
principle. Each action in `maintenance-actions.d/` links to its goal.
