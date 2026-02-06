# ⚡ Project 2: Calculator

## Overview
Build a calculator learning variables, operators, and control flow.

## Learning Objectives
- Variables and types
- Operators
- Control flow (if/switch)
- Error handling basics

## Implementation

```cpp
#include <iostream>
#include <cmath>
#include <limits>

class Calculator {
public:
    double add(double a, double b) { return a + b; }
    double subtract(double a, double b) { return a - b; }
    double multiply(double a, double b) { return a * b; }
    
    double divide(double a, double b) {
        if (b == 0) {
            throw std::runtime_error("Division by zero");
        }
        return a / b;
    }
    
    double power(double base, double exp) {
        return std::pow(base, exp);
    }
    
    double modulo(int a, int b) {
        if (b == 0) {
            throw std::runtime_error("Modulo by zero");
        }
        return a % b;
    }
    
    double calculate(double a, char op, double b) {
        switch (op) {
            case '+': return add(a, b);
            case '-': return subtract(a, b);
            case '*': return multiply(a, b);
            case '/': return divide(a, b);
            case '^': return power(a, b);
            case '%': return modulo(static_cast<int>(a), static_cast<int>(b));
            default:
                throw std::runtime_error("Unknown operator");
        }
    }
};

int main() {
    Calculator calc;
    
    std::cout << "Simple Calculator\n";
    std::cout << "Operators: + - * / ^ %\n\n";
    
    while (true) {
        double a, b;
        char op;
        
        std::cout << "Enter expression (e.g., 5 + 3) or 'q' to quit: ";
        
        if (!(std::cin >> a)) {
            char c;
            std::cin.clear();
            std::cin >> c;
            if (c == 'q' || c == 'Q') break;
            std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');
            std::cout << "Invalid input\n";
            continue;
        }
        
        std::cin >> op >> b;
        
        try {
            double result = calc.calculate(a, op, b);
            std::cout << "= " << result << "\n\n";
        } catch (const std::exception& e) {
            std::cout << "Error: " << e.what() << "\n\n";
        }
    }
    
    return 0;
}
```

## Key Concepts
- **Variables**: `int`, `double`, `char`
- **switch statement**: Multi-way branching
- **throw/catch**: Exception handling
- **static_cast**: Safe type conversion
