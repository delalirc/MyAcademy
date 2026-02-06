# 🔵 Project 3: Markdown Parser

## Overview
Build a Markdown to HTML parser with string manipulation and regular expressions.

## Learning Objectives
- String manipulation
- Regular expressions
- Recursive parsing
- Builder patterns

## Requirements
1. Parse headers, bold, italic
2. Parse lists and code blocks
3. Parse links and images
4. Generate valid HTML

## Implementation

### Step 1: Token Types
```go
// internal/markdown/token.go
package markdown

type TokenType int

const (
    Text TokenType = iota
    Header
    Bold
    Italic
    Code
    CodeBlock
    Link
    Image
    ListItem
    Paragraph
    LineBreak
)

type Token struct {
    Type     TokenType
    Content  string
    Level    int    // For headers (1-6)
    URL      string // For links/images
    Alt      string // For images
}
```

### Step 2: Lexer
```go
// internal/markdown/lexer.go
package markdown

import (
    "regexp"
    "strings"
)

var (
    headerRegex    = regexp.MustCompile(`^(#{1,6})\s+(.+)$`)
    boldRegex      = regexp.MustCompile(`\*\*(.+?)\*\*`)
    italicRegex    = regexp.MustCompile(`\*(.+?)\*`)
    codeRegex      = regexp.MustCompile("`([^`]+)`")
    linkRegex      = regexp.MustCompile(`\[([^\]]+)\]\(([^)]+)\)`)
    imageRegex     = regexp.MustCompile(`!\[([^\]]*)\]\(([^)]+)\)`)
    listItemRegex  = regexp.MustCompile(`^[-*+]\s+(.+)$`)
    codeBlockStart = regexp.MustCompile("^```(\\w*)$")
)

type Lexer struct {
    lines []string
    pos   int
}

func NewLexer(input string) *Lexer {
    return &Lexer{
        lines: strings.Split(input, "\n"),
        pos:   0,
    }
}

func (l *Lexer) Tokenize() []Token {
    var tokens []Token
    
    for l.pos < len(l.lines) {
        line := l.lines[l.pos]
        
        // Empty line
        if strings.TrimSpace(line) == "" {
            tokens = append(tokens, Token{Type: LineBreak})
            l.pos++
            continue
        }
        
        // Code block
        if matches := codeBlockStart.FindStringSubmatch(line); matches != nil {
            token := l.parseCodeBlock()
            tokens = append(tokens, token)
            continue
        }
        
        // Header
        if matches := headerRegex.FindStringSubmatch(line); matches != nil {
            tokens = append(tokens, Token{
                Type:    Header,
                Level:   len(matches[1]),
                Content: matches[2],
            })
            l.pos++
            continue
        }
        
        // List item
        if matches := listItemRegex.FindStringSubmatch(line); matches != nil {
            tokens = append(tokens, Token{
                Type:    ListItem,
                Content: matches[1],
            })
            l.pos++
            continue
        }
        
        // Paragraph
        tokens = append(tokens, Token{
            Type:    Paragraph,
            Content: line,
        })
        l.pos++
    }
    
    return tokens
}

func (l *Lexer) parseCodeBlock() Token {
    l.pos++ // Skip opening ```
    
    var content strings.Builder
    for l.pos < len(l.lines) {
        line := l.lines[l.pos]
        if strings.TrimSpace(line) == "```" {
            l.pos++
            break
        }
        if content.Len() > 0 {
            content.WriteString("\n")
        }
        content.WriteString(line)
        l.pos++
    }
    
    return Token{
        Type:    CodeBlock,
        Content: content.String(),
    }
}
```

### Step 3: Parser/Renderer
```go
// internal/markdown/parser.go
package markdown

import (
    "fmt"
    "html"
    "strings"
)

type Parser struct{}

func NewParser() *Parser {
    return &Parser{}
}

func (p *Parser) Parse(input string) string {
    lexer := NewLexer(input)
    tokens := lexer.Tokenize()
    
    var output strings.Builder
    inList := false
    
    for i, token := range tokens {
        // Handle list grouping
        if token.Type == ListItem && !inList {
            output.WriteString("<ul>\n")
            inList = true
        } else if token.Type != ListItem && inList {
            output.WriteString("</ul>\n")
            inList = false
        }
        
        output.WriteString(p.renderToken(token))
        
        // Close list at end
        if i == len(tokens)-1 && inList {
            output.WriteString("</ul>\n")
        }
    }
    
    return output.String()
}

func (p *Parser) renderToken(token Token) string {
    switch token.Type {
    case Header:
        content := p.parseInline(token.Content)
        return fmt.Sprintf("<h%d>%s</h%d>\n", token.Level, content, token.Level)
    
    case Paragraph:
        content := p.parseInline(token.Content)
        return fmt.Sprintf("<p>%s</p>\n", content)
    
    case ListItem:
        content := p.parseInline(token.Content)
        return fmt.Sprintf("  <li>%s</li>\n", content)
    
    case CodeBlock:
        escaped := html.EscapeString(token.Content)
        return fmt.Sprintf("<pre><code>%s</code></pre>\n", escaped)
    
    case LineBreak:
        return ""
    
    default:
        return ""
    }
}

func (p *Parser) parseInline(text string) string {
    // Order matters: images before links, bold before italic
    
    // Images: ![alt](url)
    text = imageRegex.ReplaceAllString(text, `<img src="$2" alt="$1">`)
    
    // Links: [text](url)
    text = linkRegex.ReplaceAllString(text, `<a href="$2">$1</a>`)
    
    // Inline code: `code`
    text = codeRegex.ReplaceAllString(text, `<code>$1</code>`)
    
    // Bold: **text**
    text = boldRegex.ReplaceAllString(text, `<strong>$1</strong>`)
    
    // Italic: *text*
    text = italicRegex.ReplaceAllString(text, `<em>$1</em>`)
    
    return text
}
```

### Step 4: Main
```go
// main.go
package main

import (
    "fmt"
    "os"
    
    "github.com/yourusername/markdown/internal/markdown"
)

func main() {
    input := `# Hello World

This is a **bold** and *italic* text with \`inline code\`.

## Features

- First item
- Second item with [link](https://example.com)
- Third item

\`\`\`go
func main() {
    fmt.Println("Hello")
}
\`\`\`

![Go Logo](https://golang.org/logo.png)
`
    
    parser := markdown.NewParser()
    html := parser.Parse(input)
    
    fmt.Println(html)
}
```

## Output
```html
<h1>Hello World</h1>
<p>This is a <strong>bold</strong> and <em>italic</em> text with <code>inline code</code>.</p>
<h2>Features</h2>
<ul>
  <li>First item</li>
  <li>Second item with <a href="https://example.com">link</a></li>
  <li>Third item</li>
</ul>
<pre><code>func main() {
    fmt.Println("Hello")
}</code></pre>
<p><img src="https://golang.org/logo.png" alt="Go Logo"></p>
```

## Key Concepts
- **Regex**: `regexp.MustCompile` for pattern matching
- **String builder**: `strings.Builder` for efficient concatenation
- **State machine**: Tracking list state for grouping
