# Replay File Format

Detailed specification for `.smoke/replays/<module>.replay.yaml` files.

## Purpose

Module summaries explain the flow in natural language.
Replay files help the next run execute the same flow faster with exact commands.

## File Naming

```text
.smoke/replays/<module>.replay.yaml
```

Examples:
- `auth-login-core.replay.yaml`
- `image-generation-core.replay.yaml`

## Schema

### Top-Level Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `flowId` | string | yes | Unique flow identifier |
| `module` | string | yes | Business module name |
| `status` | enum | yes | `validated` \| `failed` \| `pending` |
| `lastValidatedAt` | ISO 8601 | yes | Last successful validation timestamp |
| `executor` | string | yes | Execution tool (e.g. `xcodebuildmcp`) |
| `fallbackPolicy` | string | yes | Behavior when replay diverges (e.g. `visual-recover-and-refresh`) |
| `defaults` | object | no | Default values (bundleId, etc.) |
| `placeholders` | object | no | Run-specific value descriptions |
| `preconditions` | list | no | Required states before execution |
| `steps` | list | yes | Ordered execution steps |

### Step Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string | yes | Unique step identifier |
| `purpose` | string | yes | Human-readable description |
| `command` | string | yes | Exact executable command |
| `waitAfterSec` | number | yes | Pause duration after execution |
| `expectation` | string | no | Expected runtime result |
| `onFailure` | string | no | Fallback instruction |
| `screenshotStem` | string | no | Maps to screenshot filename |

## Example

```yaml
flowId: auth-login-core
module: auth-login-core
status: validated
lastValidatedAt: 2026-04-10T09:05:00Z
executor: xcodebuildmcp
fallbackPolicy: visual-recover-and-refresh
defaults:
  bundleId: com.example.app
placeholders:
  simulatorId: "resolved at runtime via xcodebuildmcp session"
  bundleId: "from adapter or project config"
preconditions:
  - app is installed on simulator
  - user is signed out
steps:
  - id: resetIfSignedIn
    purpose: ensure clean guest state
    command: >-
      xcodebuildmcp simulator uninstall-app
      --simulator-id {{simulatorId}}
      --bundle-id {{bundleId}}
      --output json
    waitAfterSec: 5
    expectation: app uninstalled, ready for fresh build
  - id: buildAndRun
    purpose: launch app from scratch
    command: >-
      xcodebuildmcp build-and-run
      --project {{projectPath}}
      --scheme {{scheme}}
      --simulator-id {{simulatorId}}
      --output json
    waitAfterSec: 5
    expectation: app launches to welcome or home screen
  - id: enterAuthSheet
    purpose: navigate to auth
    command: >-
      xcodebuildmcp ui-automation tap
      --simulator-id {{simulatorId}}
      --label "Get Started"
      --output json
    waitAfterSec: 3
    expectation: auth provider sheet visible
    screenshotStem: auth-sheet
```

## Replay Rules

1. Store exact executable commands, not paraphrased actions.
2. Use placeholders for run-specific values (`{{simulatorId}}`, `{{bundleId}}`, `{{projectPath}}`).
3. Every step must include `waitAfterSec`.
4. Default normal waits to 2-3 seconds unless the flow needs longer.
5. Treat replay files as curated fast paths, not raw transcripts.
6. If replay diverges from runtime UI, fall back to visual loop immediately.
7. Only overwrite a replay file after the replacement path is proven by runtime evidence.
8. Align screenshot prefixes with step order: step 1 -> `01-`, step 2 -> `02-`.
9. If `screenshotStem` is provided, use `<step-prefix>-<screenshotStem>.jpg`.

## Status Values

- `validated`: runtime path proven, ready for reuse.
- `failed`: last execution diverged or failed.
- `pending`: newly created, not yet proven.
