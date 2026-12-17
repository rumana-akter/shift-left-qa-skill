# Phase 1b: Test design

Goal: one reviewed test design that Dev and QA both sign: acceptance criteria, test cases, and for each
case the triage decisions from `triage-rules.md`. Output: `test-design.md` (template in `templates.md`)
and, when the profile asks, a CSV for the test management tool.

## Modes

| Situation | Mode | What changes |
|---|---|---|
| No Dev spec or PR yet | **draft** (parallel with Dev) | Built from the ticket and analysis |
| Dev spec or PR exists, no QA design | **full** | Built and reconciled with the spec in one pass |
| Both exist | **reconcile** | Lines the design up with the spec; every difference goes to the Dev + QA Review table |
| Already merged or deployed | **post-merge** | Same document; the Dev review gate is optional |

Say the mode and why in one line, then go on.

## 1. Inventory existing coverage

- Existing cases for the area: test management tool (if connected), automated tests in the repo
  (`git grep` the area's ids, titles, page or endpoint names), the project's manual regression list.
- Case ids already used. Default id scheme is per ticket: `<TICKET>-TC01`, `<TICKET>-TC02` ...
  (no collisions between tickets). Use the profile's scheme when it has one, and find the highest id in
  use across main and open branches before numbering. Never reuse an id; a dropped case is marked
  `Removed: <reason>`.

## 2. Write the cases

For each requirement, cover what applies: positive, negative, edge, security. Use the question list in
`analysis.md` section 3 as the idea list, and the test types in `testing.md` for non-functional cases
the change calls for.

**Format** (the approved table, one table per area):

`TC # | Title | Preconditions | Steps | Expected Result | Priority | Type | Regression? | Automatable?`

Cell rules:

- **Title**: what is verified, as a statement ("Save is disabled until all required fields are filled").
  Not "Verify ..." or "Test ...".
- **Preconditions**: only what must be true before step 1 and is not in the common preconditions above
  the tables: a setting, a data state, a case that must run first, where the case starts.
- **Steps**: numbered, separated with `<br>`, one action per step, each starting with its verb
  (Go to, Click, Select, Type, Search, Hover over, Send, Look at). Menu paths as **Menu > Item**;
  controls and values in **bold**, spelled as on screen. Step 1 starts somewhere any tester can reach.
  Every action goes in Steps, never in Expected Result.
- **Expected Result**: numbered, observable checks: exact text in italics and quotes, a state (shown,
  hidden, disabled, selected), a count, a status code and field values, or the page that opens. Number
  it after the step it belongs to. Never "works correctly", "displays properly", "as expected",
  "no regression", "fully functional".
- **Numbers** (limits, timings, counts) come from the ticket, spec or code. Never invent one: write
  `TBD (Q<n>)` and ask.
- **Known bugs are never an expected result.** Write the correct behavior, or `TBD (Q<n>)`.
- **Test data** by role in bold (**the read-only user**, **an order with 3 lines**), with the values
  for the first environment in the Test data line above the tables. No real customer data.
- **Control names** from the views, components or existing page objects. If you cannot confirm a name,
  describe the control plainly and add `(confirm UI)`.
- **Same format at every layer.** Unit and integration cases read as behavior a tester recognises; the
  condition goes in Preconditions ("The payment service refuses connections. Unit level: the client
  throws a connection error"). No method names, mocks or code in Steps or Expected Result.
- **Priority**: High, Medium or Low. **Type**: Positive, Negative, Edge or Security.

Bad and good:

| Bad | Good |
|---|---|
| 1. Open the order for the customer. | 1. In the top search box, search for **the 3-line order** and select it. |
| 3. The page is fully functional. | 3. The **Lines**, **Payments** and **History** tabs each open when clicked. |
| 2. Button state | 2. **Save** is disabled and cannot be clicked. |
| 2. `ValidateOrder()` is not called. | 2. No validation message is shown and the order stays in **Draft**. |
| 1. Loads quickly. | 1. The list shows within **2 seconds** (REQ-4). |
| Expected: "Click **Save** and the dialog closes" | Steps: "3. Click **Save**." Expected: "3. The dialog closes and *"Order saved"* is shown." |

## 3. Triage every case

Apply `triage-rules.md`: Regression candidate (with rule ids), Automatable (with a reason code when No),
Layer, Runs first on, Automation status (`not started`, `already automated: <file>`, `n/a`).
Then compute the automatable share and check it against the 60 to 70% target.

## 4. Acceptance criteria

One Given / When / Then per requirement (from the ticket, or the spec's scenarios with their ids).
Criteria QA adds are marked `(proposed)`. Every criterion lists the cases that cover it; every case
traces to at least one requirement. No orphans either way.

## 5. Derived sections

Build these from the tables so they always agree:

- **Regression scope**: every Regression = Yes case, plus existing cases the change could break (to
  rerun), each with rank and one-line rationale. Name them; never write "all cases".
- **Automation plan**: every Automatable = Yes case with layer, target file, tags, runs first on.
- **Manual regression checklist**: every Regression = Yes, Automatable = No case.
- **Existing cases whose expected result changes**: with old and new expected result.
- **Environment and data needs**: what each pending case needs and who provides it.

## 6. Reconcile (full and reconcile modes)

Compare ticket, QA design and Dev spec or PR description. Each difference is a row in **Dev + QA
Review** with the Decision column empty:

- **Missing in spec**: a requirement the spec does not cover.
- **Missing test**: a spec requirement or scenario with no case. Add the case now.
- **Conflict**: the sources expect different results. Always blocking.
- **Untestable wording**: "fast", "properly", "user friendly". Propose measurable words.
- **Question**: anything from the analysis question list the spec is silent on.

Suggest spec changes in this table; do not edit the Dev spec yourself.

## 7. Check before reporting

Fix every failure in the file, then run the whole check again:

- every requirement has a case and a criterion; every case has a requirement
- every "Covered by" id exists in the tables
- every case has Regression, Automatable and Layer; Yes regression has R1-R6 ids only; every No has one
  reason code
- no e2e case needs a server-side failure, a browser mock of server data, or a shared setting changed
  without a restore in the same test
- at least one Security case, or one line in the Summary saying why the change has none
- every case follows the cell rules above; re-read each Steps and Expected Result cell against the Bad
  and Good table, every row, not a sample
- ids are unique and do not collide with the inventory
- Summary numbers match a count of the rows
- no credential values, no customer data

## 8. CSV (only when the profile asks)

Generate it only after G2 approval, from the approved tables, in the profile's format (Zephyr and a
generic format are in `templates.md`). Do not upload it: uploading to the test management tool is its
own approved step.

## Gate G2

Show: mode, counts by type, automatable split, regression counts by destination, open questions
(blocking first), and the Dev + QA Review rows. The design becomes **Finalized** only when the user says
Dev and QA approved it: record each decision, apply it to the cases, set the status with names and
date, add a Change Log line.
