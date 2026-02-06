# ⚡ Project 23: Memory Allocator

## Overview
Build a custom memory allocator with different strategies.

## Learning Objectives
- Memory management internals
- Allocation strategies
- Fragmentation handling
- Pool allocators

## Implementation

```cpp
#include <iostream>
#include <cstdint>
#include <cstring>
#include <vector>
#include <cassert>
#include <algorithm>

// Block header for free list allocator
struct BlockHeader {
    size_t size;
    bool free;
    BlockHeader* next;
    BlockHeader* prev;
};

// Free List Allocator - First Fit
class FreeListAllocator {
    void* memory;
    size_t totalSize;
    BlockHeader* freeList;
    
    static constexpr size_t HEADER_SIZE = sizeof(BlockHeader);
    static constexpr size_t MIN_BLOCK = 16;
    
public:
    FreeListAllocator(size_t size) : totalSize(size) {
        memory = std::malloc(size);
        
        // Initialize with one big free block
        freeList = reinterpret_cast<BlockHeader*>(memory);
        freeList->size = size - HEADER_SIZE;
        freeList->free = true;
        freeList->next = nullptr;
        freeList->prev = nullptr;
    }
    
    ~FreeListAllocator() {
        std::free(memory);
    }
    
    void* allocate(size_t size) {
        size = align(size, 8);
        
        // First fit search
        BlockHeader* block = freeList;
        while (block) {
            if (block->free && block->size >= size) {
                // Split block if possible
                if (block->size >= size + HEADER_SIZE + MIN_BLOCK) {
                    splitBlock(block, size);
                }
                
                block->free = false;
                return reinterpret_cast<char*>(block) + HEADER_SIZE;
            }
            block = block->next;
        }
        
        return nullptr;  // Out of memory
    }
    
    void deallocate(void* ptr) {
        if (!ptr) return;
        
        BlockHeader* block = reinterpret_cast<BlockHeader*>(
            reinterpret_cast<char*>(ptr) - HEADER_SIZE
        );
        
        block->free = true;
        
        // Coalesce with neighbors
        coalesce(block);
    }
    
    void printStats() {
        size_t freeBlocks = 0, usedBlocks = 0;
        size_t freeBytes = 0, usedBytes = 0;
        
        BlockHeader* block = freeList;
        while (block) {
            if (block->free) {
                freeBlocks++;
                freeBytes += block->size;
            } else {
                usedBlocks++;
                usedBytes += block->size;
            }
            block = block->next;
        }
        
        std::cout << "Free: " << freeBlocks << " blocks, " << freeBytes << " bytes\n";
        std::cout << "Used: " << usedBlocks << " blocks, " << usedBytes << " bytes\n";
    }

private:
    size_t align(size_t size, size_t alignment) {
        return (size + alignment - 1) & ~(alignment - 1);
    }
    
    void splitBlock(BlockHeader* block, size_t size) {
        char* newBlockAddr = reinterpret_cast<char*>(block) + HEADER_SIZE + size;
        BlockHeader* newBlock = reinterpret_cast<BlockHeader*>(newBlockAddr);
        
        newBlock->size = block->size - size - HEADER_SIZE;
        newBlock->free = true;
        newBlock->next = block->next;
        newBlock->prev = block;
        
        if (block->next) {
            block->next->prev = newBlock;
        }
        
        block->size = size;
        block->next = newBlock;
    }
    
    void coalesce(BlockHeader* block) {
        // Merge with next
        if (block->next && block->next->free) {
            block->size += HEADER_SIZE + block->next->size;
            block->next = block->next->next;
            if (block->next) {
                block->next->prev = block;
            }
        }
        
        // Merge with previous
        if (block->prev && block->prev->free) {
            block->prev->size += HEADER_SIZE + block->size;
            block->prev->next = block->next;
            if (block->next) {
                block->next->prev = block->prev;
            }
        }
    }
};

// Pool Allocator - Fixed size blocks
template<typename T>
class PoolAllocator {
    struct Node {
        Node* next;
    };
    
    void* memory;
    Node* freeList;
    size_t blockSize;
    size_t blockCount;
    size_t allocatedCount;
    
public:
    PoolAllocator(size_t count) : blockCount(count), allocatedCount(0) {
        blockSize = std::max(sizeof(T), sizeof(Node));
        memory = std::malloc(blockSize * count);
        
        // Initialize free list
        freeList = reinterpret_cast<Node*>(memory);
        Node* current = freeList;
        
        for (size_t i = 0; i < count - 1; i++) {
            current->next = reinterpret_cast<Node*>(
                reinterpret_cast<char*>(current) + blockSize
            );
            current = current->next;
        }
        current->next = nullptr;
    }
    
    ~PoolAllocator() {
        std::free(memory);
    }
    
    template<typename... Args>
    T* allocate(Args&&... args) {
        if (!freeList) return nullptr;
        
        Node* block = freeList;
        freeList = freeList->next;
        allocatedCount++;
        
        return new (block) T(std::forward<Args>(args)...);
    }
    
    void deallocate(T* ptr) {
        if (!ptr) return;
        
        ptr->~T();
        
        Node* node = reinterpret_cast<Node*>(ptr);
        node->next = freeList;
        freeList = node;
        allocatedCount--;
    }
    
    size_t allocated() const { return allocatedCount; }
    size_t available() const { return blockCount - allocatedCount; }
};

// Stack Allocator - LIFO
class StackAllocator {
    void* memory;
    size_t totalSize;
    size_t offset;
    
public:
    StackAllocator(size_t size) : totalSize(size), offset(0) {
        memory = std::malloc(size);
    }
    
    ~StackAllocator() {
        std::free(memory);
    }
    
    void* allocate(size_t size, size_t alignment = 8) {
        size_t aligned = align(offset, alignment);
        
        if (aligned + size > totalSize) {
            return nullptr;
        }
        
        void* ptr = reinterpret_cast<char*>(memory) + aligned;
        offset = aligned + size;
        
        return ptr;
    }
    
    // Reset to a previous position
    void reset(size_t marker = 0) {
        offset = marker;
    }
    
    size_t getMarker() const {
        return offset;
    }

private:
    size_t align(size_t offset, size_t alignment) {
        return (offset + alignment - 1) & ~(alignment - 1);
    }
};

// Example struct
struct GameObject {
    int id;
    float x, y, z;
    std::string name;
    
    GameObject(int i, const std::string& n) : id(i), x(0), y(0), z(0), name(n) {}
};

int main() {
    std::cout << "=== Free List Allocator ===\n";
    {
        FreeListAllocator alloc(1024);
        
        void* p1 = alloc.allocate(100);
        void* p2 = alloc.allocate(200);
        void* p3 = alloc.allocate(50);
        
        std::cout << "After 3 allocations:\n";
        alloc.printStats();
        
        alloc.deallocate(p2);
        std::cout << "\nAfter freeing middle block:\n";
        alloc.printStats();
        
        alloc.deallocate(p1);
        alloc.deallocate(p3);
        std::cout << "\nAfter freeing all:\n";
        alloc.printStats();
    }
    
    std::cout << "\n=== Pool Allocator ===\n";
    {
        PoolAllocator<GameObject> pool(100);
        
        std::vector<GameObject*> objects;
        for (int i = 0; i < 5; i++) {
            objects.push_back(pool.allocate(i, "Object" + std::to_string(i)));
        }
        
        std::cout << "Allocated: " << pool.allocated() << "\n";
        std::cout << "Available: " << pool.available() << "\n";
        
        for (auto* obj : objects) {
            std::cout << "  " << obj->name << " (id=" << obj->id << ")\n";
            pool.deallocate(obj);
        }
        
        std::cout << "After cleanup - Available: " << pool.available() << "\n";
    }
    
    std::cout << "\n=== Stack Allocator ===\n";
    {
        StackAllocator stack(1024);
        
        size_t marker = stack.getMarker();
        
        int* arr = static_cast<int*>(stack.allocate(sizeof(int) * 10));
        for (int i = 0; i < 10; i++) arr[i] = i * i;
        
        double* val = static_cast<double*>(stack.allocate(sizeof(double)));
        *val = 3.14159;
        
        std::cout << "Stack offset: " << stack.getMarker() << " bytes\n";
        std::cout << "Array[5] = " << arr[5] << ", Double = " << *val << "\n";
        
        stack.reset(marker);
        std::cout << "After reset: " << stack.getMarker() << " bytes\n";
    }
    
    return 0;
}
```

## Key Concepts
- **Free list**: Linked list of free blocks
- **First fit**: Find first suitable block
- **Coalescing**: Merge adjacent free blocks
- **Pool allocator**: Fixed-size fast allocation
- **Stack allocator**: LIFO, very fast, bulk free
