# Logging

## color.rs - NO_COLOR Compliance

The project follows the [NO_COLOR](https://no-color.org/) standard:

```rust
// cli/src/color.rs:1-4
//! Color output utilities respecting NO_COLOR environment variable.
//!
//! When the NO_COLOR environment variable is present (regardless of value),
//! all color formatting is disabled per https://no-color.org/

use std::env;
use std::sync::OnceLock;
```

### Color Enable Check

```rust
// cli/src/color.rs:10-13
pub fn is_enabled() -> bool {
    static COLORS_ENABLED: OnceLock<bool> = OnceLock::new();
    *COLORS_ENABLED.get_or_init(|| env::var("NO_COLOR").is_err())
}
```

### Color Formatting Functions

```rust
// cli/src/color.rs:16-67
pub fn red(text: &str) -> String {
    if is_enabled() {
        format!("\x1b[31m{}\x1b[0m", text)
    } else {
        text.to_string()
    }
}

pub fn green(text: &str) -> String { /* ... */ }
pub fn yellow(text: &str) -> String { /* ... */ }
pub fn cyan(text: &str) -> String { /* ... */ }
pub fn bold(text: &str) -> String { /* ... */ }
pub fn dim(text: &str) -> String { /* ... */ }
```

### Indicators (with fallback symbols)

```rust
// cli/src/color.rs:70-102
pub fn error_indicator() -> &'static str {
    static INDICATOR: OnceLock<String> = OnceLock::new();
    INDICATOR.get_or_init(|| {
        if is_enabled() {
            "\x1b[31m✗\x1b[0m".to_string()
        } else {
            "✗".to_string()
        }
    })
}

pub fn success_indicator() -> &'static str { /* ... */ }
pub fn warning_indicator() -> &'static str { /* ... */ }
```

### Console Level Prefix

```rust
// cli/src/color.rs:106-122
pub fn console_level_prefix(level: &str) -> String {
    if !is_enabled() {
        return format!("[{}]", level);
    }

    let color = match level {
        "error" => "\x1b[31m",
        "warning" => "\x1b[33m",
        "info" => "\x1b[36m",
        _ => "",
    };
    if color.is_empty() {
        format!("[{}]", level)
    } else {
        format!("{}[{}]\x1b[0m", color, level)
    }
}
```

## Daemon Lifecycle Logging

Daemon lifecycle messages go to stderr (not stdout) to avoid corrupting JSON responses:

```rust
// cli/src/native/daemon.rs:53-61
match StreamServer::start_without_client(port, session.to_string()).await {
    Ok((stream_server, client_slot)) => {
        stream_client = Some(client_slot.clone());
        if let Err(e) = fs::write(&stream_path, stream_server.port().to_string()) {
            let _ = writeln!(std::io::stderr(), "Failed to write .stream file: {}", e);
        }
    }
    Err(e) => {
        let _ = writeln!(std::io::stderr(), "Stream server failed to start: {}", e);
    }
}
```

### Daemon Error Logging

```rust
// cli/src/native/daemon.rs:86-90
if let Err(e) = result {
    let _ = writeln!(std::io::stderr(), "Daemon error: {}", e);
    process::exit(1);
}
```

### Connection Accept Errors

```rust
// cli/src/native/daemon.rs:133-135
Err(e) => {
    let _ = writeln!(std::io::stderr(), "Accept error: {}", e);
}
```

## Chrome Launch Retry Logging

```rust
// cli/src/native/cdp/chrome.rs:236-244
if attempt < max_attempts {
    let _ = writeln!(
        std::io::stderr(),
        "[chrome] Launch attempt {}/{} failed, retrying in 500ms...",
        attempt,
        max_attempts
    );
    std::thread::sleep(Duration::from_millis(500));
}
```

## Warning Messages

Flags validation warnings:

```rust
// cli/src/flags.rs:41-50
fn parse_idle_timeout_value(value: Option<String>, source: &str) -> Option<String> {
    value.and_then(|raw| match parse_idle_timeout(&raw) {
        Ok(ms) => Some(ms),
        Err(e) => {
            eprintln!(
                "{} invalid idle timeout from {}: {}",
                color::warning_indicator(),
                source,
                e
            );
            None
        }
    })
}
```

## CLI Annotation Warning

```rust
// cli/src/commands.rs:86-91
if flags.cli_annotate && cmd != "screenshot" {
    eprintln!(
        "{} --annotate only applies to the screenshot command",
        color::warning_indicator()
    );
}
```

## Temp Dir Cleanup Warning

```rust
// cli/src/native/cdp/chrome.rs:57-68
Drop for ChromeProcess {
    fn drop(&mut self) {
        self.kill();
        if let Some(ref dir) = self.temp_user_data_dir {
            for attempt in 0..3 {
                match std::fs::remove_dir_all(dir) {
                    Ok(()) => break,
                    Err(e) => {
                        let _ = writeln!(
                            std::io::stderr(),
                            "Warning: failed to clean up temp profile {}: {}",
                            dir.display(),
                            e
                        );
                    }
                }
            }
        }
    }
}
```
