# Tutorials and Examples

This section provides step-by-step tutorials on how to use the DalekAPI to create custom Daleks and integrate them into your Minecraft mod.

## Tutorial: Creating Your First Dalek

This tutorial will guide you through creating a **Supreme Dalek** addon using the DalekAPI.

### Step 1: Create the Entity Class

Your new entity must extend `AbstractDalekEntity`. This provides it with the base Dalek AI and behaviors.

`SupremeDalekEntity.java`

```java
package com.youraddon.example.entity;

import net.minecraft.world.entity.EntityType;
import net.minecraft.world.entity.monster.Monster;
import net.minecraft.world.level.Level;
import wcore.sapphic.ai.AbstractDalekEntity; // <-- Import the base class

public class SupremeDalekEntity extends AbstractDalekEntity {
    public SupremeDalekEntity(EntityType<? extends Monster> type, Level level) {
        super(type, level);
    }
}
```

### Step 2: Use the Dalek Factory

Register your Dalek entity in your main mod class using the `DalekRegistryFactory`. This factory handles the necessary Forge registrations.

`YourAddonMod.java`

```java
package com.youraddon.example;

import com.youraddon.example.entity.SupremeDalekEntity;
import net.minecraft.world.entity.EntityType;
import net.minecraftforge.eventbus.api.IEventBus;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.javafmlmod.FMLJavaModLoadingContext;
import net.minecraftforge.registries.RegistryObject;
import wcore.sapphic.entities.DalekFactory;

@Mod(YourAddonMod.MODID)
public class YourAddonMod {
    public static final String MODID = "youraddon";

    // 1. Create an instance of the factory
    private static final DalekFactory DALEK_FACTORY = new DalekFactory(MODID);

    // 2. Register your Dalek Entity
    public static final RegistryObject<EntityType<SupremeDalekEntity>> SUPREME_DALEK =
            DALEK_FACTORY.registerDalek(
                    "supreme_dalek",         // The unique name for your entity
                    SupremeDalekEntity::new, // The constructor
                    "supreme_dalek.png"      // The texture file
            );

    public YourAddonMod() {
        IEventBus modEventBus = FMLJavaModLoadingContext.get().getModEventBus();

        // 3. Register the factory to the event bus
        DALEK_FACTORY.register(modEventBus);
    }
}
```

### Step 3: Register Entity Attributes

Create an event handler to assign attributes to your Dalek. This ensures it has the correct health, speed, and attack damage.

`ModEventBusEvents.java`

```java
package com.youraddon.example.events;

import com.youraddon.example.YourAddonMod;
import net.minecraftforge.event.entity.EntityAttributeCreationEvent;
import net.minecraftforge.eventbus.api.SubscribeEvent;
import net.minecraftforge.fml.common.Mod;
import wcore.sapphic.ai.AbstractDalekEntity;

@Mod.EventBusSubscriber(modid = YourAddonMod.MODID, bus = Mod.EventBusSubscriber.Bus.MOD)
public class ModEventBusEvents {

    @SubscribeEvent
    public static void onAttributeCreate(EntityAttributeCreationEvent event) {
        // Assign the default Dalek attributes
        event.put(YourAddonMod.SUPREME_DALEK.get(), AbstractDalekEntity.createAttributes().build());
    }
}
```

At this point, your Dalek is fully functional and can be spawned with:

    /summon youraddon:supreme_dalek

## Creating a Spawn Egg

To make your custom Dalek easily spawnable in-game, you can create a spawn egg for it.

### Step 1: Register the Item

Create a new item for the spawn egg and register it. You'll need to specify the Dalek entity type and the colors for the spawn egg.

`ItemInit.java`

```java
package com.youraddon.example.init;

import com.youraddon.example.YourAddonMod;
import net.minecraft.world.item.Item;
import net.minecraftforge.common.ForgeSpawnEggItem;
import net.minecraftforge.eventbus.api.IEventBus;
import net.minecraftforge.registries.DeferredRegister;
import net.minecraftforge.registries.ForgeRegistries;
import net.minecraftforge.registries.RegistryObject;

public class ItemInit {
    public static final DeferredRegister<Item> ITEMS =
            DeferredRegister.create(ForgeRegistries.ITEMS, YourAddonMod.MODID);

    public static final RegistryObject<Item> SUPREME_DALEK_SPAWN_EGG = ITEMS.register("supreme_dalek_spawn_egg",
            () -> new ForgeSpawnEggItem(
                    YourAddonMod.SUPREME_DALEK,
                    0xBFA500, // Primary color (gold)
                    0x1E1E1E, // Secondary color (black)
                    new Item.Properties()
            )
    );
    
    public static void register(IEventBus eventBus) {
        ITEMS.register(eventBus);
    }
}
```

Then call this from your mod’s constructor:

```java
ItemInit.register(modEventBus);
```

### Step 2: Add to Creative Tab

To make the spawn egg appear in the creative inventory, add it to the `SPAWN_EGGS` creative tab.

In `ModEventBusEvents.java`:

```java
import com.youraddon.example.init.ItemInit;
import net.minecraft.world.item.CreativeModeTabs;
import net.minecraftforge.event.BuildCreativeModeTabContentsEvent;

@SubscribeEvent
public static void addCreative(BuildCreativeModeTabContentsEvent event) {
    if (event.getTabKey() == CreativeModeTabs.SPAWN_EGGS) {
        event.accept(ItemInit.SUPREME_DALEK_SPAWN_EGG);
    }
}
```

### Step 3: Create Asset Files

Finally, you need to create the necessary asset files for the spawn egg.

**Item Model** Path: `assets/youraddon/models/item/supreme_dalek_spawn_egg.json`

```json
{
  "parent": "item/template_spawn_egg"
}
```

**Language File** Path: `assets/youraddon/lang/en_us.json`

```json
{
  "entity.youraddon.supreme_dalek": "Supreme Dalek",
  "item.youraddon.supreme_dalek_spawn_egg": "Supreme Dalek Spawn Egg"
}
```

🎉 Congratulations! You have now created a complete, spawnable custom Dalek with a working spawn egg.

