# QA Smoke Rule

> Framework: global smoke-test skill plus repo-owned module summaries, runbooks, cases, and adapters.

## Purpose

This rule defines how the project participates in the smoke-test skill.
The skill is global, but each project keeps durable testing knowledge inside the repo for reuse.

## When To Load

Load this rule when:
- Creating or updating smoke regression automation.
- Adding reusable UI verification flows.
- Generating or revising module summaries or runbooks.
- Designing project-specific smoke cases.
- Reviewing how the agent should persist smoke-testing knowledge.

## Core Principles

1. **Minimal user input.** Only a feature document, feature list, or natural-language scope is needed.
2. **Durable repo assets.** Stable knowledge belongs in repo-owned files, not temporary agent memory.
3. **Reuse before rediscovery.** Read existing modules, runbooks, and cases before exploring from scratch.
4. **Evidence required.** Every case should produce screenshots, summaries, or pass/fail checkpoints.
5. **Stable first path.** Prefer simulator-friendly, stable flows. Skip high-volatility dependencies unless explicitly requested.
6. **Module summaries over raw logs.** Summarize reusable knowledge by business module in natural language.

## Repo Asset Model

```text
.smoke/
  qa-smoke.md
  modules/
  replays/
  runbooks/
  cases/
  adapters/
  reports/
```

- `modules/` — Natural-language reusable module paths.
- `replays/` — Reusable fast-path command lists.
- `runbooks/` — Cross-module business paths and recovery notes.
- `cases/` — Machine-readable feature cases.
- `adapters/` — Project-specific execution knowledge.
- `reports/` — Local per-run folders (git-ignored).

## Module Summary Rule

Each business module has one summary file at `.smoke/modules/<module>.md` capturing:
- Goal
- Entry condition
- Happy path
- Runtime branches
- Blockers / system dialogs
- Success signals
- Recovery hints

## Input Contract

The skill accepts: PDFs, Markdown checklists, feature lists, natural-language scopes, optional module selection, optional evidence preference.

## Output Contract

Each execution should leave behind:
- Concise user-facing summary.
- Module-level results.
- Evidence references.
- Updated module summaries when a better path is learned.
- Updated repo assets when needed.

## Completion Gate

If a run discovers a new runtime path, hidden entry, or branch interaction, the touched replay file must be updated in the same run before completion.

## Compatibility

- Historical runs may reference `.smoke/evidence/...`.
- New runs write to `.smoke/reports/<timestamp>/`.
- Keep `.smoke/reports/` git-ignored.
- No migration unless explicitly requested.

## Project-Specific Priorities

Project-specific priorities belong in repo-owned module summaries, runbooks, or cases, not in the global skill contract.
