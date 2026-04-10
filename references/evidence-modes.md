# Evidence Modes

Detailed rules for evidence capture during smoke test execution.

## Supported Modes

### `smart` (default)

- Take required checkpoint screenshots for all cases.
- Automatically keep video for failed, blocked, or critical cases.
- Best balance of coverage and storage.

### `screenshots`

- Keep checkpoint screenshots only.
- No video capture unless user explicitly requests it.

### `video`

- Record video for executed case paths.
- Use screenshots only when user explicitly asks.

### `both`

- Keep both checkpoint screenshots and case videos.
- Maximum evidence coverage.

## Evidence Policy Rules

- Save each run under `.smoke/reports/<timestamp>/`.
- Write the run summary to `.smoke/reports/<timestamp>/report.md`.
- Keep long-lived knowledge in `modules/`, `replays/`, `runbooks/`, `cases/`, and `adapters/`, not in report files.
- Prefer `xcodebuildmcp` screenshot for checkpoints.
- Prefer `xcodebuildmcp` simulator video for failed/blocked/critical cases.
- Only record artifact paths after confirming files exist and are non-empty.

## Screenshot Naming

- Prefix with execution-order number: `01-`, `02-`, `03-`.
- Add a readable semantic suffix: `01-home-launch.jpg`, `02-auth-sheet.jpg`.
- When replay is active, reuse the same order as the replay step list.
- If `screenshotStem` is provided in replay, use `<step-prefix>-<screenshotStem>.jpg`.

## Report Layout

```text
.smoke/reports/<timestamp>/
  report.md              # Run summary
  screenshots/
    01-home-launch.jpg
    02-auth-provider-sheet.jpg
    ...
  videos/
    case-name.mp4
  logs/                  # Optional, keep only when needed
```

## Media References

- Reference screenshots and videos from `report.md` using relative paths.
- Example: `screenshots/01-home-launch.jpg`.
- Keep `.smoke/reports/` git-ignored so runtime outputs stay local.

## Logging Policy

Keep `report.md`, screenshots, and video by default.

Raw step-by-step logs are optional and should be kept only when:
- The run failed.
- The run was blocked.
- The user explicitly requested raw logs.
- Additional forensic detail is needed.

Replay files are not raw logs. They are curated command paths for future reuse.

## Compatibility

- Historical runs may reference `.smoke/evidence/...` paths.
- New runs should write to `.smoke/reports/<timestamp>/`.
- No migration required unless the user explicitly asks.
