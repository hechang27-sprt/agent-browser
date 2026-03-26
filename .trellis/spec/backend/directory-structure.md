# Directory Structure

> `cli/src/native/` module organization

## Top-Level Modules

| File | Purpose |
|------|---------|
| `daemon.rs` | Unix/TCP socket server, `run_daemon()`, tokio::select loop |
| `actions.rs` | `execute_command()`, `DaemonState`, command routing |
| `browser.rs` | `BrowserManager` - CDP session, target tracking, iframe management |
| `snapshot.rs` | Accessibility tree snapshot generation |
| `element.rs` | Element ref lifecycle, `RefMap` |
| `interaction.rs` | Mouse, keyboard, drag-drop interactions |
| `cookies.rs` | Cookie get/set operations |
| `storage.rs` | localStorage/sessionStorage via CDP |
| `state.rs` | Session state save/load with AES-GCM encryption |
| `stream.rs` | WebSocket streaming server |
| `network.rs` | HAR recording, request interception |
| `tracing.rs` | Chrome tracing (performance profiling) |
| `recording.rs` | Session video recording |
| `diff.rs` | Snapshot diffing |
| `policy.rs` | Action policy enforcement |
| `providers.rs` | Provider (browser engine) selection |
| `auth.rs` | Auth vault login |
| `inspect_server.rs` | DevTools inspect proxy |
| `screenshot.rs` | Screenshot capture with annotation |
| `install.rs` | Chrome download/install |

## cdp/ Subdirectory

### `cdp/chrome.rs`
Chrome browser launch with `ChromeProcess`:

```rust
// cli/src/native/cdp/chrome.rs:8-12
pub struct ChromeProcess {
    child: Child,
    pub ws_url: String,
    temp_user_data_dir: Option<PathBuf>,
}
```

Key functions:
- `launch_chrome(options: &LaunchOptions) -> Result<ChromeProcess, String>` - Launch with retries
- `find_chrome() -> Option<PathBuf>` - Multi-location Chrome discovery
- `auto_connect_cdp() -> Result<String, String>` - Connect to existing Chrome

Launch args include `--headless=new`, `--remote-debugging-port=0`, sandbox auto-disable for containers/CI.

### `cdp/lightpanda.rs`
Lightpanda browser launch with `LightpandaProcess`:

```rust
// cli/src/native/cdp/lightpanda.rs:17-21
pub struct LightpandaProcess {
    child: Child,
    pub ws_url: String,
    _log_drainers: Vec<std::thread::JoinHandle<()>>,
}
```

Key difference: Lightpanda uses `--http_proxy` for proxy support, has different discovery.

### `cdp/discovery.rs`
CDP URL discovery with 3-method fallback:

```rust
// cli/src/native/cdp/discovery.rs:20-26
pub async fn discover_cdp_url(
    host: &str,
    port: u16,
    query: Option<&str>,
) -> Result<String, String> {
    discover_cdp_url_with_timeout(host, port, query, DEFAULT_DISCOVERY_TIMEOUT).await
}
```

Methods tried in order: `/json/version` -> `/json/list` -> direct WebSocket `/devtools/browser`.

### `cdp/client.rs`
WebSocket CDP client with pending request map:

```rust
// cli/src/native/cdp/client.rs:27-44
pub struct CdpClient {
    ws_tx: Arc<Mutex<SplitSink<WebSocketStream<MaybeTlsStream<TcpStream>>, Message>>>,
    next_id: AtomicU64,
    pending: PendingMap,  // HashMap<u64, oneshot::Sender<CdpMessage>>
    event_tx: broadcast::Sender<CdpEvent>,
    raw_tx: broadcast::Sender<RawCdpMessage>,
    _reader_handle: tokio::task::JoinHandle<()>,
    _keepalive_handle: tokio::task::JoinHandle<()>,
}
```

### `cdp/types.rs`
CDP type definitions. Notable: `string_or_int` deserializer for Lightpanda compatibility:

```rust
// cli/src/native/cdp/types.rs:7-20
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

## webdriver/ Subdirectory

### `webdriver/backend.rs`
`BrowserBackend` trait for backend-agnostic actions:

```rust
// cli/src/native/webdriver/backend.rs:7-39
#[async_trait]
pub trait BrowserBackend: Send + Sync {
    async fn navigate(&self, url: &str) -> Result<(), String>;
    async fn get_url(&self) -> Result<String, String>;
    async fn get_title(&self) -> Result<String, String>;
    async fn get_content(&self) -> Result<String, String>;
    async fn evaluate(&self, script: &str) -> Result<Value, String>;
    async fn screenshot(&self) -> Result<String, String>;
    async fn click(&self, selector: &str) -> Result<(), String>;
    async fn fill(&self, selector: &str, value: &str) -> Result<(), String>;
    async fn close(&mut self) -> Result<(), String>;
    // ...
    fn supports(&self, feature: &str) -> bool {
        match feature {
            "navigate" | "evaluate" | "screenshot" | "click" | "fill" => true,
            "screencast" | "tracing" | "network_intercept" | "cdp" => self.backend_type() == "cdp",
            _ => false,
        }
    }
}
```

WebDriver unsupported actions list:

```rust
// cli/src/native/webdriver/backend.rs:115-130
pub const WEBDRIVER_UNSUPPORTED_ACTIONS: &[&str] = &[
    "screencast_start", "screencast_stop",
    "trace_start", "trace_stop",
    "profiler_start", "profiler_stop",
    "route", "unroute",
    "expose", "addscript", "addinitscript",
    "network", "har_start", "har_stop",
];
```

### `webdriver/safari.rs`
SafariDriver launch:

```rust
// cli/src/native/webdriver/safari.rs:5-8
pub struct SafariDriverProcess {
    child: Child,
    pub port: u16,
}
```

### `webdriver/ios.rs`
iOS device management:

```rust
// cli/src/native/webdriver/ios.rs:4-11
pub struct IosDevice {
    pub name: String,
    pub udid: String,
    pub state: String,
    pub runtime: String,
    pub is_real: bool,
}
```

Functions: `list_simulators()`, `list_real_devices()`, `boot_simulator()`, `select_device()`.

### `webdriver/appium.rs`
Appium/XCUITest for iOS:

```rust
// cli/src/native/webdriver/appium.rs:10-14
pub struct AppiumManager {
    pub client: WebDriverClient,
    appium_process: Option<Child>,
    pub device_udid: Option<String>,
}
```

## Test Modules (inline in native/)

```rust
// cli/src/native/mod.rs:44-47
#[cfg(test)]
mod e2e_tests;
#[cfg(test)]
mod parity_tests;
```

E2E tests are marked `#[ignore]` and run with `cargo test e2e -- --ignored --test-threads=1`.
