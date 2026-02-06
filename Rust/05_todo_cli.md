# 🦀 Project 5: Todo CLI

## Overview
Command-line todo application with file persistence.

## Learning Objectives
- Structs with derive macros
- Serde for serialization
- Clap for CLI parsing
- File persistence

## Setup
```bash
cargo new todo-cli
cargo add clap --features derive
cargo add serde --features derive
cargo add serde_json
cargo add chrono --features serde
```

## Implementation

```rust
use chrono::{DateTime, Local};
use clap::{Parser, Subcommand};
use serde::{Deserialize, Serialize};
use std::fs;
use std::path::PathBuf;

#[derive(Debug, Serialize, Deserialize)]
struct Todo {
    id: u32,
    title: String,
    completed: bool,
    created_at: DateTime<Local>,
}

#[derive(Debug, Default, Serialize, Deserialize)]
struct TodoList {
    todos: Vec<Todo>,
    next_id: u32,
}

impl TodoList {
    fn load(path: &PathBuf) -> Self {
        fs::read_to_string(path)
            .ok()
            .and_then(|s| serde_json::from_str(&s).ok())
            .unwrap_or_default()
    }

    fn save(&self, path: &PathBuf) -> std::io::Result<()> {
        let json = serde_json::to_string_pretty(self)?;
        fs::write(path, json)
    }

    fn add(&mut self, title: String) -> &Todo {
        let todo = Todo {
            id: self.next_id,
            title,
            completed: false,
            created_at: Local::now(),
        };
        self.next_id += 1;
        self.todos.push(todo);
        self.todos.last().unwrap()
    }

    fn complete(&mut self, id: u32) -> Option<&Todo> {
        self.todos.iter_mut().find(|t| t.id == id).map(|t| {
            t.completed = true;
            &*t
        })
    }

    fn delete(&mut self, id: u32) -> bool {
        if let Some(pos) = self.todos.iter().position(|t| t.id == id) {
            self.todos.remove(pos);
            true
        } else {
            false
        }
    }

    fn list(&self, show_completed: bool) -> impl Iterator<Item = &Todo> {
        self.todos.iter().filter(move |t| show_completed || !t.completed)
    }
}

#[derive(Parser)]
#[command(name = "todo", about = "A simple todo CLI")]
struct Cli {
    #[command(subcommand)]
    command: Commands,
}

#[derive(Subcommand)]
enum Commands {
    Add { title: String },
    List { #[arg(short, long)] all: bool },
    Done { id: u32 },
    Delete { id: u32 },
}

fn main() {
    let cli = Cli::parse();
    let path = dirs::home_dir()
        .unwrap()
        .join(".todos.json");

    let mut list = TodoList::load(&path);

    match cli.command {
        Commands::Add { title } => {
            let todo = list.add(title);
            println!("✅ Added: #{} {}", todo.id, todo.title);
        }
        Commands::List { all } => {
            println!("📋 Todos:");
            for todo in list.list(all) {
                let status = if todo.completed { "✓" } else { " " };
                println!("  [{}] #{}: {}", status, todo.id, todo.title);
            }
        }
        Commands::Done { id } => {
            if list.complete(id).is_some() {
                println!("✅ Completed #{}", id);
            } else {
                println!("❌ Todo #{} not found", id);
            }
        }
        Commands::Delete { id } => {
            if list.delete(id) {
                println!("🗑️  Deleted #{}", id);
            } else {
                println!("❌ Todo #{} not found", id);
            }
        }
    }

    list.save(&path).expect("Failed to save");
}
```

## Key Concepts
- **Derive macros**: `#[derive(Debug, Serialize, Deserialize)]`
- **Clap**: Declarative CLI parsing
- **Serde**: JSON serialization
- **Option combinators**: `and_then`, `map`, `unwrap_or_default`
