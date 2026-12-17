# Triage rules: Regression candidate, Automatable, Layer

Every test case gets three decisions. Apply them exactly. When a case sits on the line, pick the answer
you can defend in one sentence and write that sentence in the case's Notes.

## Regression candidate?

**Yes** when at least one rule applies. Write the rule ids, for example `Yes (R1, R4)`.

| Rule | The case protects... | Examples |
|---|---|---|
| R1 Core journey | a flow real users run every day | log in, search, create and save the main record, checkout, the main dashboard |
| R2 Data or integration contract | data exchanged with another system or service | API request and response shape, field mapping, file import and export, message formats, partner integrations |
| R3 Gating and setup | behavior that depends on configuration | feature flags, settings, plan or license level, tenant configuration |
| R4 Security and tenancy | data protection | authentication, authorization by role, tenant isolation, secrets masked, no PII in URLs or logs |
| R5 Shared code, wide blast radius | code that other features depend on | shared components, base services, common grids, navigation, session handling |
| R6 Broke before | an area with a past defect or a known fragile spot | anything with a defect in its history, or a fix being verified now |

**No** with one reason, for example `No (one-off)`:

- `one-off`: proves something needed once, such as a data migration or a cleanup.
- `covered by <case id>`: a case that existed **before this ticket** already proves it. Reference it in
  the Regression scope instead of adding a duplicate. Two new cases of the same ticket that prove the
  same thing are merged, not cross-referenced.
- `exploratory`: an exploratory charter, not a repeatable check.
- `ticket-only`: matters for this ticket's acceptance but is low risk to break later.

## Automatable?

**Yes** when all four are true:

1. The expected result is deterministic and observable: DOM text or state, an API response, a stored
   value read back through the API, a return value at unit level, a file's content.
2. Something can drive it: a UI flow or API call on an environment that has (or will have) the change,
   or a unit or integration seam in code.
3. Its data can be created or reused repeatably and safely, and cleaned up through the UI or API.
4. Automating it costs less than running it by hand over the coming releases.

A missing environment is **not** a reason for No. If the behavior will be testable once deployed, the
answer is Yes and "Runs first on" is `pending env`.

**No** needs exactly one reason code, written `No: <code>`:

| Code | Meaning |
|---|---|
| `visual` | needs a person's judgment: layout, spacing, look and feel, whether text is clear for its reader. Presence or absence of text or an element is a DOM check, not `visual`. |
| `third-party` | needs driving another company's site, login or device. Our side of the link (URL, parameters, target) can still be its own automatable case. |
| `data` | needs data nobody can create or reset reliably |
| `shared-config` | needs changing shared configuration with no safe restore in the same test |
| `infra` | needs an outage, timeout or slow response that cannot be produced on a shared environment, AND no unit or integration seam exists. Look for the seam first (dependency injection, an interface, a fake server in integration tests): with one, the case is Yes at `unit` or `integration`. |
| `one-off` | will be checked once; the automation would never run again |
| `exploratory` | an exploratory charter |

## Layer

Pick the lowest layer that proves the requirement.

| Layer | Use for |
|---|---|
| `unit` | rules, mapping, validation, calculations, gating logic, failure and timeout handling inside a service |
| `integration` | the code against a real database, queue or file system, or a service against a fake dependency |
| `api` | contract, status codes, validation, authorization, through the real deployed API |
| `e2e` | what a user sees or does in the browser or app, on a real environment |
| `manual` | every `Automatable = No` case |

**What e2e cannot do.** A UI test drives the real deployed app. It cannot make the server's own
dependencies fail, time out or return bad data: those calls happen on the server, and a browser-level
mock (`page.route`, `cy.intercept`) skips the code under test. So server-side failure, timeout, bad
response and gating-logic cases go to `unit` or `integration`. Prove the user-visible half on the
healthy path instead (for example the "nothing found" state that a record without data also shows).
Mocking in the browser is fine only when the code under test is the front end itself, and the case
says so.

## Runs first on

Only for `Automatable = Yes`:

| Value | When |
|---|---|
| `<first env>` (for example `Dev`) | e2e or api, and that environment has the change and the data |
| `pending env` | e2e or api, while the environment lacks the change, the data or access |
| `build` | unit and integration: they run in the local build and CI |

Manual cases have `n/a`. Never name staging or production as the first run.

## Where each case goes

| Regression | Automatable | Goes to |
|---|---|---|
| Yes | Yes, e2e or api | Phase 2 automation: full test code, tagged as regression once it passes twice |
| Yes | Yes, unit or integration | Dev agent loop for the ticket, marked as regression in the project's way (trait, tag, category) |
| Yes | No | Manual regression checklist, rerun every release |
| No | Yes | Dev agent loop for this ticket, no regression tag |
| No | No | Phase 6 manual testing, run once |

## Rank (Regression scope only)

- **High**: R1, R3 or R4 on a high priority ticket or a High priority case, or any R6.
- **Medium**: other R1 to R5 cases.
- **Low**: the rule applies only weakly; say why.

## Split target

Aim for 60 to 70% `Automatable = Yes` (any layer) across the ticket's cases. Outside that range,
re-check the borderline cases once, then report the real split with a one-line reason. Never flip a
case only to hit the number. Server-heavy changes often land above 70% because unit tests cover the
failure paths; UI look-and-feel changes often land below.
