# ⚡ Project 13: JSON Library

## Overview
Build a JSON parser and serializer with STL containers.

## Learning Objectives
- Variant types (std::variant)
- Recursive data structures
- Parsing techniques
- STL container usage

## Implementation

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <map>
#include <variant>
#include <memory>
#include <sstream>
#include <iomanip>
#include <stdexcept>

// Forward declaration
class JsonValue;

using JsonNull = std::monostate;
using JsonBool = bool;
using JsonNumber = double;
using JsonString = std::string;
using JsonArray = std::vector<JsonValue>;
using JsonObject = std::map<std::string, JsonValue>;

using JsonVariant = std::variant<
    JsonNull,
    JsonBool,
    JsonNumber,
    JsonString,
    std::unique_ptr<JsonArray>,
    std::unique_ptr<JsonObject>
>;

class JsonValue {
private:
    JsonVariant value;

public:
    // Constructors
    JsonValue() : value(JsonNull{}) {}
    JsonValue(std::nullptr_t) : value(JsonNull{}) {}
    JsonValue(bool b) : value(b) {}
    JsonValue(int n) : value(static_cast<double>(n)) {}
    JsonValue(double n) : value(n) {}
    JsonValue(const char* s) : value(std::string(s)) {}
    JsonValue(const std::string& s) : value(s) {}
    JsonValue(std::string&& s) : value(std::move(s)) {}
    
    JsonValue(const JsonArray& arr) 
        : value(std::make_unique<JsonArray>(arr)) {}
    JsonValue(JsonArray&& arr) 
        : value(std::make_unique<JsonArray>(std::move(arr))) {}
    
    JsonValue(const JsonObject& obj) 
        : value(std::make_unique<JsonObject>(obj)) {}
    JsonValue(JsonObject&& obj) 
        : value(std::make_unique<JsonObject>(std::move(obj))) {}
    
    // Initializer list constructor for arrays
    JsonValue(std::initializer_list<JsonValue> init) {
        value = std::make_unique<JsonArray>(init);
    }
    
    // Copy constructor
    JsonValue(const JsonValue& other);
    JsonValue& operator=(const JsonValue& other);
    
    // Move constructor
    JsonValue(JsonValue&&) = default;
    JsonValue& operator=(JsonValue&&) = default;
    
    // Type checking
    bool isNull() const { return std::holds_alternative<JsonNull>(value); }
    bool isBool() const { return std::holds_alternative<JsonBool>(value); }
    bool isNumber() const { return std::holds_alternative<JsonNumber>(value); }
    bool isString() const { return std::holds_alternative<JsonString>(value); }
    bool isArray() const { return std::holds_alternative<std::unique_ptr<JsonArray>>(value); }
    bool isObject() const { return std::holds_alternative<std::unique_ptr<JsonObject>>(value); }
    
    // Getters
    bool asBool() const { return std::get<JsonBool>(value); }
    double asNumber() const { return std::get<JsonNumber>(value); }
    const std::string& asString() const { return std::get<JsonString>(value); }
    const JsonArray& asArray() const { return *std::get<std::unique_ptr<JsonArray>>(value); }
    const JsonObject& asObject() const { return *std::get<std::unique_ptr<JsonObject>>(value); }
    
    // Array access
    JsonValue& operator[](size_t index) {
        return (*std::get<std::unique_ptr<JsonArray>>(value))[index];
    }
    
    // Object access
    JsonValue& operator[](const std::string& key) {
        return (*std::get<std::unique_ptr<JsonObject>>(value))[key];
    }
    
    // Serialize to string
    std::string dump(int indent = -1) const;
    
private:
    void dumpImpl(std::ostream& os, int indent, int depth) const;
};

// Copy constructor implementation
JsonValue::JsonValue(const JsonValue& other) {
    if (other.isArray()) {
        value = std::make_unique<JsonArray>(other.asArray());
    } else if (other.isObject()) {
        value = std::make_unique<JsonObject>(other.asObject());
    } else {
        std::visit([this](const auto& v) {
            using T = std::decay_t<decltype(v)>;
            if constexpr (std::is_same_v<T, std::unique_ptr<JsonArray>> ||
                         std::is_same_v<T, std::unique_ptr<JsonObject>>) {
                // Handled above
            } else {
                value = v;
            }
        }, other.value);
    }
}

void JsonValue::dumpImpl(std::ostream& os, int indent, int depth) const {
    std::string pad = indent >= 0 ? std::string(indent * depth, ' ') : "";
    std::string pad2 = indent >= 0 ? std::string(indent * (depth + 1), ' ') : "";
    std::string nl = indent >= 0 ? "\n" : "";
    
    if (isNull()) {
        os << "null";
    } else if (isBool()) {
        os << (asBool() ? "true" : "false");
    } else if (isNumber()) {
        os << asNumber();
    } else if (isString()) {
        os << std::quoted(asString());
    } else if (isArray()) {
        const auto& arr = asArray();
        os << "[" << nl;
        for (size_t i = 0; i < arr.size(); i++) {
            os << pad2;
            arr[i].dumpImpl(os, indent, depth + 1);
            if (i < arr.size() - 1) os << ",";
            os << nl;
        }
        os << pad << "]";
    } else if (isObject()) {
        const auto& obj = asObject();
        os << "{" << nl;
        size_t i = 0;
        for (const auto& [key, val] : obj) {
            os << pad2 << std::quoted(key) << ": ";
            val.dumpImpl(os, indent, depth + 1);
            if (++i < obj.size()) os << ",";
            os << nl;
        }
        os << pad << "}";
    }
}

std::string JsonValue::dump(int indent) const {
    std::ostringstream os;
    dumpImpl(os, indent, 0);
    return os.str();
}

// Parser
class JsonParser {
    std::string input;
    size_t pos = 0;
    
    char peek() const { return pos < input.size() ? input[pos] : '\0'; }
    char advance() { return pos < input.size() ? input[pos++] : '\0'; }
    
    void skipWhitespace() {
        while (pos < input.size() && std::isspace(input[pos])) pos++;
    }
    
    JsonValue parseValue() {
        skipWhitespace();
        char c = peek();
        
        if (c == 'n') return parseNull();
        if (c == 't' || c == 'f') return parseBool();
        if (c == '"') return parseString();
        if (c == '[') return parseArray();
        if (c == '{') return parseObject();
        if (c == '-' || std::isdigit(c)) return parseNumber();
        
        throw std::runtime_error("Unexpected character");
    }
    
    JsonValue parseNull() {
        expect("null");
        return JsonValue(nullptr);
    }
    
    JsonValue parseBool() {
        if (peek() == 't') {
            expect("true");
            return JsonValue(true);
        }
        expect("false");
        return JsonValue(false);
    }
    
    JsonValue parseNumber() {
        size_t start = pos;
        if (peek() == '-') advance();
        while (std::isdigit(peek())) advance();
        if (peek() == '.') {
            advance();
            while (std::isdigit(peek())) advance();
        }
        if (peek() == 'e' || peek() == 'E') {
            advance();
            if (peek() == '+' || peek() == '-') advance();
            while (std::isdigit(peek())) advance();
        }
        return JsonValue(std::stod(input.substr(start, pos - start)));
    }
    
    JsonValue parseString() {
        expect("\"");
        std::string result;
        while (peek() != '"') {
            if (peek() == '\\') {
                advance();
                switch (advance()) {
                    case 'n': result += '\n'; break;
                    case 't': result += '\t'; break;
                    case 'r': result += '\r'; break;
                    case '"': result += '"'; break;
                    case '\\': result += '\\'; break;
                    default: throw std::runtime_error("Invalid escape");
                }
            } else {
                result += advance();
            }
        }
        expect("\"");
        return JsonValue(result);
    }
    
    JsonValue parseArray() {
        expect("[");
        JsonArray arr;
        skipWhitespace();
        if (peek() != ']') {
            arr.push_back(parseValue());
            while (peek() == ',') {
                advance();
                arr.push_back(parseValue());
            }
        }
        expect("]");
        return JsonValue(std::move(arr));
    }
    
    JsonValue parseObject() {
        expect("{");
        JsonObject obj;
        skipWhitespace();
        if (peek() != '}') {
            auto key = parseString().asString();
            skipWhitespace();
            expect(":");
            obj[key] = parseValue();
            
            while (peek() == ',') {
                advance();
                skipWhitespace();
                key = parseString().asString();
                skipWhitespace();
                expect(":");
                obj[key] = parseValue();
            }
        }
        expect("}");
        return JsonValue(std::move(obj));
    }
    
    void expect(const std::string& s) {
        skipWhitespace();
        for (char c : s) {
            if (advance() != c) {
                throw std::runtime_error("Expected: " + s);
            }
        }
    }

public:
    JsonValue parse(const std::string& json) {
        input = json;
        pos = 0;
        return parseValue();
    }
};

JsonValue parse(const std::string& json) {
    return JsonParser().parse(json);
}

int main() {
    // Create JSON programmatically
    JsonObject person;
    person["name"] = "Alice";
    person["age"] = 30;
    person["active"] = true;
    person["hobbies"] = JsonArray{"reading", "coding", "gaming"};
    
    JsonValue json(std::move(person));
    
    std::cout << "Created JSON:\n" << json.dump(2) << "\n\n";
    
    // Parse JSON string
    std::string input = R"({
        "users": [
            {"id": 1, "name": "Bob"},
            {"id": 2, "name": "Carol"}
        ],
        "count": 2
    })";
    
    auto parsed = parse(input);
    std::cout << "Parsed JSON:\n" << parsed.dump(2) << "\n";
    
    return 0;
}
```

## Key Concepts
- **std::variant**: Type-safe union
- **std::visit**: Pattern matching on variants
- **Recursive structures**: Arrays/objects contain JsonValue
- **RAII**: unique_ptr for heap-allocated containers
