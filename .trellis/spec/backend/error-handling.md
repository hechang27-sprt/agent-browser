# Error Handling

## ParseError Enum

Defined in `cli/src/commands.rs`, returned by `parse_command()`:

```rust
// cli/src/commands.rs:9-31
#[derive(Debug)]
pub enum ParseError {
    /// Command does not exist
    UnknownCommand { command: String },
    /// Command exists but subcommand is invalid
    UnknownSubcommand {
        subcommand: String,
        valid_options: &'static [&'static str],
    },
    /// Command/subcommand exists but required arguments are missing
    MissingArguments {
        context: String,
        usage: &'static str,
    },
    /// Argument exists but has an invalid value
    InvalidValue {
        message: String,
        usage: &'static str,
    },
    /// Invalid session name (path traversal or invalid characters)
    InvalidSessionName { name: String },
}
```

### ParseError Formatting

```rust
// cli/src/commands.rs:33-61
impl ParseError {
    pub fn format(&self) -> String {
        match self {
            ParseError::UnknownCommand { command } => {
                format!("Unknown command: {}", command)
            }
            ParseError::UnknownSubcommand { subcommand, valid_options } => {
                format!(
                    "Unknown subcommand: {}\nValid options: {}",
                    subcommand,
                    valid_options.join(", ")
                )
            }
            ParseError::MissingArguments { context, usage } => {
                format!(
                    "Missing arguments for: {}\nUsage: agent-browser {}",
                    context, usage
                )
            }
            ParseError::InvalidValue { message, usage } => {
                format!("{}\nUsage: agent-browser {}", message, usage)
            }
            ParseError::InvalidSessionName { name } => session_name_error(name),
        }
    }
}
```

## Daemon Error Communication

Errors from daemon commands are communicated via JSON responses:

```rust
// cli/src/native/daemon.rs:286-296
let cmd: Value = match serde_json::from_str(trimmed) {
    Ok(v) => v,
    Err(e) => {
        let err = serde_json::json!({
            "success": false,
            "error": format!("Invalid JSON: {}", e),
        });
        let mut resp = serde_json::to_string(&err).unwrap_or_default();
        resp.push('\n');
        let _ = writer.write_all(resp.as_bytes()).await;
        continue;
    }
};
```

## Result Type Conventions

The daemon uses `Result<T, String>` (not `Result<T, Error>`) for error propagation:

```rust
// cli/src/native/daemon.rs:305-308
let response = {
    let mut s = state.lock().await;
    execute_command(&cmd, &mut s).await
};
```

String errors are serialized into JSON responses with `"success": false, "error": "..."`.

## CDP Error Types

```rust
// cli/src/native/cdp/types.rs:75-86
#[derive(Debug, Clone, Deserialize)]
pub struct CdpError {
    pub code: Option<i64>,
    pub message: String,
    pub data: Option<String>,
}

impl std::fmt::Display for CdpError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{}", self.message)
    }
}
```

## Panic Handling

Daemons spawned by the CLI are subprocesses. Panic in the daemon results in process exit with non-zero status. The CLI parent handles this via:

```rust
// cli/src/native/daemon.rs:87-90
if let Err(e) = result {
    let _ = writeln!(std::io::stderr(), "Daemon error: {}", e);
    process::exit(1);
}
```

SIGCHLD handler reaps zombie children:

```rust
// cli/src/native/daemon.rs:173-181
#[cfg(unix)]
fn reap_children() {
    loop {
        let result = unsafe { libc::waitpid(-1, std::ptr::null_mut(), libc::WNOHANG) };
        if result <= 0 {
            break;
        }
    }
}
```

## Browser Launch Errors

Chrome launch errors include stderr context:

```rust
// cli/src/native/cdp/chrome.rs:377-432
fn chrome_launch_error(message: &str, stderr_lines: &[String]) -> String {
    let relevant: Vec<&String> = stderr_lines
        .iter()
        .filter(|l| {
            let lower = l.to_lowercase();
            lower.contains("error")
                || lower.contains("fatal")
                || lower.contains("sandbox")
                // ...
        })
        .collect();

    if relevant.is_empty() {
        if stderr_lines.is_empty() {
            return format!(
                "{} (no stderr output from Chrome)\nHint: try passing --args \"--no-sandbox\"...",
                message
            );
        }
        // ...
    }
}
```

Sandbox failure hints:

```rust
// cli/src/native/cdp/chrome.rs:414-421
let hint = if relevant.iter().any(|l| {
    let lower = l.to_lowercase();
    lower.contains("sandbox") || lower.contains("namespace")
}) {
    "\nHint: try --args \"--no-sandbox\" (required in containers, VMs, and some Linux setups)"
} else {
    ""
};
```
