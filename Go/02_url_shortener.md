# 🔵 Project 2: URL Shortener

## Overview
Build a URL shortener web service with HTTP handlers, maps, and JSON responses.

## Learning Objectives
- HTTP server basics
- Maps for storage
- JSON encoding/decoding
- URL generation

## Requirements
1. Shorten URLs (POST /shorten)
2. Redirect to original (GET /:code)
3. Get URL stats (GET /stats/:code)
4. In-memory storage

## Implementation

### Step 1: Data Models
```go
// internal/shortener/model.go
package shortener

import (
    "crypto/rand"
    "encoding/base64"
    "sync"
    "time"
)

type URL struct {
    Code      string    `json:"code"`
    Original  string    `json:"original_url"`
    ShortURL  string    `json:"short_url"`
    Clicks    int64     `json:"clicks"`
    CreatedAt time.Time `json:"created_at"`
}

type Store struct {
    mu   sync.RWMutex
    urls map[string]*URL
}

func NewStore() *Store {
    return &Store{
        urls: make(map[string]*URL),
    }
}

func (s *Store) Create(originalURL, baseURL string) (*URL, error) {
    code := generateCode(6)
    
    s.mu.Lock()
    defer s.mu.Unlock()
    
    // Ensure unique code
    for s.urls[code] != nil {
        code = generateCode(6)
    }
    
    url := &URL{
        Code:      code,
        Original:  originalURL,
        ShortURL:  baseURL + "/" + code,
        CreatedAt: time.Now(),
    }
    
    s.urls[code] = url
    return url, nil
}

func (s *Store) Get(code string) (*URL, bool) {
    s.mu.RLock()
    defer s.mu.RUnlock()
    
    url, exists := s.urls[code]
    return url, exists
}

func (s *Store) IncrementClicks(code string) {
    s.mu.Lock()
    defer s.mu.Unlock()
    
    if url, exists := s.urls[code]; exists {
        url.Clicks++
    }
}

func generateCode(length int) string {
    bytes := make([]byte, length)
    rand.Read(bytes)
    return base64.URLEncoding.EncodeToString(bytes)[:length]
}
```

### Step 2: HTTP Handlers
```go
// internal/shortener/handler.go
package shortener

import (
    "encoding/json"
    "net/http"
    "strings"
)

type Handler struct {
    store   *Store
    baseURL string
}

func NewHandler(store *Store, baseURL string) *Handler {
    return &Handler{store: store, baseURL: baseURL}
}

type ShortenRequest struct {
    URL string `json:"url"`
}

type ErrorResponse struct {
    Error string `json:"error"`
}

func (h *Handler) Shorten(w http.ResponseWriter, r *http.Request) {
    if r.Method != http.MethodPost {
        h.jsonError(w, "Method not allowed", http.StatusMethodNotAllowed)
        return
    }
    
    var req ShortenRequest
    if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
        h.jsonError(w, "Invalid JSON", http.StatusBadRequest)
        return
    }
    
    if req.URL == "" {
        h.jsonError(w, "URL is required", http.StatusBadRequest)
        return
    }
    
    url, err := h.store.Create(req.URL, h.baseURL)
    if err != nil {
        h.jsonError(w, err.Error(), http.StatusInternalServerError)
        return
    }
    
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusCreated)
    json.NewEncoder(w).Encode(url)
}

func (h *Handler) Redirect(w http.ResponseWriter, r *http.Request) {
    code := strings.TrimPrefix(r.URL.Path, "/")
    
    if code == "" || code == "shorten" || strings.HasPrefix(code, "stats/") {
        http.NotFound(w, r)
        return
    }
    
    url, exists := h.store.Get(code)
    if !exists {
        h.jsonError(w, "URL not found", http.StatusNotFound)
        return
    }
    
    h.store.IncrementClicks(code)
    http.Redirect(w, r, url.Original, http.StatusMovedPermanently)
}

func (h *Handler) Stats(w http.ResponseWriter, r *http.Request) {
    code := strings.TrimPrefix(r.URL.Path, "/stats/")
    
    url, exists := h.store.Get(code)
    if !exists {
        h.jsonError(w, "URL not found", http.StatusNotFound)
        return
    }
    
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(url)
}

func (h *Handler) jsonError(w http.ResponseWriter, message string, status int) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(ErrorResponse{Error: message})
}
```

### Step 3: Router Setup
```go
// internal/shortener/router.go
package shortener

import (
    "net/http"
    "strings"
)

func (h *Handler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
    switch {
    case r.URL.Path == "/shorten" && r.Method == http.MethodPost:
        h.Shorten(w, r)
    case strings.HasPrefix(r.URL.Path, "/stats/"):
        h.Stats(w, r)
    default:
        h.Redirect(w, r)
    }
}
```

### Step 4: Main
```go
// main.go
package main

import (
    "log"
    "net/http"
    
    "github.com/yourusername/url-shortener/internal/shortener"
)

func main() {
    store := shortener.NewStore()
    handler := shortener.NewHandler(store, "http://localhost:8080")
    
    log.Println("Server starting on :8080")
    log.Fatal(http.ListenAndServe(":8080", handler))
}
```

## Usage
```bash
# Shorten URL
curl -X POST http://localhost:8080/shorten \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/very/long/path"}'

# Response
{"code":"abc123","original_url":"https://example.com/very/long/path","short_url":"http://localhost:8080/abc123","clicks":0}

# Redirect (in browser or curl -L)
curl -L http://localhost:8080/abc123

# Get stats
curl http://localhost:8080/stats/abc123
```

## Key Concepts
- **HTTP handlers**: `http.HandlerFunc` pattern
- **Maps**: `map[string]*URL` for O(1) lookups
- **Mutex**: `sync.RWMutex` for thread safety
- **JSON**: `encoding/json` for API responses
