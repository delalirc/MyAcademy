# 🔵 Project 7: Log Aggregator

## Overview
Build a log aggregator using channels, fan-in pattern, and buffered I/O.

## Learning Objectives
- Channel patterns (fan-in, fan-out)
- Buffered I/O for performance
- Log parsing and filtering
- Real-time streaming

## Requirements
1. Tail multiple log files
2. Parse and structure logs
3. Filter by level/pattern
4. Output to various destinations

## Implementation

### Step 1: Log Entry
```go
// internal/log/entry.go
package log

import (
    "regexp"
    "time"
)

type Level int

const (
    DEBUG Level = iota
    INFO
    WARN
    ERROR
    FATAL
)

type Entry struct {
    Timestamp time.Time
    Level     Level
    Message   string
    Source    string
    Fields    map[string]string
}

var logPattern = regexp.MustCompile(
    `^\[(\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2})\] \[(\w+)\] (.+)$`,
)

func ParseEntry(line, source string) (*Entry, error) {
    matches := logPattern.FindStringSubmatch(line)
    if matches == nil {
        return &Entry{
            Timestamp: time.Now(),
            Level:     INFO,
            Message:   line,
            Source:    source,
        }, nil
    }
    
    timestamp, _ := time.Parse("2006-01-02 15:04:05", matches[1])
    level := parseLevel(matches[2])
    
    return &Entry{
        Timestamp: timestamp,
        Level:     level,
        Message:   matches[3],
        Source:    source,
    }, nil
}

func parseLevel(s string) Level {
    switch s {
    case "DEBUG": return DEBUG
    case "INFO":  return INFO
    case "WARN":  return WARN
    case "ERROR": return ERROR
    case "FATAL": return FATAL
    default:      return INFO
    }
}
```

### Step 2: File Tailer
```go
// internal/tailer/tailer.go
package tailer

import (
    "bufio"
    "context"
    "io"
    "os"
    "time"
)

type Tailer struct {
    path     string
    output   chan<- string
    pollInterval time.Duration
}

func New(path string, output chan<- string) *Tailer {
    return &Tailer{
        path:         path,
        output:       output,
        pollInterval: 100 * time.Millisecond,
    }
}

func (t *Tailer) Start(ctx context.Context) error {
    file, err := os.Open(t.path)
    if err != nil {
        return err
    }
    defer file.Close()
    
    // Seek to end
    file.Seek(0, io.SeekEnd)
    
    reader := bufio.NewReader(file)
    
    for {
        select {
        case <-ctx.Done():
            return ctx.Err()
        default:
            line, err := reader.ReadString('\n')
            if err != nil {
                if err == io.EOF {
                    time.Sleep(t.pollInterval)
                    continue
                }
                return err
            }
            
            if len(line) > 0 {
                t.output <- line[:len(line)-1] // Remove newline
            }
        }
    }
}
```

### Step 3: Aggregator with Fan-In
```go
// internal/aggregator/aggregator.go
package aggregator

import (
    "context"
    "sync"
    
    "github.com/yourusername/logagg/internal/log"
    "github.com/yourusername/logagg/internal/tailer"
)

type Aggregator struct {
    sources  []string
    minLevel log.Level
    pattern  string
}

func New(sources []string) *Aggregator {
    return &Aggregator{
        sources:  sources,
        minLevel: log.DEBUG,
    }
}

func (a *Aggregator) SetMinLevel(level log.Level) {
    a.minLevel = level
}

func (a *Aggregator) SetPattern(pattern string) {
    a.pattern = pattern
}

func (a *Aggregator) Start(ctx context.Context) <-chan *log.Entry {
    output := make(chan *log.Entry, 100)
    
    // Fan-in: merge all sources into one channel
    var wg sync.WaitGroup
    
    for _, source := range a.sources {
        wg.Add(1)
        go func(path string) {
            defer wg.Done()
            
            lines := make(chan string, 100)
            t := tailer.New(path, lines)
            
            // Start tailer
            go func() {
                t.Start(ctx)
                close(lines)
            }()
            
            // Process lines
            for line := range lines {
                entry, err := log.ParseEntry(line, path)
                if err != nil {
                    continue
                }
                
                // Filter by level
                if entry.Level < a.minLevel {
                    continue
                }
                
                select {
                case output <- entry:
                case <-ctx.Done():
                    return
                }
            }
        }(source)
    }
    
    // Close output when all sources done
    go func() {
        wg.Wait()
        close(output)
    }()
    
    return output
}
```

### Step 4: Output Writers
```go
// internal/output/writer.go
package output

import (
    "encoding/json"
    "fmt"
    "io"
    "os"
    "sync"
    
    "github.com/yourusername/logagg/internal/log"
)

type Writer interface {
    Write(entry *log.Entry) error
    Close() error
}

// Console writer with colors
type ConsoleWriter struct {
    mu sync.Mutex
}

func NewConsoleWriter() *ConsoleWriter {
    return &ConsoleWriter{}
}

func (w *ConsoleWriter) Write(entry *log.Entry) error {
    w.mu.Lock()
    defer w.mu.Unlock()
    
    color := levelColor(entry.Level)
    fmt.Printf("%s[%s] [%s] %s: %s%s\n",
        color,
        entry.Timestamp.Format("15:04:05"),
        levelName(entry.Level),
        entry.Source,
        entry.Message,
        "\033[0m",
    )
    return nil
}

func (w *ConsoleWriter) Close() error { return nil }

// JSON file writer
type JSONWriter struct {
    file    *os.File
    encoder *json.Encoder
    mu      sync.Mutex
}

func NewJSONWriter(path string) (*JSONWriter, error) {
    file, err := os.OpenFile(path, os.O_CREATE|os.O_APPEND|os.O_WRONLY, 0644)
    if err != nil {
        return nil, err
    }
    
    return &JSONWriter{
        file:    file,
        encoder: json.NewEncoder(file),
    }, nil
}

func (w *JSONWriter) Write(entry *log.Entry) error {
    w.mu.Lock()
    defer w.mu.Unlock()
    return w.encoder.Encode(entry)
}

func (w *JSONWriter) Close() error {
    return w.file.Close()
}

func levelColor(l log.Level) string {
    colors := map[log.Level]string{
        log.DEBUG: "\033[36m", // Cyan
        log.INFO:  "\033[32m", // Green
        log.WARN:  "\033[33m", // Yellow
        log.ERROR: "\033[31m", // Red
        log.FATAL: "\033[35m", // Magenta
    }
    return colors[l]
}

func levelName(l log.Level) string {
    names := []string{"DEBUG", "INFO", "WARN", "ERROR", "FATAL"}
    return names[l]
}
```

### Step 5: Main
```go
// main.go
package main

import (
    "context"
    "flag"
    "os"
    "os/signal"
    "syscall"
    
    "github.com/yourusername/logagg/internal/aggregator"
    "github.com/yourusername/logagg/internal/log"
    "github.com/yourusername/logagg/internal/output"
)

func main() {
    level := flag.String("level", "INFO", "Minimum log level")
    jsonOut := flag.String("json", "", "JSON output file")
    flag.Parse()
    
    sources := flag.Args()
    if len(sources) == 0 {
        sources = []string{"/var/log/system.log"}
    }
    
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()
    
    // Handle interrupt
    sigChan := make(chan os.Signal, 1)
    signal.Notify(sigChan, syscall.SIGINT, syscall.SIGTERM)
    go func() {
        <-sigChan
        cancel()
    }()
    
    // Setup
    agg := aggregator.New(sources)
    agg.SetMinLevel(parseLevel(*level))
    
    writers := []output.Writer{output.NewConsoleWriter()}
    if *jsonOut != "" {
        jw, _ := output.NewJSONWriter(*jsonOut)
        writers = append(writers, jw)
        defer jw.Close()
    }
    
    // Process entries
    entries := agg.Start(ctx)
    for entry := range entries {
        for _, w := range writers {
            w.Write(entry)
        }
    }
}
```

## Key Concepts
- **Fan-in pattern**: Merge multiple channels into one
- **Buffered channels**: Handle bursts of logs
- **Context cancellation**: Graceful shutdown
- **Interface-based output**: Extensible writers
