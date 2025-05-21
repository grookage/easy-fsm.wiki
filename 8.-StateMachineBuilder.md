Welcome back to the `easy-fsm` tutorial! We've now explored all the individual pieces of a State Machine: [Events](01_event_.md) (Chapter 1), [States](02_state_.md) (Chapter 2), [Transitions](03_transition_.md) (Chapter 3), the [StateMachine](04_statemachine_.md) itself (Chapter 4), the [Context](05_context_.md) that carries data (Chapter 5), the [EventActions](06_eventaction___transitionprocessor_.md) and [TransitionProcessors](06_eventaction___transitionprocessor_.md) that perform logic (Chapter 6), and the [ErrorAction](07_erroraction_.md) that handles failures (Chapter 7).

Putting all these pieces together to create a functional [StateMachine](04_statemachine_.md) instance can involve several steps: creating the machine object, setting the start and end states, and adding each transition rule one by one. While the [StateMachine](04_statemachine_.md) class has methods for this (like `onTransition`), doing it manually in code for a complex machine with many transitions can be tedious.

Imagine you have the definition of your State Machine (all its states, events, and transitions) defined in a file, like a JSON file. You need a structured way to read that configuration and turn it into a ready-to-use [StateMachine](04_statemachine_.md) object.

This is exactly the problem the **StateMachineBuilder** solves.

### What is a StateMachineBuilder?

The **StateMachineBuilder** is a convenient helper class specifically designed to make it easy to construct a [StateMachine](04_statemachine_.md) instance.

Think of it like an **assembly line** or a **pre-filled template** for building your State Machine engine. Instead of adding parts manually with many separate steps, you feed the builder your entire configuration (often from a configuration object loaded from a file), give it your custom actions and processors, and it quickly assembles the complete, working [StateMachine](04_statemachine_.md) for you in one go.

Its primary job is to take a set of configuration details and components and build the final `StateMachine` object.

### Why Use the StateMachineBuilder?

The main advantage of using the `StateMachineBuilder` is **convenience and maintainability**, especially when your State Machine configuration is complex or comes from an external source like:

*   A JSON file
*   A database
*   A configuration service

Instead of writing code like this (conceptual manual way):

```java
// Conceptual Manual Configuration (Less Recommended)
StateMachine<OrderState, OrderEvent, OrderTransitionKey, OrderContext> orderMachine =
    new StateMachine<>("ORDER_MACHINE", OrderState.DRAFT, /* ... pass nulls for actions/hub initially ... */);

orderMachine.onTransition(OrderEvent.ORDER_PLACED, OrderState.DRAFT, OrderState.PLACED);
orderMachine.onTransition(OrderEvent.ITEM_SHIPPED, OrderState.PLACED, OrderState.SHIPPED);
orderMachine.onTransition(OrderEvent.DELIVERY_SUCCESS, OrderState.SHIPPED, OrderState.DELIVERED);
// ... imagine 20 more onTransition calls ...

orderMachine.end(Set.of(OrderState.DELIVERED, OrderState.CANCELLED));
// Need to manually set ErrorAction, EventAction, TransitionProcessorHub...

// orderMachine.start(); // Don't forget to start!
```
This manual approach quickly becomes hard to read and manage for anything beyond trivial State Machines.

Using the `StateMachineBuilder`, you can represent your configuration more cleanly (often in a separate file) and build the machine programmatically from that configuration with minimal code.

### How to Use the StateMachineBuilder (Using Configuration)

The most common way to use the `StateMachineBuilder` is in conjunction with a configuration object. `easy-fsm` provides a class called `MachineBuilderConfig` for this purpose. This object simply holds all the necessary information to define a State Machine: its name, starting state, ending states, and a list of [TransitionConfigs](03_transition_.md).

Let's look at a simplified example of how you might use the builder, often following these steps:

1.  Create or load a `MachineBuilderConfig` object.
2.  Create instances of your custom [TransitionProcessorHub](06_eventaction___transitionprocessor_.md), [ErrorAction](07_erroraction_.md), and [EventAction](06_eventaction___transitionprocessor_.md).
3.  Instantiate the `StateMachineBuilder`.
4.  Provide the configuration and action/processor instances to the builder using its `with...` methods.
5.  Call the `build()` method to get the ready-to-use [StateMachine](04_statemachine_.md).

Here's a conceptual code example inspired by the provided `StateMachineBuilderTest.java`:

```java
// Imagine your OrderState, OrderEvent, OrderTransitionKey, OrderContext are defined
// And your actions/processors (PlaceOrderProcessor, LogTransitionAction, OrderErrorAction) too

// 1. Load or create the configuration object
// In tests, ResourceHelper loads from JSON. In your app, use Jackson or similar.
// Example JSON snippet for stateMachine.json:
/*
{
  "name": "TEST_MACHINE",
  "startState": "STARTED",
  "endStates": ["COMPLETED", "FAILED"],
  "transitionConfigs": [
    { "causedEvent": "INITIATE", "from": ["STARTED"], "to": "CREATED" },
    { "causedEvent": "MOVE_TO_PROGRESS", "from": ["CREATED"], "to": "IN_PROGRESS" },
    { "causedEvent": "MOVE_TO_COMPLETED", "from": ["IN_PROGRESS"], "to": "COMPLETED" },
    { "causedEvent": "MOVE_TO_FAILED", "from": ["IN_PROGRESS"], "to": "FAILED" },
    { "causedEvent": "MOVE_TO_FAILED", "from": ["CREATED"], "to": "FAILED" }
  ]
}
*/
// Using test types TestState, TestEvent here for simplicity as per test file
MachineBuilderConfig<TestState, TestEvent> machineConfig = ... ; // Load config here

// 2. Create instances of your custom components
// TestHub is a stub for TransitionProcessorHub from the test code
TestHub testProcessorHub = TestHub.builder().build();
// Assuming you have TestErrorAction and TestEventAction stubs too
// TestErrorAction testErrorAction = new TestErrorAction();
// TestEventAction testEventAction = new TestEventAction();


// 3. Instantiate the builder and chain calls
StateMachineBuilder<TestState, TestEvent, TestTransitionKey, TestContext> builder =
    new StateMachineBuilder<>();

// 4. Provide config and components to the builder
builder.withMachineBuilderConfig(machineConfig);
builder.withTransitionProcessorHub(testProcessorHub);
// builder.withErrorAction(testErrorAction); // Add your custom error action
// builder.withEventAction(testEventAction); // Add your custom generic event action


// 5. Call build() to get the StateMachine instance
StateMachine<TestState, TestEvent, TestTransitionKey, TestContext> testStateMachine = builder.build();

// The test in StateMachineBuilderTest.java does exactly this ^^^
// Assert.assertNotNull(testStateMachine); // The assertion from the test
```

This approach is much cleaner. You prepare your configuration and components, pass them to the builder, and it handles the internal setup of the [StateMachine](04_statemachine_.md) based on those inputs.

Let's look at the `MachineBuilderConfig` structure briefly. It's a simple class holding the configuration data:

```java
// Simplified: MachineBuilderConfig.java
@AllArgsConstructor
@NoArgsConstructor
@Data // Lombok provides getters/setters etc.
public class MachineBuilderConfig<S extends State, E extends Event> {

    private String name; // Name of the machine
    private S startState; // The initial state
    private Set<S> endStates; // States where the machine can finish
    private Set<TransitionConfig<S, E>> transitionConfigs; // The list of transition rules

    // TransitionConfig holds: E causedEvent, Set<S> from, S to
}
```

You populate this `MachineBuilderConfig` (e.g., by reading a file) and pass it to `StateMachineBuilder.withMachineBuilderConfig()`.

### How the StateMachineBuilder Works Internally

The `StateMachineBuilder` itself doesn't *do* the state transitions or manage the current state. Its sole purpose is to correctly *configure* a new instance of the `StateMachine` class.

Here's a simplified view of the build process:

1.  You create the builder instance (`new StateMachineBuilder<...>()`).
2.  You call the `with...` methods (`withMachineBuilderConfig`, `withTransitionProcessorHub`, etc.). These methods simply store the provided configuration object and component instances as fields inside the `StateMachineBuilder` object.
3.  When you call the `build()` method:
    *   The builder retrieves the stored configuration and components (like `machineBuilderConfig`, `transitionProcessorHub`, `errorAction`, `eventAction`).
    *   It validates that the essential configuration (`machineBuilderConfig`) is present.
    *   It creates a *new* `StateMachine` instance, passing the machine name, start state, and the provided hubs/actions to the [StateMachine](04_statemachine_.md)'s constructor.
    *   It then iterates through the `transitionConfigs` list from the `machineBuilderConfig`. For each [TransitionConfig](03_transition_.md) rule (which defines an event, a set of 'from' states, and a 'to' state), the builder calls the appropriate methods on the newly created `StateMachine` instance to add those transition rules internally (like calling `stateMachine.onTransition(...)`).
    *   It sets the end states on the [StateMachine](04_statemachine_.md).
    *   Crucially, it calls `stateMachine.start()`, which finalizes the internal setup of the [StateMachine](04_statemachine_.md) (like validating the configuration and preparing internal maps for quick lookups).
    *   Finally, the `build()` method returns the fully configured and started `StateMachine` instance.

Here's a sequence diagram illustrating this process:

```mermaid
sequenceDiagram
    participant YourCode;
    participant StateMachineBuilder;
    participant MachineBuilderConfig;
    participant TransitionProcessorHub;
    participant ErrorAction;
    participant EventAction;
    participant StateMachine;

    YourCode->>StateMachineBuilder: new StateMachineBuilder()
    YourCode->>YourCode: Load MachineBuilderConfig
    YourCode->>YourCode: Create Hub, Actions
    YourCode->>StateMachineBuilder: withMachineBuilderConfig(config)
    YourCode->>StateMachineBuilder: withTransitionProcessorHub(hub)
    YourCode->>StateMachineBuilder: withErrorAction(errorAction)
    YourCode->>StateMachineBuilder: withEventAction(eventAction)

    YourCode->>StateMachineBuilder: build()
    StateMachineBuilder->>StateMachine: new StateMachine(name, startState, hub, errorAction, eventAction)
    StateMachine-->>StateMachineBuilder: Return new StateMachine instance
    StateMachineBuilder->>MachineBuilderConfig: Get transitionConfigs
    MachineBuilderConfig-->>StateMachineBuilder: Return Set<TransitionConfig>

    loop for each TransitionConfig in Set
        StateMachineBuilder->>StateMachine: onTransition(event, fromStates, toState)
        Note over StateMachine: StateMachine internally calls<br/>TransitionService.addTransition(...)<br/>for each fromState
    end

    StateMachineBuilder->>MachineBuilderConfig: Get endStates
    MachineBuilderConfig-->>StateMachineBuilder: Return Set<State>
    StateMachineBuilder->>StateMachine: end(endStates)

    StateMachineBuilder->>StateMachine: start()
    Note over StateMachine: StateMachine validates config<br/>and finalizes setup

    StateMachineBuilder-->>YourCode: Return configured StateMachine instance
```

Let's look at relevant snippets from `StateMachineBuilder.java` to see this in code:

```java
// Simplified: StateMachineBuilder.java

public class StateMachineBuilder<S extends State, E extends Event, K extends TransitionKey, C extends Context<S, E, K>> {

    private MachineBuilderConfig<S, E> machineBuilderConfig;
    private TransitionProcessorHub<S, E, K, C> transitionProcessorHub; // Stores the provided hub
    private ErrorAction<E, S, K, C> errorAction; // Stores the provided error action
    private EventAction<E, S, K, C> eventAction; // Stores the provided event action

    // ... constructor ...

    // Methods to provide configuration and components
    public StateMachineBuilder<S, E, K, C> withMachineBuilderConfig(MachineBuilderConfig<S, E> machineBuilderConfig){
        this.machineBuilderConfig = machineBuilderConfig;
        return this; // Returns builder for chaining
    }

    public StateMachineBuilder<S, E, K, C> withTransitionProcessorHub(TransitionProcessorHub<S, E, K, C> transitionProcessorHub){
        this.transitionProcessorHub = transitionProcessorHub;
        return this;
    }

    public StateMachineBuilder<S, E, K, C> withErrorAction(ErrorAction<E, S, K, C> errorAction) {
        this.errorAction = errorAction;
        return this;
    }

    public StateMachineBuilder<S, E, K, C> withEventAction(EventAction<E, S, K, C> eventAction){
        this.eventAction = eventAction;
        return this;
    }

    // The build method orchestrates the creation and configuration
    public StateMachine<S,E,K,C> build(){
        // 1. Basic validation
        Preconditions.checkNotNull(machineBuilderConfig, "Machine Builder Config can't be null");

        // Get config details
        final var startState = machineBuilderConfig.getStartState();
        final var endStates = machineBuilderConfig.getEndStates();
        final var transitionConfigs = machineBuilderConfig.getTransitionConfigs();

        // 2. Create the actual StateMachine instance
        // Passes the provided hub/actions to the StateMachine constructor
        this.stateMachine = new StateMachine<>(machineBuilderConfig.getName(),
                startState, transitionProcessorHub, errorAction, eventAction); // ErrorAction & EventAction are passed here

        // 3. Add transitions based on config
        transitionConfigs.forEach(transitionConfig ->
            // For each config, add transitions. Note: TransitionConfig has a SET of 'from' states,
            // but StateMachine.onTransition expects a single from state.
            // The builder implicitly handles mapping from config to actual transitions.
            // Let's show the actual StateMachine.onTransition signature for clarity:
            // StateMachine.onTransition(final E event, final S from, final S to)
            // A TransitionConfig like { event, from: [S1, S2], to: S3 }
            // results in TWO calls: onTransition(event, S1, S3) and onTransition(event, S2, S3)
            // The builder iterates the 'from' set within the TransitionConfig:
            transitionConfig.getFrom().forEach(fromState ->
                 stateMachine.onTransition(transitionConfig.getCausedEvent(), fromState, transitionConfig.getTo())
            ) // Simplified loop based on how config implies transitions
        );

        // 4. Set end states
        this.stateMachine.end(endStates);

        // 5. Finalize and start the machine
        this.stateMachine.start(); // This is important!

        // 6. Return the ready machine
        return stateMachine;
    }
}
```

This code shows how the `build()` method uses the stored `machineBuilderConfig` and the provided action/processor instances to create and configure the internal `StateMachine` object. It takes the declarative definition from the configuration and translates it into method calls on the `StateMachine` instance to set up its internal state engine and action handlers.

The `StateMachineBuilder` acts as an intermediary, simplifying the setup process, especially when your State Machine's complexity is defined externally.

### Conclusion

In this chapter, we learned about the **StateMachineBuilder**. It's a crucial tool in `easy-fsm` that allows you to easily construct and configure a `StateMachine` instance, particularly useful when defining your State Machine's structure from an external configuration source like JSON. By using the builder, you provide your configuration and custom actions/processors, and the builder handles the process of assembling and starting the final `StateMachine` object for you.

Now that we know how to build a `StateMachine`, how do we manage multiple machines or access a built machine instance from different parts of our application?

In the [next chapter](09_statemachineregistry_.md), we will explore the **StateMachineRegistry**, which helps you manage and retrieve your configured State Machines.

[Next Chapter: StateMachineRegistry](09_statemachineregistry_.md)
