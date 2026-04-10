---
name: ios-auto-smoke-test
description: "Automated smoke testing for iOS apps via simulator. Replay-first execution, module-based knowledge, runtime UI evidence. Use when verifying iOS core flows, creating smoke regression coverage, or evolving reusable smoke-test assets."
license: MIT
metadata:
  author: huisang
  version: "1.0.0"
  platform: iOS
---

# iOS Auto Smoke Test

## Purpose

Turn a requested iOS feature scope into reusable smoke automation assets plus an executable validation path.
Execution is driven by runtime UI evidence, not code-derived click positions.

## Defaults

- Simulator-first execution.
- Repo-owned assets under `.smoke/`.
- Reuse existing runbooks, module summaries, and cases before rediscovering.
- Replay-first execution when a validated replay file exists.
- Continue through the full case batch even if one case fails.
- Default `evidenceMode` to `smart`.
- Store each run under `.smoke/reports/<timestamp>/`.
- Keep `.smoke/reports/` git-ignored (local runtime output).
- Use `xcodebuildmcp` CLI for build, run, UI snapshot, screenshot, and simulator automation.
- Runtime `snapshot-ui` plus screenshots are the source of truth.
- Prefer visible labels first, then screenshot-guided coordinates.
- Never infer tap targets from code structure or SwiftUI hierarchy guesses.

## Invocation

Accept either natural language or lightweight key-value hints.

### Input Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `scope` | string | — | Free-form testing scope |
| `modules` | string[] | — | Business modules to run |
| `evidenceMode` | enum | `smart` | `smart` \| `screenshots` \| `video` \| `both` |
| `evidenceRoot` | string | `.smoke/reports/<timestamp>/` | Override run output root |
| `platform` | string | iOS | Execution platform |
| `constraints` | string[] | — | Limits such as `skip payment` |

### Input Sources

Accept any of: product/regression PDFs, Markdown checklists, feature lists, or natural-language scopes.

### Normalization Rules

- If `modules` is provided, use it as the execution selection.
- If only `scope` is provided, infer modules from scope.
- If `evidenceMode` is missing, use `smart`.
- If `evidenceRoot` is missing, use `.smoke/reports/<timestamp>/`.

### Examples

```
/run-smoke
/run-smoke evidenceMode=screenshots
/run-smoke modules=auth-register,onboarding evidenceMode=video
/run-smoke scope="verify register to create-image core path"
```

## Bootstrap

If the target project has no `.smoke/` directory, bootstrap before doing any smoke-specific work:

```bash
cp -r <skill-path>/templates/ <project-root>/.smoke/
```

One command, one Bash call. After bootstrap, treat `.smoke/` as the project-local source of truth.

## Workflow

1. Read user-provided testing scope.
2. If `.smoke/qa-smoke.md` is missing, bootstrap (see above).
3. Read existing `.smoke/` assets.
4. Inspect repo only to identify app entry, target, test target, and business scope.
5. Generate or update: module summaries, runbooks, cases, adapters, reports.
6. Resolve evidence capture policy.
7. Before each module run, read matching module summary and replay file if they exist.
8. Resolve run folder under `.smoke/reports/<timestamp>/`.
9. Try replay path first for current module:
   - Execute each stored command in order.
   - Wait `waitAfterSec` after each command.
   - Verify expected runtime signal before next step.
   - If replay diverges, stop immediately and switch to visual loop.
10. Execute the runtime loop:
    - `BUILD`: run with `xcodebuildmcp`.
    - `ORIENT`: use `snapshot-ui` and screenshot to determine active screen.
    - `NAVIGATE`: visible labels first, screenshot-guided coordinates only when needed.
    - `CAPTURE`: checkpoint screenshots, video per evidence policy.
    - `ANALYZE`: compare screenshot vs expected state before continuing.
11. Only update repo assets after runtime path is proven by evidence.
12. Update only touched module summaries and replay files.
13. Write results to `report.md` and update repo assets for reuse.
14. **Completion gate**: if any new runtime path/entry/branch is discovered, the touched replay file MUST be updated in the same run before marking complete.

## Repo Asset Layout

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

## Module Summary Model

One file per business module at `.smoke/modules/<module>.md`.

Each summary captures:
- Goal
- Entry condition
- Happy path (natural language)
- Runtime branches
- Blockers / system dialogs
- Success signals
- Recovery hints

Do not turn module summaries into raw command logs.
Replay commands belong in `.smoke/replays/`.

## Replay Path Model

One file per module at `.smoke/replays/<module>.replay.yaml`.

See `references/replay-format.md` for the full YAML schema.

Key rules:
- Store exact executable commands, not paraphrased actions.
- Use placeholders (`{{simulatorId}}`, `{{bundleId}}`) for run-specific values.
- Every step must include `waitAfterSec`.
- Align screenshot prefixes with step order: step 1 -> `01-`, step 2 -> `02-`.
- If replay diverges, fall back to visual loop; only refresh replay after new path is proven.

## Navigation Rules

- Runtime UI always wins over repository assumptions.
- Existing adapters and runbooks are hints, not truth.
- Never decide next click from code inspection alone.
- If runtime UI disagrees with repo assets, follow runtime and update assets afterward.
- Resolve blocking system dialogs from live UI before continuing.
- Verify visible controls with `snapshot-ui`/screenshot before tapping.

See `references/navigation-rules.md` for detailed strategy.

## Execution Constraint

For iOS automation, use `xcodebuildmcp` plus runtime UI inspection.
Do not fall back to raw `xcodebuild`, `simctl`, browser automation, or code-derived coordinate heuristics.

## Evidence Contract

See `references/evidence-modes.md` for detailed evidence capture rules.

Summary:
- `smart` (default): checkpoint screenshots + video for failed/blocked/critical cases.
- `screenshots`: checkpoint screenshots only.
- `video`: case video only.
- `both`: screenshots + video.

Evidence policy:
- Save under `.smoke/reports/<timestamp>/`.
- Write summary to `report.md`.
- Prefix screenshots with step order (`01-`, `02-`).
- Reference media with relative paths.
- Keep `.smoke/reports/` git-ignored.

## Output Requirements

Return:
- Overall smoke status
- Modules selected for this run
- Per-case pass/fail/blocked status
- Evidence mode used
- Report root and artifact paths
- Navigation basis: labels, coordinates, or both
- Updated repo assets (modules, replays, runbooks, cases, adapters)
- Next actions needed for stability

## Topic Router

| Topic | Reference |
|-------|-----------|
| Evidence capture | `references/evidence-modes.md` |
| Replay YAML format | `references/replay-format.md` |
| Navigation strategy | `references/navigation-rules.md` |
