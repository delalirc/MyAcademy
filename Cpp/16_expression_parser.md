# ⚡ Project 16: Expression Parser

## Overview
Build a math expression parser with operator precedence.

## Learning Objectives
- Lexical analysis (tokenization)
- Recursive descent parsing
- Operator precedence
- AST construction

## Implementation

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <memory>
#include <cctype>
#include <cmath>
#include <stdexcept>
#include <map>
#include <functional>

// Token types
enum class TokenType {
    Number, Identifier,
    Plus, Minus, Star, Slash, Caret, Percent,
    LParen, RParen, Comma,
    End
};

struct Token {
    TokenType type;
    std::string value;
    double number;
};

// Lexer
class Lexer {
    std::string input;
    size_t pos = 0;
    
public:
    Lexer(const std::string& s) : input(s) {}
    
    Token nextToken() {
        skipWhitespace();
        
        if (pos >= input.size()) {
            return {TokenType::End, "", 0};
        }
        
        char c = input[pos];
        
        if (std::isdigit(c) || c == '.') return readNumber();
        if (std::isalpha(c) || c == '_') return readIdentifier();
        
        pos++;
        switch (c) {
            case '+': return {TokenType::Plus, "+", 0};
            case '-': return {TokenType::Minus, "-", 0};
            case '*': return {TokenType::Star, "*", 0};
            case '/': return {TokenType::Slash, "/", 0};
            case '^': return {TokenType::Caret, "^", 0};
            case '%': return {TokenType::Percent, "%", 0};
            case '(': return {TokenType::LParen, "(", 0};
            case ')': return {TokenType::RParen, ")", 0};
            case ',': return {TokenType::Comma, ",", 0};
            default: throw std::runtime_error("Unknown character: " + std::string(1, c));
        }
    }
    
private:
    void skipWhitespace() {
        while (pos < input.size() && std::isspace(input[pos])) pos++;
    }
    
    Token readNumber() {
        size_t start = pos;
        while (pos < input.size() && (std::isdigit(input[pos]) || input[pos] == '.')) {
            pos++;
        }
        std::string num = input.substr(start, pos - start);
        return {TokenType::Number, num, std::stod(num)};
    }
    
    Token readIdentifier() {
        size_t start = pos;
        while (pos < input.size() && (std::isalnum(input[pos]) || input[pos] == '_')) {
            pos++;
        }
        return {TokenType::Identifier, input.substr(start, pos - start), 0};
    }
};

// AST nodes
struct Expr {
    virtual ~Expr() = default;
    virtual double eval(const std::map<std::string, double>& vars) const = 0;
    virtual std::string toString() const = 0;
};

struct NumberExpr : Expr {
    double value;
    NumberExpr(double v) : value(v) {}
    
    double eval(const std::map<std::string, double>&) const override {
        return value;
    }
    
    std::string toString() const override {
        return std::to_string(value);
    }
};

struct VariableExpr : Expr {
    std::string name;
    VariableExpr(const std::string& n) : name(n) {}
    
    double eval(const std::map<std::string, double>& vars) const override {
        auto it = vars.find(name);
        if (it == vars.end()) throw std::runtime_error("Unknown variable: " + name);
        return it->second;
    }
    
    std::string toString() const override { return name; }
};

struct BinaryExpr : Expr {
    char op;
    std::unique_ptr<Expr> left, right;
    
    BinaryExpr(char o, std::unique_ptr<Expr> l, std::unique_ptr<Expr> r)
        : op(o), left(std::move(l)), right(std::move(r)) {}
    
    double eval(const std::map<std::string, double>& vars) const override {
        double l = left->eval(vars);
        double r = right->eval(vars);
        switch (op) {
            case '+': return l + r;
            case '-': return l - r;
            case '*': return l * r;
            case '/': return l / r;
            case '^': return std::pow(l, r);
            case '%': return std::fmod(l, r);
            default: throw std::runtime_error("Unknown operator");
        }
    }
    
    std::string toString() const override {
        return "(" + left->toString() + " " + op + " " + right->toString() + ")";
    }
};

struct UnaryExpr : Expr {
    char op;
    std::unique_ptr<Expr> operand;
    
    UnaryExpr(char o, std::unique_ptr<Expr> e) : op(o), operand(std::move(e)) {}
    
    double eval(const std::map<std::string, double>& vars) const override {
        double v = operand->eval(vars);
        if (op == '-') return -v;
        return v;
    }
    
    std::string toString() const override {
        return std::string("(") + op + operand->toString() + ")";
    }
};

struct FunctionExpr : Expr {
    std::string name;
    std::vector<std::unique_ptr<Expr>> args;
    
    FunctionExpr(const std::string& n, std::vector<std::unique_ptr<Expr>> a)
        : name(n), args(std::move(a)) {}
    
    double eval(const std::map<std::string, double>& vars) const override {
        static const std::map<std::string, std::function<double(double)>> funcs1 = {
            {"sin", std::sin}, {"cos", std::cos}, {"tan", std::tan},
            {"sqrt", std::sqrt}, {"log", std::log}, {"exp", std::exp},
            {"abs", std::abs}, {"floor", std::floor}, {"ceil", std::ceil}
        };
        
        if (args.size() == 1) {
            auto it = funcs1.find(name);
            if (it != funcs1.end()) {
                return it->second(args[0]->eval(vars));
            }
        }
        
        if (name == "max" && args.size() == 2) {
            return std::max(args[0]->eval(vars), args[1]->eval(vars));
        }
        if (name == "min" && args.size() == 2) {
            return std::min(args[0]->eval(vars), args[1]->eval(vars));
        }
        if (name == "pow" && args.size() == 2) {
            return std::pow(args[0]->eval(vars), args[1]->eval(vars));
        }
        
        throw std::runtime_error("Unknown function: " + name);
    }
    
    std::string toString() const override {
        std::string s = name + "(";
        for (size_t i = 0; i < args.size(); i++) {
            if (i > 0) s += ", ";
            s += args[i]->toString();
        }
        return s + ")";
    }
};

// Parser with operator precedence
class Parser {
    Lexer lexer;
    Token current;
    
public:
    Parser(const std::string& input) : lexer(input) {
        current = lexer.nextToken();
    }
    
    std::unique_ptr<Expr> parse() {
        auto expr = parseExpression(0);
        if (current.type != TokenType::End) {
            throw std::runtime_error("Unexpected token after expression");
        }
        return expr;
    }

private:
    void advance() {
        current = lexer.nextToken();
    }
    
    int getPrecedence(TokenType type) {
        switch (type) {
            case TokenType::Plus:
            case TokenType::Minus: return 1;
            case TokenType::Star:
            case TokenType::Slash:
            case TokenType::Percent: return 2;
            case TokenType::Caret: return 3;
            default: return 0;
        }
    }
    
    bool isRightAssociative(TokenType type) {
        return type == TokenType::Caret;
    }
    
    std::unique_ptr<Expr> parseExpression(int minPrec) {
        auto left = parsePrimary();
        
        while (true) {
            int prec = getPrecedence(current.type);
            if (prec < minPrec) break;
            
            char op = current.value[0];
            advance();
            
            int nextPrec = isRightAssociative(current.type) ? prec : prec + 1;
            auto right = parseExpression(nextPrec);
            
            left = std::make_unique<BinaryExpr>(op, std::move(left), std::move(right));
        }
        
        return left;
    }
    
    std::unique_ptr<Expr> parsePrimary() {
        // Unary minus/plus
        if (current.type == TokenType::Minus || current.type == TokenType::Plus) {
            char op = current.value[0];
            advance();
            return std::make_unique<UnaryExpr>(op, parsePrimary());
        }
        
        // Number
        if (current.type == TokenType::Number) {
            auto expr = std::make_unique<NumberExpr>(current.number);
            advance();
            return expr;
        }
        
        // Identifier (variable or function)
        if (current.type == TokenType::Identifier) {
            std::string name = current.value;
            advance();
            
            // Function call
            if (current.type == TokenType::LParen) {
                advance();
                std::vector<std::unique_ptr<Expr>> args;
                
                if (current.type != TokenType::RParen) {
                    args.push_back(parseExpression(0));
                    while (current.type == TokenType::Comma) {
                        advance();
                        args.push_back(parseExpression(0));
                    }
                }
                
                if (current.type != TokenType::RParen) {
                    throw std::runtime_error("Expected ')'");
                }
                advance();
                
                return std::make_unique<FunctionExpr>(name, std::move(args));
            }
            
            // Variable
            return std::make_unique<VariableExpr>(name);
        }
        
        // Parenthesized expression
        if (current.type == TokenType::LParen) {
            advance();
            auto expr = parseExpression(0);
            if (current.type != TokenType::RParen) {
                throw std::runtime_error("Expected ')'");
            }
            advance();
            return expr;
        }
        
        throw std::runtime_error("Unexpected token: " + current.value);
    }
};

double evaluate(const std::string& expr, 
                const std::map<std::string, double>& vars = {}) {
    Parser parser(expr);
    auto ast = parser.parse();
    return ast->eval(vars);
}

int main() {
    std::cout << "Expression Parser Demo\n\n";
    
    std::vector<std::string> expressions = {
        "2 + 3 * 4",
        "(2 + 3) * 4",
        "2 ^ 3 ^ 2",
        "-5 + 3",
        "sqrt(16) + pow(2, 3)",
        "sin(3.14159 / 2)",
        "max(10, 20) * min(3, 5)"
    };
    
    for (const auto& expr : expressions) {
        try {
            double result = evaluate(expr);
            std::cout << expr << " = " << result << "\n";
        } catch (const std::exception& e) {
            std::cout << expr << " ERROR: " << e.what() << "\n";
        }
    }
    
    // With variables
    std::cout << "\nWith variables (x=5, y=3):\n";
    std::map<std::string, double> vars = {{"x", 5}, {"y", 3}};
    
    std::vector<std::string> varExprs = {
        "x + y",
        "x * y - 2",
        "sqrt(x^2 + y^2)"
    };
    
    for (const auto& expr : varExprs) {
        double result = evaluate(expr, vars);
        std::cout << expr << " = " << result << "\n";
    }
    
    return 0;
}
```

## Key Concepts
- **Tokenization**: Convert string to tokens
- **Pratt parsing**: Operator precedence handling
- **AST**: Tree representation of expression
- **Recursive descent**: Top-down parsing
