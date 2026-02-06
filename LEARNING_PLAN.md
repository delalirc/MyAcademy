# 🎓 MyAcademy - Zero to Mastery Learning Plan

A structured roadmap for mastering Python, TypeScript, Go, Rust, C++, and embedded (Arduino) through hands-on projects.

---

## 🔌 Embedded: Arduino R3 Starter Kit

Using the **Arduino Basic Starter Kit** (UNO R3 + CH340): full zero-to-hero path with IDE setup, kit component reference, and projects that use every part of the kit.

- **Path**: [Arduino/ARDUINO_R3_LEARNING_PATH.md](Arduino/ARDUINO_R3_LEARNING_PATH.md) — IDE options, component breakdown, Levels 0–5, troubleshooting.
- **Step-by-step projects**: [Arduino/projects/](Arduino/projects/) — wiring tables and copy-paste code (LED, button, DHT11, obstacle alarm, plant reminder, 7-segment).

---

## 📊 Proficiency Overview

| Language   | Current Level | Target        | Est. Time to Mastery |
|------------|---------------|---------------|----------------------|
| Python     | ⭐⭐⭐⭐⭐ Expert    | Maintain/Deep | Ongoing              |
| TypeScript | ⭐⭐⭐⭐ Advanced   | Master        | 2-3 months           |
| Go         | ⭐⭐⭐ Intermediate | Master        | 4-6 months           |
| Rust       | ⭐⭐ Beginner      | Master        | 6-9 months           |
| C++        | ⭐ New            | Master        | 9-12 months          |

---

## 🐍 Python - Deepen Expertise

*Focus: Advanced patterns, performance, and system-level programming*

### Level 5: Expert Projects (Maintain & Expand)

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 1 | **Async Web Scraper** | asyncio, aiohttp, BeautifulSoup, rate limiting | 3-4h |
| 2 | **CLI Framework** | argparse/click, rich terminal UI, plugin system | 4-5h |
| 3 | **Custom ORM** | metaclasses, descriptors, connection pooling | 6-8h |
| 4 | **ML Pipeline** | sklearn pipelines, feature engineering, MLflow | 8-10h |
| 5 | **Distributed Task Queue** | Redis, Celery internals, task routing | 10-12h |

### Level 6: Mastery Projects

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 6 | **Python Extension in C** | C API, ctypes, memory management | 15-20h |
| 7 | **Custom Interpreter** | Lexer, parser, AST, bytecode | 20-30h |
| 8 | **Async Database Driver** | Protocol implementation, connection pools | 15-20h |
| 9 | **Profiler/Debugger** | sys.settrace, frame inspection, cProfile | 10-15h |
| 10 | **Package with Rust Bindings** | PyO3, maturin, FFI | 15-20h |

---

## 📘 TypeScript - From Advanced to Master

*Focus: Type system mastery, architecture, and full-stack patterns*

### Level 1: Foundations (Skip if comfortable)

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 1 | **Type-Safe Calculator** | Basic types, interfaces, enums | 1-2h |
| 2 | **Todo List** | Classes, generics intro, DOM types | 2-3h |
| 3 | **JSON Validator** | Type guards, union types, narrowing | 2-3h |

### Level 2: Intermediate

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 4 | **REST API Client** | Generics, async/await, axios types | 3-4h |
| 5 | **State Machine** | Discriminated unions, exhaustive checks | 3-4h |
| 6 | **Event Emitter** | Generic constraints, method chaining | 3-4h |
| 7 | **Form Validator** | Mapped types, conditional types | 4-5h |

### Level 3: Advanced

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 8 | **Type-Safe Router** | Template literals, infer keyword | 5-6h |
| 9 | **ORM Query Builder** | Builder pattern, method chaining types | 6-8h |
| 10 | **GraphQL Code Generator** | AST parsing, code generation | 8-10h |
| 11 | **Plugin System** | Declaration merging, module augmentation | 5-6h |

### Level 4: Mastery

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 12 | **Type-Level SQL Parser** | Recursive types, template literal parsing | 10-15h |
| 13 | **Full-Stack Framework** | Decorators, metadata, DI container | 20-30h |
| 14 | **Compiler Plugin** | TypeScript compiler API, transformers | 15-20h |
| 15 | **Schema-First API** | Zod/io-ts, runtime validation, type inference | 8-10h |

---

## 🔵 Go - From Intermediate to Master

*Focus: Concurrency, systems programming, and performance*

### Level 1: Foundations (Review)

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 1 | **CLI Todo App** | Structs, slices, file I/O, cobra | 2-3h |
| 2 | **URL Shortener** | HTTP handlers, maps, JSON | 3-4h |
| 3 | **Markdown Parser** | String manipulation, regex | 3-4h |

### Level 2: Intermediate

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 4 | **Concurrent Web Scraper** | Goroutines, channels, sync.WaitGroup | 4-5h |
| 5 | **REST API with DB** | GORM/sqlx, middleware, context | 5-6h |
| 6 | **Rate Limiter** | time.Ticker, token bucket, interfaces | 3-4h |
| 7 | **Log Aggregator** | Channels, fan-in pattern, buffered I/O | 4-5h |

### Level 3: Advanced

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 8 | **Distributed Cache** | TCP, gob encoding, consistent hashing | 8-10h |
| 9 | **Worker Pool** | Generics (1.18+), channel patterns | 5-6h |
| 10 | **gRPC Microservice** | Protobuf, streaming, interceptors | 8-10h |
| 11 | **Database from Scratch** | B-trees, file storage, ACID basics | 15-20h |

### Level 4: Mastery

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 12 | **Container Runtime** | Namespaces, cgroups, syscalls | 20-30h |
| 13 | **Distributed Consensus** | Raft algorithm, leader election | 25-35h |
| 14 | **Load Balancer** | Reverse proxy, health checks, algorithms | 10-15h |
| 15 | **Compiler for Mini Language** | Lexer, parser, code generation | 20-30h |

---

## 🦀 Rust - From Beginner to Master

*Focus: Ownership, safety, and systems programming*

### Level 1: Foundations

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 1 | **Guessing Game** | Variables, input, match, Result | 1-2h |
| 2 | **Temperature Converter** | Functions, ownership basics | 1h |
| 3 | **Fibonacci Generator** | Loops, recursion, references | 1-2h |
| 4 | **Word Counter** | Strings, HashMaps, file I/O | 2-3h |
| 5 | **Todo CLI** | Structs, impl blocks, serde | 3-4h |

### Level 2: Intermediate

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 6 | **Grep Clone (minigrep)** | Error handling, lifetimes intro, iterators | 4-5h |
| 7 | **JSON Parser** | Enums, pattern matching, recursion | 5-6h |
| 8 | **HTTP Client** | reqwest, async/await, tokio basics | 4-5h |
| 9 | **Shell** | Process spawning, pipes, signals | 6-8h |
| 10 | **Markdown to HTML** | Parsing, string manipulation, traits | 5-6h |

### Level 3: Advanced

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 11 | **Web Server** | Tokio, hyper, connection handling | 8-10h |
| 12 | **Redis Clone** | TCP, protocol parsing, async I/O | 12-15h |
| 13 | **Git Implementation** | SHA hashing, file compression, trees | 15-20h |
| 14 | **SQLite Clone** | B-trees, file format, query parsing | 20-25h |
| 15 | **Memory Allocator** | Unsafe Rust, raw pointers, alignment | 10-15h |

### Level 4: Mastery

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 16 | **Async Runtime** | Futures, wakers, executors | 20-30h |
| 17 | **Compiler Backend** | LLVM bindings, IR generation | 30-40h |
| 18 | **Kernel Module** | no_std, unsafe, hardware interfaces | 25-35h |
| 19 | **Database Engine** | MVCC, WAL, query optimizer | 40-50h |
| 20 | **Borrow Checker (mini)** | Static analysis, graph algorithms | 30-40h |

---

## ⚡ C++ - From Zero to Master

*Focus: Memory, performance, and modern C++ idioms*

### Level 1: Foundations

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 1 | **Hello World++** | Compilation, iostream, namespaces | 1h |
| 2 | **Calculator** | Variables, operators, control flow | 1-2h |
| 3 | **Number Guessing** | Random, loops, basic I/O | 1-2h |
| 4 | **Array Statistics** | Arrays, pointers intro, functions | 2-3h |
| 5 | **Simple Bank Account** | Classes, constructors, access modifiers | 2-3h |

### Level 2: Core C++

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 6 | **String Class** | RAII, copy constructor, operator overload | 4-5h |
| 7 | **Linked List** | Pointers, dynamic memory, templates | 4-5h |
| 8 | **File Encryption** | File streams, bitwise operations | 3-4h |
| 9 | **Expression Parser** | Stacks, OOP, inheritance | 5-6h |
| 10 | **Unit Test Framework** | Macros, templates, exceptions | 5-6h |

### Level 3: Modern C++ (11/14/17)

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 11 | **Smart Pointer Library** | unique_ptr, shared_ptr, move semantics | 6-8h |
| 12 | **Thread Pool** | std::thread, mutex, condition_variable | 8-10h |
| 13 | **JSON Library** | Variants, optional, string_view | 10-12h |
| 14 | **Async HTTP Client** | Futures, promises, coroutines (C++20) | 10-12h |
| 15 | **Container Library** | Allocators, iterators, SFINAE | 12-15h |

### Level 4: Advanced

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 16 | **Memory Pool Allocator** | Placement new, alignment, pools | 10-15h |
| 17 | **ECS Game Engine** | Cache optimization, templates, DOD | 20-25h |
| 18 | **Regex Engine** | NFA/DFA, state machines | 15-20h |
| 19 | **Network Library** | Sockets, async I/O, protocols | 15-20h |
| 20 | **Compiler Frontend** | Lexer, recursive descent, AST | 20-25h |

### Level 5: Mastery

| # | Project | Concepts | Time |
|---|---------|----------|------|
| 21 | **STL Implementation** | Iterators, allocators, type traits | 30-40h |
| 22 | **Virtual Machine** | Bytecode, JIT basics, optimization | 30-40h |
| 23 | **Physics Engine** | SIMD, spatial partitioning, cache | 35-45h |
| 24 | **Database Storage Engine** | B+ trees, buffer pool, concurrency | 40-50h |
| 25 | **Operating System Kernel** | Bootloader, interrupts, scheduling | 60-80h |

---

## 📁 Recommended Folder Structure

```
MyAcademy/
├── LEARNING_PLAN.md
├── Python/
│   ├── 01-async-scraper/
│   ├── 02-cli-framework/
│   └── ...
├── TypeScript/
│   ├── 01-type-safe-calculator/
│   ├── 02-todo-list/
│   └── ...
├── Go/
│   ├── 01-cli-todo/
│   ├── 02-url-shortener/
│   └── ...
├── Rust/
│   ├── 01-guessing-game/
│   ├── 02-temp-converter/
│   └── ...
└── Cpp/
    ├── 01-hello-world/
    ├── 02-calculator/
    └── ...
```

---

## 📚 Essential Resources

### Python
- [Python Cookbook](https://www.oreilly.com/library/view/python-cookbook-3rd/9781449357337/)
- [Fluent Python](https://www.oreilly.com/library/view/fluent-python-2nd/9781492056348/)
- [CPython Internals](https://realpython.com/cpython-source-code-guide/)

### TypeScript
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- [Type Challenges](https://github.com/type-challenges/type-challenges)
- [Effective TypeScript](https://effectivetypescript.com/)

### Go
- [Go by Example](https://gobyexample.com/)
- [100 Go Mistakes](https://100go.co/)
- [Build Your Own X (Go)](https://github.com/codecrafters-io/build-your-own-x)

### Rust
- [The Rust Book](https://doc.rust-lang.org/book/)
- [Rustlings](https://github.com/rust-lang/rustlings)
- [Zero to Production in Rust](https://www.zero2prod.com/)
- [Rust by Practice](https://practice.rs/)

### C++
- [LearnCpp.com](https://www.learncpp.com/)
- [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/)
- [Effective Modern C++](https://www.oreilly.com/library/view/effective-modern-c/9781491908419/)

---

## 🎯 Weekly Schedule Suggestion

| Day | Focus | Time |
|-----|-------|------|
| Mon | Primary Language (Rust/C++) | 2-3h |
| Tue | Primary Language continued | 2-3h |
| Wed | Secondary Language (Go/TS) | 2-3h |
| Thu | Secondary Language continued | 2-3h |
| Fri | Python (maintain expertise) | 1-2h |
| Sat | Project completion/review | 3-4h |
| Sun | Reading/theory | 1-2h |

---

## ✅ Progress Tracking

Use checkboxes to track completion:

```markdown
- [ ] Project Name - Started: YYYY-MM-DD
- [x] Project Name - Completed: YYYY-MM-DD
```

---

## 💡 Tips for Success

1. **Build, don't just read** - Every concept needs hands-on practice
2. **Compare implementations** - Solve the same problem in multiple languages
3. **Read good code** - Study open-source projects in each language
4. **Write tests** - Testing reveals understanding gaps
5. **Document as you go** - READMEs reinforce learning
6. **Refactor often** - Revisit old projects with new knowledge
7. **Join communities** - Reddit, Discord, and GitHub discussions

---

*Last updated: January 2026*
