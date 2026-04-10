# Smoke Assets

This directory stores durable smoke-test knowledge for the repository.

## Why This Exists

The smoke-test skill is global, but each project needs repo-owned knowledge so future runs can reuse validated paths instead of rediscovering the app from scratch.

## Layout

```text
.smoke/
  qa-smoke.md          # Project smoke rule
  modules/             # Natural-language module summaries
  replays/             # Fast-path command lists (YAML)
  runbooks/            # Cross-module playbooks
  cases/               # Machine-readable case suites
  adapters/            # Project-specific execution config
  reports/             # Local per-run output (git-ignored)
```

## Report Layout

```text
.smoke/reports/<timestamp>/
  report.md
  screenshots/
    01-home-launch.jpg
    02-auth-provider-sheet.jpg
  videos/
    case-name.mp4
  logs/                # Optional, keep only when needed
```

## Asset Types

- `modules/` — Natural-language summaries for reusable business-module paths.
- `replays/` — Ordered fast-path command lists for proven module flows.
- `runbooks/` — Human-readable execution playbooks and recovery guidance.
- `cases/` — Machine-readable smoke cases and suite definitions.
- `adapters/` — Project-specific execution knowledge (accounts, simulator config).
- `reports/` — Local run folders with `report.md`, screenshots, videos, and logs.

## Module-First Rule

Store reusable runtime knowledge by business module, not by run chronology.

Each module summary should capture:
- Module goal
- Entry condition
- Happy path
- Runtime branches
- Blockers and system dialogs
- Success signals
- Recovery hints

Replay commands live under `replays/`, not inside module summaries.

## Evidence Modes

- `smart` (default) — Checkpoint screenshots + video for failed/blocked/critical.
- `screenshots` — Checkpoint screenshots only.
- `video` — Case video only.
- `both` — Screenshots + video.

## Screenshot Naming

Name screenshots in execution order with a two-digit prefix plus semantic suffix.
When replay is active, the prefix should match the replay step index.

## Logging Policy

Keep `report.md`, screenshots, and video by default.
Raw logs are optional — keep only for failed/blocked runs or when explicitly requested.

## Reports

- Keep `.smoke/reports/` git-ignored (local runtime output).
- Reference media from `report.md` with relative paths.
- Historical runs using `.smoke/evidence/...` remain valid.
