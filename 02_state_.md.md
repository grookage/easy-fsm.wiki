# Chapter 2 : State

Welcome back to the `easy-fsm` tutorial! In the [previous chapter](01_event_.md), we learned about **Events** – the "happenings" that can trigger changes in our system. Now, let's explore what actually *changes* when an event occurs: the **State**.

### What is a State?

Think about the online order example again. An order isn't just one static thing; it moves through different phases or conditions. It starts as a "Draft", might become "Placed", then "Processing", "Shipped", and finally "Delivered".

Each of these phases – "Draft", "Placed", "Processing", "Shipped", "Delivered" – is a **State**.

A **State** represents a specific condition or status that your system, or a part of your system (like an order), is in at any given moment.

Imagine states as checkpoints on a journey. Your system is always *at* one specific checkpoint at a time. When an [Event](01_event_.md) happens, it might cause the system to move from its current checkpoint (State) to the next one.

In the world of State Machines, the system is always in *exactly one* state at any point in time.

### How `easy-fsm` Represents States

Just like [Events](01_event_.md), `easy-fsm` uses a simple Java interface to represent a State. Any custom state you define for your system needs to implement the `State` interface.

Let's look at the `State` interface code:

```java
package com.grookage.fsm.core.models.entities;

import java.io.Serializable;

public interface State extends Serializable {

  String name();

}
```

Does this look familiar? It's almost identical to the `Event` interface!

The `State` interface simply requires your custom state to provide a unique `name()`. This name is how the State Machine identifies which state the system is currently in, or which state it's trying to move to. Like `Event`, it also implements `Serializable`, which is useful but not critical to understanding the core concept.

### Creating Your Own States

As you might guess by now, the easiest and most common way to define your custom states in Java is using an `enum`. Each enum constant can represent a different state in your system.

Let's look at an example from the `easy-fsm` project tests:

```java
package com.grookage.fsm.core.stubs;

import com.grookage.fsm.core.models.entities.State;

public enum TestState implements State {

  STARTED,

  CREATED,

  IN_PROGRESS,

  COMPLETED,

  FAILED;

  // Just like with Event enums, name() is automatically
  // provided by the enum based on the constant name.
}
```

In this `TestState` enum:

*   `STARTED` is one possible state.
*   `CREATED` is another state.
*   `IN_PROGRESS` is a state.
*   `COMPLETED` is a state.
*   `FAILED` is a state.

Using an enum like this is perfect because it automatically implements the `name()` method required by the `State` interface.

For our order example, you could define states like this:

```java
// Your custom states for the order system
public enum OrderState implements State {
    DRAFT,
    PLACED,
    PROCESSING,
    SHIPPED,
    DELIVERED,
    CANCELLED;

    // name() is automatically provided by the enum
}
```

### States in the Order Fulfillment Use Case

Let's connect States and [Events](01_event_.md) using our order example:

1.  Initially, the order is created. Its **State** is `DRAFT`.
2.  A user clicks "Place Order". This triggers the `ORDER_PLACED` **Event**.
3.  The State Machine receives the `ORDER_PLACED` [Event](01_event_.md) while the order's current **State** is `DRAFT`.
4.  The State Machine knows (because you configure it this way) that when it's in the `DRAFT` **State** and receives the `ORDER_PLACED` [Event](01_event_.md), it should move to the `PLACED` **State**.
5.  The order's **State** is updated from `DRAFT` to `PLACED`.

The system is now in the `PLACED` **State**, waiting for the next [Event](01_event_.md) (like `ITEM_SHIPPED`) to potentially trigger another **State** change.

### How the State Machine Manages State (High Level)

The core job of a [StateMachine](04_statemachine_.md) is to keep track of the system's *current* [State](02_state_.md) and change it based on incoming [Events](01_event_.md) and defined [Transitions](03_transition_.md).

Here's a simplified look at how a [StateMachine](04_statemachine_.md) might use the State concept:

```mermaid
sequenceDiagram
    participant External;
    participant StateMachine;
    participant CurrentState;

    External->>StateMachine: Trigger with Event (e.g., ORDER_PLACED)
    StateMachine->>CurrentState: Get current State (e.g., DRAFT)
    StateMachine->>StateMachine: Look up what to do with Event=ORDER_PLACED from State=DRAFT
    StateMachine-->>StateMachine: Find target State (e.g., PLACED)
    StateMachine->>CurrentState: Update State to target State (e.g., PLACED)
    CurrentState-->>StateMachine: New current State is PLACED
    StateMachine-->>External: Change is complete (or signal result)

    Note over StateMachine: The StateMachine "holds" or "knows"<br/>the current State at all times.
```

The [StateMachine](04_statemachine_.md) essentially acts as a manager for the current State. It knows what state it's currently in, and uses the [Event](01_event_.md) and its configuration ([Transitions](03_transition_.md)) to figure out the *next* state.

### States in `easy-fsm` (Code Snippets)

While the `State` interface itself is simple, it's used internally by `easy-fsm` services to manage the flow. For example, the `StateManagementService` keeps track of the starting state and potential end states for a State Machine configuration.

```java
// Snippet from StateManagementService.java
@Getter
@Setter
@NoArgsConstructor
public class StateManagementService<S extends State> {

  private final Set<S> endStates = Sets.newHashSet();
  private S from; // This holds the starting state for a configuration part

  public void addEndStates(Collection<S> endStates) {
    this.endStates.addAll(endStates);
  }

  public Set<S> allStates() {
    var states = new HashSet<S>();
    states.add(this.from);
    states.addAll(this.endStates);
    return states;
  }
}
```

This snippet shows that classes within `easy-fsm` handle objects that implement the `State` interface (`S extends State`). The `from` variable here might represent a *starting* state in a specific part of the configuration, and `endStates` represents states that, once reached, might signify the process is finished. You pass your custom State enum values (like `OrderState.DRAFT` or `OrderState.DELIVERED`) to methods in `easy-fsm` builder classes, and these internal services use those State objects to build and manage the State Machine's logic.

You won't directly interact with `StateManagementService` often, but this shows how your custom `State` enum values are used by the framework behind the scenes to define the possible stages and flow.

### Conclusion

In this chapter, we explored the concept of **State**. We learned that a State represents a specific condition or status in your system, like "Draft" or "Shipped" for an order. Your custom states must implement the simple `State` interface, and enums are a great way to define them. We saw how a [StateMachine](04_statemachine_.md) manages the current State and prepares to change it when an [Event](01_event_.md) occurs.

Now that we understand **Events** (what happens) and **States** (what the system is like), we need to connect them! The mechanism that defines *how* an [Event](01_event_.md) causes a change from one [State](02_state_.md) to another is called a **Transition**.

In the [next chapter](03_transition_.md), we will dive into **Transitions**.

[Next Chapter: Transition](03_transition_.md)