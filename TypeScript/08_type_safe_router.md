# 📘 Project 8: Type-Safe Router

## Overview
Build a type-safe router using template literal types to extract route parameters.

## Learning Objectives
- Template literal types
- `infer` keyword
- Recursive type operations
- Path parameter extraction

## Requirements
1. Extract params from route patterns
2. Type-safe navigation
3. Route matching
4. Nested routes

## Implementation

### Step 1: Parameter Extraction Types
```typescript
// Extract parameter names from path
type ExtractParams<Path extends string> = 
  Path extends `${string}:${infer Param}/${infer Rest}`
    ? Param | ExtractParams<`/${Rest}`>
    : Path extends `${string}:${infer Param}`
      ? Param
      : never;

// Convert param names to object type
type ParamsObject<Path extends string> = {
  [K in ExtractParams<Path>]: string;
};

// Test
type Params1 = ExtractParams<'/users/:id'>; // 'id'
type Params2 = ExtractParams<'/users/:userId/posts/:postId'>; // 'userId' | 'postId'
type Params3 = ParamsObject<'/users/:id/posts/:postId'>; // { id: string; postId: string }
```

### Step 2: Route Definition
```typescript
type RouteHandler<Path extends string> = (params: ParamsObject<Path>) => void;

interface RouteDefinition<Path extends string = string> {
  path: Path;
  handler: RouteHandler<Path>;
}

type RouteMap = {
  [path: string]: RouteHandler<any>;
};
```

### Step 3: Router Class
```typescript
class Router<Routes extends RouteMap = {}> {
  private routes: Map<string, RouteHandler<any>> = new Map();
  private patterns: Map<string, RegExp> = new Map();

  // Add route with type-safe handler
  route<Path extends string>(
    path: Path,
    handler: RouteHandler<Path>
  ): Router<Routes & { [K in Path]: RouteHandler<Path> }> {
    this.routes.set(path, handler);
    this.patterns.set(path, this.pathToRegex(path));
    return this as any;
  }

  private pathToRegex(path: string): RegExp {
    const pattern = path
      .replace(/:[^/]+/g, '([^/]+)')
      .replace(/\//g, '\\/');
    return new RegExp(`^${pattern}$`);
  }

  private extractParams<Path extends string>(
    path: Path,
    url: string
  ): ParamsObject<Path> | null {
    const regex = this.patterns.get(path);
    if (!regex) return null;

    const match = url.match(regex);
    if (!match) return null;

    const paramNames = path.match(/:[^/]+/g) || [];
    const params: Record<string, string> = {};

    paramNames.forEach((name, index) => {
      params[name.slice(1)] = match[index + 1];
    });

    return params as ParamsObject<Path>;
  }

  navigate(url: string): boolean {
    for (const [path, handler] of this.routes) {
      const params = this.extractParams(path, url);
      if (params) {
        handler(params);
        return true;
      }
    }
    return false;
  }

  // Type-safe URL builder
  buildUrl<Path extends keyof Routes & string>(
    path: Path,
    params: ParamsObject<Path>
  ): string {
    let url: string = path;
    for (const [key, value] of Object.entries(params)) {
      url = url.replace(`:${key}`, value as string);
    }
    return url;
  }
}
```

### Step 4: Usage
```typescript
const router = new Router()
  .route('/users', () => {
    console.log('User list');
  })
  .route('/users/:id', ({ id }) => {
    // TypeScript knows `id` is string
    console.log(`User ${id}`);
  })
  .route('/users/:userId/posts/:postId', ({ userId, postId }) => {
    // TypeScript knows both params
    console.log(`User ${userId}, Post ${postId}`);
  });

// Navigation
router.navigate('/users'); // "User list"
router.navigate('/users/123'); // "User 123"
router.navigate('/users/42/posts/99'); // "User 42, Post 99"

// Type-safe URL building
const url = router.buildUrl('/users/:userId/posts/:postId', {
  userId: '42',
  postId: '99',
});
// url = '/users/42/posts/99'
```

### Step 5: Query Parameters
```typescript
type ParseQuery<Q extends string> =
  Q extends `${infer Key}=${infer Value}&${infer Rest}`
    ? { [K in Key]: Value } & ParseQuery<Rest>
    : Q extends `${infer Key}=${infer Value}`
      ? { [K in Key]: Value }
      : {};

// Extended route handler
type FullRouteHandler<Path extends string, Query extends string = ''> = (
  params: ParamsObject<Path>,
  query: ParseQuery<Query>
) => void;

// Usage
function createHandler<Path extends string>(
  handler: (params: ParamsObject<Path>) => void
): typeof handler {
  return handler;
}

const userHandler = createHandler<'/users/:id'>(({ id }) => {
  console.log(id); // TypeScript knows id is string
});
```

## Key Concepts
- **Template literal types**: Pattern matching on strings
- **infer keyword**: Extract types from patterns
- **Recursive types**: Process variable-length patterns
- **Type accumulation**: Router generic grows with each route
