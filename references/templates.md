# Templates

Copy the block you need. Replace `<...>`. Drop rows that do not apply rather than writing "N/A" everywhere.

## Project profile (`qa/shift-left-profile.md`)

```markdown
# Shift-left QA profile: <project name>

| Setting | Value |
|---|---|
| Issue tracker | <Jira / Linear / GitHub Issues / Azure Boards> (key `<PROJ>`) |
| How to read tickets | <MCP connector name / CLI / API with .env key NAME / paste> |
| Issues found in testing go to | <comment (on the ticket under test) / bug-ticket / sub-issue> |
| Bug labels | <labels, or none> |
| Test management | <none / Zephyr Scale / Xray / TestRail> (project `<key>`) |
| Test case CSV | <none / zephyr / generic> |
| Case id scheme | <`<TICKET>-TC01` (default) / project-wide prefix and next number> |
| QA files root | <qa/ (default)> |
| Repo host | <GitHub / Azure DevOps / GitLab> |
| Default branch | <main> |
| PR rules | <title format, template path, draft first, reviewers> |
| Environments (in order) | <Dev: .env key `DEV_URL`; QA: `QA_URL`; Staging: `STG_URL`> |
| First environment | <Dev> (never staging first; production only with approval) |
| Login | <.env key NAMES for user and password per role> |
| Test data rules | <roles and where they live; no real customer data; cleanup through UI/API> |
| UI automation | <Playwright TS in `tests/e2e/`, pattern file `<path>`> |
| API automation | <framework and folder> |
| Unit / integration | <frameworks and test projects> |
| Regression tag | <`@regression`> plus area tag <`@<area>`> |
| Regression run command | <`npx playwright test --grep @regression`> |
| Viewports | <1920x1080, 1366x768, 1280x720, 768x1024, 390x844> |
| Browsers | <Chromium only / Chromium, Firefox, WebKit> |
| Monitoring | <APM or log tool, or none> |
| Banned packages | <from CLAUDE.md / org rules> |
| Approvals | everything outward-facing needs explicit approval (default) |
| Notes | <project gotchas: deploy order, flags, known slow areas> |
```

## Status (`<TICKET>/status.md`)

```markdown
# <TICKET>: <title>

Tracker: <link> | Priority: <p> | PR: <link or none> | Updated: <yyyy-mm-dd>

| Phase | State | Output | Notes |
|---|---|---|---|
| 1a Analysis | done / open gate G1 / not started | analysis.md | <n blocking questions> |
| 1b Test design | ... | test-design.md | <Finalized yyyy-mm-dd by ...> |
| 2 Automation | ... | automation-log.md | <x automated, y pending env> |
| 3-4 PR review | ... | pr-review.md | <threads posted / fixed> |
| 5 Deploy check | ... | test-log.md | <env, build> |
| 6 Testing | ... | test-log.md | <Round n: p/f/b> |
| 6b Bugs | ... | bugs/ | <BUG-01 fixed under ...> |
| 7 Final comment | ... | final-comment.md | <posted id> |

Open gate: <G-n and what reply releases it, or none>
Next: <one line>
Owed later: <e.g. staging retest after release>
```

## Analysis (`analysis.md`)

```markdown
# Requirement analysis: <TICKET> <title>

Prepared by <name> on <date>. Sources: <ticket, spec, PR, code paths, docs>.

## Summary
<one or two sentences: the problem and the change>. Change type: <...>.

## Requirements
| REQ | Requirement | Source | Surfaces | Gating |
|---|---|---|---|---|

## Acceptance criteria
<numbered, from the ticket; proposed ones marked (proposed)>

## Impact and risks
| Area | How it is affected | Risk | Level |
|---|---|---|---|

## Questions
| # | Question | Owner | Blocking? | Blocks |
|---|---|---|---|---|

## Assumptions
- A1: <assumption> (confirm with Q<n>)

## Out of scope
- <item>: <reason>

## Test data and environment needs
- <data role>: <what it needs>; environment: <first env, has the change: yes / no / unknown>

## Change log
- <date>: created.
```

## Test design (`test-design.md`)

```markdown
# Test design: <TICKET> <title>

Status: <QA draft / Ready for Dev + QA review / Blocked: n blocking questions / Finalized yyyy-mm-dd (Dev: <name>, QA: <name>)>
Mode: <draft / full / reconcile / post-merge>. Prepared by <name>.

## Summary
Cases: <n> (Positive <a>, Negative <b>, Edge <c>, Security <d>). Automatable: <x>/<n> = <p>% (<reason if outside 60-70%>).
Regression candidates: <r> (automation <i>, Dev loop <j>, manual checklist <k>).

## Common preconditions
- Environment: <first env>; logged in as <role>.
- Test data: <role>: <value on first env>.

## Test cases
### <Area 1>
| TC # | Title | Preconditions | Steps | Expected Result | Priority | Type | Regression? | Automatable? |
|---|---|---|---|---|---|---|---|---|

## Automation plan
| TC # | Req | Layer | Target file | Runs first on | Automation status | Notes |
|---|---|---|---|---|---|---|

## Acceptance criteria
| AC | Given / When / Then | Covered by |
|---|---|---|

## Regression scope
| Case | New or existing | Rank | Rationale | Layer |
|---|---|---|---|---|

## Manual regression checklist
- <case id>: <title>

## Existing cases whose expected result changes
| Case | Old expected | New expected |
|---|---|---|

## Environment and data needs
- <case>: needs <what>, from <who>

## Questions
| # | Question | Owner | Blocking? |
|---|---|---|---|

## Dev + QA review
| # | Type | Finding | Suggestion | Decision |
|---|---|---|---|---|

## Change log
- <date>: <what changed>.
```

## Automation log (`automation-log.md`)

```markdown
# Automation: <TICKET>

| TC # | File | Status | Notes |
|---|---|---|---|

Typecheck: <command> = <0 errors>. List: <n tests found>.
Runs on <env> (<date>, build <b>): run 1 <p/f>, run 2 <p/f>.
Locators still "from source": <list or none>.
```

## Test log (`test-log.md`)

```markdown
# Test log: <TICKET>

## Deploy check
Environment <env> (<URL key>), build <b>, proved by <version endpoint / pipeline run / served code>. Flags: <...>.

## Round <n> (<date>, <env>, build <b>)
| TC # | Kind | Result | Evidence | Notes |
|---|---|---|---|---|

Automated: <suite> <p passed / f failed / k flaky>.
Exploratory: <charter>: <what was tried, what was found>.
Non-functional: <kind>: <result>; skipped: <kind> (<reason>).
Summary: Pass <a>, Fail <b>, Blocked <c>, Not run <d>. Bugs: <BUG-nn>.
Cleanup: <done / what remains>.
```

## Bug (`bugs/BUG-nn.md`, and the comment or ticket body)

```markdown
**<Title: what is wrong, where, when>**

Environment: <env> (<host>), build <b>, <browser and viewport>, role <role>
Linked case: <TC id> | Requirement: <REQ / AC>
Frequency: <always / n of m tries>

Steps to reproduce:
1. ...

Expected result: <from the case or requirement>
Actual result: <what happens>

Evidence: <inline screenshots; log and HAR file names>
Cause analysis: <file:line and what goes wrong, if known>

Severity: <Critical / Major / Minor / Trivial> | Priority: <High / Medium / Low> (<reason if they differ>)
Pre-existing: <no / yes: also on build <b0>>
```

## Final comment (`final-comment.md`)

```markdown
QA sign-off: <TICKET>
Environment: <env>, build <b> | Date: <yyyy-mm-dd>

Summary:
- <what was tested and passed, plain words>
- <automated regression added: n cases in <suite>; kinds of testing done>

Issues Found: <N>, all fixed
1. <issue in plain words>: fixed under <PR / ticket>
(or: Issues Found: none)

Info: <review findings fixed before merge, optional>

Not verified / out of scope: <item>: <reason>

Result: <PASS / PASS WITH OBSERVATIONS / FAIL>
Observation: <reason and tracking ticket, only with PASS WITH OBSERVATIONS>
```

## CSV formats (only after G2 approval)

Zephyr Scale:

```
Name,Status,Priority,Component,Owner,Objective,Precondition,Step,Expected Result
```

One row per step; repeat Name only on the first row of a case (or as the importer requires). Status
`Draft`, Priority High / Normal / Low.

Generic:

```
ID,Title,Preconditions,Steps,Expected Result,Priority,Type,Regression,Automatable,Layer
```

Steps and expected results joined with ` | ` inside one cell. Quote every cell; double inner quotes.
