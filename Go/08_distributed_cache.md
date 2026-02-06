# 🔵 Project 8: Distributed Cache

## Overview
Build a distributed cache with TCP, gob encoding, and consistent hashing.

## Learning Objectives
- TCP server/client
- Gob encoding for Go values
- Consistent hashing
- Cache eviction policies

## Requirements
1. TCP-based communication
2. GET/SET/DELETE operations
3. TTL support
4. Consistent hashing for distribution

## Implementation

### Step 1: Protocol
```go
// internal/protocol/protocol.go
package protocol

import (
    "encoding/gob"
    "io"
    "time"
)

type Command int

const (
    CmdGet Command = iota
    CmdSet
    CmdDelete
    CmdPing
)

type Request struct {
    Command Command
    Key     string
    Value   []byte
    TTL     time.Duration
}

type Response struct {
    OK    bool
    Value []byte
    Error string
}

func Encode(w io.Writer, v interface{}) error {
    return gob.NewEncoder(w).Encode(v)
}

func Decode(r io.Reader, v interface{}) error {
    return gob.NewDecoder(r).Decode(v)
}
```

### Step 2: Cache Store
```go
// internal/cache/store.go
package cache

import (
    "sync"
    "time"
)

type entry struct {
    value     []byte
    expiresAt time.Time
}

type Store struct {
    mu      sync.RWMutex
    data    map[string]entry
    maxSize int
}

func NewStore(maxSize int) *Store {
    s := &Store{
        data:    make(map[string]entry),
        maxSize: maxSize,
    }
    
    go s.cleanup()
    return s
}

func (s *Store) Get(key string) ([]byte, bool) {
    s.mu.RLock()
    defer s.mu.RUnlock()
    
    e, exists := s.data[key]
    if !exists {
        return nil, false
    }
    
    if !e.expiresAt.IsZero() && time.Now().After(e.expiresAt) {
        return nil, false
    }
    
    return e.value, true
}

func (s *Store) Set(key string, value []byte, ttl time.Duration) {
    s.mu.Lock()
    defer s.mu.Unlock()
    
    var expiresAt time.Time
    if ttl > 0 {
        expiresAt = time.Now().Add(ttl)
    }
    
    s.data[key] = entry{
        value:     value,
        expiresAt: expiresAt,
    }
    
    // Simple eviction if over max size
    if len(s.data) > s.maxSize {
        s.evict()
    }
}

func (s *Store) Delete(key string) bool {
    s.mu.Lock()
    defer s.mu.Unlock()
    
    _, exists := s.data[key]
    delete(s.data, key)
    return exists
}

func (s *Store) evict() {
    // Simple: delete first expired or oldest
    for key, e := range s.data {
        if !e.expiresAt.IsZero() && time.Now().After(e.expiresAt) {
            delete(s.data, key)
            return
        }
    }
    // Delete random key
    for key := range s.data {
        delete(s.data, key)
        return
    }
}

func (s *Store) cleanup() {
    ticker := time.NewTicker(time.Minute)
    defer ticker.Stop()
    
    for range ticker.C {
        s.mu.Lock()
        now := time.Now()
        for key, e := range s.data {
            if !e.expiresAt.IsZero() && now.After(e.expiresAt) {
                delete(s.data, key)
            }
        }
        s.mu.Unlock()
    }
}
```

### Step 3: TCP Server
```go
// internal/server/server.go
package server

import (
    "log"
    "net"
    
    "github.com/yourusername/cache/internal/cache"
    "github.com/yourusername/cache/internal/protocol"
)

type Server struct {
    store    *cache.Store
    listener net.Listener
}

func New(store *cache.Store) *Server {
    return &Server{store: store}
}

func (s *Server) Listen(addr string) error {
    ln, err := net.Listen("tcp", addr)
    if err != nil {
        return err
    }
    s.listener = ln
    
    log.Printf("Cache server listening on %s", addr)
    
    for {
        conn, err := ln.Accept()
        if err != nil {
            log.Printf("Accept error: %v", err)
            continue
        }
        
        go s.handleConnection(conn)
    }
}

func (s *Server) handleConnection(conn net.Conn) {
    defer conn.Close()
    
    for {
        var req protocol.Request
        if err := protocol.Decode(conn, &req); err != nil {
            return
        }
        
        resp := s.handleRequest(req)
        
        if err := protocol.Encode(conn, resp); err != nil {
            return
        }
    }
}

func (s *Server) handleRequest(req protocol.Request) protocol.Response {
    switch req.Command {
    case protocol.CmdGet:
        value, ok := s.store.Get(req.Key)
        if !ok {
            return protocol.Response{OK: false, Error: "key not found"}
        }
        return protocol.Response{OK: true, Value: value}
    
    case protocol.CmdSet:
        s.store.Set(req.Key, req.Value, req.TTL)
        return protocol.Response{OK: true}
    
    case protocol.CmdDelete:
        s.store.Delete(req.Key)
        return protocol.Response{OK: true}
    
    case protocol.CmdPing:
        return protocol.Response{OK: true, Value: []byte("PONG")}
    
    default:
        return protocol.Response{OK: false, Error: "unknown command"}
    }
}
```

### Step 4: Client
```go
// internal/client/client.go
package client

import (
    "net"
    "time"
    
    "github.com/yourusername/cache/internal/protocol"
)

type Client struct {
    conn net.Conn
}

func Connect(addr string) (*Client, error) {
    conn, err := net.Dial("tcp", addr)
    if err != nil {
        return nil, err
    }
    return &Client{conn: conn}, nil
}

func (c *Client) Close() error {
    return c.conn.Close()
}

func (c *Client) Get(key string) ([]byte, error) {
    req := protocol.Request{Command: protocol.CmdGet, Key: key}
    
    if err := protocol.Encode(c.conn, req); err != nil {
        return nil, err
    }
    
    var resp protocol.Response
    if err := protocol.Decode(c.conn, &resp); err != nil {
        return nil, err
    }
    
    if !resp.OK {
        return nil, nil
    }
    return resp.Value, nil
}

func (c *Client) Set(key string, value []byte, ttl time.Duration) error {
    req := protocol.Request{
        Command: protocol.CmdSet,
        Key:     key,
        Value:   value,
        TTL:     ttl,
    }
    
    if err := protocol.Encode(c.conn, req); err != nil {
        return err
    }
    
    var resp protocol.Response
    return protocol.Decode(c.conn, &resp)
}

func (c *Client) Delete(key string) error {
    req := protocol.Request{Command: protocol.CmdDelete, Key: key}
    
    if err := protocol.Encode(c.conn, req); err != nil {
        return err
    }
    
    var resp protocol.Response
    return protocol.Decode(c.conn, &resp)
}
```

### Step 5: Consistent Hashing for Distribution
```go
// internal/hash/consistent.go
package hash

import (
    "hash/crc32"
    "sort"
    "sync"
)

type ConsistentHash struct {
    mu       sync.RWMutex
    replicas int
    ring     []int
    nodes    map[int]string
}

func NewConsistentHash(replicas int) *ConsistentHash {
    return &ConsistentHash{
        replicas: replicas,
        nodes:    make(map[int]string),
    }
}

func (h *ConsistentHash) Add(node string) {
    h.mu.Lock()
    defer h.mu.Unlock()
    
    for i := 0; i < h.replicas; i++ {
        hash := int(crc32.ChecksumIEEE([]byte(fmt.Sprintf("%s:%d", node, i))))
        h.ring = append(h.ring, hash)
        h.nodes[hash] = node
    }
    
    sort.Ints(h.ring)
}

func (h *ConsistentHash) Get(key string) string {
    h.mu.RLock()
    defer h.mu.RUnlock()
    
    if len(h.ring) == 0 {
        return ""
    }
    
    hash := int(crc32.ChecksumIEEE([]byte(key)))
    
    idx := sort.Search(len(h.ring), func(i int) bool {
        return h.ring[i] >= hash
    })
    
    if idx == len(h.ring) {
        idx = 0
    }
    
    return h.nodes[h.ring[idx]]
}
```

## Key Concepts
- **TCP server**: `net.Listen` and connection handling
- **Gob encoding**: Go-native serialization
- **Consistent hashing**: Distribute keys across nodes
- **LRU eviction**: Cache size management
