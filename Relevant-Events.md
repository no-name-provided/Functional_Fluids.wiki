# Mandatory Events
- [RegisterClientExtensionsEvent][rce] (fluid textures, tints)

# Optional Events
- FMLCommonSetupEvent (fluid interactions)
- FMLClientSetupEvent (fluid translucency)
- [RegisterCauldronFluidContentEvent][ce] (cauldron capabilities)
- [RegisterColorHandlersEvent][rch] (tinted models)
- [RegisterCapabilitiesEvent][rc] (custom capabilities)


[rce]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/client/java/net/neoforged/neoforge/client/extensions/common/RegisterClientExtensionsEvent.java#L28
[ce]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/main/java/net/neoforged/neoforge/fluids/RegisterCauldronFluidContentEvent.java
[rch]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/client/java/net/neoforged/neoforge/client/event/RegisterColorHandlersEvent.java
[rc]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/main/java/net/neoforged/neoforge/capabilities/RegisterCapabilitiesEvent.java