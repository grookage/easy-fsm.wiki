Welcome back! In the previous chapters, we've learned about the building blocks of `easy-fsm`: [Events](01_event_.md) (Chapter 1), [States](02_state_.md) (Chapter 2), and [Transitions](03_transition_.md) (Chapter 3). We then saw how the [StateMachine](04_statemachine_.md) (Chapter 4) brings these together, manages the current state, and uses [Events](01_event_.md) to trigger [Transitions](03_transition_.md).

When you tell the [StateMachine](04_statemachine_.md) to process an [Event](01_event_.md) using the `fire()` method, you don't just give it the event; you give it a **Context** object. But why? What is this **Context**?

### What is a Context?

Imagine the [StateMachine](04_statemachine_.md) is a traveler on a journey (the journey is the process being modeled, like our online order). As the traveler moves from one checkpoint (State) to another based on events, they need to carry important information with them. This information isn't just *what* happened (the Event) or *where* they came from (the starting State); it's everything else needed to complete the journey and decide what to do along the way.

The **Context** object is like that traveler's **briefcase**. When an [Event](01_event_.md) fires and potentially causes a [Transition](03_transition_.md), the **Context** is the container that carries *all* the relevant data for that specific triggering incident.

This includes:

1.  **The State the machine was *in*:** The 'from' [State](02_state_.md).
2.  **The [Event](01_event_.md) that happened:** The 'causedEvent'.
3.  **The State the machine is moving *to*:** The 'to' [State](02_state_.md) (this is often determined *by* the StateMachine and set *on* the context during the transition).
4.  **Any other custom data:** This is where you put information specific to the item or process the State Machine is managing (e.g., an order ID, user information, payment details, etc.).

Having all this information in one place, carried along during the [Transition](03_transition_.md) process, is crucial for executing logic or actions associated with the transition.

### How `easy-fsm` Represents Context

In `easy-fsm`, the concept of **Context** is represented by the `Context` abstract class. Your application will need to create its own class that *extends* this abstract class.

Let's look at the core structure of the `Context` class:

```java
package com.grookage.fsm.core.models.entities;

import lombok.Data; // Provides getters/setters etc.
import lombok.Getter; // Getters
import lombok.Setter; // Setters
import java.util.Optional; // For getting data safely
import java.util.function.Function; // For type conversion

@Getter
@Setter
@Data // Lombok adds more helpful methods
public abstract class Context<S extends State, E extends Event, K extends TransitionKey> implements
    Serializable {

  private S from; // The state BEFORE the transition
  private S to; // The state AFTER the transition (set by the StateMachine)
  private E causedEvent; // The event that triggered this potential transition
  private ContextData data = new ContextData(); // A place to store custom data

  // Constructor used internally and by subclasses
  protected Context(S from, S to, E event) {
    this.from = from;
    this.to = to; // Initial 'to' might be null, set during transition
    this.causedEvent = event;
  }

  // Required abstract method: used to identify the transition key
  // Useful for targeting specific actions (Chapter 6)
  public abstract K getTransitionKey();

  // Method to add custom data to the context briefcase
  public <V> void addContext(String key, V value) {
    // ... validation and putting data into the 'data' map ...
  }

  // Method to retrieve custom data from the context briefcase
  public <T> Optional<T> getContext(String key, Function<Object, Optional<T>> converter) {
    // ... retrieving data from the 'data' map and applying conversion ...
    return Optional.empty(); // Simplified
  }

  // ... other details ...
}
```

The `Context` class is generic (`<S extends State, E extends Event, K extends TransitionKey>`), meaning it works with your specific [State](02_state_.md) and [Event](01_event_.md) types, plus a `TransitionKey` type (which we'll briefly explain).

Key fields:
*   `from`: Holds the [State](02_state_.md) the StateMachine was in *before* processing the event.
*   `to`: Holds the [State](02_state_.md) the StateMachine is moving *to*. This is typically determined and set *by* the StateMachine during the transition process.
*   `causedEvent`: Holds the specific [Event](01_event_.md) that caused the `fire()` method to be called.
*   `data`: This is a `HashMap` (`ContextData` is just a subclass of `HashMap`) where you can store any other application-specific data you need for the transition.

The `getTransitionKey()` method is important for targeting specific actions or processors (which we'll cover in the next chapter). It provides a unique identifier for a particular transition (often based on the 'to' state or the 'from'-'to' pair). You'll implement this in your custom context class.

The `addContext()` and `getContext()` methods are your interface for putting and getting arbitrary data into the `data` map. This is how you make things like `orderId`, `userId`, etc., available during the transition.

### Creating Your Own Context

Since `Context` is abstract, you must create your own class that extends it. This custom class will define the specific `TransitionKey` type and implement the `getTransitionKey()` method. You can also add convenience methods related to your custom data.

Let's create a simple `OrderContext` for our online order example, using our `OrderState` and `OrderEvent` enums from earlier chapters. We'll also need a `TransitionKey` type. For simplicity, let's define a basic `OrderTransitionKey` enum or class. A common pattern for a `TransitionKey` is to use the name of the `to` state.

First, a simple `TransitionKey`:

```java
// Define a simple key type, maybe based on the target state name
public enum OrderTransitionKey {
    // Values could correspond to state names, or transitions like DRAFT_TO_PLACED
    PLACED, SHIPPED, DELIVERED, CANCELLED, FAILED_DELIVERY;
}
```
*(Note: The `TestTransitionKey` in the provided code uses a builder and includes a `tag`. Your `TransitionKey` can be any object that uniquely identifies the transition for action lookup purposes. Using the `to` state name is a simple common approach).*

Now, the `OrderContext`:

```java
package com.yourcompany.yourapp.fsm; // Your package name

import com.grookage.fsm.core.models.entities.Context;
import com.yourcompany.yourapp.fsm.OrderState; // Your custom states
import com.yourcompany.yourapp.fsm.OrderEvent; // Your custom events
import com.yourcompany.yourapp.fsm.OrderTransitionKey; // Your custom key

import java.util.Optional; // For getContext

// Our custom context, inheriting from easy-fsm's Context
public class OrderContext extends Context<OrderState, OrderEvent, OrderTransitionKey> {

    // You might store the primary entity identifier here, e.g., order ID
    private String orderId;

    // Constructor matching the superclass (used internally)
    // We often create a simpler constructor for firing
    public OrderContext(OrderState from, OrderState to, OrderEvent event) {
        super(from, to, event);
    }

    // A more practical constructor you'll use when firing
    // You know the current state and event, maybe the order ID
    public OrderContext(String orderId, OrderState currentFromState, OrderEvent causedEvent) {
        // Initial 'to' state is unknown when firing, so we pass null
        super(currentFromState, null, causedEvent);
        this.orderId = orderId;
    }

    // Implement the required method to get the transition key
    @Override
    public OrderTransitionKey getTransitionKey() {
        // Let's use the name of the target state as the key (simplistic)
        // Note: The 'to' state is set by the StateMachine *during* the transition
        if (this.getTo() == null) {
            // Handle case where key is needed before 'to' is set (e.g., before transition actions)
            // Or, you might derive the key from from/event before 'to' is found
             return null; // Or throw error, depending on when it's called
        }
        // Map the State name to our Key enum (example mapping)
        return switch (this.getTo()) {
            case PLACED -> OrderTransitionKey.PLACED;
            case SHIPPED -> OrderTransitionKey.SHIPPED;
            case DELIVERED -> OrderTransitionKey.DELIVERED;
            case CANCELLED -> OrderTransitionKey.CANCELLED;
            default -> null; // Or a default key
        };
    }

    // Example of adding custom data
    public void addPaymentInfo(String method, double amount) {
        addContext("paymentMethod", method);
        addContext("paymentAmount", amount);
    }

    // Example of getting custom data safely
    public Optional<String> getPaymentMethod() {
         return getContext("paymentMethod", value -> {
             if (value instanceof String) return Optional.of((String) value);
             return Optional.empty();
         });
    }

    // You could also add a getter for orderId
    public String getOrderId() {
        return orderId;
    }
}
```

In this `OrderContext`:
*   We extend `Context`, specifying our `OrderState`, `OrderEvent`, and `OrderTransitionKey` types.
*   We add an `orderId` field specific to our use case.
*   We provide a constructor you'd typically use when firing an event: you know the `orderId`, the `currentFromState`, and the `causedEvent`. The `to` state is initially `null` because the [StateMachine](04_statemachine_.md) will determine it.
*   We implement `getTransitionKey()`, mapping the `to` state (once determined by the [StateMachine](04_statemachine_.md)) to our `OrderTransitionKey`. This key is used internally by `easy-fsm` to find relevant actions.
*   We show examples of `addContext` and `getContext` to handle custom data like payment information. Notice `getContext` uses a `Function` to safely cast and wrap the data in an `Optional`.

### Context in Action (Order Example Continued)

Let's revisit the `fire()` call from [Chapter 4: StateMachine](04_statemachine_.md), now understanding the Context:

1.  The order is in `OrderState.DRAFT`.
2.  The user clicks "Place Order".
3.  Your code needs to tell the `OrderStateMachine` instance about this event. It first creates an `OrderContext`:

    ```java
    // Your code detecting the event
    String orderId = "ORD12345";
    OrderState currentOrderState = OrderState.DRAFT; // Get this from your order object/database
    OrderEvent eventTriggered = OrderEvent.ORDER_PLACED;

    // 1. Create the Context briefcase
    OrderContext context = new OrderContext(orderId, currentOrderState, eventTriggered);

    // Optionally add custom data needed for actions later
    context.addPaymentInfo("CreditCard", 45.99);
    context.addContext("userId", "userXYZ");

    // 2. Get your StateMachine instance (details on getting it later)
    // OrderStateMachine orderMachine = StateMachineRegistry.get("orderMachine"); // Example from Chapter 9

    // For now, imagine you have the instance:
    OrderStateMachine orderMachine = ...;

    // 3. Fire the event using the context
    try {
        orderMachine.fire(context);
        System.out.println("Order state transition successful!");
        // The context now has the 'to' state updated by the machine
        System.out.println("New state: " + context.getTo()); // Should print "New state: PLACED"
    } catch (IllegalArgumentException e) {
        System.err.println("Invalid transition: " + e.getMessage());
    }
    ```

When `orderMachine.fire(context)` is called:
*   The `StateMachine` receives the `context` object.
*   It reads `context.getFrom()` (`DRAFT`) and `context.getCausedEvent()` (`ORDER_PLACED`).
*   It finds the matching [Transition](03_transition_.md) rule: `DRAFT` + `ORDER_PLACED` -> `PLACED`.
*   It updates `context.setTo()` to `PLACED`.
*   It then proceeds with executing any actions defined for this transition, passing the *same* `context` object to them. These actions can then access `context.getFrom()`, `context.getTo()`, `context.getCausedEvent()`, the `orderId`, the `paymentMethod`, `userId`, etc., from the `context.getData()` map.

### How the StateMachine Uses Context Internally (Simplified)

Let's trace the `fire` method again, focusing on the Context:

```mermaid
sequenceDiagram
    participant YourCode;
    participant StateMachine;
    participant InternalStateEngine;
    participant TransitionService;
    participant Actions(Chapter 6);

    YourCode->>StateMachine: Call fire(context)<br/>(context has from=DRAFT, event=ORDER_PLACED, data={...})
    StateMachine->>InternalStateEngine: Process Event with context
    InternalStateEngine->>TransitionService: Look up Transition for (context.from, context.causedEvent)
    TransitionService-->>InternalStateEngine: Return rule (DRAFT + ORDER_PLACED -> PLACED)
    InternalStateEngine->>InternalStateEngine: Set context.setTo(PLACED)
    InternalStateEngine->>Actions(Chapter 6): Execute pre-transition actions, passing context
    Actions(Chapter 6)-->>InternalStateEngine: Actions complete
    InternalStateEngine->>YourCode: Update your Order entity state based on context.getTo()
    InternalStateEngine->>Actions(Chapter 6): Execute post-transition actions, passing context
    Actions(Chapter 6)-->>InternalStateEngine: Actions complete
    InternalStateEngine-->>StateMachine: Transition process finished
    StateMachine-->>YourCode: fire method finishes
```

This diagram shows how the `Context` object is central to the `fire` process. It's created by *your code*, passed *into* the `StateMachine`, used *by* the `StateMachine` to determine the next state, updated *by* the `StateMachine` with the target state, and finally passed *to* any actions configured to run during the transition.

The `Context` object serves as the single source of truth and data carrier for a specific state transition attempt.

Let's see how the `Context` fields are accessed internally:

```java
// Snippet from StateEngine.java (simplified to show context usage)
public class StateEngine<E extends Event, S extends State, K extends TransitionKey, C extends Context<S, E, K>> {

  // ... fields and constructor ...

  // Method called by StateMachine.fire() to process the event
  public void fire(final E causedEvent, final C context) {
    // Use the context to find the transition
    var transition = getTransition(context.getFrom(), causedEvent); // Uses context.getFrom() and the event

    if (transition.isPresent()) {
      var transitionDetail = transition.get();
      // StateEngine updates the 'to' state in the context!
      context.setTo(transitionDetail.getTo());

      // Now, execute actions, passing the context along
      // Actions will use context.getFrom(), context.getTo(), context.getCausedEvent(), and context.getData()
      // For example, calling transition processor actions (Chapter 6)
      actionService.performActions(transitionDetail.getTransitionKey(), context); // Uses context.getTransitionKey() and the whole context
      // ... also calls generic pre/post actions, etc.
    } else {
       // Handle no transition found (e.g., throw exception in fire, or do nothing in fireGrace)
       // This uses context.getFrom() and causedEvent again for error reporting
    }
  }

  // ... other methods ...
}
```

This snippet from `StateEngine.java` confirms how the context is used: `context.getFrom()` and the event determine the lookup, `context.setTo()` is updated, and the whole `context` object (now containing `from`, `to`, `causedEvent`, and custom data) is passed to the `actionService` for executing actions.

### Analogy Recap

*   **StateMachine:** The traveler making a journey.
*   **States:** Checkpoints on the journey (Draft, Placed, Shipped).
*   **Events:** Signals telling the traveler it's time to consider moving (User clicked "Place Order").
*   **Transitions:** The allowed paths between checkpoints (Draft -> Placed on ORDER_PLACED).
*   **Context:** The traveler's briefcase, containing the starting checkpoint, the signal received, the destination checkpoint (once known), and all necessary documents and supplies (order ID, payment info, etc.) needed for the journey and any tasks along the way.

### Conclusion

In this chapter, we explored the **Context** object. We learned that it's the essential data carrier for a state transition attempt in `easy-fsm`. It holds the 'from' state, the 'causedEvent', the 'to' state (determined by the [StateMachine](04_statemachine_.md)), and allows you to include any custom application-specific data needed during the transition process. You create your own custom class extending `easy-fsm`'s `Context` and pass an instance of it whenever you call the `StateMachine`'s `fire()` method.

The Context object is particularly important because it provides all the necessary information to the logic that runs *during* a state transition. In the next chapter, we will look at these pieces of logic: **EventAction / TransitionProcessor**.

[Next Chapter: EventAction / TransitionProcessor](06_eventaction___transitionprocessor_.md)