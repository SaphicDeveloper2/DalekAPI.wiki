# `ExampleDalekEntity`

`ExampleDalekEntity` is a concrete implementation of `AbstractDalekEntity`, serving as a basic example of how to create a custom Dalek within the DalekAPI. It demonstrates the minimal requirements for a functional Dalek entity.

## Class Definition

```java
package wcore.sapphic.entities;

import net.minecraft.world.entity.EntityType;
import net.minecraft.world.entity.ai.attributes.AttributeSupplier;
import net.minecraft.world.entity.ai.attributes.Attributes;
import net.minecraft.world.entity.monster.Monster;
import net.minecraft.world.level.Level;
import wcore.sapphic.ai.AbstractDalekEntity;

public class ExampleDalekEntity extends AbstractDalekEntity {

    public ExampleDalekEntity(EntityType<? extends Monster> type, Level level) {
        super(type, level);
    }

    public static AttributeSupplier.Builder createAttributes() {
        return Monster.createMonsterAttributes()
                .add(Attributes.MAX_HEALTH, 100.0D)
                .add(Attributes.MOVEMENT_SPEED, 0.18D)
                .add(Attributes.KNOCKBACK_RESISTANCE, 1.0D)
                .add(Attributes.FOLLOW_RANGE, 24.0D)
                .add(Attributes.ATTACK_DAMAGE, 5.0D);
    }
}
```

## Constructor

### `ExampleDalekEntity(EntityType<? extends Monster> type, Level level)`

Constructs a new `ExampleDalekEntity`.

*   `type`: The `EntityType` of the Dalek.
*   `level`: The `Level` (world) the Dalek is in.

## Methods

### `createAttributes()`

Returns an `AttributeSupplier.Builder` with the specific attributes for the `ExampleDalekEntity`. These attributes are similar to the default Dalek attributes but can be customized for specific Dalek types.

*   `MAX_HEALTH`: 100.0D
*   `MOVEMENT_SPEED`: 0.18D
*   `KNOCKBACK_RESISTANCE`: 1.0D
*   `FOLLOW_RANGE`: 24.0D
*   `ATTACK_DAMAGE`: 5.0D

