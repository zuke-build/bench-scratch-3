# Testing

- Core guide: `docs/Testing Guide.md`
- Language: `.cursor/rules/omit-should-in-tests.mdc`
- Patterns: `.cursor/rules/vitest-expect-typeof.mdc`, `.cursor/rules/test-file-organization.mdc`, `.cursor/rules/test-import-patterns.mdc`

## Test Commands

```bash
pnpm test:packages      # Unit tests for packages only
pnpm test:integration   # Integration tests
pnpm test:e2e           # End-to-end tests
pnpm test:all           # All tests (packages + examples + integration + e2e)
pnpm coverage:packages  # Coverage for packages only
```

## CI

CI runs on pull requests via GitHub Actions (`.github/workflows/ci.yml`):

- **lint**: Runs with no dependencies
- **build**: The only job that builds. It uploads the `dist/` and `.next/` outputs as the `build-output` artifact
- **typecheck**, **fixtures**, **test**, **test-e2e**, **test-integration**, **coverage**: Run after build and unpack that artifact (`.github/actions/restore-build-output`) instead of building again. Their Turbo steps pass `--only`, so they do not rebuild dependencies. Turbo caching is disabled for test tasks, so test results always come from a real run.

Environment: Node 24.13.0, pnpm 10, Postgres 15. `TEST_TIMEOUT_MULTIPLIER=2` in CI.
