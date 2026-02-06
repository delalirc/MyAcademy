# 📘 Project 1: Type-Safe Calculator

## Overview
Build a calculator with fully typed operations, demonstrating TypeScript fundamentals and type safety.

## Learning Objectives
- Basic TypeScript types and interfaces
- Enums for operation types
- Function overloading
- Strict type checking

## Requirements
1. Support +, -, *, /, %, ^
2. Type-safe operation functions
3. Error handling for invalid operations
4. Expression parsing

## Implementation

### Step 1: Types and Interfaces
```typescript
enum Operation {
  Add = '+',
  Subtract = '-',
  Multiply = '*',
  Divide = '/',
  Modulo = '%',
  Power = '^'
}

interface CalculatorResult {
  value: number;
  expression: string;
  operation: Operation;
}

type NumberInput = number | string;
```

### Step 2: Calculator Class
```typescript
class Calculator {
  private history: CalculatorResult[] = [];

  private parseNumber(input: NumberInput): number {
    const num = typeof input === 'string' ? parseFloat(input) : input;
    if (isNaN(num)) {
      throw new Error(`Invalid number: ${input}`);
    }
    return num;
  }

  calculate(a: NumberInput, op: Operation, b: NumberInput): CalculatorResult {
    const numA = this.parseNumber(a);
    const numB = this.parseNumber(b);

    let value: number;
    switch (op) {
      case Operation.Add: value = numA + numB; break;
      case Operation.Subtract: value = numA - numB; break;
      case Operation.Multiply: value = numA * numB; break;
      case Operation.Divide:
        if (numB === 0) throw new Error('Division by zero');
        value = numA / numB;
        break;
      case Operation.Modulo: value = numA % numB; break;
      case Operation.Power: value = Math.pow(numA, numB); break;
    }

    const result: CalculatorResult = {
      value,
      expression: `${numA} ${op} ${numB} = ${value}`,
      operation: op
    };

    this.history.push(result);
    return result;
  }

  getHistory(): readonly CalculatorResult[] {
    return this.history;
  }
}
```

### Step 3: Expression Parser
```typescript
function parseExpression(expr: string): CalculatorResult {
  const calc = new Calculator();
  const tokens = expr.split(/\s+/);
  
  if (tokens.length !== 3) {
    throw new Error('Expression must be: number operator number');
  }

  const [a, opStr, b] = tokens;
  const op = Object.values(Operation).find(o => o === opStr);
  
  if (!op) {
    throw new Error(`Unknown operator: ${opStr}`);
  }

  return calc.calculate(a, op as Operation, b);
}

// Usage
const result = parseExpression("10 + 5");
console.log(result.expression); // "10 + 5 = 15"
```

## Testing
```typescript
import { describe, it, expect } from 'vitest';

describe('Calculator', () => {
  const calc = new Calculator();

  it('adds numbers', () => {
    expect(calc.calculate(2, Operation.Add, 3).value).toBe(5);
  });

  it('handles division by zero', () => {
    expect(() => calc.calculate(5, Operation.Divide, 0)).toThrow();
  });
});
```
