# 📘 Project 3: JSON Validator

## Overview
Build a runtime JSON validator with type guards and type narrowing.

## Learning Objectives
- Type guards and type predicates
- Union types and narrowing
- Runtime type checking
- Discriminated unions

## Requirements
1. Validate JSON against schema
2. Type-safe validation results
3. Custom type guards
4. Detailed error messages

## Implementation

### Step 1: Schema Types
```typescript
type SchemaType = 
  | { type: 'string'; minLength?: number; maxLength?: number; pattern?: string }
  | { type: 'number'; min?: number; max?: number; integer?: boolean }
  | { type: 'boolean' }
  | { type: 'null' }
  | { type: 'array'; items: SchemaType; minItems?: number; maxItems?: number }
  | { type: 'object'; properties: Record<string, SchemaType>; required?: string[] };

interface ValidationError {
  path: string;
  message: string;
  expected: string;
  received: string;
}

type ValidationResult = 
  | { valid: true; data: unknown }
  | { valid: false; errors: ValidationError[] };
```

### Step 2: Type Guards
```typescript
function isString(value: unknown): value is string {
  return typeof value === 'string';
}

function isNumber(value: unknown): value is number {
  return typeof value === 'number' && !isNaN(value);
}

function isBoolean(value: unknown): value is boolean {
  return typeof value === 'boolean';
}

function isNull(value: unknown): value is null {
  return value === null;
}

function isArray(value: unknown): value is unknown[] {
  return Array.isArray(value);
}

function isObject(value: unknown): value is Record<string, unknown> {
  return typeof value === 'object' && value !== null && !Array.isArray(value);
}
```

### Step 3: Validator
```typescript
class JSONValidator {
  validate(data: unknown, schema: SchemaType, path: string = ''): ValidationResult {
    const errors: ValidationError[] = [];

    switch (schema.type) {
      case 'string':
        if (!isString(data)) {
          errors.push({ path, message: 'Expected string', expected: 'string', received: typeof data });
        } else {
          if (schema.minLength && data.length < schema.minLength) {
            errors.push({ path, message: `Minimum length is ${schema.minLength}`, expected: `>=${schema.minLength}`, received: String(data.length) });
          }
          if (schema.maxLength && data.length > schema.maxLength) {
            errors.push({ path, message: `Maximum length is ${schema.maxLength}`, expected: `<=${schema.maxLength}`, received: String(data.length) });
          }
          if (schema.pattern && !new RegExp(schema.pattern).test(data)) {
            errors.push({ path, message: `Must match pattern ${schema.pattern}`, expected: schema.pattern, received: data });
          }
        }
        break;

      case 'number':
        if (!isNumber(data)) {
          errors.push({ path, message: 'Expected number', expected: 'number', received: typeof data });
        } else {
          if (schema.integer && !Number.isInteger(data)) {
            errors.push({ path, message: 'Must be integer', expected: 'integer', received: 'float' });
          }
          if (schema.min !== undefined && data < schema.min) {
            errors.push({ path, message: `Minimum is ${schema.min}`, expected: `>=${schema.min}`, received: String(data) });
          }
          if (schema.max !== undefined && data > schema.max) {
            errors.push({ path, message: `Maximum is ${schema.max}`, expected: `<=${schema.max}`, received: String(data) });
          }
        }
        break;

      case 'boolean':
        if (!isBoolean(data)) {
          errors.push({ path, message: 'Expected boolean', expected: 'boolean', received: typeof data });
        }
        break;

      case 'null':
        if (!isNull(data)) {
          errors.push({ path, message: 'Expected null', expected: 'null', received: typeof data });
        }
        break;

      case 'array':
        if (!isArray(data)) {
          errors.push({ path, message: 'Expected array', expected: 'array', received: typeof data });
        } else {
          if (schema.minItems && data.length < schema.minItems) {
            errors.push({ path, message: `Minimum items is ${schema.minItems}`, expected: `>=${schema.minItems}`, received: String(data.length) });
          }
          data.forEach((item, index) => {
            const result = this.validate(item, schema.items, `${path}[${index}]`);
            if (!result.valid) errors.push(...result.errors);
          });
        }
        break;

      case 'object':
        if (!isObject(data)) {
          errors.push({ path, message: 'Expected object', expected: 'object', received: typeof data });
        } else {
          // Check required fields
          schema.required?.forEach(key => {
            if (!(key in data)) {
              errors.push({ path: `${path}.${key}`, message: 'Required field missing', expected: 'present', received: 'missing' });
            }
          });
          // Validate properties
          Object.entries(schema.properties).forEach(([key, propSchema]) => {
            if (key in data) {
              const result = this.validate(data[key], propSchema, `${path}.${key}`);
              if (!result.valid) errors.push(...result.errors);
            }
          });
        }
        break;
    }

    return errors.length === 0 
      ? { valid: true, data } 
      : { valid: false, errors };
  }
}
```

### Step 4: Usage Example
```typescript
const userSchema: SchemaType = {
  type: 'object',
  required: ['name', 'email', 'age'],
  properties: {
    name: { type: 'string', minLength: 1, maxLength: 100 },
    email: { type: 'string', pattern: '^[^@]+@[^@]+\\.[^@]+$' },
    age: { type: 'number', min: 0, max: 150, integer: true },
    tags: { type: 'array', items: { type: 'string' }, maxItems: 10 }
  }
};

const validator = new JSONValidator();
const result = validator.validate({ name: 'John', email: 'invalid', age: 25 }, userSchema);

if (!result.valid) {
  result.errors.forEach(err => console.log(`${err.path}: ${err.message}`));
}
```

## Key Concepts
- **Type predicates**: `value is string` return type
- **Discriminated unions**: `{ type: 'string' } | { type: 'number' }`
- **Type narrowing**: Switch narrows union types
