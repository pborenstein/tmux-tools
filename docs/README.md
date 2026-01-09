# Documentation Index

## User Documentation

| File | Description | Audience |
|------|-------------|----------|
| [../README.md](../README.md) | Installation, quick start, usage | Users |
| [COMMANDS.md](COMMANDS.md) | Tmux command reference tables | Users |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Common issues and solutions | Users |

## Developer Documentation

| File | Description | Audience |
|------|-------------|----------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Technical architecture, implementation | Developers |
| [DESIGN-PRINCIPLES.md](DESIGN-PRINCIPLES.md) | Design philosophy | Developers |
| [../CONTRIBUTING.md](../CONTRIBUTING.md) | Contribution guidelines | Contributors |
| [ROADMAP.md](ROADMAP.md) | Planned and completed improvements | Contributors |

## Development Tracking

**Token-efficient project tracking system** for LLM-optimized workflows.

| File | Description | Lines | Purpose |
|------|-------------|-------|---------|
| [CONTEXT.md](CONTEXT.md) | Current session hot state | ~50 | **Read this first** for session pickup |
| [IMPLEMENTATION.md](IMPLEMENTATION.md) | Phase progress tracker | ~600 | Detailed phase status and history |
| [DECISIONS.md](DECISIONS.md) | Architectural decisions | ~220 | Key decisions with context |
| [chronicles/](chronicles/) | Session history by phase | varies | Permanent detailed record |

**Session Pickup Workflow**:

1. **Start here**: Read [CONTEXT.md](CONTEXT.md) (30-50 lines) for current session state
2. **If needed**: Check [IMPLEMENTATION.md](IMPLEMENTATION.md) Phase 3 section for details
3. **For context**: Review recent entries in [chronicles/phase-3-documentation-evolution.md](chronicles/phase-3-documentation-evolution.md)
4. **For decisions**: Search [DECISIONS.md](DECISIONS.md) for architectural context

**Token Efficiency**: Session pickup reduced from ~200 lines to ~50 lines (75% reduction).

## Quick Paths

**New users**: [README.md](../README.md) → [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

**Developers**: [CONTRIBUTING.md](../CONTRIBUTING.md) → [ARCHITECTURE.md](ARCHITECTURE.md) → [DESIGN-PRINCIPLES.md](DESIGN-PRINCIPLES.md)

**Integrators**: [README.md - Scripting](../README.md#scripting) → [ARCHITECTURE.md - Command Dispatch](ARCHITECTURE.md#command-dispatch)

**Contributors** (session pickup): [CONTEXT.md](CONTEXT.md) → [IMPLEMENTATION.md](IMPLEMENTATION.md) → [chronicles/](chronicles/)
