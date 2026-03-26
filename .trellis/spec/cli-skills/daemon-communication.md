# Daemon Communication

Documentation of socket-based daemon communication patterns from `cli/src/connection.rs`.

## Connection Types

Located in `cli/src/connection.rs:33-66`:

```rust
#[allow(dead_code)]
pub enum Connection {
    #[cfg(unix)]
    Unix(UnixStream),
    Tcp(TcpStream),
}

impl Read for Connection { /* delegates to underlying stream */ }
impl Write for Connection { /* delegates to underlying stream */ }
```

## Request/Response Protocol

### Request Structure

```rust
// cli/src/connection.rs:15-22
#[derive(Serialize)]
#[allow(dead_code)]
pub struct Request {
    pub id: String,
    pub action: String,
    #[serde(flatten)]
    pub extra: Value,
}
```

### Response Structure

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

## Socket Directory Resolution

Located in `cli/src/connection.rs:86-110`:

```rust
pub fn get_socket_dir() -> PathBuf {
    // Priority: AGENT_BROWSER_SOCKET_DIR > XDG_RUNTIME_DIR > ~/.agent-browser > tmpdir
    if let Ok(dir) = env::var("AGENT_BROWSER_SOCKET_DIR") {
        if !dir.is_empty() {
            return PathBuf::from(dir);
        }
    }
    if let Ok(runtime_dir) = env::var("XDG_RUNTIME_DIR") {
        if !runtime_dir.is_empty() {
            return PathBuf::from(runtime_dir).join("agent-browser");
        }
    }
    if let Some(home) = dirs::home_dir() {
        return home.join(".agent-browser");
    }
    env::temp_dir().join("agent-browser")
}
```

### Socket File Naming

```rust
// cli/src/connection.rs:113-119
#[cfg(unix)]
fn get_socket_path(session: &str) -> PathBuf {
    get_socket_dir().join(format!("{}.sock", session))
}

fn get_pid_path(session: &str) -> PathBuf {
    get_socket_dir().join(format!("{}.pid", session))
}
```

## Daemon Lifecycle

### ensure_daemon()

Located in `cli/src/connection.rs:293-448`:

```rust
pub fn ensure_daemon(session: &str, opts: &DaemonOptions) -> Result<DaemonResult, String> {
    // Check if daemon is already running
    if daemon_ready(session) {
        // Double-check with delay to handle race during shutdown
        thread::sleep(Duration::from_millis(150));
        if daemon_ready(session) {
            return Ok(DaemonResult { already_running: true });
        }
    }

    // Clean up stale socket/pid files
    cleanup_stale_files(session);

    // Validate socket path length (Unix limit 103 bytes)
    #[cfg(unix)]
    {
        let socket_path = get_socket_path(session);
        if socket_path.as_os_str().len() > 103 {
            return Err(format!(
                "Session name '{}' is too long. Socket path would be {} bytes (max 103).",
                session, path_len
            ));
        }
    }

    // Spawn daemon process
    let exe_path = env::current_exe().map_err(|e| e.to_string())?;
    // ... spawn with pre_exec/setsid on Unix

    // Wait for daemon to be ready (50 x 100ms = 5s timeout)
    for _ in 0..50 {
        if daemon_ready(session) {
            return Ok(DaemonResult { already_running: false });
        }
        // Check for early daemon exit and surface stderr
        thread::sleep(Duration::from_millis(100));
    }

    Err(format!("Daemon failed to start ({})", endpoint_info))
}
```

### DaemonOptions

```rust
// cli/src/connection.rs:183-210
pub struct DaemonOptions<'a> {
    pub headed: bool,
    pub debug: bool,
    pub executable_path: Option<&'a str>,
    pub extensions: &'a [String],
    pub args: Option<&'a str>,
    pub user_agent: Option<&'a str>,
    pub proxy: Option<&'a str>,
    pub proxy_bypass: Option<&'a str>,
    pub proxy_username: Option<&'a str>,
    pub proxy_password: Option<&'a str>,
    pub ignore_https_errors: bool,
    pub allow_file_access: bool,
    pub profile: Option<&'a str>,
    pub state: Option<&'a str>,
    pub provider: Option<&'a str>,
    pub device: Option<&'a str>,
    pub session_name: Option<&'a str>,
    pub download_path: Option<&'a str>,
    pub allowed_domains: Option<&'a [String]>,
    pub action_policy: Option<&'a str>,
    pub confirm_actions: Option<&'a str>,
    pub engine: Option<&'a str>,
    pub auto_connect: bool,
    pub idle_timeout: Option<&'a str>,
    pub cdp: Option<&'a str>,
}
```

## send_command

Located in `cli/src/connection.rs:467-496`:

```rust
pub fn send_command(cmd: Value, session: &str) -> Result<Response, String> {
    // Retry logic for transient errors (EAGAIN/EWOULDBLOCK/connection issues)
    const MAX_RETRIES: u32 = 5;
    const RETRY_DELAY_MS: u64 = 200;

    let mut last_error = String::new();

    for attempt in 0..MAX_RETRIES {
        if attempt > 0 {
            thread::sleep(Duration::from_millis(RETRY_DELAY_MS * (attempt as u64)));
        }

        match send_command_once(&cmd, session) {
            Ok(response) => return Ok(response),
            Err(e) => {
                if is_transient_error(&e) {
                    last_error = e;
                    continue;
                }
                // Non-transient error, fail immediately
                return Err(e);
            }
        }
    }

    Err(format!(
        "{} (after {} retries - daemon may be busy or unresponsive)",
        last_error, MAX_RETRIES
    ))
}
```

### send_command_once

```rust
// cli/src/connection.rs:522-542
fn send_command_once(cmd: &Value, session: &str) -> Result<Response, String> {
    let mut stream = connect(session)?;

    stream.set_read_timeout(Some(Duration::from_secs(30))).ok();
    stream.set_write_timeout(Some(Duration::from_secs(5))).ok();

    let mut json_str = serde_json::to_string(cmd).map_err(|e| e.to_string())?;
    json_str.push('\n');

    stream.write_all(json_str.as_bytes())?;
    stream.flush()?;

    let mut reader = BufReader::new(stream);
    let mut response_line = String::new();
    reader.read_line(&mut response_line)?;

    serde_json::from_str(&response_line).map_err(|e| format!("Invalid response: {}", e))
}
```

## Transient Error Detection

Located in `cli/src/connection.rs:498-520`:

```rust
fn is_transient_error(error: &str) -> bool {
    error.contains("os error 35") // EAGAIN on macOS
        || error.contains("os error 11") // EAGAIN on Linux
        || error.contains("WouldBlock")
        || error.contains("Resource temporarily unavailable")
        || error.contains("EOF")
        || error.contains("line 1 column 0") // Empty JSON response
        || error.contains("Connection reset")
        || error.contains("Broken pipe")
        || error.contains("os error 54") // Connection reset by peer (macOS)
        || error.contains("os error 104") // Connection reset by peer (Linux)
        || error.contains("os error 2") // No such file or directory
        || error.contains("os error 61") // Connection refused (macOS)
        || error.contains("os error 111") // Connection refused (Linux)
        || error.contains("os error 10061") // Connection refused (Windows)
        || error.contains("os error 10054") // Connection reset by peer (Windows)
}
```

## Windows TCP Fallback

On Windows (no Unix sockets), a TCP port is used:

```rust
// cli/src/connection.rs:147-155
#[cfg(windows)]
fn get_port_for_session(session: &str) -> u16 {
    let mut hash: i32 = 0;
    for c in session.chars() {
        hash = ((hash << 5).wrapping_sub(hash)).wrapping_add(c as i32);
    }
    49152 + ((hash.unsigned_abs() as u32 % 16383) as u16)
}
```

## Protocol Summary

1. CLI connects to daemon via Unix socket (TCP on Windows)
2. CLI sends JSON command with newline terminator
3. CLI reads single-line JSON response
4. Retry up to 5 times on transient errors
5. Daemon auto-starts if not running
