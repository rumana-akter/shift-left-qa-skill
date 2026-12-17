# Phase 7: Final QA comment

Goal: one short, honest sign-off on the ticket that anyone can read in 30 seconds.
Output: `final-comment.md`, posted after approval.

## When

Every case is Pass, Blocked with a stated reason, or explicitly accepted by the user; every bug found in
testing is fixed and retested, or the user has decided it ships as an observation.

## Result

| Result | When |
|---|---|
| PASS | everything in scope passed; no open defect |
| PASS WITH OBSERVATIONS | passed, with something the user accepted to ship (minor open issue, part not verifiable here, follow-up ticket). Needs an `Observation:` line with the reason and the ticket that tracks it. |
| FAIL | an open defect or a requirement not met |

Never PASS while a defect found in testing is still open.

## Format (template in `templates.md`)

- **Header**: QA sign-off, ticket key, environment(s) and build, date.
- **Summary**: 3 to 6 bullets on what was tested and passed, in plain words, grouped by area. Mention
  the automated regression added (count and where) and the kinds of testing done. Not a per-acceptance
  criterion list.
- **Issues Found: N, all fixed.** Each issue found in testing and fixed under this ticket, in plain
  words, with "fixed under <PR or ticket>". With none: `Issues Found: none`. Leave out issues that were
  not fixed, were declined, or were set aside.
- **Info** (optional): spec or PR review findings fixed before merge. They do not count in Issues Found.
- **Not verified / out of scope**: one short line each, with the reason (for example "staging after the
  release cut").
- **Result** and, for PASS WITH OBSERVATIONS, the **Observation** line.

Do not write "tracked in X" unless the note is really on X.

## Gate G7

Show the draft. Post it only after the user approves, to the ticket in the tracker the profile names.
Save the posted text and the comment id in `final-comment.md`, and set `status.md` to Delivered. If the
profile wants it, also update test execution in the test management tool and move the ticket's status,
each only with approval.
