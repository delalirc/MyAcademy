# ⚡ Project 12: Thread Pool

## Overview
Build a thread pool with futures and task queues.

## Learning Objectives
- std::thread and threading
- Mutex and condition variables
- Futures and promises
- Task queuing

## Implementation

```cpp
#include <iostream>
#include <thread>
#include <mutex>
#include <condition_variable>
#include <queue>
#include <vector>
#include <functional>
#include <future>
#include <atomic>

class ThreadPool {
private:
    std::vector<std::thread> workers;
    std::queue<std::function<void()>> tasks;
    
    std::mutex queueMutex;
    std::condition_variable condition;
    std::atomic<bool> stop{false};
    std::atomic<int> activeTasks{0};
    
    void workerThread() {
        while (true) {
            std::function<void()> task;
            
            {
                std::unique_lock<std::mutex> lock(queueMutex);
                
                condition.wait(lock, [this] {
                    return stop || !tasks.empty();
                });
                
                if (stop && tasks.empty()) {
                    return;
                }
                
                task = std::move(tasks.front());
                tasks.pop();
                activeTasks++;
            }
            
            task();
            activeTasks--;
        }
    }

public:
    ThreadPool(size_t numThreads = std::thread::hardware_concurrency()) {
        for (size_t i = 0; i < numThreads; i++) {
            workers.emplace_back(&ThreadPool::workerThread, this);
        }
    }
    
    ~ThreadPool() {
        stop = true;
        condition.notify_all();
        
        for (auto& worker : workers) {
            if (worker.joinable()) {
                worker.join();
            }
        }
    }
    
    // Submit task and get future
    template<typename F, typename... Args>
    auto submit(F&& f, Args&&... args) 
        -> std::future<typename std::invoke_result<F, Args...>::type> 
    {
        using ReturnType = typename std::invoke_result<F, Args...>::type;
        
        auto task = std::make_shared<std::packaged_task<ReturnType()>>(
            std::bind(std::forward<F>(f), std::forward<Args>(args)...)
        );
        
        std::future<ReturnType> result = task->get_future();
        
        {
            std::unique_lock<std::mutex> lock(queueMutex);
            if (stop) {
                throw std::runtime_error("ThreadPool is stopped");
            }
            tasks.emplace([task]() { (*task)(); });
        }
        
        condition.notify_one();
        return result;
    }
    
    // Wait for all tasks to complete
    void waitAll() {
        while (activeTasks > 0 || !tasks.empty()) {
            std::this_thread::yield();
        }
    }
    
    size_t queueSize() {
        std::unique_lock<std::mutex> lock(queueMutex);
        return tasks.size();
    }
    
    size_t workerCount() const {
        return workers.size();
    }
};

// Parallel algorithms using thread pool
class ParallelAlgorithms {
    ThreadPool& pool;
    
public:
    ParallelAlgorithms(ThreadPool& p) : pool(p) {}
    
    template<typename Iterator, typename Func>
    void forEach(Iterator begin, Iterator end, Func f) {
        std::vector<std::future<void>> futures;
        
        for (auto it = begin; it != end; ++it) {
            futures.push_back(pool.submit([&f, it]() {
                f(*it);
            }));
        }
        
        for (auto& future : futures) {
            future.wait();
        }
    }
    
    template<typename T, typename Func>
    T parallelReduce(const std::vector<T>& data, T init, Func f) {
        if (data.empty()) return init;
        
        size_t numChunks = pool.workerCount();
        size_t chunkSize = (data.size() + numChunks - 1) / numChunks;
        
        std::vector<std::future<T>> futures;
        
        for (size_t i = 0; i < numChunks; i++) {
            size_t start = i * chunkSize;
            size_t end = std::min(start + chunkSize, data.size());
            
            if (start >= data.size()) break;
            
            futures.push_back(pool.submit([&data, start, end, init, &f]() {
                T result = init;
                for (size_t j = start; j < end; j++) {
                    result = f(result, data[j]);
                }
                return result;
            }));
        }
        
        T result = init;
        for (auto& future : futures) {
            result = f(result, future.get());
        }
        
        return result;
    }
};

int main() {
    std::cout << "Thread Pool with " << std::thread::hardware_concurrency() 
              << " threads\n\n";
    
    ThreadPool pool(4);
    
    // Submit tasks and get futures
    std::cout << "=== Basic Usage ===\n";
    std::vector<std::future<int>> results;
    
    for (int i = 0; i < 10; i++) {
        results.push_back(pool.submit([i]() {
            std::this_thread::sleep_for(std::chrono::milliseconds(100));
            return i * i;
        }));
    }
    
    for (int i = 0; i < 10; i++) {
        std::cout << "Result " << i << ": " << results[i].get() << "\n";
    }
    
    // Parallel algorithms
    std::cout << "\n=== Parallel Reduce ===\n";
    ParallelAlgorithms algo(pool);
    
    std::vector<int> numbers(1000000);
    for (int i = 0; i < 1000000; i++) {
        numbers[i] = i + 1;
    }
    
    auto start = std::chrono::high_resolution_clock::now();
    
    long long sum = algo.parallelReduce<long long>(
        std::vector<long long>(numbers.begin(), numbers.end()),
        0LL,
        [](long long a, long long b) { return a + b; }
    );
    
    auto end = std::chrono::high_resolution_clock::now();
    auto duration = std::chrono::duration_cast<std::chrono::milliseconds>(end - start);
    
    std::cout << "Sum of 1 to 1000000: " << sum << "\n";
    std::cout << "Time: " << duration.count() << "ms\n";
    
    return 0;
}
```

## Key Concepts
- **std::thread**: OS thread wrapper
- **std::mutex**: Mutual exclusion
- **std::condition_variable**: Thread synchronization
- **std::future/promise**: Async result passing
- **std::packaged_task**: Wrap callable with future
