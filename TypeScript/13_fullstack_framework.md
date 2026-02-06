# 📘 Project 13: Full-Stack Framework

## Overview
Build a mini full-stack framework with decorators, dependency injection, and type-safe routing.

## Learning Objectives
- Decorators (experimental)
- Reflection and metadata
- Dependency injection
- Type-safe APIs

## Requirements
1. Controller decorators
2. Route decorators
3. DI container
4. Request/response typing

## Implementation

### Step 1: Enable Decorators
```json
// tsconfig.json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true
  }
}
```

### Step 2: Decorator Definitions
```typescript
import 'reflect-metadata';

const CONTROLLER_META = Symbol('controller');
const ROUTE_META = Symbol('routes');
const INJECTABLE_META = Symbol('injectable');
const INJECT_META = Symbol('inject');

interface RouteDefinition {
  method: 'GET' | 'POST' | 'PUT' | 'DELETE';
  path: string;
  handler: string;
}

// Controller decorator
function Controller(basePath: string = '') {
  return function(target: Function) {
    Reflect.defineMetadata(CONTROLLER_META, basePath, target);
  };
}

// Route decorators
function createRouteDecorator(method: RouteDefinition['method']) {
  return function(path: string = '') {
    return function(target: any, propertyKey: string) {
      const routes: RouteDefinition[] = 
        Reflect.getMetadata(ROUTE_META, target.constructor) || [];
      routes.push({ method, path, handler: propertyKey });
      Reflect.defineMetadata(ROUTE_META, routes, target.constructor);
    };
  };
}

const Get = createRouteDecorator('GET');
const Post = createRouteDecorator('POST');
const Put = createRouteDecorator('PUT');
const Delete = createRouteDecorator('DELETE');

// Injectable decorator
function Injectable() {
  return function(target: Function) {
    Reflect.defineMetadata(INJECTABLE_META, true, target);
  };
}

// Inject decorator
function Inject(token: any) {
  return function(target: any, _: string | symbol | undefined, index: number) {
    const existing = Reflect.getMetadata(INJECT_META, target) || [];
    existing[index] = token;
    Reflect.defineMetadata(INJECT_META, existing, target);
  };
}
```

### Step 3: DI Container
```typescript
class Container {
  private instances = new Map<any, any>();
  private providers = new Map<any, any>();

  register<T>(token: any, provider: new (...args: any[]) => T): void {
    this.providers.set(token, provider);
  }

  resolve<T>(token: any): T {
    // Check for existing instance
    if (this.instances.has(token)) {
      return this.instances.get(token);
    }

    const provider = this.providers.get(token) || token;
    
    // Get constructor parameters
    const paramTypes = Reflect.getMetadata('design:paramtypes', provider) || [];
    const injectTokens = Reflect.getMetadata(INJECT_META, provider) || [];

    // Resolve dependencies
    const dependencies = paramTypes.map((type: any, index: number) => {
      const token = injectTokens[index] || type;
      return this.resolve(token);
    });

    // Create instance
    const instance = new provider(...dependencies);
    this.instances.set(token, instance);
    
    return instance;
  }
}
```

### Step 4: Request/Response Types
```typescript
interface Request {
  method: string;
  path: string;
  params: Record<string, string>;
  query: Record<string, string>;
  body: unknown;
  headers: Record<string, string>;
}

interface Response {
  status(code: number): Response;
  json(data: unknown): void;
  send(data: string): void;
}

type Handler = (req: Request, res: Response) => void | Promise<void>;
```

### Step 5: Application
```typescript
class Application {
  private container = new Container();
  private routes: Map<string, Map<string, Handler>> = new Map();

  register(provider: any): void {
    this.container.register(provider, provider);
  }

  controller(ControllerClass: any): void {
    this.container.register(ControllerClass, ControllerClass);
    const instance = this.container.resolve(ControllerClass);
    
    const basePath = Reflect.getMetadata(CONTROLLER_META, ControllerClass) || '';
    const routes: RouteDefinition[] = 
      Reflect.getMetadata(ROUTE_META, ControllerClass) || [];

    for (const route of routes) {
      const fullPath = `${basePath}${route.path}`;
      
      if (!this.routes.has(route.method)) {
        this.routes.set(route.method, new Map());
      }
      
      this.routes.get(route.method)!.set(fullPath, (req, res) => {
        return (instance as any)[route.handler](req, res);
      });
    }
  }

  async handle(req: Request, res: Response): Promise<void> {
    const methodRoutes = this.routes.get(req.method);
    if (!methodRoutes) {
      res.status(404).json({ error: 'Not found' });
      return;
    }

    // Simple path matching (production would use path-to-regexp)
    for (const [path, handler] of methodRoutes) {
      const params = this.matchPath(path, req.path);
      if (params) {
        req.params = params;
        await handler(req, res);
        return;
      }
    }

    res.status(404).json({ error: 'Not found' });
  }

  private matchPath(pattern: string, path: string): Record<string, string> | null {
    const patternParts = pattern.split('/');
    const pathParts = path.split('/');

    if (patternParts.length !== pathParts.length) return null;

    const params: Record<string, string> = {};

    for (let i = 0; i < patternParts.length; i++) {
      if (patternParts[i].startsWith(':')) {
        params[patternParts[i].slice(1)] = pathParts[i];
      } else if (patternParts[i] !== pathParts[i]) {
        return null;
      }
    }

    return params;
  }
}
```

### Step 6: Example Usage
```typescript
// Services
@Injectable()
class UserService {
  private users = [
    { id: '1', name: 'Alice', email: 'alice@example.com' },
    { id: '2', name: 'Bob', email: 'bob@example.com' },
  ];

  findAll() {
    return this.users;
  }

  findById(id: string) {
    return this.users.find(u => u.id === id);
  }

  create(data: { name: string; email: string }) {
    const user = { id: String(this.users.length + 1), ...data };
    this.users.push(user);
    return user;
  }
}

// Controller
@Controller('/users')
class UserController {
  constructor(private userService: UserService) {}

  @Get()
  getAll(req: Request, res: Response) {
    res.json(this.userService.findAll());
  }

  @Get('/:id')
  getById(req: Request, res: Response) {
    const user = this.userService.findById(req.params.id);
    if (user) {
      res.json(user);
    } else {
      res.status(404).json({ error: 'User not found' });
    }
  }

  @Post()
  create(req: Request, res: Response) {
    const user = this.userService.create(req.body as any);
    res.status(201).json(user);
  }
}

// Bootstrap
const app = new Application();
app.register(UserService);
app.controller(UserController);

// Handle request
app.handle(
  { method: 'GET', path: '/users', params: {}, query: {}, body: null, headers: {} },
  { status: () => res, json: console.log, send: console.log }
);
```

## Key Concepts
- **Decorators**: Metadata attachment to classes/methods
- **Reflection**: Runtime type information
- **DI Container**: Automatic dependency resolution
- **Route registration**: Declarative routing
