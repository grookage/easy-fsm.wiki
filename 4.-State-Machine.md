Welcome back! In our journey through the `easy-fsm` library, we've covered the fundamental building blocks: [Events](01_event_.md) (Chapter 1) – the signals that something happened, [States](02_state_.md) (Chapter 2) – the different conditions our system can be in, and [Transitions](03_transition_.md) (Chapter 3) – the rules that define how an [Event](01_event_.md) in a specific [State](02_state_.md) leads to another [State](02_state_.md).

Now, let's put it all together. We need something that takes these building blocks, understands the rules you've defined, keeps track of the current [State](02_state_.md), receives [Events](01_event_.md), and performs the correct [Transitions](03_transition_.md). This central orchestrator is the **StateMachine**.

### What is a StateMachine?

Think of the **StateMachine** as the *engine* of your finite state machine application. It's the core component that manages the entire process.

Its main jobs are:

1.  **Knowing the Current State:** It always keeps track of which [State](02_state_.md) the system is currently in.
2.  **Receiving Events:** It listens for or is given [Events](01_event_.md) that happen in the system.
3.  **Applying Transition Rules:** When an [Event](01_event_.md) arrives, it looks at its current [State](02_state_.md) and the received [Event](01_event_.md) and consults the defined [Transitions](03_transition_.md) (the rules you set up).
4.  **Changing State:** If a matching [Transition](03_transition_.md) rule exists, the StateMachine moves the system from the old [State](02_state_.md) to the new 'to' [State](02_state_.md) defined by the rule.
5.  **Executing Actions:** It can also trigger specific actions or logic before or after a transition happens (we'll cover this in Chapter 6).

Using our online order example: The `StateMachine` would be the system component that holds the order's current status (`DRAFT`, `PLACED`, etc.). When the user clicks "Place Order" (the `ORDER_PLACED` [Event](01_event_.md)), you give this event to the `StateMachine` associated with that order. The `StateMachine` then checks: "Is this order currently `DRAFT`? Is there a rule for `DRAFT` + `ORDER_PLACED`? Yes, move to `PLACED`." And it updates the order's status to `PLACED`.

The `StateMachine` ensures that state changes *only* happen according to the valid [Transitions](03_transition_.md) you have configured. You can't go from `DRAFT` to `SHIPPED` directly, for instance, unless you explicitly define a [Transition](03_transition_.md) for that exact case.

### How `easy-fsm` Represents a StateMachine

In `easy-fsm`, the `StateMachine` concept is represented by the `StateMachine` class itself. This class is generic, meaning it works with the specific [State](02_state_.md) and [Event](01_event_.md) types you define for *your* application.

Let's look at a simplified view of the `StateMachine` class definition:

```java
package com.grookage.fsm.core;

// ... imports ...

// StateMachine is generic for your State (S), Event (E),
// TransitionKey (K, discussed later), and Context (C, next chapter)
public class StateMachine<S extends State, E extends Event, K extends TransitionKey, C extends Context<S, E, K>> {

  private final String name; // A name for this specific state machine
  // Internal components that manage the state and transitions
  private final StateEngine<E, S, K, C> stateEngine;
  private final TransitionProcessorHub<S, E, K, C> transitionProcessorHub;
  private final ErrorAction<E, S, K, C> errorAction;
  private final EventAction<E, S, K, C> eventAction;

  // Constructor sets up the machine (details handled by builder)
  public StateMachine(
      final String name,
      final S startState, // Needs to know the initial state
      final TransitionProcessorHub<S, E, K, C> transitionProcessorHub,
      final ErrorAction<E, S, K, C> errorAction,
      final EventAction<E, S, K, C> eventAction
  ) {
      // ... initialization code ...
      this.name = name.toUpperCase();
      // Initializes stateEngine, transitionProcessorHub, etc.
      this.stateEngine = new StateEngine<>(
          startState, // State engine needs the starting state
          // It also creates/uses internal services like TransitionService
          new TransitionService<>(),
          new StateManagementService<>(),
          new ActionService<>()
      );
      this.transitionProcessorHub = transitionProcessorHub;
      this.errorAction = errorAction; // Actions for errors
      this.eventAction = eventAction; // Default action for any event
  }

  // ... methods for adding transitions, ending states, starting ...

  // The core method to trigger the state machine!
  public void fire(C context) {
      // ... logic to find transition and execute ...
  }

  // A 'graceful' fire that doesn't throw exception if no transition found
  public void fireGrace(C context) {
      // ... logic to find transition and execute gracefully ...
  }

  // ... other internal methods ...
}
```

This snippet shows the `StateMachine` holds references to internal components (`stateEngine`, `transitionProcessorHub`, etc.) that do the heavy lifting. When you create a `StateMachine`, you tell it its name and the `startState` (where it begins its journey). You also provide optional hooks for actions ([TransitionProcessorHub](06_eventaction___transitionprocessor_.md), [ErrorAction](07_erroraction_.md), [EventAction](06_eventaction___transitionprocessor_.md)).

The `fire` and `fireGrace` methods are the main ways you interact with a configured `StateMachine`. You call these methods when an [Event](01_event_.md) occurs, passing in a [Context](05_context_.md) object (more on that in the next chapter) that contains the event and potentially other data.

### Configuring vs. Using the StateMachine

It's important to understand that you first *configure* a `StateMachine` by defining its starting state, ending states, and all its [Transitions](03_transition_.md). You typically do this using the [StateMachineBuilder](08_statemachinebuilder_.md) (Chapter 8).

Once built and `start()`ed, the `StateMachine` is ready to be *used*. Using it means calling its `fire()` or `fireGrace()` method whenever an [Event](01_event_.md) relevant to that machine occurs.

You don't manually change the internal state variable of the `StateMachine`; you *tell* it an [Event](01_event_.md) happened, and it decides if and how its state should change based on its configuration.

### The StateMachine in Action (Order Example)

Let's trace our order example with a `StateMachine` object:

1.  **Setup:** You build and configure an `OrderStateMachine` using the [StateMachineBuilder](08_statemachinebuilder_.md).
    *   You define `OrderState.DRAFT` as the starting state.
    *   You add [Transitions](03_transition_.md) like:
        *   From `DRAFT` on `ORDER_PLACED` to `PLACED`.
        *   From `PLACED` on `ITEM_SHIPPED` to `SHIPPED`.
        *   etc.
    *   You set `OrderState.DELIVERED` and `OrderState.CANCELLED` as potential end states.
    *   The builder creates and `start()`s the `StateMachine`.
2.  **Initial State:** A new order object is created. Conceptually, its state is associated with the `OrderStateMachine`, and its initial state is `DRAFT`.
3.  **User Action:** The user clicks "Place Order". Your application code handles this click.
4.  **Fire Event:** Your code creates an `OrderEvent.ORDER_PLACED` and a [Context](05_context_.md) object (containing the order details and the event). It then calls the `fire` method on the `OrderStateMachine` instance, passing this [Context](05_context_.md).
    ```java
    // Example (conceptual, actual usage is via builder/registry)
    OrderStateMachine orderMachine = ...; // Get the pre-configured machine
    OrderContext orderContext = new OrderContext(orderId, OrderState.DRAFT, OrderEvent.ORDER_PLACED); // Context includes current state
    orderMachine.fire(orderContext); // Tell the machine the event happened
    ```
5.  **StateMachine Logic (Inside `fire`):**
    *   The `StateMachine` receives the call with the context (`FROM=DRAFT`, `EVENT=ORDER_PLACED`).
    *   It uses its internal `StateEngine` and `TransitionService` to look for a rule: "From state `DRAFT` with event `ORDER_PLACED`".
    *   It finds the rule that says the target state is `PLACED`.
    *   It updates the state for this specific order (this state is usually stored in the [Context](05_context_.md) or an external data source, which the StateMachine interacts with via actions or the context itself).
    *   It might execute any actions associated with this specific [Transition](03_transition_.md).
6.  **New State:** The order's state is now `PLACED`.
7.  **Next Event:** Later, the warehouse ships the item. Your code detects this.
8.  **Fire Event:** Your code creates an `OrderEvent.ITEM_SHIPPED` and a new [Context](05_context_.md) (`FROM=PLACED`, `EVENT=ITEM_SHIPPED`). It calls `orderMachine.fire(orderContext)`.
9.  **StateMachine Logic:** Finds the rule `PLACED + ITEM_SHIPPED -> SHIPPED`. Updates the state to `SHIPPED`.
10. **Process Continues:** This repeats until the order reaches an end state like `DELIVERED` or `CANCELLED`.

The `StateMachine` guarantees that this flow happens correctly according to your defined rules. If you tried to `fire` an `ITEM_SHIPPED` event while the order was still `DRAFT`, the `fire` method would likely throw an exception (or do nothing in `fireGrace`) because no `DRAFT` + `ITEM_SHIPPED` rule exists by default.

### How the StateMachine Works Internally (Simplified)

Here's a very simplified view of what happens when you call `fire(context)`:

```mermaid
sequenceDiagram
    participant YourCode;
    participant StateMachine;
    participant InternalStateEngine;
    participant TransitionService;

    YourCode->>StateMachine: Call fire(context)
    Note over YourCode: Context contains current State (e.g., DRAFT) and Event (e.g., ORDER_PLACED)
    StateMachine->>InternalStateEngine: Process Event using Context
    InternalStateEngine->>TransitionService: Look up Transition for (Context.fromState, Context.causedEvent)
    TransitionService-->>InternalStateEngine: Return matching Transition rule (e.g., DRAFT + ORDER_PLACED -> PLACED)
    InternalStateEngine->>InternalStateEngine: Execute pre-transition actions (if any)
    InternalStateEngine->>InternalStateEngine: Update Context's state to target State (e.g., PLACED)
    InternalStateEngine->>InternalStateEngine: Execute post-transition actions (if any)
    InternalStateEngine-->>StateMachine: Transition complete, Context updated
    StateMachine-->>YourCode: fire method finishes (or throws exception on error)
```

The `StateMachine` delegates the core state logic to the `StateEngine`. The `StateEngine` uses the `TransitionService` (which holds all the rules you configured) to find the correct next state based on the current state and event provided in the [Context](05_context_.md). It then updates the state within the [Context](05_context_.md) and handles executing any associated actions.

Let's look at a couple of key methods in `StateMachine.java` (simplified):

```java
// Snippet from StateMachine.java
public class StateMachine<S extends State, E extends Event, K extends TransitionKey, C extends Context<S, E, K>> {

  // ... fields and constructor ...

  // This method is used by the builder to add your defined transition rules
  private void addTransition(final E event, final S from, final S to) {
    // It tells the internal stateEngine to store this transition
    stateEngine.addTransition(from, new Transition<>(event, from, to));
  }

  // One of the public methods to add transitions during configuration
  public StateMachine<S, E, K, C> onTransition(final E event, final S from, final S to) {
    addTransition(event, from, to);
    return this; // Returns itself for chaining calls in the builder
  }

  // The method you call at runtime to trigger the machine
  @SneakyThrows // Handles potential exceptions gracefully (or throws)
  public void fire(C context) {
    // Checks if the machine is ready
    Preconditions.checkNotNull(stateEngine, "StateMachine core can't be null...");

    // Tries to find a valid transition using the context's state and event
    stateEngine
        .getTransition(context.getFrom(), context.getCausedEvent())
        .ifPresentOrElse(transition -> stateEngine.fire(context.getCausedEvent(), context),
            () -> {
              // If no transition is found, it throws an exception in 'fire'
              throw new IllegalArgumentException(
                  "Can't find a transition from " + context.getFrom() + " with event "
                      + context.getCausedEvent()); // Corrected log message
            });
  }

  // The 'graceful' version - does nothing if no transition is found
  @SneakyThrows
  public void fireGrace(C context) {
    Preconditions.checkNotNull(stateEngine, "StateMachine core can't be null...");
    stateEngine
        .getTransition(context.getFrom(), context.getCausedEvent())
        .ifPresent(transition -> stateEngine.fire(context.getCausedEvent(), context));
  }

  // ... other methods ...
}
```

This code shows how the `StateMachine` uses its `stateEngine` to add the transition rules defined during configuration (`addTransition`). The crucial `fire` and `fireGrace` methods delegate the lookup to `stateEngine.getTransition` and, if successful, delegate the actual state change and action execution to `stateEngine.fire`.

### Conclusion

In this chapter, we met the **StateMachine** – the central component in `easy-fsm` that brings [States](02_state_.md), [Events](01_event_.md), and [Transitions](03_transition_.md) together. We learned that it's responsible for managing the current state and orchestrating changes based on incoming events and predefined transition rules. You configure it using a builder and interact with it at runtime primarily through the `fire()` or `fireGrace()` methods.

We saw that the `fire` methods take a `context` object. What exactly is this context, and why is it needed?

In the [next chapter](05_context_.md), we will explore the concept of the **Context**.

[Next Chapter: Context](05_context_.md)