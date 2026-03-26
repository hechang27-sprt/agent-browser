# CDP Implementation

> Chrome DevTools Protocol integration

## Browser Types

The project supports two CDP-capable browsers:

1. **Chrome** (default) - Full CDP via Chrome's DevTools port
2. **Lightpanda** - Lightpanda headless browser via CDP

## Chrome Launch

```rust
// cli/src/native/cdp/chrome.rs:219-251
pub fn launch_chrome(options: &LaunchOptions) -> Result<ChromeProcess, String> {
    let chrome_path = match &options.executable_path {
        Some(p) => PathBuf::from(p),
        None => {
            find_chrome().ok_or("Chrome not found. Run `agent-browser install`...")?
        }
    };

    let max_attempts = 3;
    let mut last_err = String::new();

    for attempt in 1..=max_attempts {
        match try_launch_chrome(&chrome_path, options) {
            Ok(process) => return Ok(process),
            Err(e) => {
                last_err = e;
                if attempt < max_attempts {
                    eprintln!("[chrome] Launch attempt {}/{} failed, retrying in 500ms...", attempt, max_attempts);
                    std::thread::sleep(Duration::from_millis(500));
                }
            }
        }
    }
    Err(last_err)
}
```

### LaunchOptions

```rust
// cli/src/native/cdp/chrome.rs:76-92
pub struct LaunchOptions {
    pub headless: bool,
    pub executable_path: Option<String>,
    pub proxy: Option<String>,
    pub proxy_bypass: Option<String>,
    pub proxy_username: Option<String>,
    pub proxy_password: Option<String>,
    pub profile: Option<String>,
    pub args: Vec<String>,
    pub allow_file_access: bool,
    pub extensions: Option<Vec<String>>,
    pub storage_state: Option<String>,
    pub user_agent: Option<String>,
    pub ignore_https_errors: bool,
    pub color_scheme: Option<String>,
    pub download_path: Option<String>,
}
```

### Chrome Args Construction

```rust
// cli/src/native/cdp/chrome.rs:122-217
fn build_chrome_args(options: &LaunchOptions) -> Result<ChromeArgs, String> {
    let mut args = vec![
        "--remote-debugging-port=0".to_string(),
        "--no-first-run".to_string(),
        "--no-default-browser-check".to_string(),
        // ... many more
    ];

    if options.headless && !has_extensions {
        args.push("--headless=new".to_string());
        args.push("--enable-unsafe-swiftshader".to_string());
    }

    // Temp user data dir for headless mode
    if options.profile.is_none() {
        let dir = std::env::temp_dir().join(format!("agent-browser-chrome-{}", uuid::Uuid::new_v4()));
        std::fs::create_dir_all(&dir)?;
        args.push(format!("--user-data-dir={}", dir.display()));
    }
}
```

### CDP URL Discovery (DevToolsActivePort)

```rust
// cli/src/native/cdp/chrome.rs:318-348
fn wait_for_devtools_active_port(
    child: &mut Child,
    user_data_dir: &Path,
    deadline: std::time::Instant,
) -> Result<String, String> {
    let poll_interval = Duration::from_millis(50);

    while std::time::Instant::now() <= deadline {
        if let Ok(Some(status)) = child.try_wait() {
            return Err(format!("Chrome exited early (exit code: {})", status.code().unwrap_or(-1)));
        }

        if let Some((port, ws_path)) = read_devtools_active_port(user_data_dir) {
            let ws_url = format!("ws://127.0.0.1:{}{}", port, ws_path);
            return Ok(ws_url);
        }

        std::thread::sleep(poll_interval);
    }
    Err("Timeout waiting for DevToolsActivePort".to_string())
}
```

## Lightpanda Differences

```rust
// cli/src/native/cdp/lightpanda.rs:43-60
fn build_lightpanda_serve_args(port: u16, proxy: Option<&str>) -> Vec<String> {
    let mut args = vec![
        "serve".to_string(),
        "--host".to_string(),
        "127.0.0.1".to_string(),
        "--port".to_string(),
        port.to_string(),
        "--timeout".to_string(),
        LIGHTPANDA_SESSION_TIMEOUT_SECS.to_string(),  // 604800 (1 week)
    ];

    if let Some(proxy) = proxy {
        args.push("--http_proxy".to_string());
        args.push(proxy.to_string());
    }
    args
}
```

## CDP Discovery Strategy

```rust
// cli/src/native/cdp/discovery.rs:28-65
pub async fn discover_cdp_url_with_timeout(
    host: &str,
    port: u16,
    query: Option<&str>,
    timeout: Duration,
) -> Result<String, String> {
    // Primary: /json/version
    let version_err = match fetch_cdp_info(host, port, timeout).await {
        Ok(info) => {
            if let Some(ws_url) = info.web_socket_debugger_url {
                return Ok(append_query(&rewrite_ws_host(&ws_url, host, port), query));
            }
            format!("No webSocketDebuggerUrl in /json/version")
        }
        Err(e) => e,
    };

    // Fallback: /json/list
    let list_err = match fetch_cdp_list(host, port, timeout).await {
        Ok(ws_url) => return Ok(append_query(&rewrite_ws_host(&ws_url, host, port), query)),
        Err(e) => e,
    };

    // Final fallback: direct WebSocket at /devtools/browser
    match discover_cdp_ws(host, port, timeout).await {
        Ok(ws_url) => Ok(append_query(&ws_url, query)),
        Err(ws_err) => Err(format!(
            "All CDP discovery methods failed: /json/version: {}; /json/list: {}; WebSocket: {}",
            version_err, list_err, ws_err
        )),
    }
}
```

## string_or_int for Lightpanda Compatibility

Lightpanda sends numeric nodeIds as integers, Chrome sends strings. The deserializer handles both:

```rust
// cli/src/native/cdp/types.rs:4-20
fn string_or_int<'de, D>(deserializer: D) -> Result<String, D::Error>
where
    D: Deserializer<'de>,
{
    let v = Value::deserialize(deserializer)?;
    match v {
        Value::String(s) => Ok(s),
        Value::Number(n) => Ok(n.to_string()),
        other => Err(serde::de::Error::custom(format!(
            "expected string or integer, got {}", other
        ))),
    }
}
```

Applied to AXTree nodes:

```rust
// cli/src/native/cdp/types.rs:302-316
#[derive(Debug, Clone, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct AXNode {
    #[serde(deserialize_with = "string_or_int")]
    pub node_id: String,
    pub role: Option<AXValue>,
    pub name: Option<AXValue>,
    pub value: Option<AXValue>,
    // ...
    #[serde(default, deserialize_with = "opt_vec_string_or_int")]
    pub child_ids: Option<Vec<String>>,
}
```

## CDP Client

```rust
// cli/src/native/cdp/client.rs:46-70
impl CdpClient {
    pub async fn connect(url: &str) -> Result<Self, String> {
        let ws_config = WebSocketConfig {
            max_message_size: None,  // Unlimited for large CDP responses
            max_frame_size: None,
            ..Default::default()
        };

        let (ws_stream, _) = tokio_tungstenite::connect_async_with_config(url, Some(ws_config), false)
            .await
            .map_err(|e| format!("CDP WebSocket connect failed: {}", e))?;

        enable_tcp_keepalive(ws_stream.get_ref());

        let (ws_tx, mut ws_rx) = ws_stream.split();
        let pending: PendingMap = Arc::new(Mutex::new(HashMap::new()));
        let (event_tx, _) = broadcast::channel(256);

        // Reader loop broadcasts events and fulfills pending requests
        // ...
    }
}
```

## Auto-Connect to Existing Chrome

```rust
// cli/src/native/cdp/chrome.rs:526-557
pub async fn auto_connect_cdp() -> Result<String, String> {
    let user_data_dirs = get_chrome_user_data_dirs();

    for dir in &user_data_dirs {
        if let Some((port, ws_path)) = read_devtools_active_port(dir) {
            // Try HTTP endpoint first (pre-M144)
            if let Ok(ws_url) = discover_cdp_url("127.0.0.1", port, None).await {
                return Ok(ws_url);
            }
            // M144+: verify port is reachable before returning
            if is_port_reachable(port) {
                return Ok(format!("ws://127.0.0.1:{}{}", port, ws_path));
            }
            // Remove stale DevToolsActivePort file
            let _ = std::fs::remove_file(&dir.join("DevToolsActivePort"));
        }
    }

    // Fallback: probe common ports
    for port in [9222u16, 9229] {
        if let Ok(ws_url) = discover_cdp_url("127.0.0.1", port, None).await {
            return Ok(ws_url);
        }
    }

    Err("No running Chrome instance found...".to_string())
}
```
