# 🦀 Project 9: Simple Shell

## Overview
Build a basic Unix shell with pipes and process management.

## Learning Objectives
- Process spawning with `std::process`
- Pipe handling
- Signal handling
- Environment variables

## Implementation

```rust
use std::env;
use std::io::{self, Write};
use std::path::Path;
use std::process::{Command, Stdio};

fn main() {
    loop {
        print_prompt();
        
        let mut input = String::new();
        if io::stdin().read_line(&mut input).is_err() {
            break;
        }
        
        let input = input.trim();
        if input.is_empty() {
            continue;
        }

        // Handle built-in commands
        if handle_builtin(input) {
            continue;
        }

        // Handle pipes
        if input.contains('|') {
            execute_pipeline(input);
        } else {
            execute_command(input);
        }
    }
}

fn print_prompt() {
    let cwd = env::current_dir()
        .map(|p| p.display().to_string())
        .unwrap_or_else(|_| "?".to_string());
    
    print!("\x1b[32m{}\x1b[0m $ ", cwd);
    io::stdout().flush().unwrap();
}

fn handle_builtin(input: &str) -> bool {
    let parts: Vec<&str> = input.split_whitespace().collect();
    if parts.is_empty() {
        return true;
    }

    match parts[0] {
        "exit" | "quit" => {
            println!("Goodbye!");
            std::process::exit(0);
        }
        "cd" => {
            let path = parts.get(1).map(|s| *s).unwrap_or("~");
            let path = if path == "~" {
                env::var("HOME").unwrap_or_else(|_| ".".to_string())
            } else {
                path.to_string()
            };
            
            if let Err(e) = env::set_current_dir(&path) {
                eprintln!("cd: {}: {}", path, e);
            }
            true
        }
        "pwd" => {
            if let Ok(cwd) = env::current_dir() {
                println!("{}", cwd.display());
            }
            true
        }
        "export" => {
            if let Some(assignment) = parts.get(1) {
                if let Some((key, value)) = assignment.split_once('=') {
                    env::set_var(key, value);
                }
            }
            true
        }
        _ => false,
    }
}

fn execute_command(input: &str) {
    let parts: Vec<&str> = input.split_whitespace().collect();
    if parts.is_empty() {
        return;
    }

    let (program, args) = (parts[0], &parts[1..]);

    match Command::new(program).args(args).status() {
        Ok(status) => {
            if !status.success() {
                if let Some(code) = status.code() {
                    eprintln!("Process exited with code {}", code);
                }
            }
        }
        Err(e) => {
            eprintln!("{}: {}", program, e);
        }
    }
}

fn execute_pipeline(input: &str) {
    let commands: Vec<&str> = input.split('|').map(str::trim).collect();
    
    if commands.len() < 2 {
        execute_command(input);
        return;
    }

    let mut previous_stdout: Option<std::process::ChildStdout> = None;

    for (i, cmd) in commands.iter().enumerate() {
        let parts: Vec<&str> = cmd.split_whitespace().collect();
        if parts.is_empty() {
            continue;
        }

        let (program, args) = (parts[0], &parts[1..]);
        let is_last = i == commands.len() - 1;

        let stdin = previous_stdout
            .take()
            .map(Stdio::from)
            .unwrap_or(Stdio::inherit());

        let stdout = if is_last {
            Stdio::inherit()
        } else {
            Stdio::piped()
        };

        match Command::new(program)
            .args(args)
            .stdin(stdin)
            .stdout(stdout)
            .spawn()
        {
            Ok(mut child) => {
                previous_stdout = child.stdout.take();
                
                if is_last {
                    let _ = child.wait();
                }
            }
            Err(e) => {
                eprintln!("{}: {}", program, e);
                break;
            }
        }
    }
}
```

## Key Concepts
- **`std::process::Command`**: Spawn child processes
- **Pipes**: `Stdio::piped()` for inter-process communication
- **Environment**: `env::set_var`, `env::current_dir`
- **Built-in commands**: cd, pwd, export
