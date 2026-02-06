# 📘 Project 15: Schema-First API

## Overview
Build a type-safe API using Zod for runtime validation with automatic TypeScript type inference.

## Learning Objectives
- Zod schema library
- Runtime validation
- Type inference from schemas
- End-to-end type safety

## Requirements
1. Define schemas with Zod
2. Infer types from schemas
3. Validate requests
4. Type-safe responses

## Implementation

### Step 1: Schema Definitions
```typescript
import { z } from 'zod';

// User schema
const UserSchema = z.object({
  id: z.string().uuid(),
  email: z.string().email(),
  name: z.string().min(1).max(100),
  age: z.number().int().positive().optional(),
  role: z.enum(['admin', 'user', 'guest']),
  createdAt: z.date(),
});

// Infer TypeScript type from schema
type User = z.infer<typeof UserSchema>;
// { id: string; email: string; name: string; age?: number; role: 'admin' | 'user' | 'guest'; createdAt: Date }

// Create user input (omit auto-generated fields)
const CreateUserSchema = UserSchema.omit({ id: true, createdAt: true });
type CreateUserInput = z.infer<typeof CreateUserSchema>;

// Update user (all fields optional)
const UpdateUserSchema = UserSchema.partial().omit({ id: true, createdAt: true });
type UpdateUserInput = z.infer<typeof UpdateUserSchema>;
```

### Step 2: API Response Schemas
```typescript
// Generic API response
const ApiResponseSchema = <T extends z.ZodType>(dataSchema: T) =>
  z.object({
    success: z.literal(true),
    data: dataSchema,
  });

const ApiErrorSchema = z.object({
  success: z.literal(false),
  error: z.object({
    code: z.string(),
    message: z.string(),
    details: z.unknown().optional(),
  }),
});

// Pagination
const PaginatedSchema = <T extends z.ZodType>(itemSchema: T) =>
  z.object({
    items: z.array(itemSchema),
    total: z.number(),
    page: z.number(),
    pageSize: z.number(),
    hasMore: z.boolean(),
  });

type Paginated<T> = {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
  hasMore: boolean;
};
```

### Step 3: Endpoint Definitions
```typescript
// Define API endpoints with schemas
const endpoints = {
  'GET /users': {
    query: z.object({
      page: z.coerce.number().default(1),
      limit: z.coerce.number().default(10),
      role: z.enum(['admin', 'user', 'guest']).optional(),
    }),
    response: PaginatedSchema(UserSchema),
  },
  
  'GET /users/:id': {
    params: z.object({
      id: z.string().uuid(),
    }),
    response: UserSchema,
  },
  
  'POST /users': {
    body: CreateUserSchema,
    response: UserSchema,
  },
  
  'PUT /users/:id': {
    params: z.object({ id: z.string().uuid() }),
    body: UpdateUserSchema,
    response: UserSchema,
  },
  
  'DELETE /users/:id': {
    params: z.object({ id: z.string().uuid() }),
    response: z.object({ deleted: z.boolean() }),
  },
} as const;

type Endpoints = typeof endpoints;
```

### Step 4: Type-Safe Client
```typescript
// Extract types from endpoint definitions
type InferEndpoint<E extends keyof Endpoints> = {
  params: Endpoints[E] extends { params: z.ZodType } 
    ? z.infer<Endpoints[E]['params']> 
    : never;
  query: Endpoints[E] extends { query: z.ZodType } 
    ? z.infer<Endpoints[E]['query']> 
    : never;
  body: Endpoints[E] extends { body: z.ZodType } 
    ? z.infer<Endpoints[E]['body']> 
    : never;
  response: Endpoints[E] extends { response: z.ZodType } 
    ? z.infer<Endpoints[E]['response']> 
    : never;
};

class ApiClient {
  constructor(private baseUrl: string) {}

  async request<E extends keyof Endpoints>(
    endpoint: E,
    options: Partial<Omit<InferEndpoint<E>, 'response'>>
  ): Promise<InferEndpoint<E>['response']> {
    const [method, pathTemplate] = (endpoint as string).split(' ');
    let path = pathTemplate;

    // Replace path params
    if (options.params) {
      for (const [key, value] of Object.entries(options.params as object)) {
        path = path.replace(`:${key}`, String(value));
      }
    }

    // Add query params
    const url = new URL(path, this.baseUrl);
    if (options.query) {
      for (const [key, value] of Object.entries(options.query as object)) {
        if (value !== undefined) {
          url.searchParams.set(key, String(value));
        }
      }
    }

    // Make request
    const response = await fetch(url.toString(), {
      method,
      headers: { 'Content-Type': 'application/json' },
      body: options.body ? JSON.stringify(options.body) : undefined,
    });

    const data = await response.json();

    // Validate response with schema
    const endpointDef = endpoints[endpoint];
    return endpointDef.response.parse(data);
  }
}

// Usage with full type safety
const client = new ApiClient('https://api.example.com');

async function example() {
  // TypeScript knows the exact response type
  const users = await client.request('GET /users', {
    query: { page: 1, limit: 10 }
  });
  // users is Paginated<User>

  const user = await client.request('GET /users/:id', {
    params: { id: '550e8400-e29b-41d4-a716-446655440000' }
  });
  // user is User

  const newUser = await client.request('POST /users', {
    body: { email: 'test@example.com', name: 'Test', role: 'user' }
  });
  // newUser is User
}
```

### Step 5: Server-Side Validation Middleware
```typescript
type RequestHandler<E extends keyof Endpoints> = (
  req: {
    params: InferEndpoint<E>['params'];
    query: InferEndpoint<E>['query'];
    body: InferEndpoint<E>['body'];
  }
) => Promise<InferEndpoint<E>['response']>;

function createHandler<E extends keyof Endpoints>(
  endpoint: E,
  handler: RequestHandler<E>
) {
  const def = endpoints[endpoint];

  return async (req: any, res: any) => {
    try {
      // Validate inputs
      const validated = {
        params: def.params?.parse(req.params),
        query: def.query?.parse(req.query),
        body: def.body?.parse(req.body),
      };

      const result = await handler(validated as any);
      
      // Validate output
      const validatedResponse = def.response.parse(result);
      res.json(validatedResponse);
    } catch (error) {
      if (error instanceof z.ZodError) {
        res.status(400).json({
          success: false,
          error: {
            code: 'VALIDATION_ERROR',
            message: 'Invalid request',
            details: error.errors,
          },
        });
      } else {
        throw error;
      }
    }
  };
}

// Usage
const getUserHandler = createHandler('GET /users/:id', async ({ params }) => {
  const user = await db.users.findById(params.id);
  if (!user) throw new NotFoundError('User not found');
  return user;
});
```

### Step 6: Complex Schemas
```typescript
// Recursive schemas
const CategorySchema: z.ZodType<Category> = z.lazy(() =>
  z.object({
    id: z.string(),
    name: z.string(),
    children: z.array(CategorySchema).optional(),
  })
);

interface Category {
  id: string;
  name: string;
  children?: Category[];
}

// Discriminated unions
const NotificationSchema = z.discriminatedUnion('type', [
  z.object({
    type: z.literal('email'),
    email: z.string().email(),
    subject: z.string(),
  }),
  z.object({
    type: z.literal('sms'),
    phone: z.string(),
    message: z.string(),
  }),
  z.object({
    type: z.literal('push'),
    deviceId: z.string(),
    title: z.string(),
  }),
]);

type Notification = z.infer<typeof NotificationSchema>;
```

## Key Concepts
- **Zod schemas**: Runtime validation with type inference
- **z.infer**: Extract TypeScript type from schema
- **Schema composition**: `.omit()`, `.partial()`, `.extend()`
- **End-to-end type safety**: Same types for client and server
