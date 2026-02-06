# 🔵 Project 9: Worker Pool

## Overview
Build a generic worker pool using Go 1.18+ generics and channel patterns.

## Learning Objectives
- Go generics
- Worker pool pattern
- Graceful shutdown
- Result aggregation

## Requirements
1. Generic job processing
2. Configurable worker count
3. Result collection
4. Graceful shutdown

## Implementation

### Step 1: Generic Types
```go
// internal/pool/types.go
package pool

import "context"

type Job[T any, R any] struct {
    ID    int
    Input T
}

type Result[R any] struct {
    JobID int
    Value R
    Error error
}

type Worker[T any, R any] func(ctx context.Context, input T) (R, error)
```

### Step 2: Pool Implementation
```go
// internal/pool/pool.go
package pool

import (
    "context"
    "sync"
)

type Pool[T any, R any] struct {
    workers   int
    workerFn  Worker[T, R]
    jobs      chan Job[T, R]
    results   chan Result[R]
    wg        sync.WaitGroup
}

func New[T any, R any](workers int, workerFn Worker[T, R]) *Pool[T, R] {
    return &Pool[T, R]{
        workers:  workers,
        workerFn: workerFn,
        jobs:     make(chan Job[T, R], workers*2),
        results:  make(chan Result[R], workers*2),
    }
}

func (p *Pool[T, R]) Start(ctx context.Context) {
    for i := 0; i < p.workers; i++ {
        p.wg.Add(1)
        go p.worker(ctx, i)
    }
}

func (p *Pool[T, R]) worker(ctx context.Context, id int) {
    defer p.wg.Done()
    
    for {
        select {
        case <-ctx.Done():
            return
        case job, ok := <-p.jobs:
            if !ok {
                return
            }
            
            result, err := p.workerFn(ctx, job.Input)
            
            select {
            case p.results <- Result[R]{
                JobID: job.ID,
                Value: result,
                Error: err,
            }:
            case <-ctx.Done():
                return
            }
        }
    }
}

func (p *Pool[T, R]) Submit(job Job[T, R]) {
    p.jobs <- job
}

func (p *Pool[T, R]) Results() <-chan Result[R] {
    return p.results
}

func (p *Pool[T, R]) Close() {
    close(p.jobs)
}

func (p *Pool[T, R]) Wait() {
    p.wg.Wait()
    close(p.results)
}
```

### Step 3: Batch Processing
```go
// internal/pool/batch.go
package pool

import (
    "context"
    "sync"
)

func Process[T any, R any](
    ctx context.Context,
    inputs []T,
    workers int,
    fn Worker[T, R],
) ([]Result[R], error) {
    pool := New[T, R](workers, fn)
    pool.Start(ctx)
    
    // Submit jobs
    go func() {
        for i, input := range inputs {
            pool.Submit(Job[T, R]{ID: i, Input: input})
        }
        pool.Close()
    }()
    
    // Collect results
    var results []Result[R]
    var mu sync.Mutex
    
    done := make(chan struct{})
    go func() {
        for result := range pool.Results() {
            mu.Lock()
            results = append(results, result)
            mu.Unlock()
        }
        close(done)
    }()
    
    pool.Wait()
    <-done
    
    return results, ctx.Err()
}

// Map applies fn to each input and returns results in order
func Map[T any, R any](
    ctx context.Context,
    inputs []T,
    workers int,
    fn Worker[T, R],
) ([]R, error) {
    results, err := Process(ctx, inputs, workers, fn)
    if err != nil {
        return nil, err
    }
    
    // Sort by job ID to maintain order
    output := make([]R, len(inputs))
    for _, r := range results {
        if r.Error != nil {
            return nil, r.Error
        }
        output[r.JobID] = r.Value
    }
    
    return output, nil
}
```

### Step 4: Rate-Limited Pool
```go
// internal/pool/ratelimited.go
package pool

import (
    "context"
    "time"
)

type RateLimitedPool[T any, R any] struct {
    *Pool[T, R]
    interval time.Duration
    ticker   *time.Ticker
}

func NewRateLimited[T any, R any](
    workers int,
    ratePerSecond float64,
    workerFn Worker[T, R],
) *RateLimitedPool[T, R] {
    interval := time.Duration(float64(time.Second) / ratePerSecond)
    
    // Wrap worker with rate limiting
    rateLimitedFn := func(ctx context.Context, input T) (R, error) {
        return workerFn(ctx, input)
    }
    
    return &RateLimitedPool[T, R]{
        Pool:     New(workers, rateLimitedFn),
        interval: interval,
    }
}

func (p *RateLimitedPool[T, R]) Start(ctx context.Context) {
    p.ticker = time.NewTicker(p.interval)
    
    for i := 0; i < p.workers; i++ {
        p.wg.Add(1)
        go p.rateLimitedWorker(ctx)
    }
}

func (p *RateLimitedPool[T, R]) rateLimitedWorker(ctx context.Context) {
    defer p.wg.Done()
    
    for {
        select {
        case <-ctx.Done():
            return
        case <-p.ticker.C:
            select {
            case job, ok := <-p.jobs:
                if !ok {
                    return
                }
                
                result, err := p.workerFn(ctx, job.Input)
                p.results <- Result[R]{
                    JobID: job.ID,
                    Value: result,
                    Error: err,
                }
            default:
                // No job available
            }
        }
    }
}
```

### Step 5: Usage Examples
```go
// main.go
package main

import (
    "context"
    "fmt"
    "net/http"
    "time"
    
    "github.com/yourusername/workerpool/internal/pool"
)

func main() {
    ctx := context.Background()
    
    // Example 1: Fetch URLs concurrently
    urls := []string{
        "https://golang.org",
        "https://github.com",
        "https://google.com",
    }
    
    fetcher := func(ctx context.Context, url string) (int, error) {
        req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
        resp, err := http.DefaultClient.Do(req)
        if err != nil {
            return 0, err
        }
        defer resp.Body.Close()
        return resp.StatusCode, nil
    }
    
    results, _ := pool.Map(ctx, urls, 3, fetcher)
    fmt.Println("Status codes:", results)
    
    // Example 2: Process numbers
    numbers := []int{1, 2, 3, 4, 5, 6, 7, 8, 9, 10}
    
    square := func(ctx context.Context, n int) (int, error) {
        time.Sleep(100 * time.Millisecond) // Simulate work
        return n * n, nil
    }
    
    squares, _ := pool.Map(ctx, numbers, 4, square)
    fmt.Println("Squares:", squares)
}
```

## Key Concepts
- **Generics**: `Pool[T any, R any]` for type-safe pools
- **Channel patterns**: Jobs in, results out
- **Graceful shutdown**: Context cancellation
- **Rate limiting**: Control throughput
