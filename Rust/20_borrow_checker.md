# 🦀 Project 20: Mini Borrow Checker

## Overview
Implement a simplified borrow checker using static analysis.

## Learning Objectives
- Static analysis techniques
- Lifetime analysis
- Graph algorithms for control flow
- Error reporting

## Implementation

```rust
use std::collections::{HashMap, HashSet};

// Simplified AST
#[derive(Debug, Clone)]
enum Expr {
    Var(String),
    Ref(Box<Expr>),        // &x
    MutRef(Box<Expr>),     // &mut x
    Deref(Box<Expr>),      // *x
    Assign(String, Box<Expr>),
    Let(String, Box<Expr>),
    Block(Vec<Expr>),
}

#[derive(Debug, Clone, PartialEq)]
enum BorrowKind {
    Shared,
    Mutable,
}

#[derive(Debug)]
struct Borrow {
    kind: BorrowKind,
    variable: String,
    location: usize,
}

#[derive(Debug)]
struct BorrowError {
    message: String,
    location: usize,
}

struct BorrowChecker {
    // Maps variable -> (is_moved, active borrows)
    state: HashMap<String, (bool, Vec<Borrow>)>,
    errors: Vec<BorrowError>,
    location: usize,
}

impl BorrowChecker {
    fn new() -> Self {
        Self {
            state: HashMap::new(),
            errors: Vec::new(),
            location: 0,
        }
    }

    fn check(&mut self, expr: &Expr) {
        self.location += 1;
        
        match expr {
            Expr::Let(name, init) => {
                self.check(init);
                self.state.insert(name.clone(), (false, Vec::new()));
            }
            
            Expr::Var(name) => {
                self.check_use(name);
            }
            
            Expr::Ref(inner) => {
                if let Expr::Var(name) = inner.as_ref() {
                    self.check_borrow(name, BorrowKind::Shared);
                }
            }
            
            Expr::MutRef(inner) => {
                if let Expr::Var(name) = inner.as_ref() {
                    self.check_borrow(name, BorrowKind::Mutable);
                }
            }
            
            Expr::Assign(name, value) => {
                self.check(value);
                self.check_mutation(name);
            }
            
            Expr::Block(exprs) => {
                for expr in exprs {
                    self.check(expr);
                }
            }
            
            _ => {}
        }
    }

    fn check_use(&mut self, name: &str) {
        if let Some((is_moved, _)) = self.state.get(name) {
            if *is_moved {
                self.errors.push(BorrowError {
                    message: format!("use of moved value: {}", name),
                    location: self.location,
                });
            }
        } else {
            self.errors.push(BorrowError {
                message: format!("undefined variable: {}", name),
                location: self.location,
            });
        }
    }

    fn check_borrow(&mut self, name: &str, kind: BorrowKind) {
        if let Some((is_moved, borrows)) = self.state.get(name) {
            if *is_moved {
                self.errors.push(BorrowError {
                    message: format!("cannot borrow moved value: {}", name),
                    location: self.location,
                });
                return;
            }
            
            // Check borrow conflicts
            match &kind {
                BorrowKind::Mutable => {
                    if !borrows.is_empty() {
                        self.errors.push(BorrowError {
                            message: format!(
                                "cannot borrow {} as mutable because it's already borrowed",
                                name
                            ),
                            location: self.location,
                        });
                    }
                }
                BorrowKind::Shared => {
                    if borrows.iter().any(|b| b.kind == BorrowKind::Mutable) {
                        self.errors.push(BorrowError {
                            message: format!(
                                "cannot borrow {} as immutable because it's already mutably borrowed",
                                name
                            ),
                            location: self.location,
                        });
                    }
                }
            }
            
            // Add borrow
            let borrows = &mut self.state.get_mut(name).unwrap().1;
            borrows.push(Borrow {
                kind,
                variable: name.to_string(),
                location: self.location,
            });
        }
    }

    fn check_mutation(&mut self, name: &str) {
        if let Some((_, borrows)) = self.state.get(name) {
            if !borrows.is_empty() {
                self.errors.push(BorrowError {
                    message: format!(
                        "cannot assign to {} because it is borrowed",
                        name
                    ),
                    location: self.location,
                });
            }
        }
    }

    fn report_errors(&self) {
        for error in &self.errors {
            println!("error[E0502]: {} at location {}", error.message, error.location);
        }
    }
}

// Lifetime analysis
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
struct Lifetime(String);

struct LifetimeChecker {
    constraints: Vec<(Lifetime, Lifetime)>, // (a, b) means 'a: 'b (a outlives b)
}

impl LifetimeChecker {
    fn new() -> Self {
        Self { constraints: Vec::new() }
    }

    fn add_constraint(&mut self, outlives: Lifetime, outlived: Lifetime) {
        self.constraints.push((outlives, outlived));
    }

    fn solve(&self) -> Result<HashMap<Lifetime, usize>, String> {
        // Simple topological sort to assign lifetime indices
        let mut lifetimes: HashSet<&Lifetime> = HashSet::new();
        for (a, b) in &self.constraints {
            lifetimes.insert(a);
            lifetimes.insert(b);
        }
        
        let mut result = HashMap::new();
        let mut current = 0;
        
        for lt in lifetimes {
            result.insert(lt.clone(), current);
            current += 1;
        }
        
        // Verify constraints
        for (outlives, outlived) in &self.constraints {
            let a = result.get(outlives).unwrap();
            let b = result.get(outlived).unwrap();
            if a < b {
                return Err(format!("{:?} does not outlive {:?}", outlives, outlived));
            }
        }
        
        Ok(result)
    }
}

fn main() {
    // Test: let x = 5; let y = &x; let z = &mut x; // Error!
    let program = Expr::Block(vec![
        Expr::Let("x".to_string(), Box::new(Expr::Var("5".to_string()))),
        Expr::Let("y".to_string(), Box::new(Expr::Ref(Box::new(Expr::Var("x".to_string()))))),
        Expr::Let("z".to_string(), Box::new(Expr::MutRef(Box::new(Expr::Var("x".to_string()))))),
    ]);

    let mut checker = BorrowChecker::new();
    
    // Initialize x
    checker.state.insert("x".to_string(), (false, Vec::new()));
    checker.state.insert("5".to_string(), (false, Vec::new()));
    
    checker.check(&program);
    checker.report_errors();
}
```

## Key Concepts
- **Borrow rules**: One mutable XOR many shared
- **Lifetime analysis**: Reference validity
- **Static analysis**: Compile-time checks
- **Constraint solving**: Lifetime relationships
