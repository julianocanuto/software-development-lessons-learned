---
id: CAT-000
title: Short, descriptive title of the problem
category: architecture | security | testing | performance | data | dx
severity: low | medium | high | critical
frequency: low | medium | high
status: active | guideline-ready | superseded | archived
tags: [tag1, tag2]
guideline: CAT-G00           # fill in when promoted to guideline-ready
first_seen: YYYY-MM-DD
last_seen: YYYY-MM-DD
occurrences: 1
projects: [project-name]
---

## Problem

One or two sentences describing what goes wrong and where. Be specific — include the layer (service, UI, DB, infra), language, or framework if relevant.

## Root Cause

Why does this happen? What misconception, missing knowledge, or missing tooling leads to this mistake?

## Example

```language
// BAD — what the wrong code looks like
bad_example_here();

// GOOD — what the correct code looks like
good_example_here();
```

## Solution

Step-by-step fix for when this is already in a codebase.

## Prevention

How to prevent this from the start of a project:
- Lint rule / static analysis tool
- Configuration change
- Template or boilerplate to include
- Checklist item to add

## References

- [Link to relevant doc, RFC, PR, or external resource]
- Source lesson(s) if this supersedes another: CAT-000
