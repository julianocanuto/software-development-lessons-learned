# Checklist: Pre-Deploy

Run before deploying to any shared environment (staging or production).

## Build & Tests
- [ ] All tests pass on CI
- [ ] Build succeeds from a clean state (no local-only dependencies)
- [ ] No linting or type errors

## Configuration
- [ ] All required environment variables are set in the target environment
- [ ] No `.env` file or local config deployed alongside the app
- [ ] Feature flags or environment-specific config reviewed

## Database / Data
- [ ] Migrations are backwards-compatible (old app version can run against new schema)
- [ ] Migrations tested on a copy of production data if schema change is large
- [ ] No irreversible data operations without a rollback plan

## Security
- [ ] Dependency audit clean (`npm audit`, `pip-audit`, etc.)
- [ ] No debug endpoints or admin routes exposed in production
- [ ] CORS, CSP, and auth headers configured for production

## Observability
- [ ] Error tracking active (Sentry, Datadog, etc.)
- [ ] Key operations emit logs with enough context to debug failures
- [ ] Health check endpoint returns correct status

## Rollback Plan
- [ ] Previous version deployable within 5 minutes
- [ ] Database rollback procedure documented if migration ran
- [ ] Team notified of deployment window

---

*Sourced from [lessons-learned](../README.md). Update when guidelines change.*
