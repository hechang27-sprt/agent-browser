# Command Parsing

Documentation of CLI command parsing patterns from `cli/src/commands.rs` and `cli/src/flags.rs`.

## Command Structure

Commands follow this structure:

```bash
agent-browser <command> [args...] [flags...]
```

Example from `cli/src/commands.rs`:

```rust
// cli/src/commands.rs:96-133
match cmd {
    // Navigation
    "open" | "goto" | "navigate" => {
        let url = rest.first().ok_or_else(|| ParseError::MissingArguments {
            context: cmd.to_string(),
            usage: "open <url>",
        })?;
        // URL normalization (add https:// if missing)
        Ok(json!({ "id": id, "action": "navigate", "url": url }))
    }
    "back" => Ok(json!({ "id": id, "action": "back" })),
    "forward" => Ok(json!({ "id": id, "action": "forward" })),
    "reload" => Ok(json!({ "id": id, "action": "reload" })),
    // ...
}
```

## ParseError Enum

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

impl ParseError {
    pub fn format(&self) -> String { /* ... */ }
}
```

## Flag Parsing with parse_flags()

Located in `cli/src/flags.rs:266-316`:

```rust
pub struct Flags {
    pub json: bool,
    pub headed: bool,
    pub debug: bool,
    pub session: String,
    pub headers: Option<String>,
    pub executable_path: Option<String>,
    pub cdp: Option<String>,
    pub extensions: Vec<String>,
    pub profile: Option<String>,
    pub state: Option<String>,
    pub proxy: Option<String>,
    pub proxy_bypass: Option<String>,
    pub args: Option<String>,
    pub user_agent: Option<String>,
    pub provider: Option<String>,
    pub ignore_https_errors: bool,
    pub allow_file_access: bool,
    pub device: Option<String>,
    pub auto_connect: bool,
    pub session_name: Option<String>,
    pub annotate: bool,
    pub color_scheme: Option<String>,
    pub download_path: Option<String>,
    pub content_boundaries: bool,
    pub max_output: Option<usize>,
    pub allowed_domains: Option<Vec<String>>,
    pub action_policy: Option<String>,
    pub confirm_actions: Option<String>,
    pub confirm_interactive: bool,
    pub engine: Option<String>,
    pub screenshot_dir: Option<String>,
    pub screenshot_quality: Option<u32>,
    pub screenshot_format: Option<String>,
    pub idle_timeout: Option<String>,
    // Track which launch-time options were explicitly passed via CLI
    pub cli_executable_path: bool,
    pub cli_extensions: bool,
    pub cli_profile: bool,
    // ... more cli_* tracking fields
}
```

Flag parsing is done in `parse_flags()` which:
1. Loads config from file (`~/.agent-browser/config.json` and `./agent-browser.json`)
2. Merges with environment variables
3. Overrides with CLI arguments

## Subcommand Patterns

### Simple subcommand match

```rust
// cli/src/commands.rs:992-1013
"tab" => match rest.first().copied() {
    Some("new") => {
        let mut cmd = json!({ "id": id, "action": "tab_new" });
        if let Some(url) = rest.get(1) {
            cmd["url"] = json!(url);
        }
        Ok(cmd)
    }
    Some("list") => Ok(json!({ "id": id, "action": "tab_list" })),
    Some("close") => { /* ... */ }
    Some(n) if n.parse::<i32>().is_ok() => { /* switch to tab by index */ }
    _ => Ok(json!({ "id": id, "action": "tab_list" })),
},
```

### Subcommand with flags

```rust
// cli/src/commands.rs:609-735 (auth command)
"auth" => {
    let sub = rest.first().map(|s| s.as_ref());
    match sub {
        Some("save") => {
            // Parse --url, --username, --password, etc.
            let mut j = 2;
            while j < rest.len() {
                match rest[j] {
                    "--url" => { url = rest.get(j + 1).cloned(); j += 1; }
                    "--username" => { username = rest.get(j + 1).cloned(); j += 1; }
                    "--password" => { password = rest.get(j + 1).cloned(); j += 1; }
                    "--password-stdin" => { password_stdin = true; }
                    // ...
                }
                j += 1;
            }
        }
        Some("login") => { /* ... */ }
        Some("list") => Ok(json!({ "id": id, "action": "auth_list" })),
        _ => Err(ParseError::UnknownSubcommand {
            subcommand: sub.unwrap_or("(none)").to_string(),
            valid_options: &["save", "login", "list", "delete", "show"],
        }),
    }
}
```

### Subcommand with positional arguments

```rust
// cli/src/commands.rs:139-153 (click command)
"click" => {
    let new_tab = rest.contains(&"--new-tab");
    let sel = rest
        .iter()
        .find(|arg| **arg != "--new-tab")
        .ok_or_else(|| ParseError::MissingArguments {
            context: "click".to_string(),
            usage: "click <selector> [--new-tab]",
        })?;
    if new_tab {
        Ok(json!({ "id": id, "action": "click", "selector": sel, "newTab": true }))
    } else {
        Ok(json!({ "id": id, "action": "click", "selector": sel }))
    }
}
```

## Validation

Session name validation in `cli/src/validation.rs`:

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

## Request ID Generation

```rust
// cli/src/commands.rs:63-72
pub fn gen_id() -> String {
    format!(
        "r{}",
        std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH)
            .unwrap()
            .as_micros()
            % 1000000
    )
}
```
