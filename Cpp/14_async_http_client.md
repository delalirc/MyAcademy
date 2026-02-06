# ⚡ Project 14: Async HTTP Client

## Overview
Build an async HTTP client with coroutines (C++20).

## Learning Objectives
- C++20 coroutines
- Async I/O patterns
- HTTP protocol
- Promise/Awaitable

## Implementation

```cpp
#include <iostream>
#include <string>
#include <map>
#include <sstream>
#include <coroutine>
#include <functional>
#include <queue>
#include <thread>
#include <mutex>
#include <condition_variable>

// Simplified async I/O simulation
class EventLoop {
    std::queue<std::function<void()>> tasks;
    std::mutex mutex;
    std::condition_variable cv;
    bool running = true;
    
public:
    void post(std::function<void()> task) {
        std::lock_guard<std::mutex> lock(mutex);
        tasks.push(std::move(task));
        cv.notify_one();
    }
    
    void run() {
        while (running) {
            std::unique_lock<std::mutex> lock(mutex);
            cv.wait(lock, [this] { return !tasks.empty() || !running; });
            
            if (!tasks.empty()) {
                auto task = std::move(tasks.front());
                tasks.pop();
                lock.unlock();
                task();
            }
        }
    }
    
    void stop() {
        running = false;
        cv.notify_all();
    }
};

// Task coroutine type
template<typename T>
struct Task {
    struct promise_type {
        T value;
        std::exception_ptr exception;
        std::coroutine_handle<> continuation;
        
        Task get_return_object() {
            return Task{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        
        std::suspend_never initial_suspend() { return {}; }
        
        auto final_suspend() noexcept {
            struct Awaiter {
                std::coroutine_handle<> continuation;
                bool await_ready() noexcept { return false; }
                void await_suspend(std::coroutine_handle<>) noexcept {
                    if (continuation) continuation.resume();
                }
                void await_resume() noexcept {}
            };
            return Awaiter{continuation};
        }
        
        void return_value(T val) { value = std::move(val); }
        void unhandled_exception() { exception = std::current_exception(); }
    };
    
    std::coroutine_handle<promise_type> handle;
    
    Task(std::coroutine_handle<promise_type> h) : handle(h) {}
    Task(Task&& other) : handle(other.handle) { other.handle = nullptr; }
    ~Task() { if (handle) handle.destroy(); }
    
    bool await_ready() { return handle.done(); }
    
    void await_suspend(std::coroutine_handle<> caller) {
        handle.promise().continuation = caller;
    }
    
    T await_resume() {
        if (handle.promise().exception) {
            std::rethrow_exception(handle.promise().exception);
        }
        return std::move(handle.promise().value);
    }
    
    T get() {
        while (!handle.done()) {
            std::this_thread::yield();
        }
        if (handle.promise().exception) {
            std::rethrow_exception(handle.promise().exception);
        }
        return handle.promise().value;
    }
};

// Void specialization
template<>
struct Task<void> {
    struct promise_type {
        std::exception_ptr exception;
        std::coroutine_handle<> continuation;
        
        Task get_return_object() {
            return Task{std::coroutine_handle<promise_type>::from_promise(*this)};
        }
        std::suspend_never initial_suspend() { return {}; }
        auto final_suspend() noexcept {
            struct Awaiter {
                std::coroutine_handle<> continuation;
                bool await_ready() noexcept { return false; }
                void await_suspend(std::coroutine_handle<>) noexcept {
                    if (continuation) continuation.resume();
                }
                void await_resume() noexcept {}
            };
            return Awaiter{continuation};
        }
        void return_void() {}
        void unhandled_exception() { exception = std::current_exception(); }
    };
    
    std::coroutine_handle<promise_type> handle;
    
    Task(std::coroutine_handle<promise_type> h) : handle(h) {}
    ~Task() { if (handle) handle.destroy(); }
};

// HTTP types
struct HttpRequest {
    std::string method;
    std::string url;
    std::map<std::string, std::string> headers;
    std::string body;
};

struct HttpResponse {
    int statusCode;
    std::string statusText;
    std::map<std::string, std::string> headers;
    std::string body;
};

// Simulated async HTTP client
class HttpClient {
    EventLoop& loop;
    
public:
    HttpClient(EventLoop& l) : loop(l) {}
    
    Task<HttpResponse> get(const std::string& url) {
        // Simulate async delay
        co_await simulateDelay(100);
        
        HttpResponse response;
        response.statusCode = 200;
        response.statusText = "OK";
        response.headers["Content-Type"] = "application/json";
        response.body = R"({"message": "Hello from )" + url + R"("})";
        
        co_return response;
    }
    
    Task<HttpResponse> post(const std::string& url, const std::string& body) {
        co_await simulateDelay(150);
        
        HttpResponse response;
        response.statusCode = 201;
        response.statusText = "Created";
        response.headers["Content-Type"] = "application/json";
        response.body = R"({"status": "created", "url": ")" + url + R"("})";
        
        co_return response;
    }
    
private:
    auto simulateDelay(int ms) {
        struct Awaiter {
            EventLoop& loop;
            int ms;
            
            bool await_ready() { return false; }
            
            void await_suspend(std::coroutine_handle<> h) {
                std::thread([this, h]() {
                    std::this_thread::sleep_for(std::chrono::milliseconds(ms));
                    loop.post([h]() { h.resume(); });
                }).detach();
            }
            
            void await_resume() {}
        };
        return Awaiter{loop, ms};
    }
};

// Example usage
Task<void> fetchData(HttpClient& client) {
    std::cout << "Fetching data...\n";
    
    auto response1 = co_await client.get("https://api.example.com/users");
    std::cout << "GET /users: " << response1.statusCode << "\n";
    std::cout << "Body: " << response1.body << "\n\n";
    
    auto response2 = co_await client.post("https://api.example.com/users", 
                                          R"({"name": "Alice"})");
    std::cout << "POST /users: " << response2.statusCode << "\n";
    std::cout << "Body: " << response2.body << "\n";
}

int main() {
    EventLoop loop;
    HttpClient client(loop);
    
    std::thread loopThread([&loop]() {
        loop.run();
    });
    
    auto task = fetchData(client);
    
    // Wait a bit for tasks to complete
    std::this_thread::sleep_for(std::chrono::seconds(1));
    
    loop.stop();
    loopThread.join();
    
    std::cout << "\nDone!\n";
    
    return 0;
}
```

## Compile
```bash
g++ -std=c++20 -fcoroutines -o http_client http_client.cpp -lpthread
```

## Key Concepts
- **Coroutines**: `co_await`, `co_return`
- **Promise type**: Coroutine customization
- **Awaitable**: Custom await points
- **Event loop**: Task scheduling
