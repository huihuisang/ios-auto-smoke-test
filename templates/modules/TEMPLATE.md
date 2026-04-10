# `<module-name>` Module Summary

## Goal

- What does this module need to prove?

## Entry Condition

- Which screen or state should the run start from?

## Happy Path

1. Describe the shortest stable runtime path in natural language.
2. Keep each step human-readable.
3. Prefer visible labels and runtime cues over code-derived assumptions.

## Runtime Branches

- What alternative screens or interruptions may appear?

Examples:
- System password-save dialog
- Reward sheet before onboarding
- Paywall shown after onboarding result

## Blockers

- Which blockers cannot be resolved by labels alone?

Examples:
- System dialogs not visible to `snapshot-ui`
- Runtime-only overlays
- Delayed modals that require re-checking screenshots

## Success Signals

- What evidence proves this module passed?

Examples:
- A visible success page
- CTA changes from disabled to enabled
- Balance changes
- A new card appears in the result list

## Recovery Hints

- If this module fails, how should the next run recover?

## Evidence Notes

- Which screenshots are worth keeping?
- When should video be retained?

## Last Proven Update

- Date:
- Environment:
- Evidence root:
