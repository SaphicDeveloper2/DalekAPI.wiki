# `DalekSoundEvents`

`DalekSoundEvents` is a utility class that provides references to various sound events used by Dalek entities within the DalekAPI. These sound events are primarily sourced from the "Teab's Doctor Who Mod".

## Class Definition

```java
package wcore.sapphic.events;

import net.minecraft.resources.ResourceLocation;
import net.minecraft.sounds.SoundEvent;

public class DalekSoundEvents {

    private static SoundEvent createExisting(String soundName) {
        // We know the mod ID is "teabs_doctor_who_mod", so we can hard-code it.
        return SoundEvent.createVariableRangeEvent(new ResourceLocation("teabs_doctor_who_mod", soundName));
    }

    // References to the sounds from Teab's Doctor Who Mod
    public static final SoundEvent DALEK_AMBIENT = createExisting("entity.dalek.ambient");
    public static final SoundEvent DALEK_HURT = createExisting("entity.dalek.hurt");
    public static final SoundEvent DALEK_DEATH = createExisting("entity.dalek.death");
    public static final SoundEvent DALEK_EXTERMINATE = createExisting("entity.dalek.exterminate");
}
```

## Methods

### `createExisting(String soundName)`

A private helper method that creates a `SoundEvent` from an existing sound registered in the "teabs_doctor_who_mod". It constructs a `ResourceLocation` using the hardcoded mod ID "teabs_doctor_who_mod" and the provided `soundName`.

*   `soundName`: The name of the sound event (e.g., "entity.dalek.ambient").

## Fields

*   `DALEK_AMBIENT`: A `SoundEvent` for the ambient sounds of a Dalek.
*   `DALEK_HURT`: A `SoundEvent` for the sound a Dalek makes when hurt.
*   `DALEK_DEATH`: A `SoundEvent` for the sound a Dalek makes upon death.
*   `DALEK_EXTERMINATE`: A `SoundEvent` for the iconic "Exterminate!" sound of a Dalek.

