# gzh-cli-shellforge

## Development workflow — user decision 2026-11-18

- Use the CE task runtime for worktree lifecycle and integration:
  `ce task run-doctor`, `run-start <card-id> --type <type>`, work and push in
  the task worktree, `run-status`, then `run-finish` from the primary checkout.
  `.ce/task-runtime.yaml` is the tracked declaration; worktree placement comes
  from the machine's CE defaults. This replaces the 2026-11-06 plain-Git rule.
- This repository keeps no task board. Its cards live only in the
  gzh-cli-devbox board; name the run after that card's ID. `tasks/` is ignored
  here; do not create cards or receipts in this repository.
- Run the repository's applicable source checks and keep failures visible.
  Documentation and workflow-only changes require diff checks and relevant
  Markdown/configuration or workflow checks; do not require unrelated Go test
  suites for prose edits.
- GitLab CI is not required to build, test, or contribute. GitHub Actions and
  server-side branch rules are separate and must still be respected where present.
- Preserve in-file locked regions. Do not change machine-global installed tools
  or unrelated repositories as part of this repository's workflow.

LLM-optimized guidance for working with this repository.

______________________________________________________________________

Use [the CI declaration](dva.yml) and `dva ci --list --json` to choose a gate.
Follow `quality:verification-workflow` for evidence. The optional `dva ci context`
profile requires CE and checks resolved documentation references locally.

## Project Context

**Binary**: `gz-shellforge`
**Module**: `github.com/gizzahub/gzh-cli-shellforge`
**Go Version**: 1.25+
**Architecture**: Standard CLI (Cobra-based)

### Core Principles

- **Interface-driven design** with Go interfaces
- **Shell safety**: Sanitize commands, prevent injection
- **Dotfile management**: Safe handling, always backup
- **Modular packages**: Separation of concerns

______________________________________________________________________

## Shared Library (gzh-cli-core)

**CRITICAL**: Use `gzh-cli-core` for common utilities. DO NOT duplicate locally.

| Package  | Purpose                                   |
| -------- | ----------------------------------------- |
| logger   | Structured logging                        |
| testutil | Test helpers (TempDir, Assert\*, Capture) |
| errors   | Error types and wrapping                  |
| config   | Config loading                            |
| cli      | CLI flags and output                      |
| version  | Version info                              |

```go
import (
    "github.com/gizzahub/gzh-cli-core/logger"
    "github.com/gizzahub/gzh-cli-core/errors"
    "github.com/gizzahub/gzh-cli-core/testutil"
)
```

______________________________________________________________________

## Package Architecture

### Internal Packages

| Package               | Purpose                                          |
| --------------------- | ------------------------------------------------ |
| `internal/app`        | Application services (Builder, DeployService)    |
| `internal/cli`        | Command handlers (build, deploy, validate, etc.) |
| `internal/cli/errors` | CLI error handling                               |
| `internal/cli/output` | Result formatting                                |
| `internal/domain`     | Module, Manifest, Graph                          |
| `internal/infra`      | File system, External services                   |

### Public Packages (pkg/)

| Package        | Purpose             |
| -------------- | ------------------- |
| `pkg/dotfiles` | Dotfile management  |
| `pkg/shell`    | Shell configuration |
| `pkg/template` | Template engine     |
| `pkg/backup`   | Backup operations   |
| `pkg/sync`     | Synchronization     |

______________________________________________________________________

## Development Workflow

### Verification sources

For source changes, the pre-commit gate is the `quality` target in
[quality rules](.make/quality.mk). The shorter `check` target prepares the
pinned linter and delegates to the [CI declaration](dva.yml). It cannot
satisfy the full quality gate. Keep the documentation-only exception above.
See [development targets](.make/dev.mk) and [test targets](.make/test.mk)
for the local loop and coverage.

### Critical Requirements

- Test coverage: 80%+ for core logic
- **Sanitize shell inputs** - prevent command injection
- **Safe file operations** - validate paths, check permissions

______________________________________________________________________

## CLI Commands

### Build & Deploy Workflow

```bash
# Build configuration (OS auto-detected, outputs to ./build/)
gz-shellforge build

# Preview build output
gz-shellforge build --dry-run

# Deploy to home directory with backup
gz-shellforge deploy --backup

# Full workflow
gz-shellforge build && gz-shellforge deploy --dry-run
gz-shellforge build && gz-shellforge deploy --backup
```

### Key Commands

| Command    | Purpose                                                                  |
| ---------- | ------------------------------------------------------------------------ |
| `build`    | Generate shell config from modules (OS auto-detected, default: ./build/) |
| `deploy`   | Copy built files to actual paths (~/.zshrc, etc.)                        |
| `validate` | Check manifest and module files                                          |
| `list`     | List available modules                                                   |
| `backup`   | Backup current shell configurations                                      |
| `restore`  | Restore from backup                                                      |

### Build Options

- `--os` - Target OS (auto-detected if omitted)
- `--output-dir` - Output directory (default: `./build/`)
- `--shell` - Shell type (zsh, bash, fish)
- `--target` - Specific targets to build (zshrc, zprofile, etc.)
- `--dry-run` - Preview without writing files

### Deploy Options

- `--build-dir` - Build directory (default: `./build/`)
- `--backup` - Backup existing files before overwriting
- `--dry-run` - Preview without deploying

______________________________________________________________________

## Code Style

- **Binary name**: `gz-shellforge`
- **Interface-driven**: Use interfaces for testability
- **Error handling**: Use structured errors with context
- **Shell safety**: Always validate and sanitize user inputs
- **Dotfile handling**: Preserve originals, create backups

### Commit Format

```
{type}({scope}): {description}
```

**Types**: feat, fix, docs, refactor, test, chore
**Scope**: REQUIRED (cmd, internal, pkg/dotfiles, pkg/shell)

______________________________________________________________________

## Quick FAQ

**Where to add new commands?** → `cmd/shellforge/`
**Where to add shell logic?** → `internal/shell/`
**Where to add public APIs?** → `pkg/{feature}/`
**How to handle dotfiles?** → Use `pkg/dotfiles` with backups
**AI-prohibited files?** → See `.claudeignore`

______________________________________________________________________

**Last Updated**: 2026-01-19 (Breaking change: removed legacy --single-output mode)
