# Error Messages

Documentation of CLI error output patterns from `cli/src/commands.rs`, `cli/src/validation.rs`, and `cli/src/color.rs`.

## ParseError Types

Located in `cli/src/commands.rs:10-61`:

```rust
#[derive(Debug)]
pub enum ParseError {
    /// Command does not exist
    UnknownCommand { command: String },
    /// Command exists but subcommand is invalid
    UnknownSubcommand {
        subcommand: String,
        valid_options: &'static [&'static str],
    },
    /// Required arguments are missing
    MissingArguments {
        context: String,
        usage: &'static str,
    },
    /// Argument has an invalid value
    InvalidValue {
        message: String,
        usage: &'static str,
    },
    /// Invalid session name (path traversal or invalid characters)
    InvalidSessionName { name: String },
}
```

## Error Formatting

Each `ParseError` variant has a formatted message:

```rust
impl ParseError {
    pub fn format(&self) -> String {
        match self {
            ParseError::UnknownCommand { command } => {
                format!("Unknown command: {}", command)
            }
            ParseError::UnknownSubcommand {
                subcommand,
                valid_options,
            } => {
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

### Example Error Outputs

**UnknownCommand:**
```
Unknown command: foo
```

**UnknownSubcommand:**
```
Unknown subcommand: bar
Valid options: save, login, list, delete, show
```

**MissingArguments:**
```
Missing arguments for: open
Usage: agent-browser open <url>
```

**InvalidValue:**
```
Invalid port: 70000 is out of range (valid range: 1-65535)
Usage: agent-browser connect <port|url>
```

**InvalidSessionName:**
```
Invalid session name 'my session'. Only alphanumeric characters, hyphens, and underscores are allowed.
```

## Session Name Validation Errors

Located in `cli/src/validation.rs:1-16`:

```rust
pub fn is_valid_session_name(name: &str) -> bool {
    !name.is_empty()
        && name
            .chars()
            .all(|c| c.is_alphanumeric() || c == '-' || c == '_')
}

pub fn session_name_error(name: &str) -> String {
    format!(
        "Invalid session name '{}'. Only alphanumeric characters, hyphens, and underscores are allowed.",
        name
    )
}
```

## CLI Error Handling (main.rs)

Located in `cli/src/main.rs:276-293`:

```rust
let mut cmd = match parse_command(&clean, &flags) {
    Ok(c) => c,
    Err(e) => {
        if flags.json {
            // JSON error mode
            let error_type = match &e {
                ParseError::UnknownCommand { .. } => "unknown_command",
                ParseError::UnknownSubcommand { .. } => "unknown_subcommand",
                ParseError::MissingArguments { .. } => "missing_arguments",
                ParseError::InvalidValue { .. } => "invalid_value",
                ParseError::InvalidSessionName { .. } => "invalid_session_name",
            };
            print_json_error_with_type(e.format(), error_type);
        } else {
            // Human-readable error mode with red color
            eprintln!("{}", color::red(&e.format()));
        }
        exit(1);
    }
};
```

### JSON Error Format

```json
{
  "success": false,
  "error": "Unknown command: foo",
  "type": "unknown_command"
}
```

## Color-Coded Errors

Located in `cli/src/color.rs`. Errors use red color and error indicator:

```rust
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
```

### NO_COLOR Compliance

All color functions check `NO_COLOR` environment variable per https://no-color.org/:

```rust
pub fn is_enabled() -> bool {
    static COLORS_ENABLED: OnceLock<bool> = OnceLock::new();
    *COLORS_ENABLED.get_or_init(|| env::var("NO_COLOR").is_err())
}
```

## Daemon Error Messages

Located in `cli/src/connection.rs`:

### Socket Path Too Long
```
Session name 'my-very-long-session-name-that-is-way-too-long-for-unix' is too long. Socket path would be 112 bytes (max 103).
Use a shorter session name or set AGENT_BROWSER_SOCKET_DIR to a shorter path.
```

### Socket Directory Not Writable
```
Socket directory '/path/to/socket/dir' is not writable: Permission denied
```

### Daemon Startup Failure
```
Daemon process exited during startup:
Error message from daemon stderr
```

### Daemon Timeout
```
Daemon failed to start (socket: /path/to/socket.sock)
```

## Response Warnings

Warnings are included in `Response` but do not cause exit code 1:

```rust
// cli/src/connection.rs:24-31
#[derive(Deserialize, Serialize, Default)]
pub struct Response {
    pub success: bool,
    pub data: Option<Value>,
    pub error: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub warning: Option<String>,
}
```

Example warning (dialog pending):
```
Warning: JavaScript confirm dialog is open: "Are you sure?"
  Use `dialog accept` or `dialog dismiss` to resolve it
```

## Pre-flight Validation Errors

### Idle Timeout Format
```
Warning: invalid idle timeout from config file: Invalid idle timeout unit (use s, m, h, or raw ms)
```

### Config File Not Found
```
config file not found: /path/to/config.json
```

### Config File Invalid
```
Warning: invalid config file /path/to/config.json: <serde error>
```

## Transient vs Non-transient Errors

Transient errors (retried automatically):
- EAGAIN/EWOULDBLOCK (os error 35, 11)
- EOF / empty JSON response
- Connection reset / broken pipe
- Connection refused

Non-transient errors (fail immediately):
- Unknown command
- Invalid session name
- Permission denied

See `daemon-communication.md` for full list of transient error patterns.
