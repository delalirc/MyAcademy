# ⚡ Project 11: Smart Pointers

## Overview
Implement unique_ptr, shared_ptr, and weak_ptr from scratch.

## Learning Objectives
- RAII for memory management
- Reference counting
- Move semantics
- Preventing memory leaks

## Implementation

```cpp
#include <iostream>
#include <utility>
#include <atomic>

// UniquePtr - exclusive ownership
template<typename T>
class UniquePtr {
private:
    T* ptr;

public:
    explicit UniquePtr(T* p = nullptr) : ptr(p) {}
    
    ~UniquePtr() { delete ptr; }
    
    // Delete copy operations
    UniquePtr(const UniquePtr&) = delete;
    UniquePtr& operator=(const UniquePtr&) = delete;
    
    // Move operations
    UniquePtr(UniquePtr&& other) noexcept : ptr(other.ptr) {
        other.ptr = nullptr;
    }
    
    UniquePtr& operator=(UniquePtr&& other) noexcept {
        if (this != &other) {
            delete ptr;
            ptr = other.ptr;
            other.ptr = nullptr;
        }
        return *this;
    }
    
    T& operator*() const { return *ptr; }
    T* operator->() const { return ptr; }
    T* get() const { return ptr; }
    
    explicit operator bool() const { return ptr != nullptr; }
    
    T* release() {
        T* temp = ptr;
        ptr = nullptr;
        return temp;
    }
    
    void reset(T* p = nullptr) {
        delete ptr;
        ptr = p;
    }
};

template<typename T, typename... Args>
UniquePtr<T> makeUnique(Args&&... args) {
    return UniquePtr<T>(new T(std::forward<Args>(args)...));
}

// Control block for shared/weak ptr
template<typename T>
struct ControlBlock {
    T* ptr;
    std::atomic<int> sharedCount;
    std::atomic<int> weakCount;
    
    ControlBlock(T* p) : ptr(p), sharedCount(1), weakCount(0) {}
    
    void release() {
        if (--sharedCount == 0) {
            delete ptr;
            ptr = nullptr;
            if (weakCount == 0) {
                delete this;
            }
        }
    }
    
    void releaseWeak() {
        if (--weakCount == 0 && sharedCount == 0) {
            delete this;
        }
    }
};

template<typename T> class WeakPtr;

// SharedPtr - shared ownership
template<typename T>
class SharedPtr {
private:
    ControlBlock<T>* ctrl;
    
    friend class WeakPtr<T>;

public:
    SharedPtr() : ctrl(nullptr) {}
    
    explicit SharedPtr(T* p) : ctrl(p ? new ControlBlock<T>(p) : nullptr) {}
    
    ~SharedPtr() {
        if (ctrl) ctrl->release();
    }
    
    // Copy
    SharedPtr(const SharedPtr& other) : ctrl(other.ctrl) {
        if (ctrl) ctrl->sharedCount++;
    }
    
    SharedPtr& operator=(const SharedPtr& other) {
        if (this != &other) {
            if (ctrl) ctrl->release();
            ctrl = other.ctrl;
            if (ctrl) ctrl->sharedCount++;
        }
        return *this;
    }
    
    // Move
    SharedPtr(SharedPtr&& other) noexcept : ctrl(other.ctrl) {
        other.ctrl = nullptr;
    }
    
    SharedPtr& operator=(SharedPtr&& other) noexcept {
        if (this != &other) {
            if (ctrl) ctrl->release();
            ctrl = other.ctrl;
            other.ctrl = nullptr;
        }
        return *this;
    }
    
    T& operator*() const { return *ctrl->ptr; }
    T* operator->() const { return ctrl->ptr; }
    T* get() const { return ctrl ? ctrl->ptr : nullptr; }
    
    explicit operator bool() const { return ctrl && ctrl->ptr; }
    
    int useCount() const { return ctrl ? ctrl->sharedCount.load() : 0; }
    
    void reset(T* p = nullptr) {
        if (ctrl) ctrl->release();
        ctrl = p ? new ControlBlock<T>(p) : nullptr;
    }
};

template<typename T, typename... Args>
SharedPtr<T> makeShared(Args&&... args) {
    return SharedPtr<T>(new T(std::forward<Args>(args)...));
}

// WeakPtr - non-owning observer
template<typename T>
class WeakPtr {
private:
    ControlBlock<T>* ctrl;

public:
    WeakPtr() : ctrl(nullptr) {}
    
    WeakPtr(const SharedPtr<T>& shared) : ctrl(shared.ctrl) {
        if (ctrl) ctrl->weakCount++;
    }
    
    ~WeakPtr() {
        if (ctrl) ctrl->releaseWeak();
    }
    
    WeakPtr(const WeakPtr& other) : ctrl(other.ctrl) {
        if (ctrl) ctrl->weakCount++;
    }
    
    WeakPtr& operator=(const WeakPtr& other) {
        if (this != &other) {
            if (ctrl) ctrl->releaseWeak();
            ctrl = other.ctrl;
            if (ctrl) ctrl->weakCount++;
        }
        return *this;
    }
    
    bool expired() const {
        return !ctrl || ctrl->sharedCount == 0;
    }
    
    SharedPtr<T> lock() const {
        if (expired()) return SharedPtr<T>();
        
        SharedPtr<T> result;
        result.ctrl = ctrl;
        ctrl->sharedCount++;
        return result;
    }
};

// Example class
class Resource {
    std::string name;
public:
    Resource(const std::string& n) : name(n) {
        std::cout << "Resource " << name << " created\n";
    }
    ~Resource() {
        std::cout << "Resource " << name << " destroyed\n";
    }
    void use() { std::cout << "Using " << name << "\n"; }
};

int main() {
    std::cout << "=== UniquePtr ===\n";
    {
        auto p1 = makeUnique<Resource>("Unique1");
        p1->use();
        
        auto p2 = std::move(p1);  // Transfer ownership
        if (!p1) std::cout << "p1 is null after move\n";
        p2->use();
    }  // Resource destroyed here
    
    std::cout << "\n=== SharedPtr ===\n";
    {
        SharedPtr<Resource> p1 = makeShared<Resource>("Shared1");
        std::cout << "Use count: " << p1.useCount() << "\n";
        
        {
            SharedPtr<Resource> p2 = p1;  // Copy, both own
            std::cout << "Use count: " << p1.useCount() << "\n";
            p2->use();
        }  // p2 destroyed, but resource lives
        
        std::cout << "Use count after p2 destroyed: " << p1.useCount() << "\n";
    }  // Resource destroyed here
    
    std::cout << "\n=== WeakPtr ===\n";
    {
        WeakPtr<Resource> weak;
        
        {
            SharedPtr<Resource> shared = makeShared<Resource>("Weak1");
            weak = shared;
            
            if (auto locked = weak.lock()) {
                locked->use();
                std::cout << "Locked successfully\n";
            }
        }  // shared destroyed, resource destroyed
        
        if (weak.expired()) {
            std::cout << "Weak pointer expired\n";
        }
    }
    
    return 0;
}
```

## Key Concepts
- **RAII**: Destructor releases resources
- **Reference counting**: `std::atomic` for thread safety
- **Move semantics**: Transfer ownership efficiently
- **Control block**: Shared metadata between shared/weak ptrs
