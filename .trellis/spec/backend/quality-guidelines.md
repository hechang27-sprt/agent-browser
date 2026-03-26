# Quality Guidelines

## Code Quality Commands

### Format Check

```bash
cargo fmt --check
```

### Clippy Lints

```bash
cargo clippy --all-targets --all-features -- -D warnings
```

### Full Check

```bash
cargo check --all-targets --all-features
```

## Module Organization Rules

### Public API Surface

Keep public API minimal. Use `pub(crate)` for internal items:

```rust
// cli/src/native/mod.rs
#[allow(dead_code)]
pub mod actions;
#[allow(dead_code)]
pub mod browser;
```

### Feature Gates

E2E and parity tests are gated behind `#[cfg(test)]`:

```rust
// cli/src/native/mod.rs:44-47
#[cfg(test)]
mod e2e_tests;
#[cfg(test)]
mod parity_tests;
```

## CLI Flag Conventions

### Kebab-case Flags

CLI flags MUST use kebab-case (not camelCase) per project convention:

```
--session-name    # correct
--sessionName      # incorrect
```

Flags are defined in `cli/src/flags.rs`:

```rust
// cli/src/flags.rs:53-90
#[derive(Debug, Default, Deserialize)]
#[serde(default, rename_all = "camelCase")]
pub struct Config {
    pub headed: Option<bool>,
    pub json: Option<bool>,
    pub debug: Option<bool>,
    pub session: Option<String>,
    pub session_name: Option<String>,
    pub executable_path: Option<String>,
    // ...
}
```

The `rename_all = "camelCase"` maps Rust fields to JSON, but CLI flags use kebab-case via the clap derive in `main.rs`.

## Naming Conventions

| Item | Convention | Example |
|------|------------|---------|
| Structs | PascalCase | `ChromeProcess`, `LaunchOptions` |
| Enum variants | PascalCase | `ParseError::UnknownCommand` |
| Functions | snake_case | `launch_chrome`, `find_chrome` |
| Variables | snake_case | `ws_url`, `temp_user_data_dir` |
| Constants | SCREAMING_SNAKE | `WS_KEEPALIVE_INTERVAL_SECS` |
| Module files | snake_case | `cdp/client.rs`, `webdriver/backend.rs` |

## Serde Conventions

### JSON Field Naming

Use `#[serde(rename_all = "camelCase")]` for JSON serialization:

```rust
// cli/src/native/cdp/types.rs:52-62
#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct CdpCommand {
    pub id: u64,
    pub method: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub params: Option<Value>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub session_id: Option<String>,
}
```

### Skip None Options

Use `#[serde(skip_serializing_if = "Option::is_none")]` to keep JSON compact:

```rust
#[serde(skip_serializing_if = "Option::is_none")]
pub params: Option<Value>,
```

## Async Trait Conventions

Use `#[async_trait]` for async methods in traits:

```rust
// cli/src/native/webdriver/backend.rs:7
#[async_trait]
pub trait BrowserBackend: Send + Sync {
    #[allow(clippy::async_yield_with_yield)]
    async fn navigate(&self, url: &str) -> Result<(), String>;
    // ...
}
```

## Error String Conventions

Use `Result<T, String>` (not `Result<T, Error>`) for errors that cross async boundaries:

```rust
pub fn launch_chrome(options: &LaunchOptions) -> Result<ChromeProcess, String>
```

String errors are serialized directly into JSON responses.

## Backend Capability Gaps

### CDP vs WebDriver

CDP backend supports features that WebDriver does not:

| Feature | CDP | WebDriver |
|---------|-----|-----------|
| navigate | Yes | Yes |
| evaluate | Yes | Yes |
| screenshot | Yes | Yes |
| click | Yes | Yes |
| fill | Yes | Yes |
| screencast | Yes | No |
| tracing | Yes | No |
| network intercept | Yes | No |
| CDP commands | Yes | No |

```rust
// cli/src/native/webdriver/backend.rs:24-30
fn supports(&self, feature: &str) -> bool {
    match feature {
        "navigate" | "evaluate" | "screenshot" | "click" | "fill" => true,
        "screencast" | "tracing" | "network_intercept" | "cdp" => self.backend_type() == "cdp",
        _ => false,
    }
}
```

## Platform-Specific Code

Use `#[cfg(target_os = "...")]` for platform-specific behavior:

```rust
// cli/src/native/cdp/chrome.rs:458-478
#[cfg(target_os = "linux")]
{
    let candidates = [
        "google-chrome",
        "google-chrome-stable",
        "chromium-browser",
        "chromium",
        "brave-browser",
    ];
    // ...
}
```

## Performance Considerations

### WebSocket Message Sizes

Set unlimited message/frame sizes for large CDP responses:

```rust
// cli/src/native/cdp/client.rs:48-55
let ws_config = WebSocketConfig {
    max_message_size: None,  // Unlimited for large accessibility trees
    max_frame_size: None,
    ..Default::default()
};
```

### TCP Keepalive

Enable TCP SO_KEEPALIVE for WebSocket connections:

```rust
// cli/src/native/cdp/client.rs:62-67
enable_tcp_keepalive(ws_stream.get_ref());
```

## Security Considerations

### NO_COLOR Compliance

Always use color functions from `color.rs`, never hardcode ANSI codes:

```rust
// Correct
color::red("error")

// Incorrect
"\x1b[31merror\x1b[0m"
```

### Session Name Validation

Validate session names to prevent path traversal:

```rust
// cli/src/validation.rs
pub fn is_valid_session_name(name: &str) -> bool {
    !name.contains("..") && !name.contains('/') && !name.contains('\\')
}
```

### Encryption at Rest

State files support AES-GCM encryption via `AGENT_BROWSER_ENCRYPTION_KEY`:

```rust
// cli/src/native/state.rs:119-127
if let Ok(key) = std::env::var("AGENT_BROWSER_ENCRYPTION_KEY") {
    let encrypted = encrypt_data(json_str.as_bytes(), &key)?;
    save_path.push_str(".enc");
    fs::write(&save_path, &encrypted)
} else {
    fs::write(&save_path, &json_str)
}
```
