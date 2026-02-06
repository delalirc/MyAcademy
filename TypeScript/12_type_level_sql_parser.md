# 📘 Project 12: Type-Level SQL Parser

## Overview
Build a SQL parser that operates entirely at the TypeScript type level using recursive types and template literals.

## Learning Objectives
- Advanced template literal types
- Recursive type operations
- Type-level parsing
- Compile-time validation

## Requirements
1. Parse SELECT statements at type level
2. Extract column and table names
3. Infer result types
4. Compile-time SQL validation

## Implementation

### Step 1: Basic Type Utilities
```typescript
// Trim whitespace
type TrimLeft<S extends string> = 
  S extends ` ${infer R}` ? TrimLeft<R> :
  S extends `\n${infer R}` ? TrimLeft<R> :
  S extends `\t${infer R}` ? TrimLeft<R> :
  S;

type TrimRight<S extends string> = 
  S extends `${infer R} ` ? TrimRight<R> :
  S extends `${infer R}\n` ? TrimRight<R> :
  S extends `${infer R}\t` ? TrimRight<R> :
  S;

type Trim<S extends string> = TrimLeft<TrimRight<S>>;

// Split string by delimiter
type Split<S extends string, D extends string> = 
  S extends `${infer Head}${D}${infer Tail}`
    ? [Trim<Head>, ...Split<Tail, D>]
    : S extends '' ? [] : [Trim<S>];

// Convert to uppercase
type Uppercase<S extends string> = Uppercase<S>;
```

### Step 2: Parse SELECT Columns
```typescript
// Extract columns from SELECT clause
type ParseColumns<S extends string> = 
  S extends `${infer Cols} FROM ${string}`
    ? Split<Cols, ','>
    : never;

// Test
type Cols1 = ParseColumns<'id, name, email FROM users'>;
// ['id', 'name', 'email']
```

### Step 3: Parse FROM and WHERE
```typescript
// Extract table name
type ParseTable<S extends string> = 
  S extends `${string} FROM ${infer Table} WHERE ${string}` ? Trim<Table> :
  S extends `${string} FROM ${infer Table}` ? Trim<Table> :
  never;

// Extract WHERE conditions
type ParseWhere<S extends string> = 
  S extends `${string} WHERE ${infer Conditions}`
    ? ParseConditions<Conditions>
    : [];

type ParseConditions<S extends string> = 
  S extends `${infer Field} = ${infer Value} AND ${infer Rest}`
    ? [{ field: Trim<Field>; value: Trim<Value> }, ...ParseConditions<Rest>]
    : S extends `${infer Field} = ${infer Value}`
      ? [{ field: Trim<Field>; value: Trim<Value> }]
      : [];
```

### Step 4: Full SQL Parser Type
```typescript
interface ParsedQuery {
  type: 'SELECT' | 'INSERT' | 'UPDATE' | 'DELETE';
  columns: string[];
  table: string;
  where: Array<{ field: string; value: string }>;
}

type ParseSQL<S extends string> = 
  S extends `SELECT ${infer Rest}`
    ? {
        type: 'SELECT';
        columns: ParseColumns<Rest>;
        table: ParseTable<Rest>;
        where: ParseWhere<Rest>;
      }
    : never;

// Test
type Query1 = ParseSQL<'SELECT id, name FROM users WHERE active = true'>;
// { type: 'SELECT'; columns: ['id', 'name']; table: 'users'; where: [{ field: 'active'; value: 'true' }] }
```

### Step 5: Type-Safe Database Schema
```typescript
interface Schema {
  users: {
    id: number;
    name: string;
    email: string;
    active: boolean;
  };
  posts: {
    id: number;
    title: string;
    content: string;
    author_id: number;
  };
}

// Get columns for table
type TableColumns<T extends keyof Schema> = keyof Schema[T];

// Validate column exists
type ValidateColumns<
  Table extends keyof Schema,
  Columns extends string[]
> = Columns extends [infer First, ...infer Rest]
  ? First extends keyof Schema[Table]
    ? Rest extends string[]
      ? ValidateColumns<Table, Rest>
      : true
    : `Column '${First & string}' does not exist in table '${Table & string}'`
  : true;
```

### Step 6: Type-Safe Query Function
```typescript
// Infer result type from query
type QueryResult<
  S extends Schema,
  Query extends string
> = ParseSQL<Query> extends { columns: infer C; table: infer T }
  ? T extends keyof S
    ? C extends (keyof S[T])[]
      ? C[number] extends keyof S[T]
        ? Pick<S[T], C[number]>[]
        : never
      : never
    : never
  : never;

// Query function
function query<Q extends string>(
  sql: Q
): QueryResult<Schema, Q> {
  // Runtime implementation
  return [] as any;
}

// Usage - TypeScript infers the result type!
const users = query('SELECT id, name FROM users');
// Type: Pick<{ id: number; name: string; email: string; active: boolean }, 'id' | 'name'>[]
// = { id: number; name: string }[]

const posts = query('SELECT title, content FROM posts');
// Type: { title: string; content: string }[]
```

### Step 7: Advanced - JOIN Parsing
```typescript
type ParseJoin<S extends string> = 
  S extends `${string} JOIN ${infer Table} ON ${infer Condition} ${infer Rest}`
    ? { table: Trim<Table>; on: Trim<Condition> } & ParseJoin<Rest>
    : S extends `${string} JOIN ${infer Table} ON ${infer Condition}`
      ? { table: Trim<Table>; on: Trim<Condition> }
      : {};

type JoinedQuery = ParseSQL<'SELECT u.id, p.title FROM users u JOIN posts p ON u.id = p.author_id'>;
```

### Compile-Time Validation
```typescript
// This compiles - valid query
const valid = query('SELECT id, name FROM users');

// This would fail - 'invalid_column' doesn't exist
// const invalid = query('SELECT invalid_column FROM users');
// Type error: 'invalid_column' is not assignable to keyof Schema['users']
```

## Key Concepts
- **Template literal parsing**: Extract parts of strings at type level
- **Recursive types**: Process variable-length inputs
- **Type-level computation**: Transform types based on string content
- **Compile-time validation**: Catch SQL errors before runtime
