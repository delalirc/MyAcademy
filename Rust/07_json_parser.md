# 🦀 Project 7: JSON Parser

## Overview
Hand-written JSON parser learning parsing techniques.

## Learning Objectives
- Enums with data
- Recursive data structures
- Pattern matching
- Error handling

## Implementation

```rust
use std::collections::HashMap;

#[derive(Debug, Clone, PartialEq)]
pub enum JsonValue {
    Null,
    Bool(bool),
    Number(f64),
    String(String),
    Array(Vec<JsonValue>),
    Object(HashMap<String, JsonValue>),
}

#[derive(Debug)]
pub struct ParseError {
    message: String,
    position: usize,
}

pub struct Parser {
    input: Vec<char>,
    pos: usize,
}

impl Parser {
    pub fn new(input: &str) -> Self {
        Self {
            input: input.chars().collect(),
            pos: 0,
        }
    }

    pub fn parse(&mut self) -> Result<JsonValue, ParseError> {
        self.skip_whitespace();
        let value = self.parse_value()?;
        self.skip_whitespace();
        
        if self.pos < self.input.len() {
            return Err(self.error("Unexpected characters after value"));
        }
        
        Ok(value)
    }

    fn parse_value(&mut self) -> Result<JsonValue, ParseError> {
        self.skip_whitespace();
        
        match self.peek() {
            Some('n') => self.parse_null(),
            Some('t') | Some('f') => self.parse_bool(),
            Some('"') => self.parse_string().map(JsonValue::String),
            Some('[') => self.parse_array(),
            Some('{') => self.parse_object(),
            Some(c) if c.is_ascii_digit() || c == '-' => self.parse_number(),
            _ => Err(self.error("Unexpected character")),
        }
    }

    fn parse_null(&mut self) -> Result<JsonValue, ParseError> {
        self.expect("null")?;
        Ok(JsonValue::Null)
    }

    fn parse_bool(&mut self) -> Result<JsonValue, ParseError> {
        if self.matches("true") {
            Ok(JsonValue::Bool(true))
        } else if self.matches("false") {
            Ok(JsonValue::Bool(false))
        } else {
            Err(self.error("Expected boolean"))
        }
    }

    fn parse_number(&mut self) -> Result<JsonValue, ParseError> {
        let start = self.pos;
        
        if self.peek() == Some('-') {
            self.advance();
        }
        
        while self.peek().map(|c| c.is_ascii_digit()).unwrap_or(false) {
            self.advance();
        }
        
        if self.peek() == Some('.') {
            self.advance();
            while self.peek().map(|c| c.is_ascii_digit()).unwrap_or(false) {
                self.advance();
            }
        }
        
        let s: String = self.input[start..self.pos].iter().collect();
        s.parse::<f64>()
            .map(JsonValue::Number)
            .map_err(|_| self.error("Invalid number"))
    }

    fn parse_string(&mut self) -> Result<String, ParseError> {
        self.expect("\"")?;
        let mut result = String::new();
        
        while let Some(c) = self.peek() {
            match c {
                '"' => {
                    self.advance();
                    return Ok(result);
                }
                '\\' => {
                    self.advance();
                    match self.advance() {
                        Some('n') => result.push('\n'),
                        Some('t') => result.push('\t'),
                        Some('r') => result.push('\r'),
                        Some('"') => result.push('"'),
                        Some('\\') => result.push('\\'),
                        _ => return Err(self.error("Invalid escape")),
                    }
                }
                _ => {
                    result.push(c);
                    self.advance();
                }
            }
        }
        
        Err(self.error("Unterminated string"))
    }

    fn parse_array(&mut self) -> Result<JsonValue, ParseError> {
        self.expect("[")?;
        self.skip_whitespace();
        
        let mut items = Vec::new();
        
        if self.peek() != Some(']') {
            items.push(self.parse_value()?);
            
            while self.matches(",") {
                items.push(self.parse_value()?);
            }
        }
        
        self.expect("]")?;
        Ok(JsonValue::Array(items))
    }

    fn parse_object(&mut self) -> Result<JsonValue, ParseError> {
        self.expect("{")?;
        self.skip_whitespace();
        
        let mut map = HashMap::new();
        
        if self.peek() != Some('}') {
            let (key, value) = self.parse_member()?;
            map.insert(key, value);
            
            while self.matches(",") {
                let (key, value) = self.parse_member()?;
                map.insert(key, value);
            }
        }
        
        self.expect("}")?;
        Ok(JsonValue::Object(map))
    }

    fn parse_member(&mut self) -> Result<(String, JsonValue), ParseError> {
        self.skip_whitespace();
        let key = self.parse_string()?;
        self.skip_whitespace();
        self.expect(":")?;
        let value = self.parse_value()?;
        Ok((key, value))
    }

    // Helper methods
    fn peek(&self) -> Option<char> {
        self.input.get(self.pos).copied()
    }

    fn advance(&mut self) -> Option<char> {
        let c = self.peek();
        self.pos += 1;
        c
    }

    fn skip_whitespace(&mut self) {
        while self.peek().map(|c| c.is_whitespace()).unwrap_or(false) {
            self.advance();
        }
    }

    fn matches(&mut self, s: &str) -> bool {
        self.skip_whitespace();
        if self.expect(s).is_ok() {
            true
        } else {
            false
        }
    }

    fn expect(&mut self, s: &str) -> Result<(), ParseError> {
        for expected in s.chars() {
            if self.advance() != Some(expected) {
                return Err(self.error(&format!("Expected '{}'", s)));
            }
        }
        Ok(())
    }

    fn error(&self, message: &str) -> ParseError {
        ParseError {
            message: message.to_string(),
            position: self.pos,
        }
    }
}

pub fn parse(input: &str) -> Result<JsonValue, ParseError> {
    Parser::new(input).parse()
}
```

## Key Concepts
- **Recursive enums**: Self-referential data types
- **Pattern matching**: Handle each JSON type
- **Result**: Propagate parse errors
- **Recursive descent**: Top-down parsing
