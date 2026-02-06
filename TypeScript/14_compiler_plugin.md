# 📘 Project 14: Compiler Plugin (Transformer)

## Overview
Build a TypeScript compiler transformer that modifies code at compile time.

## Learning Objectives
- TypeScript Compiler API
- AST manipulation
- Custom transformers
- Build tool integration

## Requirements
1. Parse TypeScript AST
2. Transform specific patterns
3. Generate modified code
4. Integrate with build tools

## Implementation

### Step 1: Basic Transformer Structure
```typescript
import * as ts from 'typescript';

// Transformer factory
function createTransformer(): ts.TransformerFactory<ts.SourceFile> {
  return (context: ts.TransformationContext) => {
    return (sourceFile: ts.SourceFile) => {
      function visit(node: ts.Node): ts.Node {
        // Transform logic here
        return ts.visitEachChild(node, visit, context);
      }
      
      return ts.visitNode(sourceFile, visit) as ts.SourceFile;
    };
  };
}
```

### Step 2: Auto-Logger Transformer
```typescript
// Automatically add logging to functions marked with @log decorator
function createLoggerTransformer(): ts.TransformerFactory<ts.SourceFile> {
  return (context) => {
    return (sourceFile) => {
      function visit(node: ts.Node): ts.Node {
        // Check for function declarations with @log decorator
        if (ts.isFunctionDeclaration(node) && node.name) {
          const decorators = ts.getDecorators(node);
          const hasLogDecorator = decorators?.some(d => 
            ts.isIdentifier(d.expression) && d.expression.text === 'log'
          );

          if (hasLogDecorator) {
            return addLogging(node, context);
          }
        }

        return ts.visitEachChild(node, visit, context);
      }

      return ts.visitNode(sourceFile, visit) as ts.SourceFile;
    };
  };
}

function addLogging(
  node: ts.FunctionDeclaration,
  context: ts.TransformationContext
): ts.FunctionDeclaration {
  const factory = context.factory;
  const funcName = node.name?.text || 'anonymous';

  // Create: console.log('Entering functionName', arguments)
  const enterLog = factory.createExpressionStatement(
    factory.createCallExpression(
      factory.createPropertyAccessExpression(
        factory.createIdentifier('console'),
        factory.createIdentifier('log')
      ),
      undefined,
      [
        factory.createStringLiteral(`Entering ${funcName}`),
        factory.createIdentifier('arguments')
      ]
    )
  );

  // Wrap existing body
  const newBody = factory.createBlock([
    enterLog,
    ...(node.body?.statements || [])
  ], true);

  return factory.updateFunctionDeclaration(
    node,
    ts.getModifiers(node)?.filter(m => 
      !ts.isDecorator(m) || 
      !(ts.isIdentifier((m as ts.Decorator).expression) && 
        (m as ts.Decorator).expression.getText() === 'log')
    ),
    node.asteriskToken,
    node.name,
    node.typeParameters,
    node.parameters,
    node.type,
    newBody
  );
}
```

### Step 3: Enum to Object Transformer
```typescript
// Transform: enum Status { Active, Inactive }
// To: const Status = { Active: 0, Inactive: 1 } as const;

function createEnumTransformer(): ts.TransformerFactory<ts.SourceFile> {
  return (context) => {
    const factory = context.factory;

    return (sourceFile) => {
      function visit(node: ts.Node): ts.Node | ts.Node[] {
        if (ts.isEnumDeclaration(node)) {
          return transformEnum(node, factory);
        }
        return ts.visitEachChild(node, visit, context);
      }

      return ts.visitNode(sourceFile, visit) as ts.SourceFile;
    };
  };
}

function transformEnum(
  node: ts.EnumDeclaration,
  factory: ts.NodeFactory
): ts.VariableStatement {
  const properties: ts.PropertyAssignment[] = [];
  let currentValue = 0;

  for (const member of node.members) {
    const name = member.name;
    const value = member.initializer 
      ? (member.initializer as ts.NumericLiteral).text
      : String(currentValue++);

    if (ts.isIdentifier(name)) {
      properties.push(
        factory.createPropertyAssignment(
          name,
          factory.createNumericLiteral(value)
        )
      );
    }
  }

  // Create: const EnumName = { ... } as const;
  return factory.createVariableStatement(
    [factory.createModifier(ts.SyntaxKind.ConstKeyword)],
    factory.createVariableDeclarationList(
      [
        factory.createVariableDeclaration(
          node.name,
          undefined,
          undefined,
          factory.createAsExpression(
            factory.createObjectLiteralExpression(properties, true),
            factory.createTypeReferenceNode('const')
          )
        )
      ],
      ts.NodeFlags.Const
    )
  );
}
```

### Step 4: Compile with Transformer
```typescript
function compile(
  fileNames: string[],
  transformers: ts.TransformerFactory<ts.SourceFile>[]
): void {
  const program = ts.createProgram(fileNames, {
    target: ts.ScriptTarget.ES2020,
    module: ts.ModuleKind.CommonJS,
  });

  const emitResult = program.emit(
    undefined,
    undefined,
    undefined,
    false,
    { before: transformers }
  );

  // Report diagnostics
  const diagnostics = ts.getPreEmitDiagnostics(program).concat(emitResult.diagnostics);

  diagnostics.forEach(diagnostic => {
    if (diagnostic.file) {
      const { line, character } = ts.getLineAndCharacterOfPosition(
        diagnostic.file,
        diagnostic.start!
      );
      const message = ts.flattenDiagnosticMessageText(diagnostic.messageText, '\n');
      console.log(`${diagnostic.file.fileName} (${line + 1},${character + 1}): ${message}`);
    }
  });
}

// Usage
compile(['./src/index.ts'], [
  createLoggerTransformer(),
  createEnumTransformer(),
]);
```

### Step 5: ttypescript Integration
```json
// tsconfig.json
{
  "compilerOptions": {
    "plugins": [
      { "transform": "./transformers/logger.ts" }
    ]
  }
}
```

```typescript
// transformers/logger.ts
import * as ts from 'typescript';

export default function(program: ts.Program): ts.TransformerFactory<ts.SourceFile> {
  return createLoggerTransformer();
}
```

### Step 6: Practical Example - Auto Memoization
```typescript
// Transform functions with @memoize decorator
function createMemoizeTransformer(): ts.TransformerFactory<ts.SourceFile> {
  return (context) => {
    const factory = context.factory;

    return (sourceFile) => {
      function visit(node: ts.Node): ts.Node {
        if (ts.isFunctionDeclaration(node) && hasMemoizeDecorator(node)) {
          return wrapWithMemoization(node, factory);
        }
        return ts.visitEachChild(node, visit, context);
      }

      return ts.visitNode(sourceFile, visit) as ts.SourceFile;
    };
  };
}

function wrapWithMemoization(
  node: ts.FunctionDeclaration,
  factory: ts.NodeFactory
): ts.VariableStatement {
  const funcName = node.name!.text;

  // Create: const funcName = (() => { const cache = new Map(); return (...args) => { ... } })();
  const cacheDecl = factory.createVariableStatement(
    undefined,
    factory.createVariableDeclarationList([
      factory.createVariableDeclaration(
        'cache',
        undefined,
        undefined,
        factory.createNewExpression(factory.createIdentifier('Map'), undefined, [])
      )
    ], ts.NodeFlags.Const)
  );

  // Implementation that checks cache
  const memoizedBody = factory.createBlock([
    cacheDecl,
    factory.createReturnStatement(
      factory.createArrowFunction(
        undefined,
        undefined,
        node.parameters,
        undefined,
        undefined,
        factory.createBlock([
          // const key = JSON.stringify(args);
          factory.createVariableStatement(undefined, factory.createVariableDeclarationList([
            factory.createVariableDeclaration('key', undefined, undefined,
              factory.createCallExpression(
                factory.createPropertyAccessExpression(
                  factory.createIdentifier('JSON'),
                  'stringify'
                ),
                undefined,
                [factory.createArrayLiteralExpression(
                  node.parameters.map(p => factory.createIdentifier((p.name as ts.Identifier).text))
                )]
              )
            )
          ], ts.NodeFlags.Const)),
          // if (cache.has(key)) return cache.get(key);
          factory.createIfStatement(
            factory.createCallExpression(
              factory.createPropertyAccessExpression(factory.createIdentifier('cache'), 'has'),
              undefined,
              [factory.createIdentifier('key')]
            ),
            factory.createReturnStatement(
              factory.createCallExpression(
                factory.createPropertyAccessExpression(factory.createIdentifier('cache'), 'get'),
                undefined,
                [factory.createIdentifier('key')]
              )
            )
          ),
          // const result = originalFunction();
          // cache.set(key, result);
          // return result;
          ...(node.body?.statements || [])
        ], true)
      )
    )
  ], true);

  return factory.createVariableStatement(
    [factory.createModifier(ts.SyntaxKind.ConstKeyword)],
    factory.createVariableDeclarationList([
      factory.createVariableDeclaration(
        funcName,
        undefined,
        undefined,
        factory.createCallExpression(
          factory.createParenthesizedExpression(
            factory.createArrowFunction(undefined, undefined, [], undefined, undefined, memoizedBody)
          ),
          undefined,
          []
        )
      )
    ], ts.NodeFlags.Const)
  );
}
```

## Key Concepts
- **Compiler API**: `ts.createProgram`, `ts.TransformerFactory`
- **AST nodes**: `ts.isFunctionDeclaration`, `ts.isIdentifier`
- **Factory methods**: `factory.createXxx` for creating nodes
- **Visitor pattern**: `ts.visitEachChild` for traversal
