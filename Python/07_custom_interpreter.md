# 🐍 Project 7: Custom Interpreter

## Overview
Build a complete interpreter for a simple programming language with lexer, parser, AST, and bytecode execution.

## Learning Objectives
- Implement lexical analysis (tokenization)
- Build recursive descent parser
- Design abstract syntax trees
- Generate and execute bytecode
- Handle scopes and environments

## Requirements

### Language Features
1. Variables and assignments
2. Arithmetic and boolean expressions
3. If/else conditionals
4. While loops and for loops
5. Functions with parameters
6. Print statement
7. Basic data types (int, float, string, bool)

### Technical
- Hand-written lexer (no regex)
- Recursive descent parser
- Tree-walking interpreter OR bytecode VM
- Error reporting with line numbers

## Project Structure
```
minilang/
├── lexer.py       # Tokenization
├── parser.py      # AST generation
├── ast_nodes.py   # AST node definitions
├── interpreter.py # Tree-walking eval
├── compiler.py    # Bytecode compiler
├── vm.py          # Virtual machine
└── repl.py        # Interactive shell
```

## Implementation Guide

### Step 1: Lexer
```python
from enum import Enum, auto
from dataclasses import dataclass

class TokenType(Enum):
    NUMBER = auto()
    STRING = auto()
    IDENTIFIER = auto()
    PLUS = auto()
    MINUS = auto()
    STAR = auto()
    SLASH = auto()
    EQUALS = auto()
    LPAREN = auto()
    RPAREN = auto()
    IF = auto()
    ELSE = auto()
    WHILE = auto()
    DEF = auto()
    RETURN = auto()
    EOF = auto()

@dataclass
class Token:
    type: TokenType
    value: any
    line: int

class Lexer:
    KEYWORDS = {'if': TokenType.IF, 'else': TokenType.ELSE, 
                'while': TokenType.WHILE, 'def': TokenType.DEF,
                'return': TokenType.RETURN}
    
    def __init__(self, source: str):
        self.source = source
        self.pos = 0
        self.line = 1
    
    def tokenize(self):
        tokens = []
        while self.pos < len(self.source):
            char = self.source[self.pos]
            
            if char.isspace():
                if char == '\n': self.line += 1
                self.pos += 1
            elif char.isdigit():
                tokens.append(self._number())
            elif char.isalpha():
                tokens.append(self._identifier())
            elif char == '+':
                tokens.append(Token(TokenType.PLUS, '+', self.line))
                self.pos += 1
            # ... more operators
        
        tokens.append(Token(TokenType.EOF, None, self.line))
        return tokens
    
    def _number(self):
        start = self.pos
        while self.pos < len(self.source) and self.source[self.pos].isdigit():
            self.pos += 1
        return Token(TokenType.NUMBER, int(self.source[start:self.pos]), self.line)
```

### Step 2: AST Nodes
```python
from dataclasses import dataclass
from typing import List, Optional

@dataclass
class Expr:
    pass

@dataclass
class BinaryOp(Expr):
    left: Expr
    op: str
    right: Expr

@dataclass
class Number(Expr):
    value: float

@dataclass
class Variable(Expr):
    name: str

@dataclass
class Assignment(Expr):
    name: str
    value: Expr

@dataclass
class FunctionDef:
    name: str
    params: List[str]
    body: List['Stmt']

@dataclass
class FunctionCall(Expr):
    name: str
    args: List[Expr]

@dataclass
class IfStmt:
    condition: Expr
    then_branch: List['Stmt']
    else_branch: Optional[List['Stmt']]
```

### Step 3: Parser
```python
class Parser:
    def __init__(self, tokens):
        self.tokens = tokens
        self.pos = 0
    
    def parse(self):
        statements = []
        while not self._is_at_end():
            statements.append(self._statement())
        return statements
    
    def _statement(self):
        if self._match(TokenType.IF):
            return self._if_statement()
        if self._match(TokenType.DEF):
            return self._function_def()
        return self._expression_statement()
    
    def _expression(self):
        return self._assignment()
    
    def _assignment(self):
        expr = self._equality()
        if self._match(TokenType.EQUALS):
            value = self._assignment()
            if isinstance(expr, Variable):
                return Assignment(expr.name, value)
        return expr
    
    def _equality(self):
        left = self._term()
        while self._match(TokenType.PLUS, TokenType.MINUS):
            op = self.tokens[self.pos - 1].value
            right = self._term()
            left = BinaryOp(left, op, right)
        return left
    
    def _term(self):
        left = self._primary()
        while self._match(TokenType.STAR, TokenType.SLASH):
            op = self.tokens[self.pos - 1].value
            right = self._primary()
            left = BinaryOp(left, op, right)
        return left
    
    def _primary(self):
        if self._match(TokenType.NUMBER):
            return Number(self.tokens[self.pos - 1].value)
        if self._match(TokenType.IDENTIFIER):
            return Variable(self.tokens[self.pos - 1].value)
        raise SyntaxError(f"Unexpected token at line {self._current().line}")
```

### Step 4: Tree-Walking Interpreter
```python
class Environment:
    def __init__(self, parent=None):
        self.values = {}
        self.parent = parent
    
    def get(self, name):
        if name in self.values:
            return self.values[name]
        if self.parent:
            return self.parent.get(name)
        raise NameError(f"Undefined variable: {name}")
    
    def set(self, name, value):
        self.values[name] = value

class Interpreter:
    def __init__(self):
        self.env = Environment()
        self.functions = {}
    
    def interpret(self, statements):
        for stmt in statements:
            self._execute(stmt)
    
    def _execute(self, stmt):
        if isinstance(stmt, FunctionDef):
            self.functions[stmt.name] = stmt
        elif isinstance(stmt, IfStmt):
            if self._evaluate(stmt.condition):
                for s in stmt.then_branch:
                    self._execute(s)
            elif stmt.else_branch:
                for s in stmt.else_branch:
                    self._execute(s)
        else:
            self._evaluate(stmt)
    
    def _evaluate(self, expr):
        if isinstance(expr, Number):
            return expr.value
        if isinstance(expr, Variable):
            return self.env.get(expr.name)
        if isinstance(expr, Assignment):
            value = self._evaluate(expr.value)
            self.env.set(expr.name, value)
            return value
        if isinstance(expr, BinaryOp):
            left = self._evaluate(expr.left)
            right = self._evaluate(expr.right)
            if expr.op == '+': return left + right
            if expr.op == '-': return left - right
            if expr.op == '*': return left * right
            if expr.op == '/': return left / right
        if isinstance(expr, FunctionCall):
            func = self.functions[expr.name]
            args = [self._evaluate(a) for a in expr.args]
            return self._call(func, args)
```

## Example Language
```
def factorial(n)
    if n <= 1
        return 1
    else
        return n * factorial(n - 1)
    end
end

result = factorial(5)
print(result)
```

## Extensions
1. Bytecode compilation and VM
2. Closures and lexical scoping
3. Classes and objects
4. Standard library
5. Garbage collection
