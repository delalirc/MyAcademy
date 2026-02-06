# 🦀 Project 2: Temperature Converter

## Overview
Convert between Celsius, Fahrenheit, and Kelvin.

## Learning Objectives
- Functions and return values
- Ownership basics
- Enums
- String parsing

## Implementation

```rust
#[derive(Debug, Clone, Copy)]
enum Scale {
    Celsius,
    Fahrenheit,
    Kelvin,
}

struct Temperature {
    value: f64,
    scale: Scale,
}

impl Temperature {
    fn new(value: f64, scale: Scale) -> Self {
        Self { value, scale }
    }

    fn to_celsius(&self) -> f64 {
        match self.scale {
            Scale::Celsius => self.value,
            Scale::Fahrenheit => (self.value - 32.0) * 5.0 / 9.0,
            Scale::Kelvin => self.value - 273.15,
        }
    }

    fn to_fahrenheit(&self) -> f64 {
        match self.scale {
            Scale::Celsius => self.value * 9.0 / 5.0 + 32.0,
            Scale::Fahrenheit => self.value,
            Scale::Kelvin => (self.value - 273.15) * 9.0 / 5.0 + 32.0,
        }
    }

    fn to_kelvin(&self) -> f64 {
        match self.scale {
            Scale::Celsius => self.value + 273.15,
            Scale::Fahrenheit => (self.value - 32.0) * 5.0 / 9.0 + 273.15,
            Scale::Kelvin => self.value,
        }
    }

    fn convert(&self, target: Scale) -> Temperature {
        let value = match target {
            Scale::Celsius => self.to_celsius(),
            Scale::Fahrenheit => self.to_fahrenheit(),
            Scale::Kelvin => self.to_kelvin(),
        };
        Temperature::new(value, target)
    }
}

impl std::fmt::Display for Temperature {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        let unit = match self.scale {
            Scale::Celsius => "°C",
            Scale::Fahrenheit => "°F",
            Scale::Kelvin => "K",
        };
        write!(f, "{:.2}{}", self.value, unit)
    }
}

fn main() {
    let temp = Temperature::new(100.0, Scale::Celsius);
    
    println!("{} = {}", temp, temp.convert(Scale::Fahrenheit));
    println!("{} = {}", temp, temp.convert(Scale::Kelvin));
}
```

## Key Concepts
- **Enums**: Represent different scales
- **`impl` blocks**: Methods on structs
- **`Display` trait**: Custom formatting
- **`match`**: Exhaustive pattern matching
