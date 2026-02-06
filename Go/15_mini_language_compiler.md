# 🔵 Project 15: Compiler for Mini Language

## Overview
Build a compiler for a simple language with lexer, parser, and code generation.

## Learning Objectives
- Lexical analysis
- Recursive descent parsing
- AST construction
- Code generation (Go or bytecode)

## Requirements
1. Variables and arithmetic
2. If/else statements
3. While loops
4. Functions
5. Generate executable output

## Implementation

### Step 1: Token Types
```go
// internal/lexer/token.go
package lexer

type TokenType int

const (
    // Literals
    INT TokenType = iota
    IDENT
    
    // Operators
    PLUS
    MINUS
    STAR
    SLASH
    LT
    GT
    EQ
    NEQ
    ASSIGN
    
    // Delimiters
    LPAREN
    RPAREN
    LBRACE
    RBRACE
    COMMA
    SEMICOLON
    
    // Keywords
    LET
    IF
    ELSE
    WHILE
    FUNC
    RETURN
    
    EOF
)

type Token struct {
    Type    TokenType
    Literal string
    Line    int
    Column  int
}
```

### Step 2: Lexer
```go
// internal/lexer/lexer.go
package lexer

type Lexer struct {
    input   string
    pos     int
    readPos int
    ch      byte
    line    int
    column  int
}

func New(input string) *Lexer {
    l := &Lexer{input: input, line: 1}
    l.readChar()
    return l
}

func (l *Lexer) readChar() {
    if l.readPos >= len(l.input) {
        l.ch = 0
    } else {
        l.ch = l.input[l.readPos]
    }
    l.pos = l.readPos
    l.readPos++
    l.column++
    
    if l.ch == '\n' {
        l.line++
        l.column = 0
    }
}

func (l *Lexer) NextToken() Token {
    l.skipWhitespace()
    
    tok := Token{Line: l.line, Column: l.column}
    
    switch l.ch {
    case '+': tok = l.newToken(PLUS, "+")
    case '-': tok = l.newToken(MINUS, "-")
    case '*': tok = l.newToken(STAR, "*")
    case '/': tok = l.newToken(SLASH, "/")
    case '<': tok = l.newToken(LT, "<")
    case '>': tok = l.newToken(GT, ">")
    case '(': tok = l.newToken(LPAREN, "(")
    case ')': tok = l.newToken(RPAREN, ")")
    case '{': tok = l.newToken(LBRACE, "{")
    case '}': tok = l.newToken(RBRACE, "}")
    case ',': tok = l.newToken(COMMA, ",")
    case ';': tok = l.newToken(SEMICOLON, ";")
    case '=':
        if l.peekChar() == '=' {
            l.readChar()
            tok = l.newToken(EQ, "==")
        } else {
            tok = l.newToken(ASSIGN, "=")
        }
    case 0:
        tok = l.newToken(EOF, "")
    default:
        if isLetter(l.ch) {
            literal := l.readIdentifier()
            tok = Token{Type: lookupIdent(literal), Literal: literal, Line: l.line}
            return tok
        } else if isDigit(l.ch) {
            tok = Token{Type: INT, Literal: l.readNumber(), Line: l.line}
            return tok
        }
    }
    
    l.readChar()
    return tok
}

func lookupIdent(ident string) TokenType {
    keywords := map[string]TokenType{
        "let":    LET,
        "if":     IF,
        "else":   ELSE,
        "while":  WHILE,
        "func":   FUNC,
        "return": RETURN,
    }
    if tok, ok := keywords[ident]; ok {
        return tok
    }
    return IDENT
}
```

### Step 3: AST
```go
// internal/ast/ast.go
package ast

type Node interface {
    node()
}

type Statement interface {
    Node
    statementNode()
}

type Expression interface {
    Node
    expressionNode()
}

// Statements
type LetStatement struct {
    Name  *Identifier
    Value Expression
}

type ReturnStatement struct {
    Value Expression
}

type IfStatement struct {
    Condition   Expression
    Consequence *BlockStatement
    Alternative *BlockStatement
}

type WhileStatement struct {
    Condition Expression
    Body      *BlockStatement
}

type BlockStatement struct {
    Statements []Statement
}

type FunctionDef struct {
    Name       *Identifier
    Parameters []*Identifier
    Body       *BlockStatement
}

// Expressions
type Identifier struct {
    Value string
}

type IntegerLiteral struct {
    Value int64
}

type BinaryExpr struct {
    Left     Expression
    Operator string
    Right    Expression
}

type CallExpr struct {
    Function  Expression
    Arguments []Expression
}

func (s *LetStatement) statementNode()    {}
func (s *ReturnStatement) statementNode() {}
func (s *IfStatement) statementNode()     {}
func (s *WhileStatement) statementNode()  {}
func (s *BlockStatement) statementNode()  {}
func (s *FunctionDef) statementNode()     {}

func (e *Identifier) expressionNode()     {}
func (e *IntegerLiteral) expressionNode() {}
func (e *BinaryExpr) expressionNode()     {}
func (e *CallExpr) expressionNode()       {}
```

### Step 4: Parser
```go
// internal/parser/parser.go
package parser

type Parser struct {
    l         *lexer.Lexer
    curToken  lexer.Token
    peekToken lexer.Token
}

func New(l *lexer.Lexer) *Parser {
    p := &Parser{l: l}
    p.nextToken()
    p.nextToken()
    return p
}

func (p *Parser) Parse() *ast.Program {
    program := &ast.Program{}
    
    for p.curToken.Type != lexer.EOF {
        stmt := p.parseStatement()
        if stmt != nil {
            program.Statements = append(program.Statements, stmt)
        }
        p.nextToken()
    }
    
    return program
}

func (p *Parser) parseStatement() ast.Statement {
    switch p.curToken.Type {
    case lexer.LET:
        return p.parseLetStatement()
    case lexer.RETURN:
        return p.parseReturnStatement()
    case lexer.IF:
        return p.parseIfStatement()
    case lexer.WHILE:
        return p.parseWhileStatement()
    case lexer.FUNC:
        return p.parseFunctionDef()
    default:
        return p.parseExpressionStatement()
    }
}

func (p *Parser) parseLetStatement() *ast.LetStatement {
    p.nextToken() // skip 'let'
    
    name := &ast.Identifier{Value: p.curToken.Literal}
    
    p.expect(lexer.ASSIGN)
    p.nextToken()
    
    value := p.parseExpression(LOWEST)
    
    return &ast.LetStatement{Name: name, Value: value}
}

func (p *Parser) parseExpression(precedence int) ast.Expression {
    left := p.parsePrimary()
    
    for precedence < p.peekPrecedence() {
        p.nextToken()
        left = p.parseBinaryExpr(left)
    }
    
    return left
}

func (p *Parser) parseBinaryExpr(left ast.Expression) ast.Expression {
    expr := &ast.BinaryExpr{
        Left:     left,
        Operator: p.curToken.Literal,
    }
    
    precedence := p.curPrecedence()
    p.nextToken()
    expr.Right = p.parseExpression(precedence)
    
    return expr
}
```

### Step 5: Code Generator
```go
// internal/codegen/codegen.go
package codegen

import (
    "fmt"
    "strings"
    
    "github.com/yourusername/compiler/internal/ast"
)

type Generator struct {
    output strings.Builder
    indent int
}

func (g *Generator) Generate(program *ast.Program) string {
    g.emit("package main\n\n")
    g.emit("import \"fmt\"\n\n")
    
    for _, stmt := range program.Statements {
        g.genStatement(stmt)
    }
    
    return g.output.String()
}

func (g *Generator) genStatement(stmt ast.Statement) {
    switch s := stmt.(type) {
    case *ast.LetStatement:
        g.emitIndent()
        g.emit(fmt.Sprintf("%s := ", s.Name.Value))
        g.genExpression(s.Value)
        g.emit("\n")
        
    case *ast.IfStatement:
        g.emitIndent()
        g.emit("if ")
        g.genExpression(s.Condition)
        g.emit(" {\n")
        g.indent++
        g.genBlock(s.Consequence)
        g.indent--
        g.emitIndent()
        g.emit("}")
        if s.Alternative != nil {
            g.emit(" else {\n")
            g.indent++
            g.genBlock(s.Alternative)
            g.indent--
            g.emitIndent()
            g.emit("}")
        }
        g.emit("\n")
        
    case *ast.FunctionDef:
        g.emit(fmt.Sprintf("func %s(", s.Name.Value))
        for i, param := range s.Parameters {
            if i > 0 {
                g.emit(", ")
            }
            g.emit(param.Value + " int")
        }
        g.emit(") int {\n")
        g.indent++
        g.genBlock(s.Body)
        g.indent--
        g.emit("}\n\n")
    }
}

func (g *Generator) genExpression(expr ast.Expression) {
    switch e := expr.(type) {
    case *ast.IntegerLiteral:
        g.emit(fmt.Sprintf("%d", e.Value))
    case *ast.Identifier:
        g.emit(e.Value)
    case *ast.BinaryExpr:
        g.emit("(")
        g.genExpression(e.Left)
        g.emit(" " + e.Operator + " ")
        g.genExpression(e.Right)
        g.emit(")")
    case *ast.CallExpr:
        g.genExpression(e.Function)
        g.emit("(")
        for i, arg := range e.Arguments {
            if i > 0 {
                g.emit(", ")
            }
            g.genExpression(arg)
        }
        g.emit(")")
    }
}
```

### Step 6: Main
```go
// main.go
package main

import (
    "fmt"
    "os"
    
    "github.com/yourusername/compiler/internal/codegen"
    "github.com/yourusername/compiler/internal/lexer"
    "github.com/yourusername/compiler/internal/parser"
)

func main() {
    input := `
        func add(a, b) {
            return a + b
        }
        
        let x = 10
        let y = 20
        let result = add(x, y)
    `
    
    l := lexer.New(input)
    p := parser.New(l)
    program := p.Parse()
    
    gen := &codegen.Generator{}
    output := gen.Generate(program)
    
    fmt.Println(output)
    os.WriteFile("output.go", []byte(output), 0644)
}
```

## Key Concepts
- **Lexer**: Tokenize source code
- **Parser**: Recursive descent, precedence climbing
- **AST**: Tree representation of code
- **Code generation**: Transform AST to target language
