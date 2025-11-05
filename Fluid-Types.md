Fluid types are children of [FluidType][type]. They contain a collection of properties, attributes, and methods common to all fluids. Every fluid must have a type. Some properties are shared between fluids and types - the fluid will generally take precedence, with the fluidtype acting as a fallback for otherwise undefined behavior. For an example of a typical fluid type, see [CoolLavaFluidType][example].

When adding a fluid, this is typically the first class you'll create.

FluidType classes need to be added to a deferred registry of type FluidType. See [FluidRegistries][reg] for an example.


[type]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/main/java/net/neoforged/neoforge/fluids/FluidType.java
[example]: https://github.com/no-name-provided/Functional_Fluids/blob/master/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/fluidtypes/CoolLavaFluidType.java
[reg]: https://github.com/no-name-provided/Functional_Fluids/blob/master/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/registries/FluidRegistries.java