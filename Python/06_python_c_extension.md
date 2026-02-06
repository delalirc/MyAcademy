# 🐍 Project 6: Python C Extension

## Overview
Build a Python extension module in C for performance-critical operations, learning the CPython C API, memory management, and reference counting.

## Learning Objectives
- Master CPython C API
- Understand reference counting
- Handle memory allocation
- Build Python types in C
- Package C extensions

## Requirements

### Functional
1. Fast array operations (sum, mean, dot product)
2. Custom Python type defined in C
3. Memory-efficient data structures
4. Thread-safe operations with GIL management

### Technical
- Pure C extension (no Cython)
- Proper reference counting
- Exception handling
- setuptools integration

## Project Structure
```
fastarray/
├── src/
│   ├── fastarray.c      # Main extension
│   ├── array_ops.c      # Array operations
│   └── array_type.c     # Custom type
├── include/
│   └── fastarray.h
├── tests/
│   └── test_fastarray.py
├── setup.py
└── pyproject.toml
```

## Implementation Guide

### Step 1: Basic Module Structure
```c
// fastarray.c
#define PY_SSIZE_T_CLEAN
#include <Python.h>

// Fast sum function
static PyObject* fast_sum(PyObject* self, PyObject* args) {
    PyObject* list;
    if (!PyArg_ParseTuple(args, "O", &list)) {
        return NULL;
    }
    
    if (!PyList_Check(list)) {
        PyErr_SetString(PyExc_TypeError, "Expected a list");
        return NULL;
    }
    
    double sum = 0.0;
    Py_ssize_t size = PyList_Size(list);
    
    for (Py_ssize_t i = 0; i < size; i++) {
        PyObject* item = PyList_GetItem(list, i);  // Borrowed ref
        if (PyFloat_Check(item)) {
            sum += PyFloat_AsDouble(item);
        } else if (PyLong_Check(item)) {
            sum += PyLong_AsDouble(item);
        }
    }
    
    return PyFloat_FromDouble(sum);
}

// Method definitions
static PyMethodDef FastArrayMethods[] = {
    {"fast_sum", fast_sum, METH_VARARGS, "Fast sum of list"},
    {NULL, NULL, 0, NULL}
};

// Module definition
static struct PyModuleDef fastarraymodule = {
    PyModuleDef_HEAD_INIT,
    "fastarray",
    "Fast array operations",
    -1,
    FastArrayMethods
};

// Module initialization
PyMODINIT_FUNC PyInit_fastarray(void) {
    return PyModule_Create(&fastarraymodule);
}
```

### Step 2: Custom Type in C
```c
// array_type.c
typedef struct {
    PyObject_HEAD
    double* data;
    Py_ssize_t size;
    Py_ssize_t capacity;
} FastArray;

static void FastArray_dealloc(FastArray* self) {
    if (self->data) {
        PyMem_Free(self->data);
    }
    Py_TYPE(self)->tp_free((PyObject*)self);
}

static PyObject* FastArray_new(PyTypeObject* type, PyObject* args, PyObject* kwds) {
    FastArray* self = (FastArray*)type->tp_alloc(type, 0);
    if (self != NULL) {
        self->data = NULL;
        self->size = 0;
        self->capacity = 0;
    }
    return (PyObject*)self;
}

static int FastArray_init(FastArray* self, PyObject* args, PyObject* kwds) {
    Py_ssize_t capacity = 10;
    static char* kwlist[] = {"capacity", NULL};
    
    if (!PyArg_ParseTupleAndKeywords(args, kwds, "|n", kwlist, &capacity)) {
        return -1;
    }
    
    self->data = PyMem_Malloc(capacity * sizeof(double));
    if (!self->data) {
        PyErr_NoMemory();
        return -1;
    }
    
    self->capacity = capacity;
    self->size = 0;
    return 0;
}

static PyObject* FastArray_append(FastArray* self, PyObject* args) {
    double value;
    if (!PyArg_ParseTuple(args, "d", &value)) {
        return NULL;
    }
    
    // Resize if needed
    if (self->size >= self->capacity) {
        self->capacity *= 2;
        double* new_data = PyMem_Realloc(self->data, self->capacity * sizeof(double));
        if (!new_data) {
            return PyErr_NoMemory();
        }
        self->data = new_data;
    }
    
    self->data[self->size++] = value;
    Py_RETURN_NONE;
}

static PyObject* FastArray_sum(FastArray* self, PyObject* Py_UNUSED(ignored)) {
    double sum = 0.0;
    
    // Release GIL for computation
    Py_BEGIN_ALLOW_THREADS
    for (Py_ssize_t i = 0; i < self->size; i++) {
        sum += self->data[i];
    }
    Py_END_ALLOW_THREADS
    
    return PyFloat_FromDouble(sum);
}

static PyMethodDef FastArray_methods[] = {
    {"append", (PyCFunction)FastArray_append, METH_VARARGS, "Append value"},
    {"sum", (PyCFunction)FastArray_sum, METH_NOARGS, "Sum all values"},
    {NULL}
};

static PyTypeObject FastArrayType = {
    PyVarObject_HEAD_INIT(NULL, 0)
    .tp_name = "fastarray.FastArray",
    .tp_basicsize = sizeof(FastArray),
    .tp_dealloc = (destructor)FastArray_dealloc,
    .tp_flags = Py_TPFLAGS_DEFAULT,
    .tp_doc = "Fast array type",
    .tp_methods = FastArray_methods,
    .tp_init = (initproc)FastArray_init,
    .tp_new = FastArray_new,
};
```

### Step 3: setup.py
```python
from setuptools import setup, Extension

module = Extension(
    'fastarray',
    sources=['src/fastarray.c'],
    include_dirs=['include'],
    extra_compile_args=['-O3'],
)

setup(
    name='fastarray',
    version='1.0',
    ext_modules=[module],
)
```

### Step 4: Build and Test
```bash
python setup.py build_ext --inplace
python -c "import fastarray; print(fastarray.fast_sum([1.0, 2.0, 3.0]))"
```

## Key Concepts
- **Reference counting**: `Py_INCREF`, `Py_DECREF`, borrowed vs new references
- **GIL management**: `Py_BEGIN_ALLOW_THREADS`, `Py_END_ALLOW_THREADS`
- **Memory**: `PyMem_Malloc`, `PyMem_Free`
- **Error handling**: `PyErr_SetString`, return `NULL`

## Extensions
1. Buffer protocol implementation
2. NumPy array compatibility
3. SIMD optimizations
4. Thread-safe operations
