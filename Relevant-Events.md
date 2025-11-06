# Mandatory Events
- [RegisterClientExtensionsEvent][rce] (fluid textures, tints)

# Optional Events
- [FMLCommonSetupEvent][fmlc] (fluid interactions)
- [FMLClientSetupEvent][fmlcl] (fluid translucency)
- [RegisterCauldronFluidContentEvent][ce] (cauldron capabilities)
- [RegisterColorHandlersEvent][rch] (dynamic/reusable models)
- [RegisterCapabilitiesEvent][rc] (custom capabilities)
- [GatherDataEvent][gd] (automatic data generation)


***

Examples can be found throughout the **Fun**<sub>ctional</sub> **Fluids** codebase.

[rce]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/client/java/net/neoforged/neoforge/client/extensions/common/RegisterClientExtensionsEvent.java#L28
[fmlc]: https://github.com/neoforged/FancyModLoader/blob/03db37172c5483aa20ad1084fd3003f0eba8e33e/loader/src/main/java/net/neoforged/fml/event/lifecycle/FMLCommonSetupEvent.java
[fmlcl]: https://github.com/neoforged/FancyModLoader/blob/03db37172c5483aa20ad1084fd3003f0eba8e33e/loader/src/main/java/net/neoforged/fml/event/lifecycle/FMLClientSetupEvent.java
[ce]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/main/java/net/neoforged/neoforge/fluids/RegisterCauldronFluidContentEvent.java
[rch]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/client/java/net/neoforged/neoforge/client/event/RegisterColorHandlersEvent.java
[rc]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/main/java/net/neoforged/neoforge/capabilities/RegisterCapabilitiesEvent.java
[gd]: https://github.com/neoforged/NeoForge/blob/1.21.1/src/main/java/net/neoforged/neoforge/data/event/GatherDataEvent.java