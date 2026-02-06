# ⚡ Project 25: Compiler Frontend

## Overview
Build a compiler frontend with lexer, parser, and AST.

## Learning Objectives
- Lexical analysis
- Recursive descent parsing
- Abstract syntax trees
- Semantic analysis basics

## Implementation

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <memory>
#include <unordered_map>
#include <variant>
#include <sstream>

// ============= LEXER =============

enum class TokenType {
    // Literals
    Integer, Float, String, Identifier,
    
    // Keywords
    Let, Fn, If, Else, While, Return, True, False,
    
    // Operators
    Plus, Minus, Star, Slash, Percent,
    Eq, Ne, Lt, Le, Gt, Ge,
    Assign, And, Or, Not,
    
    // Delimiters
    LParen, RParen, LBrace, RBrace, LBracket, RBracket,
    Comma, Semicolon, Colon, Arrow,
    
    // Special
    Eof, Error
};

struct Token {
    TokenType type;
    std::string value;
    int line, col;
};

class Lexer {
    std::string source;
    size_t pos = 0;
    int line = 1, col = 1;
    
    static const std::unordered_map<std::string, TokenType> keywords;
    
public:
    Lexer(const std::string& src) : source(src) {}
    
    std::vector<Token> tokenize() {
        std::vector<Token> tokens;
        
        while (pos < source.size()) {
            skipWhitespace();
            if (pos >= source.size()) break;
            
            tokens.push_back(nextToken());
        }
        
        tokens.push_back({TokenType::Eof, "", line, col});
        return tokens;
    }

private:
    char peek(int ahead = 0) const {
        return pos + ahead < source.size() ? source[pos + ahead] : '\0';
    }
    
    char advance() {
        char c = source[pos++];
        if (c == '\n') { line++; col = 1; }
        else { col++; }
        return c;
    }
    
    void skipWhitespace() {
        while (pos < source.size()) {
            if (std::isspace(peek())) {
                advance();
            } else if (peek() == '/' && peek(1) == '/') {
                while (peek() != '\n' && peek() != '\0') advance();
            } else {
                break;
            }
        }
    }
    
    Token nextToken() {
        int startLine = line, startCol = col;
        char c = peek();
        
        if (std::isdigit(c)) return number(startLine, startCol);
        if (std::isalpha(c) || c == '_') return identifier(startLine, startCol);
        if (c == '"') return string(startLine, startCol);
        
        return symbol(startLine, startCol);
    }
    
    Token number(int ln, int cl) {
        std::string num;
        bool isFloat = false;
        
        while (std::isdigit(peek()) || peek() == '.') {
            if (peek() == '.') {
                if (isFloat) break;
                isFloat = true;
            }
            num += advance();
        }
        
        return {isFloat ? TokenType::Float : TokenType::Integer, num, ln, cl};
    }
    
    Token identifier(int ln, int cl) {
        std::string id;
        while (std::isalnum(peek()) || peek() == '_') {
            id += advance();
        }
        
        auto it = keywords.find(id);
        if (it != keywords.end()) {
            return {it->second, id, ln, cl};
        }
        
        return {TokenType::Identifier, id, ln, cl};
    }
    
    Token string(int ln, int cl) {
        advance();  // consume opening "
        std::string str;
        
        while (peek() != '"' && peek() != '\0') {
            if (peek() == '\\') {
                advance();
                switch (peek()) {
                    case 'n': str += '\n'; break;
                    case 't': str += '\t'; break;
                    default: str += peek();
                }
                advance();
            } else {
                str += advance();
            }
        }
        
        if (peek() == '"') advance();
        return {TokenType::String, str, ln, cl};
    }
    
    Token symbol(int ln, int cl) {
        char c = advance();
        
        switch (c) {
            case '+': return {TokenType::Plus, "+", ln, cl};
            case '-': 
                if (peek() == '>') { advance(); return {TokenType::Arrow, "->", ln, cl}; }
                return {TokenType::Minus, "-", ln, cl};
            case '*': return {TokenType::Star, "*", ln, cl};
            case '/': return {TokenType::Slash, "/", ln, cl};
            case '%': return {TokenType::Percent, "%", ln, cl};
            case '(': return {TokenType::LParen, "(", ln, cl};
            case ')': return {TokenType::RParen, ")", ln, cl};
            case '{': return {TokenType::LBrace, "{", ln, cl};
            case '}': return {TokenType::RBrace, "}", ln, cl};
            case '[': return {TokenType::LBracket, "[", ln, cl};
            case ']': return {TokenType::RBracket, "]", ln, cl};
            case ',': return {TokenType::Comma, ",", ln, cl};
            case ';': return {TokenType::Semicolon, ";", ln, cl};
            case ':': return {TokenType::Colon, ":", ln, cl};
            case '=':
                if (peek() == '=') { advance(); return {TokenType::Eq, "==", ln, cl}; }
                return {TokenType::Assign, "=", ln, cl};
            case '!':
                if (peek() == '=') { advance(); return {TokenType::Ne, "!=", ln, cl}; }
                return {TokenType::Not, "!", ln, cl};
            case '<':
                if (peek() == '=') { advance(); return {TokenType::Le, "<=", ln, cl}; }
                return {TokenType::Lt, "<", ln, cl};
            case '>':
                if (peek() == '=') { advance(); return {TokenType::Ge, ">=", ln, cl}; }
                return {TokenType::Gt, ">", ln, cl};
            case '&':
                if (peek() == '&') { advance(); return {TokenType::And, "&&", ln, cl}; }
                break;
            case '|':
                if (peek() == '|') { advance(); return {TokenType::Or, "||", ln, cl}; }
                break;
        }
        
        return {TokenType::Error, std::string(1, c), ln, cl};
    }
};

const std::unordered_map<std::string, TokenType> Lexer::keywords = {
    {"let", TokenType::Let}, {"fn", TokenType::Fn},
    {"if", TokenType::If}, {"else", TokenType::Else},
    {"while", TokenType::While}, {"return", TokenType::Return},
    {"true", TokenType::True}, {"false", TokenType::False}
};

// ============= AST =============

struct ASTNode {
    virtual ~ASTNode() = default;
    virtual void print(int indent = 0) const = 0;
};

using NodePtr = std::unique_ptr<ASTNode>;

struct IntLiteral : ASTNode {
    int64_t value;
    IntLiteral(int64_t v) : value(v) {}
    void print(int indent) const override {
        std::cout << std::string(indent, ' ') << "Int(" << value << ")\n";
    }
};

struct FloatLiteral : ASTNode {
    double value;
    FloatLiteral(double v) : value(v) {}
    void print(int indent) const override {
        std::cout << std::string(indent, ' ') << "Float(" << value << ")\n";
    }
};

struct StringLiteral : ASTNode {
    std::string value;
    StringLiteral(const std::string& v) : value(v) {}
    void print(int indent) const override {
        std::cout << std::string(indent, ' ') << "String(\"" << value << "\")\n";
    }
};

struct BoolLiteral : ASTNode {
    bool value;
    BoolLiteral(bool v) : value(v) {}
    void print(int indent) const override {
        std::cout << std::string(indent, ' ') << "Bool(" << (value ? "true" : "false") << ")\n";
    }
};

struct Identifier : ASTNode {
    std::string name;
    Identifier(const std::string& n) : name(n) {}
    void print(int indent) const override {
        std::cout << std::string(indent, ' ') << "Ident(" << name << ")\n";
    }
};

struct BinaryExpr : ASTNode {
    std::string op;
    NodePtr left, right;
    BinaryExpr(const std::string& o, NodePtr l, NodePtr r)
        : op(o), left(std::move(l)), right(std::move(r)) {}
    void print(int indent) const override {
        std::cout << std::string(indent, ' ') << "BinaryExpr(" << op << ")\n";
        left->print(indent + 2);
        right->print(indent + 2);
    }
};

struct UnaryExpr : ASTNode {
    std::string op;
    NodePtr operand;
    UnaryExpr(const std::string& o, NodePtr e) : op(o), operand(std::move(e)) {}
    void print(int indent) const override {
        std::cout << std::string(indent, ' ') << "UnaryExpr(" << op << ")\n";
        operand->print(indent + 2);
    }
};

struct CallExpr : ASTNode {
    std::string callee;
    std::vector<NodePtr> args;
    CallExpr(const std::string& c, std::vector<NodePtr> a)
        : callee(c), args(std::move(a)) {}
    void print(int indent) const override {
        std::cout << std::string(indent, ' ') << "Call(" << callee << ")\n";
        for (auto& arg : args) arg->print(indent + 2);
    }
};

struct LetStmt : ASTNode {
    std::string name;
    std::string type;
    NodePtr init;
    LetStmt(const std::string& n, const std::string& t, NodePtr i)
        : name(n), type(t), init(std::move(i)) {}
    void print(int indent) const override {
        std::cout << std::string(indent, ' ') << "Let " << name;
        if (!type.empty()) std::cout << ": " << type;
        std::cout << "\n";
        if (init) init->print(indent + 2);
    }
};

struct IfStmt : ASTNode {
    NodePtr condition;
    std::vector<NodePtr> thenBlock;
    std::vector<NodePtr> elseBlock;
    void print(int indent) const override {
        std::cout << std::string(indent, ' ') << "If\n";
        condition->print(indent + 2);
        std::cout << std::string(indent, ' ') << "Then:\n";
        for (auto& s : thenBlock) s->print(indent + 2);
        if (!elseBlock.empty()) {
            std::cout << std::string(indent, ' ') << "Else:\n";
            for (auto& s : elseBlock) s->print(indent + 2);
        }
    }
};

struct WhileStmt : ASTNode {
    NodePtr condition;
    std::vector<NodePtr> body;
    void print(int indent) const override {
        std::cout << std::string(indent, ' ') << "While\n";
        condition->print(indent + 2);
        for (auto& s : body) s->print(indent + 2);
    }
};

struct ReturnStmt : ASTNode {
    NodePtr value;
    ReturnStmt(NodePtr v = nullptr) : value(std::move(v)) {}
    void print(int indent) const override {
        std::cout << std::string(indent, ' ') << "Return\n";
        if (value) value->print(indent + 2);
    }
};

struct FnDecl : ASTNode {
    std::string name;
    std::vector<std::pair<std::string, std::string>> params;
    std::string returnType;
    std::vector<NodePtr> body;
    void print(int indent) const override {
        std::cout << std::string(indent, ' ') << "Function " << name << "(";
        for (size_t i = 0; i < params.size(); i++) {
            if (i > 0) std::cout << ", ";
            std::cout << params[i].first << ": " << params[i].second;
        }
        std::cout << ")";
        if (!returnType.empty()) std::cout << " -> " << returnType;
        std::cout << "\n";
        for (auto& s : body) s->print(indent + 2);
    }
};

struct Program : ASTNode {
    std::vector<NodePtr> statements;
    void print(int indent) const override {
        std::cout << "Program\n";
        for (auto& s : statements) s->print(indent + 2);
    }
};

// ============= PARSER =============

class Parser {
    std::vector<Token> tokens;
    size_t pos = 0;
    
public:
    Parser(std::vector<Token> toks) : tokens(std::move(toks)) {}
    
    std::unique_ptr<Program> parse() {
        auto program = std::make_unique<Program>();
        
        while (!isAtEnd()) {
            program->statements.push_back(parseStatement());
        }
        
        return program;
    }

private:
    Token& current() { return tokens[pos]; }
    Token& peek(int ahead = 0) { return tokens[std::min(pos + ahead, tokens.size() - 1)]; }
    bool isAtEnd() { return current().type == TokenType::Eof; }
    
    Token advance() {
        if (!isAtEnd()) pos++;
        return tokens[pos - 1];
    }
    
    bool match(TokenType type) {
        if (current().type == type) {
            advance();
            return true;
        }
        return false;
    }
    
    Token expect(TokenType type, const std::string& msg) {
        if (current().type == type) return advance();
        throw std::runtime_error("Parse error at line " + std::to_string(current().line) + 
                               ": " + msg);
    }
    
    NodePtr parseStatement() {
        if (match(TokenType::Let)) return parseLetStmt();
        if (match(TokenType::Fn)) return parseFnDecl();
        if (match(TokenType::If)) return parseIfStmt();
        if (match(TokenType::While)) return parseWhileStmt();
        if (match(TokenType::Return)) return parseReturnStmt();
        
        auto expr = parseExpression();
        match(TokenType::Semicolon);
        return expr;
    }
    
    NodePtr parseLetStmt() {
        std::string name = expect(TokenType::Identifier, "Expected variable name").value;
        std::string type;
        
        if (match(TokenType::Colon)) {
            type = expect(TokenType::Identifier, "Expected type").value;
        }
        
        NodePtr init = nullptr;
        if (match(TokenType::Assign)) {
            init = parseExpression();
        }
        
        match(TokenType::Semicolon);
        return std::make_unique<LetStmt>(name, type, std::move(init));
    }
    
    NodePtr parseFnDecl() {
        auto fn = std::make_unique<FnDecl>();
        fn->name = expect(TokenType::Identifier, "Expected function name").value;
        
        expect(TokenType::LParen, "Expected '('");
        
        if (current().type != TokenType::RParen) {
            do {
                std::string pname = expect(TokenType::Identifier, "Expected param").value;
                expect(TokenType::Colon, "Expected ':'");
                std::string ptype = expect(TokenType::Identifier, "Expected type").value;
                fn->params.push_back({pname, ptype});
            } while (match(TokenType::Comma));
        }
        
        expect(TokenType::RParen, "Expected ')'");
        
        if (match(TokenType::Arrow)) {
            fn->returnType = expect(TokenType::Identifier, "Expected return type").value;
        }
        
        expect(TokenType::LBrace, "Expected '{'");
        while (current().type != TokenType::RBrace && !isAtEnd()) {
            fn->body.push_back(parseStatement());
        }
        expect(TokenType::RBrace, "Expected '}'");
        
        return fn;
    }
    
    NodePtr parseIfStmt() {
        auto stmt = std::make_unique<IfStmt>();
        stmt->condition = parseExpression();
        
        expect(TokenType::LBrace, "Expected '{'");
        while (current().type != TokenType::RBrace && !isAtEnd()) {
            stmt->thenBlock.push_back(parseStatement());
        }
        expect(TokenType::RBrace, "Expected '}'");
        
        if (match(TokenType::Else)) {
            expect(TokenType::LBrace, "Expected '{'");
            while (current().type != TokenType::RBrace && !isAtEnd()) {
                stmt->elseBlock.push_back(parseStatement());
            }
            expect(TokenType::RBrace, "Expected '}'");
        }
        
        return stmt;
    }
    
    NodePtr parseWhileStmt() {
        auto stmt = std::make_unique<WhileStmt>();
        stmt->condition = parseExpression();
        
        expect(TokenType::LBrace, "Expected '{'");
        while (current().type != TokenType::RBrace && !isAtEnd()) {
            stmt->body.push_back(parseStatement());
        }
        expect(TokenType::RBrace, "Expected '}'");
        
        return stmt;
    }
    
    NodePtr parseReturnStmt() {
        NodePtr value = nullptr;
        if (current().type != TokenType::Semicolon) {
            value = parseExpression();
        }
        match(TokenType::Semicolon);
        return std::make_unique<ReturnStmt>(std::move(value));
    }
    
    NodePtr parseExpression() {
        return parseOr();
    }
    
    NodePtr parseOr() {
        auto left = parseAnd();
        while (match(TokenType::Or)) {
            auto right = parseAnd();
            left = std::make_unique<BinaryExpr>("||", std::move(left), std::move(right));
        }
        return left;
    }
    
    NodePtr parseAnd() {
        auto left = parseEquality();
        while (match(TokenType::And)) {
            auto right = parseEquality();
            left = std::make_unique<BinaryExpr>("&&", std::move(left), std::move(right));
        }
        return left;
    }
    
    NodePtr parseEquality() {
        auto left = parseComparison();
        while (current().type == TokenType::Eq || current().type == TokenType::Ne) {
            std::string op = advance().value;
            auto right = parseComparison();
            left = std::make_unique<BinaryExpr>(op, std::move(left), std::move(right));
        }
        return left;
    }
    
    NodePtr parseComparison() {
        auto left = parseTerm();
        while (current().type == TokenType::Lt || current().type == TokenType::Le ||
               current().type == TokenType::Gt || current().type == TokenType::Ge) {
            std::string op = advance().value;
            auto right = parseTerm();
            left = std::make_unique<BinaryExpr>(op, std::move(left), std::move(right));
        }
        return left;
    }
    
    NodePtr parseTerm() {
        auto left = parseFactor();
        while (current().type == TokenType::Plus || current().type == TokenType::Minus) {
            std::string op = advance().value;
            auto right = parseFactor();
            left = std::make_unique<BinaryExpr>(op, std::move(left), std::move(right));
        }
        return left;
    }
    
    NodePtr parseFactor() {
        auto left = parseUnary();
        while (current().type == TokenType::Star || current().type == TokenType::Slash ||
               current().type == TokenType::Percent) {
            std::string op = advance().value;
            auto right = parseUnary();
            left = std::make_unique<BinaryExpr>(op, std::move(left), std::move(right));
        }
        return left;
    }
    
    NodePtr parseUnary() {
        if (current().type == TokenType::Minus || current().type == TokenType::Not) {
            std::string op = advance().value;
            return std::make_unique<UnaryExpr>(op, parseUnary());
        }
        return parseCall();
    }
    
    NodePtr parseCall() {
        auto expr = parsePrimary();
        
        if (auto* id = dynamic_cast<Identifier*>(expr.get())) {
            if (match(TokenType::LParen)) {
                std::vector<NodePtr> args;
                
                if (current().type != TokenType::RParen) {
                    do {
                        args.push_back(parseExpression());
                    } while (match(TokenType::Comma));
                }
                
                expect(TokenType::RParen, "Expected ')'");
                return std::make_unique<CallExpr>(id->name, std::move(args));
            }
        }
        
        return expr;
    }
    
    NodePtr parsePrimary() {
        if (match(TokenType::Integer)) {
            return std::make_unique<IntLiteral>(std::stoll(tokens[pos-1].value));
        }
        if (match(TokenType::Float)) {
            return std::make_unique<FloatLiteral>(std::stod(tokens[pos-1].value));
        }
        if (match(TokenType::String)) {
            return std::make_unique<StringLiteral>(tokens[pos-1].value);
        }
        if (match(TokenType::True)) {
            return std::make_unique<BoolLiteral>(true);
        }
        if (match(TokenType::False)) {
            return std::make_unique<BoolLiteral>(false);
        }
        if (match(TokenType::Identifier)) {
            return std::make_unique<Identifier>(tokens[pos-1].value);
        }
        if (match(TokenType::LParen)) {
            auto expr = parseExpression();
            expect(TokenType::RParen, "Expected ')'");
            return expr;
        }
        
        throw std::runtime_error("Unexpected token: " + current().value);
    }
};

int main() {
    std::string source = R"(
        fn factorial(n: int) -> int {
            if n <= 1 {
                return 1;
            } else {
                return n * factorial(n - 1);
            }
        }
        
        fn main() {
            let result: int = factorial(5);
            print(result);
        }
    )";
    
    std::cout << "=== Source Code ===\n" << source << "\n";
    
    // Lexing
    std::cout << "\n=== Tokens ===\n";
    Lexer lexer(source);
    auto tokens = lexer.tokenize();
    
    for (const auto& tok : tokens) {
        if (tok.type != TokenType::Eof) {
            std::cout << tok.value << " ";
        }
    }
    std::cout << "\n";
    
    // Parsing
    std::cout << "\n=== AST ===\n";
    Parser parser(tokens);
    auto ast = parser.parse();
    ast->print();
    
    return 0;
}
```

## Key Concepts
- **Lexer**: Source → Tokens
- **Parser**: Tokens → AST
- **Recursive descent**: Top-down parsing
- **Operator precedence**: Correct evaluation order
- **AST**: Tree program representation
