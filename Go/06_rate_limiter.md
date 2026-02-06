# 🔵 Project 6: Rate Limiter

## Overview
Build a rate limiter using time.Ticker, token bucket algorithm, and interfaces.

## Learning Objectives
- Token bucket algorithm
- time.Ticker for periodic events
- Interface design
- Middleware integration

## Requirements
1. Token bucket rate limiting
2. Per-client limiting
3. Sliding window support
4. HTTP middleware

## Implementation

### Step 1: Interface and Token Bucket
```go
// internal/ratelimit/limiter.go
package ratelimit

import (
    "sync"
    "time"
)

type Limiter interface {
    Allow(key string) bool
    AllowN(key string, n int) bool
}

type TokenBucket struct {
    rate       float64       // tokens per second
    burst      int           // max tokens
    mu         sync.Mutex
    buckets    map[string]*bucket
    cleanupInterval time.Duration
}

type bucket struct {
    tokens    float64
    lastCheck time.Time
}

func NewTokenBucket(rate float64, burst int) *TokenBucket {
    tb := &TokenBucket{
        rate:            rate,
        burst:           burst,
        buckets:         make(map[string]*bucket),
        cleanupInterval: time.Minute,
    }
    
    go tb.cleanup()
    return tb
}

func (tb *TokenBucket) Allow(key string) bool {
    return tb.AllowN(key, 1)
}

func (tb *TokenBucket) AllowN(key string, n int) bool {
    tb.mu.Lock()
    defer tb.mu.Unlock()
    
    now := time.Now()
    b, exists := tb.buckets[key]
    
    if !exists {
        b = &bucket{
            tokens:    float64(tb.burst),
            lastCheck: now,
        }
        tb.buckets[key] = b
    }
    
    // Add tokens based on time elapsed
    elapsed := now.Sub(b.lastCheck).Seconds()
    b.tokens += elapsed * tb.rate
    if b.tokens > float64(tb.burst) {
        b.tokens = float64(tb.burst)
    }
    b.lastCheck = now
    
    // Check if we have enough tokens
    if b.tokens >= float64(n) {
        b.tokens -= float64(n)
        return true
    }
    
    return false
}

func (tb *TokenBucket) cleanup() {
    ticker := time.NewTicker(tb.cleanupInterval)
    defer ticker.Stop()
    
    for range ticker.C {
        tb.mu.Lock()
        threshold := time.Now().Add(-5 * time.Minute)
        for key, b := range tb.buckets {
            if b.lastCheck.Before(threshold) {
                delete(tb.buckets, key)
            }
        }
        tb.mu.Unlock()
    }
}
```

### Step 2: Sliding Window
```go
// internal/ratelimit/sliding_window.go
package ratelimit

import (
    "sync"
    "time"
)

type SlidingWindow struct {
    limit    int
    window   time.Duration
    mu       sync.Mutex
    requests map[string][]time.Time
}

func NewSlidingWindow(limit int, window time.Duration) *SlidingWindow {
    sw := &SlidingWindow{
        limit:    limit,
        window:   window,
        requests: make(map[string][]time.Time),
    }
    
    go sw.cleanup()
    return sw
}

func (sw *SlidingWindow) Allow(key string) bool {
    return sw.AllowN(key, 1)
}

func (sw *SlidingWindow) AllowN(key string, n int) bool {
    sw.mu.Lock()
    defer sw.mu.Unlock()
    
    now := time.Now()
    windowStart := now.Add(-sw.window)
    
    // Get or create request slice
    requests := sw.requests[key]
    
    // Filter out old requests
    var valid []time.Time
    for _, t := range requests {
        if t.After(windowStart) {
            valid = append(valid, t)
        }
    }
    
    // Check if under limit
    if len(valid)+n > sw.limit {
        sw.requests[key] = valid
        return false
    }
    
    // Add new request timestamps
    for i := 0; i < n; i++ {
        valid = append(valid, now)
    }
    sw.requests[key] = valid
    
    return true
}

func (sw *SlidingWindow) cleanup() {
    ticker := time.NewTicker(sw.window)
    defer ticker.Stop()
    
    for range ticker.C {
        sw.mu.Lock()
        now := time.Now()
        windowStart := now.Add(-sw.window)
        
        for key, requests := range sw.requests {
            var valid []time.Time
            for _, t := range requests {
                if t.After(windowStart) {
                    valid = append(valid, t)
                }
            }
            if len(valid) == 0 {
                delete(sw.requests, key)
            } else {
                sw.requests[key] = valid
            }
        }
        sw.mu.Unlock()
    }
}
```

### Step 3: HTTP Middleware
```go
// internal/ratelimit/middleware.go
package ratelimit

import (
    "encoding/json"
    "net/http"
    "strconv"
    "time"
)

type KeyExtractor func(*http.Request) string

func IPKeyExtractor(r *http.Request) string {
    // Get IP from X-Forwarded-For or RemoteAddr
    if xff := r.Header.Get("X-Forwarded-For"); xff != "" {
        return xff
    }
    return r.RemoteAddr
}

func Middleware(limiter Limiter, keyExtractor KeyExtractor) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            key := keyExtractor(r)
            
            if !limiter.Allow(key) {
                w.Header().Set("Content-Type", "application/json")
                w.Header().Set("Retry-After", "1")
                w.WriteHeader(http.StatusTooManyRequests)
                
                json.NewEncoder(w).Encode(map[string]string{
                    "error": "Rate limit exceeded",
                })
                return
            }
            
            next.ServeHTTP(w, r)
        })
    }
}
```

### Step 4: Usage
```go
// main.go
package main

import (
    "fmt"
    "net/http"
    "time"
    
    "github.com/yourusername/ratelimit/internal/ratelimit"
)

func main() {
    // Create limiter: 10 requests per second, burst of 20
    limiter := ratelimit.NewTokenBucket(10, 20)
    
    // Alternative: 100 requests per minute sliding window
    // limiter := ratelimit.NewSlidingWindow(100, time.Minute)
    
    mux := http.NewServeMux()
    mux.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintln(w, "Hello, World!")
    })
    
    // Apply rate limiting middleware
    handler := ratelimit.Middleware(limiter, ratelimit.IPKeyExtractor)(mux)
    
    fmt.Println("Server starting on :8080")
    http.ListenAndServe(":8080", handler)
}
```

### Step 5: Testing
```bash
# Test rate limiting with parallel requests
for i in {1..30}; do
    curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/ &
done
wait
```

## Key Concepts
- **Token bucket**: Classic rate limiting algorithm
- **time.Ticker**: Periodic cleanup
- **Interfaces**: `Limiter` for different implementations
- **Goroutines**: Background cleanup
