Welcome to the first chapter of the `easy-fsm` tutorial! We're going to start our journey into understanding State Machines by learning about the fundamental building blocks. Think of building a complex system like building with LEGOs – you need to understand the basic bricks first.

Our first basic brick is called an **Event**.

### What is an Event?

Imagine you're building a system to track an online order. An order goes through different stages: maybe it starts as "Draft", then becomes "Placed", then "Processing", then "Shipped", and finally "Delivered".

How does the order move from one stage (or **State**, which we'll cover in the [next chapter](02_state_.md)) to another? Something needs to *happen* to make it change!

These "happenings" are what we call **Events**.

In our order example, what events might happen?

*   Someone clicks the "Place Order" button: That's an `ORDER_PLACED` event.
*   The warehouse packs the item and puts it on a truck: That's an `ITEM_SHIPPED` event.
*   The delivery driver tries to deliver but the recipient isn't home: That's a `DELIVERY_FAILED` event.
*   The package successfully reaches the customer: That's a `DELIVERY_SUCCESS` event.

These events are signals or actions that tell the system, "Hey, something just happened, maybe the order's status needs to change!"

In `easy-fsm`, an **Event** is simply something that triggers a potential change in the system's current status (or [State](02_state_.md)).

### How `easy-fsm` Represents Events

In `easy-fsm`, any custom event you define needs to implement a simple Java interface called `Event`. This interface is very minimal. Let's look at its core:

```java
package com.grookage.fsm.core.models.entities;

import java.io.Serializable;

public interface Event extends Serializable {

  String name();

}
```

That's it! The `Event` interface just requires your custom event to provide a `name()`. This name is how the State Machine identifies which event has occurred. The `Serializable` part just means it can be easily saved or sent, which is useful but not essential for understanding the core concept.

So, to create your own event, you just need to create a Java class or, more commonly, an `enum` that implements `Event` and provides a way to get a unique name for each type of event.

### Creating Your Own Events

A very common and easy way to define your custom events in Java is by using an `enum`. Each enum constant can represent a different type of event in your system.

Let's look at a simple example from the `easy-fsm` project tests:

```java
package com.grookage.fsm.core.stubs;

import com.grookage.fsm.core.models.entities.Event;

public enum TestEvent implements Event {

  INITIATE,

  MOVE_TO_PROGRESS,

  MOVE_TO_COMPLETED,

  MOVE_TO_FAILED;

  // By default, enum constants have a name() method
  // that returns their constant name (e.g., "INITIATE")
  // So, we don't need to explicitly implement name() here!

}
```

In this `TestEvent` enum:

*   `INITIATE` is an event.
*   `MOVE_TO_PROGRESS` is another event.
*   And so on.

Since enums automatically have a `name()` method that returns the constant's name as a string (e.g., `TestEvent.INITIATE.name()` returns `"INITIATE"`), this enum automatically fulfills the `Event` interface requirement without writing any extra code for `name()`. This makes enums a perfect fit for defining simple events.

You could define your order events like this:

```java
// Your custom events for the order system
public enum OrderEvent implements Event {
    ORDER_PLACED,
    ITEM_SHIPPED,
    DELIVERY_ATTEMPTED,
    DELIVERY_FAILED,
    DELIVERY_SUCCESS;

    // name() is automatically provided by the enum
}
```

### How Events Trigger Changes (High Level)

Think back to our order example.

1.  The order is currently in the "Draft" [State](02_state_.md).
2.  The user clicks "Place Order".
3.  An `ORDER_PLACED` event is generated.
4.  This `ORDER_PLACED` event is given to the State Machine managing the order.
5.  The State Machine looks at the current [State](02_state_.md) ("Draft") and the received [Event](01_event_.md) (`ORDER_PLACED`) and determines if there's a valid move (a [Transition](03_transition_.md)) defined from "Draft" for the `ORDER_PLACED` event.
6.  If a valid [Transition](03_transition_.md) exists (e.g., "Draft" -> "Placed" on `ORDER_PLACED`), the State Machine performs that [Transition](03_transition_.md), changing the order's [State](02_state_.md) to "Placed".

Here's a simple diagram showing this flow:

```mermaid
sequenceDiagram
    participant User/System;
    participant Event;
    participant StateMachine;

    User/System->>Event: Something happens (e.g., click button)
    Event->>StateMachine: Trigger with Event (e.g., ORDER_PLACED)
    StateMachine->>StateMachine: Check current State + Event
    StateMachine-->>StateMachine: Find valid Transition (if any)
    StateMachine->>StateMachine: Update current State (if Transition found)
```

This diagram shows the core idea: An external "thing" (User or another part of the System) causes an [Event](01_event_.md), which is then given to the [StateMachine](04_statemachine_.md) to potentially change its [State](02_state_.md).

### What about `EventType.java`?

You might have noticed another file, `EventType.java`.

```java
// Snippet from EventType.java
public enum EventType {
  BEFORE_ANY_TRANSITION,
  AFTER_ANY_TRANSITION,
  BEFORE_STATE_TRANSITION,
  AFTER_STATE_TRANSITION,
  STATE_TRANSITION,
  ANY_STATE_TRANSITION,
  ERROR,
  FINAL_STATE
}
```

These `EventType` values are **different** from the custom events you define (like `ORDER_PLACED` or `INITIATE`). These `EventType`s are used internally by the `easy-fsm` framework itself to represent *types of moments* during the State Machine's operation where you might want to hook in custom logic (like running an [EventAction / TransitionProcessor](06_eventaction___transitionprocessor_.md)). For example, `ERROR` is an internal framework event type that happens when something goes wrong.

**You will primarily work with creating your own custom events that implement the `Event` interface (like `OrderEvent` or `TestEvent`), not these internal `EventType`s.** We'll learn more about how these internal event types are used later when we discuss [EventAction / TransitionProcessor](06_eventaction___transitionprocessor_.md).

### Conclusion

In this chapter, we learned that an **Event** is a fundamental concept in State Machines. It's "something that happens" that can trigger a change in the system's status or [State](02_state_.md). In `easy-fsm`, your custom events must implement the simple `Event` interface, usually just requiring a `name()`. Enums are a convenient way to define your application's events. We also briefly touched on how events act as triggers for the [StateMachine](04_statemachine_.md).

Now that we understand what triggers a change, let's look at what gets changed! In the [next chapter](02_state_.md), we'll explore the concept of **State**.

[Next Chapter: State](02_state_.md)

---