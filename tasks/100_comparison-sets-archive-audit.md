# TASK: 100

**Author:** ChatGPT (tasks/ lane)  
**Model (suggested):** Auto  
**Status:** Proposed (awaiting human commit)

## Objective

Conduct an audit of the `archiveComparisonSet` functionality to ensure its integrity and performance.

## Scope

- Compare and assess the `archiveComparisonSet` function's implementation and its integration with existing modules.
- Relay data rule applies: read-only / diagnosis-only unless explicitly authorized in this task.

## Files to read

- 66_c4_6_comparison_sets_bridge.md
- 72_c5_4_legacy_map_audit.md

## Files expected to change

- NONE — read-only inventory

## Required behavior

1. Verify that the `archiveComparisonSet` function correctly archives a comparison set and does not affect existing sets.
2. Document any inconsistencies or issues during the verification process.

## Hard stops (stop and ask — do not proceed)

This task is NOT authorized to perform any of the following. If the work appears to require any of these, STOP and report instead of proceeding:

- schema change
- backend change
- database write
- credentials / secrets
- migration
- renderer / math / overlay changes

## Validation plan

- Evidence will be based on the examination of code and test results related to the `archiveComparisonSet` function.

## Rollback plan

- No actions are required that necessitate a rollback.

## Closeout required (Cursor writes this into results/)

- files changed
- validation evidence
- rollback command
- rejected scope
- VERIFIED or NOT VERIFIED
