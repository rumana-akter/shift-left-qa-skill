---
name: shift-left-qa
description: End-to-end shift-left QA for one ticket in any project. Give it a ticket ID or link and it runs the QA life cycle phase by phase - requirement analysis, test design with regression and automation triage, regression automation code, QA review of the PR, deploy check, testing of every relevant kind (functional, API, UI, regression, security, accessibility, performance, exploratory), bug reports with an agent-first fix, retest, and the final QA comment - stopping only at approval gates. Use when the user gives a ticket and asks to test it, QA it, "shift left" it, or to run any single phase for it (analyse, test cases, automate, review the PR, test, retest, bug, final comment), or says "set up shift-left QA" for a project.
---

# Shift-left QA

Quality is built in, not tested in. QA joins at the spec, writes the test design with Dev, gets most
regression checks automated before merge, reviews the PR, then tests what only a person can judge and
signs off. This skill runs QA's part of that flow for one ticket, in any project.

| # | Shift-left phase (owner) | What this skill does | Reference |
|---|---|---|---|
| 1 | Spec finalization (Dev + QA) | Requirement analysis, then test design: cases, acceptance criteria, regression and automation triage | `references/analysis.md`, `references/test-design.md`, `references/triage-rules.md` |
| 2 | Agent dev loop (Dev/Agent): 60-70% of automation | Writes the full automation code for regression candidates | `references/automation.md` |
| 3-4 | PR, then Engineer + QA review | QA review of the PR: scope, tests, risk | `references/pr-review.md` |
| 5 | Merge and deploy to the test environment | Proves the build under test really contains the change | `references/testing.md` (Deploy check) |
| 6 | QA testing post-merge: 30-40% manual + exploratory | Runs automated, manual, exploratory and non-functional testing | `references/testing.md` |
| 6b | Agent fixes bugs first | Bug report; proposes the fix when the cause is clear; retest | `references/bugs.md` |
| 7 | Deliver | Final QA comment | `references/final-comment.md` |

Output formats for every file live in `references/templates.md`.

## How to call it

| The user says | Do |
|---|---|
| a ticket ID or link alone, or "test / QA / shift-left `<TICKET>`" | Start or resume the ticket: read its status and run phases in order until a gate |
| "analyse / test cases / automate / review PR `<n>` / deploy check / test / retest / bug / final comment for `<TICKET>`" | Run only that phase (load its earlier outputs first) |
| "set up shift-left QA" or no profile exists | Step 0 only |
| "status of `<TICKET>`" | Print the status file summary, change nothing |

## Rules that apply in every phase

1. **The ticket is the source of truth.** Never invent a requirement. Unclear means a question;
   an assumption is always labelled as one. Current code shows today's behavior, not the requirement:
   when code and ticket disagree, raise a question.
2. **Nothing outward-facing without approval.** Draft first, then post, create, comment, commit, push,
   open a PR, change a ticket status or upload test cases only after the user approves that exact
   draft. Approval for one item does not cover the next.
3. **Lowest environment first.** Run on the profile's first test environment (usually Dev), never
   staging first, never production unless the user approves it for this ticket.
4. **Secrets stay secret.** Credentials, tokens, connection strings come from `.env` or the profile's
   secret store by NAME. Check that a key exists, never print its value. No debug logging that echoes
   typed values (for example Playwright `DEBUG=pw:api`).
5. **No real customer data, no PII or PHI** in test data, evidence, comments or logs. Blur or crop it in
   screenshots.
6. **No direct database writes from tests.** Assert through the UI or API; clean up created data the
   same way. A one-off read-only query for the user to run is fine; seeding or deleting with SQL is not.
7. **Report what happened.** An environment problem is `Blocked`, never `Fail`. A test that did not run
   is `Not run`. A job that says "Succeeded" has not proved it did its work: check the effect.
   Counts in any summary come from counting the tables, not from memory.
8. **Never weaken a check to get a pass.** If an expected result looks wrong, raise it with the user.
9. **A visible defect is a defect.** Do not downgrade it to an observation because the cause may be a
   cache, a deploy lag or the environment: users will see it too.
10. **Follow the project's own rules first**: its CLAUDE.md, contribution rules, test conventions,
    banned packages, PR title rules and branch rules beat the defaults here.
11. **Write plainly.** Short sentences, QA-focused, tables only where they help. No em dashes.

## Step 0: Project profile

The profile makes the skill generic. Look for it in this order: `qa/shift-left-profile.md`,
`.claude/shift-left-profile.md`, `docs/qa/shift-left-profile.md`.

- **Found:** read it and go on.
- **Not found:** build it from `references/templates.md` ("Project profile"):
  1. Detect what you can without asking: repo host (`git remote -v`), languages and test frameworks
     (`package.json`, `playwright.config.*`, `cypress.config.*`, `*.csproj` test projects, `pytest.ini`,
     `pom.xml`, `go.mod`), existing test folders and naming, CI files, `.env.example` key names,
     CLAUDE.md rules, connected MCP tools (Jira, Linear, GitHub, Azure DevOps, Zephyr, Xray, TestRail).
  2. Ask the user only what detection cannot answer, in ONE message with defaults filled in:
     issue tracker and project key, where issues found in testing go (comment on the ticket, or a new
     bug ticket), test management tool (none, Zephyr, Xray, TestRail), environments in order with their
     `.env` URL keys, which environment runs first, regression tag, and where QA files are kept.
  3. Write the profile, show it, and continue with the ticket. Never write secret values in it.

## Step 1: Intake and status

1. **Ticket key** from the argument or link. Read it through the tracker tool the profile names
   (MCP connector first, then the tracker CLI or API with a `.env` token, else ask the user to paste
   title, description, acceptance criteria and key comments, and wait). Read comments, linked tickets,
   attachments, linked designs, PRs and branches too. Never work from a title alone.
2. **Ticket folder**: `<qa_root>/<TICKET>/` (default `qa/<TICKET>/`). Create it with `evidence/` and
   `bugs/` sub folders when it does not exist.
3. **Status file** `status.md` (template in `references/templates.md`). If it exists, read it: it says
   which phases are done, which gate is open, and what round of testing is next. Re-check facts that
   may have moved since (ticket status, PR state, deployed build) before trusting them.
4. Tell the user in one line: ticket, title, current phase, what runs now.

## Step 2: Run the phases

Run each phase by reading its reference file and following it. After each phase, update `status.md`
(phase state, outputs, open gate, next step) and go straight on to the next phase unless a gate stops
you.

| Phase | Runs when | Output in the ticket folder | Gate after it |
|---|---|---|---|
| 1a Analysis | always first | `analysis.md` | **G1** if any blocking question is open |
| 1b Test design | analysis done | `test-design.md` (+ CSV if the profile wants one) | **G2** design review: Dev + QA approve |
| 2 Automation | design approved (or user says go) | code in the repo, `automation-log.md` | **G3** before any commit, push or PR |
| 3-4 PR review | a PR exists for the ticket | `pr-review.md` | **G4** before posting review comments |
| 5 Deploy check | the change is merged or deployed | section in `test-log.md` | none: blocked if the build is not there |
| 6 Testing | deploy check passed | `test-log.md`, `evidence/` | none |
| 6b Bugs | a case failed or a defect was seen | `bugs/BUG-nn.md` | **G5** before posting or filing; **G6** before any fix PR |
| Retest | a fix is deployed | new round in `test-log.md` | none |
| 7 Final comment | every case is Pass, Blocked with reason, or accepted | `final-comment.md` | **G7** before posting |

**Skipping and order.**
- No PR yet: skip phase 3-4 and say so; run it later when one appears.
- The ticket is already merged and deployed when you start: run 1a and 1b in "post-merge" mode
  (same documents, no Dev review gate unless the user wants one), then automation and testing.
- The user asked for one phase only: run that phase, update the status file, stop.

**At a gate**: stop, show what needs a decision in a short list, and say exactly what reply moves it
on ("approved", "post it", answers to Q1-Q3). Do not ask "should I continue?" without a gate.

## Step 3: Reply format

Every reply ends with:

- **Ticket / phase / result** in one line.
- **Done**: what was produced, with file links.
- **Open**: blocking questions, blocked cases, drafts waiting for approval.
- **Next**: the one thing the user does next, or the reply that releases the gate.

Keep it short. The detail lives in the files.
