# 🦀 Project 6: Minigrep

## Overview
Build a simplified grep clone with pattern matching.

## Learning Objectives
- Error handling with custom types
- Lifetimes
- Environment variables
- Testing

## Implementation

```rust
use std::env;
use std::error::Error;
use std::fs;

pub struct Config {
    pub query: String,
    pub filename: String,
    pub case_insensitive: bool,
}

impl Config {
    pub fn new(mut args: impl Iterator<Item = String>) -> Result<Config, &'static str> {
        args.next(); // Skip program name

        let query = args.next().ok_or("Missing query argument")?;
        let filename = args.next().ok_or("Missing filename argument")?;
        let case_insensitive = env::var("CASE_INSENSITIVE").is_ok();

        Ok(Config { query, filename, case_insensitive })
    }
}

pub fn run(config: Config) -> Result<(), Box<dyn Error>> {
    let contents = fs::read_to_string(&config.filename)?;

    let results = if config.case_insensitive {
        search_case_insensitive(&config.query, &contents)
    } else {
        search(&config.query, &contents)
    };

    for (line_num, line) in results {
        println!("{}: {}", line_num, line);
    }

    Ok(())
}

pub fn search<'a>(query: &str, contents: &'a str) -> Vec<(usize, &'a str)> {
    contents
        .lines()
        .enumerate()
        .filter(|(_, line)| line.contains(query))
        .map(|(i, line)| (i + 1, line))
        .collect()
}

pub fn search_case_insensitive<'a>(query: &str, contents: &'a str) -> Vec<(usize, &'a str)> {
    let query = query.to_lowercase();
    contents
        .lines()
        .enumerate()
        .filter(|(_, line)| line.to_lowercase().contains(&query))
        .map(|(i, line)| (i + 1, line))
        .collect()
}

fn main() {
    let config = Config::new(env::args()).unwrap_or_else(|err| {
        eprintln!("Error: {}", err);
        eprintln!("Usage: minigrep <query> <filename>");
        std::process::exit(1);
    });

    if let Err(e) = run(config) {
        eprintln!("Application error: {}", e);
        std::process::exit(1);
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn case_sensitive() {
        let query = "duct";
        let contents = "Rust:\nsafe, fast, productive.\nPick three.";
        
        assert_eq!(
            vec![(2, "safe, fast, productive.")],
            search(query, contents)
        );
    }

    #[test]
    fn case_insensitive() {
        let query = "rUsT";
        let contents = "Rust:\nsafe, fast, productive.\nTrust me.";
        
        assert_eq!(
            vec![(1, "Rust:"), (3, "Trust me.")],
            search_case_insensitive(query, contents)
        );
    }
}
```

## Key Concepts
- **Lifetimes**: `'a` ties output to input
- **`Box<dyn Error>`**: Trait objects for any error type
- **Iterator adapters**: `filter`, `map`, `enumerate`
- **Testing**: `#[cfg(test)]` module
