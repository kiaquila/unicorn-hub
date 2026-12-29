# Spec: OSV Scanner 2.8.0

## Goal

Update the OSV scanner and reporter from v2.7.1 to v2.8.0 in the root workflow and the installable template.

## Acceptance Criteria

- Both workflow copies use the immutable v2.8.0 commit for the scanner and reporter.
- The existing workflow tests enforce the new pins and generated workflow parity.
- The scan arguments, triggers, permissions, and blocking vulnerability check retain their current behavior.

The parity check must reject a template left on v2.7.1. The pin assertions must reject a mutable version tag.
