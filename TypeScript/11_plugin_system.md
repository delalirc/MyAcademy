# 📘 Project 11: Plugin System

## Overview
Build an extensible plugin system using declaration merging and module augmentation.

## Learning Objectives
- Declaration merging
- Module augmentation
- Interface extension
- Plugin lifecycle

## Requirements
1. Plugin registration
2. Hook system
3. Type-safe plugin APIs
4. Module augmentation for extension

## Implementation

### Step 1: Core Types
```typescript
// core/types.ts
export interface PluginContext {
  app: Application;
  config: AppConfig;
}

export interface Plugin {
  name: string;
  version: string;
  install(context: PluginContext): void | Promise<void>;
  uninstall?(): void | Promise<void>;
}

export interface AppConfig {
  name: string;
  debug: boolean;
}

// Allow plugins to extend this
export interface PluginAPIs {}

export interface HookMap {
  'app:init': [];
  'app:ready': [];
  'app:destroy': [];
}
```

### Step 2: Hook System
```typescript
// core/hooks.ts
type HookHandler<Args extends unknown[]> = (...args: Args) => void | Promise<void>;

class HookSystem<Hooks extends Record<string, unknown[]>> {
  private hooks: Map<keyof Hooks, Set<HookHandler<any>>> = new Map();

  register<K extends keyof Hooks>(hook: K, handler: HookHandler<Hooks[K]>): () => void {
    if (!this.hooks.has(hook)) {
      this.hooks.set(hook, new Set());
    }
    this.hooks.get(hook)!.add(handler);
    
    return () => this.hooks.get(hook)?.delete(handler);
  }

  async trigger<K extends keyof Hooks>(hook: K, ...args: Hooks[K]): Promise<void> {
    const handlers = this.hooks.get(hook);
    if (!handlers) return;

    for (const handler of handlers) {
      await handler(...args);
    }
  }
}
```

### Step 3: Application Core
```typescript
// core/application.ts
export class Application {
  private plugins: Map<string, Plugin> = new Map();
  private _apis: PluginAPIs = {} as PluginAPIs;
  public hooks = new HookSystem<HookMap>();
  public config: AppConfig;

  constructor(config: AppConfig) {
    this.config = config;
  }

  get api(): PluginAPIs {
    return this._apis;
  }

  // Register API from plugin
  registerAPI<K extends keyof PluginAPIs>(name: K, api: PluginAPIs[K]): void {
    (this._apis as any)[name] = api;
  }

  async use(plugin: Plugin): Promise<void> {
    if (this.plugins.has(plugin.name)) {
      throw new Error(`Plugin ${plugin.name} already installed`);
    }

    await plugin.install({ app: this, config: this.config });
    this.plugins.set(plugin.name, plugin);
    
    console.log(`Plugin ${plugin.name}@${plugin.version} installed`);
  }

  async start(): Promise<void> {
    await this.hooks.trigger('app:init');
    await this.hooks.trigger('app:ready');
  }

  async stop(): Promise<void> {
    await this.hooks.trigger('app:destroy');
    
    for (const [name, plugin] of this.plugins) {
      await plugin.uninstall?.();
      console.log(`Plugin ${name} uninstalled`);
    }
  }
}
```

### Step 4: Example Plugin with Module Augmentation
```typescript
// plugins/logger.ts
import { Plugin, PluginContext, PluginAPIs, HookMap } from '../core/types';

// Extend hook map
declare module '../core/types' {
  interface HookMap {
    'log:info': [message: string];
    'log:error': [error: Error];
  }

  interface PluginAPIs {
    logger: LoggerAPI;
  }
}

interface LoggerAPI {
  info(message: string): void;
  error(error: Error): void;
  debug(message: string): void;
}

export const loggerPlugin: Plugin = {
  name: 'logger',
  version: '1.0.0',
  
  install({ app, config }: PluginContext) {
    const logger: LoggerAPI = {
      info(message: string) {
        console.log(`[INFO] ${message}`);
        app.hooks.trigger('log:info', message);
      },
      error(error: Error) {
        console.error(`[ERROR] ${error.message}`);
        app.hooks.trigger('log:error', error);
      },
      debug(message: string) {
        if (config.debug) {
          console.log(`[DEBUG] ${message}`);
        }
      },
    };

    app.registerAPI('logger', logger);
    
    app.hooks.register('app:ready', () => {
      logger.info('Application started');
    });
  },
  
  uninstall() {
    console.log('Logger plugin cleanup');
  },
};
```

### Step 5: Another Plugin Example
```typescript
// plugins/analytics.ts
declare module '../core/types' {
  interface HookMap {
    'analytics:track': [event: string, data: Record<string, unknown>];
  }

  interface PluginAPIs {
    analytics: AnalyticsAPI;
  }
}

interface AnalyticsAPI {
  track(event: string, data?: Record<string, unknown>): void;
  identify(userId: string): void;
}

export const analyticsPlugin: Plugin = {
  name: 'analytics',
  version: '1.0.0',
  
  install({ app }: PluginContext) {
    const analytics: AnalyticsAPI = {
      track(event, data = {}) {
        console.log(`[Analytics] ${event}`, data);
        app.hooks.trigger('analytics:track', event, data);
      },
      identify(userId) {
        console.log(`[Analytics] Identified user: ${userId}`);
      },
    };

    app.registerAPI('analytics', analytics);
  },
};
```

### Step 6: Usage
```typescript
import { Application } from './core/application';
import { loggerPlugin } from './plugins/logger';
import { analyticsPlugin } from './plugins/analytics';

async function main() {
  const app = new Application({
    name: 'MyApp',
    debug: true,
  });

  // Install plugins
  await app.use(loggerPlugin);
  await app.use(analyticsPlugin);

  // Type-safe API access
  app.api.logger.info('Hello from app!');
  app.api.analytics.track('page_view', { path: '/' });

  // Type-safe hooks
  app.hooks.register('log:info', (message) => {
    // TypeScript knows message is string
    app.api.analytics.track('log', { message });
  });

  await app.start();
}

main();
```

## Key Concepts
- **Declaration merging**: Extend interfaces across files
- **Module augmentation**: `declare module` to extend types
- **Plugin isolation**: Each plugin adds its own APIs
- **Type accumulation**: APIs grow as plugins are added
