Here, you'll find useful information for developers who are looking to make addons for the Create: Garnished Reworked mod.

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