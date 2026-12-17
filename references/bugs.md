# Phase 6b: Bugs, agent-first fix, retest

Goal: every defect found in testing is reported clearly with evidence, the agent tries to find and fix
the cause first, and the fix is retested. Output: `bugs/BUG-nn.md` per defect.

## 1. Before writing

- Reproduce it a second time, from a clean start, and note the exact data and build.
- Check it is new: search the tracker for the screen, error text and component; check the ticket's
  comments and linked tickets. If it exists, link it instead of filing again.
- Decide if it belongs to this ticket (caused by or in scope of the change) or is pre-existing (also
  happens on a build without the change, or in an area the ticket does not touch). Pre-existing issues
  are still reported, marked as such.

## 2. Severity and priority

| Severity | Meaning |
|---|---|
| Critical | data loss or corruption, security or tenant leak, main journey blocked with no workaround, crash for all users |
| Major | a requirement fails, wrong data shown, a main flow broken with a hard workaround |
| Minor | wrong behavior with an easy workaround, edge case, misleading message, visible layout defect |
| Trivial | cosmetic with no effect on use |

Priority (High, Medium, Low) is how soon it must be fixed: severity plus how many users hit it and
whether the release needs it. Say the reason in one line when priority and severity differ.

## 3. Write the bug (template in `templates.md`)

Title: what is wrong, where, when ("Save stays enabled after clearing a required field on Order Edit").
Then environment (URL key name or host, build, browser and size, role, tenant or account), steps,
expected result (cite the requirement or case), actual result, evidence (screenshots inline, logs),
frequency, severity, priority, the linked case id, and a short **cause analysis** when the code shows
it (file and line, what goes wrong). No credentials, tokens or customer data.

## 4. Where it goes (gate G5)

Use the profile's `issues_go_to` setting:

- `comment` (default): one comment on the ticket under test with the bug fields and screenshots.
- `bug-ticket`: a new bug linked to the ticket, with the profile's labels.
- `sub-issue`: a child of the ticket.

Show the draft and post or file it only after the user approves it. Upload screenshots so they show
inline. Record the comment or bug id in `bugs/BUG-nn.md` and in `status.md`.

## 5. Agent-first fix (gate G6)

Shift-left rule: the agent tries the fix before the bug goes back to a developer queue.

1. Find the cause in the code. Confirm it with a failing unit test or a precise reproduction.
2. If the fix is small, clear and inside the ticket's area: propose it to the user as a short plan
   (files, change, the test that proves it). With approval: branch from the ticket's branch or the
   default branch per the project rules, make the change with a test, build and run the tests, push and
   open a **draft** PR linked to the bug. A developer reviews and merges.
3. If the cause is unclear, risky, or outside QA's area: put the cause analysis in the bug and hand it
   to Dev. Do not guess a fix.

## 6. Retest

When a fix is deployed (run the deploy check in `testing.md` first):

- rerun the failed case and its neighbors (same screen or rule) and the regression cases for the area;
- run the automated test for it; un-skip it if it was blocked by this defect and it now passes twice;
- record a new Round in `test-log.md`; mark the bug Fixed (with the PR or build that fixed it), or
  Still failing with new evidence.

Post a retest comment only when the user asks for one; otherwise the result goes into the final comment.
