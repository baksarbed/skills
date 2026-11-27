# Simplify safety rules

The goal is less code and clearer code with the same behaviour.

## Never change

- Public APIs, exported names, route paths, response shapes, database schemas, CLI
  flags, environment variable names, or user-visible copy.
- Error semantics unless the change is a pure deduplication with identical output.
- Test expectations to make a refactor pass.
- Generated, vendored, migration, lock, or configuration files unless the user
  explicitly includes them.

## Prefer

- Deleting dead code over adding an abstraction.
- Reusing an existing helper over creating a second one.
- A direct expression over a new wrapper.
- A small, reviewable diff over a broad rename or reformat.
- Local changes over architecture changes.

## Verify

Run the narrowest meaningful checks first, then the full project checks if they
are available:

```bash
npm test
npm run typecheck
npm run lint
npm run build
```

If a check does not exist or cannot run, say so. Do not claim the change is safe
without evidence.
