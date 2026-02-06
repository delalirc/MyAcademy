# 🦀 Project 11: Web Server

## Overview
Build an async HTTP server with Tokio and Hyper.

## Learning Objectives
- Tokio async runtime
- Hyper for HTTP
- Routing
- Middleware pattern

## Setup
```bash
cargo add tokio --features full
cargo add hyper --features full
cargo add hyper-util --features full
cargo add http-body-util
cargo add serde --features derive
cargo add serde_json
```

## Implementation

```rust
use hyper::{body::Incoming, server::conn::http1, service::service_fn, Method, Request, Response, StatusCode};
use hyper_util::rt::TokioIo;
use http_body_util::{BodyExt, Full};
use bytes::Bytes;
use std::{collections::HashMap, convert::Infallible, net::SocketAddr, sync::Arc};
use tokio::{net::TcpListener, sync::RwLock};

type BoxBody = http_body_util::combinators::BoxBody<Bytes, Infallible>;
type AppState = Arc<RwLock<HashMap<String, String>>>;

fn full_body(s: impl Into<Bytes>) -> BoxBody {
    Full::new(s.into()).map_err(|_| unreachable!()).boxed()
}

fn json_response<T: serde::Serialize>(data: T) -> Response<BoxBody> {
    let body = serde_json::to_string(&data).unwrap();
    Response::builder()
        .header("Content-Type", "application/json")
        .body(full_body(body))
        .unwrap()
}

fn not_found() -> Response<BoxBody> {
    Response::builder()
        .status(StatusCode::NOT_FOUND)
        .body(full_body(r#"{"error": "Not found"}"#))
        .unwrap()
}

async fn router(req: Request<Incoming>, state: AppState) -> Result<Response<BoxBody>, Infallible> {
    let path = req.uri().path().to_string();
    let method = req.method().clone();

    let response = match (method, path.as_str()) {
        (Method::GET, "/") => {
            json_response(serde_json::json!({"message": "Hello, World!"}))
        }
        
        (Method::GET, "/items") => {
            let store = state.read().await;
            let items: Vec<_> = store.iter().collect();
            json_response(items)
        }
        
        (Method::POST, "/items") => {
            let body = req.collect().await.unwrap().to_bytes();
            let item: HashMap<String, String> = serde_json::from_slice(&body).unwrap_or_default();
            
            if let (Some(key), Some(value)) = (item.get("key"), item.get("value")) {
                let mut store = state.write().await;
                store.insert(key.clone(), value.clone());
                json_response(serde_json::json!({"status": "created", "key": key}))
            } else {
                Response::builder()
                    .status(StatusCode::BAD_REQUEST)
                    .body(full_body(r#"{"error": "Missing key or value"}"#))
                    .unwrap()
            }
        }
        
        (Method::GET, path) if path.starts_with("/items/") => {
            let key = &path[7..];
            let store = state.read().await;
            if let Some(value) = store.get(key) {
                json_response(serde_json::json!({"key": key, "value": value}))
            } else {
                not_found()
            }
        }
        
        (Method::DELETE, path) if path.starts_with("/items/") => {
            let key = &path[7..];
            let mut store = state.write().await;
            if store.remove(key).is_some() {
                json_response(serde_json::json!({"status": "deleted"}))
            } else {
                not_found()
            }
        }
        
        _ => not_found(),
    };

    Ok(response)
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let addr = SocketAddr::from(([127, 0, 0, 1], 3000));
    let listener = TcpListener::bind(addr).await?;
    
    let state: AppState = Arc::new(RwLock::new(HashMap::new()));
    
    println!("🚀 Server running on http://{}", addr);

    loop {
        let (stream, _) = listener.accept().await?;
        let io = TokioIo::new(stream);
        let state = state.clone();

        tokio::spawn(async move {
            let service = service_fn(move |req| {
                let state = state.clone();
                router(req, state)
            });
            
            if let Err(e) = http1::Builder::new().serve_connection(io, service).await {
                eprintln!("Error: {}", e);
            }
        });
    }
}
```

## Key Concepts
- **Async I/O**: `TcpListener::bind().await`
- **Shared state**: `Arc<RwLock<T>>`
- **Service pattern**: `service_fn` for handlers
- **Pattern matching**: Route by method and path
