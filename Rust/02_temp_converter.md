# 🌡️ Temperature Converter

**Level:** Foundations | **Time:** 1 hour | **Prerequisites:** Functions, ownership basics

## 🎯 Objectives

Convert between temperature scales:
- Functions with return values
- Basic ownership

## 📋 Requirements

- [ ] Celsius to Fahrenheit
- [ ] Fahrenheit to Celsius
- [ ] Kelvin conversions
- [ ] CLI interface

## 📝 Implementation

```rust
use std::io;

fn celsius_to_fahrenheit(c: f64) -> f64 {
    c * 9.0 / 5.0 + 32.0
}

fn fahrenheit_to_celsius(f: f64) -> f64 {
    (f - 32.0) * 5.0 / 9.0
}

fn celsius_to_kelvin(c: f64) -> f64 {
    c + 273.15
}

fn kelvin_to_celsius(k: f64) -> f64 {
    k - 273.15
}

// Generic conversion using traits
trait Temperature {
    fn to_celsius(&self) -> f64;
    fn from_celsius(c: f64) -> Self;
}

#[derive(Debug, Clone, Copy)]
struct Celsius(f64);

#[derive(Debug, Clone, Copy)]
struct Fahrenheit(f64);

#[derive(Debug, Clone, Copy)]
struct Kelvin(f64);

impl Temperature for Celsius {
    fn to_celsius(&self) -> f64 { self.0 }
    fn from_celsius(c: f64) -> Self { Celsius(c) }
}

impl Temperature for Fahrenheit {
    fn to_celsius(&self) -> f64 { (self.0 - 32.0) * 5.0 / 9.0 }
    fn from_celsius(c: f64) -> Self { Fahrenheit(c * 9.0 / 5.0 + 32.0) }
}

impl Temperature for Kelvin {
    fn to_celsius(&self) -> f64 { self.0 - 273.15 }
    fn from_celsius(c: f64) -> Self { Kelvin(c + 273.15) }
}

fn convert<F: Temperature, T: Temperature>(from: F) -> T {
    T::from_celsius(from.to_celsius())
}

fn main() {
    println!("Temperature Converter");
    println!("1. Celsius to Fahrenheit");
    println!("2. Fahrenheit to Celsius");
    println!("3. Celsius to Kelvin");
    println!("Choose option:");

    let mut choice = String::new();
    io::stdin().read_line(&mut choice).unwrap();
    
    println!("Enter temperature:");
    let mut temp = String::new();
    io::stdin().read_line(&mut temp).unwrap();
    let temp: f64 = temp.trim().parse().unwrap();

    let result = match choice.trim() {
        "1" => {
            let f: Fahrenheit = convert(Celsius(temp));
            format!("{}°C = {:.2}°F", temp, f.0)
        }
        "2" => {
            let c: Celsius = convert(Fahrenheit(temp));
            format!("{}°F = {:.2}°C", temp, c.0)
        }
        "3" => {
            let k: Kelvin = convert(Celsius(temp));
            format!("{}°C = {:.2}K", temp, k.0)
        }
        _ => "Invalid choice".to_string(),
    };

    println!("{}", result);
}
```

## 🎓 Key Concepts

- Functions with parameters and returns
- Traits for abstraction
- Newtype pattern (tuple structs)
- Generic functions
- Derive macros (Debug, Clone, Copy)
