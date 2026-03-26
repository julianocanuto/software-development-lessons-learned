# Skill: Code Review

## Trigger

Use this skill when asked to review code in any project that references lessons-learned.

## Instructions

When reviewing code, apply the following steps in order:

### 1. Load Active Guidelines

Before reviewing, read all files in `guidelines/` in this repository (or the version pinned in the project's `CLAUDE.md`). These are the standing rules — every violation must be flagged.

### 2. Run the Pre-Code-Review Checklist

Work through `checklists/pre-code-review.md` systematically. For each item, note pass, fail, or not-applicable.

### 3. Report Format

Structure your review output as follows:

```
## Code Review

### Critical Issues  (must fix before merge)
- [GUIDELINE-ID or checklist item] File:line — Description of issue + recommended fix

### Warnings  (should fix, won't block merge)
- ...

### Suggestions  (optional improvements)
- ...

### Checklist
- [x] No secrets in diff
- [x] Async calls awaited
- [ ] Tests cover edge cases  ← explain why this failed
- ...

### Lessons Learned Candidates
Issues seen here that don't yet have a lesson file and should be captured:
- ...
```

### 4. Flag Lesson Candidates

If you see a recurring issue that does NOT yet have a lesson ID, list it under "Lessons Learned Candidates" so the developer can add it to `inbox/`.

### 5. Severity Definitions

| Severity | Meaning |
|----------|---------|
| Critical | Security vulnerability, data loss, or broken core functionality |
| High | Likely to cause production bugs or significant technical debt |
| Medium | Degrades reliability, performance, or maintainability |
| Low | Style, minor improvement, or nice-to-have |
