# `AbstractDalekEntity`

`AbstractDalekEntity` is an abstract class that serves as the base for all Dalek entities within the DalekAPI. It extends Minecraft's `Monster` class and implements `RangedAttackMob`, providing foundational AI, attributes, and behaviors common to all Daleks.

## Class Definition

```java
package wcore.sapphic.ai;

// Import necessary classes
import net.minecraft.sounds.SoundEvent;
import net.minecraft.world.damagesource.DamageSource;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.entity.Mob;
import net.minecraft.world.entity.ai.attributes.AttributeSupplier;
import net.minecraft.world.entity.ai.attributes.Attributes;
import net.minecraft.world.entity.ai.goal.*;
import net.minecraft.world.entity.ai.goal.target.HurtByTargetGoal;
import net.minecraft.world.entity.ai.goal.target.NearestAttackableTargetGoal;
import net.minecraft.world.entity.monster.Monster;
import net.minecraft.world.entity.monster.RangedAttackMob;
import net.minecraft.world.entity.npc.Villager;
import net.minecraft.world.entity.player.Player;
import net.minecraft.world.level.Level;
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
import org.teabsdoctorwhomod.entity.DalekGunstickProjectileEntity;
import org.jetbrains.annotations.NotNull;
import wcore.sapphic.events.DalekSoundEvents; // Import the new sound helper class

public abstract class AbstractDalekEntity extends Monster implements RangedAttackMob {

    private static final Logger LOGGER = LogManager.getLogger();

    public AbstractDalekEntity(EntityType<? extends Monster> type, Level level) {
        super(type, level);
        this.setMaxUpStep(1.5F);
    }

    @Override
    protected void registerGoals() {
        super.registerGoals();

        // --- GOAL SELECTOR (Actions) ---
        this.goalSelector.addGoal(1, new RangedAttackGoal(this, 1.25D, 5, 10.0F) {
            @Override
            public boolean canContinueToUse() {
                return this.canUse();
            }
        });
        this.goalSelector.addGoal(2, new MeleeAttackGoal(this, 1.2, false)); // Priority changed from 1 to 2

        @Override
        protected double getAttackReachSqr(LivingEntity entity) {
            return (this.mob.getBbWidth() * this.mob.getBbWidth() + entity.getBbWidth());
        }

        this.goalSelector.addGoal(15, new WaterAvoidingRandomStrollGoal(this, 0.8));
        this.goalSelector.addGoal(16, new RandomLookAroundGoal(this));
        this.goalSelector.addGoal(17, new FloatGoal(this));

        // --- TARGET SELECTOR (Who to Attack) ---
        this.targetSelector.addGoal(2, new NearestAttackableTargetGoal<>(this, Player.class, true, true));
        this.targetSelector.addGoal(9, new NearestAttackableTargetGoal<>(this, Villager.class, true, true));

        // Target all custom entities from the Doctor Who mod using reflection
        // (Code omitted for brevity)
    }

    public static AttributeSupplier.Builder createAttributes() {
        return Monster.createMonsterAttributes()
                .add(Attributes.MAX_HEALTH, 100.0D)
                .add(Attributes.MOVEMENT_SPEED, 0.25D)
                .add(Attributes.ATTACK_DAMAGE, 8.0D)
                .add(Attributes.FOLLOW_RANGE, 48.0D);
    }

    @Override
    protected SoundEvent getAmbientSound() {
        return DalekSoundEvents.DALEK_AMBIENT.get();
    }

    @Override
    protected SoundEvent getHurtSound(DamageSource damageSourceIn) {
        return DalekSoundEvents.DALEK_HURT.get();
    }

    @Override
    protected SoundEvent getDeathSound() {
        return DalekSoundEvents.DALEK_DEATH.get();
    }

    @Override
    public void performRangedAttack(LivingEntity target, float distanceFactor) {
        // Code omitted for brevity
    }
}
```

## Fields

*   `LOGGER`: A `Logger` instance for logging messages specific to `AbstractDalekEntity`.

## Constructor

### `AbstractDalekEntity(EntityType<? extends Monster> type, Level level)`

Constructs a new `AbstractDalekEntity`.

*   `type`: The `EntityType` of the Dalek.
*   `level`: The `Level` (world) the Dalek is in.

## Methods

### `registerGoals()`

Overrides the default `registerGoals()` method to define the Dalek's AI behavior. This includes:

*   **Actions**: Ranged attacks, melee attacks, water-avoiding random strolls, random look around, and floating.
*   **Targeting**: Prioritizes attacking players and villagers. It also includes logic to target custom entities from the Doctor Who mod (though the specific reflection code is omitted for brevity).

### `createAttributes()`

Returns an `AttributeSupplier.Builder` with the default attributes for a Dalek. These include:

*   `MAX_HEALTH`: 100.0D
*   `MOVEMENT_SPEED`: 0.25D
*   `ATTACK_DAMAGE`: 8.0D
*   `FOLLOW_RANGE`: 48.0D

### `getAmbientSound()`

Returns the ambient sound event for the Dalek, which is `DalekSoundEvents.DALEK_AMBIENT`.

### `getHurtSound(DamageSource damageSourceIn)`

Returns the hurt sound event for the Dalek, which is `DalekSoundEvents.DALEK_HURT`.

### `getDeathSound()`

Returns the death sound event for the Dalek, which is `DalekSoundEvents.DALEK_DEATH`.

### `performRangedAttack(LivingEntity target, float distanceFactor)`

Handles the Dalek's ranged attack behavior. (Specific implementation details are omitted for brevity in the provided code.)

