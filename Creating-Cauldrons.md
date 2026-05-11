Cauldrons are a relatively complex topic. It's recommended you implement a custom fluid tank or modded cauldron instead. However, it is plausible to work with the vanilla system. There's one filled cauldron block for each type of fluid a cauldron can store, so the first step to cauldron creation is making a class which inherits from AbstractCauldronBlock. Cauldrons with one fluid level (like lava cauldrons) should extend AbstractCauldronBlock directly. Cauldrons which support multiple fluid levels, like water cauldrons, should extend LayeredCauldronBlock instead. When you create your cauldron class, you'll want to override `isFull`. For 1 level cauldrons, you can simply make this return true. Cauldrons that support multiple different fluid levels should return `state.getValue(LEVEL) == MAX_FILL_LEVEL`.

When you create an instance of this class for registration, you will need to provide an InteractionMap in addition to the normal BlockProperties. Creating that InteractionMap is rather complicated. For an example, see [CoolLavaCauldron][clava].

You will also need to tell the vanilla cauldron how to cope with your BucketItem. There are four ways to make vanilla cauldrons accept a bucket of your fluid and turn into your cauldron. In order of preference:

1. Use a subclass of vanilla BucketItem which supports fluid capabilities, or otherwise special cases cauldron interactions (the method demonstrated in this mod)
2. Manually add your interaction to `net.minecraft.core.cauldron.CauldronInteraction#EMPTY` while handling FMLCommonSetupEvent. This may require access transformers and enqueuing (untested)
3. Mixin to `net.minecraft.core.cauldron.CauldronInteraction#addDefaultInteractions` and add a new entry mapping your bucketItem to an appropriate CauldronInteraction (untested)
3. Intercept one of the events that fire on right click, check for your bucket and Blocks.CAULDRON, manually change the blockstates, and replace your BucketItem with an empty bucket (not specifically tested, but most certainly possible)

At this point, you may want to return to your [FluidType][ft] class and call `addDripstoneDripping` on its properties parameter. Don't forget that this is a new block, so it will need it's own localization, model, and blockstate jsons.



[clava]: https://github.com/no-name-provided/Functional_Fluids/blob/1.21.1-LTS/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/registries/ItemRegistry.java
[ft]: https://github.com/no-name-provided/Functional_Fluids/wiki/Fluid-Types