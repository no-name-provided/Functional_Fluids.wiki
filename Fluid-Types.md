Fluid types are children of [FluidType][type]. When adding a fluid, this is typically the first class you'll create. They contain a collection of properties, attributes, and methods common to all fluids. Every fluid must have a type. Some properties are shared between fluids and types - the fluid will generally take precedence, with the fluid type acting as a fallback for otherwise undefined behavior. 

To create an instance of your new fluid type class, you'll need to pass it an instance of `FluidType.Properties`. It's recommended you use `Properties#create` to do so. Specific properties can be assigned simple, constant values using the builder pattern. More complex settings require overrides on the fluid type class itself (these supersede the values in `Properties`). Most properties have sensible defaults, and won't need to be manually set for most use cases. For an example of a fluid type with a mix of simple and complex settings, see [CoolLavaFluidType][example]. For a _minimal_ example, see [FloodFluidType][mexample].



Fluid type classes need to be added to a deferred registry of type `FluidType`. See [FluidRegistries][reg] for an example.


[type]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/main/java/net/neoforged/neoforge/fluids/FluidType.java
[example]: https://github.com/no-name-provided/Functional_Fluids/blob/1.21.1-LTS/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/fluidtypes/CoolLavaFluidType.java
[reg]: https://github.com/no-name-provided/Functional_Fluids/blob/1.21.1-LTS/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/registries/FluidRegistries.java
[mexample]: https://github.com/no-name-provided/Functional_Fluids/blob/1.21.1-LTS/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/fluidtypes/FloodFluidType.java