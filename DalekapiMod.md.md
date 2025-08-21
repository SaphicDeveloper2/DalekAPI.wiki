# `DalekapiMod`

`DalekapiMod` is the main entry point for the DalekAPI. It handles the initialization of the API and provides core functionalities for network communication and event handling.

## Class Definition

```java
package net.sapphic.dalekapi;

import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;

import net.minecraftforge.network.simple.SimpleChannel;
import net.minecraftforge.network.NetworkRegistry;
import net.minecraftforge.network.NetworkEvent;
import net.minecraftforge.fml.util.thread.SidedThreadGroups;
import net.minecraftforge.fml.javafmlmod.FMLJavaModLoadingContext;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.eventbus.api.SubscribeEvent;
import net.minecraftforge.eventbus.api.IEventBus;
import net.minecraftforge.event.TickEvent;
import net.minecraft.resources.ResourceLocation;
import net.minecraft.network.FriendlyByteBuf;

import java.util.function.Supplier;
import java.util.function.Function;
import java.util.function.BiConsumer;
import java.util.concurrent.ConcurrentLinkedQueue;
import java.util.List;
import java.util.ArrayList;
import java.util.Collection;
import java.util.AbstractMap;

@Mod("dalekapi")
public class DalekapiMod {
    public static final Logger LOGGER = LogManager.getLogger(DalekapiMod.class);
    public static final String MODID = "dalekapi";

    public DalekapiMod() {
        // Start of user code block mod constructor
        // End of user code block mod constructor
        MinecraftForge.EVENT_BUS.register(this);
        IEventBus bus = FMLJavaModLoadingContext.get().getModEventBus();

        // Start of user code block mod init
        // End of user code block mod init
    }

    // Start of user code block mod methods
    // End of user code block mod methods
    private static final String PROTOCOL_VERSION = "1";
    private static final SimpleChannel PACKET_HANDLER = NetworkRegistry.newSimpleChannel(
            new ResourceLocation(MODID, MODID), () -> PROTOCOL_VERSION, PROTOCOL_VERSION::equals, PROTOCOL_VERSION::equals);

    private static int messageID = 0;

    public static <T> void addNetworkMessage(Class<T> messageType, BiConsumer<T, FriendlyByteBuf> encoder,
                                           Function<FriendlyByteBuf, T> decoder, BiConsumer<T, NetworkEvent.Context> messageConsumer) {
        PACKET_HANDLER.registerMessage(messageID, messageType, encoder, decoder, messageConsumer);
        messageID++;
    }

    private static final Collection<AbstractMap.SimpleEntry<Runnable, Integer>> workQueue = new ConcurrentLinkedQueue<>();

    public static void queueServerWork(int tick, Runnable action) {
        if (Thread.currentThread().getThreadGroup() == SidedThreadGroups.SERVER) {
            workQueue.add(new AbstractMap.SimpleEntry<>(action, tick));
        }
    }
}
```

## Fields

*   `LOGGER`: A `Logger` instance for logging messages related to the DalekAPI.
*   `MODID`: A `String` constant representing the mod ID, which is "dalekapi".
*   `PROTOCOL_VERSION`: A `String` constant defining the network protocol version, currently "1".
*   `PACKET_HANDLER`: A `SimpleChannel` instance used for handling network messages within the API.
*   `messageID`: An `int` used to assign unique IDs to network messages.
*   `workQueue`: A `Collection` of `AbstractMap.SimpleEntry` objects, used to queue server-side work.

## Constructor

### `DalekapiMod()`

The constructor registers the `DalekapiMod` instance to the MinecraftForge event bus and the mod event bus, allowing it to receive and process events.

## Methods

### `addNetworkMessage(Class<T> messageType, BiConsumer<T, FriendlyByteBuf> encoder, Function<FriendlyByteBuf, T> decoder, BiConsumer<T, NetworkEvent.Context> messageConsumer)`

Registers a new network message type with the API's packet handler. This method is crucial for defining custom network packets for inter-mod communication.

*   `messageType`: The class of the message.
*   `encoder`: A `BiConsumer` that encodes the message into a `FriendlyByteBuf`.
*   `decoder`: A `Function` that decodes a `FriendlyByteBuf` into a message object.
*   `messageConsumer`: A `BiConsumer` that consumes the message and its network context.

### `queueServerWork(int tick, Runnable action)`

Queues a `Runnable` action to be executed on the server thread after a specified number of ticks. This is useful for deferring tasks to the server's main thread.

*   `tick`: The number of ticks after which the action should be executed.
*   `action`: The `Runnable` action to be executed.

