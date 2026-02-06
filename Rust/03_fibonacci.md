# 🦀 Project 3: Fibonacci Generator

## Overview
Generate Fibonacci numbers with iterative and recursive approaches.

## Learning Objectives
- Loops and recursion
- References and borrowing
- Iterators
- Memoization with HashMap

## Implementation

```rust
use std::collections::HashMap;

// Iterative version
fn fib_iterative(n: u64) -> u64 {
    if n <= 1 {
        return n;
    }
    
    let (mut a, mut b) = (0u64, 1u64);
    for _ in 2..=n {
        let temp = a + b;
        a = b;
        b = temp;
    }
    b
}

// Recursive with memoization
struct FibMemo {
    cache: HashMap<u64, u64>,
}

impl FibMemo {
    fn new() -> Self {
        Self { cache: HashMap::new() }
    }

    fn calculate(&mut self, n: u64) -> u64 {
        if n <= 1 {
            return n;
        }

        if let Some(&cached) = self.cache.get(&n) {
            return cached;
        }

        let result = self.calculate(n - 1) + self.calculate(n - 2);
        self.cache.insert(n, result);
        result
    }
}

// Iterator version
struct Fibonacci {
    curr: u64,
    next: u64,
}

impl Fibonacci {
    fn new() -> Self {
        Self { curr: 0, next: 1 }
    }
}

impl Iterator for Fibonacci {
    type Item = u64;

    fn next(&mut self) -> Option<Self::Item> {
        let current = self.curr;
        self.curr = self.next;
        self.next = current.checked_add(self.curr)?;
        Some(current)
    }
}

fn main() {
    println!("Iterative: fib(10) = {}", fib_iterative(10));

    let mut memo = FibMemo::new();
    println!("Memoized: fib(10) = {}", memo.calculate(10));

    println!("\nFirst 15 Fibonacci numbers:");
    for (i, fib) in Fibonacci::new().take(15).enumerate() {
        println!("  fib({}) = {}", i, fib);
    }
}
```

## Key Concepts
- **`Iterator` trait**: Implement custom iterators
- **HashMap**: Cache for memoization
- **`checked_add`**: Overflow-safe arithmetic
- **Tuple destructuring**: `let (a, b) = ...`
