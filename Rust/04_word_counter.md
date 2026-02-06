# 🦀 Project 4: Word Counter

## Overview
Count words, lines, and characters in text files.

## Learning Objectives
- File I/O with `std::fs`
- Strings vs &str
- HashMaps for frequency
- Command-line arguments

## Implementation

```rust
use std::collections::HashMap;
use std::env;
use std::fs;
use std::io::{self, BufRead};

#[derive(Default)]
struct Stats {
    lines: usize,
    words: usize,
    chars: usize,
    bytes: usize,
    word_freq: HashMap<String, usize>,
}

impl Stats {
    fn process_line(&mut self, line: &str) {
        self.lines += 1;
        self.chars += line.chars().count();
        self.bytes += line.len();

        for word in line.split_whitespace() {
            self.words += 1;
            let word_lower = word.to_lowercase()
                .chars()
                .filter(|c| c.is_alphanumeric())
                .collect::<String>();
            
            if !word_lower.is_empty() {
                *self.word_freq.entry(word_lower).or_insert(0) += 1;
            }
        }
    }

    fn top_words(&self, n: usize) -> Vec<(&String, &usize)> {
        let mut words: Vec<_> = self.word_freq.iter().collect();
        words.sort_by(|a, b| b.1.cmp(a.1));
        words.into_iter().take(n).collect()
    }
}

fn count_file(path: &str) -> io::Result<Stats> {
    let content = fs::read_to_string(path)?;
    let mut stats = Stats::default();
    
    for line in content.lines() {
        stats.process_line(line);
    }
    
    Ok(stats)
}

fn count_stdin() -> io::Result<Stats> {
    let stdin = io::stdin();
    let mut stats = Stats::default();
    
    for line in stdin.lock().lines() {
        stats.process_line(&line?);
    }
    
    Ok(stats)
}

fn main() -> io::Result<()> {
    let args: Vec<String> = env::args().collect();
    
    let stats = if args.len() > 1 {
        count_file(&args[1])?
    } else {
        println!("Reading from stdin (Ctrl+D to end):");
        count_stdin()?
    };

    println!("\n📊 Statistics:");
    println!("  Lines: {}", stats.lines);
    println!("  Words: {}", stats.words);
    println!("  Characters: {}", stats.chars);
    println!("  Bytes: {}", stats.bytes);
    
    println!("\n📈 Top 10 words:");
    for (word, count) in stats.top_words(10) {
        println!("  {:15} {}", word, count);
    }

    Ok(())
}
```

## Key Concepts
- **`std::fs::read_to_string`**: Read entire file
- **`HashMap::entry`**: Insert or update pattern
- **`?` operator**: Error propagation
- **Iterators**: `lines()`, `split_whitespace()`

