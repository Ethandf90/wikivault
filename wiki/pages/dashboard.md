---
title: Dashboard
type: analysis
tags: [dashboard, navigation]
sources: []
created: 2026-04-05
updated: 2026-04-05
status: active
---

# Dashboard

Welcome to your personal wiki. This page aggregates key views across the wiki using Dataview queries.

---

## Active Projects

```dataview
TABLE status, updated
FROM "wiki/pages"
WHERE type = "project" AND status = "active"
SORT updated DESC
```

## Recent Weekly Notes

```dataview
LIST
FROM "wiki/pages"
WHERE type = "weekly"
SORT created DESC
LIMIT 8
```

## Open TODOs

```dataview
TASK FROM "documents/todo"
WHERE !completed
```

## Recent Meetings

```dataview
TABLE title, created
FROM "wiki/pages"
WHERE type = "meeting"
SORT created DESC
LIMIT 10
```

## 1:1s

```dataview
TABLE updated
FROM "wiki/pages"
WHERE type = "1on1"
SORT updated DESC
```

## Recent Facts & Knowledge

```dataview
TABLE updated
FROM "wiki/pages"
WHERE type = "fact"
SORT updated DESC
LIMIT 10
```

---

## Quick Links
- [[todo|TODO List]] *(documents/todo.md)*
- [[lessons|Lessons Learned]] *(documents/lessons.md)*
- [[contacts|Contacts]] *(documents/contacts.md)*
