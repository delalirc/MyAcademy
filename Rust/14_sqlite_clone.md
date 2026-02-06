# 🦀 Project 14: SQLite Clone

## Overview
Build a simple database with B-tree storage and SQL parsing.

## Learning Objectives
- B-tree data structures
- Binary file formats
- SQL parsing
- Query execution

## Implementation Overview

```rust
use std::{collections::BTreeMap, fs::File, io::{Read, Write, Seek, SeekFrom}};

const PAGE_SIZE: usize = 4096;

#[derive(Debug, Clone)]
enum Value {
    Null,
    Integer(i64),
    Text(String),
}

#[derive(Debug)]
struct Row {
    values: Vec<Value>,
}

#[derive(Debug)]
enum Statement {
    Select { table: String, columns: Vec<String> },
    Insert { table: String, values: Vec<Value> },
    CreateTable { name: String, columns: Vec<(String, String)> },
}

struct Table {
    name: String,
    columns: Vec<(String, String)>,
    rows: Vec<Row>,
}

struct Database {
    tables: BTreeMap<String, Table>,
}

impl Database {
    fn new() -> Self {
        Self { tables: BTreeMap::new() }
    }

    fn execute(&mut self, stmt: Statement) -> Result<String, String> {
        match stmt {
            Statement::CreateTable { name, columns } => {
                if self.tables.contains_key(&name) {
                    return Err(format!("Table {} already exists", name));
                }
                self.tables.insert(name.clone(), Table {
                    name: name.clone(),
                    columns,
                    rows: Vec::new(),
                });
                Ok(format!("Created table {}", name))
            }
            
            Statement::Insert { table, values } => {
                let table = self.tables.get_mut(&table)
                    .ok_or_else(|| format!("Table not found"))?;
                table.rows.push(Row { values });
                Ok("Inserted 1 row".to_string())
            }
            
            Statement::Select { table, columns } => {
                let table = self.tables.get(&table)
                    .ok_or_else(|| format!("Table not found"))?;
                
                let col_indices: Vec<usize> = if columns == vec!["*"] {
                    (0..table.columns.len()).collect()
                } else {
                    columns.iter().map(|c| {
                        table.columns.iter().position(|(n, _)| n == c).unwrap()
                    }).collect()
                };
                
                let mut result = String::new();
                for row in &table.rows {
                    for &idx in &col_indices {
                        if idx > 0 { result.push_str(", "); }
                        result.push_str(&format!("{:?}", row.values[idx]));
                    }
                    result.push('\n');
                }
                
                Ok(result)
            }
        }
    }
}

// Simple SQL parser
fn parse_sql(input: &str) -> Result<Statement, String> {
    let tokens: Vec<&str> = input.split_whitespace().collect();
    
    match tokens.first().map(|s| s.to_uppercase()).as_deref() {
        Some("CREATE") => {
            // CREATE TABLE name (col1 type1, ...)
            let name = tokens[2].to_string();
            let cols_str = input.split('(').nth(1)
                .and_then(|s| s.strip_suffix(')'))
                .ok_or("Invalid CREATE TABLE")?;
            
            let columns: Vec<(String, String)> = cols_str
                .split(',')
                .map(|c| {
                    let parts: Vec<&str> = c.trim().split_whitespace().collect();
                    (parts[0].to_string(), parts.get(1).unwrap_or(&"TEXT").to_string())
                })
                .collect();
            
            Ok(Statement::CreateTable { name, columns })
        }
        
        Some("INSERT") => {
            // INSERT INTO table VALUES (v1, v2, ...)
            let table = tokens[2].to_string();
            let vals_str = input.split('(').nth(1)
                .and_then(|s| s.strip_suffix(')'))
                .ok_or("Invalid INSERT")?;
            
            let values: Vec<Value> = vals_str
                .split(',')
                .map(|v| {
                    let v = v.trim().trim_matches('\'');
                    if let Ok(n) = v.parse::<i64>() {
                        Value::Integer(n)
                    } else {
                        Value::Text(v.to_string())
                    }
                })
                .collect();
            
            Ok(Statement::Insert { table, values })
        }
        
        Some("SELECT") => {
            // SELECT col1, col2 FROM table
            let from_idx = tokens.iter().position(|&t| t.to_uppercase() == "FROM").unwrap();
            let columns: Vec<String> = tokens[1..from_idx]
                .join(" ")
                .split(',')
                .map(|s| s.trim().to_string())
                .collect();
            let table = tokens[from_idx + 1].to_string();
            
            Ok(Statement::Select { table, columns })
        }
        
        _ => Err("Unknown statement".to_string()),
    }
}

fn main() {
    let mut db = Database::new();
    
    let statements = [
        "CREATE TABLE users (id INTEGER, name TEXT, email TEXT)",
        "INSERT INTO users VALUES (1, 'Alice', 'alice@example.com')",
        "INSERT INTO users VALUES (2, 'Bob', 'bob@example.com')",
        "SELECT * FROM users",
        "SELECT name, email FROM users",
    ];
    
    for sql in statements {
        println!("> {}", sql);
        match parse_sql(sql) {
            Ok(stmt) => match db.execute(stmt) {
                Ok(result) => println!("{}", result),
                Err(e) => println!("Error: {}", e),
            },
            Err(e) => println!("Parse error: {}", e),
        }
    }
}
```

## Key Concepts
- **B-tree storage**: Ordered key-value storage
- **Page-based I/O**: Fixed-size disk blocks
- **SQL parsing**: Tokenization and AST
- **Query execution**: Statement evaluation
