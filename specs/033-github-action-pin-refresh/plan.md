# Plan: GitHub Action Pin Refresh

## Summary

Mirror Dependabot's root workflow updates into their source templates, update the corresponding test expectation, and validate the repository contract.

## Verification

| Acceptance criterion | Evidence |
| --- | --- |
| AC-001, NS-001, NS-002, NS-003 | Inspect both CI workflow copies for the same v7.2.0 immutable pin and otherwise unchanged behavior. |
| AC-002, NS-001, NS-002, NS-003 | Inspect both PR Guard workflow copies for the same v10.4.2 immutable pin and otherwise unchanged behavior. |
| AC-003 | Run `node --test tests/workflows.test.mjs`, including workflow parity and the explicit setup-uv pin assertion. |
| AC-004 | Run `pnpm run preflight`. |

## Risks

- Risk: generated workflows and installable templates drift.
  Mitigation: update the templates and run the render-equivalence check.
- Risk: an action update changes unrelated workflow behavior.
  Mitigation: limit the diff to immutable pins, the matching test expectation, and required feature memory.
