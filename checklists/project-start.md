# Checklist: Project Start

Run this before writing the first line of application code.

## Repository Setup
- [ ] `.gitignore` includes `.env`, `*.local`, secrets, OS files, and build artifacts
- [ ] `README.md` created with purpose, setup instructions, and architecture overview
- [ ] `CLAUDE.md` copied from `templates/CLAUDE.md` and populated with current guidelines

## Security Baseline
- [ ] No secrets hardcoded — all config loaded from environment variables
- [ ] `.env.example` committed; `.env` gitignored
- [ ] Dependency audit run (`npm audit`, `pip-audit`, etc.) on initial install

## Code Quality Baseline
- [ ] Linter configured and passing (`eslint`, `ruff`, `golangci-lint`, etc.)
- [ ] Formatter configured (`prettier`, `black`, `gofmt`, etc.)
- [ ] Pre-commit hooks set up (lint + format on commit)
- [ ] Editor config (`.editorconfig`) committed

## Architecture Decisions
- [ ] Directory structure defined and documented
- [ ] Naming conventions documented in `CLAUDE.md` or `README.md`
- [ ] Error handling strategy decided (exceptions vs. result types, logging format)

## Testing Baseline
- [ ] Test runner configured with at least one passing smoke test
- [ ] Test coverage reporting enabled
- [ ] CI pipeline runs tests on every push

## Dependency Management
- [ ] Package manager lockfile committed
- [ ] Dependency update strategy documented (manual review, Renovate, Dependabot)

---

*Sourced from [lessons-learned](../README.md). Update this checklist when guidelines change.*
