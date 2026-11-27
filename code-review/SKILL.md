---
name: Code Review
description: Review changed code for correctness, security, and regressions using two independent models. Use when the user asks for a code review, PR review, security review, pre-commit review, or asks to check a diff for bugs.
---

# Code Review

Review the change, not the whole repository. Find real bugs. Do not rewrite code
unless the user asks you to fix the findings.

## 1. Establish scope

Default to the current working tree:

```bash
git status --porcelain
git diff --stat
git diff HEAD
```

If the working tree is clean, review the committed change instead:

```bash
git diff HEAD~1..HEAD
git show --stat HEAD
```

Include untracked files listed by `git status --porcelain` by reading them. If
the user gives a PR, branch, commit, or path, review that target instead.

If there are no changes, say so and review the requested path or ask for a target.
Do not invent findings to fill a report.

Read the surrounding code, callers, types, tests, and relevant configuration for
each changed area. A finding without evidence from the code is not a finding.

## 2. Run two independent reviewers

Read `references/model-selection.md` and use the recommended primary and second
opinion models. Launch both reviewers in parallel with the `subagent` tool, using
the `general` agent and the same scope:

- Reviewer A — primary, deeper reasoning.
- Reviewer B — independent second opinion. Do not give it Reviewer A's output.

Give each reviewer this instruction:

> Review only the current change for correctness, security, data integrity,
> async/concurrency, error handling, edge cases, API-contract regressions, and
> meaningful performance regressions. Do not report style preferences. For each
> finding, return severity, file:line, evidence from the code, impact, and the
> smallest safe fix. If there are no confirmed findings, say so.

If a model is unavailable, substitute the next model in
`references/model-selection.md`, note the substitution, and continue. If the
subagent tool or the general agent cannot be used, do the review yourself with
both passes.

## 3. Reconcile before reporting

Merge the two reports and independently verify every finding:

- Read the exact lines and the code around them.
- Reproduce the bug mentally or with a small test/command when possible.
- Drop findings that are speculative, already handled elsewhere, or pure style.
- Deduplicate the same root cause.
- Rank by severity: critical, high, medium, low.
- State uncertainty when you cannot verify a finding.

Use `references/review-checklist.md` for the second pass. Pay special attention
to authorization, injection, unawaited promises, null/empty inputs, error paths,
and cache/race behaviour.

## 4. Report

Findings first. For each:

```text
[severity] file:line — short title
Evidence: what the code does
Impact: what can go wrong
Fix: smallest safe change
```

Then add:

- **Verification:** commands/tests run and their results.
- **Residual risk:** anything you could not verify.
- **Open questions:** only if they block a real finding.

No praise, no generic summary, no style nits. If there are no confirmed bugs, say
"No confirmed correctness or security findings" and list what you checked.

## 5. Fix mode

Only edit code when the user explicitly asks to fix, apply, or patch the findings.
When fixing:

1. Apply the smallest safe fix for each accepted finding.
2. Add or update a regression test when practical.
3. Run the relevant checks: `npm test`, `npm run typecheck`, `npm run lint`, and
   `npm run build`, or the project equivalents. If a check does not exist or
   cannot run, say so.
4. Report which findings were fixed, which were deferred, and what was verified.

Do not bundle unrelated refactors into a review fix.
