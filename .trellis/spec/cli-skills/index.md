# CLI/Skills Guidelines

Guidelines for CLI command parsing, output formatting, daemon communication, and AI agent skill development in the agent-browser project.

## Table of Contents

- [Command Parsing](command-parsing.md) - CLI command structure, subcommands, flags parsing, and `ParseError` patterns
- [Output Formatting](output-formatting.md) - Human-readable and JSON output modes, colored output, content boundaries
- [Daemon Communication](daemon-communication.md) - Socket-based daemon communication, request/response protocol
- [Skill Development](skill-development.md) - SKILL.md format, allowed-tools, reference documentation, templates
- [Error Messages](error-messages.md) - Error types, formatting conventions, user-facing messages

## Architecture Overview

```
bin/agent-browser.js        # Node.js wrapper entry point
cli/src/main.rs             # Rust main, handles daemon spawning, CLI parsing
cli/src/commands.rs         # Command parsing (parse_command, ParseError enum)
cli/src/flags.rs            # CLI flags (Flags, Config, parse_flags)
cli/src/output.rs           # Output formatting (print_response_with_opts)
cli/src/color.rs            # Colored output (respects NO_COLOR)
cli/src/connection.rs       # Daemon socket communication
cli/src/validation.rs       # Input validation
skills/                     # AI agent skill definitions
```

## Key Conventions

### CLI Flags (AGENTS.md)
- CLI flags must use **kebab-case** (e.g., `--auto-connect`, `--allow-file-access`)
- Never use camelCase for flags (e.g., `--autoConnect` is wrong)
- Colored output uses `cli/src/color.rs` which respects `NO_COLOR` environment variable
- Never hardcode ANSI color codes

### Skill Development
- Use pnpm (not npm/yarn) for any npm operations
- No emojis in code, output, or documentation
- Unicode symbols (checkmark, cross, arrow) are acceptable

### Command Flow
1. `main.rs` parses flags with `parse_flags()`
2. `parse_command()` parses action commands
3. `ensure_daemon()` starts daemon if needed
4. `send_command()` sends JSON command to daemon
5. `print_response_with_opts()` formats output
