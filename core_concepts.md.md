# Core Concepts of DalekAPI

Understanding these core concepts will help you effectively use the DalekAPI to create and manage custom Dalek entities.

## `AbstractDalekEntity`

`AbstractDalekEntity` is the foundational abstract class for all Dalek entities within the DalekAPI. Any custom Dalek you create should extend this class. It provides:

*   **Inherited AI and Logic**: Your custom Dalek will automatically inherit the complex AI behaviors, movement patterns, and targeting logic defined in `AbstractDalekEntity`.
*   **Sound Integration**: It includes methods for handling ambient, hurt, and death sounds, which are linked to the `DalekSoundEvents` utility class.
*   **Attribute Management**: It provides a `createAttributes()` method to define the default health, movement speed, attack damage, and other attributes for your Dalek.
*   **Ranged Attack Capability**: Implements `RangedAttackMob`, allowing for ranged attacks (e.g., Dalek gunstick fire).

By extending `AbstractDalekEntity`, you gain access to a robust set of pre-built functionalities, significantly reducing the amount of boilerplate code you need to write.

## `DalekRegistryFactory`

The `DalekRegistryFactory` is a crucial utility for registering your custom Dalek entities and their associated visual renderers with Minecraft Forge. It streamlines the registration process, which can otherwise be complex.

Key functions of `DalekRegistryFactory`:

*   **Entity Registration**: The `registerDalek()` method allows you to register your custom Dalek entity type with a unique name, an entity factory (which tells Forge how to create instances of your Dalek), and the path to its texture file.
*   **Renderer Registration**: It automatically handles the registration of a `BaseDalekRenderer` for your custom Dalek, ensuring it is correctly rendered in the game with its specified texture.
*   **Mod ID Integration**: It takes your mod ID during initialization, ensuring that all registered assets (entities, textures) are correctly associated with your mod.

Using `DalekRegistryFactory` simplifies the integration of your custom Daleks into the game world, making them spawnable and visible.

## `DalekapiMod`

`DalekapiMod` is the main entry point and central hub for the DalekAPI. It handles the core initialization and provides essential services for inter-mod communication and server-side task management.

Its primary responsibilities include:

*   **Mod Initialization**: It registers itself with the MinecraftForge event bus, allowing it to listen for and respond to various game events.
*   **Network Communication**: It sets up a `SimpleChannel` for network messages, enabling custom packets to be sent and received between the client and server. The `addNetworkMessage()` method is provided for registering your own custom network messages.
*   **Server Work Queue**: It offers a `queueServerWork()` method, which is vital for safely executing tasks on the server's main thread, preventing concurrency issues.

While you typically won't directly interact with `DalekapiMod` for basic Dalek creation, its presence is fundamental for the API's functionality, especially for advanced features like custom network interactions.

