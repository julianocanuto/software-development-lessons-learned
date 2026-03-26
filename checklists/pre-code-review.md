# Checklist: Pre-Code Review

Run this before submitting code for review (human or AI).

## Self-Review
- [ ] Read the diff top-to-bottom as if you're the reviewer
- [ ] Every function does one thing (single responsibility)
- [ ] No dead code, commented-out blocks, or debug statements left in
- [ ] No `TODO` or `FIXME` without a linked issue

## Security
- [ ] No secrets, tokens, or credentials in the diff
- [ ] User input is validated before use
- [ ] SQL queries use parameterized statements — no string concatenation
- [ ] Auth/authz checked on every new endpoint or route

## Error Handling
- [ ] All async calls are awaited or have `.catch()` — no fire-and-forget
- [ ] Errors are logged with context (not swallowed silently)
- [ ] External API calls have timeout and failure handling

## Testing
- [ ] New logic has corresponding unit or integration tests
- [ ] Edge cases covered: empty input, null/undefined, boundary values
- [ ] Tests don't make real network calls (mocked or contract-tested)

## Performance
- [ ] No N+1 queries introduced
- [ ] Large data sets are paginated, not fetched all-at-once
- [ ] No blocking operations on the main thread (Node.js) or request thread

## Documentation
- [ ] Public API or exported functions have clear signatures or docstrings
- [ ] Complex logic has a comment explaining *why*, not *what*

---

*Sourced from [lessons-learned](../README.md). Update when guidelines change.*
