# Output Formatting

Documentation of output formatting patterns from `cli/src/output.rs` and `cli/src/color.rs`.

## OutputOptions

Located in `cli/src/output.rs:19-34`:

```rust
#[derive(Default)]
pub struct OutputOptions {
    pub json: bool,
    pub content_boundaries: bool,
    pub max_output: Option<usize>,
}

impl OutputOptions {
    pub fn from_flags(flags: &crate::flags::Flags) -> Self {
        Self {
            json: flags.json,
            content_boundaries: flags.content_boundaries,
            max_output: flags.max_output,
        }
    }
}
```

## print_response_with_opts

The main response formatting function in `cli/src/output.rs:133-158`:

```rust
pub fn print_response_with_opts(resp: &Response, action: Option<&str>, opts: &OutputOptions) {
    if opts.json {
        // JSON mode - output raw JSON
        println!("{}", serde_json::to_string(resp).unwrap_or_default());
        return;
    }

    if !resp.success {
        // Error case - use red color
        eprintln!(
            "{} {}",
            color::error_indicator(),
            resp.error.as_deref().unwrap_or("Unknown error")
        );
        return;
    }

    // Success case - format based on action and data structure
    if let Some(data) = &resp.data {
        // Route by action to avoid fragile shape probing
        match action {
            Some("dialog") => { /* dialog-specific formatting */ }
            Some("diff_snapshot") => { /* snapshot diff */ }
            Some("diff_screenshot") => { /* screenshot diff */ }
            // ... more action-specific formatters
            _ => { /* generic data formatting */ }
        }
    }
}
```

## Color Output (color.rs)

Located in `cli/src/color.rs`. All color functions respect `NO_COLOR` environment variable per https://no-color.org/:

```rust
// cli/src/color.rs:9-13
pub fn is_enabled() -> bool {
    static COLORS_ENABLED: OnceLock<bool> = OnceLock::new();
    *COLORS_ENABLED.get_or_init(|| env::var("NO_COLOR").is_err())
}
```

### Color Functions

```rust
pub fn red(text: &str) -> String { /* \x1b[31m */ }
pub fn green(text: &str) -> String { /* \x1b[32m */ }
pub fn yellow(text: &str) -> String { /* \x1b[33m */ }
pub fn cyan(text: &str) -> String { /* \x1b[36m */ }
pub fn bold(text: &str) -> String { /* \x1b[1m */ }
pub fn dim(text: &str) -> String { /* \x1b[2m */ }
```

### Indicator Functions

```rust
pub fn error_indicator() -> &'static str { /* "✗" with red color */ }
pub fn success_indicator() -> &'static str { /* "✓" with green color */ }
pub fn warning_indicator() -> &'static str { /* "⚠" with yellow color */ }

pub fn console_level_prefix(level: &str) -> String {
    // e.g., "[error]", "[warning]", "[info]" with colors
}
```

## Content Boundaries

For LLM safety, page content can be wrapped in boundary markers:

```rust
// cli/src/output.rs:61-75
fn print_with_boundaries(content: &str, origin: Option<&str>, opts: &OutputOptions) {
    let content = truncate_if_needed(content, opts.max_output);
    if opts.content_boundaries {
        let nonce = get_boundary_nonce();
        println!(
            "--- AGENT_BROWSER_PAGE_CONTENT nonce={} origin={} ---",
            nonce, origin_str
        );
        println!("{}", content);
        println!("--- END_AGENT_BROWSER_PAGE_CONTENT nonce={} ---", nonce);
    } else {
        println!("{}", content);
    }
}
```

The nonce is generated using CSPRNG (`getrandom`) to prevent pages from predicting/spoofing boundaries.

## Response Structure

The `Response` type in `cli/src/connection.rs:24-31`:

```rust
#[derive(Deserialize, Serialize, Default)]
pub struct Response {
    pub success: bool,
    pub data: Option<Value>,
    pub error: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub warning: Option<String>,
}
```

## Output Modes

### Human-Readable (default)
- Uses colored indicators and formatted text
- Different formatting per action type (navigation, snapshot, dialog, etc.)

### JSON Mode (`--json` flag)
- Outputs raw `Response` JSON
- Includes `warning` field in JSON when dialog is pending

### With Content Boundaries
- Wraps page-sourced content in boundary markers
- Uses CSPRNG nonce to prevent spoofing
- Example output:
  ```
  --- AGENT_BROWSER_PAGE_CONTENT nonce=a1b2c3d4e5f6 origin=https://example.com ---
  [accessibility tree content]
  --- END_AGENT_BROWSER_PAGE_CONTENT nonce=a1b2c3d4e5f6 ---
  ```

## Truncation

```rust
// cli/src/output.rs:36-59
fn truncate_if_needed(content: &str, max: Option<usize>) -> String {
    let Some(limit) = max else {
        return content.to_string();
    };
    if content.len() <= limit {
        return content.to_string();
    }
    match content.char_indices().nth(limit).map(|(i, _)| i) {
        Some(byte_offset) => {
            format!(
                "{}\n[truncated: showing {} of {} chars. Use --max-output to adjust]",
                &content[..byte_offset],
                limit,
                total_chars
            )
        }
        None => content.to_string(),
    }
}
```
