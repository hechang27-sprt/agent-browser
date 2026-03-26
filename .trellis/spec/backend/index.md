# Backend Guidelines Index

> Rust native runtime for agent-browser CLI

## Overview

The backend is a Rust daemon (`cli/src/native/`) that communicates with browser instances via CDP (Chrome DevTools Protocol) and WebDriver protocols. The CLI (`cli/src/`) sends JSON commands to the daemon over a Unix socket.

## Files

| Document | Purpose |
|----------|---------|
| [directory-structure.md](./directory-structure.md) | Module organization: `daemon.rs`, `actions.rs`, `cdp/`, `webdriver/` |
| [error-handling.md](./error-handling.md) | `ParseError` enum, `Result` conventions, daemon error communication |
| [async-patterns.md](./async-patterns.md) | Tokio async patterns, `spawn_blocking`, daemon entry point |
| [cdp-implementation.md](./cdp-implementation.md) | Chrome/ChromeProcess launch, Lightpanda, CDP discovery |
| [webdriver-implementation.md](./webdriver-implementation.md) | `BrowserBackend` trait, Safari/iOS/Appium flows |
| [testing.md](./testing.md) | Unit tests, E2E tests, `EnvGuard`, fixtures |
| [logging.md](./logging.md) | `color.rs` NO_COLOR compliance, daemon lifecycle |
| [quality-guidelines.md](./quality-guidelines.md) | `cargo fmt --check`, `cargo clippy`, module rules |

## Architecture

```
cli/src/main.rs          # CLI entry point, flag parsing
cli/src/native/
  daemon.rs              # Socket server, tokio::select loop
  actions.rs            # Command execution, DaemonState
  browser.rs            # BrowserManager (CDP session lifecycle)
  cdp/
    chrome.rs           # ChromeProcess launch, DevToolsActivePort
    lightpanda.rs       # LightpandaProcess launch
    discovery.rs        # CDP URL discovery (3-method fallback)
    client.rs           # CdpClient WebSocket client
    types.rs            # CDP type definitions, string_or_int
  webdriver/
    backend.rs          # BrowserBackend trait, WebDriverBackend
    client.rs           # WebDriver HTTP client
    safari.rs           # SafariDriver launch
    ios.rs              # iOS simulator management
    appium.rs           # Appium/XCUITest automation
```

## Key Patterns

- **Entry point**: `run_daemon()` in `daemon.rs` creates Unix socket, runs `tokio::select!` loop
- **Browser lifecycle**: `BrowserManager` handles CDP sessions, target tracking, iframe sessions
- **Backend abstraction**: `BrowserBackend` trait allows CDP and WebDriver to share `actions.rs`
- **Flags**: CLI flags in `flags.rs`, parsed before commands in `commands.rs`
- **Output**: Human-readable or JSON via `output.rs`; colored via `color.rs` (NO_COLOR compliant)
