# 📘 Project 4: REST API Client

## Overview
Build a type-safe REST API client with generics and axios integration.

## Learning Objectives
- Advanced generics
- Async/await with TypeScript
- Axios type integration
- Response type inference

## Requirements
1. Type-safe HTTP methods (GET, POST, PUT, DELETE)
2. Request/response type inference
3. Error handling with typed errors
4. Interceptors support

## Implementation

### Step 1: Types
```typescript
interface RequestConfig<T = unknown> {
  url: string;
  method: 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE';
  data?: T;
  params?: Record<string, string | number>;
  headers?: Record<string, string>;
}

interface ApiResponse<T> {
  data: T;
  status: number;
  headers: Record<string, string>;
}

interface ApiError {
  message: string;
  status: number;
  code?: string;
  details?: unknown;
}

type Result<T> = 
  | { success: true; data: T }
  | { success: false; error: ApiError };
```

### Step 2: API Client
```typescript
class ApiClient {
  private baseUrl: string;
  private defaultHeaders: Record<string, string>;

  constructor(baseUrl: string) {
    this.baseUrl = baseUrl;
    this.defaultHeaders = {
      'Content-Type': 'application/json',
    };
  }

  setHeader(key: string, value: string): void {
    this.defaultHeaders[key] = value;
  }

  setAuthToken(token: string): void {
    this.defaultHeaders['Authorization'] = `Bearer ${token}`;
  }

  private async request<TResponse, TRequest = unknown>(
    config: RequestConfig<TRequest>
  ): Promise<Result<TResponse>> {
    const url = new URL(config.url, this.baseUrl);
    
    if (config.params) {
      Object.entries(config.params).forEach(([key, value]) => {
        url.searchParams.set(key, String(value));
      });
    }

    try {
      const response = await fetch(url.toString(), {
        method: config.method,
        headers: { ...this.defaultHeaders, ...config.headers },
        body: config.data ? JSON.stringify(config.data) : undefined,
      });

      if (!response.ok) {
        const error = await response.json().catch(() => ({}));
        return {
          success: false,
          error: {
            message: error.message || response.statusText,
            status: response.status,
            code: error.code,
            details: error,
          },
        };
      }

      const data = await response.json() as TResponse;
      return { success: true, data };
    } catch (err) {
      return {
        success: false,
        error: {
          message: err instanceof Error ? err.message : 'Unknown error',
          status: 0,
        },
      };
    }
  }

  async get<T>(url: string, params?: Record<string, string | number>): Promise<Result<T>> {
    return this.request<T>({ url, method: 'GET', params });
  }

  async post<TResponse, TRequest = unknown>(url: string, data: TRequest): Promise<Result<TResponse>> {
    return this.request<TResponse, TRequest>({ url, method: 'POST', data });
  }

  async put<TResponse, TRequest = unknown>(url: string, data: TRequest): Promise<Result<TResponse>> {
    return this.request<TResponse, TRequest>({ url, method: 'PUT', data });
  }

  async delete<T>(url: string): Promise<Result<T>> {
    return this.request<T>({ url, method: 'DELETE' });
  }
}
```

### Step 3: Typed Resource
```typescript
interface User {
  id: number;
  name: string;
  email: string;
}

interface CreateUserDto {
  name: string;
  email: string;
  password: string;
}

interface UpdateUserDto {
  name?: string;
  email?: string;
}

class UserApi {
  constructor(private client: ApiClient) {}

  async getAll(): Promise<Result<User[]>> {
    return this.client.get<User[]>('/users');
  }

  async getById(id: number): Promise<Result<User>> {
    return this.client.get<User>(`/users/${id}`);
  }

  async create(user: CreateUserDto): Promise<Result<User>> {
    return this.client.post<User, CreateUserDto>('/users', user);
  }

  async update(id: number, user: UpdateUserDto): Promise<Result<User>> {
    return this.client.put<User, UpdateUserDto>(`/users/${id}`, user);
  }

  async delete(id: number): Promise<Result<void>> {
    return this.client.delete<void>(`/users/${id}`);
  }
}
```

### Step 4: Usage
```typescript
const client = new ApiClient('https://api.example.com');
client.setAuthToken('my-token');

const userApi = new UserApi(client);

async function main() {
  // TypeScript knows result.data is User[]
  const result = await userApi.getAll();
  
  if (result.success) {
    result.data.forEach(user => console.log(user.name));
  } else {
    console.error(`Error ${result.error.status}: ${result.error.message}`);
  }

  // Type-safe creation
  const newUser = await userApi.create({
    name: 'John',
    email: 'john@example.com',
    password: 'secret'
  });
}
```

## Key Concepts
- **Generic methods**: `get<T>`, `post<TResponse, TRequest>`
- **Result types**: Union type for success/failure
- **Type inference**: Response types flow through
