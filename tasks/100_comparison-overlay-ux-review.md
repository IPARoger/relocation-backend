# TASK: 100

**Author:** ChatGPT (tasks/ lane)  
**Model (suggested):** Auto  
**Status:** Proposed (awaiting human commit)

## Objective

Conduct a UX review of the newly implemented comparison overlay to gather feedback on usability.

## Scope

- Evaluation of the comparison overlay in the user interface.
- Relay data rule applies: read-only / diagnosis-only unless explicitly authorized in this task.

## Files to read

- `99_cux4_comparison_overlay.md`  
- `results/` (for evidence from previous tasks)

## Files expected to change

- NONE — read-only inventory

## Required behavior

1. Gather usability feedback from users interacting with the comparison overlay.
2. Document observations regarding user experience and any potential improvements.

## Hard stops (stop and ask — do not proceed)

This task is NOT authorized to perform any of the following. If the work appears to require any of these, STOP and report instead of proceeding:

- schema change
- backend change
- database write
- credentials / secrets
- migration
- renderer / math / overlay changes

## Validation plan

- Compile user feedback and document findings in a new results entry for reference.

## Rollback plan

- No rollback required as this is a read-only task.

## Closeout required (Cursor writes this into results/)

- files changed
- validation evidence
- rollback command
- rejected scope
- VERIFIED or NOT VERIFIED
