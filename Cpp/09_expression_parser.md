# ⚡ Project 9: Expression Parser

## Overview
Parse and evaluate mathematical expressions using stacks and OOP.

## Learning Objectives
- Stack data structure
- OOP with inheritance
- Operator precedence
- Recursive descent parsing

## Implementation

```cpp
#include <iostream>
#include <stack>
#include <string>
#include <memory>
#include <cctype>
#include <cmath>
#include <stdexcept>
#include <map>

// AST Nodes
class ASTNode {
public:
    virtual ~ASTNode() = default;
    virtual double evaluate() const = 0;
    virtual void print(int indent = 0) const = 0;
};

class NumberNode : public ASTNode {
    double value;
public:
    NumberNode(double v) : value(v) {}
    double evaluate() const override { return value; }
    void print(int indent = 0) const override {
        std::cout << std::string(indent, ' ') << value << "\n";
    }
};

class BinaryOpNode : public ASTNode {
    char op;
    std::unique_ptr<ASTNode> left;
    std::unique_ptr<ASTNode> right;
public:
    BinaryOpNode(char o, std::unique_ptr<ASTNode> l, std::unique_ptr<ASTNode> r)
        : op(o), left(std::move(l)), right(std::move(r)) {}
    
    double evaluate() const override {
        double l = left->evaluate();
        double r = right->evaluate();
        
        switch (op) {
            case '+': return l + r;
            case '-': return l - r;
            case '*': return l * r;
            case '/': 
                if (r == 0) throw std::runtime_error("Division by zero");
                return l / r;
            case '^': return std::pow(l, r);
            default: throw std::runtime_error("Unknown operator");
        }
    }
    
    void print(int indent = 0) const override {
        std::cout << std::string(indent, ' ') << op << "\n";
        left->print(indent + 2);
        right->print(indent + 2);
    }
};

class UnaryOpNode : public ASTNode {
    char op;
    std::unique_ptr<ASTNode> operand;
public:
    UnaryOpNode(char o, std::unique_ptr<ASTNode> n)
        : op(o), operand(std::move(n)) {}
    
    double evaluate() const override {
        double val = operand->evaluate();
        return op == '-' ? -val : val;
    }
    
    void print(int indent = 0) const override {
        std::cout << std::string(indent, ' ') << "unary " << op << "\n";
        operand->print(indent + 2);
    }
};

// Parser
class Parser {
    std::string input;
    size_t pos;
    
    char peek() const {
        skipWhitespace();
        return pos < input.size() ? input[pos] : '\0';
    }
    
    char advance() {
        skipWhitespace();
        return pos < input.size() ? input[pos++] : '\0';
    }
    
    void skipWhitespace() const {
        while (pos < input.size() && std::isspace(input[pos])) {
            const_cast<size_t&>(pos)++;
        }
    }
    
    // Grammar:
    // expression := term (('+' | '-') term)*
    // term := factor (('*' | '/') factor)*
    // factor := base ('^' factor)?
    // base := NUMBER | '(' expression ')' | '-' base
    
    std::unique_ptr<ASTNode> parseExpression() {
        auto left = parseTerm();
        
        while (peek() == '+' || peek() == '-') {
            char op = advance();
            auto right = parseTerm();
            left = std::make_unique<BinaryOpNode>(op, std::move(left), std::move(right));
        }
        
        return left;
    }
    
    std::unique_ptr<ASTNode> parseTerm() {
        auto left = parseFactor();
        
        while (peek() == '*' || peek() == '/') {
            char op = advance();
            auto right = parseFactor();
            left = std::make_unique<BinaryOpNode>(op, std::move(left), std::move(right));
        }
        
        return left;
    }
    
    std::unique_ptr<ASTNode> parseFactor() {
        auto base = parseBase();
        
        if (peek() == '^') {
            advance();
            auto exp = parseFactor();  // Right associative
            return std::make_unique<BinaryOpNode>('^', std::move(base), std::move(exp));
        }
        
        return base;
    }
    
    std::unique_ptr<ASTNode> parseBase() {
        if (peek() == '-') {
            advance();
            return std::make_unique<UnaryOpNode>('-', parseBase());
        }
        
        if (peek() == '(') {
            advance();
            auto expr = parseExpression();
            if (advance() != ')') {
                throw std::runtime_error("Expected ')'");
            }
            return expr;
        }
        
        return parseNumber();
    }
    
    std::unique_ptr<ASTNode> parseNumber() {
        skipWhitespace();
        size_t start = pos;
        
        while (pos < input.size() && (std::isdigit(input[pos]) || input[pos] == '.')) {
            pos++;
        }
        
        if (start == pos) {
            throw std::runtime_error("Expected number at position " + std::to_string(pos));
        }
        
        double value = std::stod(input.substr(start, pos - start));
        return std::make_unique<NumberNode>(value);
    }

public:
    std::unique_ptr<ASTNode> parse(const std::string& expr) {
        input = expr;
        pos = 0;
        
        auto result = parseExpression();
        
        if (pos < input.size()) {
            throw std::runtime_error("Unexpected character at position " + std::to_string(pos));
        }
        
        return result;
    }
};

int main() {
    Parser parser;
    std::string input;
    
    std::cout << "Expression Calculator\n";
    std::cout << "Operators: + - * / ^ ()\n";
    std::cout << "Enter 'q' to quit\n\n";
    
    while (true) {
        std::cout << "> ";
        std::getline(std::cin, input);
        
        if (input == "q" || input == "quit") break;
        if (input.empty()) continue;
        
        try {
            auto ast = parser.parse(input);
            
            std::cout << "AST:\n";
            ast->print();
            
            double result = ast->evaluate();
            std::cout << "= " << result << "\n\n";
        } catch (const std::exception& e) {
            std::cerr << "Error: " << e.what() << "\n\n";
        }
    }
    
    return 0;
}
```

## Key Concepts
- **Inheritance**: `ASTNode` base class with virtual methods
- **unique_ptr**: Ownership of AST nodes
- **Recursive descent**: Top-down parsing
- **Operator precedence**: Grammar rules encode precedence
