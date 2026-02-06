# 🦀 Project 19: Database Engine

## Overview
Build a full database engine with MVCC and query optimization.

## Learning Objectives
- MVCC concurrency
- Write-ahead logging
- Query planning
- Buffer pool management

## Core Components

### Transaction Manager
```rust
use std::sync::atomic::{AtomicU64, Ordering};
use std::collections::HashMap;
use std::sync::{Arc, RwLock};

type TxnId = u64;

#[derive(Clone, Copy, PartialEq)]
enum TxnStatus {
    Active,
    Committed,
    Aborted,
}

struct Transaction {
    id: TxnId,
    status: TxnStatus,
    start_ts: TxnId,
    write_set: Vec<(String, String)>,
}

struct TransactionManager {
    next_txn_id: AtomicU64,
    active_txns: RwLock<HashMap<TxnId, Transaction>>,
}

impl TransactionManager {
    fn begin(&self) -> TxnId {
        let id = self.next_txn_id.fetch_add(1, Ordering::SeqCst);
        let txn = Transaction {
            id,
            status: TxnStatus::Active,
            start_ts: id,
            write_set: Vec::new(),
        };
        self.active_txns.write().unwrap().insert(id, txn);
        id
    }

    fn commit(&self, txn_id: TxnId) -> Result<(), String> {
        let mut txns = self.active_txns.write().unwrap();
        if let Some(txn) = txns.get_mut(&txn_id) {
            txn.status = TxnStatus::Committed;
            Ok(())
        } else {
            Err("Transaction not found".to_string())
        }
    }

    fn abort(&self, txn_id: TxnId) {
        let mut txns = self.active_txns.write().unwrap();
        if let Some(txn) = txns.get_mut(&txn_id) {
            txn.status = TxnStatus::Aborted;
        }
    }
}
```

### MVCC Storage
```rust
struct Version {
    value: Vec<u8>,
    created_by: TxnId,
    deleted_by: Option<TxnId>,
}

struct MVCCStore {
    data: RwLock<HashMap<String, Vec<Version>>>,
}

impl MVCCStore {
    fn read(&self, key: &str, txn_id: TxnId) -> Option<Vec<u8>> {
        let data = self.data.read().unwrap();
        let versions = data.get(key)?;
        
        // Find visible version
        for version in versions.iter().rev() {
            if version.created_by <= txn_id {
                if version.deleted_by.map(|d| d > txn_id).unwrap_or(true) {
                    return Some(version.value.clone());
                }
            }
        }
        None
    }

    fn write(&self, key: &str, value: Vec<u8>, txn_id: TxnId) {
        let mut data = self.data.write().unwrap();
        let versions = data.entry(key.to_string()).or_default();
        
        versions.push(Version {
            value,
            created_by: txn_id,
            deleted_by: None,
        });
    }

    fn delete(&self, key: &str, txn_id: TxnId) {
        let mut data = self.data.write().unwrap();
        if let Some(versions) = data.get_mut(key) {
            if let Some(v) = versions.last_mut() {
                v.deleted_by = Some(txn_id);
            }
        }
    }
}
```

### Write-Ahead Log
```rust
use std::fs::{File, OpenOptions};
use std::io::{Write, BufWriter, BufReader, BufRead};

enum LogEntry {
    Begin(TxnId),
    Write { txn: TxnId, key: String, value: Vec<u8> },
    Commit(TxnId),
    Abort(TxnId),
}

struct WAL {
    file: BufWriter<File>,
}

impl WAL {
    fn new(path: &str) -> std::io::Result<Self> {
        let file = OpenOptions::new()
            .create(true)
            .append(true)
            .open(path)?;
        Ok(Self { file: BufWriter::new(file) })
    }

    fn log(&mut self, entry: &LogEntry) -> std::io::Result<()> {
        let bytes = bincode::serialize(entry).unwrap();
        self.file.write_all(&(bytes.len() as u32).to_le_bytes())?;
        self.file.write_all(&bytes)?;
        self.file.flush()
    }

    fn recover(path: &str) -> std::io::Result<Vec<LogEntry>> {
        let file = File::open(path)?;
        let mut reader = BufReader::new(file);
        let mut entries = Vec::new();
        
        loop {
            let mut len_bytes = [0u8; 4];
            if reader.read_exact(&mut len_bytes).is_err() {
                break;
            }
            let len = u32::from_le_bytes(len_bytes) as usize;
            let mut buffer = vec![0u8; len];
            reader.read_exact(&mut buffer)?;
            
            if let Ok(entry) = bincode::deserialize(&buffer) {
                entries.push(entry);
            }
        }
        
        Ok(entries)
    }
}
```

### Query Planner
```rust
enum LogicalPlan {
    Scan { table: String },
    Filter { input: Box<LogicalPlan>, predicate: Expr },
    Project { input: Box<LogicalPlan>, columns: Vec<String> },
    Join { left: Box<LogicalPlan>, right: Box<LogicalPlan>, on: Expr },
}

enum PhysicalPlan {
    SeqScan { table: String },
    IndexScan { table: String, index: String, key: Expr },
    HashJoin { left: Box<PhysicalPlan>, right: Box<PhysicalPlan>, on: Expr },
    NestedLoopJoin { left: Box<PhysicalPlan>, right: Box<PhysicalPlan>, on: Expr },
}

struct QueryOptimizer;

impl QueryOptimizer {
    fn optimize(&self, plan: LogicalPlan) -> PhysicalPlan {
        match plan {
            LogicalPlan::Scan { table } => {
                PhysicalPlan::SeqScan { table }
            }
            LogicalPlan::Filter { input, predicate } => {
                // Push down predicates
                self.optimize(*input)
            }
            LogicalPlan::Join { left, right, on } => {
                let left_plan = self.optimize(*left);
                let right_plan = self.optimize(*right);
                
                // Choose join strategy based on table sizes
                PhysicalPlan::HashJoin {
                    left: Box::new(left_plan),
                    right: Box::new(right_plan),
                    on,
                }
            }
            _ => todo!(),
        }
    }
}
```

## Key Concepts
- **MVCC**: Multiple version concurrency control
- **WAL**: Write-ahead logging for durability
- **Query optimization**: Cost-based planning
- **Buffer pool**: Page caching
