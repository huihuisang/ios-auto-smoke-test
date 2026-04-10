# Navigation Rules

Detailed strategy for UI navigation during smoke test execution.

## Core Principle

Runtime UI always wins over repository assumptions.

## Navigation Hierarchy

1. **Visible labels** (via `snapshot-ui` accessibility tree) — always try first.
2. **Screenshot-guided coordinates** — use only when labels are insufficient.
3. **Never** use code inspection to decide where to click.

## Runtime Truth

- Existing adapters and runbooks are hints, not truth.
- If runtime UI disagrees with repo assets, follow the runtime screen.
- Update repo assets afterward with proven knowledge.

## Verification Before Action

- Before tapping any control, verify it exists with `snapshot-ui` and/or screenshot.
- If a step says `tap Skip` or `tap Done`, confirm the control is actually visible.
- Do not assume a button exists because the module summary says so.

## System Dialog Handling

- System dialogs (permissions, password save, etc.) may not appear in `snapshot-ui`.
- When a blocking dialog appears, resolve it from live UI before continuing.
- Screenshot verification is essential for detecting system-level overlays.

## Coordinate Usage

When labels are insufficient:
- Take a screenshot first.
- Identify the target element visually.
- Use coordinates derived from the screenshot, not from code layout assumptions.
- Document the coordinate usage in the replay file for future reference.

## Replay Navigation

When replaying a stored path:
- Execute one command at a time.
- Wait `waitAfterSec` after each command.
- Verify expected state before moving to the next step.
- If any step produces unexpected UI, stop replay and switch to visual loop.

## Execution Tool

For iOS automation, use `xcodebuildmcp` exclusively:
- `snapshot-ui` for accessibility tree inspection.
- `screenshot` for visual verification.
- `ui-automation tap` for label-based interaction.
- `ui-automation tap-point` for coordinate-based interaction.

Do not fall back to raw `xcodebuild`, `simctl`, browser automation, or code-derived heuristics.
