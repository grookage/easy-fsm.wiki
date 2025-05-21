Welcome back! In the [previous chapter](06_eventaction___transitionprocessor_.md), we learned about [EventAction](06_eventaction___transitionprocessor_.md) and [TransitionProcessor](06_eventaction___transitionprocessor_.md) – the tools you use to perform custom business logic and side effects *during* a State Machine transition. You can update databases, send emails, call other services, etc.

But what happens if something goes wrong while these actions are running? What if the database is down? What if the email service fails? What if the code inside your `TransitionProcessor` throws an unexpected error?

Without proper error handling, your State Machine could end up in an inconsistent state, or the entire process might crash unexpectedly. This is where the **ErrorAction** comes in.

### What is an ErrorAction?

Think of your State Machine's process flow (moving from state to state on events) as a well-planned journey. The [EventActions](06_eventaction___transitionprocessor_.md) and [TransitionProcessors](06_eventaction___transitionprocessor_.md) are the tasks performed at each stop or along the way.

An **ErrorAction** is like the **emergency response crew** or **cleanup crew** for your State Machine journey. It's a special kind of action that `easy-fsm` calls *specifically* when an exception or error occurs during the execution of a state transition, an [EventAction](06_eventaction___transitionprocessor_.md), or a [TransitionProcessor](06_eventaction___transitionprocessor_.md).

Its purpose is to give you a dedicated place to handle these unexpected failures gracefully. In your `ErrorAction`, you can define custom logic like:

*   Logging the detailed error information.
*   Attempting to undo previous steps (rollback).
*   Notifying administrators.
*   Saving the state of the process *at the point of failure* for later recovery.
*   Deciding whether to stop the process or attempt to continue (though typically, errors halt the specific transition attempt).

By providing an `ErrorAction`, you ensure that your State Machine doesn't just crash silently when things go wrong.

### How `easy-fsm` Represents ErrorAction

In `easy-fsm`, the concept of an error handler is represented by the `ErrorAction` interface. Like [EventAction](06_eventaction___transitionprocessor_.md) and [TransitionProcessor](06_transitionprocessor_.md), you create your own class that implements this interface.

Let's look at the `ErrorAction` interface definition (simplified):

```java
package com.grookage.fsm.core.models.executors;

import com.grookage.fsm.core.exceptions.FsmException; // The type of error easy-fsm provides
import com.grookage.fsm.core.models.entities.Context; // The context at the time of error
import com.grookage.fsm.core.models.entities.Event;
import com.grookage.fsm.core.models.entities.State;
import com.grookage.fsm.core.models.entities.TransitionKey;

@FunctionalInterface // This means it has just one abstract method
public interface ErrorAction<E extends Event, S extends State, K extends TransitionKey, C extends Context<S, E, K>> extends
    Action { // It's also a type of Action

  // The single method you must implement
  void call(FsmException error, C context);

}
```

The `ErrorAction` interface requires you to implement a single method called `call()`. This method is given two things:

1.  An `FsmException` object: This is a special exception type used by `easy-fsm` that wraps the original exception that occurred and adds helpful context like the [State](02_state_.md) the machine was in, the [Event](01_event_.md) being processed, and the [Context](05_context_.md) object involved.
2.  The `Context` object: This is the same [Context](05_context_.md) (Chapter 5) object that was being processed when the error occurred. It contains the 'from' state, the 'caused' event, any custom data, and potentially the 'to' state if the error happened *after* the target state was determined but before actions completed.

### The `FsmException`

Let's quickly look at `FsmException`. It's designed to give your `ErrorAction` more information about *where* and *why* the error happened within the State Machine's flow:

```java
package com.grookage.fsm.core.exceptions;

import com.grookage.fsm.core.models.entities.Context;
import com.grookage.fsm.core.models.entities.Event;
import com.grookage.fsm.core.models.entities.State;
import lombok.Getter;

@Getter
public class FsmException extends Exception {

  // ... serialization details ...

  private final State state; // State at the time of error
  private final Event event; // Event being processed at the time of error
  private final Context context; // The context object involved

  // Constructor
  public FsmException(
      State state,
      Event event,
      Exception error, // The original exception
      String message,
      Context context
  ) {
    super(message, error); // Call parent Exception constructor
    this.state = state;
    this.event = event;
    this.context = context;
  }
}
```

`FsmException` wraps the original `error` and adds the `state`, `event`, and `context` to make debugging and handling easier in your `ErrorAction`.

### Creating Your Own ErrorAction

You'll create a class implementing the `ErrorAction` interface, using your application's specific types for [State](02_state_.md), [Event](01_event_.md), [TransitionKey](05_context_.md), and [Context](05_context_.md).

Let's create a simple `OrderErrorAction` for our order system example:

```java
package com.yourcompany.yourapp.fsm.actions; // Your package

import com.grookage.fsm.core.exceptions.FsmException;
import com.grookage.fsm.core.models.executors.ErrorAction;
import com.yourcompany.yourapp.fsm.OrderState;
import com.yourcompany.yourapp.fsm.OrderEvent;
import com.yourcompany.yourapp.fsm.OrderTransitionKey;
import com.yourcompany.yourapp.fsm.OrderContext;

import lombok.extern.slf4j.Slf4j; // Using a logger like SLF4j

@Slf4j // Adds a logger field 'log'
public class OrderErrorAction implements ErrorAction<OrderEvent, OrderState, OrderTransitionKey, OrderContext> {

    @Override
    public void call(FsmException error, OrderContext context) {
        // Access information from the FsmException
        OrderState stateAtError = (OrderState) error.getState(); // Cast to your specific State type
        OrderEvent eventAtError = (OrderEvent) error.getEvent(); // Cast to your specific Event type
        Throwable originalError = error.getCause(); // Get the actual exception that happened

        // Access information from the Context object
        String orderId = context.getOrderId(); // Your custom data
        OrderState fromState = context.getFrom(); // State before potential transition
        OrderState toState = context.getTo();   // State after transition determined (could be null if error happened before)
        OrderEvent causedEvent = context.getCausedEvent(); // Event that triggered the fire()

        log.error(
            "FSM Error for Order {}: State at error: {}, Event at error: {}",
            orderId, stateAtError, eventAtError
        );
        log.error(
            "Transition attempt: {} -> {} on event {}",
            fromState, toState, causedEvent
        );
        log.error("Original error details:", originalError);

        // *** ADD CUSTOM ERROR HANDLING LOGIC HERE ***
        // Example:
        // notifyAdminTeam("Critical error during order processing for order " + orderId);
        // cleanUpPartialPayment(orderId); // If payment failed, maybe void it
        // updateOrderErrorStatus(orderId, "PROCESSING_FAILED"); // Mark the order itself as having an error

        // IMPORTANT: The default behavior is to re-throw the FsmException.
        // If you don't re-throw, the calling code won't know an error occurred
        // unless you handle it differently (e.g., setting an error flag in the context).
        // The provided DefaultErrorAction re-throws, which is common.
        // If you want to *suppress* the error and let the machine continue (rare!),
        // you would NOT re-throw here. But be careful doing this.
        // throw error; // Re-throwing the FsmException is standard behavior
    }

    // Note: DefaultErrorAction from the library just logs and re-throws.
    // You might replace this with your custom logic.
    // Example provided DefaultErrorAction code:
    /*
    @Slf4j
    public class DefaultErrorAction... implements ErrorAction... {
        @Override
        @SneakyThrows // Lombok annotation indicating it might throw checked exception
        public void call(FsmException error, C context) {
            // ... logging using context and error ...
            throw error; // Re-throws the original FsmException
        }
    }
    */
}
```

In this `OrderErrorAction`, we access details from both the `FsmException` (what state/event was active, the original error) and the `Context` (custom data like `orderId`, the full transition attempt details). This gives you comprehensive information to handle the error appropriately for your application. The standard practice is to re-throw the `FsmException` after handling, so the calling code (`orderMachine.fire(context)`) knows that the transition failed.

### Using It (Configuration)

Unlike `EventAction`s (where you can have many for different `EventType`s) or `TransitionProcessor`s (where you can have many for different [TransitionKey](05_context_.md)s), you typically configure *one* `ErrorAction` instance for the entire [StateMachine](04_statemachine_.md).

You provide your custom `ErrorAction` instance when building the [StateMachine](08_statemachinebuilder_.md). We'll cover the [StateMachineBuilder](08_statemachinebuilder_.md) in detail in the next chapter, but conceptually, it looks like this:

```java
// Conceptual Configuration (using builder methods from Chapter 8)

StateMachine<OrderState, OrderEvent, OrderTransitionKey, OrderContext> orderMachine =
    StateMachineBuilder.builder()
        // ... other builder steps (start state, end states, transitions, other actions) ...

        // **** Configure your custom ErrorAction here ****
        .withErrorAction(new OrderErrorAction())

        .build(); // Build and start the machine
```

By calling `.withErrorAction(new OrderErrorAction())` during the build process, you tell this specific `StateMachine` instance to use your `OrderErrorAction` whenever an error occurs during its operation. If you don't configure a custom `ErrorAction`, `easy-fsm` uses a `DefaultErrorAction` which simply logs the error and re-throws the `FsmException`.

### How ErrorAction Works Internally

When `easy-fsm` executes a state transition (including running [TransitionProcessors](06_transitionprocessor_.md) and relevant [EventAction](06_eventaction___transitionprocessor_.md)s), it does so within a `try-catch` block.

Here's a simplified sequence diagram:

```mermaid
sequenceDiagram
    participant YourCode;
    participant StateMachine;
    participant InternalStateEngine;
    participant ActionsOrProcessors;
    participant ConfiguredErrorAction;

    YourCode->>StateMachine: Call fire(context)
    StateMachine->>InternalStateEngine: Process Event with context
    InternalStateEngine->>ActionsOrProcessors: Execute logic (e.g., TransitionProcessor.process)<br/>Note: This is inside a try block
    ActionsOrProcessors--xInternalStateEngine: Exception occurs!
    InternalStateEngine->>InternalStateEngine: Catch Exception
    InternalStateEngine->>InternalStateEngine: Wrap original exception in FsmException (adds state, event, context)
    InternalStateEngine->>ConfiguredErrorAction: Call ErrorAction.call(FsmException, context)
    ConfiguredErrorAction->>ConfiguredErrorAction: Your custom error handling logic (logging, cleanup, etc.)
    ConfiguredErrorAction-->>InternalStateEngine: Call returns (or ErrorAction re-throws FsmException)
    InternalStateEngine--xStateMachine: Propagate error (re-throw FsmException)
    StateMachine--xYourCode: Propagate error (FsmException thrown from fire)

    Note over InternalStateEngine: If no ErrorAction is configured,<br/>the DefaultErrorAction is used.
```

Let's look at a simplified snippet from the `StateEngine`'s `fire` method to illustrate the `try-catch` structure and the call to the error handler:

```java
// Simplified snippet from StateEngine.java
public class StateEngine<E extends Event, S extends State, K extends TransitionKey, C extends Context<S, E, K>> {

  // ... fields including references to ActionService and configured ErrorAction ...
  private final ErrorAction<E, S, K, C> errorAction; // Reference to the configured error action

  // ... constructor and other methods ...

  // Method called by StateMachine.fire() to process the event
  public void fire(final E causedEvent, final C context) {
    // Find the transition...
    var transition = getTransition(context.getFrom(), causedEvent);

    if (transition.isPresent()) {
      var transitionDetail = transition.get();

      try {
        // 1. Determine and set the target state
        context.setTo(transitionDetail.getTo());

        // 2. Execute actions (calls ActionService and TransitionProcessorHub)
        // This is where actions/processors run and might throw exceptions
        actionService.performActions(transitionDetail.getTransitionKey(), context);

        // 3. If successful, might do internal state updates or post-transition checks

      } catch (Exception e) {
        // **** ERROR IS CAUGHT HERE ****

        // Wrap the exception in FsmException with context details
        var fsmException = new FsmException(
            context.getFrom(), // State at attempt start
            context.getCausedEvent(), // Event that caused fire
            e, // The original exception
            "Error during FSM transition processing",
            context // The context object
        );

        // **** Call the configured ErrorAction ****
        errorAction.call(fsmException, context); // Your custom logic runs!

        // After the ErrorAction returns, the exception is typically re-thrown
        // (either by the ErrorAction itself or by the StateEngine implicitly
        // if ErrorAction.call() returns normally and the framework design dictates).
        // In easy-fsm's DefaultErrorAction, it re-throws.
         throw fsmException; // Propagate the FSM exception

      }
    } else {
       // Handle no transition found (usually throws IllegalArgumentException in fire)
       // This could also potentially be caught and routed to ErrorAction
       // depending on exact implementation details and configuration.
    }
  }

  // ... other methods ...
}
```

This simplified code demonstrates the core error handling flow: the critical logic runs within a `try` block. If an `Exception` (or subclass like `RuntimeException`) occurs, the `catch` block intercepts it, wraps it in an `FsmException`, and calls your configured `errorAction.call()`, providing both the specific error details and the current `context`. The `DefaultErrorAction` included in `easy-fsm` performs basic logging and then re-throws the `FsmException`, ensuring that the original call to `fire()` fails as expected when an error occurs.

### DefaultErrorAction

`easy-fsm` provides a basic `DefaultErrorAction`. If you don't explicitly set an `ErrorAction` when building your State Machine, this default one is used. Its `call()` method simply logs the `FsmException` details (including the stack trace of the wrapped original error) using an SLF4j logger at `error` and `debug` levels, and then re-throws the `FsmException`. This at least ensures errors are visible in logs even if you don't write custom handling code initially.

You can see its simple implementation in the provided code snippet `DefaultErrorAction.java`:

```java
// Simplified snippet from DefaultErrorAction.java
@Slf4j
public class DefaultErrorAction<S extends State, E extends Event, K extends TransitionKey, C extends Context<S, E, K>> implements
    ErrorAction<E, S, K, C> {

  @Override
  @SneakyThrows // Lombok handles the 'throws FsmException'
  public void call(FsmException error, C context) {
    // Basic logging logic...
    log.error( /* detailed message using error and context */ );
    log.debug( /* more detailed message including error stack trace */ );

    throw error; // Re-throw the FsmException
  }
}
```

Implementing your own `ErrorAction` allows you to replace this default behavior with logic specific to your application's needs, such as transactional rollbacks, complex notifications, or custom error reporting.

### Conclusion

In this chapter, we learned about the **ErrorAction**. It's a vital component in building robust State Machines with `easy-fsm`, providing a dedicated hook to handle exceptions and errors that occur during transitions and action execution. By implementing the `ErrorAction` interface and configuring your `StateMachine` with your custom implementation, you gain control over how your application responds to unexpected failures, allowing for proper logging, cleanup, and notification.

We've now covered all the core concepts: [Events](01_event_.md), [States](02_state_.md), [Transitions](03_transition_.md), the [StateMachine](04_statemachine_.md) itself, the [Context](05_context_.md) that carries data, the [EventActions/TransitionProcessors](06_eventaction___transitionprocessor_.md) that perform logic, and the `ErrorAction` that handles failures. How do we bring all these pieces together to create a working `StateMachine` instance?

In the [next chapter](08_statemachinebuilder_.md), we will explore the **StateMachineBuilder**, the tool used to configure and assemble your State Machine.

[Next Chapter: StateMachineBuilder](08_statemachinebuilder_.md)
