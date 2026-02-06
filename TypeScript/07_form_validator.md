# 📘 Project 7: Form Validator

## Overview
Build a type-safe form validator using mapped types and conditional types.

## Learning Objectives
- Mapped types
- Conditional types
- Template literal types
- Type inference from schemas

## Requirements
1. Schema-based validation
2. Type-safe error messages
3. Infer form data type from schema
4. Async validation support

## Implementation

### Step 1: Validation Rules
```typescript
type ValidationRule<T> = {
  validate: (value: T) => boolean | Promise<boolean>;
  message: string;
};

type FieldSchema<T> = {
  type: 'string' | 'number' | 'boolean' | 'date';
  required?: boolean;
  rules?: ValidationRule<T>[];
};

type FormSchema = Record<string, FieldSchema<any>>;
```

### Step 2: Type Inference from Schema
```typescript
// Map schema type to TypeScript type
type SchemaToType<T extends FieldSchema<any>> = 
  T['type'] extends 'string' ? string :
  T['type'] extends 'number' ? number :
  T['type'] extends 'boolean' ? boolean :
  T['type'] extends 'date' ? Date :
  never;

// Infer form data type from schema
type InferFormData<S extends FormSchema> = {
  [K in keyof S]: S[K]['required'] extends true 
    ? SchemaToType<S[K]> 
    : SchemaToType<S[K]> | undefined;
};

// Error type for each field
type FormErrors<S extends FormSchema> = {
  [K in keyof S]?: string[];
};
```

### Step 3: Built-in Rules
```typescript
const rules = {
  required: <T>(): ValidationRule<T> => ({
    validate: (value) => value !== undefined && value !== null && value !== '',
    message: 'This field is required',
  }),

  minLength: (min: number): ValidationRule<string> => ({
    validate: (value) => value.length >= min,
    message: `Minimum length is ${min} characters`,
  }),

  maxLength: (max: number): ValidationRule<string> => ({
    validate: (value) => value.length <= max,
    message: `Maximum length is ${max} characters`,
  }),

  email: (): ValidationRule<string> => ({
    validate: (value) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value),
    message: 'Invalid email address',
  }),

  min: (min: number): ValidationRule<number> => ({
    validate: (value) => value >= min,
    message: `Minimum value is ${min}`,
  }),

  max: (max: number): ValidationRule<number> => ({
    validate: (value) => value <= max,
    message: `Maximum value is ${max}`,
  }),

  pattern: (regex: RegExp, msg: string): ValidationRule<string> => ({
    validate: (value) => regex.test(value),
    message: msg,
  }),

  custom: <T>(fn: (value: T) => boolean, msg: string): ValidationRule<T> => ({
    validate: fn,
    message: msg,
  }),
};
```

### Step 4: Validator Class
```typescript
type ValidationResult<S extends FormSchema> = 
  | { valid: true; data: InferFormData<S> }
  | { valid: false; errors: FormErrors<S> };

class FormValidator<S extends FormSchema> {
  constructor(private schema: S) {}

  async validate(data: Partial<InferFormData<S>>): Promise<ValidationResult<S>> {
    const errors: FormErrors<S> = {};
    let hasErrors = false;

    for (const [fieldName, fieldSchema] of Object.entries(this.schema)) {
      const value = data[fieldName as keyof typeof data];
      const fieldErrors: string[] = [];

      // Check required
      if (fieldSchema.required && (value === undefined || value === null || value === '')) {
        fieldErrors.push('This field is required');
      }

      // Run validation rules
      if (value !== undefined && fieldSchema.rules) {
        for (const rule of fieldSchema.rules) {
          const isValid = await rule.validate(value);
          if (!isValid) {
            fieldErrors.push(rule.message);
          }
        }
      }

      if (fieldErrors.length > 0) {
        errors[fieldName as keyof S] = fieldErrors;
        hasErrors = true;
      }
    }

    if (hasErrors) {
      return { valid: false, errors };
    }

    return { valid: true, data: data as InferFormData<S> };
  }

  // Validate single field
  async validateField<K extends keyof S>(
    field: K,
    value: SchemaToType<S[K]>
  ): Promise<string[]> {
    const fieldSchema = this.schema[field];
    const errors: string[] = [];

    if (fieldSchema.required && !value) {
      errors.push('This field is required');
    }

    if (value && fieldSchema.rules) {
      for (const rule of fieldSchema.rules) {
        const isValid = await rule.validate(value);
        if (!isValid) {
          errors.push(rule.message);
        }
      }
    }

    return errors;
  }
}
```

### Step 5: Usage
```typescript
// Define schema
const userSchema = {
  name: {
    type: 'string' as const,
    required: true,
    rules: [rules.minLength(2), rules.maxLength(50)],
  },
  email: {
    type: 'string' as const,
    required: true,
    rules: [rules.email()],
  },
  age: {
    type: 'number' as const,
    required: false,
    rules: [rules.min(0), rules.max(150)],
  },
  password: {
    type: 'string' as const,
    required: true,
    rules: [
      rules.minLength(8),
      rules.pattern(/[A-Z]/, 'Must contain uppercase letter'),
      rules.pattern(/[0-9]/, 'Must contain number'),
    ],
  },
} satisfies FormSchema;

// TypeScript infers the form data type
type UserFormData = InferFormData<typeof userSchema>;
// { name: string; email: string; age: number | undefined; password: string }

const validator = new FormValidator(userSchema);

async function handleSubmit(formData: unknown) {
  const result = await validator.validate(formData as Partial<UserFormData>);

  if (result.valid) {
    // result.data is fully typed
    console.log(`Welcome ${result.data.name}!`);
  } else {
    // Show errors
    Object.entries(result.errors).forEach(([field, messages]) => {
      console.log(`${field}: ${messages?.join(', ')}`);
    });
  }
}
```

## Key Concepts
- **Mapped types**: `{ [K in keyof S]: ... }`
- **Conditional types**: `T extends 'string' ? string : number`
- **Type inference**: `InferFormData<typeof schema>`
- **satisfies**: Validate schema shape while preserving literal types
