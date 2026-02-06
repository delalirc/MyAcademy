# 🦀 Project 12: Redis Clone

## Overview
Build a Redis-compatible server with RESP protocol.

## Learning Objectives
- TCP networking
- Protocol parsing
- Concurrent data structures
- Command pattern

## Implementation

```rust
use std::{collections::HashMap, sync::Arc, time::{Duration, Instant}};
use tokio::{io::{AsyncReadExt, AsyncWriteExt}, net::{TcpListener, TcpStream}, sync::RwLock};

#[derive(Clone)]
struct Entry {
    value: String,
    expires_at: Option<Instant>,
}

type Store = Arc<RwLock<HashMap<String, Entry>>>;

#[derive(Debug)]
enum RespValue {
    SimpleString(String),
    Error(String),
    Integer(i64),
    BulkString(Option<String>),
    Array(Vec<RespValue>),
}

impl RespValue {
    fn serialize(&self) -> String {
        match self {
            RespValue::SimpleString(s) => format!("+{}\r\n", s),
            RespValue::Error(s) => format!("-{}\r\n", s),
            RespValue::Integer(n) => format!(":{}\r\n", n),
            RespValue::BulkString(None) => "$-1\r\n".to_string(),
            RespValue::BulkString(Some(s)) => format!("${}\r\n{}\r\n", s.len(), s),
            RespValue::Array(arr) => {
                let mut result = format!("*{}\r\n", arr.len());
                for item in arr {
                    result.push_str(&item.serialize());
                }
                result
            }
        }
    }
}

fn parse_resp(input: &str) -> Option<(RespValue, &str)> {
    let mut chars = input.chars().peekable();
    let first = chars.next()?;
    let rest = &input[1..];
    
    match first {
        '+' => {
            let end = rest.find("\r\n")?;
            Some((RespValue::SimpleString(rest[..end].to_string()), &rest[end + 2..]))
        }
        '-' => {
            let end = rest.find("\r\n")?;
            Some((RespValue::Error(rest[..end].to_string()), &rest[end + 2..]))
        }
        ':' => {
            let end = rest.find("\r\n")?;
            let n = rest[..end].parse().ok()?;
            Some((RespValue::Integer(n), &rest[end + 2..]))
        }
        '$' => {
            let end = rest.find("\r\n")?;
            let len: i32 = rest[..end].parse().ok()?;
            if len < 0 {
                return Some((RespValue::BulkString(None), &rest[end + 2..]));
            }
            let data_start = end + 2;
            let data_end = data_start + len as usize;
            let data = rest[data_start..data_end].to_string();
            Some((RespValue::BulkString(Some(data)), &rest[data_end + 2..]))
        }
        '*' => {
            let end = rest.find("\r\n")?;
            let count: usize = rest[..end].parse().ok()?;
            let mut remaining = &rest[end + 2..];
            let mut items = Vec::new();
            
            for _ in 0..count {
                let (item, rest) = parse_resp(remaining)?;
                items.push(item);
                remaining = rest;
            }
            
            Some((RespValue::Array(items), remaining))
        }
        _ => None,
    }
}

async fn handle_command(cmd: Vec<String>, store: Store) -> RespValue {
    let cmd_name = cmd.get(0).map(|s| s.to_uppercase()).unwrap_or_default();
    
    match cmd_name.as_str() {
        "PING" => RespValue::SimpleString("PONG".to_string()),
        
        "GET" => {
            let key = cmd.get(1).map(|s| s.as_str()).unwrap_or("");
            let store = store.read().await;
            
            match store.get(key) {
                Some(entry) => {
                    if entry.expires_at.map(|t| Instant::now() > t).unwrap_or(false) {
                        RespValue::BulkString(None)
                    } else {
                        RespValue::BulkString(Some(entry.value.clone()))
                    }
                }
                None => RespValue::BulkString(None),
            }
        }
        
        "SET" => {
            let key = cmd.get(1).cloned().unwrap_or_default();
            let value = cmd.get(2).cloned().unwrap_or_default();
            
            let expires_at = if cmd.get(3).map(|s| s.to_uppercase()) == Some("PX".to_string()) {
                cmd.get(4).and_then(|s| s.parse::<u64>().ok())
                    .map(|ms| Instant::now() + Duration::from_millis(ms))
            } else {
                None
            };
            
            let mut store = store.write().await;
            store.insert(key, Entry { value, expires_at });
            
            RespValue::SimpleString("OK".to_string())
        }
        
        "DEL" => {
            let key = cmd.get(1).map(|s| s.as_str()).unwrap_or("");
            let mut store = store.write().await;
            let deleted = store.remove(key).is_some();
            RespValue::Integer(if deleted { 1 } else { 0 })
        }
        
        "EXISTS" => {
            let key = cmd.get(1).map(|s| s.as_str()).unwrap_or("");
            let store = store.read().await;
            RespValue::Integer(if store.contains_key(key) { 1 } else { 0 })
        }
        
        _ => RespValue::Error(format!("ERR unknown command '{}'", cmd_name)),
    }
}

async fn handle_connection(mut socket: TcpStream, store: Store) {
    let mut buffer = vec![0u8; 1024];
    
    loop {
        let n = match socket.read(&mut buffer).await {
            Ok(0) => return,
            Ok(n) => n,
            Err(_) => return,
        };
        
        let input = String::from_utf8_lossy(&buffer[..n]);
        
        if let Some((RespValue::Array(items), _)) = parse_resp(&input) {
            let cmd: Vec<String> = items.into_iter().filter_map(|v| {
                if let RespValue::BulkString(Some(s)) = v { Some(s) } else { None }
            }).collect();
            
            let response = handle_command(cmd, store.clone()).await;
            let _ = socket.write_all(response.serialize().as_bytes()).await;
        }
    }
}

#[tokio::main]
async fn main() -> std::io::Result<()> {
    let listener = TcpListener::bind("127.0.0.1:6379").await?;
    let store: Store = Arc::new(RwLock::new(HashMap::new()));
    
    println!("🔴 Redis clone listening on :6379");
    
    loop {
        let (socket, _) = listener.accept().await?;
        let store = store.clone();
        tokio::spawn(handle_connection(socket, store));
    }
}
```

## Key Concepts
- **RESP protocol**: Redis serialization
- **Async TCP**: Tokio networking
- **Expiration**: TTL with `Instant`
- **Shared state**: `Arc<RwLock<HashMap>>`
