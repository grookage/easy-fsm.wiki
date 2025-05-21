Welcome to the final chapter of our `easy-fsm` beginner tutorial! We've journeyed from the basic building blocks ([Events](01_event_.md), [States](02_state_.md), [Transitions](03_transition_.md)), met the core [StateMachine](04_statemachine_.md) engine, learned how to carry data with the [Context](05_context_.md), added logic with [EventActions / TransitionProcessors](06_eventaction___transitionprocessor_.md), handled errors with [ErrorAction](07_erroraction_.md), and finally, discovered the convenient [StateMachineBuilder](08_statemachinebuilder_.md) for assembling a single machine.

So, you now know how to define and build *one* State Machine. But what if your application needs *several* different State Machines?

Imagine you're building a larger e-commerce system. You might have:

*   One State Machine for managing the lifecycle of an `Order` (Draft -> Placed -> Shipped -> Delivered).
*   Another State Machine for tracking `Shipments` (Created -> In Transit -> Out for Delivery -> Delivered/Failed).
*   Maybe another for managing `Payment` transactions (Initiated -> Authorized -> Captured -> Settled/Refunded).

Each of these processes needs its own `StateMachine` instance with its own set of [States](02_state_.md), [Events](01_event_.md), and [Transitions](03_transition_.md). How do you keep track of all these different machines? How do you make sure you can easily get the correct `StateMachine` instance when an `OrderEvent` occurs for an order, or a `ShipmentEvent` occurs for a shipment?

This is where the **StateMachineRegistry** comes in.

### What is a StateMachineRegistry?

The **StateMachineRegistry** is a central component responsible for managing **multiple distinct `StateMachine` instances** within your application. It acts like a library, a directory, or a central index where you can:

1.  Configure and build **multiple** State Machines at once.
2.  Store these built `StateMachine` instances.
3.  Retrieve a specific `StateMachine` instance by its unique name whenever you need it.

Instead of having to manually create and hold references to each `StateMachine` instance in different parts of your code, you configure them all with the `StateMachineRegistry` during your application's setup phase. Then, any part of your application that needs to interact with a State Machine simply asks the registry for the machine by its name.

It solves the problem of organizing and accessing different State Machine engines when you have more than one.

### Why Use the StateMachineRegistry?

*   **Centralized Management:** Define and build all your application's State Machines in one place.
*   **Easy Access:** Retrieve any configured `StateMachine` instance easily by its name from anywhere in your application.
*   **Decoupling:** Different parts of your application don't need direct references to specific `StateMachine` objects; they just need to know the machine's name and ask the registry.
*   **Simplified Bootstrapping:** Configure all your machines during application startup.

If your application uses only *one* State Machine, you might not strictly *need* the registry, but it's still a good pattern for potential future expansion. If you have two or more State Machines, the registry becomes very useful.

### How to Use the StateMachineRegistry

Using the `StateMachineRegistry` typically involves these steps:

1.  **Define Configuration for Each Machine:** Create a [MachineBuilderConfig](08_statemachinebuilder_.md) (often loaded from files) for *each* of your State Machines (Order, Shipment, Payment, etc.). Make sure each config has a unique `name`.
2.  **Create Custom Components:** Implement your custom [TransitionProcessorHub](06_eventaction___transitionprocessor_.md)s, [ErrorAction](07_erroraction_.md)s, and [EventAction](06_eventaction___transitionprocessor_.md)s for each machine where needed.
3.  **Instantiate and Configure the Registry:** Create a `StateMachineRegistry` instance. Provide the list of `MachineBuilderConfig`s. Associate the custom hubs and actions with the correct machine names using the `with...` methods.
4.  **Build the Registry:** Call the `build()` method. This tells the registry to use the [StateMachineBuilder](08_statemachinebuilder_.md) internally to build *each* configured machine and store it.
5.  **Retrieve and Use Machines:** Later, whenever you need to trigger an event on a specific type of State Machine, get the instance from the registry using `getMachine(name)` and then call `fire()` on it.

Let's look at an example based on the provided `StateMachineRegistryTest.java`. It configures and builds two simple test machines (`testMachine` and `testMachine2`) using separate config files.

```java
// Based on StateMachineRegistryTest.java -> testHub() method

import com.fasterxml.jackson.core.type.TypeReference;
import com.grookage.fsm.core.config.MachineBuilderConfig;
import com.grookage.fsm.core.helpers.ResourceHelper; // Helper to load config from JSON
import com.grookage.fsm.core.stubs.TestEvent;
import com.grookage.fsm.core.stubs.TestHub; // A stub TransitionProcessorHub
import com.grookage.fsm.core.stubs.TestState;
import com.grookage.fsm.core.StateMachineRegistry;
import java.util.List;

// Assuming you have TestContext, TestTransitionKey defined as before

// 1. Define Configuration for Each Machine (loading from JSON files)
// stateMachine.json config has name: "TEST_MACHINE"
final var machineConfig1 = ResourceHelper.getResource(
    "stateMachine.json",
    new TypeReference<MachineBuilderConfig<TestState, TestEvent>>() {}
);

// stateMachine2.json config has name: "TEST_MACHINE2"
final var machineConfig2 = ResourceHelper.getResource(
    "stateMachine2.json",
    new TypeReference<MachineBuilderConfig<TestState, TestEvent>>() {}
);

// 2. Create Custom Components (e.g., a hub for each machine)
// In a real app, these would be your PlaceOrderProcessorHub, ShipmentProcessorHub, etc.
TestHub hubForMachine1 = TestHub.builder().build();
TestHub hubForMachine2 = TestHub.builder().build();
// You'd also create your ErrorActions and EventActions here

// 3. Instantiate and Configure the Registry
StateMachineRegistry registry = new StateMachineRegistry()
    .withMachineBuilderConfigs(List.of(machineConfig1, machineConfig2)) // Provide configs for ALL machines
    // Link the hubs/actions to the machine names defined in the configs
    .withHub(machineConfig1.getName(), hubForMachine1)
    .withHub(machineConfig2.getName(), hubForMachine2);
    // .withErrorAction(machineConfig1.getName(), yourErrorActionForMachine1)
    // .withEventAction(machineConfig2.getName(), yourEventActionForMachine2)
    // ... add other actions/hubs for other machines

// 4. Build the Registry (and all the machines within it)
StateMachineRegistry builtRegistry = registry.build(); // The build method returns the registry itself

// Now, the registry holds instances of StateMachine for "TEST_MACHINE" and "TEST_MACHINE2"

// 5. Retrieve and Use Machines later
// Example: Getting the first machine
StateMachine<TestState, TestEvent, ?, ?> testMachine = builtRegistry.getMachine("testMachine").orElse(null); // Name is case-insensitive

// Example: Getting the second machine
StateMachine<TestState, TestEvent, ?, ?> testMachine2 = builtRegistry.getMachine("testMachine2").orElse(null);

// You can now use testMachine and testMachine2 by calling their fire() methods
// E.g., testMachine.fire(someTestContextForMachine1);

// Assertions from the test to confirm retrieval worked
// Assert.assertNotNull(testMachine); // Would pass if machine exists
// Assert.assertNotNull(testMachine2); // Would pass if machine exists
// Assert.assertTrue(builtRegistry.getMachine("nonExistentMachine").isEmpty()); // Would pass
```

This code snippet shows how you list all your machine configurations and associate specific custom components (like `TestHub`) with the machines by their name (`machineConfig1.getName()`). The `build()` method then processes this entire list and makes the resulting `StateMachine` instances available via `getMachine()`.

Notice that `getMachine()` returns an `Optional<StateMachine>`, which is good practice as the requested machine might not exist in the registry. The generic types `<TestState, TestEvent, ?, ?>` use wildcards because the specific `TransitionKey` and `Context` types are tied to how the machine was built, and the registry stores machines in a non-generic `Map<String, StateMachine>`. You would typically cast the retrieved `StateMachine` to its specific type if needed, or design your code to work with the generic `StateMachine` interface if possible.

### How the StateMachineRegistry Works Internally

The `StateMachineRegistry` is essentially a manager for a collection of `StateMachine` instances.

Here's a look at its core components and process:

1.  **Internal Storage:** It uses `Map<String, StateMachine> machineRegistry` to store the built `StateMachine` instances, keyed by their name (case-insensitive). It also temporarily stores the provided `MachineBuilderConfig`s and associated hubs/actions in other maps/lists until `build()` is called.
2.  **Configuration Input:** The `withMachineBuilderConfigs()`, `withHub()`, `withErrorAction()`, and `withEventAction()` methods store the configuration data and component instances you provide.
3.  **Building (the `build()` method):**
    *   It iterates through the list of `machineBuilderConfigs`.
    *   For *each* `machineBuilderConfig` in the list:
        *   It looks up the associated `TransitionProcessorHub`, `ErrorAction`, and `EventAction` from its internal temporary maps using the machine's name from the config.
        *   It instantiates a **new [StateMachineBuilder](08_statemachinebuilder_.md)**.
        *   It passes the current `machineBuilderConfig` and the looked-up hub/actions to this builder instance using the builder's `with...` methods.
        *   It calls `builder.build()` to get a fully configured and started `StateMachine` instance for that specific machine.
        *   It stores this newly built `StateMachine` instance in its main `machineRegistry` map, using the machine's name as the key.
    *   After processing all configurations, it returns the `StateMachineRegistry` instance itself, which now contains all the built machines.
4.  **Retrieval (`getMachine()`):** This method simply looks up the requested machine name (converting it to uppercase for consistency) in the internal `machineRegistry` map and returns the corresponding `StateMachine` instance wrapped in an `Optional`.

Here is a sequence diagram illustrating the `build()` process of the `StateMachineRegistry`:

```mermaid
sequenceDiagram
    participant YourCode;
    participant StateMachineRegistry;
    participant List<MachineBuilderConfig>;
    participant Map<Hubs/Actions>;
    participant StateMachineBuilder;
    participant StateMachine;

    YourCode->>StateMachineRegistry: new StateMachineRegistry()
    YourCode->>StateMachineRegistry: withMachineBuilderConfigs(...)
    YourCode->>StateMachineRegistry: withHub("Machine1", hub1)
    YourCode->>StateMachineRegistry: withHub("Machine2", hub2)
    YourCode->>StateMachineRegistry: build()

    StateMachineRegistry->>List<MachineBuilderConfig>: Get configs
    List<MachineBuilderConfig>-->>StateMachineRegistry: Return [config1, config2]

    loop for each config (e.g., config1 for Machine1)
        StateMachineRegistry->>Map<Hubs/Actions>: Lookup hub/actions by name ("Machine1")
        Map<Hubs/Actions>-->>StateMachineRegistry: Return hub1, error1, event1
        StateMachineRegistry->>StateMachineBuilder: new StateMachineBuilder()
        StateMachineRegistry->>StateMachineBuilder: withMachineBuilderConfig(config1)
        StateMachineRegistry->>StateMachineBuilder: withTransitionProcessorHub(hub1)
        StateMachineRegistry->>StateMachineBuilder: withErrorAction(error1)
        StateMachineRegistry->>StateMachineBuilder: withEventAction(event1)
        StateMachineRegistry->>StateMachineBuilder: build()
        StateMachineBuilder-->>StateMachine: Return configured Machine1 instance
        StateMachine-->>StateMachineRegistry: Machine1 instance
        StateMachineRegistry->>StateMachineRegistry: Store Machine1 in map ("MACHINE1" -> instance)
    end

    Note over StateMachineRegistry: Repeats for config2 (Machine2)...

    StateMachineRegistry-->>YourCode: Return built StateMachineRegistry
```

This diagram shows that the registry delegates the actual building of each individual machine to the [StateMachineBuilder](08_statemachinebuilder_.md), but it manages the overall process and the collection of the resulting machines.

Let's look at key snippets from `StateMachineRegistry.java`:

```java
// Simplified: StateMachineRegistry.java

public class StateMachineRegistry {

    // Map to hold the final StateMachine instances, key is the machine name
    private Map<String, StateMachine> machineRegistry = new ConcurrentHashMap<>();

    // Temporary storage for configuration and components until build() is called
    private List<MachineBuilderConfig> machineBuilderConfigs = new ArrayList<>();
    private Map<String, ErrorAction> errorRegistry = new ConcurrentHashMap<>();
    private Map<String, EventAction> eventRegistry = new ConcurrentHashMap<>();
    private Map<String, TransitionProcessorHub> hubs = new ConcurrentHashMap<>();

    // Methods to provide configs and components during setup
    public StateMachineRegistry withMachineBuilderConfigs(List<MachineBuilderConfig> machineBuilderConfigs) {
        this.machineBuilderConfigs = machineBuilderConfigs;
        return this;
    }

    public StateMachineRegistry withHub(final String machineName, TransitionProcessorHub transitionProcessorHub){
        hubs.putIfAbsent(machineName.toUpperCase(Locale.ROOT), transitionProcessorHub);
        return this;
    }
    // ... withEventAction and withErrorAction methods are similar ...


    // The core build method
    public StateMachineRegistry build() {
        Preconditions.checkArgument(null != machineBuilderConfigs && !machineBuilderConfigs.isEmpty(),
                "Machine Builder Configs can't be null or empty");

        // Iterate through each machine's configuration
        machineBuilderConfigs.forEach(machineBuilderConfig -> {
            // 1. Get the machine name (used for lookup)
            String machineName = machineBuilderConfig.getName().toUpperCase(Locale.ROOT);

            // 2. Get the associated hub and actions (if any)
            TransitionProcessorHub hub = hubs.get(machineName);
            ErrorAction errorAction = errorRegistry.get(machineName);
            EventAction eventAction = eventRegistry.get(machineName);

            // 3. Use the StateMachineBuilder to build THIS specific machine
            final var stateMachine = new StateMachineBuilder<>()
                    .withMachineBuilderConfig(machineBuilderConfig) // Pass this config
                    .withTransitionProcessorHub(hub) // Pass the looked-up components
                    .withErrorAction(errorAction)
                    .withEventAction(eventAction)
                    .build(); // Build ONE machine

            // 4. Store the built machine in the main registry map
            machineRegistry.putIfAbsent(machineName, stateMachine);
        });

        // Return the registry instance containing all built machines
        return this;
    }

    // Method to retrieve a built machine
    public Optional<StateMachine> getMachine(final String name) {
        return Optional.ofNullable(machineRegistry.get(name.toUpperCase(Locale.ROOT)));
    }
}
```

This code snippet clearly shows the internal map, the methods for input, and the `build()` method looping through configurations, using the [StateMachineBuilder](08_statemachinebuilder_.md) for each, and populating the final `machineRegistry` map. The `getMachine()` method provides the simple lookup mechanism.

### Analogy Recap

*   **StateMachineRegistry:** The central library or directory.
*   **StateMachine:** The individual books or files in the library.
*   **MachineBuilderConfig:** The metadata or description of each book needed for printing (building).
*   **TransitionProcessorHub/Actions:** Specific instructions or appendices that belong with certain books.
*   **StateMachineBuilder:** The printing press that takes a book description (config) and instructions (hub/actions) and produces a physical book (StateMachine instance).

You give the library (`StateMachineRegistry`) all the descriptions (`MachineBuilderConfig`s) and instructions (`hubs`/`actions`) for the books you want. When you call `build()`, the library uses the printing press (`StateMachineBuilder`) to create each book and organizes them on the shelves (`machineRegistry`). Later, you can go to the library and ask for a book by its title (`getMachine(name)`).

### Conclusion

In this final chapter, we introduced the **StateMachineRegistry**. We learned that it's the component you use in `easy-fsm` to manage and provide access to multiple `StateMachine` instances within your application. It streamlines the process of configuring and building several machines by leveraging the [StateMachineBuilder](08_statemachinebuilder_.md) internally and provides a simple `getMachine()` method to retrieve them by name. This centralized approach is particularly valuable in applications that use State Machines to model different, independent processes.

This concludes our beginner tutorial for `easy-fsm`. You now have a foundational understanding of its core concepts: [Events](01_event_.md), [States](02_state_.md), [Transitions](03_transition_.md), [Context](05_context_.md), [Actions](06_eventaction___transitionprocessor_.md), [Error Handling](07_erroraction_.md), the [StateMachine](04_statemachine_.md) engine, the [StateMachineBuilder](08_statemachinebuilder_.md) for building, and the `StateMachineRegistry` for managing multiple machines. You're ready to start modeling your own application's processes using `easy-fsm`!
