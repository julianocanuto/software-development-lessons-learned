# Process: Lessons Learned Operating Procedure

This document defines exactly how to run the lessons learned system — from raw capture to deployed skill.

---

## Stage 1 — Collect (Daily, ~30 seconds per item)

**Trigger:** You receive AI code review feedback, notice a repeated fix, or finish a debugging session.

**Rule:** Capture immediately. Do not organize. Do not judge. Just get it out of your head and into `inbox/`.

### How to capture

Create a file in `inbox/` named `YYYY-MM-DD_<project-or-context>.md`.

Use the capture template at `templates/inbox-capture.md`:

```markdown
**Source:** [AI review / PR / debugging session / retrospective]
**Project:** [project name]
**Raw feedback or observation:**
> paste or summarize here

**My note:** [optional — e.g., "third time this month", "easy to miss", "need a lint rule"]
```

Multiple captures from the same session can go in the same file.

**The one rule:** inbox entries must be fast to write. If it takes more than 2 minutes, you're over-thinking it.

---

## Stage 2 — Assess (Weekly, ~30 minutes)

**Trigger:** Every week (e.g., Friday afternoon), process everything in `inbox/`.

**Goal:** Promote each raw capture into a structured lesson file, or merge it into an existing one.

### For each inbox item, ask:

1. **Is this a duplicate?**
   - Yes → open the existing lesson file, increment `occurrences`, update `last_seen`, add the project name to `projects`
   - No → create a new lesson file

2. **Assign metadata:**
   - `frequency: low | medium | high` — how often does this come up?
   - `severity: low | medium | high | critical` — what's the impact when it happens?
   - `status: active` — it's been seen but not yet a guideline

3. **Write the lesson file** in `lessons/<category>/` using the template at `templates/lesson.md`

4. **Delete** the processed inbox file (or move to `inbox/processed/` if you want an audit trail)

### Lesson file naming

```
<ID>_<short-slug>.md    e.g., ARCH-007_async-error-propagation.md
```

### ID assignment

Check the highest existing ID in the category folder and increment. IDs are never reused.

---

## Stage 3 — Synthesize (Monthly, ~1 hour)

**Trigger:** Once per month, or when you notice 3+ lessons in a category share a root theme.

**Goal:** Distill lessons into durable, prescriptive guidelines.

### How to synthesize

1. Open `lessons/<category>/` and look for clusters — lessons with the same root cause or solution pattern
2. Write (or update) a guideline in `guidelines/<category>.md` using the template at `templates/guideline.md`
3. Update each source lesson's `status` to `guideline-ready` and add a `guideline` field pointing to the guideline ID
4. Update checklists in `checklists/` if the guideline has a project-start or review implication

### When is a guideline ready?

A guideline is ready when you can state it as a single, unambiguous rule that:
- Can be checked (manually or automatically)
- Has a clear prevention mechanism
- Is backed by at least 2 lessons (ideally 3+)

---

## Stage 4 — Deploy (Per Project Start)

**Trigger:** You start a new project.

**Goal:** Load current knowledge into the project before writing the first line of code.

### Steps

1. **Check the latest tag** on this repo — use the most recent stable version
2. **Copy `templates/CLAUDE.md`** into your new project root and populate it with relevant guidelines
3. **Run through `checklists/project-start.md`** before your first commit
4. **Reference the version** in your project's `CLAUDE.md`: `lessons-learned @ v1.x`

### Updating a running project

When this repo gets a new minor version (`v1.x`), scan the new guidelines and decide if any apply to in-flight projects.

---

## Maintenance Rules

| Action | Frequency |
|--------|-----------|
| Capture to inbox | Immediately after code review / retrospective |
| Process inbox | Weekly |
| Synthesize guidelines | Monthly |
| Tag a new version | When guidelines are added or changed |
| Audit lesson statuses | Quarterly |
| Archive stale lessons | Quarterly (move to `lessons/archived/` if no longer relevant) |

---

## Lesson Status Lifecycle

```
[inbox] → active → guideline-ready → archived
                                   ↘ superseded (replaced by a newer lesson)
```

---

## Quality Bar

Think of each lesson as a micro research finding:

- **Reproducible:** The problem can be clearly described and demonstrated
- **Attributed:** Linked to real projects and occurrences
- **Actionable:** Has a concrete solution or prevention mechanism
- **Falsifiable:** You could write a test or lint rule that catches it

If a lesson can't meet all four, keep it in `active` status until it can.
