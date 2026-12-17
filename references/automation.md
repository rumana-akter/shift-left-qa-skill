# Phase 2: Regression automation

Goal: real, complete automated tests for every case marked Regression = Yes and Automatable = Yes at
the e2e or api layer, written in the project's own framework and style. Unit and integration regression
cases are listed for the Dev agent loop (or written here too if the user asks and the project allows it).
Output: code in the repo (uncommitted) and `automation-log.md`.

## Rules

- **Always write the full test**: real steps, real actions, real assertions. Never an empty skeleton or
  a `// TODO: implement` body. A missing environment delays the run, never the coding.
- **Follow the project.** Read its CLAUDE.md, test README, lint and style rules, and one or two existing
  tests in the same area as the pattern. Reuse its page objects, API clients, fixtures, helpers, data
  builders, logger and tags. Respect banned packages and libraries the project or organization lists.
- **Shared helpers and page objects**: add new methods; never change an existing method's signature or
  behavior that other tests rely on.
- **No browser mocks of server data** for e2e cases (see `triage-rules.md`). No direct database writes.
- **No fixed sleeps** (`waitForTimeout`, `Thread.Sleep`, `time.sleep`) and no "network idle" waits:
  wait for an element state or a specific response.
- **No hardcoded URLs, credentials or customer data.** Environment URLs and logins come from `.env` or
  the project's config by key name.
- **Never weaken an assertion** to get a pass. The expected result comes from `test-design.md`.
- **Data**: create what the test needs through the UI or API, reuse it on the next run or clean it up
  through the UI or API. Tests sharing created data run in serial mode.
- **Commit, push and PR only after gate G3.**

## 1. Route the cases

Show one table:

`TC # | Regression | Automatable | Layer | Action | Can run now?`

Action is one of: `build`, `already automated: <file>`, `update existing: <file>` (expected result
changed), `back to design: <reason>` (cannot be proven at this layer), `Dev loop` (unit or integration),
`manual regression checklist`, `manual`. Never drop a case silently.

"Can run now?" is Yes only when all hold: the framework can target the first environment, the `.env`
keys it needs exist (check names, never values), and the environment has the change (see the deploy
check in `testing.md`). Otherwise `code now, run later (<what is missing>)`.

## 2. Detect the framework and workspace

From the profile, or detect: Playwright, Cypress, Selenium, WebdriverIO, a .NET or Java UI framework,
REST clients (Playwright request, RestAssured, supertest, HttpClient, requests), unit frameworks
(xUnit, NUnit, MSTest, JUnit, pytest, Jest, Vitest). Install what is missing to typecheck and run
(`npm ci`, browsers, `dotnet restore`) and say what you installed.

## 3. Find each locator or endpoint

UI elements, in this order:

1. **Existing** locator files and page objects: reuse.
2. **The live page** on the first environment, when the case can run now: drive the app with the
   browser tool available in this session and read the real element.
3. **The source** (views, components, templates) when it cannot run yet: take the selector from the
   code and mark it `// From source <file>: verify on <env>`.

Choose by the project's selector priority (usually test id, role and accessible name, label, id, then
text, then CSS). Never guess a selector that is in none of the three places: write
`// TODO: element not found in source, find it on <env>` in that step, keep the test skipped, and report
it.

API cases: take routes, payloads and response shapes from the API spec (OpenAPI) or the controller
code. Assert status code, the key fields and the error shape. Authorization cases use a real low-rights
login, not a stripped header.

## 4. Write the code

- Locators, page methods, API client methods and constants go where the project keeps them.
- Each test: title `<case id> - <case title>`; one step block per design step (where the framework has
  steps) with the design's step and expected result as a comment; one assertion per expected result
  with a message saying what should be true.
- A header comment: case ids, path to `test-design.md`, what it covers, whether it creates data, the run
  command.
- **Until it has passed twice on the first environment**, the test is skipped in the framework's way
  (`test.fixme`, `it.skip`, `[Fact(Skip=...)]`, `@pytest.mark.skip`) with a `Pending <env> verification:
  <reason>` comment, and it does NOT carry the regression tag. Keep the area tag.

## 5. Verify

Always:

1. Typecheck or build with 0 errors (`npx tsc --noEmit`, `dotnet build`, `mvn -q compile`).
2. List the tests to prove they load with the right titles (`npx playwright test --list`, `--collect-only`,
   `dotnet test --list-tests`).
3. Re-read the new code against the Rules: full bodies, no sleeps, no hardcoded secrets, source markers
   on every locator not seen live.

For cases that can run now, on the first environment only:

4. Run each changed file, headed for UI when the user is watching.
5. Run the new cases twice in a row (`--repeat-each=2` or two runs). Both must pass.
6. If you changed a shared helper or page object, run every test that uses it.
7. On a failure, read the screenshot, trace and log first, then classify:
   - **Test problem** (locator, wait, data): fix it. A "from source" locator the page disproves is
     replaced with the real one.
   - **Environment problem** (login down, gateway error, blocked request, empty environment): do not
     change code. Retry once; if it persists, keep the test skipped with the reason.
   - **Product defect**: reproduce once by hand. Keep the correct assertion, skip the test with
     `// Blocked by defect: <one line>`, and draft a bug (`bugs.md`).
   - Stop after 3 fix attempts on one case and report what you saw.
8. **Switch on** each case that passed twice: un-skip it, add the regression tag from the profile,
   remove its pending comment and the source markers the run confirmed.

## 6. Record

`automation-log.md`: one row per case with file, status (`automated (passed x2)`,
`coded, pending <env> verification (<reason>)`, `blocked: <defect>`, `already automated`, routed to
`<where>`), plus the typecheck, list and run results with counts. Update the Automation status column
in `test-design.md` to match.

## Gate G3

Show `git status` and `git diff --stat` (only test code, page objects, helpers, constants and the QA
docs should change; never `.env`, reports or test output). Ask before committing. With a go-ahead,
follow the project's branch, commit message and PR rules. Default: ticket work goes on the ticket's
feature branch so the PR carries code and tests together; regression-only work gets its own branch from
the default branch and a PR to the default branch. Open PRs as drafts unless the project says otherwise.
