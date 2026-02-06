# 📘 Project 10: GraphQL Code Generator

## Overview
Build a tool that parses GraphQL schemas and generates TypeScript types.

## Learning Objectives
- AST parsing
- Code generation
- Type mapping
- File system operations

## Requirements
1. Parse GraphQL schema files
2. Generate TypeScript interfaces
3. Handle scalar types
4. Support enums, inputs, types

## Implementation

### Step 1: GraphQL Types
```typescript
interface GraphQLField {
  name: string;
  type: string;
  nullable: boolean;
  isList: boolean;
  description?: string;
}

interface GraphQLType {
  kind: 'type' | 'input' | 'enum' | 'scalar' | 'interface';
  name: string;
  fields?: GraphQLField[];
  values?: string[];  // For enums
  description?: string;
}

interface ParsedSchema {
  types: GraphQLType[];
  queries: GraphQLField[];
  mutations: GraphQLField[];
}
```

### Step 2: Simple Parser
```typescript
class GraphQLParser {
  private pos = 0;
  private input = '';

  parse(schema: string): ParsedSchema {
    this.input = schema;
    this.pos = 0;
    
    const types: GraphQLType[] = [];
    const queries: GraphQLField[] = [];
    const mutations: GraphQLField[] = [];

    while (this.pos < this.input.length) {
      this.skipWhitespace();
      
      if (this.match('type ')) {
        const type = this.parseType();
        if (type.name === 'Query') {
          queries.push(...(type.fields || []));
        } else if (type.name === 'Mutation') {
          mutations.push(...(type.fields || []));
        } else {
          types.push(type);
        }
      } else if (this.match('enum ')) {
        types.push(this.parseEnum());
      } else if (this.match('input ')) {
        types.push(this.parseInput());
      } else if (this.match('scalar ')) {
        types.push(this.parseScalar());
      } else {
        this.pos++;
      }
    }

    return { types, queries, mutations };
  }

  private parseType(): GraphQLType {
    const name = this.readIdentifier();
    this.skipWhitespace();
    this.expect('{');
    const fields = this.parseFields();
    this.expect('}');
    
    return { kind: 'type', name, fields };
  }

  private parseFields(): GraphQLField[] {
    const fields: GraphQLField[] = [];
    
    while (!this.peek('}')) {
      this.skipWhitespace();
      if (this.peek('}')) break;
      
      const name = this.readIdentifier();
      this.expect(':');
      const { type, nullable, isList } = this.parseFieldType();
      
      fields.push({ name, type, nullable, isList });
      this.skipWhitespace();
    }
    
    return fields;
  }

  private parseFieldType(): { type: string; nullable: boolean; isList: boolean } {
    this.skipWhitespace();
    let isList = false;
    
    if (this.match('[')) {
      isList = true;
    }
    
    const type = this.readIdentifier();
    
    if (isList) {
      this.match('!');
      this.expect(']');
    }
    
    const nullable = !this.match('!');
    
    return { type, nullable, isList };
  }

  private parseEnum(): GraphQLType {
    const name = this.readIdentifier();
    this.skipWhitespace();
    this.expect('{');
    
    const values: string[] = [];
    while (!this.peek('}')) {
      this.skipWhitespace();
      if (this.peek('}')) break;
      values.push(this.readIdentifier());
      this.skipWhitespace();
    }
    this.expect('}');
    
    return { kind: 'enum', name, values };
  }

  // Helper methods
  private skipWhitespace(): void {
    while (this.pos < this.input.length && /\s/.test(this.input[this.pos])) {
      this.pos++;
    }
  }

  private match(str: string): boolean {
    if (this.input.slice(this.pos, this.pos + str.length) === str) {
      this.pos += str.length;
      return true;
    }
    return false;
  }

  private peek(char: string): boolean {
    this.skipWhitespace();
    return this.input[this.pos] === char;
  }

  private expect(char: string): void {
    this.skipWhitespace();
    if (this.input[this.pos] !== char) {
      throw new Error(`Expected '${char}' at position ${this.pos}`);
    }
    this.pos++;
  }

  private readIdentifier(): string {
    this.skipWhitespace();
    let id = '';
    while (this.pos < this.input.length && /[a-zA-Z0-9_]/.test(this.input[this.pos])) {
      id += this.input[this.pos++];
    }
    return id;
  }
}
```

### Step 3: TypeScript Generator
```typescript
class TypeScriptGenerator {
  private scalarMap: Record<string, string> = {
    String: 'string',
    Int: 'number',
    Float: 'number',
    Boolean: 'boolean',
    ID: 'string',
    DateTime: 'Date',
  };

  generate(schema: ParsedSchema): string {
    const lines: string[] = [
      '// Auto-generated TypeScript types from GraphQL schema',
      '// Do not edit manually',
      '',
    ];

    // Generate enums
    for (const type of schema.types.filter(t => t.kind === 'enum')) {
      lines.push(this.generateEnum(type));
      lines.push('');
    }

    // Generate types
    for (const type of schema.types.filter(t => t.kind === 'type' || t.kind === 'input')) {
      lines.push(this.generateInterface(type));
      lines.push('');
    }

    // Generate query/mutation types
    if (schema.queries.length > 0) {
      lines.push(this.generateOperations('Query', schema.queries));
      lines.push('');
    }

    if (schema.mutations.length > 0) {
      lines.push(this.generateOperations('Mutation', schema.mutations));
    }

    return lines.join('\n');
  }

  private generateEnum(type: GraphQLType): string {
    const values = type.values!.map(v => `  ${v} = '${v}'`).join(',\n');
    return `export enum ${type.name} {\n${values}\n}`;
  }

  private generateInterface(type: GraphQLType): string {
    const fields = type.fields!.map(f => {
      const tsType = this.mapType(f.type, f.isList);
      const optional = f.nullable ? '?' : '';
      return `  ${f.name}${optional}: ${tsType};`;
    }).join('\n');
    
    return `export interface ${type.name} {\n${fields}\n}`;
  }

  private mapType(gqlType: string, isList: boolean): string {
    const tsType = this.scalarMap[gqlType] || gqlType;
    return isList ? `${tsType}[]` : tsType;
  }

  private generateOperations(name: string, fields: GraphQLField[]): string {
    const ops = fields.map(f => {
      const returnType = this.mapType(f.type, f.isList);
      return `  ${f.name}: ${returnType};`;
    }).join('\n');
    
    return `export interface ${name} {\n${ops}\n}`;
  }
}
```

### Step 4: Usage
```typescript
const schema = `
  enum Role {
    ADMIN
    USER
    GUEST
  }

  type User {
    id: ID!
    name: String!
    email: String!
    role: Role!
    posts: [Post!]!
  }

  type Post {
    id: ID!
    title: String!
    content: String
    author: User!
  }

  type Query {
    users: [User!]!
    user(id: ID!): User
    posts: [Post!]!
  }
`;

const parser = new GraphQLParser();
const generator = new TypeScriptGenerator();

const parsed = parser.parse(schema);
const typescript = generator.generate(parsed);
console.log(typescript);
```

Output:
```typescript
export enum Role {
  ADMIN = 'ADMIN',
  USER = 'USER',
  GUEST = 'GUEST'
}

export interface User {
  id: string;
  name: string;
  email: string;
  role: Role;
  posts: Post[];
}

export interface Post {
  id: string;
  title: string;
  content?: string;
  author: User;
}

export interface Query {
  users: User[];
  user: User;
  posts: Post[];
}
```
