Welcome back! In the [previous chapters](01_event_.md) ([Chapter 1: Event](01_event_.md) and [Chapter 2: State](02_state_.md)), we learned about the two fundamental building blocks of a State Machine: **Events** (the "happenings" that trigger changes) and **States** (the different conditions or statuses your system can be in).

Now, we need a way to define *how* an [Event](01_event_.md) causes the system to move from one [State](02_state_.md) to another. This is where the **Transition** concept comes in.

### What is a Transition?

Imagine our online order system again.
*   The order is currently in the `DRAFT` [State](02_state_.md).
*   The user clicks "Place Order", triggering the `ORDER_PLACED` [Event](01_event_.md).
*   We want the order to move to the `PLACED` [State](02_state_.md).

How does the [StateMachine](04_statemachine_.md) know that receiving the `ORDER_PLACED` [Event](01_event_.md) while in the `DRAFT` [State](02_state_.md) means it should go to the `PLACED` [State](02_state_.md)?

It knows this because you define a **Transition**.

A **Transition** is essentially a rule that says:

"IF the system is in this specific 'from' [State](02_state_.md)
AND this specific [Event](01_event_.md) occurs
THEN move the system to this specific 'to' [State](02_state_.md)."

Think of it as a single step in the system's journey. It's the defined path connecting two [States](02_state_.md), activated by a particular [Event](01_event_.md).

Using our order example:
*   A **Transition** could be: From `DRAFT` state, on `ORDER_PLACED` event, go to `PLACED` state.
*   Another **Transition** could be: From `PLACED` state, on `ITEM_SHIPPED` event, go to `SHIPPED` state.
*   And another: From `SHIPPED` state, on `DELIVERY_SUCCESS` event, go to `DELIVERED` state.

These **Transitions** are the valid ways your system is allowed to change its [State](02_state_.md). If an [Event](01_event_.md) occurs but there is no defined **Transition** for that [Event](01_event_.md) from the current [State](02_state_.md), the system usually just stays in its current [State](02_state_.md) (or handles it as an error, which we'll cover later).

### How `easy-fsm` Represents Transitions

In `easy-fsm`, a **Transition** is represented by the `Transition` class. This class simply holds the three pieces of information that define a transition rule: the 'from' [State](02_state_.md), the 'to' [State](02_state_.md), and the triggering [Event](01_event_.md).

Let's look at the core parts of the `Transition` class:

```java
package com.grookage.fsm.core.models.entities;

import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.Setter;
import java.util.Objects; // Included for context, though equals/hashCode are simplified below

@AllArgsConstructor // Lombok automatically creates a constructor with all fields
@Getter // Lombok automatically creates getter methods
@Setter // Lombok automatically creates setter methods
public class Transition<E extends Event, S extends State> {

  private E event; // The event that triggers this transition

  private S from; // The starting state for this transition

  private S to; // The ending state after this transition

  // equals() and hashCode() methods are also defined
  // to help identify transitions, but the core is the fields above.
}
```

As you can see, the `Transition` class is straightforward. It's a container for one specific rule: "When in `from` state, and `event` happens, go to `to` state." The `<E extends Event, S extends State>` part just means it works with any custom classes that implement the `Event` and `State` interfaces you define.

### Defining Transitions (Configuration)

While the `Transition` class represents the *rule* at runtime, you typically define these rules when you are *configuring* your [StateMachine](04_statemachine_.md). `easy-fsm` uses a `TransitionConfig` class for this configuration purpose.

`TransitionConfig` is similar to `Transition` but is used during the setup phase. It allows you to define transitions, often from a *set* of possible 'from' states to a single 'to' state on a specific event.

Here's a glimpse of `TransitionConfig`:

```java
package com.grookage.fsm.core.config;

import com.grookage.fsm.core.models.entities.Event;
import com.grookage.fsm.core.models.entities.State;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import java.util.Set; // Used to allow multiple 'from' states

@AllArgsConstructor
@NoArgsConstructor
@Data // Lombok combines getters, setters, equals, hashCode, toString
public class TransitionConfig<S extends State, E extends Event> {

    private E causedEvent; // The event triggering the transition
    private Set<S> from; // The set of possible starting states
    private S to; // The single target state

    // equals() and hashCode() are also defined for configuration purposes.
}
```

You won't typically create `TransitionConfig` objects manually when using the [StateMachineBuilder](08_statemachinebuilder_.md) (Chapter 8), as the builder methods handle this for you. But it's good to know that this is the structure used internally to capture your defined transition rules before the actual `Transition` objects are used at runtime. The key takeaway is the information captured: `(set of) from States`, `Event`, and `to State`.

### Transitions in the Order Fulfillment Use Case

Let's use our `OrderState` and `OrderEvent` enums from previous chapters to define some transitions:

```java
// Recall our custom States and Events:
public enum OrderState implements State {
    DRAFT, PLACED, PROCESSING, SHIPPED, DELIVERED, CANCELLED;
}

public enum OrderEvent implements Event {
    ORDER_PLACED, ITEM_SHIPPED, DELIVERY_ATTEMPTED,
    DELIVERY_FAILED, DELIVERY_SUCCESS, CANCEL_ORDER;
}

// Here are some possible transitions we might define
// (You define these using the StateMachineBuilder, not like this snippet)

// Transition 1: Placing the initial order
// FROM: DRAFT, ON EVENT: ORDER_PLACED, TO: PLACED

// Transition 2: Shipping the item
// FROM: PLACED, ON EVENT: ITEM_SHIPPED, TO: SHIPPED

// Transition 3: Successful Delivery
// FROM: SHIPPED, ON EVENT: DELIVERY_SUCCESS, TO: DELIVERED

// Transition 4: Failed Delivery attempt (maybe goes back to Shipped or a new state)
// FROM: SHIPPED, ON EVENT: DELIVERY_FAILED, TO: SHIPPED // Or maybe a FAILED_DELIVERY state

// Transition 5: Cancelling the order
// FROM: DRAFT, ON EVENT: CANCEL_ORDER, TO: CANCELLED
// FROM: PLACED, ON EVENT: CANCEL_ORDER, TO: CANCELLED
// FROM: PROCESSING, ON EVENT: CANCEL_ORDER, TO: CANCELLED
// FROM: SHIPPED, ON EVENT: CANCEL_ORDER, TO: CANCELLED
// (Notice multiple 'from' states can potentially transition to CANCELLED)
```

These rules tell the [StateMachine](04_statemachine_.md) exactly what to do for specific [Events](01_event_.md) in specific [States](02_state_.md). The entire behavior of your [StateMachine](04_statemachine_.md) is determined by the set of [Transitions](03_transition_.md) you define.

### How the State Machine Uses Transitions (Internal)

When an [Event](01_event_.md) is triggered on an `easy-fsm` [StateMachine](04_statemachine_.md), the [StateMachine](04_statemachine_.md) performs a lookup based on its *current* [State](02_state_.md) and the received [Event](01_event_.md). It looks for a matching [Transition](03_transition_.md) rule you defined.

Here's a simplified sequence:

```mermaid
sequenceDiagram
    participant ExternalTrigger;
    participant StateMachine;
    participant CurrentStateTracker;
    participant TransitionRules;

    ExternalTrigger->>StateMachine: Trigger with Event (e.g., ITEM_SHIPPED)
    StateMachine->>CurrentStateTracker: Get current State (e.g., PLACED)
    StateMachine->>TransitionRules: Look up rule for<br/>FROM=PLACED, ON=ITEM_SHIPPED
    TransitionRules-->>StateMachine: Found Transition rule:<br/>PLACED + ITEM_SHIPPED -> SHIPPED
    StateMachine->>CurrentStateTracker: Update State to SHIPPED
    CurrentStateTracker-->>StateMachine: State is now SHIPPED
    StateMachine-->>ExternalTrigger: Transition complete (or result)
```

If the [StateMachine](04_statemachine_.md) queries its `TransitionRules` and finds *no* rule for the current [State](02_state_.md) and the given [Event](01_event_.md), the transition doesn't happen. The system stays in the same state.

### Internal Transition Management

`easy-fsm` uses a component called `TransitionService` to store and look up the defined [Transitions](03_transition_.md). This service essentially holds a map where you can quickly find possible transitions based on the starting [State](02_state_.md).

Let's look at parts of `TransitionService`:

```java
package com.grookage.fsm.core.services;

import com.google.common.collect.HashMultimap; // A map where a key can have multiple values
import com.google.common.collect.Multimap;
import com.grookage.fsm.core.models.entities.Event;
import com.grookage.fsm.core.models.entities.State;
import com.grookage.fsm.core.models.entities.Transition;
import java.util.Optional;

public class TransitionService<E extends Event, S extends State> {

  // Stores transitions, mapped from the 'from' State
  private final Multimap<S, Transition<E, S>> transitionDetails;

  public TransitionService() {
    // Initialize the storage structure
    transitionDetails = HashMultimap.create();
  }

  // Method used internally during configuration to add a transition rule
  public void addTransition(S state, Transition<E, S> transition) {
    transitionDetails.put(state, transition);
  }

  // This is the core lookup method!
  // Given a 'from' state and an 'event', find the matching transition rule.
  public Optional<Transition<E, S>> getTransition(S from, E event) {
    // Get all transitions possible from the 'from' state
    return transitionDetails.get(from)
                            .stream() // Look through these transitions
                            .filter(t -> t.getEvent().equals(event)) // Find the one matching the event
                            .findFirst(); // Return the first match (or empty if none)
  }

  // ... other methods ...
}
```

The `Multimap<S, Transition<E, S>> transitionDetails` stores the rules. The key is the 'from' [State](02_state_.md) (type `S`), and the value is a collection of `Transition` objects (type `Transition<E, S>`). This allows multiple different [Events](01_event_.md) to potentially trigger different [Transitions](03_transition_.md) from the *same* starting [State](02_state_.md).

The `getTransition(S from, E event)` method is the heart of the lookup logic. When the [StateMachine](04_statemachine_.md) needs to process an [Event](01_event_.md), it calls this method with the current [State](02_state_.md) (`from`) and the incoming [Event](01_event_.md) (`event`) to find the specific `Transition` rule that applies.

### Conclusion

In this chapter, we learned about **Transitions**. A **Transition** is the critical link between [States](02_state_.md) and [Events](01_event_.md), defining the allowed movements in your State Machine. It's a rule specifying that from a certain 'from' [State](02_state_.md), upon a specific [Event](01_event_.md), the system should move to a particular 'to' [State](02_state_.md). We saw how `easy-fsm` represents these rules with the `Transition` class and manages them internally with the `TransitionService`.

Now that we understand the basic components ([Events](01_event_.md), [States](02_state_.md), and [Transitions](03_transition_.md)), we are ready to see how they all come together in the central orchestrator: the **StateMachine**.

In the [next chapter](04_statemachine_.md), we will explore the concept of the **StateMachine**.

[Next Chapter: StateMachine](04_statemachine_.md)