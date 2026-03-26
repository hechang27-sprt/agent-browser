# Testing

## Test Organization

Tests are inline within source files using `#[cfg(test)]` modules:

```rust
// cli/src/native/mod.rs:44-47
#[cfg(test)]
mod e2e_tests;
#[cfg(test)]
mod parity_tests;
```

## Unit Tests

Run with `cargo test`:

```bash
cargo test --lib
```

Example unit test in `chrome.rs`:

```rust
// cli/src/native/cdp/chrome.rs:874-891
#[test]
fn test_build_args_headless_includes_headless_flag() {
    let opts = LaunchOptions {
        headless: true,
        ..Default::default()
    };
    let result = build_chrome_args(&opts).unwrap();
    assert!(result.args.iter().any(|a| a == "--headless=new"));
    assert!(result
        .args
        .iter()
        .any(|a| a == "--enable-unsafe-swiftshader"));
    assert!(result.args.iter().any(|a| a == "--window-size=1280,720"));
    // Temp dir created when no profile
    assert!(result.temp_user_data_dir.is_some());
}
```

## E2E Tests

E2E tests launch a real Chrome instance and exercise the full command pipeline. They are marked `#[ignore]` and do not run during normal `cargo test`:

```rust
// cli/src/native/e2e_tests.rs:52-64
#[tokio::test]
#[ignore]
async fn e2e_launch_navigate_evaluate_close() {
    let mut state = DaemonState::new();

    // Launch headless Chrome
    let resp = execute_command(
        &json!({ "id": "1", "action": "launch", "headless": true }),
        &mut state,
    )
    .await;
    assert_success(&resp);
    assert_eq!(get_data(&resp)["launched"], true);
    // ...
}
```

Run E2E tests serially to avoid Chrome instance contention:

```bash
cargo test e2e -- --ignored --test-threads=1
```

## Test Fixtures

Fixtures are HTML files in `cli/src/native/test_fixtures/`:

```rust
// cli/src/native/e2e_tests.rs:32-38
fn native_test_fixture_html(name: &str) -> &'static str {
    match name {
        "drag_probe" => include_str!("test_fixtures/drag_probe.html"),
        "html5_drag_probe" => include_str!("test_fixtures/html5_drag_probe.html"),
        "pointer_capture_probe" => include_str!("test_fixtures/pointer_capture_probe.html"),
        _ => panic!("Unknown native test fixture: {}", name),
    }
}

fn native_test_fixture_url(name: &str) -> String {
    format!(
        "data:text/html;base64,{}",
        STANDARD.encode(native_test_fixture_html(name))
    )
}
```

## EnvGuard Pattern

Use `EnvGuard` to safely modify environment variables in tests:

```rust
// cli/src/test_utils.rs:1-49
pub struct EnvGuard<'a> {
    _lock: MutexGuard<'a, ()>,
    vars: Vec<(String, Option<String>)>,
}

impl<'a> EnvGuard<'a> {
    pub fn new(var_names: &[&str]) -> Self {
        let lock = ENV_MUTEX.lock().unwrap();
        let vars = var_names
            .iter()
            .map(|&name| (name.to_string(), std::env::var(name).ok()))
            .collect();
        Self { _lock: lock, vars }
    }

    pub fn set(&self, name: &str, value: &str) {
        std::env::set_var(name, value);
    }

    pub fn remove(&self, name: &str) {
        std::env::remove_var(name);
    }
}

impl Drop for EnvGuard<'_> {
    fn drop(&mut self) {
        for (name, value) in &self.vars {
            match value {
                Some(v) => std::env::set_var(name, v),
                None => std::env::remove_var(name),
            }
        }
    }
}
```

### Usage Example

```rust
// cli/src/native/cdp/chrome.rs:851-871
#[test]
fn test_find_playwright_chromium_nonexistent() {
    let guard = EnvGuard::new(&["PLAYWRIGHT_BROWSERS_PATH", "HOME", "USERPROFILE"]);
    guard.set("PLAYWRIGHT_BROWSERS_PATH", "/nonexistent/path");

    let temp_home = std::env::temp_dir().join(format!(
        "agent-browser-test-home-{}-{}",
        std::process::id(),
        std::time::SystemTime::now()
            .duration_since(std::time::UNIX_EPOCH)
            .unwrap()
            .as_nanos()
    ));
    std::fs::create_dir_all(&temp_home).expect("temp home should be created");
    let temp_home = temp_home.to_string_lossy().to_string();
    guard.set("HOME", &temp_home);
    guard.set("USERPROFILE", &temp_home);

    let result = find_playwright_chromium();
    assert!(result.is_none());
}
```

## Assertion Helpers

```rust
// cli/src/native/e2e_tests.rs:19-30
fn assert_success(resp: &Value) {
    assert_eq!(
        resp.get("success").and_then(|v| v.as_bool()),
        Some(true),
        "Expected success but got: {}",
        serde_json::to_string_pretty(resp).unwrap_or_default()
    );
}

fn get_data(resp: &Value) -> &Value {
    resp.get("data").expect("Missing 'data' in response")
}
```

## Test Assertions for Error Cases

```rust
// cli/src/native/cdp/types.rs:621-668
#[test]
fn test_dispatch_state_command_routes_state_list() {
    let cmd = serde_json::json!({ "action": "state_list" });
    let result = dispatch_state_command(&cmd);
    assert!(result.is_some());
    assert!(result.unwrap().is_ok());
}

#[test]
fn test_dispatch_state_show_missing_path() {
    let cmd = serde_json::json!({ "action": "state_show" });
    let result = dispatch_state_command(&cmd).unwrap();
    assert!(result.is_err());
    assert_eq!(result.unwrap_err(), "Missing 'path' parameter");
}
```

## Platform-Specific Tests

Use `#[cfg(target_os = "...")]` for platform-specific behavior:

```rust
// cli/src/native/cdp/chrome.rs:766-786
#[cfg(unix)]
fn spawn_noop_child() -> Child {
    Command::new("/bin/sh")
        .args(["-c", "exit 0"])
        .stdin(Stdio::null())
        .stdout(Stdio::null())
        .stderr(Stdio::null())
        .spawn()
        .unwrap()
}

#[cfg(windows)]
fn spawn_noop_child() -> Child {
    Command::new("cmd.exe")
        .args(["/C", "exit 0"])
        .stdin(Stdio::null())
        .stdout(Stdio::null())
        .stderr(Stdio::null())
        .spawn()
        .unwrap()
}
```
