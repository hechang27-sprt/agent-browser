# Fill Rust Backend Spec

## Goal

Analyze the `cli/src/native/` Rust codebase and fill `.trellis/spec/backend/` with project-specific coding guidelines, patterns, and conventions.

## Context

**Project**: agent-browser - Headless browser automation CLI for AI agents (Rust)

**Architecture**:
- `cli/src/main.rs` - Entry point, daemon spawning, CLI parsing, command dispatch
- `cli/src/native/` - Core Rust implementation
  - `daemon.rs` - Main daemon process (`run_daemon` function)
  - `cdp/` - Chrome DevTools Protocol client
    - `chrome.rs` - Chrome CDP implementation (`ChromeProcess`, `LaunchOptions`)
    - `lightpanda.rs` - Lightpanda CDP implementation
    - `client.rs` - CDP client core
    - `types.rs` - CDP type definitions
  - `webdriver/` - WebDriver protocol (Safari, iOS, Appium)
  - `actions.rs` - Action definitions (`BackendType` enum, `PendingConfirmation`)
  - `browser.rs` - Browser process management (`WaitUntil`, `BrowserProcess`)
  - `snapshot.rs` - Page snapshot handling
  - `state.rs` - State management (`OriginStorage`)
  - `stream.rs` - Runtime streaming (`start_without_client`)
  - `network.rs` - Network tracking (`DomainFilter`, `ConsoleEntry`)
  - `element.rs` - Element references (`RefEntry`, `RefMap`)
  - `commands.rs` - CLI command parsing (`ParseError` enum)
  - `flags.rs` - CLI flags (`Flags`, `Config`)
  - `connection.rs` - Daemon communication
  - `output.rs` - CLI output formatting
  - `install.rs` - Chrome installation
  - `auth.rs` - Authentication handling
  - `cookies.rs` - Cookie management
  - `storage.rs` - Storage management
  - `tracing.rs` - Performance tracing
  - `recording.rs` - Video recording
  - `screenshot.rs` - Screenshot capture
  - `diff.rs` - Page/screenshot diffing
  - `interaction.rs` - User interactions
  - `inspect_server.rs` - DevTools inspect server
  - `policy.rs` - Action policies
  - `providers.rs` - Cloud provider integration
  - `e2e_tests.rs` - End-to-end tests
  - `parity_tests.rs` - Cross-engine parity tests

**Key Patterns**:
- CDP-based browser automation via Chrome DevTools Protocol
- WebDriver-based automation (Safari, iOS, Appium)
- Daemon mode for long-running sessions with socket communication
- Async runtime: tokio
- BackendType enum: Native (CDP) vs WebDriver
- GitNexus: 4,212 symbols, 10,231 edges, 128 clusters, 300 execution flows

## Tools Available

You have two MCP servers configured — use both for accurate specs:

### GitNexus MCP (architecture-level: clusters, execution flows, impact)
| Tool | Purpose | Example |
|------|---------|---------|
| `gitnexus_query` | Find execution flows by concept | `gitnexus_query({query: "cdp command dispatch"})` |
| `gitnexus_context` | 360-degree symbol view | `gitnexus_context({name: "BackendType"})` |
| `gitnexus_impact` | Blast radius analysis | `gitnexus_impact({target: "run_daemon", direction: "upstream"})` |
| `gitnexus_cypher` | Direct graph queries | `gitnexus_cypher({query: "MATCH (n:Function) WHERE n.name CONTAINS 'action' RETURN n.name LIMIT 20"})` |

### ABCoder MCP (symbol-level: AST nodes, signatures, cross-file deps)
| Tool | Purpose | Example |
|------|---------|---------|
| `get_repo_structure` | Full file listing | `get_repo_structure({repo_name: "agent-browser"})` |
| `get_file_structure` | All nodes in a file | `get_file_structure({repo_name: "agent-browser", file_path: "cli/src/native/actions.rs"})` |
| `get_ast_node` | Code + deps + refs | `get_ast_node({repo_name: "agent-browser", node_ids: [...]})` |

## Files to Fill

### `.trellis/spec/backend/index.md`
Create the backend guidelines index. This project is a Rust CLI (not a typical web backend). Adapt the structure to reflect Rust/CLI conventions.

### `.trellis/spec/backend/directory-structure.md`
Document `cli/src/native/` module organization:
- Which files handle daemon logic, CDP, WebDriver, actions, state
- Key module boundaries and responsibilities

### `.trellis/spec/backend/error-handling.md`
Document:
- `ParseError` enum and error propagation patterns
- `Result` type conventions
- Daemon error communication (socket responses)
- Panic handling

### `.trellis/spec/backend/async-patterns.md`
Document:
- Tokio runtime usage
- Async/await patterns in daemon.rs, stream.rs
- Blocking vs async operations

### `.trellis/spec/backend/cdp-implementation.md`
Document:
- How CDP commands are dispatched (`CdpCommand` process)
- Chrome vs Lightpanda engine differences
- CDP type definitions in `cdp/types.rs`

### `.trellis/spec/backend/webdriver-implementation.md`
Document:
- WebDriver backend (Safari, iOS, Appium)
- BackendType enum usage
- Cross-backend abstraction

### `.trellis/spec/backend/testing.md`
Document from `e2e_tests.rs` and unit test patterns:
- Unit tests: `cargo test` (~320 tests)
- E2E tests: `cargo test e2e -- --ignored --test-threads=1`
- Test utilities and patterns

### `.trellis/spec/backend/logging.md`
Document:
- `color.rs` for colored CLI output
- NO_COLOR environment variable compliance
- Error output patterns

### `.trellis/spec/backend/quality-guidelines.md`
Document:
- `cargo fmt -- --check`
- `cargo clippy` linting
- Forbidden patterns (hardcoded ANSI codes, etc.)

## Important Rules

### Spec files are NOT fixed — adapt to reality
- Delete template files that don't apply (e.g., database guidelines)
- Create new files for patterns templates don't cover
- Rename files if template names don't fit
- Update index.md to reflect the final set

### Parallel agents — stay in your lane
- ONLY modify files under `.trellis/spec/backend/`
- DO NOT modify source code, other spec directories, or task files
- DO NOT run git commands
- You may read any file for analysis

## Acceptance Criteria
- [ ] Real code examples from `cli/src/native/` (with file paths)
- [ ] Anti-patterns documented (from AGENTS.md: no hardcoded ANSI codes, kebab-case flags)
- [ ] No placeholder text remaining
- [ ] index.md reflects actual file set

## Technical Notes
- Language: Rust (tokio async runtime)
- Build: `cargo build --release --manifest-path cli/Cargo.toml`
- Tests: `cargo test` (unit), `cargo test e2e -- --ignored` (e2e)
- Package manager: pnpm (for npm scripts), cargo (for Rust)
