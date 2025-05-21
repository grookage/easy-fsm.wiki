Welcome back to the `easy-fsm` tutorial! In the [previous chapter](05_context_.md), we learned about the [Context](05_context_.md) object – the "briefcase" that carries all the essential data (like the 'from' state, the 'caused' event, and custom application data) needed during a state transition.

But what happens *during* that transition? The StateMachine doesn't just magically change the state. Often, you need to perform actual business logic or side effects. For our order system, when an order transitions from `PLACED` to `SHIPPED`, you don't just update the state; you also need to:

*   Generate a shipping label.
*   Send a shipping confirmation email to the customer.
*   Deduct items from inventory.
*   Maybe update accounting records.

These pieces of code that *do* things based on a state change or event are collectively referred to as **Actions** in State Machines. In `easy-fsm`, these actions are primarily handled by two related concepts: `EventAction` and `TransitionProcessor`.

Think of `EventAction` and `TransitionProcessor` as the **workers** who open the [Context](05_context_.md) briefcase at specific points during the journey and perform tasks using the information inside.

### What are EventAction and TransitionProcessor?

These are interfaces you implement to define the custom logic that should run during different phases of a state transition or when specific events occur.

*   **`EventAction`:** This is a more general-purpose interface for actions that might run at various "event types" or moments during the State Machine's life cycle. This could be:
    *   *Before* any transition happens.
    *   *After* any transition happens.
    *   *Before* entering a specific state.
    *   *After* exiting a specific state.
    *   When a specific state transition occurs (`from` + `event` -> `to`).
    *   When an error occurs (we'll cover this in the next chapter with [ErrorAction](07_erroraction_.md), which is a specialized `EventAction`).

    `EventAction` is good for side effects like logging, sending notifications, or auditing, which might apply broadly or at specific lifecycle points. It has a single method `call()` that receives the [Context](05_context_.md).

*   **`TransitionProcessor`:** This interface is specifically designed for executing the *core business logic* associated with a particular state transition. When you move from State A to State B on Event X, the `TransitionProcessor` for that *specific* transition is typically where you'd put the code that makes the necessary updates to your main data entity (like updating the order status in the database, finalizing payment details, etc.).

    `TransitionProcessor` has two methods: `keys()` and `process()`.
    *   `keys()`: This method returns a set of [TransitionKey](05_context_.md)s that this processor should be associated with. This links the processor to one or more specific transitions defined by their keys (remember `context.getTransitionKey()` from the last chapter?).
    *   `process()`: This method receives the [Context](05_context_.md) and contains the actual business logic for the transition(s) it's associated with.

In short:
*   `EventAction`: General hooks, runs based on `EventType` (like BEFORE_ANY_TRANSITION, AFTER_STATE_TRANSITION, etc.). Runs `call(context)`.
*   `TransitionProcessor`: Specific logic for one or more transitions, runs based on [TransitionKey](05_context_.md). Runs `process(context)`.

### Why Two Interfaces?

Having both allows for flexibility:
*   Use `EventAction` for generic tasks (e.g., log *every* transition start/end) or tasks tied to states (e.g., a cleanup action *after* leaving the `PROCESSING` state, regardless of the *next* state).
*   Use `TransitionProcessor` for specific, critical business logic directly tied to *completing* a defined step in the flow (e.g., only finalize payment *after* the `DRAFT` -> `PLACED` transition).

The `TransitionProcessor` concept also encourages you to group related business logic together in a single class for specific transition types defined by the [TransitionKey](05_context_.md).

### How `easy-fsm` Represents EventAction and TransitionProcessor

Let's look at the interfaces (simplified):

```java
// Simplified: EventAction interface
public interface EventAction<E extends Event, S extends State, K extends TransitionKey, C extends Context<S, E, K>> {
  void call(C context); // Just one method that takes the context
}

// Simplified: TransitionProcessor interface
public interface TransitionProcessor<S extends State, E extends Event, K extends TransitionKey, C extends Context<S, E, K>> {
  Set<K> keys(); // Which transition keys does this processor handle?
  void process(C context); // The core logic
}

// Note: Both extend a base 'Action' marker interface, but you rarely interact with 'Action' directly.
```

Both interfaces are generic, working with your specific [State](02_state_.md), [Event](01_event_.md), [TransitionKey](05_context_.md), and [Context](05_context_.md) types.

### Creating Your Own Actions and Processors

To use `EventAction` or `TransitionProcessor`, you create Java classes that implement these interfaces and contain your business logic in the `call` or `process` method.

Let's use our `OrderContext`, `OrderState`, `OrderEvent`, and `OrderTransitionKey` examples from the previous chapter.

First, a simple `EventAction` for logging:

```java
package com.yourcompany.yourapp.fsm.actions; // Your package

import com.grookage.fsm.core.models.executors.EventAction;
import com.yourcompany.yourapp.fsm.OrderState;
import com.yourcompany.yourapp.fsm.OrderEvent;
import com.yourcompany.yourapp.fsm.OrderTransitionKey;
import com.yourcompany.yourapp.fsm.OrderContext;

// This action will log details about any transition it's attached to
public class LogTransitionAction implements EventAction<OrderEvent, OrderState, OrderTransitionKey, OrderContext> {

    @Override
    public void call(OrderContext context) {
        // Access data from the context briefcase
        String orderId = context.getOrderId();
        OrderState fromState = context.getFrom();
        OrderState toState = context.getTo(); // 'to' is set by StateMachine *before* actions run
        OrderEvent event = context.getCausedEvent();

        System.out.println(
            "Order " + orderId + ": Transition from " + fromState +
            " to " + toState + " caused by event " + event
        );

        // You could also access custom data:
        context.getPaymentMethod().ifPresent(method -> System.out.println("  Payment Method used: " + method));
    }
}
```

This `LogTransitionAction` is simple. It just implements `EventAction` and logs information it finds in the passed `OrderContext`. You could configure this `EventAction` to run *after any* transition, or *before* a specific state, etc.

Next, a `TransitionProcessor` for the `ORDER_PLACED` transition:

```java
package com.yourcompany.yourapp.fsm.processors; // Your package

import com.grookage.fsm.core.models.executors.TransitionProcessor;
import com.yourcompany.yourapp.fsm.OrderState;
import com.yourcompany.yourapp.fsm.OrderEvent;
import com.yourcompany.yourapp.fsm.OrderTransitionKey; // Remember this from Context chapter
import com.yourcompany.yourapp.fsm.OrderContext;

import java.util.Set;

// This processor handles the core logic when an order is placed
public class PlaceOrderProcessor implements TransitionProcessor<OrderState, OrderEvent, OrderTransitionKey, OrderContext> {

    @Override
    public Set<OrderTransitionKey> keys() {
        // This processor should run for transitions identified by the PLACED key
        return Set.of(OrderTransitionKey.PLACED);
    }

    @Override
    public void process(OrderContext context) {
        // This code runs during the transition TO a state that maps to OrderTransitionKey.PLACED
        String orderId = context.getOrderId();
        OrderState fromState = context.getFrom(); // Should be DRAFT
        OrderState toState = context.getTo();     // Should be PLACED

        System.out.println("Processing core logic for placing order " + orderId);
        System.out.println("Transition: " + fromState + " -> " + toState);

        // *** IMPORTANT BUSINESS LOGIC GOES HERE ***
        // Example (conceptual):
        // 1. Update the order record in the database (change status to PLACED)
        //    yourOrderService.updateOrderStatus(orderId, OrderState.PLACED);
        // 2. Integrate with payment gateway using context.getPaymentMethod() and context.getContext("paymentAmount", ...)
        //    paymentService.charge(orderId, context.getPaymentMethod().orElse(""), context.<Double>getContext("paymentAmount", ...).orElse(0.0));
        // 3. Log detailed audit trail
        //    auditService.log(orderId, "Order placed", context);
        // ******************************************

        System.out.println("Finished core logic for placing order " + orderId);
    }
}
```

This `PlaceOrderProcessor` is specifically linked to the `OrderTransitionKey.PLACED`. When the [StateMachine](04_statemachine_.md) determines the transition ends in a state associated with `OrderTransitionKey.PLACED` (like `DRAFT` -> `PLACED` -> `PLACED`), it will call this processor's `process()` method, passing the `OrderContext`. This is where you put the business logic that needs to happen *as part of* completing that specific step in the flow.

### How Actions/Processors are Used (Configuration)

You define which actions/processors run for which transitions or lifecycle events when you configure the [StateMachine](04_statemachine_.md) using the [StateMachineBuilder](08_statemachinebuilder_.md) (Chapter 8).

While we'll cover the builder in detail later, conceptually, you'd do something like this:

```java
// Conceptual Configuration (using builder methods from Chapter 8)

StateMachine<OrderState, OrderEvent, OrderTransitionKey, OrderContext> orderMachine =
    StateMachineBuilder.builder()
        // ... other builder steps (start state, end states, transitions) ...

        // Register the PlaceOrderProcessor
        .withTransitionProcessor(new PlaceOrderProcessor()) // The builder reads its keys() method

        // Register the LogTransitionAction for all AFTER_ANY_TRANSITION events
        .withEventAction(EventType.AFTER_ANY_TRANSITION, new LogTransitionAction())

        // You could also add actions for specific states or transitions
        // .withEventAction(EventType.BEFORE_STATE_TRANSITION, OrderState.SHIPPED, new PrepareShipmentAction())
        // .withEventAction(EventType.STATE_TRANSITION, OrderEvent.DELIVERY_SUCCESS, OrderState.SHIPPED, new FinalizeDeliveryAction())

        .build(); // Build and start the machine
```

The builder takes your instances of `EventAction` and `TransitionProcessor` and wires them up internally so the [StateMachine](04_statemachine_.md) knows when to call them.

### How Actions/Processors Work Internally

Let's revisit the StateMachine `fire()` process sequence diagram from the [Context chapter](05_context_.md), adding the points where actions/processors run:

```mermaid
sequenceDiagram
    participant YourCode;
    participant StateMachine;
    participant InternalStateEngine;
    participant TransitionService;
    participant ActionService;
    participant TransitionProcessorHub;
    participant YourActionsProcessors;

    YourCode->>StateMachine: Call fire(context)<br/>(context has from, event, data...)
    StateMachine->>InternalStateEngine: Process Event with context
    InternalStateEngine->>TransitionService: Look up Transition for (context.from, context.causedEvent)
    TransitionService-->>InternalStateEngine: Return matching Transition rule (from + event -> to)
    InternalStateEngine->>InternalStateEngine: Set context.setTo(targetState)
    Note over InternalStateEngine: Transition found,<br/>context updated with 'to' state

    InternalStateEngine->>ActionService: Handle BEFORE_ANY_TRANSITION (call handleTakeOff with context)
    ActionService->>YourActionsProcessors: Call configured EventAction.call(context) (e.g., LogTransitionAction)
    YourActionsProcessors-->>ActionService: Action complete
    ActionService-->>InternalStateEngine:

    InternalStateEngine->>ActionService: Handle BEFORE_STATE_TRANSITION (call handleTakeOff with context) - for 'from' state
    ActionService->>YourActionsProcessors: Call configured EventAction.call(context)
    YourActionsProcessors-->>ActionService: Action complete
    ActionService-->>InternalStateEngine:

    InternalStateEngine->>TransitionProcessorHub: Find & run TransitionProcessors for context.getTransitionKey()
    TransitionProcessorHub->>YourActionsProcessors: Call matching TransitionProcessor.process(context) (e.g., PlaceOrderProcessor)
    YourActionsProcessors-->>TransitionProcessorHub: Processor complete
    TransitionProcessorHub-->>InternalStateEngine:

    InternalStateEngine->>ActionService: Handle AFTER_STATE_TRANSITION (call handleLanding with context) - for 'to' state
    ActionService->>YourActionsProcessors: Call configured EventAction.call(context) (e.g., LogTransitionAction again)
    YourActionsProcessors-->>ActionService: Action complete
    ActionService-->>InternalStateEngine:

    InternalStateEngine->>ActionService: Handle AFTER_ANY_TRANSITION (call handleLanding with context)
    ActionService->>YourActionsProcessors: Call configured EventAction.call(context) (e.g., LogTransitionAction again)
    YourActionsProcessors-->>ActionService: Action complete
    ActionService-->>InternalStateEngine:

    InternalStateEngine-->>StateMachine: Transition process finished
    StateMachine-->>YourCode: fire method finishes
```

This diagram shows that after determining the target state and updating the [Context](05_context_.md), the `InternalStateEngine` orchestrates calls to `ActionService` and `TransitionProcessorHub`.

*   `ActionService` manages and calls the `EventAction`s registered for various `EventType`s (`BEFORE_ANY_TRANSITION`, `AFTER_STATE_TRANSITION`, etc.).
*   `TransitionProcessorHub` manages and calls the `TransitionProcessor`s. It gets the [TransitionKey](05_context_.md) from `context.getTransitionKey()` and finds all `TransitionProcessor`s whose `keys()` method returned that key.

Both `ActionService` and `TransitionProcessorHub` pass the current `Context` object to the `call()` or `process()` methods of your actions and processors.

Let's look at a simplified snippet from `ActionService` to see how it stores and retrieves `EventAction`s:

```java
// Simplified: ActionService.java
public class ActionService<E extends Event, S extends State, K extends TransitionKey, C extends Context<S, E, K>> {

  // Map to store actions: key is a type + state/event combo, value is the action instance
  private final Map<HandlerType<E, S>, Action> handlers = new HashMap<>(); // ActionService stores both EventAction and ErrorAction

  // Method called by the builder to register an EventAction
  public void setHandler(EventType eventType, S state, E event, Action action) {
     // Handlers are stored based on the event type and optional state/event
     handlers.put(new HandlerType(eventType, event, state), action);
  }

  // Example of how ActionService handles BEFORE_ANY_TRANSITION (called by StateEngine)
  public void handleTakeOff(S to, C context) { // Renamed from 'to' in original to match diagram sequence better
    // Look up handler for BEFORE_ANY_TRANSITION
    var handler = handlers.get(new HandlerType(EventType.BEFORE_ANY_TRANSITION, null, null));
    if (handler instanceof EventAction) { // Check it's an EventAction
      ((EventAction<E, S, K, C>) handler).call(context); // Call the action, passing the context
    }

    // Also handle BEFORE_STATE_TRANSITION for the *target* state (S to)
     handler = handlers.get(new HandlerType(EventType.BEFORE_STATE_TRANSITION, null, to));
    if (handler instanceof EventAction) { // Check it's an EventAction
      ((EventAction<E, S, K, C>) handler).call(context); // Call the action, passing the context
    }
    // ... similar lookups for other types like BEFORE_STATE_TRANSITION ...
  }

  // ... other handle methods (handleLanding, handleError) ...
}
```

This snippet shows `ActionService` using `EventType`, `State`, and `Event` combined in a `HandlerType` to look up the correct `EventAction` to run at specific points, always passing the `Context`.

The `TransitionProcessorHub` works similarly but maps `TransitionProcessor` instances using the [TransitionKey](05_context_.md) returned by `context.getTransitionKey()`.

```java
// Conceptual: TransitionProcessorHub.java (simplified)
public class TransitionProcessorHub<S extends State, E extends Event, K extends TransitionKey, C extends Context<S, E, K>> {

    // Map to store processors: key is the TransitionKey, value is a set of processors for that key
    private final Multimap<K, TransitionProcessor<S, E, K, C>> processorsByKey = HashMultimap.create();

    // Called by the builder to register a processor
    public void registerProcessor(TransitionProcessor<S, E, K, C> processor) {
        // Add this processor for each key it supports
        processor.keys().forEach(key -> processorsByKey.put(key, processor));
    }

    // Called by StateEngine *during* the transition process
    public void process(C context) {
        // Get the key from the context (which now has the 'to' state set)
        K key = context.getTransitionKey();
        if (key != null) {
            // Find all processors registered for this key
            processorsByKey.get(key).forEach(processor -> {
                // Call the process method for each found processor
                processor.process(context); // Pass the context to the processor
            });
        } else {
            // Handle case where getTransitionKey() returns null (e.g., log warning)
        }
    }
}
```
This conceptual `TransitionProcessorHub` shows how it registers processors based on their `keys()` method and later retrieves and runs them based on the `Context`'s `getTransitionKey()`.

### Conclusion

In this chapter, we delved into **EventAction** and **TransitionProcessor**. We learned that these are interfaces you implement to inject custom business logic or side effects into your State Machine. `EventAction` is for general hooks at various lifecycle points, while `TransitionProcessor` is for the core business logic specific to completing a particular transition, linked via a [TransitionKey](05_context_.md). Both receive the crucial [Context](05_context_.md) object, giving them access to all the data needed to perform their tasks during the transition. We saw how the `easy-fsm` internal components (`ActionService` and `TransitionProcessorHub`) manage and call these actions at the appropriate times.

But what happens if something goes wrong during one of these actions or during the transition process itself?

In the [next chapter](07_erroraction_.md), we will look at how `easy-fsm` handles errors using the **ErrorAction**.

[Next Chapter: ErrorAction](07_erroraction_.md)