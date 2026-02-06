# 🐍 Project 9: Profiler/Debugger

## Overview
Build a Python profiler and debugger using sys.settrace, frame inspection, and cProfile integration for performance analysis.

## Learning Objectives
- Master sys.settrace and frame objects
- Implement line-by-line profiling
- Build interactive debugging
- Visualize call graphs
- Profile memory usage

## Requirements

### Functional
1. Line profiler (time per line)
2. Function profiler (call counts, time)
3. Memory profiler (allocations)
4. Interactive debugger (breakpoints, step, inspect)
5. Call graph visualization
6. Flame graph generation

### Technical
- sys.settrace for tracing
- Frame object inspection
- cProfile/profile integration
- tracemalloc for memory

## Project Structure
```
pyprof/
├── profiler.py      # Line/function profiling
├── debugger.py      # Interactive debugger
├── memory.py        # Memory profiling
├── visualize.py     # Call graphs
├── decorators.py    # @profile decorator
└── cli.py           # Command line interface
```

## Implementation Guide

### Step 1: Line Profiler
```python
import sys
import time
from collections import defaultdict
from dataclasses import dataclass

@dataclass
class LineStats:
    hits: int = 0
    total_time: float = 0.0
    
class LineProfiler:
    def __init__(self):
        self.stats = defaultdict(lambda: defaultdict(LineStats))
        self._last_time = {}
        self.functions = set()
    
    def add_function(self, func):
        self.functions.add(func.__code__)
        return func
    
    def _trace(self, frame, event, arg):
        code = frame.f_code
        
        if code not in self.functions:
            return
        
        if event == 'line':
            now = time.perf_counter()
            key = (code.co_filename, code.co_name)
            lineno = frame.f_lineno
            
            # Record time for previous line
            if key in self._last_time:
                prev_line, prev_time = self._last_time[key]
                elapsed = now - prev_time
                self.stats[key][prev_line].total_time += elapsed
            
            self.stats[key][lineno].hits += 1
            self._last_time[key] = (lineno, now)
        
        return self._trace
    
    def __enter__(self):
        sys.settrace(self._trace)
        return self
    
    def __exit__(self, *args):
        sys.settrace(None)
    
    def print_stats(self):
        for (filename, funcname), lines in self.stats.items():
            print(f"\n{funcname} ({filename})")
            print("-" * 60)
            
            with open(filename) as f:
                source_lines = f.readlines()
            
            for lineno, stats in sorted(lines.items()):
                source = source_lines[lineno - 1].rstrip() if lineno <= len(source_lines) else ""
                time_ms = stats.total_time * 1000
                print(f"{lineno:4d} {stats.hits:6d} {time_ms:10.3f}ms  {source}")

# Decorator version
def profile(func):
    profiler = LineProfiler()
    profiler.add_function(func)
    
    def wrapper(*args, **kwargs):
        with profiler:
            result = func(*args, **kwargs)
        profiler.print_stats()
        return result
    
    return wrapper
```

### Step 2: Interactive Debugger
```python
import sys
import inspect
import code

class Debugger:
    def __init__(self):
        self.breakpoints = {}  # {(filename, lineno): condition}
        self.stepping = False
        self.step_over = False
        self.current_frame = None
    
    def set_breakpoint(self, filename, lineno, condition=None):
        self.breakpoints[(filename, lineno)] = condition
    
    def _trace(self, frame, event, arg):
        if event == 'line':
            filename = frame.f_code.co_filename
            lineno = frame.f_lineno
            
            should_break = False
            
            if self.stepping:
                should_break = True
            elif (filename, lineno) in self.breakpoints:
                condition = self.breakpoints[(filename, lineno)]
                if condition is None:
                    should_break = True
                else:
                    should_break = eval(condition, frame.f_globals, frame.f_locals)
            
            if should_break:
                self.current_frame = frame
                self._interact(frame)
        
        return self._trace
    
    def _interact(self, frame):
        filename = frame.f_code.co_filename
        lineno = frame.f_lineno
        
        # Show current location
        print(f"\n→ {filename}:{lineno}")
        self._show_source(filename, lineno)
        
        # Interactive prompt
        while True:
            try:
                cmd = input("(pdb) ").strip()
            except EOFError:
                break
            
            if cmd in ('c', 'continue'):
                self.stepping = False
                break
            elif cmd in ('s', 'step'):
                self.stepping = True
                break
            elif cmd in ('n', 'next'):
                self.step_over = True
                break
            elif cmd in ('l', 'list'):
                self._show_source(filename, lineno, context=5)
            elif cmd in ('w', 'where'):
                self._show_stack(frame)
            elif cmd.startswith('p '):
                expr = cmd[2:]
                try:
                    result = eval(expr, frame.f_globals, frame.f_locals)
                    print(repr(result))
                except Exception as e:
                    print(f"Error: {e}")
            elif cmd in ('q', 'quit'):
                sys.exit(0)
    
    def _show_source(self, filename, lineno, context=2):
        try:
            with open(filename) as f:
                lines = f.readlines()
            
            start = max(0, lineno - context - 1)
            end = min(len(lines), lineno + context)
            
            for i in range(start, end):
                marker = "→" if i == lineno - 1 else " "
                print(f"{marker} {i+1:4d} {lines[i].rstrip()}")
        except FileNotFoundError:
            pass
    
    def _show_stack(self, frame):
        frames = []
        f = frame
        while f:
            frames.append(f)
            f = f.f_back
        
        for f in reversed(frames):
            print(f"  {f.f_code.co_filename}:{f.f_lineno} in {f.f_code.co_name}")
    
    def run(self, code_or_func, *args, **kwargs):
        sys.settrace(self._trace)
        try:
            if callable(code_or_func):
                return code_or_func(*args, **kwargs)
            else:
                exec(code_or_func)
        finally:
            sys.settrace(None)
```

### Step 3: Memory Profiler
```python
import tracemalloc

class MemoryProfiler:
    def __init__(self):
        self.snapshots = []
    
    def start(self):
        tracemalloc.start()
    
    def snapshot(self, label=""):
        snap = tracemalloc.take_snapshot()
        self.snapshots.append((label, snap))
    
    def stop(self):
        tracemalloc.stop()
    
    def compare(self, idx1=0, idx2=-1):
        _, snap1 = self.snapshots[idx1]
        _, snap2 = self.snapshots[idx2]
        
        top_stats = snap2.compare_to(snap1, 'lineno')
        
        print("Top memory changes:")
        for stat in top_stats[:10]:
            print(stat)
    
    def print_top(self, limit=10):
        if not self.snapshots:
            return
        
        _, snapshot = self.snapshots[-1]
        top_stats = snapshot.statistics('lineno')
        
        print(f"\nTop {limit} memory allocations:")
        for stat in top_stats[:limit]:
            print(f"  {stat.traceback.format()[0]}: {stat.size / 1024:.1f} KB")
```

## Example Usage
```python
# Line profiling
@profile
def slow_function():
    total = 0
    for i in range(10000):
        total += i ** 2
    return total

# Debugging
debugger = Debugger()
debugger.set_breakpoint('example.py', 10)
debugger.run(my_function)

# Memory profiling
mem = MemoryProfiler()
mem.start()
mem.snapshot("before")
data = [x ** 2 for x in range(1000000)]
mem.snapshot("after")
mem.compare()
```

## Extensions
1. Flame graph generation
2. Async tracing support
3. Remote debugging
4. Performance regression detection
