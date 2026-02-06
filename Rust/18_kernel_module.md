# 🦀 Project 18: Kernel Module (no_std)

## Overview
Build a no_std Rust application targeting bare metal.

## Learning Objectives
- no_std programming
- Custom panic handlers
- Unsafe hardware access
- Embedded systems basics

## Implementation

```rust
#![no_std]
#![no_main]

use core::panic::PanicInfo;

// Custom panic handler
#[panic_handler]
fn panic(_info: &PanicInfo) -> ! {
    loop {}
}

// Entry point
#[no_mangle]
pub extern "C" fn _start() -> ! {
    // Clear screen and print
    let vga_buffer = 0xb8000 as *mut u8;
    
    let message = b"Hello from Rust kernel!";
    
    for (i, &byte) in message.iter().enumerate() {
        unsafe {
            *vga_buffer.offset(i as isize * 2) = byte;
            *vga_buffer.offset(i as isize * 2 + 1) = 0x0f; // White on black
        }
    }
    
    loop {}
}

// VGA text mode buffer
#[repr(transparent)]
struct Buffer {
    chars: [[ScreenChar; 80]; 25],
}

#[repr(C)]
#[derive(Clone, Copy)]
struct ScreenChar {
    ascii: u8,
    color: u8,
}

struct Writer {
    col: usize,
    row: usize,
    color: u8,
    buffer: &'static mut Buffer,
}

impl Writer {
    fn new() -> Self {
        Self {
            col: 0,
            row: 0,
            color: 0x0f,
            buffer: unsafe { &mut *(0xb8000 as *mut Buffer) },
        }
    }
    
    fn write_byte(&mut self, byte: u8) {
        match byte {
            b'\n' => self.newline(),
            byte => {
                if self.col >= 80 {
                    self.newline();
                }
                
                self.buffer.chars[self.row][self.col] = ScreenChar {
                    ascii: byte,
                    color: self.color,
                };
                self.col += 1;
            }
        }
    }
    
    fn write_string(&mut self, s: &str) {
        for byte in s.bytes() {
            match byte {
                0x20..=0x7e | b'\n' => self.write_byte(byte),
                _ => self.write_byte(0xfe),
            }
        }
    }
    
    fn newline(&mut self) {
        if self.row < 24 {
            self.row += 1;
        } else {
            // Scroll
            for row in 1..25 {
                for col in 0..80 {
                    self.buffer.chars[row - 1][col] = self.buffer.chars[row][col];
                }
            }
            self.clear_row(24);
        }
        self.col = 0;
    }
    
    fn clear_row(&mut self, row: usize) {
        for col in 0..80 {
            self.buffer.chars[row][col] = ScreenChar {
                ascii: b' ',
                color: self.color,
            };
        }
    }
}

use core::fmt::{self, Write};

impl fmt::Write for Writer {
    fn write_str(&mut self, s: &str) -> fmt::Result {
        self.write_string(s);
        Ok(())
    }
}

// Macro for printing
macro_rules! print {
    ($($arg:tt)*) => {{
        use core::fmt::Write;
        let mut writer = Writer::new();
        write!(writer, $($arg)*).unwrap();
    }};
}
```

## Build Setup (Cargo.toml)
```toml
[package]
name = "kernel"
version = "0.1.0"
edition = "2021"

[profile.dev]
panic = "abort"

[profile.release]
panic = "abort"
```

## Linker Script (linker.ld)
```ld
ENTRY(_start)

SECTIONS {
    . = 1M;
    
    .boot : {
        *(.multiboot_header)
    }
    
    .text : {
        *(.text .text.*)
    }
    
    .rodata : {
        *(.rodata .rodata.*)
    }
    
    .data : {
        *(.data .data.*)
    }
    
    .bss : {
        *(.bss .bss.*)
    }
}
```

## Key Concepts
- **no_std**: No standard library
- **Panic handler**: Required without std
- **VGA buffer**: Direct memory-mapped I/O
- **Bare metal**: No OS abstractions

