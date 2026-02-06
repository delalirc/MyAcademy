# 🦀 Project 10: Markdown to HTML

## Overview
Convert Markdown to HTML using parsing and traits.

## Learning Objectives
- Trait design
- String manipulation
- Recursive parsing
- Builder pattern

## Implementation

```rust
use std::fmt::Write;

#[derive(Debug)]
enum Block {
    Heading(u8, Vec<Inline>),
    Paragraph(Vec<Inline>),
    CodeBlock(String, String),
    UnorderedList(Vec<Vec<Inline>>),
    OrderedList(Vec<Vec<Inline>>),
    Blockquote(Vec<Block>),
    HorizontalRule,
}

#[derive(Debug)]
enum Inline {
    Text(String),
    Bold(Box<Inline>),
    Italic(Box<Inline>),
    Code(String),
    Link(String, String),
    Image(String, String),
}

struct Parser {
    lines: Vec<String>,
    pos: usize,
}

impl Parser {
    fn new(input: &str) -> Self {
        Self {
            lines: input.lines().map(String::from).collect(),
            pos: 0,
        }
    }

    fn parse(&mut self) -> Vec<Block> {
        let mut blocks = Vec::new();
        
        while self.pos < self.lines.len() {
            if let Some(block) = self.parse_block() {
                blocks.push(block);
            }
        }
        
        blocks
    }

    fn parse_block(&mut self) -> Option<Block> {
        self.skip_empty_lines();
        
        if self.pos >= self.lines.len() {
            return None;
        }

        let line = &self.lines[self.pos];

        // Heading
        if line.starts_with('#') {
            return Some(self.parse_heading());
        }

        // Code block
        if line.starts_with("```") {
            return Some(self.parse_code_block());
        }

        // Horizontal rule
        if line.chars().all(|c| c == '-' || c == '*' || c == '_') && line.len() >= 3 {
            self.pos += 1;
            return Some(Block::HorizontalRule);
        }

        // Unordered list
        if line.starts_with("- ") || line.starts_with("* ") {
            return Some(self.parse_unordered_list());
        }

        // Paragraph
        Some(self.parse_paragraph())
    }

    fn parse_heading(&mut self) -> Block {
        let line = &self.lines[self.pos];
        let level = line.chars().take_while(|&c| c == '#').count() as u8;
        let content = line[level..].trim();
        self.pos += 1;
        Block::Heading(level.min(6), self.parse_inline(content))
    }

    fn parse_code_block(&mut self) -> Block {
        let lang = self.lines[self.pos][3..].trim().to_string();
        self.pos += 1;
        
        let mut code = String::new();
        while self.pos < self.lines.len() && !self.lines[self.pos].starts_with("```") {
            if !code.is_empty() {
                code.push('\n');
            }
            code.push_str(&self.lines[self.pos]);
            self.pos += 1;
        }
        self.pos += 1; // Skip closing ```
        
        Block::CodeBlock(lang, code)
    }

    fn parse_unordered_list(&mut self) -> Block {
        let mut items = Vec::new();
        
        while self.pos < self.lines.len() {
            let line = &self.lines[self.pos];
            if line.starts_with("- ") || line.starts_with("* ") {
                items.push(self.parse_inline(&line[2..]));
                self.pos += 1;
            } else {
                break;
            }
        }
        
        Block::UnorderedList(items)
    }

    fn parse_paragraph(&mut self) -> Block {
        let mut content = String::new();
        
        while self.pos < self.lines.len() {
            let line = &self.lines[self.pos];
            if line.is_empty() || line.starts_with('#') || line.starts_with("```") {
                break;
            }
            if !content.is_empty() {
                content.push(' ');
            }
            content.push_str(line);
            self.pos += 1;
        }
        
        Block::Paragraph(self.parse_inline(&content))
    }

    fn parse_inline(&self, text: &str) -> Vec<Inline> {
        let mut result = Vec::new();
        let mut current = String::new();
        let chars: Vec<char> = text.chars().collect();
        let mut i = 0;

        while i < chars.len() {
            match chars[i] {
                '*' if chars.get(i + 1) == Some(&'*') => {
                    if !current.is_empty() {
                        result.push(Inline::Text(current.clone()));
                        current.clear();
                    }
                    // Find closing **
                    if let Some(end) = text[i + 2..].find("**") {
                        let inner = &text[i + 2..i + 2 + end];
                        result.push(Inline::Bold(Box::new(Inline::Text(inner.to_string()))));
                        i += 4 + end;
                        continue;
                    }
                }
                '`' => {
                    if !current.is_empty() {
                        result.push(Inline::Text(current.clone()));
                        current.clear();
                    }
                    if let Some(end) = text[i + 1..].find('`') {
                        let code = &text[i + 1..i + 1 + end];
                        result.push(Inline::Code(code.to_string()));
                        i += 2 + end;
                        continue;
                    }
                }
                _ => current.push(chars[i]),
            }
            i += 1;
        }

        if !current.is_empty() {
            result.push(Inline::Text(current));
        }

        result
    }

    fn skip_empty_lines(&mut self) {
        while self.pos < self.lines.len() && self.lines[self.pos].is_empty() {
            self.pos += 1;
        }
    }
}

fn render_html(blocks: &[Block]) -> String {
    let mut html = String::new();
    
    for block in blocks {
        match block {
            Block::Heading(level, inlines) => {
                write!(html, "<h{level}>{}</h{level}>\n", render_inlines(inlines)).unwrap();
            }
            Block::Paragraph(inlines) => {
                write!(html, "<p>{}</p>\n", render_inlines(inlines)).unwrap();
            }
            Block::CodeBlock(lang, code) => {
                let class = if lang.is_empty() { String::new() } else { format!(" class=\"language-{}\"", lang) };
                write!(html, "<pre><code{}>{}</code></pre>\n", class, html_escape(code)).unwrap();
            }
            Block::UnorderedList(items) => {
                html.push_str("<ul>\n");
                for item in items {
                    write!(html, "  <li>{}</li>\n", render_inlines(item)).unwrap();
                }
                html.push_str("</ul>\n");
            }
            Block::HorizontalRule => html.push_str("<hr>\n"),
            _ => {}
        }
    }
    
    html
}

fn render_inlines(inlines: &[Inline]) -> String {
    inlines.iter().map(|i| match i {
        Inline::Text(t) => html_escape(t),
        Inline::Bold(inner) => format!("<strong>{}</strong>", render_inlines(&[*inner.clone()])),
        Inline::Code(c) => format!("<code>{}</code>", html_escape(c)),
        _ => String::new(),
    }).collect()
}

fn html_escape(s: &str) -> String {
    s.replace('&', "&amp;")
     .replace('<', "&lt;")
     .replace('>', "&gt;")
}

pub fn markdown_to_html(input: &str) -> String {
    let mut parser = Parser::new(input);
    let blocks = parser.parse();
    render_html(&blocks)
}
```

## Key Concepts
- **Enums with data**: Rich AST representation
- **Box for recursion**: `Box<Inline>` for nested structures
- **Trait bounds**: `fmt::Write` for string building
