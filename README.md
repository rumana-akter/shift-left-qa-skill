# shift-left-qa

A Claude Code skill that runs the whole QA side of a ticket, shift-left style, in any project.

Give it a ticket and it goes phase by phase:

1. **Requirement analysis**: requirements, risks, impact, questions, assumptions
2. **Test design**: acceptance criteria and test cases, each triaged as regression candidate,
   automatable and layer (unit, integration, api, e2e, manual), aiming for 60-70% automated
3. **Regression automation**: full test code in the project's own framework, switched on only after it
   passes twice on the first environment
4. **PR review**: QA's half of the review, as ready-to-post threads
5. **Deploy check**: proves the environment really has the change before testing
6. **Testing**: functional, regression, API, UI and responsive, accessibility, security, performance,
   data, jobs, flags and exploratory, chosen by risk, with evidence
7. **Bugs**: clear reports with evidence; the agent tries the fix first; retest rounds
8. **Final QA comment**: short summary, "Issues Found" with what fixed them, result

It stops only at approval gates. Nothing is posted, filed, committed or pushed without your OK.

## Install

Copy this folder to one of:

- `~/.claude/skills/shift-left-qa/` to use it in every project, or
- `<project>/.claude/skills/shift-left-qa/` for one project.

## Use

```
/shift-left-qa PROJ-123              start or resume the ticket
/shift-left-qa test cases for PROJ-123
/shift-left-qa review PR 456 for PROJ-123
/shift-left-qa retest PROJ-123
/shift-left-qa final comment for PROJ-123
/shift-left-qa set up                 create the project profile only
```

Or just say "QA PROJ-123" or paste the ticket link.

On first use in a project it detects the stack and asks a few questions (tracker, where bugs go,
environments, regression tag), then saves `qa/shift-left-profile.md`. Per-ticket work goes in
`qa/<TICKET>/`.

## Needs

- A way to read tickets: an MCP connector (Jira, Linear, GitHub, Azure DevOps), a CLI, or pasting.
- `.env` with environment URLs and test logins (key names go in the profile, never values).
- A browser automation tool in Claude Code for UI testing (for example Playwright MCP) and the
  project's test framework installed.

## Files

| File | Holds |
|---|---|
| `SKILL.md` | the flow, rules, gates |
| `references/analysis.md` | phase 1a |
| `references/test-design.md` | phase 1b |
| `references/triage-rules.md` | regression, automatable, layer rules |
| `references/automation.md` | phase 2 |
| `references/pr-review.md` | phases 3-4 |
| `references/testing.md` | phases 5-6 |
| `references/bugs.md` | bugs, agent-first fix, retest |
| `references/final-comment.md` | phase 7 |
| `references/templates.md` | every output format and the project profile |
