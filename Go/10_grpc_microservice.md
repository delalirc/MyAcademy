# 🔵 Project 10: gRPC Microservice

## Overview
Build a gRPC microservice with protobuf, streaming, and interceptors.

## Learning Objectives
- Protocol Buffers
- gRPC server/client
- Streaming (unary, server, client, bidirectional)
- Interceptors for middleware

## Requirements
1. Define protobuf service
2. Implement CRUD operations
3. Server-side streaming
4. Authentication interceptor

## Implementation

### Step 1: Proto Definition
```protobuf
// api/proto/user.proto
syntax = "proto3";

package user;

option go_package = "github.com/yourusername/grpc-service/api/user";

import "google/protobuf/timestamp.proto";
import "google/protobuf/empty.proto";

service UserService {
    rpc GetUser(GetUserRequest) returns (User);
    rpc ListUsers(ListUsersRequest) returns (stream User);
    rpc CreateUser(CreateUserRequest) returns (User);
    rpc UpdateUser(UpdateUserRequest) returns (User);
    rpc DeleteUser(DeleteUserRequest) returns (google.protobuf.Empty);
    rpc StreamUpdates(google.protobuf.Empty) returns (stream UserEvent);
}

message User {
    string id = 1;
    string email = 2;
    string name = 3;
    google.protobuf.Timestamp created_at = 4;
}

message GetUserRequest {
    string id = 1;
}

message ListUsersRequest {
    int32 page_size = 1;
    string page_token = 2;
}

message CreateUserRequest {
    string email = 1;
    string name = 2;
}

message UpdateUserRequest {
    string id = 1;
    optional string email = 2;
    optional string name = 3;
}

message DeleteUserRequest {
    string id = 1;
}

message UserEvent {
    enum EventType {
        CREATED = 0;
        UPDATED = 1;
        DELETED = 2;
    }
    EventType type = 1;
    User user = 2;
}
```

### Step 2: Generate Go Code
```bash
protoc --go_out=. --go-grpc_out=. api/proto/user.proto
```

### Step 3: Server Implementation
```go
// internal/server/user.go
package server

import (
    "context"
    "sync"
    "time"
    
    "google.golang.org/grpc/codes"
    "google.golang.org/grpc/status"
    "google.golang.org/protobuf/types/known/emptypb"
    "google.golang.org/protobuf/types/known/timestamppb"
    
    pb "github.com/yourusername/grpc-service/api/user"
)

type UserServer struct {
    pb.UnimplementedUserServiceServer
    
    mu       sync.RWMutex
    users    map[string]*pb.User
    nextID   int
    eventCh  chan *pb.UserEvent
    listeners []chan *pb.UserEvent
}

func NewUserServer() *UserServer {
    return &UserServer{
        users:   make(map[string]*pb.User),
        eventCh: make(chan *pb.UserEvent, 100),
    }
}

func (s *UserServer) GetUser(ctx context.Context, req *pb.GetUserRequest) (*pb.User, error) {
    s.mu.RLock()
    defer s.mu.RUnlock()
    
    user, exists := s.users[req.Id]
    if !exists {
        return nil, status.Errorf(codes.NotFound, "user %s not found", req.Id)
    }
    
    return user, nil
}

func (s *UserServer) ListUsers(req *pb.ListUsersRequest, stream pb.UserService_ListUsersServer) error {
    s.mu.RLock()
    defer s.mu.RUnlock()
    
    for _, user := range s.users {
        if err := stream.Send(user); err != nil {
            return err
        }
    }
    
    return nil
}

func (s *UserServer) CreateUser(ctx context.Context, req *pb.CreateUserRequest) (*pb.User, error) {
    s.mu.Lock()
    defer s.mu.Unlock()
    
    s.nextID++
    user := &pb.User{
        Id:        fmt.Sprintf("user-%d", s.nextID),
        Email:     req.Email,
        Name:      req.Name,
        CreatedAt: timestamppb.Now(),
    }
    
    s.users[user.Id] = user
    
    // Broadcast event
    s.broadcast(&pb.UserEvent{
        Type: pb.UserEvent_CREATED,
        User: user,
    })
    
    return user, nil
}

func (s *UserServer) UpdateUser(ctx context.Context, req *pb.UpdateUserRequest) (*pb.User, error) {
    s.mu.Lock()
    defer s.mu.Unlock()
    
    user, exists := s.users[req.Id]
    if !exists {
        return nil, status.Errorf(codes.NotFound, "user %s not found", req.Id)
    }
    
    if req.Email != nil {
        user.Email = *req.Email
    }
    if req.Name != nil {
        user.Name = *req.Name
    }
    
    s.broadcast(&pb.UserEvent{
        Type: pb.UserEvent_UPDATED,
        User: user,
    })
    
    return user, nil
}

func (s *UserServer) StreamUpdates(_ *emptypb.Empty, stream pb.UserService_StreamUpdatesServer) error {
    ch := make(chan *pb.UserEvent, 10)
    
    s.mu.Lock()
    s.listeners = append(s.listeners, ch)
    s.mu.Unlock()
    
    defer func() {
        s.mu.Lock()
        for i, l := range s.listeners {
            if l == ch {
                s.listeners = append(s.listeners[:i], s.listeners[i+1:]...)
                break
            }
        }
        s.mu.Unlock()
        close(ch)
    }()
    
    for {
        select {
        case event := <-ch:
            if err := stream.Send(event); err != nil {
                return err
            }
        case <-stream.Context().Done():
            return nil
        }
    }
}

func (s *UserServer) broadcast(event *pb.UserEvent) {
    for _, ch := range s.listeners {
        select {
        case ch <- event:
        default:
        }
    }
}
```

### Step 4: Interceptors
```go
// internal/interceptor/interceptor.go
package interceptor

import (
    "context"
    "log"
    "time"
    
    "google.golang.org/grpc"
    "google.golang.org/grpc/codes"
    "google.golang.org/grpc/metadata"
    "google.golang.org/grpc/status"
)

func UnaryLogger() grpc.UnaryServerInterceptor {
    return func(
        ctx context.Context,
        req interface{},
        info *grpc.UnaryServerInfo,
        handler grpc.UnaryHandler,
    ) (interface{}, error) {
        start := time.Now()
        
        resp, err := handler(ctx, req)
        
        log.Printf("method=%s duration=%s error=%v",
            info.FullMethod,
            time.Since(start),
            err,
        )
        
        return resp, err
    }
}

func UnaryAuth() grpc.UnaryServerInterceptor {
    return func(
        ctx context.Context,
        req interface{},
        info *grpc.UnaryServerInfo,
        handler grpc.UnaryHandler,
    ) (interface{}, error) {
        md, ok := metadata.FromIncomingContext(ctx)
        if !ok {
            return nil, status.Error(codes.Unauthenticated, "no metadata")
        }
        
        tokens := md.Get("authorization")
        if len(tokens) == 0 {
            return nil, status.Error(codes.Unauthenticated, "no token")
        }
        
        // Validate token (simplified)
        if tokens[0] != "Bearer valid-token" {
            return nil, status.Error(codes.Unauthenticated, "invalid token")
        }
        
        return handler(ctx, req)
    }
}

func StreamLogger() grpc.StreamServerInterceptor {
    return func(
        srv interface{},
        ss grpc.ServerStream,
        info *grpc.StreamServerInfo,
        handler grpc.StreamHandler,
    ) error {
        start := time.Now()
        
        err := handler(srv, ss)
        
        log.Printf("stream=%s duration=%s error=%v",
            info.FullMethod,
            time.Since(start),
            err,
        )
        
        return err
    }
}
```

### Step 5: Main
```go
// main.go
package main

import (
    "log"
    "net"
    
    "google.golang.org/grpc"
    
    pb "github.com/yourusername/grpc-service/api/user"
    "github.com/yourusername/grpc-service/internal/interceptor"
    "github.com/yourusername/grpc-service/internal/server"
)

func main() {
    lis, err := net.Listen("tcp", ":50051")
    if err != nil {
        log.Fatal(err)
    }
    
    grpcServer := grpc.NewServer(
        grpc.ChainUnaryInterceptor(
            interceptor.UnaryLogger(),
            interceptor.UnaryAuth(),
        ),
        grpc.ChainStreamInterceptor(
            interceptor.StreamLogger(),
        ),
    )
    
    pb.RegisterUserServiceServer(grpcServer, server.NewUserServer())
    
    log.Println("gRPC server listening on :50051")
    if err := grpcServer.Serve(lis); err != nil {
        log.Fatal(err)
    }
}
```

## Key Concepts
- **Protobuf**: Define service contracts
- **Streaming**: Server-side and bidirectional
- **Interceptors**: Middleware for gRPC
- **Metadata**: Headers for authentication
