# Model selection

Benchmark date: 2026-11-27

## Constraint

The workspace has 45 chat models listed, but paid models currently fail with
`Insufficient balance`. The skill therefore defaults to models that work on the
free tier. Paid upgrades are documented for when credits are available.

## Free-tier benchmark

The same deliberately buggy TypeScript fixture was reviewed independently by each
model. The fixture contained SQL injection, missing authorization, an off-by-one
loop, unawaited async work, a null assertion, unsafe request parsing, a missing
404 path, and an in-flight cache race.

| Model | Findings | Notes |
| --- | ---: | --- |
| `opencode/seaglass-alpha-free` | 11 | Best overall. Found SQL injection, missing auth, off-by-one, unawaited async, null assertion, missing 404, `SELECT *` exposure, cache truthiness, in-flight fetch race, unchecked response status, and missing delete row count. |
| `opencode/deepseek-v4.1-flash-free` | 11 | Near-equal coverage. Strong on auth, input validation, 404, data exposure, and async/cache. Missed cache truthiness and delete row count. |
| `opencode/beam-free` | 7 | High precision on the main bugs; missed authorization and input-validation issues. |
| `opencode/tidepool-alpha-free` | — | Model unavailable at test time. |

## Recommended pairing

- **Primary:** `opencode/seaglass-alpha-free#max` — deepest overall coverage and
  strongest on security, async, and cache reasoning.
- **Second opinion:** `opencode/deepseek-v4.1-flash-free#max` — independent,
  near-equal coverage, and a strong cross-check.

Use `opencode/beam-free` as the fast fallback when either model is unavailable.
All three are free-tier models, so the skill works without paid credits.

## Paid upgrade

When OpenCode Models credits are available, the strongest pairing is:

- `opencode/gpt-5.5#high` — frontier reasoning, best for subtle correctness bugs.
- `opencode/gemini-4-neon#high` — long-context second opinion and broad codebase
  review.

Keep the same two-reviewer protocol; only the model IDs change.
