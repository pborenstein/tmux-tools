# Architectural Decisions

This document records significant architectural and design decisions made during tmux-tools development. Each decision includes context, rationale, alternatives considered, and consequences.

**Format**: Heading-based for grep-friendly searching. Each decision is a heading with structured sections.

**Usage**: `grep "DEC-" DECISIONS.md` to list all decisions, or `grep -A 20 "DEC-003"` to see full decision.

---

## DEC-001: Modular Library Architecture (2025-09-27)

**Status**: ✅ Implemented

**Context**:

Initial version used monolithic bash scripts (`tmux-status.sh`, `tmux-overview`) with duplicated code and tight coupling. As features grew (themes, config, renaming), scripts became unwieldy and hard to maintain.

**Decision**:

Refactor into modular library architecture with separated concerns:

- `lib/tmux_core.sh` - Core tmux operations and data retrieval
- `lib/tmux_display.sh` - Display formatting and layout
- `lib/tmux_colors.sh` - Color theming system
- `lib/tmux_config.sh` - Configuration handling
- `tmux-tools` - Unified command interface
- Maintain backward compatible scripts

**Alternatives Considered**:

1. **Continue with monolithic scripts**: Simpler initially, but increasingly hard to maintain
2. **Rewrite in Python/Ruby**: More features, but adds runtime dependency
3. **Separate binaries per command**: Simpler loading, but duplicated code
4. **Full framework (argparse, etc)**: More structure, but excessive for bash

**Consequences**:

Positive:
- Clear separation of concerns (~200-280 lines per module)
- Reusable components across commands
- Easier testing and modification
- Single sourcing for all scripts

Negative:
- Slightly slower startup (sources 4 libraries)
- More files to manage
- Need to coordinate changes across modules

**Related**: This enabled DEC-005 (YAML config) and DEC-007 (theme system).

**References**:
- Commit a5533d4: "Legendary refactor - Transform tmux-tools into modular powerhouse"
- docs/ARCHITECTURE.md for detailed module descriptions

---

## DEC-002: Scope Clarification - Inspector, Not Manager (2025-09-28)

**Status**: ✅ Implemented

**Context**:

Early documentation characterized tmux-tools as a "session management toolkit", implying lifecycle control (create/destroy/attach/detach). This was misleading - the tool only inspects and renames existing sessions, it doesn't control them.

**Decision**:

Clarify scope explicitly as "session inspector and naming utility":

**What tmux-tools DOES**:
- Session/window/pane inspection and status display
- Session and window renaming with intelligent name pools
- Data export via JSON for automation
- Visual organization and monitoring

**What it does NOT do**:
- Session lifecycle management
- Workspace orchestration
- tmux server management

**Alternatives Considered**:

1. **Expand to full session manager**: Add create/destroy/attach - rejected as scope creep
2. **Rename tool to tmux-inspect**: Clearer, but loses established name
3. **Keep vague description**: Easier, but misleading to users

**Consequences**:

Positive:
- Clear user expectations
- Focused development direction
- Documentation accurately represents capabilities
- Easier to explain tool purpose

Negative:
- Some users may expect more functionality
- Had to update all documentation

**Related**: Informed design principle of "read-only operations" (except renaming).

**References**:
- Commit ba00d71: "Correct project scope from session management to inspection"
- docs/DESIGN-PRINCIPLES.md principle #5: Respectful Enhancement

---

## DEC-003: Control Mode Indicator Evolution (2025-11-13)

**Status**: ✅ Implemented

**Context**:

Control mode clients (non-interactive, often for automation) need visual distinction from regular attached clients. Initial design used 'C' suffix, which was noisy and inconsistent with attachment indicators.

**Decision**:

Use underlined attachment indicator for control mode:

- Normal attached: `•` (bullet)
- Control mode: `•` (underlined bullet)
- Detached: `-` (dash)

**Evolution**:
1. Initial: 'C' suffix (e.g., "oslo C")
2. Iteration 1: '+' symbol (e.g., "oslo+")
3. Final: Underlined attachment indicator

**Alternatives Considered**:

1. **Separate column**: Clearer, but wastes space
2. **Color coding**: Subtle, but not accessible
3. **Keep 'C' suffix**: Simple, but visually cluttered
4. **'+' symbol**: Clean, but introduces new symbol convention
5. **Underlined indicator**: Reuses existing attachment visual language

**Consequences**:

Positive:
- Minimal visual noise
- Consistent with attachment indicator pattern
- No extra columns needed
- Works in monochrome terminals

Negative:
- Underline may not render in all terminals
- Requires ANSI escape code support

**Related**: Part of client info display work (DEC-006).

**References**:
- Commit c1d90eb: "Redesign control mode indicator to use underlined attachment indicator"
- Commits 2f4e220, 6a6367a: Earlier iterations with 'C' and '+'

---

## DEC-004: Token-Efficient Documentation Tracking (2026-01-09)

**Status**: 🔄 In Progress

**Context**:

Traditional project documentation requires ~200 lines read per LLM session pickup (full IMPLEMENTATION.md scan to find current phase). This wastes tokens and slows session startup. Need system optimized for LLM workflows.

**Decision**:

Implement token-efficient tracking separating hot state from cold storage:

**Core files**:
- `CONTEXT.md` - Current session state (30-50 lines, read every session)
- `IMPLEMENTATION.md` - Phase progress tracker (400-600 lines)
  - Completed phases: 3-5 bullets + link to chronicles
  - Current phase: Detailed (200-300 lines)
- `DECISIONS.md` - Architectural decisions (heading-based, grep-friendly)
- `chronicles/phase-N.md` - Detailed session history

**Key changes from traditional docs**:
- CONTEXT.md replaces reading IMPLEMENTATION.md for pickup (200→50 lines)
- IMPLEMENTATION.md compressed 40% (completed phases now 3-5 bullets)
- Chronicle entries 45% shorter (36→15-20 lines, slim template)
- Heading-based DECISIONS.md (grep-friendly, not table format)

**Alternatives Considered**:

1. **Keep traditional CHANGELOG**: Standard, but not optimized for LLM context
2. **Single PROGRESS.md file**: Simpler, but grows unbounded
3. **Git-only history**: Minimal, but poor discoverability
4. **Notion/Linear integration**: Rich features, but external dependency

**Consequences**:

Positive:
- 75% reduction in session pickup tokens (~200→~50 lines)
- 45% reduction in chronicle entry size
- Single file read for session pickup
- Grep-friendly decision format
- Scales with project growth

Negative:
- More files to maintain
- Requires discipline to update CONTEXT.md
- Initial setup effort for existing projects
- Need to keep CONTEXT.md in sync with IMPLEMENTATION.md

**Related**: Follows plinth:project-tracking skill patterns.

**References**:
- /Users/philip/projects/plinth/skills/project-tracking/PROJECT-TRACKING.md
- This implementation tracked in chronicles/phase-3-documentation-evolution.md

---

## DEC-005: YAML Configuration Format (2025-10-01)

**Status**: ✅ Implemented

**Context**:

Tool needed user configuration for themes, pager preferences, and custom name pools. Bash has limited native config parsing - needed human-friendly format that's easy to parse.

**Decision**:

Use YAML for configuration file (`~/.tmux-tools.yaml`):

```yaml
display:
  theme: "default"
  pager: "auto"

naming:
  session_pool: "cities"
  custom_sessions:
    - "dev"
    - "work"
```

Parse using simple bash parsing (no external dependencies) for basic key-value structure.

**Alternatives Considered**:

1. **INI format**: Simple, but limited nesting
2. **JSON**: Standard, but requires jq or manual parsing
3. **TOML**: Clean, but needs parser
4. **Shell source file**: Native, but security risk
5. **Environment variables only**: Simple, but inflexible

**Consequences**:

Positive:
- Human-readable and editable
- Supports nesting and lists
- Industry standard format
- Can parse subset with bash builtins

Negative:
- Full YAML parsing complex (only support subset)
- Indentation-sensitive syntax
- No built-in bash support (manual parsing)

**Related**: Enables DEC-007 (theme system) and custom naming pools.

**References**:
- lib/tmux_config.sh for YAML parsing implementation
- examples/tmux-tools.yaml for full config example

---

## DEC-006: City-Based Session Naming (2025-09-27)

**Status**: ✅ Implemented

**Context**:

Default tmux session names are numeric (0, 1, 2) which are meaningless. Need memorable, pleasant names that help distinguish sessions without being cute or unprofessional.

**Decision**:

Use city names as session naming pool:

**Default pool**: rio, oslo, lima, bern, cairo, tokyo, paris, milan, berlin, sydney, boston, madrid

**Characteristics**:
- Short (4-6 letters preferred)
- Globally recognizable
- Phonetically distinct
- No cultural/political baggage
- Pleasant to read and say

**Conflict resolution**: Advance to next available name (no number suffixes like "tokyo-1").

**Alternatives Considered**:

1. **Greek letters**: Technical, but unfamiliar to many
2. **Phonetic alphabet**: Clear, but military connotation
3. **Colors**: Simple, but limited variety
4. **Animals**: Fun, but unprofessional feeling
5. **Descriptive names**: Contextual, but hard to auto-generate

**Consequences**:

Positive:
- Memorable and distinctive
- Natural variety (12 names in default pool)
- Globally accessible
- Professional tone
- Pleasant aesthetics

Negative:
- May run out with >12 concurrent sessions
- Personal preferences vary
- Some cities may have connotations

**Related**: Complemented by directory-based window naming.

**References**:
- docs/DESIGN-PRINCIPLES.md principle #4: Contextual Naming
- lib/tmux_core.sh rename functions

---

## DEC-007: Theme System Architecture (2025-10-01)

**Status**: ✅ Implemented

**Context**:

Different users and terminals need different color schemes. Need flexible theming without hardcoding colors throughout codebase.

**Decision**:

Implement theme system in dedicated `lib/tmux_colors.sh` module:

**Themes provided**:
- `default` - Balanced colors for most terminals
- `vibrant` - High contrast, bold colors
- `subtle` - Muted tones
- `monochrome` - Grayscale only
- `none` - No colors (respects NO_COLOR)

**Architecture**:
- Color variables set per theme
- Single function call to apply theme
- Environment variable override (`TMUX_TOOLS_THEME`)
- Config file integration
- `NO_COLOR` standard support

**Alternatives Considered**:

1. **Single hardcoded theme**: Simple, but inflexible
2. **User RGB values in config**: Maximum control, but complex
3. **Terminal-detection auto-theming**: Smart, but unreliable
4. **16-color only**: Compatible, but limited
5. **True color (24-bit)**: Beautiful, but compatibility issues

**Consequences**:

Positive:
- User choice without code changes
- Easy to add new themes
- Separated color logic from display logic
- Works across terminal types
- Respects accessibility standards (NO_COLOR)

Negative:
- Limited to predefined themes (no custom colors)
- ANSI escape codes may not work in all terminals
- Adds ~200 lines to codebase

**Related**: Enabled by DEC-001 (modular architecture) and DEC-005 (YAML config).

**References**:
- lib/tmux_colors.sh for implementation
- README.md configuration section for theme list

---

## DEC-008: Help System Integration (2025-11-09)

**Status**: ✅ Implemented

**Context**:

Users frequently need tmux command reference while working. Opening browser or man pages breaks workflow. Need integrated help accessible from tool.

**Decision**:

Implement built-in help command with tmux reference documentation:

**Features**:
- `tmux-tools help` - Full reference
- `tmux-tools help <topic>` - Filtered (sessions, windows, panes, layouts)
- Markdown format with syntax highlighting
- Smart pager selection (glow → bat → less → cat)
- Configurable via `TMUX_TOOLS_PAGER` or config file

**Topics covered**: sessions, windows, panes, clients, layouts, bindings

**Alternatives Considered**:

1. **Link to external docs**: Simple, but requires browser
2. **Use tmux man page**: Authoritative, but verbose
3. **Interactive tutorial**: Engaging, but complex to build
4. **Web-based docs**: Rich formatting, but offline unavailable
5. **Built-in markdown help**: Self-contained, accessible

**Consequences**:

Positive:
- Help available offline
- Integrates with workflow (no context switch)
- Beautiful rendering with glow/bat
- Filtered by topic
- Markdown source is maintainable

Negative:
- Adds ~200 lines to codebase
- Markdown files to maintain
- Requires glow/bat for best experience
- Can get out of sync with tmux changes

**Related**: Part of v1.2.0 feature release.

**References**:
- Commit cd7a149: "Implement help command for documentation"
- docs/COMMANDS.md for reference content

---

## Summary

**Total Decisions**: 8
**Status**: 7 implemented ✅, 1 in progress 🔄

**Categories**:
- Architecture: DEC-001 (modular), DEC-002 (scope)
- UX/Display: DEC-003 (control indicator), DEC-006 (city names), DEC-007 (themes)
- Configuration: DEC-005 (YAML)
- Documentation: DEC-004 (token-efficient tracking), DEC-008 (help system)

**Recent**: DEC-004 (documentation system) currently being implemented.
