# Spec: GitHub Action Pin Refresh

## Goal

Update `actions/setup-node` and `astral-sh/setup-uv` while keeping generated workflows, installable templates, and workflow tests synchronized.

## Scope

In scope:

- update `actions/setup-node` from v7.1.0 to v7.2.0
- update `astral-sh/setup-uv` from v10.4.0 to v10.4.2
- preserve immutable commit pins in root and template workflows
- update the matching workflow-test expectation

Out of scope:

- changing workflow behavior, triggers, permissions, gates, or security policy
- changing package-manager or runtime versions

## Acceptance Criteria

- AC-001: Root and template CI workflows use the v7.2.0 `actions/setup-node` commit pin.
- AC-002: Root and template PR Guard workflows use the v10.4.2 `setup-uv` commit pin.
- AC-003: Workflow tests expect the updated immutable pin and root/template parity passes.
- AC-004: The complete repository preflight passes.

## Negative Scenarios

- NS-001: The update must not leave installable templates on the previous action versions.
- NS-002: No action may be referenced by a mutable tag.
- NS-003: Existing workflow behavior, triggers, permissions, gates, and policy arguments must remain unchanged.
