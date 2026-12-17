# Phase 1a: Requirement analysis

Goal: understand exactly what the ticket asks, what it can break, and what is still unknown, before
any test case is written. Output: `analysis.md` (template in `templates.md`).

## 1. Gather

Read, in this order, and note the source of every fact:

1. The ticket: title, description, acceptance criteria, priority, labels, fix version, comments
   (decisions are often only in comments), linked and parent tickets, attachments, designs.
2. Linked specs or docs (Confluence, Notion, a `spec.md` in the repo, an API spec such as OpenAPI).
3. Linked PRs, branches and commits. If none are linked, search: `git log --all --oneline --grep "<TICKET>"`
   and the repo host's PR search for the key.
4. The code behind the touched area: enough to describe today's behavior, find every caller of what
   changes (a full `git grep`, not a capped search API), and spot shared code with a wide blast radius.
5. Existing tests for the area: unit, integration, e2e, manual suites. List them with ids and titles.
6. Past defects in the area: tracker search for the component or screen, and `git log` for fix commits.

Run read-only commands only. If a source cannot be reached (no access, VPN, disabled repo), say so in
the analysis and carry on with what you have.

## 2. Analyse

- **Requirements.** Number them `REQ-1`, `REQ-2` ... At least one per acceptance criterion. Take a
  behavior from the description only when it is stated, not implied. If the ticket has a spec with its
  own ids (`FR-001`, `SC-001`), use those ids instead of renumbering.
- **Missing acceptance criteria** are not a blocker: derive them from the description and list them
  as `(proposed)` with a question.
- **Change type**: new feature, change to existing behavior, bug fix, refactor, config or flag,
  data migration, dependency upgrade, infra or pipeline, API contract change. It drives the test types
  in `testing.md`.
- **Impact map.** Screens, endpoints, jobs, messages, reports and integrations the change touches,
  directly and through shared code. For a bug fix: the root cause area and its siblings (same pattern
  elsewhere).
- **Risks.** What would hurt most if it broke: data loss or corruption, wrong data shown to the wrong
  user or tenant, money, security, the main daily user journey, performance at real volume,
  backward compatibility for existing clients or stored data.
- **Gating.** Feature flags, settings, roles and permissions, tenant or office configuration, license
  or plan level. Each needs on and off coverage.
- **Questions.** About expected behavior and scope only. Where code lives or how Dev will build it is
  not a question: look it up. Mark a question **blocking** only when its answer changes an expected
  result. Give each an owner (PM, Dev, Design, Ops).
- **Assumptions.** What you decided while waiting, each labelled, each with the question that would
  confirm it.
- **Out of scope**, each with a reason.
- **Test data and environment needs.** Roles of data (for example "a user with read-only rights",
  "an order with 3 lines"), never real customer records. Which environment has the change and the data.

## 3. Always check these (generic question list)

Go through the list and raise a question for every item the ticket is silent on but the change touches:

- empty, one, many, and maximum (limits, pagination, truncation)
- invalid input, missing required fields, very long and special characters, Unicode, leading spaces
- dates and times: time zone, midnight, end of month, DST, date format per locale
- roles and rights: who can see and do it, who cannot; tenant or account isolation
- error handling: what the user sees when a dependency is slow, down or returns bad data
- flags and settings: behavior with the flag off, on, and switched while in use
- concurrency: double click, two users or tabs editing the same thing, retries
- existing data: records created before the change, migrations, backward compatibility
- audit, logging and monitoring: what must be logged, and what must never be (secrets, PII)
- notifications, emails, exports, reports, downstream systems that consume the data
- UI: responsive sizes, zoom, long text, empty states, loading states, accessibility
- performance expectations stated as numbers (if none, ask; never invent one)

## 4. Write and check

Write `analysis.md`. Before reporting, check:

- every acceptance criterion maps to at least one REQ
- every blocking question names the expected result it blocks
- no credential value, no customer data
- sources are listed for anything not in the ticket

Gate **G1**: if any blocking question is open, stop and list the questions (blocking first) with
owners. The user can answer, or say "go with the assumptions": then record that in the Change Log and
continue to test design, writing the affected expected results as `TBD (Q<n>)`.
