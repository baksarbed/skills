# Code review checklist

Use this as a second pass after the two independent reviewers report. Only keep
items that are supported by code you have read.

## Correctness

- Does the change do what the task says, including edge cases?
- Are empty, null, missing, malformed, duplicated, and very large inputs handled?
- Are loop bounds, pagination, dates, time zones, and numeric conversions correct?
- Are error paths returning the right status, message, and cleanup?
- Did any public API, route, schema, or user-visible behaviour change unexpectedly?

## Security

- Is every user-controlled value validated and parameterized before it reaches SQL,
  shell, filesystem, URL, template, or HTML sinks?
- Are authentication and authorization checked on every sensitive path?
- Are secrets, tokens, password hashes, and personal data kept out of logs and
  responses?
- Are redirects, file paths, uploads, and server-side fetches restricted to
  expected destinations?
- Are CSRF, CORS, rate limits, and session handling still correct?

## Data and concurrency

- Are writes atomic where they need to be?
- Can two requests race and leave partial or inconsistent data?
- Are promises awaited? Are rejections handled?
- Are retries, idempotency, and duplicate submissions safe?

## Reliability

- Are external calls bounded by timeouts and checked for non-2xx responses?
- Are caches invalidated correctly? Can a failed fetch be cached forever?
- Are background jobs, queues, and cleanup paths safe on failure?
- Are migrations backwards-compatible and reversible?

## Performance

- Did the change add an N+1 query, a full-table scan, or repeated work in a loop?
- Did it add unnecessary renders, allocations, or bundle weight?
- Is caching correct and scoped?

## Tests

- Is the new behaviour covered by a test that would fail without the change?
- Were existing tests changed only because behaviour intentionally changed?
- Which checks did you actually run? Report the command and result.
