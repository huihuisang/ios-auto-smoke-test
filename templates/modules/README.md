# Module Summaries

This directory stores reusable smoke knowledge by business module.

## Why Module-First

A single smoke run may touch many modules, but reusable knowledge usually belongs to one module at a time.

Examples: auth-register, auth-login, onboarding, paywall, daily-claim, create-image, create-video, library-browse.

## File Naming

One markdown file per business module:

```text
.smoke/modules/<module>.md
```

Rules:
- Lowercase English.
- Separate words with `-`.
- Keep names stable once adopted.
- Prefer business meaning over page-widget naming.

## What Belongs Here

Reusable runtime knowledge only:
- Module goal
- Entry condition
- Main happy path
- Runtime branches seen at runtime
- Blockers or system dialogs
- Success signals
- Recovery hints

## What Does Not Belong Here

- Step-by-step command transcripts.
- Replay command paths (those belong in `replays/`).
- Temporary debugging noise.
- Screenshots embedded in markdown.

## Recommended Flow

1. Before running a module, read its summary if it exists.
2. During execution, trust runtime `snapshot-ui` and screenshots over old assumptions.
3. After the run, update only modules that gained new proven knowledge.
