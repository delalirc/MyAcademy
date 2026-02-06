# 🦀 Project 8: HTTP Client

## Overview
Async HTTP client using reqwest and tokio.

## Learning Objectives
- Async/await basics
- Tokio runtime
- Reqwest for HTTP
- Error handling with anyhow

## Setup
```bash
cargo add tokio --features full
cargo add reqwest --features json
cargo add serde --features derive
cargo add anyhow
```

## Implementation

```rust
use anyhow::{Context, Result};
use reqwest::{Client, Response};
use serde::{de::DeserializeOwned, Deserialize, Serialize};
use std::time::Duration;

pub struct HttpClient {
    client: Client,
    base_url: String,
}

impl HttpClient {
    pub fn new(base_url: &str) -> Result<Self> {
        let client = Client::builder()
            .timeout(Duration::from_secs(30))
            .build()?;
        
        Ok(Self {
            client,
            base_url: base_url.to_string(),
        })
    }

    pub async fn get<T: DeserializeOwned>(&self, path: &str) -> Result<T> {
        let url = format!("{}{}", self.base_url, path);
        let response = self.client
            .get(&url)
            .send()
            .await
            .context("Failed to send request")?;
        
        Self::handle_response(response).await
    }

    pub async fn post<T, R>(&self, path: &str, body: &T) -> Result<R>
    where
        T: Serialize,
        R: DeserializeOwned,
    {
        let url = format!("{}{}", self.base_url, path);
        let response = self.client
            .post(&url)
            .json(body)
            .send()
            .await
            .context("Failed to send request")?;
        
        Self::handle_response(response).await
    }

    async fn handle_response<T: DeserializeOwned>(response: Response) -> Result<T> {
        let status = response.status();
        
        if !status.is_success() {
            let text = response.text().await.unwrap_or_default();
            anyhow::bail!("HTTP {}: {}", status, text);
        }
        
        response
            .json()
            .await
            .context("Failed to parse response")
    }
}

// Example: JSONPlaceholder API
#[derive(Debug, Deserialize)]
struct Post {
    id: u32,
    title: String,
    body: String,
    #[serde(rename = "userId")]
    user_id: u32,
}

#[derive(Debug, Serialize)]
struct NewPost {
    title: String,
    body: String,
    #[serde(rename = "userId")]
    user_id: u32,
}

#[tokio::main]
async fn main() -> Result<()> {
    let client = HttpClient::new("https://jsonplaceholder.typicode.com")?;

    // GET request
    let posts: Vec<Post> = client.get("/posts?_limit=5").await?;
    println!("📬 Fetched {} posts:", posts.len());
    for post in &posts {
        println!("  #{}: {}", post.id, post.title);
    }

    // POST request
    let new_post = NewPost {
        title: "My New Post".to_string(),
        body: "This is the body".to_string(),
        user_id: 1,
    };
    
    let created: Post = client.post("/posts", &new_post).await?;
    println!("\n✅ Created post #{}: {}", created.id, created.title);

    Ok(())
}
```

## Key Concepts
- **async/await**: Non-blocking I/O
- **Tokio runtime**: `#[tokio::main]`
- **Generic deserialization**: `DeserializeOwned`
- **Error context**: `anyhow::Context`
