# 🔵 Project 14: Load Balancer

## Overview
Build a reverse proxy load balancer with health checks and multiple algorithms.

## Learning Objectives
- Reverse proxy
- Health checking
- Load balancing algorithms
- Connection pooling

## Requirements
1. Round-robin and weighted algorithms
2. Health checks
3. Connection draining
4. Metrics collection

## Implementation

### Step 1: Backend Server
```go
// internal/lb/backend.go
package lb

import (
    "net/http"
    "net/http/httputil"
    "net/url"
    "sync"
    "sync/atomic"
    "time"
)

type Backend struct {
    URL          *url.URL
    Alive        atomic.Bool
    Weight       int
    Connections  atomic.Int64
    proxy        *httputil.ReverseProxy
    mu           sync.RWMutex
    lastChecked  time.Time
}

func NewBackend(rawURL string, weight int) (*Backend, error) {
    u, err := url.Parse(rawURL)
    if err != nil {
        return nil, err
    }
    
    b := &Backend{
        URL:    u,
        Weight: weight,
    }
    b.Alive.Store(true)
    
    b.proxy = httputil.NewSingleHostReverseProxy(u)
    b.proxy.ErrorHandler = func(w http.ResponseWriter, r *http.Request, err error) {
        b.Alive.Store(false)
        http.Error(w, "Service unavailable", http.StatusServiceUnavailable)
    }
    
    return b, nil
}

func (b *Backend) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    b.Connections.Add(1)
    defer b.Connections.Add(-1)
    
    b.proxy.ServeHTTP(w, r)
}

func (b *Backend) IsAlive() bool {
    return b.Alive.Load()
}

func (b *Backend) SetAlive(alive bool) {
    b.Alive.Store(alive)
}
```

### Step 2: Load Balancing Algorithms
```go
// internal/lb/algorithm.go
package lb

import (
    "sync/atomic"
)

type Algorithm interface {
    Next([]*Backend) *Backend
}

// Round Robin
type RoundRobin struct {
    current atomic.Uint64
}

func (r *RoundRobin) Next(backends []*Backend) *Backend {
    alive := filterAlive(backends)
    if len(alive) == 0 {
        return nil
    }
    
    idx := r.current.Add(1) % uint64(len(alive))
    return alive[idx]
}

// Weighted Round Robin
type WeightedRoundRobin struct {
    current atomic.Uint64
}

func (w *WeightedRoundRobin) Next(backends []*Backend) *Backend {
    alive := filterAlive(backends)
    if len(alive) == 0 {
        return nil
    }
    
    // Build weighted list
    var weighted []*Backend
    for _, b := range alive {
        for i := 0; i < b.Weight; i++ {
            weighted = append(weighted, b)
        }
    }
    
    idx := w.current.Add(1) % uint64(len(weighted))
    return weighted[idx]
}

// Least Connections
type LeastConnections struct{}

func (l *LeastConnections) Next(backends []*Backend) *Backend {
    alive := filterAlive(backends)
    if len(alive) == 0 {
        return nil
    }
    
    var selected *Backend
    minConn := int64(^uint64(0) >> 1) // Max int64
    
    for _, b := range alive {
        conn := b.Connections.Load()
        if conn < minConn {
            minConn = conn
            selected = b
        }
    }
    
    return selected
}

func filterAlive(backends []*Backend) []*Backend {
    var alive []*Backend
    for _, b := range backends {
        if b.IsAlive() {
            alive = append(alive, b)
        }
    }
    return alive
}
```

### Step 3: Health Checker
```go
// internal/lb/health.go
package lb

import (
    "context"
    "net/http"
    "time"
)

type HealthChecker struct {
    backends []*Backend
    interval time.Duration
    timeout  time.Duration
    client   *http.Client
}

func NewHealthChecker(backends []*Backend, interval, timeout time.Duration) *HealthChecker {
    return &HealthChecker{
        backends: backends,
        interval: interval,
        timeout:  timeout,
        client: &http.Client{
            Timeout: timeout,
        },
    }
}

func (h *HealthChecker) Start(ctx context.Context) {
    ticker := time.NewTicker(h.interval)
    defer ticker.Stop()
    
    // Initial check
    h.checkAll()
    
    for {
        select {
        case <-ctx.Done():
            return
        case <-ticker.C:
            h.checkAll()
        }
    }
}

func (h *HealthChecker) checkAll() {
    for _, b := range h.backends {
        go h.check(b)
    }
}

func (h *HealthChecker) check(b *Backend) {
    healthURL := b.URL.String() + "/health"
    
    resp, err := h.client.Get(healthURL)
    if err != nil {
        b.SetAlive(false)
        return
    }
    defer resp.Body.Close()
    
    b.SetAlive(resp.StatusCode == http.StatusOK)
}
```

### Step 4: Load Balancer
```go
// internal/lb/loadbalancer.go
package lb

import (
    "context"
    "net/http"
    "sync"
    "time"
)

type LoadBalancer struct {
    backends      []*Backend
    algorithm     Algorithm
    healthChecker *HealthChecker
    mu            sync.RWMutex
}

func New(algorithm Algorithm) *LoadBalancer {
    return &LoadBalancer{
        algorithm: algorithm,
    }
}

func (lb *LoadBalancer) AddBackend(rawURL string, weight int) error {
    backend, err := NewBackend(rawURL, weight)
    if err != nil {
        return err
    }
    
    lb.mu.Lock()
    lb.backends = append(lb.backends, backend)
    lb.mu.Unlock()
    
    return nil
}

func (lb *LoadBalancer) Start(ctx context.Context) {
    lb.healthChecker = NewHealthChecker(lb.backends, 10*time.Second, 5*time.Second)
    go lb.healthChecker.Start(ctx)
}

func (lb *LoadBalancer) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    lb.mu.RLock()
    backend := lb.algorithm.Next(lb.backends)
    lb.mu.RUnlock()
    
    if backend == nil {
        http.Error(w, "No available backends", http.StatusServiceUnavailable)
        return
    }
    
    backend.ServeHTTP(w, r)
}
```

### Step 5: Main
```go
// main.go
package main

import (
    "context"
    "log"
    "net/http"
    
    "github.com/yourusername/loadbalancer/internal/lb"
)

func main() {
    balancer := lb.New(&lb.LeastConnections{})
    
    balancer.AddBackend("http://localhost:8081", 1)
    balancer.AddBackend("http://localhost:8082", 2)
    balancer.AddBackend("http://localhost:8083", 1)
    
    ctx := context.Background()
    balancer.Start(ctx)
    
    log.Println("Load balancer listening on :8080")
    log.Fatal(http.ListenAndServe(":8080", balancer))
}
```

## Key Concepts
- **Reverse proxy**: `httputil.ReverseProxy`
- **Algorithms**: Round-robin, weighted, least-connections
- **Health checks**: Periodic backend validation
- **Atomic operations**: Thread-safe counters

