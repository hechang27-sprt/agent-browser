# Async Patterns

> Tokio async runtime usage in the daemon

## Main Daemon Entry Point

```rust
// cli/src/native/daemon.rs:19-91
pub async fn run_daemon(session: &str) {
    let socket_dir = get_daemon_socket_dir();
    if !socket_dir.exists() {
        let _ = fs::create_dir_all(&socket_dir);
    }

    let pid_path = socket_dir.join(format!("{}.pid", session));
    let _ = fs::write(&pid_path, process::id().to_string());

    let socket_path = socket_dir.join(format!("{}.sock", session));

    // Stream server initialization
    let stream_server_instance = if let Ok(port_str) = env::var("AGENT_BROWSER_STREAM_PORT") {
        if let Ok(port) = port_str.parse::<u16>() {
            if port > 0 {
                match StreamServer::start_without_client(port, session.to_string()).await {
                    Ok((stream_server, client_slot)) => {
                        stream_client = Some(client_slot.clone());
                        Some(Arc::new(stream_server))
                    }
                    // ...
                }
            }
        }
    };

    // Idle timeout (auto-shutdown)
    let idle_timeout_ms = env::var("AGENT_BROWSER_IDLE_TIMEOUT_MS")
        .ok()
        .and_then(|s| s.parse::<u64>().ok())
        .filter(|&ms| ms > 0);

    let result = run_socket_server(/* ... */).await;

    // Cleanup
    let _ = fs::remove_file(&socket_path);
    let _ = fs::remove_file(&pid_path);
}
```

## tokio::select! Loop

```rust
// cli/src/native/daemon.rs:119-167
loop {
    let sleep_future = idle_timeout_ms.map(|ms| tokio::time::sleep(Duration::from_millis(ms)));
    let mut sleep_pin = sleep_future.map(Box::pin);

    tokio::select! {
        accept_result = listener.accept() => {
            match accept_result {
                Ok((stream, _)) => {
                    let state = state.clone();
                    let reset_tx = reset_tx.clone();
                    tokio::spawn(async move {
                        handle_connection(stream, state, reset_tx).await;
                    });
                }
                // ...
            }
        }
        _ = sigchld.recv() => {
            // Reap zombie children
            reap_children();
        }
        _ = async { /* sleep future */ }, if idle_timeout_ms.is_some() => {
            // Auto-shutdown on idle
            let mut s = state.lock().await;
            if let Some(ref mut mgr) = s.browser {
                let _ = mgr.close().await;
            }
            break;
        }
        _ = shutdown_signal() => {
            // Graceful shutdown on SIGINT/SIGTERM
            break;
        }
    }
}
```

## spawn_blocking for Sync Operations

Chrome launch is CPU-bound, so it runs in `spawn_blocking`:

```rust
// Note: Chrome launch itself is sync but is called from async context
// The actual spawn_blocking is implicit via the blocking ChromeProcess::wait_or_kill
```

For file I/O that should not block the async executor, `tokio::fs` is used in async contexts, or `spawn_blocking` for sync I/O.

## Connection Handling

```rust
// cli/src/native/daemon.rs:260-324
async fn handle_connection<S>(
    stream: S,
    state: std::sync::Arc<tokio::sync::Mutex<DaemonState>>,
    idle_reset_tx: Option<Arc<mpsc::Sender<()>>>,
) where
    S: tokio::io::AsyncRead + tokio::io::AsyncWrite + Unpin,
{
    let (reader, mut writer) = tokio::io::split(stream);
    let mut buf_reader = BufReader::new(reader);

    loop {
        line.clear();
        match buf_reader.read_line(&mut line).await {
            Ok(0) => break,  // EOF
            Ok(_) => {
                let trimmed = line.trim();
                if trimmed.is_empty() { continue; }
                if looks_like_http(trimmed) { break; }

                let cmd: Value = match serde_json::from_str(trimmed) {
                    Ok(v) => v,
                    Err(e) => {
                        // Send error response
                        let err = serde_json::json!({ "success": false, "error": format!("Invalid JSON: {}", e) });
                        // ...
                        continue;
                    }
                };

                // Reset idle timer
                if let Some(ref tx) = idle_reset_tx {
                    let _ = tx.try_send(());
                }

                let is_close = cmd.get("action").and_then(|v| v.as_str()) == Some("close");

                let response = {
                    let mut s = state.lock().await;
                    execute_command(&cmd, &mut s).await
                };

                // Send response
                let mut resp = serde_json::to_string(&response).unwrap_or_default();
                resp.push('\n');
                if writer.write_all(resp.as_bytes()).await.is_err() {
                    break;
                }

                if is_close { process::exit(0); }
            }
            Err(_) => break,
        }
    }
}
```

## Graceful Shutdown

```rust
// cli/src/native/daemon.rs:333-376
async fn shutdown_signal() {
    #[cfg(unix)]
    {
        let mut sigint = signal::unix::signal(signal::unix::SignalKind::interrupt()).unwrap();
        let mut sigterm = signal::unix::signal(signal::unix::SignalKind::terminate()).unwrap();
        let mut sighup = signal::unix::signal(signal::unix::SignalKind::hangup()).unwrap();

        tokio::select! {
            _ = sigint.recv() => {}
            _ = sigterm.recv() => {}
            _ = sighup.recv() => {}
        }
    }
}
```

## Mutex Usage

`DaemonState` uses both sync and async mutexes appropriately:

```rust
// cli/src/native/daemon.rs:106-108
let state: std::sync::Arc<tokio::sync::Mutex<DaemonState>> = std::sync::Arc::new(
    tokio::sync::Mutex::new(DaemonState::new_with_stream(stream_client, stream_server)),
);
```

The `tokio::sync::Mutex` allows holding across `.await` points, while `std::sync::Mutex` would deadlock.
