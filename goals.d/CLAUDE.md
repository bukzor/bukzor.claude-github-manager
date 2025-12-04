# Maintaining goals.d/

Each file requires frontmatter:
```yaml
---
principle: principles.d/xxx.md
priority: high | medium | low
metrics:
  - name: "metric name"
    target: "threshold"
    source: "measurement method"
---
```

Body: success criteria, edge cases, tradeoffs.
