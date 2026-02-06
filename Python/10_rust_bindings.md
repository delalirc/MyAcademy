# 🐍 Project 10: Python Package with Rust Bindings

## Overview
Build a Python package with performance-critical parts written in Rust using PyO3 and maturin for seamless integration.

## Learning Objectives
- Use PyO3 for Rust-Python bindings
- Build with maturin
- Handle type conversions
- Manage Python GIL from Rust
- Create hybrid Python/Rust packages

## Requirements

### Functional
1. Fast string operations (regex, parsing)
2. Numeric computations (matrix ops)
3. Data structure (fast HashMap)
4. Parallel processing with Rayon

### Technical
- PyO3 for bindings
- maturin for building
- Release GIL for parallel ops
- NumPy array support

## Project Structure
```
rustpy/
├── Cargo.toml
├── pyproject.toml
├── src/
│   ├── lib.rs          # Main Rust module
│   ├── strings.rs      # String operations
│   └── numeric.rs      # Numeric operations
├── python/
│   └── rustpy/
│       ├── __init__.py
│       └── utils.py
└── tests/
    └── test_rustpy.py
```

## Implementation Guide

### Step 1: Project Setup
```toml
# Cargo.toml
[package]
name = "rustpy"
version = "0.1.0"
edition = "2021"

[lib]
name = "rustpy"
crate-type = ["cdylib"]

[dependencies]
pyo3 = { version = "0.20", features = ["extension-module"] }
rayon = "1.8"
regex = "1.10"
numpy = "0.20"

# pyproject.toml
[build-system]
requires = ["maturin>=1.4,<2.0"]
build-backend = "maturin"

[project]
name = "rustpy"
version = "0.1.0"
requires-python = ">=3.8"

[tool.maturin]
features = ["pyo3/extension-module"]
python-source = "python"
```

### Step 2: Basic Rust Module
```rust
// src/lib.rs
use pyo3::prelude::*;

mod strings;
mod numeric;

/// Fast count of pattern occurrences
#[pyfunction]
fn count_matches(text: &str, pattern: &str) -> PyResult<usize> {
    let re = regex::Regex::new(pattern)
        .map_err(|e| PyErr::new::<pyo3::exceptions::PyValueError, _>(e.to_string()))?;
    Ok(re.find_iter(text).count())
}

/// Parallel sum of squares
#[pyfunction]
fn sum_of_squares(py: Python, numbers: Vec<i64>) -> PyResult<i64> {
    // Release GIL for parallel computation
    py.allow_threads(|| {
        use rayon::prelude::*;
        Ok(numbers.par_iter().map(|x| x * x).sum())
    })
}

/// Main module
#[pymodule]
fn rustpy(m: &Bound<'_, PyModule>) -> PyResult<()> {
    m.add_function(wrap_pyfunction!(count_matches, m)?)?;
    m.add_function(wrap_pyfunction!(sum_of_squares, m)?)?;
    
    // Add submodules
    m.add_submodule(&strings::create_module(m.py())?)?;
    m.add_submodule(&numeric::create_module(m.py())?)?;
    
    Ok(())
}
```

### Step 3: String Operations
```rust
// src/strings.rs
use pyo3::prelude::*;
use rayon::prelude::*;

#[pyfunction]
fn fast_split(text: &str, delimiter: &str) -> Vec<String> {
    text.split(delimiter).map(|s| s.to_string()).collect()
}

#[pyfunction]
fn parallel_transform(py: Python, texts: Vec<String>) -> PyResult<Vec<String>> {
    py.allow_threads(|| {
        Ok(texts.par_iter()
            .map(|s| s.to_uppercase())
            .collect())
    })
}

#[pyfunction]
fn find_all_matches(text: &str, pattern: &str) -> PyResult<Vec<(usize, usize, String)>> {
    let re = regex::Regex::new(pattern)
        .map_err(|e| PyErr::new::<pyo3::exceptions::PyValueError, _>(e.to_string()))?;
    
    Ok(re.find_iter(text)
        .map(|m| (m.start(), m.end(), m.as_str().to_string()))
        .collect())
}

pub fn create_module(py: Python) -> PyResult<Bound<'_, PyModule>> {
    let m = PyModule::new_bound(py, "strings")?;
    m.add_function(wrap_pyfunction!(fast_split, &m)?)?;
    m.add_function(wrap_pyfunction!(parallel_transform, &m)?)?;
    m.add_function(wrap_pyfunction!(find_all_matches, &m)?)?;
    Ok(m)
}
```

### Step 4: NumPy Integration
```rust
// src/numeric.rs
use pyo3::prelude::*;
use numpy::{PyArray1, PyArray2, PyReadonlyArray1, PyReadonlyArray2};
use ndarray::Zip;

#[pyfunction]
fn dot_product<'py>(
    py: Python<'py>,
    a: PyReadonlyArray1<'py, f64>,
    b: PyReadonlyArray1<'py, f64>,
) -> PyResult<f64> {
    let a = a.as_array();
    let b = b.as_array();
    
    if a.len() != b.len() {
        return Err(PyErr::new::<pyo3::exceptions::PyValueError, _>(
            "Arrays must have same length"
        ));
    }
    
    py.allow_threads(|| {
        Ok(Zip::from(&a).and(&b).fold(0.0, |acc, &x, &y| acc + x * y))
    })
}

#[pyfunction]
fn matrix_multiply<'py>(
    py: Python<'py>,
    a: PyReadonlyArray2<'py, f64>,
    b: PyReadonlyArray2<'py, f64>,
) -> PyResult<Bound<'py, PyArray2<f64>>> {
    let a = a.as_array();
    let b = b.as_array();
    
    let result = a.dot(&b);
    Ok(PyArray2::from_array_bound(py, &result))
}

#[pyfunction]
fn parallel_apply<'py>(
    py: Python<'py>,
    arr: PyReadonlyArray1<'py, f64>,
) -> PyResult<Bound<'py, PyArray1<f64>>> {
    use rayon::prelude::*;
    
    let arr = arr.as_array();
    let result: Vec<f64> = py.allow_threads(|| {
        arr.as_slice().unwrap()
            .par_iter()
            .map(|x| x.sin() + x.cos())
            .collect()
    });
    
    Ok(PyArray1::from_vec_bound(py, result))
}

pub fn create_module(py: Python) -> PyResult<Bound<'_, PyModule>> {
    let m = PyModule::new_bound(py, "numeric")?;
    m.add_function(wrap_pyfunction!(dot_product, &m)?)?;
    m.add_function(wrap_pyfunction!(matrix_multiply, &m)?)?;
    m.add_function(wrap_pyfunction!(parallel_apply, &m)?)?;
    Ok(m)
}
```

### Step 5: Python Wrapper
```python
# python/rustpy/__init__.py
from .rustpy import count_matches, sum_of_squares
from .rustpy import strings, numeric

__all__ = ['count_matches', 'sum_of_squares', 'strings', 'numeric']
```

### Step 6: Build and Test
```bash
# Build in development mode
maturin develop

# Build wheel
maturin build --release

# Test
python -c "
import rustpy
import numpy as np

# String operations
count = rustpy.count_matches('hello world hello', 'hello')
print(f'Matches: {count}')

# Parallel operations
result = rustpy.sum_of_squares(list(range(1000000)))
print(f'Sum of squares: {result}')

# NumPy integration
a = np.array([1.0, 2.0, 3.0])
b = np.array([4.0, 5.0, 6.0])
dot = rustpy.numeric.dot_product(a, b)
print(f'Dot product: {dot}')
"
```

## Benchmarking
```python
import time
import rustpy

# Compare with pure Python
data = list(range(10_000_000))

start = time.time()
py_result = sum(x**2 for x in data)
py_time = time.time() - start

start = time.time()
rust_result = rustpy.sum_of_squares(data)
rust_time = time.time() - start

print(f"Python: {py_time:.3f}s")
print(f"Rust: {rust_time:.3f}s")
print(f"Speedup: {py_time/rust_time:.1f}x")
```

## Key Concepts
- **PyO3 macros**: `#[pyfunction]`, `#[pymodule]`, `#[pyclass]`
- **GIL management**: `py.allow_threads()` for parallel Rust code
- **Type conversions**: Automatic conversion between Python and Rust types
- **NumPy integration**: Zero-copy array access

## Extensions
1. Custom Python classes in Rust
2. Async Rust functions
3. Error handling with custom exceptions
4. Memory-mapped file processing
