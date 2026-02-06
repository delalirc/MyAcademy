# 🔵 Project 4: Concurrent Web Scraper

## Overview
Build a concurrent web scraper using goroutines, channels, and sync.WaitGroup.

## Learning Objectives
- Goroutines for concurrency
- Channels for communication
- WaitGroup for synchronization
- Rate limiting

## Requirements
1. Scrape multiple URLs concurrently
2. Limit concurrent requests
3. Extract links and text
4. Handle errors gracefully

## Implementation

### Step 1: Types
```go
// internal/scraper/types.go
package scraper

import "time"

type ScrapeResult struct {
    URL       string
    Title     string
    Links     []string
    Text      string
    Status    int
    Error     error
    Duration  time.Duration
}

type Config struct {
    MaxConcurrency int
    Timeout        time.Duration
    RateLimit      time.Duration
    UserAgent      string
}

func DefaultConfig() Config {
    return Config{
        MaxConcurrency: 10,
        Timeout:        30 * time.Second,
        RateLimit:      100 * time.Millisecond,
        UserAgent:      "GoScraper/1.0",
    }
}
```

### Step 2: Scraper
```go
// internal/scraper/scraper.go
package scraper

import (
    "context"
    "io"
    "net/http"
    "regexp"
    "strings"
    "sync"
    "time"
)

var (
    titleRegex = regexp.MustCompile(`<title>([^<]+)</title>`)
    linkRegex  = regexp.MustCompile(`href=["']([^"']+)["']`)
)

type Scraper struct {
    client *http.Client
    config Config
}

func New(config Config) *Scraper {
    return &Scraper{
        client: &http.Client{
            Timeout: config.Timeout,
        },
        config: config,
    }
}

func (s *Scraper) Scrape(ctx context.Context, urls []string) <-chan ScrapeResult {
    results := make(chan ScrapeResult, len(urls))
    jobs := make(chan string, len(urls))
    
    // Semaphore for limiting concurrency
    sem := make(chan struct{}, s.config.MaxConcurrency)
    
    var wg sync.WaitGroup
    
    // Send jobs
    go func() {
        for _, url := range urls {
            jobs <- url
        }
        close(jobs)
    }()
    
    // Worker pool
    for i := 0; i < s.config.MaxConcurrency; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            for url := range jobs {
                select {
                case <-ctx.Done():
                    results <- ScrapeResult{URL: url, Error: ctx.Err()}
                    return
                case sem <- struct{}{}: // Acquire
                    result := s.scrapeURL(ctx, url)
                    results <- result
                    <-sem // Release
                    
                    // Rate limiting
                    time.Sleep(s.config.RateLimit)
                }
            }
        }()
    }
    
    // Close results when done
    go func() {
        wg.Wait()
        close(results)
    }()
    
    return results
}

func (s *Scraper) scrapeURL(ctx context.Context, url string) ScrapeResult {
    start := time.Now()
    result := ScrapeResult{URL: url}
    
    req, err := http.NewRequestWithContext(ctx, "GET", url, nil)
    if err != nil {
        result.Error = err
        return result
    }
    
    req.Header.Set("User-Agent", s.config.UserAgent)
    
    resp, err := s.client.Do(req)
    if err != nil {
        result.Error = err
        return result
    }
    defer resp.Body.Close()
    
    result.Status = resp.StatusCode
    result.Duration = time.Since(start)
    
    if resp.StatusCode != http.StatusOK {
        return result
    }
    
    body, err := io.ReadAll(io.LimitReader(resp.Body, 1<<20)) // 1MB limit
    if err != nil {
        result.Error = err
        return result
    }
    
    html := string(body)
    
    // Extract title
    if matches := titleRegex.FindStringSubmatch(html); len(matches) > 1 {
        result.Title = strings.TrimSpace(matches[1])
    }
    
    // Extract links
    linkMatches := linkRegex.FindAllStringSubmatch(html, -1)
    for _, match := range linkMatches {
        if len(match) > 1 {
            result.Links = append(result.Links, match[1])
        }
    }
    
    return result
}
```

### Step 3: Progress Reporter
```go
// internal/scraper/progress.go
package scraper

import (
    "fmt"
    "sync/atomic"
    "time"
)

type Progress struct {
    total     int
    completed int64
    success   int64
    failed    int64
    startTime time.Time
}

func NewProgress(total int) *Progress {
    return &Progress{
        total:     total,
        startTime: time.Now(),
    }
}

func (p *Progress) Update(result ScrapeResult) {
    atomic.AddInt64(&p.completed, 1)
    if result.Error != nil {
        atomic.AddInt64(&p.failed, 1)
    } else {
        atomic.AddInt64(&p.success, 1)
    }
}

func (p *Progress) Print() {
    completed := atomic.LoadInt64(&p.completed)
    success := atomic.LoadInt64(&p.success)
    failed := atomic.LoadInt64(&p.failed)
    
    elapsed := time.Since(p.startTime).Round(time.Millisecond)
    rate := float64(completed) / elapsed.Seconds()
    
    fmt.Printf("\rProgress: %d/%d (%.1f/s) | Success: %d | Failed: %d | Elapsed: %s",
        completed, p.total, rate, success, failed, elapsed)
}
```

### Step 4: Main
```go
// main.go
package main

import (
    "context"
    "fmt"
    "time"
    
    "github.com/yourusername/scraper/internal/scraper"
)

func main() {
    urls := []string{
        "https://golang.org",
        "https://github.com",
        "https://news.ycombinator.com",
        "https://reddit.com",
        "https://stackoverflow.com",
        // Add more URLs...
    }
    
    config := scraper.DefaultConfig()
    config.MaxConcurrency = 5
    
    s := scraper.New(config)
    progress := scraper.NewProgress(len(urls))
    
    ctx, cancel := context.WithTimeout(context.Background(), 2*time.Minute)
    defer cancel()
    
    results := s.Scrape(ctx, urls)
    
    // Process results
    var allResults []scraper.ScrapeResult
    for result := range results {
        progress.Update(result)
        progress.Print()
        allResults = append(allResults, result)
    }
    
    fmt.Println("\n\n=== Results ===")
    for _, r := range allResults {
        if r.Error != nil {
            fmt.Printf("❌ %s: %v\n", r.URL, r.Error)
        } else {
            fmt.Printf("✓ %s: %s (%d links, %s)\n", 
                r.URL, r.Title, len(r.Links), r.Duration)
        }
    }
}
```

## Key Concepts
- **Goroutines**: `go func()` for concurrent execution
- **Channels**: Communication between goroutines
- **WaitGroup**: Wait for goroutines to complete
- **Semaphore pattern**: Limit concurrency with buffered channel
- **Context**: Cancellation and timeouts
