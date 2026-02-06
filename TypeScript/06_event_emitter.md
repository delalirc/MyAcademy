# 📘 Project 6: Event Emitter

## Overview
Build a type-safe event emitter with generic constraints and method chaining.

## Learning Objectives
- Generic constraints
- Method chaining with `this`
- Mapped types for events
- Strict event typing

## Requirements
1. Type-safe event registration
2. Event payload typing
3. Method chaining
4. Once listeners

## Implementation

### Step 1: Event Map Type
```typescript
// Define event map interface
interface EventMap {
  [event: string]: unknown;
}

// Example event definitions
interface AppEvents {
  'user:login': { userId: string; timestamp: Date };
  'user:logout': { userId: string };
  'message:new': { id: string; content: string; from: string };
  'error': Error;
}

type EventHandler<T> = (data: T) => void;
```

### Step 2: Type-Safe Emitter
```typescript
class TypedEventEmitter<TEvents extends EventMap> {
  private listeners: Map<keyof TEvents, Set<EventHandler<any>>> = new Map();
  private onceListeners: Map<keyof TEvents, Set<EventHandler<any>>> = new Map();

  on<K extends keyof TEvents>(event: K, handler: EventHandler<TEvents[K]>): this {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set());
    }
    this.listeners.get(event)!.add(handler);
    return this; // Enable chaining
  }

  once<K extends keyof TEvents>(event: K, handler: EventHandler<TEvents[K]>): this {
    if (!this.onceListeners.has(event)) {
      this.onceListeners.set(event, new Set());
    }
    this.onceListeners.get(event)!.add(handler);
    return this;
  }

  off<K extends keyof TEvents>(event: K, handler: EventHandler<TEvents[K]>): this {
    this.listeners.get(event)?.delete(handler);
    this.onceListeners.get(event)?.delete(handler);
    return this;
  }

  emit<K extends keyof TEvents>(event: K, data: TEvents[K]): this {
    // Call regular listeners
    this.listeners.get(event)?.forEach(handler => {
      try {
        handler(data);
      } catch (err) {
        console.error(`Error in event handler for ${String(event)}:`, err);
      }
    });

    // Call and remove once listeners
    this.onceListeners.get(event)?.forEach(handler => {
      try {
        handler(data);
      } catch (err) {
        console.error(`Error in once handler for ${String(event)}:`, err);
      }
    });
    this.onceListeners.delete(event);

    return this;
  }

  removeAllListeners<K extends keyof TEvents>(event?: K): this {
    if (event) {
      this.listeners.delete(event);
      this.onceListeners.delete(event);
    } else {
      this.listeners.clear();
      this.onceListeners.clear();
    }
    return this;
  }

  listenerCount<K extends keyof TEvents>(event: K): number {
    return (this.listeners.get(event)?.size ?? 0) + 
           (this.onceListeners.get(event)?.size ?? 0);
  }
}
```

### Step 3: Promise-based Wait
```typescript
class TypedEventEmitter<TEvents extends EventMap> {
  // ... previous methods ...

  waitFor<K extends keyof TEvents>(
    event: K,
    timeout?: number
  ): Promise<TEvents[K]> {
    return new Promise((resolve, reject) => {
      let timeoutId: NodeJS.Timeout | undefined;

      const handler: EventHandler<TEvents[K]> = (data) => {
        if (timeoutId) clearTimeout(timeoutId);
        resolve(data);
      };

      this.once(event, handler);

      if (timeout) {
        timeoutId = setTimeout(() => {
          this.off(event, handler);
          reject(new Error(`Timeout waiting for ${String(event)}`));
        }, timeout);
      }
    });
  }
}
```

### Step 4: Usage
```typescript
const emitter = new TypedEventEmitter<AppEvents>();

// Type-safe registration - TypeScript knows the payload type
emitter
  .on('user:login', ({ userId, timestamp }) => {
    console.log(`User ${userId} logged in at ${timestamp}`);
  })
  .on('message:new', ({ id, content, from }) => {
    console.log(`New message from ${from}: ${content}`);
  })
  .on('error', (error) => {
    console.error('Error:', error.message);
  });

// Type-safe emission
emitter.emit('user:login', {
  userId: '123',
  timestamp: new Date()
});

// This would be a TypeScript error:
// emitter.emit('user:login', { wrong: 'data' });

// Async waiting
async function waitForLogin() {
  const loginData = await emitter.waitFor('user:login', 5000);
  console.log(`Got login: ${loginData.userId}`);
}
```

### Step 5: Inheritance Pattern
```typescript
class Application extends TypedEventEmitter<AppEvents> {
  private users: Map<string, { name: string }> = new Map();

  login(userId: string, name: string): void {
    this.users.set(userId, { name });
    this.emit('user:login', { userId, timestamp: new Date() });
  }

  logout(userId: string): void {
    this.users.delete(userId);
    this.emit('user:logout', { userId });
  }

  sendMessage(from: string, content: string): void {
    const id = crypto.randomUUID();
    this.emit('message:new', { id, content, from });
  }
}

const app = new Application();
app.on('user:login', ({ userId }) => console.log(`Welcome ${userId}!`));
app.login('user1', 'Alice');
```

## Key Concepts
- **Generic constraints**: `TEvents extends EventMap`
- **keyof**: Get union of event names
- **Method chaining**: Return `this` for fluent API
- **Mapped event types**: Event name → payload type mapping
