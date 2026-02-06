# 🦀 Project 17: Compiler Backend

## Overview
Build an LLVM-based compiler backend for a simple language.

## Learning Objectives
- LLVM IR generation
- Inkwell/llvm-sys bindings
- Code optimization
- Target code generation

## Setup
```bash
cargo add inkwell --features llvm17-0
```

## Implementation

```rust
use inkwell::{
    builder::Builder,
    context::Context,
    module::Module,
    types::BasicTypeEnum,
    values::{BasicValueEnum, FunctionValue, PointerValue},
    IntPredicate, OptimizationLevel,
};
use std::collections::HashMap;

// Simple AST
#[derive(Debug, Clone)]
enum Expr {
    Number(i64),
    Variable(String),
    Binary(Box<Expr>, BinOp, Box<Expr>),
    Call(String, Vec<Expr>),
    If(Box<Expr>, Box<Expr>, Box<Expr>),
}

#[derive(Debug, Clone)]
enum BinOp {
    Add, Sub, Mul, Div, Lt, Gt, Eq,
}

#[derive(Debug)]
struct Function {
    name: String,
    params: Vec<String>,
    body: Expr,
}

struct Compiler<'ctx> {
    context: &'ctx Context,
    module: Module<'ctx>,
    builder: Builder<'ctx>,
    variables: HashMap<String, PointerValue<'ctx>>,
}

impl<'ctx> Compiler<'ctx> {
    fn new(context: &'ctx Context, module_name: &str) -> Self {
        let module = context.create_module(module_name);
        let builder = context.create_builder();
        
        Self {
            context,
            module,
            builder,
            variables: HashMap::new(),
        }
    }

    fn compile_function(&mut self, func: &Function) -> FunctionValue<'ctx> {
        let i64_type = self.context.i64_type();
        
        // Create function type
        let param_types: Vec<BasicTypeEnum> = func.params.iter()
            .map(|_| i64_type.into())
            .collect();
        let fn_type = i64_type.fn_type(&param_types, false);
        
        // Create function
        let function = self.module.add_function(&func.name, fn_type, None);
        let entry = self.context.append_basic_block(function, "entry");
        self.builder.position_at_end(entry);
        
        // Create allocas for parameters
        self.variables.clear();
        for (i, param_name) in func.params.iter().enumerate() {
            let alloca = self.builder.build_alloca(i64_type, param_name).unwrap();
            let param = function.get_nth_param(i as u32).unwrap();
            self.builder.build_store(alloca, param).unwrap();
            self.variables.insert(param_name.clone(), alloca);
        }
        
        // Compile body
        let result = self.compile_expr(&func.body, function);
        self.builder.build_return(Some(&result)).unwrap();
        
        function
    }

    fn compile_expr(&mut self, expr: &Expr, function: FunctionValue<'ctx>) -> BasicValueEnum<'ctx> {
        match expr {
            Expr::Number(n) => {
                self.context.i64_type().const_int(*n as u64, false).into()
            }
            
            Expr::Variable(name) => {
                let ptr = self.variables.get(name).expect("Unknown variable");
                self.builder.build_load(self.context.i64_type(), *ptr, name).unwrap()
            }
            
            Expr::Binary(left, op, right) => {
                let l = self.compile_expr(left, function).into_int_value();
                let r = self.compile_expr(right, function).into_int_value();
                
                let result = match op {
                    BinOp::Add => self.builder.build_int_add(l, r, "add"),
                    BinOp::Sub => self.builder.build_int_sub(l, r, "sub"),
                    BinOp::Mul => self.builder.build_int_mul(l, r, "mul"),
                    BinOp::Div => self.builder.build_int_signed_div(l, r, "div"),
                    BinOp::Lt => {
                        let cmp = self.builder.build_int_compare(IntPredicate::SLT, l, r, "lt").unwrap();
                        return self.builder.build_int_z_extend(cmp, self.context.i64_type(), "ext").unwrap().into();
                    }
                    BinOp::Gt => {
                        let cmp = self.builder.build_int_compare(IntPredicate::SGT, l, r, "gt").unwrap();
                        return self.builder.build_int_z_extend(cmp, self.context.i64_type(), "ext").unwrap().into();
                    }
                    BinOp::Eq => {
                        let cmp = self.builder.build_int_compare(IntPredicate::EQ, l, r, "eq").unwrap();
                        return self.builder.build_int_z_extend(cmp, self.context.i64_type(), "ext").unwrap().into();
                    }
                }.unwrap();
                
                result.into()
            }
            
            Expr::Call(name, args) => {
                let callee = self.module.get_function(name).expect("Unknown function");
                let compiled_args: Vec<BasicValueEnum> = args.iter()
                    .map(|a| self.compile_expr(a, function))
                    .collect();
                
                let call = self.builder.build_call(callee, &compiled_args, "call").unwrap();
                call.try_as_basic_value().left().unwrap()
            }
            
            Expr::If(cond, then_expr, else_expr) => {
                let cond_val = self.compile_expr(cond, function).into_int_value();
                let zero = self.context.i64_type().const_zero();
                let cond_bool = self.builder.build_int_compare(IntPredicate::NE, cond_val, zero, "ifcond").unwrap();
                
                let then_bb = self.context.append_basic_block(function, "then");
                let else_bb = self.context.append_basic_block(function, "else");
                let merge_bb = self.context.append_basic_block(function, "merge");
                
                self.builder.build_conditional_branch(cond_bool, then_bb, else_bb).unwrap();
                
                // Then block
                self.builder.position_at_end(then_bb);
                let then_val = self.compile_expr(then_expr, function);
                self.builder.build_unconditional_branch(merge_bb).unwrap();
                let then_bb = self.builder.get_insert_block().unwrap();
                
                // Else block
                self.builder.position_at_end(else_bb);
                let else_val = self.compile_expr(else_expr, function);
                self.builder.build_unconditional_branch(merge_bb).unwrap();
                let else_bb = self.builder.get_insert_block().unwrap();
                
                // Merge block with phi
                self.builder.position_at_end(merge_bb);
                let phi = self.builder.build_phi(self.context.i64_type(), "ifresult").unwrap();
                phi.add_incoming(&[(&then_val, then_bb), (&else_val, else_bb)]);
                
                phi.as_basic_value()
            }
        }
    }

    fn print_ir(&self) {
        println!("{}", self.module.print_to_string().to_string());
    }
}

fn main() {
    let context = Context::create();
    let mut compiler = Compiler::new(&context, "main");
    
    // Compile: func add(a, b) { a + b }
    let add_func = Function {
        name: "add".to_string(),
        params: vec!["a".to_string(), "b".to_string()],
        body: Expr::Binary(
            Box::new(Expr::Variable("a".to_string())),
            BinOp::Add,
            Box::new(Expr::Variable("b".to_string())),
        ),
    };
    
    compiler.compile_function(&add_func);
    
    // Compile: func factorial(n) { if n < 2 then 1 else n * factorial(n - 1) }
    let factorial_func = Function {
        name: "factorial".to_string(),
        params: vec!["n".to_string()],
        body: Expr::If(
            Box::new(Expr::Binary(
                Box::new(Expr::Variable("n".to_string())),
                BinOp::Lt,
                Box::new(Expr::Number(2)),
            )),
            Box::new(Expr::Number(1)),
            Box::new(Expr::Binary(
                Box::new(Expr::Variable("n".to_string())),
                BinOp::Mul,
                Box::new(Expr::Call(
                    "factorial".to_string(),
                    vec![Expr::Binary(
                        Box::new(Expr::Variable("n".to_string())),
                        BinOp::Sub,
                        Box::new(Expr::Number(1)),
                    )],
                )),
            )),
        ),
    };
    
    compiler.compile_function(&factorial_func);
    compiler.print_ir();
}
```

## Key Concepts
- **LLVM IR**: Intermediate representation
- **SSA form**: Static single assignment
- **Phi nodes**: Merge values from branches
- **Inkwell**: Safe LLVM bindings for Rust
