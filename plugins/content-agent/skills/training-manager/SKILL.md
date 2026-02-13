---
name: training-manager
description: Add winning content to training, sync winners from Notion, and analyze what patterns perform best. Say "Add this to training", "Sync my training", or "Analyze my training".
---

# Training Manager

> **How to run:** "Add this to training", "Sync my training", "Analyze my training"

Your agent learns from your best-performing content. This skill manages that learning loop.

---

## Commands

### Add to Training
**Trigger:** "Add this to training" or "Save this as a winner"

1. Accept content (pasted text, file path, or most recent generation)
2. Detect platform (LinkedIn, Twitter, Email, etc.)
3. Extract patterns: hook type, structure, CTA style, tone
4. Save to `training/examples/{platform}/user-{slug}.md` with frontmatter:

```yaml
---
title: "Post title or first line"
platform: linkedin
tags: [hook-type, structure-type]
source: user
date_added: YYYY-MM-DD
engagement: (if known)
---
```

5. Update `training/examples/_index.md` with new count

### Sync from Notion
**Trigger:** "Sync my training" or "Pull winners from Notion"

**Path 1 — Notion MCP available (Cowork):**
1. Search Notion Content database for pages where "Add to Training" = checked
2. For each winner: extract content, detect platform, save to training/examples/

**Path 2 — Script fallback:**
```bash
node scripts/sync-training.js
```

### Analyze Training
**Trigger:** "Analyze my training" or "Show me what's working"

1. Glob all files in `training/examples/`
2. Count by platform, hook type, structure
3. Identify top-performing patterns
4. Report:

```markdown
# Training Analysis

## By Platform
| Platform | Examples | Top Hook Type |
|----------|----------|---------------|

## Top Patterns
- Most common hook: [type]
- Most common structure: [type]
- Engagement sweet spot: [pattern]

## Recommendations
- You need more [platform] examples
- Your [hook type] consistently outperforms
- Consider training on [gap]
```
