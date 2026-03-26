# Fill CLI/Skills Spec

## Goal

Analyze the `cli/src/commands.rs`, `cli/src/flags.rs`, `cli/src/output.rs`, `skills/` directory, and `bin/` to fill `.trellis/spec/cli-skills/` with project-specific guidelines for CLI command parsing and AI agent skill development.

## Context

**Project**: agent-browser - Headless browser automation CLI for AI agents

**Architecture**:
- `bin/agent-browser.js` - Node.js wrapper entry point
- `cli/src/main.rs` - Rust main, handles daemon spawning, CLI parsing
- `cli/src/commands.rs` - Command parsing (`parse_command`, `ParseError` enum)
- `cli/src/flags.rs` - CLI flags (`Flags`, `Config`, `parse_flags`)
- `cli/src/output.rs` - Output formatting (`print_response_with_opts`, `print_help`)
- `cli/src/color.rs` - Colored output (respects `NO_COLOR`)
- `cli/src/connection.rs` - Daemon socket communication
- `cli/src/validation.rs` - Input validation
- `skills/` - AI agent skill definitions
  - `agent-browser/SKILL.md` - Main browser automation skill
  - `agent-browser/references/` - Command references
  - `agent-browser/templates/` - Bash workflow templates
  - `dogfood/`, `electron/`, `slack/`, `vercel-sandbox/` - Other skills

**Key Command Flow**:
1. `main.rs` parses flags with `parse_flags()`
2. `parse_command()` parses action commands
3. `ensure_daemon()` starts daemon if needed
4. `send_command()` sends JSON command to daemon
5. `print_response_with_opts()` formats output

**Command Parsing Pattern**:
```rust
// From commands.rs
match subcommand {
    Some("list") => ...,
    Some("get") => ...,
    ...
}
```

**Output Modes**:
- Human-readable (default)
- JSON mode (`--json` flag)
- Colored output via `color.rs`

## Tools Available

You have two MCP servers configured — use both for accurate specs:

### GitNexus MCP (architecture-level: clusters, execution flows, impact)
| Tool | Purpose | Example |
|------|---------|---------|
| `gitnexus_query` | Find execution flows by concept | `gitnexus_query({query: "command parsing flags"})` |
| `gitnexus_context` | 360-degree symbol view | `gitnexus_context({name: "parse_command"})` |
| `gitnexus_impact` | Blast radius analysis | `gitnexus_impact({target: "parse_flags", direction: "upstream"})` |
| `gitnexus_cypher` | Direct graph queries | `gitnexus_cypher({query: "MATCH (n:Struct) WHERE n.name = 'Flags' RETURN n"})` |

### ABCoder MCP (symbol-level: AST nodes, signatures, cross-file deps)
| Tool | Purpose | Example |
|------|---------|---------|
| `get_repo_structure` | Full file listing | `get_repo_structure({repo_name: "agent-browser"})` |
| `get_file_structure` | All nodes in a file | `get_file_structure({repo_name: "agent-browser", file_path: "cli/src/commands.rs"})` |

## Files to Fill

### `.trellis/spec/cli-skills/index.md`
Create CLI/Skills guidelines index. This is a new spec directory for:
- CLI command parsing patterns
- AI agent skill development
- Output formatting conventions

### `.trellis/spec/cli-skills/command-parsing.md`
Document from `commands.rs` and `flags.rs`:
- Command structure and parsing
- Subcommand hierarchy
- Flag parsing with `parse_flags()`
- Argument validation
- Error formatting with `ParseError`

### `.trellis/spec/cli-skills/output-formatting.md`
Document from `output.rs` and `color.rs`:
- Human-readable output format
- JSON output mode (`--json`)
- Colored output with `NO_COLOR` compliance
- Response formatting (`print_response_with_opts`)

### `.trellis/spec/cli-skills/daemon-communication.md`
Document from `connection.rs`:
- Socket-based daemon communication
- Command/response protocol
- Session management

### `.trellis/spec/cli-skills/skill-development.md`
Document from `skills/`:
- SKILL.md format and structure
- `allowed-tools` field
- Reference documentation pattern
- Template workflow scripts

### `.trellis/spec/cli-skills/error-messages.md`
Document:
- CLI error output patterns
- Error types and formatting
- User-facing error messages

## Important Rules

### Spec files are NOT fixed — adapt to reality
- Create files that match the actual patterns in this project
- DO NOT create generic backend/frontend files that don't apply
- Update index.md to reflect the final set

### Parallel agents — stay in your lane
- ONLY modify files under `.trellis/spec/cli-skills/`
- DO NOT modify source code, other spec directories, or task files
- DO NOT run git commands
- You may read any file for analysis

## Acceptance Criteria
- [ ] Real code examples from `cli/src/` and `skills/` (with file paths)
- [ ] SKILL.md structure documented from actual `skills/agent-browser/SKILL.md`
- [ ] Command parsing patterns documented
- [ ] No placeholder text remaining
- [ ] index.md reflects actual file set

## Technical Notes
- Entry point: `bin/agent-browser.js` (Node.js wrapper)
- Rust CLI: `cli/src/main.rs`
- Skills: Bash scripts + Markdown documentation
- Key conventions from `AGENTS.md`:
  - Use pnpm (not npm/yarn)
  - No emojis in code or output
  - CLI colored output uses `color.rs`, respects `NO_COLOR`
  - CLI flags must use kebab-case (not camelCase)
