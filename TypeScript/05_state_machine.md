# 📘 Project 5: State Machine

## Overview
Build a type-safe finite state machine using discriminated unions and exhaustive checks.

## Learning Objectives
- Discriminated unions
- Exhaustive type checking
- never type for exhaustiveness
- Generic state machines

## Requirements
1. Define states and transitions
2. Type-safe event handling
3. Compile-time transition validation
4. State change listeners

## Implementation

### Step 1: Types with Discriminated Unions
```typescript
// Traffic light example
type TrafficLightState = 
  | { state: 'green'; duration: number }
  | { state: 'yellow'; duration: number }
  | { state: 'red'; duration: number };

type TrafficLightEvent = 
  | { type: 'TIMER' }
  | { type: 'EMERGENCY_STOP' }
  | { type: 'EMERGENCY_CLEAR' };

// Transition map type
type TransitionMap<S extends string, E extends string> = {
  [state in S]: {
    [event in E]?: S;
  };
};
```

### Step 2: Generic State Machine
```typescript
type StateListener<S> = (newState: S, prevState: S) => void;

class StateMachine<
  TState extends { state: string },
  TEvent extends { type: string }
> {
  private currentState: TState;
  private listeners: StateListener<TState>[] = [];
  private transitions: Map<string, Map<string, (state: TState, event: TEvent) => TState>>;

  constructor(
    initialState: TState,
    transitions: Array<{
      from: TState['state'];
      event: TEvent['type'];
      to: TState['state'];
      action?: (state: TState, event: TEvent) => Partial<TState>;
    }>
  ) {
    this.currentState = initialState;
    this.transitions = new Map();

    for (const t of transitions) {
      if (!this.transitions.has(t.from)) {
        this.transitions.set(t.from, new Map());
      }
      this.transitions.get(t.from)!.set(t.event, (state, event) => ({
        ...state,
        state: t.to,
        ...(t.action?.(state, event) ?? {}),
      } as TState));
    }
  }

  getState(): TState {
    return this.currentState;
  }

  send(event: TEvent): TState {
    const stateTransitions = this.transitions.get(this.currentState.state);
    const transition = stateTransitions?.get(event.type);

    if (!transition) {
      console.warn(`No transition for ${event.type} in state ${this.currentState.state}`);
      return this.currentState;
    }

    const prevState = this.currentState;
    this.currentState = transition(this.currentState, event);
    
    this.listeners.forEach(listener => listener(this.currentState, prevState));
    
    return this.currentState;
  }

  subscribe(listener: StateListener<TState>): () => void {
    this.listeners.push(listener);
    return () => {
      this.listeners = this.listeners.filter(l => l !== listener);
    };
  }

  // Exhaustive check helper
  can(eventType: TEvent['type']): boolean {
    return this.transitions.get(this.currentState.state)?.has(eventType) ?? false;
  }
}
```

### Step 3: Traffic Light Implementation
```typescript
const trafficLight = new StateMachine<TrafficLightState, TrafficLightEvent>(
  { state: 'red', duration: 30 },
  [
    { from: 'red', event: 'TIMER', to: 'green', action: () => ({ duration: 45 }) },
    { from: 'green', event: 'TIMER', to: 'yellow', action: () => ({ duration: 5 }) },
    { from: 'yellow', event: 'TIMER', to: 'red', action: () => ({ duration: 30 }) },
    { from: 'green', event: 'EMERGENCY_STOP', to: 'red', action: () => ({ duration: 0 }) },
    { from: 'yellow', event: 'EMERGENCY_STOP', to: 'red', action: () => ({ duration: 0 }) },
    { from: 'red', event: 'EMERGENCY_CLEAR', to: 'green', action: () => ({ duration: 45 }) },
  ]
);

// Subscribe to changes
trafficLight.subscribe((newState, prevState) => {
  console.log(`${prevState.state} -> ${newState.state}`);
});

// Type-safe transitions
trafficLight.send({ type: 'TIMER' }); // green
trafficLight.send({ type: 'TIMER' }); // yellow
trafficLight.send({ type: 'TIMER' }); // red
```

### Step 4: Exhaustive Check Pattern
```typescript
function assertNever(x: never): never {
  throw new Error(`Unexpected value: ${x}`);
}

function getStateColor(state: TrafficLightState): string {
  switch (state.state) {
    case 'green': return '#00FF00';
    case 'yellow': return '#FFFF00';
    case 'red': return '#FF0000';
    default:
      // TypeScript error if we miss a case
      return assertNever(state);
  }
}
```

### Step 5: Order State Machine Example
```typescript
type OrderState =
  | { state: 'pending' }
  | { state: 'paid'; paidAt: Date }
  | { state: 'shipped'; trackingNumber: string }
  | { state: 'delivered'; deliveredAt: Date }
  | { state: 'cancelled'; reason: string };

type OrderEvent =
  | { type: 'PAY' }
  | { type: 'SHIP'; trackingNumber: string }
  | { type: 'DELIVER' }
  | { type: 'CANCEL'; reason: string };

const orderMachine = new StateMachine<OrderState, OrderEvent>(
  { state: 'pending' },
  [
    { from: 'pending', event: 'PAY', to: 'paid', action: () => ({ paidAt: new Date() }) },
    { from: 'paid', event: 'SHIP', to: 'shipped', action: (_, e) => ({ trackingNumber: (e as any).trackingNumber }) },
    { from: 'shipped', event: 'DELIVER', to: 'delivered', action: () => ({ deliveredAt: new Date() }) },
    { from: 'pending', event: 'CANCEL', to: 'cancelled', action: (_, e) => ({ reason: (e as any).reason }) },
    { from: 'paid', event: 'CANCEL', to: 'cancelled', action: (_, e) => ({ reason: (e as any).reason }) },
  ]
);
```

## Key Concepts
- **Discriminated unions**: `{ state: 'green' } | { state: 'red' }`
- **Exhaustive checks**: `assertNever` catches missing cases
- **Type narrowing**: Switch statements narrow union types
- **never type**: Represents impossible states
