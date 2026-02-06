# 🔵 Project 1: CLI Todo App

## Overview
Build a command-line todo application with file persistence using Cobra for CLI framework.

## Learning Objectives
- Go project structure
- Structs and slices
- File I/O with JSON
- Cobra CLI framework

## Requirements
1. Add, list, complete, delete todos
2. Persist to JSON file
3. Filter by status
4. Due dates and priorities

## Implementation

### Step 1: Project Setup
```bash
mkdir todo-cli && cd todo-cli
go mod init github.com/yourusername/todo-cli
go get github.com/spf13/cobra
```

### Step 2: Todo Model
```go
// internal/todo/todo.go
package todo

import (
    "encoding/json"
    "os"
    "time"
)

type Priority int

const (
    Low Priority = iota
    Medium
    High
)

type Todo struct {
    ID        int       `json:"id"`
    Title     string    `json:"title"`
    Completed bool      `json:"completed"`
    Priority  Priority  `json:"priority"`
    DueDate   *time.Time `json:"due_date,omitempty"`
    CreatedAt time.Time `json:"created_at"`
}

type TodoList struct {
    Todos    []Todo `json:"todos"`
    NextID   int    `json:"next_id"`
    filepath string
}

func NewTodoList(filepath string) (*TodoList, error) {
    tl := &TodoList{
        Todos:    []Todo{},
        NextID:   1,
        filepath: filepath,
    }
    
    if err := tl.Load(); err != nil && !os.IsNotExist(err) {
        return nil, err
    }
    
    return tl, nil
}

func (tl *TodoList) Add(title string, priority Priority, dueDate *time.Time) Todo {
    todo := Todo{
        ID:        tl.NextID,
        Title:     title,
        Completed: false,
        Priority:  priority,
        DueDate:   dueDate,
        CreatedAt: time.Now(),
    }
    
    tl.Todos = append(tl.Todos, todo)
    tl.NextID++
    
    return todo
}

func (tl *TodoList) Complete(id int) bool {
    for i := range tl.Todos {
        if tl.Todos[i].ID == id {
            tl.Todos[i].Completed = true
            return true
        }
    }
    return false
}

func (tl *TodoList) Delete(id int) bool {
    for i, todo := range tl.Todos {
        if todo.ID == id {
            tl.Todos = append(tl.Todos[:i], tl.Todos[i+1:]...)
            return true
        }
    }
    return false
}

func (tl *TodoList) Filter(showCompleted, showPending bool) []Todo {
    var result []Todo
    for _, todo := range tl.Todos {
        if (showCompleted && todo.Completed) || (showPending && !todo.Completed) {
            result = append(result, todo)
        }
    }
    return result
}

func (tl *TodoList) Save() error {
    data, err := json.MarshalIndent(tl, "", "  ")
    if err != nil {
        return err
    }
    return os.WriteFile(tl.filepath, data, 0644)
}

func (tl *TodoList) Load() error {
    data, err := os.ReadFile(tl.filepath)
    if err != nil {
        return err
    }
    return json.Unmarshal(data, tl)
}
```

### Step 3: CLI Commands
```go
// cmd/root.go
package cmd

import (
    "github.com/spf13/cobra"
)

var rootCmd = &cobra.Command{
    Use:   "todo",
    Short: "A simple todo CLI application",
}

func Execute() error {
    return rootCmd.Execute()
}
```

```go
// cmd/add.go
package cmd

import (
    "fmt"
    "time"
    
    "github.com/spf13/cobra"
    "github.com/yourusername/todo-cli/internal/todo"
)

var (
    priority int
    dueDate  string
)

var addCmd = &cobra.Command{
    Use:   "add [title]",
    Short: "Add a new todo",
    Args:  cobra.ExactArgs(1),
    RunE: func(cmd *cobra.Command, args []string) error {
        list, err := todo.NewTodoList("todos.json")
        if err != nil {
            return err
        }
        
        var due *time.Time
        if dueDate != "" {
            t, err := time.Parse("2006-01-02", dueDate)
            if err != nil {
                return fmt.Errorf("invalid date format: %w", err)
            }
            due = &t
        }
        
        newTodo := list.Add(args[0], todo.Priority(priority), due)
        
        if err := list.Save(); err != nil {
            return err
        }
        
        fmt.Printf("Added todo #%d: %s\n", newTodo.ID, newTodo.Title)
        return nil
    },
}

func init() {
    addCmd.Flags().IntVarP(&priority, "priority", "p", 1, "Priority (0=low, 1=medium, 2=high)")
    addCmd.Flags().StringVarP(&dueDate, "due", "d", "", "Due date (YYYY-MM-DD)")
    rootCmd.AddCommand(addCmd)
}
```

```go
// cmd/list.go
package cmd

import (
    "fmt"
    "os"
    "text/tabwriter"
    
    "github.com/spf13/cobra"
    "github.com/yourusername/todo-cli/internal/todo"
)

var (
    showAll       bool
    showCompleted bool
)

var listCmd = &cobra.Command{
    Use:   "list",
    Short: "List todos",
    RunE: func(cmd *cobra.Command, args []string) error {
        list, err := todo.NewTodoList("todos.json")
        if err != nil {
            return err
        }
        
        todos := list.Filter(!showCompleted || showAll, !showCompleted || showAll)
        
        w := tabwriter.NewWriter(os.Stdout, 0, 0, 2, ' ', 0)
        fmt.Fprintln(w, "ID\tTitle\tStatus\tPriority\tDue")
        
        for _, t := range todos {
            status := "[ ]"
            if t.Completed {
                status = "[✓]"
            }
            
            due := "-"
            if t.DueDate != nil {
                due = t.DueDate.Format("2006-01-02")
            }
            
            priorities := []string{"Low", "Medium", "High"}
            fmt.Fprintf(w, "%d\t%s\t%s\t%s\t%s\n", 
                t.ID, t.Title, status, priorities[t.Priority], due)
        }
        
        w.Flush()
        return nil
    },
}

func init() {
    listCmd.Flags().BoolVarP(&showAll, "all", "a", false, "Show all todos")
    listCmd.Flags().BoolVarP(&showCompleted, "completed", "c", false, "Show only completed")
    rootCmd.AddCommand(listCmd)
}
```

### Step 4: Main Entry Point
```go
// main.go
package main

import (
    "fmt"
    "os"
    
    "github.com/yourusername/todo-cli/cmd"
)

func main() {
    if err := cmd.Execute(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

## Usage
```bash
go build -o todo

./todo add "Buy groceries" --priority 2 --due 2024-12-31
./todo add "Read Go book" -p 1
./todo list
./todo complete 1
./todo list --all
./todo delete 1
```

## Key Concepts
- **Structs**: Define data structures with fields
- **Slices**: Dynamic arrays for todo list
- **JSON encoding**: `encoding/json` for persistence
- **Cobra**: Professional CLI framework
