Your fluid class, an extension of FlowingFluid, actually defines your fluid. Simple fluids can be easily created by inheriting from the convenience class [BaseFlowingFluid][bFluid]. However, doing this will cause method overrides to silently fail. If you need dynamic properties, or need to set any property that isn't supported by the BaseFlowingFluid.Properties class, then you will want to directly inherit from FlowingFluid.

This is where you'll add advanced animations, sound effects, some of your interaction logic, etc. Think of it as the class that really defines your fluid. It's typically the second class you'll create when adding a fluid. For a typical Fluid class, look at [CoolLavaFluid][clava].

Fluid classes need to be added to a deferred registry of type Fluid. See [FluidRegistries][reg] for an example.

[bfluid]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/main/java/net/neoforged/neoforge/fluids/BaseFlowingFluid.java
[clava]: https://github.com/no-name-provided/Functional_Fluids/blob/master/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/CoolLavaFluid.java
[reg]: https://github.com/no-name-provided/Functional_Fluids/blob/master/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/registries/FluidRegistries.java