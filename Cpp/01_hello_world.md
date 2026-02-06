# ⚡ Project 1: Hello World++

## Overview
Learn C++ basics: compilation, iostream, and namespaces.

## Learning Objectives
- Compilation process
- iostream for I/O
- Namespaces
- Main function

## Implementation

```cpp
#include <iostream>
#include <string>

// Using specific names from std namespace
using std::cout;
using std::cin;
using std::endl;
using std::string;

int main() {
    // Output
    cout << "Hello, World!" << endl;
    
    // Input
    cout << "What's your name? ";
    string name;
    cin >> name;
    
    cout << "Hello, " << name << "!" << endl;
    
    // Multiple words
    cout << "Tell me about yourself: ";
    cin.ignore(); // Clear newline
    string about;
    std::getline(cin, about);
    
    cout << "You said: " << about << endl;
    
    return 0;
}
```

## Compilation
```bash
# Compile
g++ -std=c++17 -o hello hello.cpp

# Compile with warnings
g++ -std=c++17 -Wall -Wextra -o hello hello.cpp

# Run
./hello
```

## Key Concepts
- **#include**: Preprocessor directive
- **iostream**: Input/output stream
- **namespace std**: Standard library namespace
- **<<** and **>>**: Stream operators
- **endl** vs **\n**: endl flushes buffer
