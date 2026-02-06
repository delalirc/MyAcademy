# 🦀 Project 15: Memory Allocator

## Overview
Build a custom memory allocator using unsafe Rust.

## Learning Objectives
- Unsafe Rust
- Raw pointers
- Memory alignment
- Allocator trait

## Implementation

```rust
use std::{
    alloc::{GlobalAlloc, Layout},
    cell::UnsafeCell,
    ptr::{self, NonNull},
    sync::atomic::{AtomicUsize, Ordering},
};

const HEAP_SIZE: usize = 1024 * 1024; // 1MB
const MIN_BLOCK_SIZE: usize = 16;

#[repr(C)]
struct Block {
    size: usize,
    next: Option<NonNull<Block>>,
    is_free: bool,
}

pub struct BumpAllocator {
    heap: UnsafeCell<[u8; HEAP_SIZE]>,
    next: AtomicUsize,
}

unsafe impl Sync for BumpAllocator {}

impl BumpAllocator {
    pub const fn new() -> Self {
        Self {
            heap: UnsafeCell::new([0; HEAP_SIZE]),
            next: AtomicUsize::new(0),
        }
    }

    fn align_up(addr: usize, align: usize) -> usize {
        (addr + align - 1) & !(align - 1)
    }
}

unsafe impl GlobalAlloc for BumpAllocator {
    unsafe fn alloc(&self, layout: Layout) -> *mut u8 {
        let size = layout.size();
        let align = layout.align();
        
        loop {
            let current = self.next.load(Ordering::Relaxed);
            let aligned = Self::align_up(current, align);
            let new_next = aligned + size;
            
            if new_next > HEAP_SIZE {
                return ptr::null_mut();
            }
            
            if self.next.compare_exchange(
                current,
                new_next,
                Ordering::SeqCst,
                Ordering::Relaxed,
            ).is_ok() {
                let heap_ptr = self.heap.get() as *mut u8;
                return heap_ptr.add(aligned);
            }
        }
    }

    unsafe fn dealloc(&self, _ptr: *mut u8, _layout: Layout) {
        // Bump allocator doesn't support deallocation
    }
}

// Free list allocator
pub struct FreeListAllocator {
    heap: UnsafeCell<[u8; HEAP_SIZE]>,
    free_list: UnsafeCell<Option<NonNull<Block>>>,
}

unsafe impl Sync for FreeListAllocator {}

impl FreeListAllocator {
    pub const fn new() -> Self {
        Self {
            heap: UnsafeCell::new([0; HEAP_SIZE]),
            free_list: UnsafeCell::new(None),
        }
    }

    pub fn init(&self) {
        unsafe {
            let heap_ptr = self.heap.get() as *mut Block;
            (*heap_ptr) = Block {
                size: HEAP_SIZE - std::mem::size_of::<Block>(),
                next: None,
                is_free: true,
            };
            *self.free_list.get() = NonNull::new(heap_ptr);
        }
    }

    unsafe fn find_free_block(&self, size: usize) -> Option<NonNull<Block>> {
        let mut current = *self.free_list.get();
        
        while let Some(block_ptr) = current {
            let block = block_ptr.as_ref();
            if block.is_free && block.size >= size {
                return Some(block_ptr);
            }
            current = block.next;
        }
        
        None
    }

    unsafe fn split_block(block: NonNull<Block>, size: usize) {
        let block_ref = block.as_ptr();
        let block_size = (*block_ref).size;
        
        if block_size >= size + std::mem::size_of::<Block>() + MIN_BLOCK_SIZE {
            let new_block_ptr = (block_ref as *mut u8)
                .add(std::mem::size_of::<Block>())
                .add(size) as *mut Block;
            
            (*new_block_ptr) = Block {
                size: block_size - size - std::mem::size_of::<Block>(),
                next: (*block_ref).next,
                is_free: true,
            };
            
            (*block_ref).size = size;
            (*block_ref).next = NonNull::new(new_block_ptr);
        }
    }
}

unsafe impl GlobalAlloc for FreeListAllocator {
    unsafe fn alloc(&self, layout: Layout) -> *mut u8 {
        let size = layout.size().max(MIN_BLOCK_SIZE);
        
        if let Some(block_ptr) = self.find_free_block(size) {
            let block = block_ptr.as_ptr();
            (*block).is_free = false;
            
            Self::split_block(block_ptr, size);
            
            (block as *mut u8).add(std::mem::size_of::<Block>())
        } else {
            ptr::null_mut()
        }
    }

    unsafe fn dealloc(&self, ptr: *mut u8, _layout: Layout) {
        if ptr.is_null() {
            return;
        }
        
        let block_ptr = ptr.sub(std::mem::size_of::<Block>()) as *mut Block;
        (*block_ptr).is_free = true;
        
        // Coalesce with next block if free
        if let Some(next) = (*block_ptr).next {
            if (*next.as_ptr()).is_free {
                (*block_ptr).size += std::mem::size_of::<Block>() + (*next.as_ptr()).size;
                (*block_ptr).next = (*next.as_ptr()).next;
            }
        }
    }
}

#[global_allocator]
static ALLOCATOR: BumpAllocator = BumpAllocator::new();

fn main() {
    // Allocations use our custom allocator
    let v: Vec<i32> = vec![1, 2, 3, 4, 5];
    println!("Vector: {:?}", v);
    
    let s = String::from("Hello, custom allocator!");
    println!("{}", s);
}
```

## Key Concepts
- **unsafe Rust**: Raw pointer manipulation
- **GlobalAlloc trait**: Custom allocator interface
- **Atomic operations**: Thread-safe allocation
- **Memory layout**: Alignment and sizing
- **Free list**: Reusable memory blocks
