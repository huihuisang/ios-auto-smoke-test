# iOS Auto Smoke Test

A [Claude Code](https://claude.ai/claude-code) skill for automated iOS smoke testing via simulator. Replay-first execution, module-based knowledge, runtime UI evidence.

## What This Skill Covers

| Category | Topics |
|----------|--------|
| **Execution** | Simulator build & run, replay-first paths, visual loop fallback |
| **Evidence** | Screenshots, video capture, smart mode, checkpoint naming |
| **Knowledge** | Module summaries, replay YAML files, runbooks, adapters |
| **Navigation** | Label-first tapping, snapshot-ui verification, coordinate fallback |
| **Reporting** | Per-run reports, case pass/fail/blocked, evidence references |

## Installation

### Claude Code

```bash
# Option 1: symlink into skills directory
ln -s /path/to/ios-auto-smoke-test ~/.claude/skills/ios-auto-smoke-test

# Option 2: add to Claude Code settings
# Add the skill path in your project or global configuration
```

### Cursor

Add a minimal command file pointing to the skill:

```markdown
# .cursor/commands/run-smoke.md
Use the ios-auto-smoke-test skill at <path-to-skill>/SKILL.md
```

### Codex

Reference the skill in your agent configuration or context.

## Usage

Once installed, invoke the skill:

```
/run-smoke
/run-smoke modules=auth-login,image-generation evidenceMode=screenshots
/run-smoke scope="verify login to create-image core path"
```

On first run, the skill bootstraps a `.smoke/` directory in your project from `templates/`.

## Project Structure After Bootstrap

```
your-ios-project/
└── .smoke/                    # Created from templates/
    ├── qa-smoke.md            # Project smoke rules
    ├── modules/               # Module summaries (natural language)
    ├── replays/               # Fast-path replay files (YAML)
    ├── runbooks/              # Cross-module playbooks
    ├── cases/                 # Case suite definitions
    ├── adapters/              # Project-specific config (accounts, simulator)
    └── reports/               # Per-run output (git-ignored)
```

## Skill Structure

```
ios-auto-smoke-test/
├── SKILL.md                   # Main skill entry point
├── README.md                  # This file
├── LICENSE
├── templates/                 # Bootstrap templates for target projects
│   ├── README.md
│   ├── qa-smoke.md
│   ├── modules/
│   │   ├── README.md
│   │   ├── TEMPLATE.md
│   │   └── index.md
│   ├── replays/
│   │   └── README.md
│   └── reports/
│       └── .gitignore
└── references/                # Detailed reference documents
    ├── evidence-modes.md
    ├── replay-format.md
    └── navigation-rules.md
```

## Key Concepts

### Module-First Knowledge

Runtime knowledge is organized by business module, not by run chronology. Each module gets its own summary file describing the proven path, branches, blockers, and recovery hints.

### Replay-First Execution

When a validated replay file exists, the skill executes it step-by-step before falling back to the visual discovery loop. This makes repeated runs faster and more stable.

### Completion Gate

If a run discovers a new runtime path, entry, or branch, the touched replay file must be updated in the same run before completion.

## Requirements

- iOS project with Xcode
- `xcodebuildmcp` CLI for simulator automation
- Claude Code, Cursor, or Codex as the AI agent

## License

MIT
