# 📘 Project 2: Todo List

## Overview
Build a type-safe todo list application with classes, generics, and DOM type integration.

## Learning Objectives
- Classes and access modifiers
- Generics introduction
- DOM TypeScript types
- Local storage typing

## Requirements
1. Add, complete, delete todos
2. Filter by status
3. Persist to localStorage
4. Type-safe DOM manipulation

## Implementation

### Step 1: Todo Types
```typescript
interface Todo {
  id: string;
  title: string;
  completed: boolean;
  createdAt: Date;
  dueDate?: Date;
  priority: Priority;
}

enum Priority {
  Low = 'low',
  Medium = 'medium',
  High = 'high'
}

type TodoFilter = 'all' | 'active' | 'completed';
```

### Step 2: Storage Class with Generics
```typescript
class Storage<T> {
  constructor(private key: string) {}

  get(): T | null {
    const data = localStorage.getItem(this.key);
    return data ? JSON.parse(data) : null;
  }

  set(value: T): void {
    localStorage.setItem(this.key, JSON.stringify(value));
  }

  clear(): void {
    localStorage.removeItem(this.key);
  }
}
```

### Step 3: TodoList Class
```typescript
class TodoList {
  private todos: Todo[] = [];
  private storage = new Storage<Todo[]>('todos');

  constructor() {
    this.todos = this.storage.get() ?? [];
  }

  add(title: string, priority: Priority = Priority.Medium, dueDate?: Date): Todo {
    const todo: Todo = {
      id: crypto.randomUUID(),
      title,
      completed: false,
      createdAt: new Date(),
      dueDate,
      priority
    };

    this.todos.push(todo);
    this.save();
    return todo;
  }

  toggle(id: string): Todo | undefined {
    const todo = this.todos.find(t => t.id === id);
    if (todo) {
      todo.completed = !todo.completed;
      this.save();
    }
    return todo;
  }

  delete(id: string): boolean {
    const index = this.todos.findIndex(t => t.id === id);
    if (index !== -1) {
      this.todos.splice(index, 1);
      this.save();
      return true;
    }
    return false;
  }

  filter(filter: TodoFilter): Todo[] {
    switch (filter) {
      case 'active': return this.todos.filter(t => !t.completed);
      case 'completed': return this.todos.filter(t => t.completed);
      default: return [...this.todos];
    }
  }

  private save(): void {
    this.storage.set(this.todos);
  }
}
```

### Step 4: DOM Integration
```typescript
class TodoUI {
  private list: TodoList;
  private container: HTMLElement;

  constructor(containerId: string) {
    const el = document.getElementById(containerId);
    if (!el) throw new Error(`Element ${containerId} not found`);
    
    this.container = el;
    this.list = new TodoList();
    this.render();
  }

  private render(): void {
    this.container.innerHTML = '';
    
    const todos = this.list.filter('all');
    todos.forEach(todo => {
      const item = this.createTodoElement(todo);
      this.container.appendChild(item);
    });
  }

  private createTodoElement(todo: Todo): HTMLElement {
    const div = document.createElement('div');
    div.className = `todo-item ${todo.completed ? 'completed' : ''}`;
    div.dataset.id = todo.id;

    const checkbox = document.createElement('input');
    checkbox.type = 'checkbox';
    checkbox.checked = todo.completed;
    checkbox.addEventListener('change', () => {
      this.list.toggle(todo.id);
      this.render();
    });

    const title = document.createElement('span');
    title.textContent = todo.title;

    const deleteBtn = document.createElement('button');
    deleteBtn.textContent = '×';
    deleteBtn.addEventListener('click', () => {
      this.list.delete(todo.id);
      this.render();
    });

    div.append(checkbox, title, deleteBtn);
    return div;
  }

  addTodo(title: string): void {
    this.list.add(title);
    this.render();
  }
}

// Usage
const ui = new TodoUI('app');
```

## Key Concepts
- **Generics**: `Storage<T>` works with any data type
- **DOM Types**: `HTMLElement`, `HTMLInputElement` for type safety
- **Optional properties**: `dueDate?: Date`
- **Union types**: `TodoFilter = 'all' | 'active' | 'completed'`
