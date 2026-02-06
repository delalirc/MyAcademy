# 🦀 Project 1: Guessing Game

## Overview
Classic number guessing game introducing Rust basics.

## Learning Objectives
- Variables and mutability
- Basic I/O with `std::io`
- `match` expressions
- `Result` error handling
- Random numbers with `rand` crate

## Requirements
1. Generate random number 1-100
2. Accept user guesses
3. Provide hints (too high/low)
4. Count attempts
5. Handle invalid input

## Implementation

```rust
use rand::Rng;
use std::cmp::Ordering;
use std::io::{self, Write};

fn main() {
    println!("🎮 Guess the Number!");
    println!("I'm thinking of a number between 1 and 100.\n");

    let secret = rand::thread_rng().gen_range(1..=100);
    let mut attempts = 0;

    loop {
        print!("Enter your guess: ");
        io::stdout().flush().unwrap();

        let mut input = String::new();
        io::stdin().read_line(&mut input).expect("Failed to read");

        let guess: u32 = match input.trim().parse() {
            Ok(num) => num,
            Err(_) => {
                println!("Please enter a valid number!");
                continue;
            }
        };

        attempts += 1;

        match guess.cmp(&secret) {
            Ordering::Less => println!("📉 Too low!"),
            Ordering::Greater => println!("📈 Too high!"),
            Ordering::Equal => {
                println!("🎉 Correct! You got it in {} attempts!", attempts);
                break;
            }
        }
    }
}
```

## Setup
```bash
cargo new guessing_game
cd guessing_game
cargo add rand
```

## Key Concepts
- **`let mut`**: Mutable variables
- **`match`**: Pattern matching on Result/Ordering
- **`loop`**: Infinite loop with `break`
- **Error handling**: `Result<T, E>` with `match`
