# 🐍 Project 5: Distributed Task Queue

## Overview
Build a distributed task queue similar to Celery with Redis as message broker, supporting task routing, retries, and result backends.

## Learning Objectives
- Implement producer-consumer pattern
- Work with Redis for message passing
- Handle distributed state
- Build retry logic with backoff
- Design task routing strategies

## Requirements

### Functional
1. Define tasks via decorators
2. Async task execution with workers
3. Task priority and routing
4. Retry with exponential backoff
5. Result storage and retrieval
6. Task scheduling (delay, ETA)
7. Worker pools and concurrency

### Technical
- Redis for broker and results
- Multiple worker processes
- Task serialization (JSON/pickle)
- Dead letter queue for failures

## Project Structure
```
task_queue/
├── app.py           # Application factory
├── task.py          # Task decorator and class
├── worker.py        # Worker process
├── broker.py        # Redis broker
├── result.py        # Result backend
├── scheduler.py     # Scheduled tasks
└── cli.py           # Worker CLI
```

## Implementation Guide

### Step 1: Task Definition
```python
import json
import uuid
from functools import wraps

class Task:
    def __init__(self, func, name=None, queue='default', retries=3):
        self.func = func
        self.name = name or func.__name__
        self.queue = queue
        self.max_retries = retries
    
    def delay(self, *args, **kwargs):
        """Queue task for async execution."""
        task_id = str(uuid.uuid4())
        message = {
            'id': task_id,
            'task': self.name,
            'args': args,
            'kwargs': kwargs,
            'retries': 0,
        }
        broker.publish(self.queue, json.dumps(message))
        return AsyncResult(task_id)
    
    def __call__(self, *args, **kwargs):
        return self.func(*args, **kwargs)

def task(name=None, queue='default', retries=3):
    def decorator(func):
        t = Task(func, name, queue, retries)
        TaskRegistry.register(t)
        return t
    return decorator
```

### Step 2: Redis Broker
```python
import redis

class RedisBroker:
    def __init__(self, url='redis://localhost:6379'):
        self.client = redis.from_url(url)
    
    def publish(self, queue, message):
        self.client.lpush(f'queue:{queue}', message)
    
    def consume(self, queues, timeout=0):
        queue_keys = [f'queue:{q}' for q in queues]
        result = self.client.brpop(queue_keys, timeout=timeout)
        if result:
            return json.loads(result[1])
        return None
    
    def ack(self, message_id):
        # Remove from processing set
        self.client.srem('processing', message_id)
```

### Step 3: Worker
```python
import multiprocessing
import signal

class Worker:
    def __init__(self, queues=['default'], concurrency=4):
        self.queues = queues
        self.concurrency = concurrency
        self.running = True
    
    def start(self):
        processes = []
        for _ in range(self.concurrency):
            p = multiprocessing.Process(target=self._run)
            p.start()
            processes.append(p)
        
        for p in processes:
            p.join()
    
    def _run(self):
        signal.signal(signal.SIGTERM, self._shutdown)
        
        while self.running:
            message = broker.consume(self.queues, timeout=5)
            if message:
                self._execute(message)
    
    def _execute(self, message):
        task = TaskRegistry.get(message['task'])
        try:
            result = task.func(*message['args'], **message['kwargs'])
            result_backend.set(message['id'], {'status': 'SUCCESS', 'result': result})
        except Exception as e:
            if message['retries'] < task.max_retries:
                message['retries'] += 1
                broker.publish(task.queue, json.dumps(message))
            else:
                result_backend.set(message['id'], {'status': 'FAILURE', 'error': str(e)})
```

### Step 4: Result Backend
```python
class RedisResultBackend:
    def __init__(self, url='redis://localhost:6379', ttl=3600):
        self.client = redis.from_url(url)
        self.ttl = ttl
    
    def set(self, task_id, result):
        self.client.setex(f'result:{task_id}', self.ttl, json.dumps(result))
    
    def get(self, task_id):
        result = self.client.get(f'result:{task_id}')
        return json.loads(result) if result else None

class AsyncResult:
    def __init__(self, task_id):
        self.task_id = task_id
    
    def get(self, timeout=None):
        # Poll for result
        result = result_backend.get(self.task_id)
        if result and result['status'] == 'SUCCESS':
            return result['result']
        raise Exception(result.get('error', 'Task failed'))
    
    @property
    def status(self):
        result = result_backend.get(self.task_id)
        return result['status'] if result else 'PENDING'
```

## Example Usage
```python
from task_queue import task, Worker

@task(queue='emails', retries=5)
def send_email(to, subject, body):
    # Send email logic
    return f"Sent to {to}"

# Queue task
result = send_email.delay("user@example.com", "Hello", "Body")
print(result.status)  # PENDING

# Start worker
worker = Worker(queues=['emails'], concurrency=2)
worker.start()
```

## Extensions
1. Task chaining and groups
2. Rate limiting per queue
3. Task monitoring dashboard
4. Periodic task scheduler (cron)
5. Task priorities
