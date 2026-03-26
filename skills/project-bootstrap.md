# Skill: Project Bootstrap

## Trigger

Use this skill when starting a new software project.

## Instructions

### 1. Load Current Guidelines

Read all files in `guidelines/` and `checklists/project-start.md` from the lessons-learned repository at the version specified by the user (or latest if unspecified).

### 2. Generate Project Artifacts

Based on the user's project description (language, framework, purpose), generate:

**a. `CLAUDE.md`** — Populate using `templates/CLAUDE.md`, filling in all relevant guidelines from the current guideline files. Include only guidelines that apply to the project's tech stack and domain.

**b. `.gitignore`** — Comprehensive for the project's language and toolchain. Always include: `.env`, `*.local`, secrets patterns.

**c. Linter configuration** — Language-appropriate baseline config that enforces guideline-mandated rules (e.g., `no-floating-promises` for TypeScript, `bandit` for Python security checks).

**d. Pre-commit hook config** — `.pre-commit-config.yaml` or equivalent, running lint and format on every commit.

**e. CI pipeline stub** — Minimal CI config (GitHub Actions or similar) that runs tests and lint on every push.

### 3. Walk Through Project-Start Checklist

After generating artifacts, run through `checklists/project-start.md` with the user, confirming each item is addressed.

### 4. Document What Was Applied

At the end, output a summary:

```
## Bootstrap Summary

lessons-learned version applied: v1.x
Guidelines applied: ARCH-G01, SEC-G01, SEC-G02, TEST-G01, ...
Guidelines skipped (not applicable): [list with reason]
```

This summary should be pasted into the project's `CLAUDE.md` under a `## Bootstrap` section.
