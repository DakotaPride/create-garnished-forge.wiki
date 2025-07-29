Here, you'll find useful information for developers who are looking to make addons for the Create: Garnished Reworked mod.

## Adding Create: Garnished Reworked as a Dependency to Your Project

**Work in progress, you may experience errors when attempting to load**

Some of these values may already be present in your gradle.properties and build.gradle files. If they are already present, do not assign duplicates or add duplicate repositories or dependencies.

Add to your `gradle.properties` file (this is technically optional, but will make it easier to reference this value in other files as well)
```
minecraft_version=1.21.1
patchouli_version=87
patchouli_minecraft_version=1.21
create_garnished_reworked_version=0.1.4.9.2
```

Add to your `build.gradle` file
```
repositories {
    // For Patchouli dependency
    maven { url 'https://maven.blamejared.com' }
    // For Create: Garnished Reworked dependency
    maven { url = "https://api.modrinth.com/maven" }
}

dependencies {
    // create_garnished_reworked_version = the version of Create: Garnished Reworked you're depending on, 0.1.4.9.2 for this example
    // minecraft_version = the version of minecraft you are developing on, 1.21.1 for this example
    runtimeOnly ("maven.modrinth:create-garnished-reworked:${create_garnished_reworked_version}+${minecraft_version}")
    compileOnly ("maven.modrinth:create-garnished-reworked:${create_garnished_reworked_version}+${minecraft_version}")

    // minecraft_version = the version of minecraft you are developing on, 1.21.1 for this example
    // patchouli_version = the version of patchouli that you're using in the dev environment, 87 for this example
    implementation "vazkii.patchouli:Patchouli:${patchouli_minecraft_version}-${patchouli_version}-NEOFORGE"
}
```

## Useful Tags For Developers

| Tag | Purpose |
| -------- | -------- |
| `creategarnished:entity_type/acceptable_birbs_for_flapjack` | Which birbs (birds) are applicable to be fed a flapjack (pancake) for the `Rest in Peace Birb` advancement |
| `creategarnished:item/special_foods/birch` | Which foods will provide the Speed status effect while inside of a Birch Forest biome |
| `creategarnished:item/special_foods/flower` | Which foods will provide the Regeneration status effect while inside of a Flower Forest biome |
| `creategarnished:item/special_foods/jungle` | Which foods will provide the Haste status effect while inside of a Jungle biome |
| `creategarnished:item/special_foods/taiga` | Which foods will provide the Invisibility status effect while inside of a Taiga biome |
| `creategarnished:item/causes_nut_allergy_consequences` | Items that, upon being consumed, while hurt the player if they are inflicted with a Nut Allergy |
| `creategarnished:item/stone_types/porphyry` | Items that are of the Porphyry stone type |
| `creategarnished:block/stone_types/porphyry` | Blocks that are of the Porphyry stone type |
| `creategarnished:fluid/applies_nut_allergy` | Fluids that will apply the Nut Allergy status effect while an entity is submerged inside of it |
| `c:tools/hatchets` | While not used anywhere in code, if you add a custom hatchet item, it's best to add to this common item tag |

## Useful Content Added by Create: Garnished Reworked

### Damage Types/Sources

```
import net.minecraft.core.Registry;
import net.minecraft.core.registries.Registries;
import net.minecraft.resources.ResourceKey;
import net.minecraft.world.damagesource.DamageSource;
import net.minecraft.world.damagesource.DamageType;
import net.minecraft.world.level.Level;
import net.minecraft.world.level.LevelReader;

public class CreateGarnishedDamageSources {
    public static DamageSource elvenSweetBerryBush(Level level) {
        return source(CreateGarnishedDamageTypes.ELVEN_SWEET_BERRY_BUSH, level);
    }
    public static DamageSource nutAllergy(Level level) {
        return source(CreateGarnishedDamageTypes.NUT_ALLERGY, level);
    }

    private static DamageSource source(ResourceKey<DamageType> key, LevelReader level) {
        Registry<DamageType> registry = level.registryAccess().registryOrThrow(Registries.DAMAGE_TYPE);
        return new DamageSource(registry.getHolderOrThrow(key));
    }
}
```

`elven_sweet_berry_bush` or `DamageSource elvenSweetBerryBush(Level level)` is, of course, called whenever the player (or any living entity) walks through an Elven Sweet Berry Bush.

`nut_allergy` or `DamageSource nutAllergy(Level level)` is, of course, called whenever the player consumes a food that has the item tag `causes_nut_allergy_consequences` applied to it while that player is inflicted with the Nut Allergy status effect.

### Criteria Triggers

```
import net.dakotapride.creategarnished.CreateGarnished;
import net.dakotapride.creategarnished.advancement.DejojoTheAwsomeTrigger;
import net.dakotapride.creategarnished.advancement.FeedFlapjackToFlapjackTrigger;
import net.minecraft.advancements.CriterionTrigger;
import net.minecraft.advancements.critereon.KilledTrigger;
import net.minecraft.core.registries.BuiltInRegistries;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.neoforge.registries.DeferredRegister;

import java.util.function.Supplier;

public class CreateGarnishedTriggers {
    private static final DeferredRegister<CriterionTrigger<?>> CRITERION_TRIGGERS = DeferredRegister.create(BuiltInRegistries.TRIGGER_TYPES, CreateGarnished.ID);

    public static final Supplier<DejojoTheAwsomeTrigger> DEJOJO =
            CRITERION_TRIGGERS.register("the_one_who_started_it_all", DejojoTheAwsomeTrigger::new);
    public static final Supplier<FeedFlapjackToFlapjackTrigger> FLAPJACK =
            CRITERION_TRIGGERS.register("flapjack", FeedFlapjackToFlapjackTrigger::new);
    public static final Supplier<KilledTrigger> KILLED_USING_HATCHET =
            CRITERION_TRIGGERS.register("killed_using_hatchet", KilledTrigger::new);
    public static final Supplier<KilledTrigger> BLOODLUST =
            CRITERION_TRIGGERS.register("1000_hatchet_kills", KilledTrigger::new);
    public static final Supplier<KilledTrigger> MONSTER =
            CRITERION_TRIGGERS.register("monster", KilledTrigger::new);

    public static void register(IEventBus bus) {
        CRITERION_TRIGGERS.register(bus);
    }
}
```

`DEJOJO` is triggered when a player joins a world with the same UUID as [DejojoTheAwsome](https://www.youtube.com/@dejojotheawsome).

`FLAPJACK` is triggered when a player feeds a pancake to a mob that is both tagged as `acceptable_birbs_for_flapjack` and also named flapjack via a name tag or, if the given mob allows it, from an anvil.

`KILLED_USING_HATCET` is triggered when a mob is killed with a hatchet and also drops an item as a result of being killed by a hatchet.

`BLOODLUST` is triggered when the `HATCHET_KILLS` statistics value reaches a value of 1000.

`MONSTER` is triggered when the `MONSTER_HATCHET_KILLS` statistics value reaches a value of 1000.

### Statistics

```
import net.dakotapride.creategarnished.CreateGarnished;
import net.minecraft.core.registries.BuiltInRegistries;
import net.minecraft.resources.ResourceLocation;
import net.neoforged.neoforge.registries.DeferredHolder;
import net.neoforged.neoforge.registries.DeferredRegister;

public class CreateGarnishedStatisics {
    public static final DeferredRegister<ResourceLocation> STATS = DeferredRegister.create(BuiltInRegistries.CUSTOM_STAT, CreateGarnished.ID);

    public static final DeferredHolder<ResourceLocation, ResourceLocation> HATCHET_KILLS = STATS.register("hatchet_kills", () -> CreateGarnished.asResource("hatchet_kills"));
    public static final DeferredHolder<ResourceLocation, ResourceLocation> MONSTER_HATCHET_KILLS = STATS.register("monster_hatchet_kills", () -> CreateGarnished.asResource("monster_hatchet_kills"));
}
```

`HATCHET_KILLS` tracks the amount of kills that the player has achieved while using a hatchet. This also requires that the given mob slain drops extra or unique items as a result of the weapon used being a hatchet.

`MONSTER_HATCHET_KILLS` tracks the amount of kills that the player has achieved while using a hatchet in reference to baby mobs. This also requires that the given mob slain drops extra or unique items as a result of the weapon used being a hatchet.

## Patchouli Categories added by Create: Garnished Reworked

`biome_specifics` encompasses content that is unique to given biomes, as you might guess.

`foods` goes over groups of food or individual foods, how to create them, and if they provide any status effects or have special functionality.

`utilities`, while could also be a misc category, has useful information for technical players. For instance, this category has the `hatchet` and `biome_effects` entries. The `hatchet` entry going over functionality of the Pressurised Hatchet and the `biome_effects` entry going over how some foods will provide an additional status effect upon being consumed while within it's biome of origin.

## Adding Suspicious Stew to Trades

`CustomSuspiciousStewTradeOptions` is a rehashed version of the `VillagerTrades.SuspiciousStewForEmerald` class that instead of implementing ItemListing, extends MerchantOffer.

Here's an example that's used in the base mod:

```
import com.simibubi.create.AllItems;
import net.dakotapride.creategarnished.CreateGarnished;
import net.dakotapride.creategarnished.registry.CreateGarnishedBlocks;
import net.dakotapride.creategarnished.registry.CreateGarnishedItems;
import net.dakotapride.creategarnished.util.CustomSuspiciousStewTradeOptions;
import net.minecraft.core.Holder;
import net.minecraft.world.effect.MobEffect;
import net.minecraft.world.effect.MobEffects;
import net.minecraft.world.entity.npc.VillagerTrades;
import net.minecraft.world.item.ItemStack;
import net.minecraft.world.item.Items;
import net.minecraft.world.item.trading.ItemCost;
import net.minecraft.world.item.trading.MerchantOffer;
import net.neoforged.bus.api.SubscribeEvent;
import net.neoforged.fml.common.EventBusSubscriber;
import net.neoforged.neoforge.event.village.WandererTradesEvent;

import java.util.List;

@EventBusSubscriber(modid = CreateGarnished.ID, bus = EventBusSubscriber.Bus.GAME)
public class CreateGarnishedWanderingTraderTrades {

    @SubscribeEvent
    public static void addWanderingTrades(WandererTradesEvent event) {
        List<VillagerTrades.ItemListing> genericTrades = event.getGenericTrades();
        List<VillagerTrades.ItemListing> rareTrades = event.getRareTrades();

        List<Holder<MobEffect>> effects = List.of(
                MobEffects.NIGHT_VISION,
                MobEffects.DIG_SPEED,
                MobEffects.MOVEMENT_SPEED,
                MobEffects.DAMAGE_RESISTANCE,
                MobEffects.FIRE_RESISTANCE,
                MobEffects.DAMAGE_BOOST,
                MobEffects.HEALTH_BOOST,
                MobEffects.INVISIBILITY,
                MobEffects.JUMP,
                MobEffects.LUCK,
                MobEffects.SLOW_FALLING
        );

        effects.forEach(effect -> rareTrades.add(((entity, randomSource) ->
                new CustomSuspiciousStewTradeOptions(CustomSuspiciousStewTradeOptions.getSuspiciousStewForTradeOffer(), effect))));
    }

}
```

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

### Item Registration

While not a requirement, for any custom items that you implement that are dropped by a given mob, you can utilise the `FromHatchetItem` class on item registration. The most common way that you'll use this class is with the parameters `(EntityType<?> type, Properties properties)`. Simply pass an EntityType (EntityType.ZOMBIE, for example) and then the properties can be passed through the supplier. Assuming that you're using the standard way of registering items with the `CreateRegistrate` class added by the base Create mod, an example can be found below:

```
import com.tterrag.registrate.util.entry.ItemEntry;
import net.dakotapride.creategarnished.CreateGarnished;
import net.dakotapride.creategarnished.item.FromHatchetItem;
import net.minecraft.world.entity.EntityType;

public class ExampleModItems {

    static {
        ExampleMod.REGISTRATE.setCreativeTab(ExampleModCreativeModeTabs.GARNISHED);
    }

    public static final ItemEntry<FromHatchetItem> ZOMBIE_BRAIN = ExampleMod.REGISTRATE.item("zombie_brain", p -> new FromHatchetItem(EntityType.ZOMBIE, p)).register();
}
```

Example in-game visual: 

<img width="700" height="320" alt="2025-07-16_09 52 37" src="https://github.com/user-attachments/assets/a1a733c0-d653-4d6c-b14a-6bf82bef9db9" />

There's an additional set of parameters for when an item can be dropped by multiple mobs. `(List<EntityType<?>> typeList, Properties properties)`. Pass a list with EntityType entries. Again, an example is shown below:

```
import com.tterrag.registrate.util.entry.ItemEntry;
import net.dakotapride.creategarnished.CreateGarnished;
import net.dakotapride.creategarnished.item.FromHatchetItem;
import net.minecraft.world.entity.EntityType;

import java.util.List;

public class ExampleModItems {

    static {
        ExampleMod.REGISTRATE.setCreativeTab(ExampleModCreativeModeTabs.GARNISHED);
    }

    public static final ItemEntry<FromHatchetItem> ZOMBIE_BRAIN = ExampleMod.REGISTRATE.item("zombie_brain", p -> new FromHatchetItem(List.of(EntityType.ZOMBIE, EntityType.HUSK, EntityType.DROWNED), p)).register();
}
```

Example in-game visual:

<img width="700" height="320" alt="2025-07-16_09 52 27" src="https://github.com/user-attachments/assets/4bd9c32b-2b06-4147-b480-1823ae0c3536" />

### Making the item drop upon death

Let's briefly go over the basic functionality behind the Pressurised Hatchet and the MobConditions class. The Pressurised Hatchet will allow for additional items to be dropped upon defeating certain mobs. This offers both extra items and unique items to be dropped. For example, slimes have a chance to drop additional slime balls but also have a chance to drop a unique item - elastic strands.

The MobConditions class provides some helpful methods and variables for you to utilise within your own project.

`HatchetConfig config`

This variable allows you to easily access the HatchetConfig class and any values listed in there, such as the chances, max counts, disable booleans, etc.

`boolean accept(LivingEntity)`

Checks to see if the main hand item of the attacking entity - the player, more often than not - is a Pressurised Hatchet.

`boolean requireSpecificHatchetItem(LivingEntity attacker, PressurisedHatchetItem item)`

Checks to see if the hatchet being used is the correct item. This isn't used in the base Create: Garnished Reworked mod, but is useful if you add a custom hatchet item.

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

If a given item is dropped by a wide range or a group of mobs, then you should utilise the `disableGlobalHatchetDrops` config value as a condition that needs to be met for the items to drop.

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
        if (!config.disableGlobalHatchetDrops.get()) {
            createDropConditions(entity, EntityType.ZOMBIE, attacker, ExampleModItems.ZOMBIE_BRAIN, 1, 80, source, false);
            createDropConditions(entity, EntityType.HUSK, attacker, ExampleModItems.ZOMBIE_BRAIN, 1, 60, source, false);
            createDropConditions(entity, EntityType.DROWNED, attacker, ExampleModItems.ZOMBIE_BRAIN, 1, 40, source, false);
        }
    }

    @EventBusSubscriber(modid = ExampleMod.ID, bus = EventBusSubscriber.Bus.GAME)
    static class ExampleConditionsEvent {
        @SubscribeEvent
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

## Adding a Custom Hatchet Tool Item

The `PressurisedHatchetItem` class can either be registered with no additional parameters or you can pass a `Tier` (Tiers.DIAMOND for example). The regular Pressurised Hatchet item introduced by Create: Garnished Reworked uses Tiers.IRON.

The `PressurisedHatchetItem` class requires you to pass it's item properties and also whether or not the hatchet is allowed to have "creative" abilities. "Creative" abilities is referencing the chance of which an item has to drop while using the tool. If this value is passed as `false`, it will just utilise the configured/default values. However, if this value is passed as `true`, then the chances will be "rigged" and will always drop the given items. You can also pass a `Tier` (Tiers.DIAMOND for example). The regular Pressurised Hatchet item introduced by Create: Garnished Reworked uses Tiers.IRON.

An example for registration is shown below assuming that we're continuing off of the previous examples.

```
import com.tterrag.registrate.util.entry.ItemEntry;
import net.dakotapride.creategarnished.CreateGarnished;
import net.dakotapride.creategarnished.item.FromHatchetItem;
import net.minecraft.world.entity.EntityType;

public class ExampleModItems {

    static {
        ExampleMod.REGISTRATE.setCreativeTab(ExampleModCreativeModeTabs.EXAMPLE_MOD);
    }

    public static final ItemEntry<FromHatchetItem> ZOMBIE_BRAIN = ExampleMod.REGISTRATE.item("zombie_brain", p -> new FromHatchetItem(EntityType.ZOMBIE, p)).register();

    public static final ItemEntry<PressurisedHatchetItem> BRASS_PRESSURISED_HATCHET = ExampleMod.REGISTRATE.item("brass_pressurised_hatchet", p -> new PressurisedHatchetItem(Tiers.DIAMOND, p, false))
            .properties(p -> p.stacksTo(1).durability(400).rarity(Rarity.UNCOMMON))
            // If you want to have more information for your custom hatchet, change this to your needs
            .onRegister(s -> ItemDescription.useKey(s, "item.creategarnished.pressurised_hatchet"))
            .register();
}
```

After this, your custom hatchet will now function just like the basic Pressurised Hatchet. However, if you wish to make custom drops for only this specific hatchet item, you'll need to reference the `requireSpecificHatchetItem` method.

An example can be seen below, continuing off the previous non-specific example.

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
        if (!config.disableGlobalHatchetDrops.get()) {
            createDropConditions(entity, EntityType.ZOMBIE, attacker, ExampleModItems.ZOMBIE_BRAIN, 1, 80, source, false);
            createDropConditions(entity, EntityType.HUSK, attacker, ExampleModItems.ZOMBIE_BRAIN, 1, 60, source, false);
            createDropConditions(entity, EntityType.DROWNED, attacker, ExampleModItems.ZOMBIE_BRAIN, 1, 40, source, false);
        }
    }

    public static void applySpecificConditions(LivingEntity entity, LivingEntity attacker, DamageSource source) {
        createDropConditions(entity, EntityType.WITHER_SKELETON, attacker, Items.WITHER_SKELETON_SKULL, 1, 80, source, false);
    }

    @EventBusSubscriber(modid = ExampleMod.ID, bus = EventBusSubscriber.Bus.GAME)
    static class ExampleConditionsEvent {
        private static void createExampleConditions(LivingDeathEvent event) {
            LivingEntity entity = event.getEntity();
            DamageSource source = event.getSource();

            if (source.getEntity() != null && source.getEntity() instanceof LivingEntity attacker && MobConditions.accept(attacker)) {
                applyConditions(entity, attacker, source);
            }

            if (source.getEntity() != null && source.getEntity() instanceof LivingEntity attacker && MobConditions.requireSpecificHatchetItem(attacker, ExampleModItems.BRASS_PRESSURISED_HATCHET.get())) {
                applySpecificConditions(entity, attacker, source);
            }
        }
    }
}
```