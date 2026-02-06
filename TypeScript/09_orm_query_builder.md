# 📘 Project 9: ORM Query Builder

## Overview
Build a type-safe ORM query builder with builder pattern and method chaining types.

## Learning Objectives
- Builder pattern with types
- Method chaining type inference
- Mapped types for models
- Conditional return types

## Requirements
1. Type-safe table definitions
2. Select/Where/Join with type safety
3. Method chaining
4. SQL generation

## Implementation

### Step 1: Model Types
```typescript
interface ColumnDef {
  type: 'string' | 'number' | 'boolean' | 'date';
  nullable?: boolean;
  primaryKey?: boolean;
}

type TableSchema = Record<string, ColumnDef>;

type InferColumnType<C extends ColumnDef> = 
  C['type'] extends 'string' ? string :
  C['type'] extends 'number' ? number :
  C['type'] extends 'boolean' ? boolean :
  C['type'] extends 'date' ? Date :
  never;

type InferModel<S extends TableSchema> = {
  [K in keyof S]: S[K]['nullable'] extends true 
    ? InferColumnType<S[K]> | null 
    : InferColumnType<S[K]>;
};
```

### Step 2: Table Definition
```typescript
const usersSchema = {
  id: { type: 'number', primaryKey: true },
  name: { type: 'string' },
  email: { type: 'string' },
  age: { type: 'number', nullable: true },
  active: { type: 'boolean' },
} as const satisfies TableSchema;

type User = InferModel<typeof usersSchema>;
// { id: number; name: string; email: string; age: number | null; active: boolean }
```

### Step 3: Query Builder
```typescript
type WhereOperator = '=' | '!=' | '>' | '<' | '>=' | '<=' | 'LIKE' | 'IN';

interface WhereClause<T> {
  field: keyof T;
  operator: WhereOperator;
  value: unknown;
}

class QueryBuilder<T, Selected extends keyof T = keyof T> {
  private tableName: string;
  private selectedFields: (keyof T)[] = [];
  private whereClauses: WhereClause<T>[] = [];
  private orderByFields: { field: keyof T; direction: 'ASC' | 'DESC' }[] = [];
  private limitValue?: number;
  private offsetValue?: number;

  constructor(tableName: string) {
    this.tableName = tableName;
  }

  select<K extends keyof T>(...fields: K[]): QueryBuilder<T, K> {
    const builder = new QueryBuilder<T, K>(this.tableName);
    builder.selectedFields = fields;
    builder.whereClauses = this.whereClauses;
    return builder;
  }

  where<K extends keyof T>(
    field: K,
    operator: WhereOperator,
    value: T[K]
  ): this {
    this.whereClauses.push({ field, operator, value });
    return this;
  }

  andWhere<K extends keyof T>(
    field: K,
    operator: WhereOperator,
    value: T[K]
  ): this {
    return this.where(field, operator, value);
  }

  orderBy<K extends keyof T>(field: K, direction: 'ASC' | 'DESC' = 'ASC'): this {
    this.orderByFields.push({ field, direction });
    return this;
  }

  limit(count: number): this {
    this.limitValue = count;
    return this;
  }

  offset(count: number): this {
    this.offsetValue = count;
    return this;
  }

  toSQL(): string {
    const fields = this.selectedFields.length > 0 
      ? this.selectedFields.join(', ') 
      : '*';
    
    let sql = `SELECT ${fields} FROM ${this.tableName}`;

    if (this.whereClauses.length > 0) {
      const conditions = this.whereClauses.map(({ field, operator, value }) => {
        const val = typeof value === 'string' ? `'${value}'` : value;
        return `${String(field)} ${operator} ${val}`;
      });
      sql += ` WHERE ${conditions.join(' AND ')}`;
    }

    if (this.orderByFields.length > 0) {
      const orders = this.orderByFields.map(
        ({ field, direction }) => `${String(field)} ${direction}`
      );
      sql += ` ORDER BY ${orders.join(', ')}`;
    }

    if (this.limitValue) sql += ` LIMIT ${this.limitValue}`;
    if (this.offsetValue) sql += ` OFFSET ${this.offsetValue}`;

    return sql;
  }

  // Execute would return Pick<T, Selected>[]
  async execute(): Promise<Pick<T, Selected>[]> {
    console.log('Executing:', this.toSQL());
    return [] as Pick<T, Selected>[];
  }
}
```

### Step 4: Table Class
```typescript
class Table<S extends TableSchema> {
  constructor(
    private name: string,
    private schema: S
  ) {}

  query(): QueryBuilder<InferModel<S>> {
    return new QueryBuilder<InferModel<S>>(this.name);
  }

  // Insert with type checking
  insert(data: Omit<InferModel<S>, 'id'>): string {
    const columns = Object.keys(data).join(', ');
    const values = Object.values(data)
      .map(v => typeof v === 'string' ? `'${v}'` : v)
      .join(', ');
    return `INSERT INTO ${this.name} (${columns}) VALUES (${values})`;
  }
}
```

### Step 5: Usage
```typescript
const Users = new Table('users', usersSchema);

// Type-safe queries
const query = Users.query()
  .select('id', 'name', 'email')
  .where('active', '=', true)
  .where('age', '>', 18)
  .orderBy('name', 'ASC')
  .limit(10);

console.log(query.toSQL());
// SELECT id, name, email FROM users WHERE active = true AND age > 18 ORDER BY name ASC LIMIT 10

// Insert with type checking
const insertSQL = Users.insert({
  name: 'John',
  email: 'john@example.com',
  age: 25,
  active: true,
});
```

## Key Concepts
- **Builder pattern**: Method chaining with `this` return
- **Conditional types**: Return type changes based on selected fields
- **const assertions**: Preserve literal types in schema
- **satisfies**: Validate schema while keeping literal types
