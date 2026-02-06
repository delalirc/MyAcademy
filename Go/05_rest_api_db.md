# 🔵 Project 5: REST API with Database

## Overview
Build a REST API with GORM/sqlx, middleware, and context handling.

## Learning Objectives
- Database operations with GORM
- Middleware pattern
- Context propagation
- Structured logging

## Requirements
1. CRUD operations for resources
2. Authentication middleware
3. Request logging
4. Database migrations

## Implementation

### Step 1: Models
```go
// internal/models/user.go
package models

import (
    "time"
    
    "gorm.io/gorm"
)

type User struct {
    ID        uint           `json:"id" gorm:"primaryKey"`
    Email     string         `json:"email" gorm:"uniqueIndex;not null"`
    Name      string         `json:"name" gorm:"not null"`
    Password  string         `json:"-" gorm:"not null"`
    CreatedAt time.Time      `json:"created_at"`
    UpdatedAt time.Time      `json:"updated_at"`
    DeletedAt gorm.DeletedAt `json:"-" gorm:"index"`
}

type CreateUserInput struct {
    Email    string `json:"email" binding:"required,email"`
    Name     string `json:"name" binding:"required,min=1,max=100"`
    Password string `json:"password" binding:"required,min=8"`
}

type UpdateUserInput struct {
    Email *string `json:"email" binding:"omitempty,email"`
    Name  *string `json:"name" binding:"omitempty,min=1,max=100"`
}
```

### Step 2: Repository
```go
// internal/repository/user.go
package repository

import (
    "context"
    
    "gorm.io/gorm"
    "github.com/yourusername/api/internal/models"
)

type UserRepository struct {
    db *gorm.DB
}

func NewUserRepository(db *gorm.DB) *UserRepository {
    return &UserRepository{db: db}
}

func (r *UserRepository) Create(ctx context.Context, user *models.User) error {
    return r.db.WithContext(ctx).Create(user).Error
}

func (r *UserRepository) FindByID(ctx context.Context, id uint) (*models.User, error) {
    var user models.User
    err := r.db.WithContext(ctx).First(&user, id).Error
    if err != nil {
        return nil, err
    }
    return &user, nil
}

func (r *UserRepository) FindByEmail(ctx context.Context, email string) (*models.User, error) {
    var user models.User
    err := r.db.WithContext(ctx).Where("email = ?", email).First(&user).Error
    if err != nil {
        return nil, err
    }
    return &user, nil
}

func (r *UserRepository) FindAll(ctx context.Context, limit, offset int) ([]models.User, int64, error) {
    var users []models.User
    var total int64
    
    r.db.WithContext(ctx).Model(&models.User{}).Count(&total)
    err := r.db.WithContext(ctx).Limit(limit).Offset(offset).Find(&users).Error
    
    return users, total, err
}

func (r *UserRepository) Update(ctx context.Context, user *models.User) error {
    return r.db.WithContext(ctx).Save(user).Error
}

func (r *UserRepository) Delete(ctx context.Context, id uint) error {
    return r.db.WithContext(ctx).Delete(&models.User{}, id).Error
}
```

### Step 3: Handlers
```go
// internal/handlers/user.go
package handlers

import (
    "encoding/json"
    "net/http"
    "strconv"
    
    "github.com/yourusername/api/internal/models"
    "github.com/yourusername/api/internal/repository"
    "golang.org/x/crypto/bcrypt"
)

type UserHandler struct {
    repo *repository.UserRepository
}

func NewUserHandler(repo *repository.UserRepository) *UserHandler {
    return &UserHandler{repo: repo}
}

func (h *UserHandler) Create(w http.ResponseWriter, r *http.Request) {
    var input models.CreateUserInput
    if err := json.NewDecoder(r.Body).Decode(&input); err != nil {
        respondError(w, http.StatusBadRequest, "Invalid request body")
        return
    }
    
    hashedPassword, _ := bcrypt.GenerateFromPassword([]byte(input.Password), bcrypt.DefaultCost)
    
    user := &models.User{
        Email:    input.Email,
        Name:     input.Name,
        Password: string(hashedPassword),
    }
    
    if err := h.repo.Create(r.Context(), user); err != nil {
        respondError(w, http.StatusInternalServerError, "Failed to create user")
        return
    }
    
    respondJSON(w, http.StatusCreated, user)
}

func (h *UserHandler) GetByID(w http.ResponseWriter, r *http.Request) {
    idStr := r.PathValue("id")
    id, err := strconv.ParseUint(idStr, 10, 32)
    if err != nil {
        respondError(w, http.StatusBadRequest, "Invalid ID")
        return
    }
    
    user, err := h.repo.FindByID(r.Context(), uint(id))
    if err != nil {
        respondError(w, http.StatusNotFound, "User not found")
        return
    }
    
    respondJSON(w, http.StatusOK, user)
}

func (h *UserHandler) List(w http.ResponseWriter, r *http.Request) {
    limit, _ := strconv.Atoi(r.URL.Query().Get("limit"))
    offset, _ := strconv.Atoi(r.URL.Query().Get("offset"))
    
    if limit <= 0 {
        limit = 10
    }
    
    users, total, err := h.repo.FindAll(r.Context(), limit, offset)
    if err != nil {
        respondError(w, http.StatusInternalServerError, "Failed to fetch users")
        return
    }
    
    respondJSON(w, http.StatusOK, map[string]interface{}{
        "users": users,
        "total": total,
        "limit": limit,
        "offset": offset,
    })
}

func respondJSON(w http.ResponseWriter, status int, data interface{}) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(data)
}

func respondError(w http.ResponseWriter, status int, message string) {
    respondJSON(w, status, map[string]string{"error": message})
}
```

### Step 4: Middleware
```go
// internal/middleware/middleware.go
package middleware

import (
    "context"
    "log/slog"
    "net/http"
    "time"
)

type contextKey string

const RequestIDKey contextKey = "request_id"

func Logger(logger *slog.Logger) func(http.Handler) http.Handler {
    return func(next http.Handler) http.Handler {
        return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
            start := time.Now()
            
            // Wrap response writer to capture status
            wrapped := &responseWriter{ResponseWriter: w, status: http.StatusOK}
            
            next.ServeHTTP(wrapped, r)
            
            logger.Info("request",
                "method", r.Method,
                "path", r.URL.Path,
                "status", wrapped.status,
                "duration", time.Since(start),
            )
        })
    }
}

func Auth(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        token := r.Header.Get("Authorization")
        if token == "" {
            http.Error(w, "Unauthorized", http.StatusUnauthorized)
            return
        }
        
        // Validate token (simplified)
        // In production, verify JWT
        ctx := context.WithValue(r.Context(), "user_id", 1)
        next.ServeHTTP(w, r.WithContext(ctx))
    })
}

type responseWriter struct {
    http.ResponseWriter
    status int
}

func (rw *responseWriter) WriteHeader(code int) {
    rw.status = code
    rw.ResponseWriter.WriteHeader(code)
}
```

### Step 5: Main
```go
// main.go
package main

import (
    "log/slog"
    "net/http"
    "os"
    
    "gorm.io/driver/sqlite"
    "gorm.io/gorm"
    
    "github.com/yourusername/api/internal/handlers"
    "github.com/yourusername/api/internal/middleware"
    "github.com/yourusername/api/internal/models"
    "github.com/yourusername/api/internal/repository"
)

func main() {
    logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
    
    // Database
    db, err := gorm.Open(sqlite.Open("app.db"), &gorm.Config{})
    if err != nil {
        logger.Error("Failed to connect database", "error", err)
        os.Exit(1)
    }
    
    db.AutoMigrate(&models.User{})
    
    // Setup
    userRepo := repository.NewUserRepository(db)
    userHandler := handlers.NewUserHandler(userRepo)
    
    // Routes (Go 1.22+)
    mux := http.NewServeMux()
    mux.HandleFunc("GET /users", userHandler.List)
    mux.HandleFunc("POST /users", userHandler.Create)
    mux.HandleFunc("GET /users/{id}", userHandler.GetByID)
    
    // Middleware chain
    handler := middleware.Logger(logger)(mux)
    
    logger.Info("Server starting", "port", 8080)
    http.ListenAndServe(":8080", handler)
}
```

## Key Concepts
- **GORM**: ORM with migrations and relationships
- **Repository pattern**: Database abstraction
- **Context**: Request-scoped values and cancellation
- **Middleware**: Composable request handlers
