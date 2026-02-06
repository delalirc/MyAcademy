# 🦀 Project 16: Async Runtime

## Overview
Build a minimal async runtime with futures and wakers.

## Learning Objectives
- Future trait implementation
- Wakers and Context
- Task scheduling
- Executor pattern

## Implementation

```rust
use std::{
    collections::VecDeque,
    future::Future,
    pin::Pin,
    sync::{Arc, Mutex},
    task::{Context, Poll, RawWaker, RawWakerVTable, Waker},
    thread,
    time::{Duration, Instant},
};

// Simple task wrapper
struct Task {
    future: Pin<Box<dyn Future<Output = ()> + Send>>,
}

// Minimal executor
struct Executor {
    tasks: VecDeque<Task>,
}

impl Executor {
    fn new() -> Self {
        Self { tasks: VecDeque::new() }
    }

    fn spawn<F>(&mut self, future: F)
    where
        F: Future<Output = ()> + Send + 'static,
    {
        self.tasks.push_back(Task {
            future: Box::pin(future),
        });
    }

    fn run(&mut self) {
        while let Some(mut task) = self.tasks.pop_front() {
            let waker = dummy_waker();
            let mut cx = Context::from_waker(&waker);

            match task.future.as_mut().poll(&mut cx) {
                Poll::Ready(()) => {
                    // Task completed
                }
                Poll::Pending => {
                    // Re-queue the task
                    self.tasks.push_back(task);
                }
            }
        }
    }
}

// Dummy waker that does nothing
fn dummy_waker() -> Waker {
    fn clone(_: *const ()) -> RawWaker {
        RawWaker::new(std::ptr::null(), &VTABLE)
    }
    fn wake(_: *const ()) {}
    fn wake_by_ref(_: *const ()) {}
    fn drop(_: *const ()) {}

    static VTABLE: RawWakerVTable = RawWakerVTable::new(clone, wake, wake_by_ref, drop);

    unsafe { Waker::from_raw(RawWaker::new(std::ptr::null(), &VTABLE)) }
}

// Timer future
struct Timer {
    when: Instant,
}

impl Timer {
    fn new(duration: Duration) -> Self {
        Self {
            when: Instant::now() + duration,
        }
    }
}

impl Future for Timer {
    type Output = ();

    fn poll(self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<Self::Output> {
        if Instant::now() >= self.when {
            Poll::Ready(())
        } else {
            Poll::Pending
        }
    }
}

// Yield future - yields control back to executor once
struct Yield {
    yielded: bool,
}

impl Yield {
    fn new() -> Self {
        Self { yielded: false }
    }
}

impl Future for Yield {
    type Output = ();

    fn poll(mut self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<Self::Output> {
        if self.yielded {
            Poll::Ready(())
        } else {
            self.yielded = true;
            Poll::Pending
        }
    }
}

// Join combinator
struct Join<F1, F2> {
    f1: Option<F1>,
    f2: Option<F2>,
    r1: Option<F1::Output>,
    r2: Option<F2::Output>,
}

impl<F1, F2> Join<F1, F2>
where
    F1: Future,
    F2: Future,
{
    fn new(f1: F1, f2: F2) -> Self {
        Self {
            f1: Some(f1),
            f2: Some(f2),
            r1: None,
            r2: None,
        }
    }
}

impl<F1, F2> Future for Join<F1, F2>
where
    F1: Future + Unpin,
    F2: Future + Unpin,
{
    type Output = (F1::Output, F2::Output);

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        if self.r1.is_none() {
            if let Some(ref mut f1) = self.f1 {
                if let Poll::Ready(r) = Pin::new(f1).poll(cx) {
                    self.r1 = Some(r);
                    self.f1 = None;
                }
            }
        }

        if self.r2.is_none() {
            if let Some(ref mut f2) = self.f2 {
                if let Poll::Ready(r) = Pin::new(f2).poll(cx) {
                    self.r2 = Some(r);
                    self.f2 = None;
                }
            }
        }

        if self.r1.is_some() && self.r2.is_some() {
            Poll::Ready((self.r1.take().unwrap(), self.r2.take().unwrap()))
        } else {
            Poll::Pending
        }
    }
}

async fn task1() {
    println!("Task 1: Starting");
    Timer::new(Duration::from_millis(100)).await;
    println!("Task 1: Done");
}

async fn task2() {
    println!("Task 2: Starting");
    Yield::new().await;
    println!("Task 2: Yielded and resumed");
    Yield::new().await;
    println!("Task 2: Done");
}

fn main() {
    let mut executor = Executor::new();
    
    executor.spawn(task1());
    executor.spawn(task2());
    
    println!("Running executor...");
    executor.run();
    println!("All tasks completed!");
}
```

## Key Concepts
- **Future trait**: `poll()` returns `Poll::Ready` or `Poll::Pending`
- **Waker**: Notify executor when task is ready
- **Pin**: Prevent future from moving in memory
- **Combinators**: Join, Select, etc.
