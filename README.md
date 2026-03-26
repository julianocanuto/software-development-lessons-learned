# Software Development Lessons Learned

A living knowledge repository that captures, assesses, and distills recurring software development issues into actionable guidelines and skills.

## Purpose

Stop fixing the same bugs twice. Every issue caught in code review is captured here, assessed for frequency and severity, and eventually distilled into guidelines that prevent the problem from the first line of code in the next project.

## How It Works

```
Inbox (capture) → Lessons (assess) → Guidelines (synthesize) → Deploy (checklists + skills)
```

See [PROCESS.md](PROCESS.md) for the full operating procedure.

## Repository Structure

```
├── inbox/          Raw, unprocessed captures from code reviews and retrospectives
├── lessons/        One file per atomic lesson, organized by category
│   ├── security/
│   ├── architecture/
│   ├── testing/
│   ├── performance/
│   ├── data/
│   └── dx/         Developer experience and tooling
├── guidelines/     Distilled rules derived from clusters of lessons
├── checklists/     Actionable phase-specific checklists
├── skills/         Claude Code skill definitions
└── templates/      Reusable project starter files (CLAUDE.md, ESLint config, etc.)
```

## Versioning

Tags mark stable knowledge milestones:
- `v1.0` — First complete set of guidelines across all categories
- `v1.x` — New lessons or minor guideline additions
- `v2.0` — Significant restructuring or guideline revision

Projects pin to a version in their `CLAUDE.md`: `lessons-learned @ v1.0`

## Lesson ID Format

```
<CATEGORY>-<###>       e.g., ARCH-007, SEC-001, TEST-014
```

Guideline IDs append `-G`:
```
<CATEGORY>-G<##>       e.g., ARCH-G01, SEC-G02
```
