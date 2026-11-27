---
name: Commit
description: Review the current change, simplify it, verify it, and create one clean commit. Use when the user asks to commit, ship, finalize, or wrap up changes, or run /commit.
---

# Commit

Review the change, apply the safe simplifications, verify, then commit. Do not
push, tag, amend, rebase, or force anything unless the user explicitly asks.

The output is one reviewable commit of the current working tree.

## 1. Preflight

Confirm the repository and scope:

```bash
git rev-parse --is-inside-work-tree
git status --porcelain
git branch --show-current
git diff --stat
git log --oneline -5
```

If the working tree is clean, use the committed change:

```bash
git diff HEAD~1..HEAD
git show --stat HEAD
```

Stop and report when:

- There is nothing to commit (no staged, unstaged, or untracked changes).
- The diff contains secrets (`.env`, keys, tokens, credentials), large binaries,
  or generated artifacts. Name the files and ask before staging them.
- The change spans unrelated features. Suggest splitting into separate commits and
  ask which scope to commit first.

Note the current branch and the existing commit-message style from `git log`.
Never commit directly to a protected branch (`main`, `master`, `release/*`) when
the user has not asked for it — ask first.

## 2. Code review

Run the `code-review` skill on the working tree before touching the code:

- If skills are available, load `code-review` with the skill tool.
- Otherwise read `../code-review/SKILL.md` and follow it as written.

Use its scope, its two independent reviewers, and its reconciliation rules. Do
not skip the review because the diff looks small.

Then decide:

- **Critical or high findings:** stop. Report them with evidence and the smallest
  safe fix. Do not commit until the user decides to fix, defer, or accept the
  risk.
- **Medium or low findings:** list them in the final report and continue. Do not
  fix them silently.
- **No findings:** continue.

Only edit code in response to review findings when the user asked for fixes.

## 3. Simplify

Run the `simplify` skill on the same scope:

- Load `simplify` with the skill tool, or read `../simplify/SKILL.md` and follow
  it as written.

Let it apply only the safe, behaviour-preserving changes and run its verification
step. Afterwards check the result:

```bash
git diff --stat
git status --porcelain
```

Revert any edit that falls outside the change's scope, changes public behaviour,
or is unrelated reformatting. If simplify had to touch files it should not have,
restore them with `git checkout -- <path>` and say so.

## 4. Verify

Run the narrowest meaningful checks first, then the project checks that exist:

```bash
npm test
npm run typecheck
npm run lint
npm run build
```

Use the project's equivalent when it is not Node. If a check fails:

- If the failure is caused by this change, fix it or stop and report. Do not
  commit a known-broken change.
- If the failure is pre-existing and unrelated, say so with the evidence and ask
  whether to commit anyway.
- If a check cannot run, state exactly why.

Never use `--no-verify` to get past a hook. Fix the hook's cause instead.

## 5. Stage and commit

Stage the reviewed change, then inspect what will actually be committed:

```bash
git add -A
git diff --cached --stat
git diff --cached
```

Prefer explicit paths over `git add -A` when the working tree contains unrelated
files. Never stage secrets or generated artifacts.

Write the message:

- Subject: imperative mood, no trailing period, 72 characters or fewer, matching
  the repository's existing style.
- Body: what changed and why, wrapped at 72 columns. Omit it only for a trivial
  change.
- Reference the issue or ticket when the user provided one.
- No tool attribution, no "Generated with" footer, no co-author trailer unless
  the user asks for one.

For a multi-line message use a heredoc so quoting stays intact:

```bash
git commit -F - <<'MSG'
Short imperative subject

Explain what changed and why. Note behaviour changes and verification.
MSG
```

One logical change per commit. Do not amend an existing commit, do not commit
with `--allow-empty`, and do not include unrelated cleanup.

## 6. Report

```text
Commit: <short hash> <subject>
Branch: <branch> (not pushed)

Changed: X files, +Y / -Z

Review:
- fixed: <findings applied, if any>
- deferred: <findings left, with severity>
- none

Simplify:
- <file> — what changed and why
- net: X lines removed, Y added

Verification:
- <command> — result

Open:
- <anything left for the user, or "none">
```

If the commit did not happen, say why and what the user needs to decide.
