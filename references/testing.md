# Phases 5-6: Deploy check and testing

Goal: test the change on a real environment with every kind of testing it calls for, with evidence for
every result. Output: `test-log.md` and `evidence/`.

## Phase 5: Deploy check (before any test)

Never test an environment that may not have the change. Prove it:

1. Find what should be there: merge commit or PR number, version or build number, deploy pipeline run.
2. Prove what IS there, in at least one way:
   - a version or health endpoint showing the build or commit;
   - the deploy pipeline run for that environment, finished, for a build that includes the merge
     (deploys can run out of order: a later run of an older build overwrites a newer one);
   - the served code contains the change: fetch the served JS, CSS or HTML and search for a string the
     PR added; or call the changed endpoint and see the new behavior or field;
   - feature flags needed for the change are in the state the test needs.
3. Record the environment, URL key, build, how you proved it, and the flag states in `test-log.md`.

If the change is not there: every case is `Blocked (not deployed)`, say what is missing, and stop.
Do not report failures against an old build.

## Phase 6: Testing

### Order of a round

1. **Smoke**: log in, open the touched screens or call the touched endpoints. If smoke fails on the
   environment, stop: environment problem, not a product result.
2. **Automated runs**: the ticket's automated cases, then the regression suite for the touched area
   (the profile's regression command or tag). Note pass, fail, flaky (passed on rerun) with counts.
3. **Manual cases** from `test-design.md` (Automatable = No, plus automated cases still pending).
4. **Exploratory**: time-boxed charters (below).
5. **Non-functional checks** the change calls for (table below).

Run the browser or API calls yourself with the tools available in the session (a browser automation
tool, the project's test runner, `curl` or an API client). Log in with `.env` credentials by key name.
Each round is numbered: Round 1, then Round 2 after fixes, and so on.

### Which kinds of testing to run

Pick by the change type and risks in `analysis.md`. Run every row whose trigger applies; record skipped
rows with the reason in one line.

| Kind | Trigger | What to do |
|---|---|---|
| Functional | always | every design case, positive, negative, edge |
| Regression | always | automated suite for the area + manual regression checklist + existing cases the change could break |
| API / contract | endpoints, payloads, integrations changed | status codes, required and optional fields, validation errors and their shape, auth (no token, wrong role, other tenant), compare with the OpenAPI or contract doc, idempotency of retries |
| UI and responsive | any screen changed | the profile's viewport list (default 1920x1080, 1366x768, 1280x720, 768x1024, 390x844), browser zoom 125-150%, long text, empty and loading states, nothing clipped, overlapping or off-screen |
| Cross-browser | UI changed and the profile lists browsers | the main cases on each listed browser |
| Accessibility | UI changed | keyboard only (tab order, focus visible, Enter and Escape), labels and roles, contrast; run an automated scan (axe-core) when available |
| Security | input, auth, data exposure or new endpoints | lower-rights user, other tenant's ids, direct URL access, secrets or PII in URLs, logs, responses, error messages, HTML source; input with script and SQL characters is shown as text |
| Performance | lists, searches, jobs, heavy pages, or numbers in the ticket | time the action (several samples, report median and max) on the environment, compare with the number in the ticket or a baseline from before the change; check APM or logs for slow queries if the profile has a monitoring tool |
| Data and migration | schema, migration, import or stored data changed | old records still open and save, new fields default correctly, the migration is safe to rerun |
| Jobs and async | background jobs, queues, schedules | trigger or wait for a run; check the effect (records, files, messages), not only the "Succeeded" status; check retries and failures in logs |
| Integration | another system sends or receives data | both directions; what the user sees when the other side is down (on an environment where that is safe) |
| Config and flags | flags or settings gate the change | flag off: old behavior intact; flag on: new behavior; settings changed for a test are restored |
| Observability | new errors, logs, metrics or alerts | the expected log lines and metrics appear and carry no secrets or PII |
| Compatibility | API, mobile or client versions | older clients and stored data still work |
| Localization | text, dates, numbers, currency | locale formats, translated text fits |

### Exploratory charters

Write 2 to 4 charters from the risks: "Explore <area> with <resources> to discover <risk>". Time-box each
(15 to 30 minutes). Heuristics to use: boundaries, empty, many, very long, special characters, double
click, back and refresh, two tabs, session timeout, slow network, permissions switched mid-flow,
interrupted saves, sorting and paging together, copy and paste, time zone and midnight. Log what you
tried and what you saw, not only defects.

### Evidence

For every executed case:

- result: Pass, Fail, Blocked (reason), Not run (reason)
- screenshots of the key state for Pass on UI cases, and of every Fail
  (`evidence/<case id>-<short>.png`); full page or element crops, PII blurred
- for failures: console log, network log or HAR (without auth headers or cookies), API request and
  response bodies (secrets removed), timestamps with time zone, the environment and build
- for performance: the raw samples

### Classify every problem

| What you see | Result | Action |
|---|---|---|
| App does not match an expected result | Fail | Reproduce once more, then `bugs.md` |
| A visible UI defect, even if a cache or deploy lag may explain it | Fail | `bugs.md`; note the likely cause in the bug, do not downgrade it |
| Environment down, login broken, gateway error, missing test data, no access | Blocked | Retry once; if it persists, record it and say who can unblock it |
| The expected result itself looks wrong or the ticket is unclear | Question | Raise it; do not mark Pass or Fail until answered |
| Automated test failed but manual run passes | Test problem or flaky | Rerun; fix the test in phase 2 terms; note it |

### Cleanup

Delete or close what the tests created, through the UI or API. Restore every setting and flag you
changed. Record anything you could not clean up and leave it in the final comment's "not verified"
or a note to the user.

### Round summary in `test-log.md`

Counts by result, per kind of testing; the failed and blocked cases with one line each; bugs drafted;
what is still owed (cases blocked on an environment, a later environment such as staging after release).
