# ⚡ Project 22: Virtual Machine

## Overview
Build a stack-based virtual machine with bytecode.

## Learning Objectives
- Bytecode interpretation
- Stack machines
- Instruction dispatch
- Simple compilation

## Implementation

```cpp
#include <iostream>
#include <vector>
#include <stack>
#include <unordered_map>
#include <string>
#include <variant>
#include <sstream>
#include <iomanip>

// Bytecode instructions
enum class Op : uint8_t {
    // Stack
    PUSH,       // Push constant
    POP,        // Pop and discard
    DUP,        // Duplicate top
    
    // Arithmetic
    ADD, SUB, MUL, DIV, MOD, NEG,
    
    // Comparison
    EQ, NE, LT, LE, GT, GE,
    
    // Logic
    AND, OR, NOT,
    
    // Variables
    LOAD,       // Load variable
    STORE,      // Store variable
    
    // Control flow
    JMP,        // Unconditional jump
    JZ,         // Jump if zero
    JNZ,        // Jump if not zero
    
    // Functions
    CALL,       // Call function
    RET,        // Return
    
    // I/O
    PRINT,      // Print top of stack
    
    // System
    HALT        // Stop execution
};

using Value = std::variant<int64_t, double, std::string>;

std::string valueToString(const Value& v) {
    return std::visit([](auto&& arg) -> std::string {
        using T = std::decay_t<decltype(arg)>;
        if constexpr (std::is_same_v<T, std::string>) {
            return arg;
        } else {
            return std::to_string(arg);
        }
    }, v);
}

struct Instruction {
    Op op;
    Value operand;
    
    Instruction(Op o) : op(o), operand(int64_t(0)) {}
    Instruction(Op o, Value v) : op(o), operand(v) {}
};

struct CallFrame {
    size_t returnAddr;
    size_t basePointer;
};

class VM {
    std::vector<Instruction> code;
    std::vector<Value> stack;
    std::vector<CallFrame> callStack;
    std::unordered_map<std::string, Value> globals;
    size_t ip = 0;  // Instruction pointer
    bool running = false;
    
public:
    void load(const std::vector<Instruction>& program) {
        code = program;
        ip = 0;
    }
    
    void run() {
        running = true;
        
        while (running && ip < code.size()) {
            execute(code[ip]);
        }
    }
    
    void debug() {
        std::cout << "=== Bytecode ===\n";
        for (size_t i = 0; i < code.size(); i++) {
            std::cout << std::setw(4) << i << ": ";
            printInstruction(code[i]);
        }
        std::cout << "\n=== Execution ===\n";
        run();
    }
    
private:
    void execute(const Instruction& instr) {
        switch (instr.op) {
            case Op::PUSH:
                stack.push_back(instr.operand);
                ip++;
                break;
                
            case Op::POP:
                stack.pop_back();
                ip++;
                break;
                
            case Op::DUP:
                stack.push_back(stack.back());
                ip++;
                break;
                
            case Op::ADD: binaryOp([](auto a, auto b) { return a + b; }); break;
            case Op::SUB: binaryOp([](auto a, auto b) { return a - b; }); break;
            case Op::MUL: binaryOp([](auto a, auto b) { return a * b; }); break;
            case Op::DIV: binaryOp([](auto a, auto b) { return a / b; }); break;
            case Op::MOD: binaryIntOp([](auto a, auto b) { return a % b; }); break;
            
            case Op::NEG: {
                auto v = popInt();
                stack.push_back(-v);
                ip++;
                break;
            }
            
            case Op::EQ: compareOp([](auto a, auto b) { return a == b; }); break;
            case Op::NE: compareOp([](auto a, auto b) { return a != b; }); break;
            case Op::LT: compareOp([](auto a, auto b) { return a < b; }); break;
            case Op::LE: compareOp([](auto a, auto b) { return a <= b; }); break;
            case Op::GT: compareOp([](auto a, auto b) { return a > b; }); break;
            case Op::GE: compareOp([](auto a, auto b) { return a >= b; }); break;
            
            case Op::AND: binaryIntOp([](auto a, auto b) { return a && b; }); break;
            case Op::OR:  binaryIntOp([](auto a, auto b) { return a || b; }); break;
            case Op::NOT: {
                auto v = popInt();
                stack.push_back(int64_t(!v));
                ip++;
                break;
            }
            
            case Op::LOAD: {
                auto name = std::get<std::string>(instr.operand);
                stack.push_back(globals[name]);
                ip++;
                break;
            }
            
            case Op::STORE: {
                auto name = std::get<std::string>(instr.operand);
                globals[name] = stack.back();
                stack.pop_back();
                ip++;
                break;
            }
            
            case Op::JMP:
                ip = std::get<int64_t>(instr.operand);
                break;
                
            case Op::JZ: {
                auto cond = popInt();
                if (cond == 0) {
                    ip = std::get<int64_t>(instr.operand);
                } else {
                    ip++;
                }
                break;
            }
            
            case Op::JNZ: {
                auto cond = popInt();
                if (cond != 0) {
                    ip = std::get<int64_t>(instr.operand);
                } else {
                    ip++;
                }
                break;
            }
            
            case Op::CALL: {
                callStack.push_back({ip + 1, stack.size()});
                ip = std::get<int64_t>(instr.operand);
                break;
            }
            
            case Op::RET: {
                auto frame = callStack.back();
                callStack.pop_back();
                ip = frame.returnAddr;
                break;
            }
            
            case Op::PRINT:
                std::cout << valueToString(stack.back()) << "\n";
                stack.pop_back();
                ip++;
                break;
                
            case Op::HALT:
                running = false;
                break;
        }
    }
    
    int64_t popInt() {
        auto v = std::get<int64_t>(stack.back());
        stack.pop_back();
        return v;
    }
    
    template<typename F>
    void binaryOp(F op) {
        auto b = popInt();
        auto a = popInt();
        stack.push_back(op(a, b));
        ip++;
    }
    
    template<typename F>
    void binaryIntOp(F op) {
        auto b = popInt();
        auto a = popInt();
        stack.push_back(int64_t(op(a, b)));
        ip++;
    }
    
    template<typename F>
    void compareOp(F op) {
        auto b = popInt();
        auto a = popInt();
        stack.push_back(int64_t(op(a, b) ? 1 : 0));
        ip++;
    }
    
    void printInstruction(const Instruction& i) {
        static const char* names[] = {
            "PUSH", "POP", "DUP",
            "ADD", "SUB", "MUL", "DIV", "MOD", "NEG",
            "EQ", "NE", "LT", "LE", "GT", "GE",
            "AND", "OR", "NOT",
            "LOAD", "STORE",
            "JMP", "JZ", "JNZ",
            "CALL", "RET",
            "PRINT", "HALT"
        };
        
        std::cout << names[static_cast<int>(i.op)];
        
        if (i.op == Op::PUSH || i.op == Op::LOAD || i.op == Op::STORE ||
            i.op == Op::JMP || i.op == Op::JZ || i.op == Op::JNZ || 
            i.op == Op::CALL) {
            std::cout << " " << valueToString(i.operand);
        }
        std::cout << "\n";
    }
};

int main() {
    VM vm;
    
    // Program: Calculate factorial of 5
    std::cout << "Program: Factorial of 5\n\n";
    
    std::vector<Instruction> factorial = {
        // Initialize n = 5, result = 1
        {Op::PUSH, int64_t(5)},
        {Op::STORE, std::string("n")},
        {Op::PUSH, int64_t(1)},
        {Op::STORE, std::string("result")},
        
        // Loop start (addr 4)
        {Op::LOAD, std::string("n")},
        {Op::PUSH, int64_t(1)},
        {Op::GT},                         // n > 1?
        {Op::JZ, int64_t(16)},           // Exit if false
        
        // result = result * n
        {Op::LOAD, std::string("result")},
        {Op::LOAD, std::string("n")},
        {Op::MUL},
        {Op::STORE, std::string("result")},
        
        // n = n - 1
        {Op::LOAD, std::string("n")},
        {Op::PUSH, int64_t(1)},
        {Op::SUB},
        {Op::STORE, std::string("n")},
        
        {Op::JMP, int64_t(4)},           // Loop
        
        // Print result (addr 16)
        {Op::LOAD, std::string("result")},
        {Op::PRINT},
        {Op::HALT}
    };
    
    vm.load(factorial);
    vm.debug();
    
    // Program 2: Fibonacci
    std::cout << "\n\nProgram: First 10 Fibonacci numbers\n\n";
    
    std::vector<Instruction> fib = {
        {Op::PUSH, int64_t(0)},  {Op::STORE, std::string("a")},
        {Op::PUSH, int64_t(1)},  {Op::STORE, std::string("b")},
        {Op::PUSH, int64_t(10)}, {Op::STORE, std::string("count")},
        
        // Loop (addr 6)
        {Op::LOAD, std::string("count")},
        {Op::PUSH, int64_t(0)},
        {Op::GT},
        {Op::JZ, int64_t(24)},  // Exit
        
        // Print a
        {Op::LOAD, std::string("a")},
        {Op::PRINT},
        
        // temp = a + b
        {Op::LOAD, std::string("a")},
        {Op::LOAD, std::string("b")},
        {Op::ADD},
        {Op::STORE, std::string("temp")},
        
        // a = b, b = temp
        {Op::LOAD, std::string("b")},
        {Op::STORE, std::string("a")},
        {Op::LOAD, std::string("temp")},
        {Op::STORE, std::string("b")},
        
        // count--
        {Op::LOAD, std::string("count")},
        {Op::PUSH, int64_t(1)},
        {Op::SUB},
        {Op::STORE, std::string("count")},
        
        {Op::JMP, int64_t(6)},
        
        {Op::HALT}  // addr 24
    };
    
    VM vm2;
    vm2.load(fib);
    vm2.run();
    
    return 0;
}
```

## Key Concepts
- **Stack machine**: Operands on stack
- **Bytecode**: Compact instruction format
- **Instruction dispatch**: Switch-based
- **Call frames**: Function calls
