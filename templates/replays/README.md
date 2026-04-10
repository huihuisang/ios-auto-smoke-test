# Replay Paths

This directory stores reusable fast paths for proven smoke flows.

## Why This Exists

Module summaries explain the flow.
Replay files help the next run execute the same flow faster.

## File Naming

One replay file per reusable module or flow:

```text
.smoke/replays/<module>.replay.yaml
```

## Required Fields

Each replay file should include:
- `flowId`, `module`, `status`, `lastValidatedAt`
- `executor`, `fallbackPolicy`
- `defaults`, `placeholders`, `preconditions`
- `steps` (ordered list)

Each step should include:
- `id`, `purpose`, `command`, `waitAfterSec`

Optional step fields:
- `expectation`, `onFailure`, `screenshotStem`

## Replay Rules

- Store exact executable commands, not summaries.
- Use placeholders for run-specific values.
- Include `waitAfterSec` for every step.
- Default normal waits to 2-3 seconds.
- Verify expected runtime state after each step.
- If replay fails, switch to visual loop immediately.
- Refresh replay only after replacement path is proven.
- Align screenshot prefixes with step order.
