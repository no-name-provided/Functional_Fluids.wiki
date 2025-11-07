# Fluids
One thing we didn't set in the Fluid/Fluidtype classes is the fluid's textures. If you're familiar with Minecraft modding, you might expect this texture to be specified in a model file, placed in a default location based on the fluid's registry name. You would be wrong. Texture locations are specified in [RegisterClientExtensionsEvent][ext] by passing a subclass of `IClientFluidTypeExtensions` and your fluid type to the `event#registerFluidType` method. This is also where you can set the Fluid's tinting and provide any custom render logic. These values are returned by methods, and may be dynamically calculated. A common use case is biome-specific coloration. A single fluid blockstate can display up to three distinct textures simultaneously - an underwater overlay, a normal blocktexture (you'll want to specify one for flowing blocks and one for still blocks), and a special blocktexture shown when the fluid directly touches a non-opaque block. Most of these are optional.

Several examples can be found at [Client.Events][exte].

***


**WARNING**: Do not overwrite the method signatures in `IClientFluidTypeExtensions` that accept only one parameter. These aren't used. If you _only_ overwrite these, then your game will crash on fluid tessellation. The signatures with multiple parameters are called first, and default to calling the parameterless methods.

***
# Fluid Accessories

[exte]: https://github.com/no-name-provided/Functional_Fluids/blob/master/src/main/java/com/github/no_name_provided/fun_fluids/client/Events.java
[ext]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/client/java/net/neoforged/neoforge/client/extensions/common/RegisterClientExtensionsEvent.java

Buckets and tanks can be tinted similarly. Intercept the [various color handlers subevents][vch] and register an ItemColor/BlockColor for your buckets/tanks. If you don't have an artistic bent, it's recommended you use NeoForge's colorless generic textures and apply the same tint index to both your fluid and your bucket/tank. An example can be found at [Client.Events][exte].


[vch]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/client/java/net/neoforged/neoforge/client/event/RegisterColorHandlersEvent.java


