# 🔵 Project 11: Database from Scratch

## Overview
Build a simple key-value database with B-trees, file storage, and ACID basics.

## Learning Objectives
- B-tree data structure
- File-based storage
- Write-ahead logging
- Serialization

## Requirements
1. B-tree index
2. Persistent storage
3. CRUD operations
4. Basic transactions

## Implementation

### Step 1: B-Tree Node
```go
// internal/btree/node.go
package btree

const MaxKeys = 4 // Minimum degree t=3, max 2t-1 keys

type Node struct {
    Keys     [][]byte
    Values   [][]byte
    Children []*Node
    IsLeaf   bool
}

func NewNode(isLeaf bool) *Node {
    return &Node{
        Keys:     make([][]byte, 0, MaxKeys),
        Values:   make([][]byte, 0, MaxKeys),
        Children: make([]*Node, 0, MaxKeys+1),
        IsLeaf:   isLeaf,
    }
}

func (n *Node) IsFull() bool {
    return len(n.Keys) >= MaxKeys
}

func (n *Node) Search(key []byte) ([]byte, bool) {
    i := n.findKeyIndex(key)
    
    if i < len(n.Keys) && bytes.Equal(n.Keys[i], key) {
        return n.Values[i], true
    }
    
    if n.IsLeaf {
        return nil, false
    }
    
    return n.Children[i].Search(key)
}

func (n *Node) findKeyIndex(key []byte) int {
    i := 0
    for i < len(n.Keys) && bytes.Compare(key, n.Keys[i]) > 0 {
        i++
    }
    return i
}
```

### Step 2: B-Tree
```go
// internal/btree/btree.go
package btree

import "bytes"

type BTree struct {
    Root *Node
}

func New() *BTree {
    return &BTree{
        Root: NewNode(true),
    }
}

func (t *BTree) Search(key []byte) ([]byte, bool) {
    if t.Root == nil {
        return nil, false
    }
    return t.Root.Search(key)
}

func (t *BTree) Insert(key, value []byte) {
    root := t.Root
    
    if root.IsFull() {
        newRoot := NewNode(false)
        newRoot.Children = append(newRoot.Children, root)
        t.splitChild(newRoot, 0)
        t.Root = newRoot
        t.insertNonFull(newRoot, key, value)
    } else {
        t.insertNonFull(root, key, value)
    }
}

func (t *BTree) insertNonFull(n *Node, key, value []byte) {
    i := n.findKeyIndex(key)
    
    // Update if key exists
    if i < len(n.Keys) && bytes.Equal(n.Keys[i], key) {
        n.Values[i] = value
        return
    }
    
    if n.IsLeaf {
        // Insert into leaf
        n.Keys = append(n.Keys[:i], append([][]byte{key}, n.Keys[i:]...)...)
        n.Values = append(n.Values[:i], append([][]byte{value}, n.Values[i:]...)...)
    } else {
        if n.Children[i].IsFull() {
            t.splitChild(n, i)
            if bytes.Compare(key, n.Keys[i]) > 0 {
                i++
            }
        }
        t.insertNonFull(n.Children[i], key, value)
    }
}

func (t *BTree) splitChild(parent *Node, index int) {
    child := parent.Children[index]
    mid := MaxKeys / 2
    
    newNode := NewNode(child.IsLeaf)
    
    // Move half of keys/values to new node
    newNode.Keys = append(newNode.Keys, child.Keys[mid+1:]...)
    newNode.Values = append(newNode.Values, child.Values[mid+1:]...)
    
    if !child.IsLeaf {
        newNode.Children = append(newNode.Children, child.Children[mid+1:]...)
        child.Children = child.Children[:mid+1]
    }
    
    // Insert middle key into parent
    midKey := child.Keys[mid]
    midValue := child.Values[mid]
    
    child.Keys = child.Keys[:mid]
    child.Values = child.Values[:mid]
    
    // Insert into parent
    parent.Keys = append(parent.Keys[:index], append([][]byte{midKey}, parent.Keys[index:]...)...)
    parent.Values = append(parent.Values[:index], append([][]byte{midValue}, parent.Values[index:]...)...)
    parent.Children = append(parent.Children[:index+1], append([]*Node{newNode}, parent.Children[index+1:]...)...)
}
```

### Step 3: Storage Engine
```go
// internal/storage/engine.go
package storage

import (
    "encoding/binary"
    "os"
    "sync"
)

const PageSize = 4096

type Page struct {
    ID   uint32
    Data [PageSize - 4]byte
}

type Storage struct {
    mu   sync.RWMutex
    file *os.File
    wal  *WAL
}

func Open(path string) (*Storage, error) {
    file, err := os.OpenFile(path, os.O_RDWR|os.O_CREATE, 0644)
    if err != nil {
        return nil, err
    }
    
    wal, err := OpenWAL(path + ".wal")
    if err != nil {
        file.Close()
        return nil, err
    }
    
    s := &Storage{file: file, wal: wal}
    
    // Recover from WAL
    s.recover()
    
    return s, nil
}

func (s *Storage) ReadPage(id uint32) (*Page, error) {
    s.mu.RLock()
    defer s.mu.RUnlock()
    
    offset := int64(id) * PageSize
    
    page := &Page{ID: id}
    _, err := s.file.ReadAt(page.Data[:], offset+4)
    if err != nil {
        return nil, err
    }
    
    return page, nil
}

func (s *Storage) WritePage(page *Page) error {
    s.mu.Lock()
    defer s.mu.Unlock()
    
    // Write to WAL first
    if err := s.wal.Log(page); err != nil {
        return err
    }
    
    offset := int64(page.ID) * PageSize
    
    buf := make([]byte, PageSize)
    binary.LittleEndian.PutUint32(buf, page.ID)
    copy(buf[4:], page.Data[:])
    
    _, err := s.file.WriteAt(buf, offset)
    return err
}

func (s *Storage) Close() error {
    s.wal.Close()
    return s.file.Close()
}
```

### Step 4: Write-Ahead Log
```go
// internal/storage/wal.go
package storage

import (
    "encoding/binary"
    "io"
    "os"
)

type WAL struct {
    file *os.File
}

func OpenWAL(path string) (*WAL, error) {
    file, err := os.OpenFile(path, os.O_RDWR|os.O_CREATE|os.O_APPEND, 0644)
    if err != nil {
        return nil, err
    }
    return &WAL{file: file}, nil
}

func (w *WAL) Log(page *Page) error {
    buf := make([]byte, PageSize+4)
    binary.LittleEndian.PutUint32(buf, page.ID)
    copy(buf[4:], page.Data[:])
    
    _, err := w.file.Write(buf)
    if err != nil {
        return err
    }
    
    return w.file.Sync()
}

func (w *WAL) ReadAll() ([]*Page, error) {
    w.file.Seek(0, 0)
    
    var pages []*Page
    buf := make([]byte, PageSize+4)
    
    for {
        _, err := io.ReadFull(w.file, buf)
        if err == io.EOF {
            break
        }
        if err != nil {
            return nil, err
        }
        
        page := &Page{
            ID: binary.LittleEndian.Uint32(buf),
        }
        copy(page.Data[:], buf[4:])
        pages = append(pages, page)
    }
    
    return pages, nil
}

func (w *WAL) Truncate() error {
    return w.file.Truncate(0)
}

func (w *WAL) Close() error {
    return w.file.Close()
}
```

### Step 5: Database API
```go
// internal/db/db.go
package db

import (
    "github.com/yourusername/minidb/internal/btree"
    "github.com/yourusername/minidb/internal/storage"
)

type DB struct {
    tree    *btree.BTree
    storage *storage.Storage
}

func Open(path string) (*DB, error) {
    s, err := storage.Open(path)
    if err != nil {
        return nil, err
    }
    
    return &DB{
        tree:    btree.New(),
        storage: s,
    }, nil
}

func (db *DB) Get(key []byte) ([]byte, error) {
    value, found := db.tree.Search(key)
    if !found {
        return nil, ErrKeyNotFound
    }
    return value, nil
}

func (db *DB) Set(key, value []byte) error {
    db.tree.Insert(key, value)
    return nil
}

func (db *DB) Close() error {
    return db.storage.Close()
}
```

## Key Concepts
- **B-tree**: Self-balancing tree for indexes
- **Page-based storage**: Fixed-size pages
- **WAL**: Write-ahead logging for durability
- **ACID**: Atomicity through WAL
