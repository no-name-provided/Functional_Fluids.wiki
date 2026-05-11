# Fluids
One thing we didn't set in the Fluid/Fluidtype classes is the fluid's textures. If you're familiar with Minecraft modding, you might expect these textures to be specified in a model file saved in a default location based on the fluid's registry name. You would be wrong. Texture locations are specified in [RegisterClientExtensionsEvent][ext] by passing a subclass of `IClientFluidTypeExtensions` and your fluid type to the `event#registerFluidType` method. This is also where you can set the Fluid's tinting and provide any custom render logic. These values are encapsulated in methods, and may be dynamically calculated. A common use case is biome-specific coloration. A single fluid blockstate can display up to three distinct textures simultaneously - an underwater overlay, a normal blocktexture (you'll want to specify one for flowing blocks and one for still blocks), and a special texture shown when the fluid directly touches a non-opaque block. Most of these are optional.

In the likely event you want your fluid to be translucent (as opposed to opaque), you'll need to intercept [FMLClientSetupEvent][fmlcs] and call `ItemBlockRenderTypes#setRenderLayer` on the your fluid. Only call this method on your fluid, not your `LiquidBlock`.

Several examples can be found at [Client.Events][exte].


***


**WARNING**: Do not only overwrite the method signatures in `IClientFluidTypeExtensions` that accept parameters. These aren't consistently used. If you _only_ overwrite these, then your game will crash on fluid tessellation or dynamic fluid container model generation. Where available, you _must_ provide an implementation by overriding the parameterless method of the same name.

This is known to the NeoForge team and apparently functioning as intended.

***
# Fluid Accessories

[exte]: https://github.com/no-name-provided/Functional_Fluids/blob/master/src/main/java/com/github/no_name_provided/fun_fluids/client/Events.java
[ext]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/client/java/net/neoforged/neoforge/client/extensions/common/RegisterClientExtensionsEvent.java

Buckets and tanks can be tinted similarly. Intercept the [various color handlers subevents][vch] and register an ItemColor/BlockColor for your buckets/tanks. If you don't have an artistic bent, it's recommended you use NeoForge's colorless generic textures and apply the same tint to both your fluid and your bucket/tank. An example can be found at [Client.Events][exte].

***
# Fluid Fog
A complex topic. This is primarily controlled by the `Camera` class and the [Viewport subevents][vpse]. See [Fun_Fluids_Camera][fog] for an example of forcing vanilla fog to render in a modded fluid.

[vch]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/client/java/net/neoforged/neoforge/client/event/RegisterColorHandlersEvent.java
[fmlcs]: https://github.com/neoforged/FancyModLoader/blob/1.21.1/loader/src/main/java/net/neoforged/fml/event/lifecycle/FMLClientSetupEvent.java
[vse]: https://github.com/neoforged/NeoForge/blob/1.21.1/src/main/java/net/neoforged/neoforge/client/event/ViewportEvent.java
[fog]: https://github.com/no-name-provided/Functional_Fluids/blob/1.21.1-LTS/src/main/java/com/github/no_name_provided/fun_fluids/mixin/Fun_Fluids_Camera.java
