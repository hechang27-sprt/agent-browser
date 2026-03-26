# WebDriver Implementation

> Safari/iOS automation via WebDriver protocol

## BackendType Enum

```rust
// cli/src/native/actions.rs:137-140
pub enum BackendType {
    Cdp,
    WebDriver,
}
```

## BrowserBackend Trait

The `BrowserBackend` trait abstracts browser operations for both CDP and WebDriver:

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
    async fn back(&self) -> Result<(), String>;
    async fn forward(&self) -> Result<(), String>;
    async fn reload(&self) -> Result<(), String>;
    async fn get_cookies(&self) -> Result<Value, String>;
    fn backend_type(&self) -> &str;

    fn supports(&self, feature: &str) -> bool {
        match feature {
            "navigate" | "evaluate" | "screenshot" | "click" | "fill" => true,
            "screencast" | "tracing" | "network_intercept" | "cdp" => self.backend_type() == "cdp",
            _ => false,
        }
    }
}
```

## WebDriverUnsupportedActions

Actions not available on WebDriver backends:

```rust
// cli/src/native/webdriver/backend.rs:115-130
pub const WEBDRIVER_UNSUPPORTED_ACTIONS: &[&str] = &[
    "screencast_start",
    "screencast_stop",
    "trace_start",
    "trace_stop",
    "profiler_start",
    "profiler_stop",
    "route",
    "unroute",
    "expose",
    "addscript",
    "addinitscript",
    "network",
    "har_start",
    "har_stop",
];
```

## Safari Flow

### SafariDriverProcess

```rust
// cli/src/native/webdriver/safari.rs:5-8
pub struct SafariDriverProcess {
    child: Child,
    pub port: u16,
}
```

### Launch safaridriver

```rust
// cli/src/native/webdriver/safari.rs:46-63
pub fn launch_safaridriver(port: u16) -> Result<SafariDriverProcess, String> {
    let driver_path = find_safaridriver()
        .ok_or("safaridriver not found. Safari WebDriver requires macOS with Safari.")?;

    let child = Command::new(&driver_path)
        .arg("--port")
        .arg(port.to_string())
        .stdin(Stdio::null())
        .stdout(Stdio::null())
        .stderr(Stdio::null())
        .spawn()
        .map_err(|e| format!("Failed to launch safaridriver: {}", e))?;

    std::thread::sleep(Duration::from_millis(500));

    Ok(SafariDriverProcess { child, port })
}
```

## iOS Simulator Flow

### IosDevice struct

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

### Device Selection

```rust
// cli/src/native/webdriver/ios.rs:151-188
pub fn select_device(device_name: Option<&str>, udid: Option<&str>) -> Result<IosDevice, String> {
    if let Some(u) = udid {
        let devices = list_all_devices()?;
        return devices
            .into_iter()
            .find(|d| d.udid == u)
            .ok_or_else(|| format!("Device with UDID '{}' not found", u));
    }

    if let Some(name) = device_name {
        let devices = list_all_devices()?;
        return devices
            .into_iter()
            .find(|d| d.name.to_lowercase().contains(&name.to_lowercase()))
            .ok_or_else(|| format!("Device '{}' not found", name));
    }

    // Default: prefer most recent iPhone, prefer Pro
    let devices = list_simulators()?;
    let iphone_devices: Vec<&IosDevice> = devices
        .iter()
        .filter(|d| d.name.starts_with("iPhone"))
        .collect();

    if iphone_devices.is_empty() {
        return devices.into_iter().next().ok_or("No iOS simulators found".to_string());
    }

    if let Some(pro) = iphone_devices.iter().find(|d| d.name.contains("Pro")) {
        return Ok((*pro).clone());
    }

    Ok((*iphone_devices.last().unwrap()).clone())
}
```

## Appium/XCUITest Flow

### AppiumManager

```rust
// cli/src/native/webdriver/appium.rs:10-14
pub struct AppiumManager {
    pub client: WebDriverClient,
    appium_process: Option<Child>,
    pub device_udid: Option<String>,
}
```

### Connect or Launch Appium

```rust
// cli/src/native/webdriver/appium.rs:17-41
pub async fn connect_or_launch(device_udid: Option<&str>) -> Result<Self, String> {
    let port = APPIUM_DEFAULT_PORT;
    let client = WebDriverClient::new(port);

    // Check if Appium is already running
    if is_appium_running(port).await {
        return Ok(Self { client, appium_process: None, device_udid: device_udid.map(String::from) });
    }

    // Launch Appium
    let appium_process = launch_appium(port)?;
    wait_for_appium(port, APPIUM_STARTUP_TIMEOUT_SECS).await?;

    Ok(Self { client, appium_process: Some(appium_process), device_udid: device_udid.map(String::from) })
}
```

### iOS Capabilities with Vendor Prefix

```rust
// cli/src/native/webdriver/appium.rs:43-70
pub fn build_ios_capabilities(
    device_udid: Option<&str>,
    device_name: Option<&str>,
    platform_version: Option<&str>,
) -> Value {
    let mut caps = json!({
        "platformName": "iOS",
        "appium:automationName": "XCUITest",
        "browserName": "Safari",
        "appium:noReset": true,
    });

    // W3C standard capabilities must NOT have vendor prefix
    // Non-standard capabilities MUST have appium: prefix
    if let Some(name) = device_name {
        caps["appium:deviceName"] = json!(name);
    } else {
        caps["appium:deviceName"] = json!("iPhone");
    }
    // ...
}
```

### Tap and Swipe Gestures

```rust
// cli/src/native/webdriver/appium.rs:85-105
pub async fn tap(&self, x: f64, y: f64) -> Result<(), String> {
    let sid = self.client.session_id_pub().ok_or("No active session")?.to_string();
    let actions = json!({
        "actions": [{
            "type": "pointer",
            "id": "finger1",
            "parameters": { "pointerType": "touch" },
            "actions": [
                { "type": "pointerMove", "duration": 0, "x": x as i64, "y": y as i64 },
                { "type": "pointerDown", "button": 0 },
                { "type": "pause", "duration": 100 },
                { "type": "pointerUp", "button": 0 },
            ]
        }]
    });
    self.client.execute_actions(&sid, &actions).await
}
```

## WebDriver Client

The `WebDriverClient` communicates over HTTP to the WebDriver server:

```rust
// cli/src/native/webdriver/client.rs
// Sends POST /session/{session_id}/element to find elements
// Sends POST /session/{session_id}/execute/sync to run scripts
// Sends POST /session/{session_id}/screenshot to capture screenshots
```

## Appium Launch

```rust
// cli/src/native/webdriver/appium.rs:166-189
fn launch_appium(port: u16) -> Result<Child, String> {
    // Try npx appium first, then direct appium
    let result = Command::new("npx")
        .args(["appium", "--relaxed-security", "--port", &port.to_string()])
        .stdin(Stdio::null())
        .stdout(Stdio::piped())
        .stderr(Stdio::piped())
        .spawn();

    match result {
        Ok(child) => Ok(child),
        Err(_) => Command::new("appium")
            .args(["--relaxed-security", "--port", &port.to_string()])
            .stdin(Stdio::null())
            .stdout(Stdio::piped())
            .stderr(Stdio::piped())
            .spawn()
            .map_err(|e| format!("Failed to launch Appium. Install with: npm install -g appium. Error: {}", e)),
    }
}
```
