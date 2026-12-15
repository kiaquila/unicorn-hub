# Tasks: GitHub Action Pin Refresh

## Implementation

- [x] T001 Confirm Dependabot's requested versions and immutable commit pins.
- [x] T002 Synchronize the root and template workflow pins.
- [x] T003 Update the workflow test expectation.
- [x] T004 Run targeted workflow tests and complete preflight.
- [ ] T005 Obtain a fresh Codex review for the final PR head and resolve all findings.

## Process Memory

### Decisions

- Preserve existing workflow behavior and policy; this PR only refreshes action implementations.
- Treat root workflows as generated copies and keep them render-equivalent to their source templates.
- Update feature memory because installable templates and tests are configured product paths.

### Dead Ends

- Updating only the generated workflows left both source templates and the explicit setup-uv pin assertion stale; the original PR failed CI and received a P1 finding.

### Known Issues

- None accepted.

### Verification Evidence

- `node --test tests/workflows.test.mjs` passed all 8 tests on 2026-12-15.
- `pnpm run preflight` passed all 225 tests, workflow parity, sanitizer, baseline, syntax, and context checks on 2026-12-15.
- Current-head GitHub checks and Codex review remain pending until the branch update is pushed.
