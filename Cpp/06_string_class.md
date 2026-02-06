# ⚡ Project 6: Custom String Class

## Overview
Build a string class learning RAII, copy constructor, and operator overloading.

## Learning Objectives
- RAII (Resource Acquisition Is Initialization)
- Copy constructor and assignment
- Operator overloading
- Dynamic memory management

## Implementation

```cpp
#include <iostream>
#include <cstring>
#include <algorithm>

class String {
private:
    char* data;
    size_t length;
    size_t capacity;
    
    void allocate(size_t cap) {
        capacity = cap;
        data = new char[capacity + 1];
        data[0] = '\0';
        length = 0;
    }

public:
    // Default constructor
    String() : data(nullptr), length(0), capacity(0) {
        allocate(15);  // Small string optimization
    }
    
    // C-string constructor
    String(const char* str) : data(nullptr), length(0), capacity(0) {
        if (str) {
            length = std::strlen(str);
            allocate(length);
            std::strcpy(data, str);
        } else {
            allocate(15);
        }
    }
    
    // Copy constructor (deep copy)
    String(const String& other) : data(nullptr), length(0), capacity(0) {
        allocate(other.length);
        length = other.length;
        std::strcpy(data, other.data);
    }
    
    // Move constructor (C++11)
    String(String&& other) noexcept 
        : data(other.data), length(other.length), capacity(other.capacity) {
        other.data = nullptr;
        other.length = 0;
        other.capacity = 0;
    }
    
    // Destructor
    ~String() {
        delete[] data;
    }
    
    // Copy assignment
    String& operator=(const String& other) {
        if (this != &other) {
            delete[] data;
            allocate(other.length);
            length = other.length;
            std::strcpy(data, other.data);
        }
        return *this;
    }
    
    // Move assignment
    String& operator=(String&& other) noexcept {
        if (this != &other) {
            delete[] data;
            data = other.data;
            length = other.length;
            capacity = other.capacity;
            other.data = nullptr;
            other.length = 0;
            other.capacity = 0;
        }
        return *this;
    }
    
    // Operator overloading
    char& operator[](size_t index) {
        return data[index];
    }
    
    const char& operator[](size_t index) const {
        return data[index];
    }
    
    String operator+(const String& other) const {
        String result;
        result.reserve(length + other.length);
        std::strcpy(result.data, data);
        std::strcat(result.data, other.data);
        result.length = length + other.length;
        return result;
    }
    
    String& operator+=(const String& other) {
        append(other);
        return *this;
    }
    
    bool operator==(const String& other) const {
        return length == other.length && std::strcmp(data, other.data) == 0;
    }
    
    bool operator<(const String& other) const {
        return std::strcmp(data, other.data) < 0;
    }
    
    // Methods
    void reserve(size_t newCap) {
        if (newCap > capacity) {
            char* newData = new char[newCap + 1];
            if (data) {
                std::strcpy(newData, data);
                delete[] data;
            }
            data = newData;
            capacity = newCap;
        }
    }
    
    void append(const String& other) {
        if (length + other.length > capacity) {
            reserve((length + other.length) * 2);
        }
        std::strcat(data, other.data);
        length += other.length;
    }
    
    void push_back(char c) {
        if (length + 1 > capacity) {
            reserve(capacity * 2);
        }
        data[length++] = c;
        data[length] = '\0';
    }
    
    size_t size() const { return length; }
    bool empty() const { return length == 0; }
    const char* c_str() const { return data; }
    
    // Iterator support
    char* begin() { return data; }
    char* end() { return data + length; }
    const char* begin() const { return data; }
    const char* end() const { return data + length; }
    
    // Friend function for stream output
    friend std::ostream& operator<<(std::ostream& os, const String& str) {
        return os << str.data;
    }
};

int main() {
    String s1("Hello");
    String s2(" World");
    
    String s3 = s1 + s2;  // Concatenation
    std::cout << "s3: " << s3 << "\n";
    
    s1 += s2;  // Append
    std::cout << "s1 after +=: " << s1 << "\n";
    
    // Copy
    String s4 = s3;
    std::cout << "s4 (copy): " << s4 << "\n";
    
    // Move
    String s5 = std::move(s4);
    std::cout << "s5 (moved): " << s5 << "\n";
    std::cout << "s4 after move: " << (s4.empty() ? "(empty)" : s4.c_str()) << "\n";
    
    // Range-based for
    std::cout << "Characters: ";
    for (char c : s5) {
        std::cout << c << " ";
    }
    std::cout << "\n";
    
    return 0;
}
```

## Key Concepts
- **RAII**: Destructor cleans up resources
- **Rule of 5**: Destructor, copy/move constructor, copy/move assignment
- **Operator overloading**: `+`, `+=`, `[]`, `<<`
- **Move semantics**: Efficient transfers
