# ⚡ Project 7: Linked List

## Overview
Build a doubly linked list with templates.

## Learning Objectives
- Pointers and dynamic memory
- Templates
- Iterator pattern
- Data structure implementation

## Implementation

```cpp
#include <iostream>
#include <initializer_list>
#include <stdexcept>

template<typename T>
class LinkedList {
private:
    struct Node {
        T data;
        Node* prev;
        Node* next;
        
        Node(const T& val) : data(val), prev(nullptr), next(nullptr) {}
    };
    
    Node* head;
    Node* tail;
    size_t count;

public:
    // Iterator
    class Iterator {
    private:
        Node* current;
    public:
        Iterator(Node* node) : current(node) {}
        
        T& operator*() { return current->data; }
        T* operator->() { return &current->data; }
        
        Iterator& operator++() {
            current = current->next;
            return *this;
        }
        
        Iterator& operator--() {
            current = current->prev;
            return *this;
        }
        
        bool operator==(const Iterator& other) const {
            return current == other.current;
        }
        
        bool operator!=(const Iterator& other) const {
            return current != other.current;
        }
    };
    
    LinkedList() : head(nullptr), tail(nullptr), count(0) {}
    
    LinkedList(std::initializer_list<T> init) : LinkedList() {
        for (const auto& val : init) {
            push_back(val);
        }
    }
    
    ~LinkedList() {
        clear();
    }
    
    // Copy constructor
    LinkedList(const LinkedList& other) : LinkedList() {
        for (Node* curr = other.head; curr; curr = curr->next) {
            push_back(curr->data);
        }
    }
    
    // Move constructor
    LinkedList(LinkedList&& other) noexcept
        : head(other.head), tail(other.tail), count(other.count) {
        other.head = other.tail = nullptr;
        other.count = 0;
    }
    
    void push_front(const T& value) {
        Node* newNode = new Node(value);
        
        if (empty()) {
            head = tail = newNode;
        } else {
            newNode->next = head;
            head->prev = newNode;
            head = newNode;
        }
        count++;
    }
    
    void push_back(const T& value) {
        Node* newNode = new Node(value);
        
        if (empty()) {
            head = tail = newNode;
        } else {
            newNode->prev = tail;
            tail->next = newNode;
            tail = newNode;
        }
        count++;
    }
    
    void pop_front() {
        if (empty()) throw std::out_of_range("List is empty");
        
        Node* toDelete = head;
        head = head->next;
        
        if (head) {
            head->prev = nullptr;
        } else {
            tail = nullptr;
        }
        
        delete toDelete;
        count--;
    }
    
    void pop_back() {
        if (empty()) throw std::out_of_range("List is empty");
        
        Node* toDelete = tail;
        tail = tail->prev;
        
        if (tail) {
            tail->next = nullptr;
        } else {
            head = nullptr;
        }
        
        delete toDelete;
        count--;
    }
    
    T& front() {
        if (empty()) throw std::out_of_range("List is empty");
        return head->data;
    }
    
    T& back() {
        if (empty()) throw std::out_of_range("List is empty");
        return tail->data;
    }
    
    void insert(Iterator pos, const T& value) {
        // Insert before pos
        Node* curr = pos.current;
        if (!curr) {
            push_back(value);
            return;
        }
        
        Node* newNode = new Node(value);
        newNode->next = curr;
        newNode->prev = curr->prev;
        
        if (curr->prev) {
            curr->prev->next = newNode;
        } else {
            head = newNode;
        }
        curr->prev = newNode;
        count++;
    }
    
    void erase(Iterator pos) {
        Node* curr = pos.current;
        if (!curr) return;
        
        if (curr->prev) {
            curr->prev->next = curr->next;
        } else {
            head = curr->next;
        }
        
        if (curr->next) {
            curr->next->prev = curr->prev;
        } else {
            tail = curr->prev;
        }
        
        delete curr;
        count--;
    }
    
    void clear() {
        while (!empty()) {
            pop_front();
        }
    }
    
    bool empty() const { return count == 0; }
    size_t size() const { return count; }
    
    Iterator begin() { return Iterator(head); }
    Iterator end() { return Iterator(nullptr); }
    
    void print() const {
        std::cout << "[";
        for (Node* curr = head; curr; curr = curr->next) {
            std::cout << curr->data;
            if (curr->next) std::cout << " <-> ";
        }
        std::cout << "]\n";
    }
};

int main() {
    LinkedList<int> list = {1, 2, 3, 4, 5};
    
    std::cout << "Initial: ";
    list.print();
    
    list.push_front(0);
    list.push_back(6);
    std::cout << "After push: ";
    list.print();
    
    list.pop_front();
    list.pop_back();
    std::cout << "After pop: ";
    list.print();
    
    // Using iterators
    std::cout << "Using range-for: ";
    for (int& val : list) {
        val *= 2;
    }
    list.print();
    
    return 0;
}
```

## Key Concepts
- **Templates**: `template<typename T>`
- **Nested classes**: Node and Iterator
- **Dynamic memory**: `new`/`delete`
- **Iterator pattern**: STL-compatible iteration
