# Phases 3-4: QA review of the PR

Goal: QA's half of the PR review. The engineer reviews design and code quality; QA checks that the PR
does what the ticket and test design say, is tested, and does not create risk the tests miss.
Output: `pr-review.md` with review threads ready to post.

## 1. Load

- The PR: title, description, linked ticket, every changed file (full diff, not a summary), commits,
  CI status and test results, existing review threads (do not repeat what is already raised).
- `analysis.md` and `test-design.md` for the ticket.
- The project's PR rules (title format, template, required checks).

Use the repo host's CLI or MCP tool (`gh pr view/diff`, `az repos pr`, GitLab `glab`). Check out the
branch locally only if you need to build or run tests; never push to someone else's branch.

## 2. Check

**Scope**
- Every requirement and acceptance criterion is implemented; nothing outside the ticket slipped in
  unannounced.
- Behavior matches the expected results in `test-design.md`. A mismatch is a finding, or a question if
  the design may be wrong.
- Flags, settings and permissions are honored in every changed path (including API endpoints, jobs and
  exports, not only the UI).

**Tests**
- Every Regression = Yes, Automatable = Yes case has a test in this PR or in a linked PR, with the right
  layer and tags.
- Tests assert the real expected result (not just "no exception"), do not mock the code under test, do
  not sleep, do not use real data or hardcoded secrets.
- Negative and failure paths have tests (validation, unauthorized, dependency down).
- CI actually ran the tests (not skipped by path filters or a condition) and they passed.

**Risk**
- Every caller of a changed method, contract, stored procedure, event or shared component: find them
  all with a full `git grep` (search APIs cap results). Unhandled callers are findings.
- Data: migrations are reversible or safe to re-run; existing records still work; no destructive
  default.
- Security: authorization checks on new endpoints; tenant isolation; no secrets, tokens or PII in code,
  config, logs, URLs or error messages; input validation; safe defaults.
- Errors: what the user sees when a dependency fails; no swallowed exceptions hiding failures.
- Observability: logs or metrics needed for support exist and do not leak data.
- Performance: new queries inside loops, missing paging, unbounded results, large payloads.
- Backward compatibility of API and message contracts; API docs (OpenAPI) updated with the change.
- Config: new settings exist for every environment, with safe defaults.

## 3. Write the threads

Verify every finding against the code before writing it (open the file, read the lines around it,
confirm the caller exists). Drop anything you cannot confirm.

One thread per finding:

- **Severity**: Blocker (wrong behavior, data or security risk, missing required test), Medium (likely
  bug or gap that should be fixed before merge), Minor (clarity, naming, small cleanup).
- **Where**: `file:line`.
- **What**: one or two sentences, the concrete scenario that goes wrong.
- **Suggestion**: the fix or the test to add, short.

Plus one summary comment: what was checked, counts by severity, and the verdict (Approve, Approve with
suggestions, Request changes).

## Gate G4

Show the threads and summary. Post only after the user approves, as inline comments on the exact lines.
Record thread ids in `pr-review.md`. On a later round, re-check each thread against the new commits and
mark it Fixed, Still open or Won't fix (with the author's reason).
