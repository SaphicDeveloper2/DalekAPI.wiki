# DalekAPI Reference

This section provides a detailed technical reference for the public classes, methods, and fields available in the DalekAPI.

## Package: `net.sapphic.dalekapi`

### Class: `DalekapiMod`

Main entry point for the DalekAPI, handling initialization, network communication, and server-side task queuing.

#### Fields

*   `public static final Logger LOGGER`
    *   Logger instance for DalekAPI.
*   `public static final String MODID`
    *   The mod ID for DalekAPI: "dalekapi".
*   `private static final String PROTOCOL_VERSION`
    *   Network protocol version: "1".
*   `private static final SimpleChannel PACKET_HANDLER`
    *   Handles network messages.
*   `private static int messageID`
    *   Counter for network message IDs.
*   `private static final Collection<AbstractMap.SimpleEntry<Runnable, Integer>> workQueue`
    *   Queue for server-side tasks.

#### Constructors

*   `public DalekapiMod()`
    *   Registers the mod with MinecraftForge event buses.

#### Methods

*   `public static <T> void addNetworkMessage(Class<T> messageType, BiConsumer<T, FriendlyByteBuf> encoder, Function<FriendlyByteBuf, T> decoder, BiConsumer<T, NetworkEvent.Context> messageConsumer)`
    *   Registers a new network message type.
    *   `messageType`: Class of the message.
    *   `encoder`: Encodes message to `FriendlyByteBuf`.
    *   `decoder`: Decodes `FriendlyByteBuf` to message object.
    *   `messageConsumer`: Consumes message and network context.
*   `public static void queueServerWork(int tick, Runnable action)`
    *   Queues a `Runnable` to be executed on the server thread after `tick`s.
    *   `tick`: Delay in ticks.
    *   `action`: Task to execute.

## Package: `wcore.sapphic.ai`

### Class: `AbstractDalekEntity`

Abstract base class for all Dalek entities, providing core AI, attributes, and behaviors.

#### Fields

*   `private static final Logger LOGGER`
    *   Logger instance for `AbstractDalekEntity`.

#### Constructors

*   `public AbstractDalekEntity(EntityType<? extends Monster> type, Level level)`
    *   Constructs a new `AbstractDalekEntity`.
    *   `type`: The `EntityType` of the Dalek.
    *   `level`: The `Level` the Dalek is in.

#### Methods

*   `protected void registerGoals()`
    *   Defines the Dalek's AI goals (attacks, movement, targeting).
*   `public static AttributeSupplier.Builder createAttributes()`
    *   Returns default attributes for a Dalek (MAX_HEALTH, MOVEMENT_SPEED, ATTACK_DAMAGE, FOLLOW_RANGE).
*   `protected SoundEvent getAmbientSound()`
    *   Returns the ambient sound event (`DalekSoundEvents.DALEK_AMBIENT`).
*   `protected SoundEvent getHurtSound(DamageSource damageSourceIn)`
    *   Returns the hurt sound event (`DalekSoundEvents.DALEK_HURT`).
*   `protected SoundEvent getDeathSound()`
    *   Returns the death sound event (`DalekSoundEvents.DALEK_DEATH`).
*   `public void performRangedAttack(LivingEntity target, float distanceFactor)`
    *   Handles the Dalek's ranged attack behavior.

## Package: `wcore.sapphic.entities`

### Class: `DalekRegistryFactory`

Utility for registering Dalek entity types and their renderers.

#### Fields

*   `private static DeferredRegister<EntityType<?>> entityTypeRegister`
    *   Registers new entity types.
*   `private static String modid`
    *   The mod ID for registration.
*   `private static final Map<Supplier<EntityType<? extends Mob>>, ResourceLocation> RENDERER_REGISTRY_MAP`
    *   Maps entity type suppliers to texture locations for renderers.

#### Constructors

*   `public DalekRegistryFactory(String modId)`
    *   Constructs a new `DalekRegistryFactory`.
    *   `modId`: The unique ID of your mod.

#### Methods

*   `public static <T extends Mob> RegistryObject<EntityType<T>> registerDalek(String name, EntityType.EntityFactory<T> entitySupplier, String textureName)`
    *   Registers a new Dalek entity type.
    *   `name`: Unique name for the entity.
    *   `entitySupplier`: Factory to create entity instances.
    *   `textureName`: Texture file name (e.g., "supreme_dalek.png").
*   `public void register(IEventBus modEventBus)`
    *   Registers the entity type register with the mod event bus.
*   `public static void onRegisterRenderers(final EntityRenderersEvent.RegisterRenderers event)`
    *   Event handler to register renderers for all Dalek entities.

### Class: `ExampleDalekEntity`

Concrete example implementation of `AbstractDalekEntity`.

#### Constructors

*   `public ExampleDalekEntity(EntityType<? extends Monster> type, Level level)`
    *   Constructs a new `ExampleDalekEntity`.
    *   `type`: The `EntityType` of the Dalek.
    *   `level`: The `Level` the Dalek is in.

#### Methods

*   `public static AttributeSupplier.Builder createAttributes()`
    *   Returns specific attributes for `ExampleDalekEntity`.

## Package: `wcore.sapphic.events`

### Class: `DalekSoundEvents`

Utility for providing references to Dalek sound events.

#### Fields

*   `public static final SoundEvent DALEK_AMBIENT`
    *   Ambient sound event for Daleks.
*   `public static final SoundEvent DALEK_HURT`
    *   Hurt sound event for Daleks.
*   `public static final SoundEvent DALEK_DEATH`
    *   Death sound event for Daleks.
*   `public static final SoundEvent DALEK_EXTERMINATE`
    *   "Exterminate!" sound event for Daleks.

#### Methods

*   `private static SoundEvent createExisting(String soundName)`
    *   Helper to create `SoundEvent` from existing sounds in "teabs_doctor_who_mod".
    *   `soundName`: Name of the sound event (e.g., "entity.dalek.ambient").


