---
name: Simplify
description: Simplify changed code without changing behaviour. Use when the user asks to simplify, clean up, refactor for clarity, reduce duplication, remove dead code, or run /simplify.
---

# Simplify

Mirror Claude Code's `/simplify`: review the changed code for cleanup
opportunities and apply the safe ones. Do **not** look for correctness bugs. Use
`code-review` for bugs.

The goal is less code, clearer code, and the same behaviour.

## 1. Scope

Default to the current working tree:

```bash
git status --porcelain
git diff --stat
git diff HEAD
```

Include untracked files by reading them. If the user names a path, PR, or branch,
simplify that target instead. If there are no changes, say so and stop.

If the working tree is clean, simplify the committed change instead:

```bash
git diff HEAD~1..HEAD
git show --stat HEAD
```

Read the surrounding code and existing helpers before proposing a change. Do not
simplify generated, vendored, migration, lock, or configuration files unless the
user explicitly includes them.

## 2. Four parallel lenses

Launch four `general` subagents in parallel with `opencode/deepseek-v4.1-flash-free`
(or the strongest available coding model). Each gets the same diff and one lens.
Reviewers must not edit; they only return opportunities.

1. **Reuse** — Can the change use an existing helper, component, type, constant,
   query, or test utility instead of adding another one?
2. **Simplification** — Can nesting, conditionals, state, parameters, wrappers,
   dead code, or duplicated branches be removed?
3. **Efficiency** — Did the change add unnecessary work, repeated I/O, N+1
   queries, redundant renders, large allocations, or avoidable bundle weight?
4. **Right abstraction** — Is logic in the correct layer? Is the change
   over-engineered, under-abstracted, or solving the same problem twice?

Ask each reviewer to return:

```text
file:line — opportunity
Why it is simpler or cheaper
Smallest safe change
Risk of changing behaviour
```

Discard style-only preferences and speculative rewrites.

## 3. Reconcile and apply

Merge the four reports. Keep only changes that:

- Preserve public APIs, routes, response shapes, schemas, CLI flags, env names,
  copy, and user-visible behaviour.
- Reuse something that already exists in the repository.
- Remove more code than they add, or clearly reduce complexity.
- Keep the diff small and reviewable.
- Do not require a new dependency.

Apply the safe changes yourself. Prefer deletion over a new abstraction. Do not
rename broadly, reformat unrelated code, or change tests to fit the refactor.

Before editing, read `references/safety-rules.md`.

## 4. Verify behaviour

After editing, run the narrowest meaningful checks, then the project checks that
exist:

```bash
npm test
npm run typecheck
npm run lint
npm run build
```

If a check does not exist or cannot run, say so. For behaviour-sensitive changes,
run the app or the relevant test and state exactly what you verified.

Use the second-opinion model from `../code-review/references/model-selection.md`
as a final read-only verifier: does the new diff preserve behaviour and avoid
unrelated changes? If the verifier finds a behaviour risk, revert that part.

## 5. Report

```text
Simplified:
- file — what changed and why

Net effect:
- X lines removed, Y added
- duplication/indirection removed

Verification:
- command — result

Deferred:
- opportunity — why it was not safe to apply now
```

Do not claim the code is simpler without naming the concrete change. If nothing
safe can be simplified, say so and leave the code untouched.
