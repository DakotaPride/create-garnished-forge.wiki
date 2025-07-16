Here, you'll find useful information for developers who are looking to make addons for the Create: Garnished Reworked mod.

## Adding Custom Fan Processing Entity Conversions

**This content is not yet available for download or for developers**

Within the `CreateGarnishedUtils` class, you'll find some helpful methods that allow you to create custom entity conversions utilising fan processing types.

```
    public static <T extends LivingEntity> void hauntingEntityConversion(Level level, Entity entity, EntityType<T> convertingTo) {
        createFanProcessingEntityConversion(level, entity, convertingTo, "Haunting");
    }
    
    public static <T extends LivingEntity> void washingEntityConversion(Level level, Entity entity, EntityType<T> convertingTo) {
        createFanProcessingEntityConversion(level, entity, convertingTo, "Washing");
    }
    
    public static <T extends LivingEntity> void smokingEntityConversion(Level level, Entity entity, EntityType<T> convertingTo) {
        createFanProcessingEntityConversion(level, entity, convertingTo, "Smoking");
    }
    
    public static <T extends LivingEntity> void blastingEntityConversion(Level level, Entity entity, EntityType<T> convertingTo) {
        createFanProcessingEntityConversion(level, entity, convertingTo, "Blasting");
    }
```

These methods utilise a base method that actually does all of the work:

`<T extends LivingEntity> void createFanProcessingEntityConversion(Level level, Entity entity, EntityType<T> convertingTo, String processingType)`

These methods can then be mixin'd into the base fan processing type class, an example that's used in the mod can be found below:

```
import com.simibubi.create.content.kinetics.fan.processing.AllFanProcessingTypes;
import net.dakotapride.creategarnished.registry.CreateGarnishedConfigs;
import net.dakotapride.creategarnished.registry.CreateGarnishedUtils;
import net.minecraft.world.entity.Entity;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.level.Level;
import org.spongepowered.asm.mixin.Mixin;
import org.spongepowered.asm.mixin.injection.At;
import org.spongepowered.asm.mixin.injection.Inject;
import org.spongepowered.asm.mixin.injection.callback.CallbackInfo;

@Mixin(value = AllFanProcessingTypes.HauntingType.class, remap = false)
public class HauntingTypeMixin {
    @Inject(method = "affectEntity", at = @At("RETURN"), remap = false)
    private void affectEntity(Entity entity, Level level, CallbackInfo ci) {
        if (entity.getType() == EntityType.GUARDIAN && CreateGarnishedConfigs.server().entity.enableElderGuardianConversion.get())
            CreateGarnishedUtils.hauntingEntityConversion(level, entity, EntityType.ELDER_GUARDIAN);

        if (entity.getType() == EntityType.COW && CreateGarnishedConfigs.server().entity.enableMooshroomConversion.get())
            CreateGarnishedUtils.hauntingEntityConversion(level, entity, EntityType.MOOSHROOM);
    }
}
```

Once you've got the mixin itself created, you must add a check for the `EntityType`, this will be the "input" for the conversion. The EntityType passed in the `hauntingEntityConversion` method shown above is the resulting entity from the conversion. So, for instance, a Cow will be turned into a Mooshroom if put into the airflow of a soul campfire in front of an Encased Fan, assuming that it's enabled inside of the server -> entity config.

Of course, the "enableXConversion.get()" is optional for your mod and is really only necessary if you yourself add configuration files to your mod.

## Adding Unique Pressurised Hatchet Drops

**This content is not yet available for download or for developers**

First, let's briefly go over the basic functionality behind the Pressurised Hatchet and the MobConditions class. The Pressurised Hatchet will allow for additional items to be dropped upon defeating certain mobs. This offers both extra items and unique items to be dropped. For example, slimes have a chance to drop additional slime balls but also have a chance to drop a unique item - elastic strands.

The MobConditions class provides some helpful methods and variables for you to utilise within your own project.

`HatchetConfig config`

This variable allows you to easily access the HatchetConfig class and any values listed in there, such as the chances, max counts, disable booleans, etc.

`boolean accept(LivingEntity)`

Checks to see if the main hand item of the attacking entity - the player, more often than not - is a Pressurised Hatchet.

`void createSoundEvents(LivingEntity)`

Creates sounds upon defeating another mob with a Pressurised Hatchet. Defeating a mob without the Luck status effect will simply play the SOUL_ESCAPE sound event while defeating a mob with the Luck status effect will play both the SOUL_ESCAPE and NOTE_BLOCK_PLING sound events. The NOTE_BLOCK_PLING can be configured to not play. You won't need to reference this method if you're just adding mob drops, however.

`void createDropConditions(LivingEntity ent, EntityType<?> type, LivingEntity att, Item item, int count, int chance, DamageSource source, boolean dis)`

This method is responsible for actually adding the custom item drops, the chance for it to drop, whether or not the drop can or cannot be disabled, etc. Out of the parameters available to us, the only ones that you'll need to worry about are: type, item, count, chance, and dis.

| Parameter | Function | Acceptable Value Range |
| -------- | -------- | -------- |
| type | Pass an EntityType<?> (mob) value that you wish to add an item drop to | EntityType.ZOMBIE, EntityType.SKELETON, etc. |
| item | Pass an Item value that may drop from the mob | Items.DIAMOND, Items.EMERALD, etc. |
| count | The max count that can be dropped by the mob | 1, 2, etc. |
| chance | The chance of which the item may drop | 0 - 100 |
| dis | Pass a boolean value that will determine whether or not this drop is disabled | true, false, or parse a custom boolean value via config or other means |

The base `CreateGarnishedMobConditions` class utilises adjustable configuration values for the count, chance, and dis parameters, as shown below for the Sniffer's drop conditions:

`createDropConditions(entity, EntityType.SNIFFER, attacker, CreateGarnishedItems.SNIFFER_FLUFF.get(), config.snifferFluffMaxCount.get(), config.chanceToDropSnifferFluff.get(), source, config.disableSnifferDrops.get());`

A complete example can be seen below!

```
import net.dev.examplemod.ExampleMod;
import net.minecraft.world.damagesource.DamageSource;
import net.minecraft.world.entity.EntityType;
import net.minecraft.world.entity.LivingEntity;
import net.minecraft.world.item.Items;
import net.neoforged.fml.common.EventBusSubscriber;
import net.neoforged.neoforge.event.entity.living.LivingDeathEvent;
import net.dakotapride.creategarnished.event.hatchet.MobConditions;

public class ExampleConditions extends MobConditions {

    public static void applyConditions(LivingEntity entity, LivingEntity attacker, DamageSource source) {
        createDropConditions(entity, EntityType.WITHER, attacker, Items.WITHER_SKELETON_SKULL, 2, 40, source, false);
    }

    @EventBusSubscriber(modid = ExampleMod.ID, bus = EventBusSubscriber.Bus.GAME)
    static class ExampleConditionsEvent {
        private static void createExampleConditions(LivingDeathEvent event) {
            LivingEntity entity = event.getEntity();
            DamageSource source = event.getSource();

            if (source.getEntity() != null && source.getEntity() instanceof LivingEntity attacker && MobConditions.accept(attacker)) {
                applyConditions(entity, attacker, source);
            }
        }
    }
}
```