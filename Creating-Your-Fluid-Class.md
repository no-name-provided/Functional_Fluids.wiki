Your fluid class, an extension of `FlowingFluid`, defines additional properties. It's typically the second class you'll create when adding a fluid. Simple fluids can be easily created by inheriting from the convenience class [`BaseFlowingFluid`][bFluid]. However, doing this complicates method overrides and, if you follow KaupenJoe's pattern, will cause them to silently fail. If you need dynamic properties, or need to set any property that isn't supported by the `BaseFlowingFluid.Properties` class, then you will want to directly inherit from `FlowingFluid`.

A fluid class is usually divided into three parts:
- a container class, which defines everything except `createFluidStateDefinition`, `getAmount`, and `isSource`
- two subclasses, which represent the flowing and stationary (or "source") blocks

The (abstract) container class is where you'll add advanced animations, sound effects, some of your interaction logic, etc. **Think of this as the class that really defines your fluid**. The subclasses represent specific states (partial vs full fluid blocks), and are actually registered. For a typical set of Fluid classes, look at [CoolLavaFluid][clava]. For an example of KaupenJoe's approach to using BaseFlowingFluid, look at [RiverOfTimeFluid][rotf]. For an example of the recommended approach to using BaseFlowingFluid, and correcly overriding its methods, look at [FloodFluid][floodf].

A few notes:
- Fluids typically have 8 distinct levels, and only in source blocks is `LEVEL` 8
- Fluid height is typically LEVEL/9, such that a typical source block is 8/9ths of a meter tall
- The number of fluid levels and the number of millibuckets in a block are completely unrelated
- For safety, it's recommended you provide the following override for `beforeDestroyingBlock`:
```
    @Override
    protected void beforeDestroyingBlock(LevelAccessor level, BlockPos pos, BlockState state) {
        BlockEntity blockEntity = state.hasBlockEntity() ? level.getBlockEntity(pos) : null;
        Block.dropResources(state, level, pos, blockEntity);
    }
```

Fluid classes need to be added to a deferred registry of type Fluid. See [FluidRegistries][reg] for an example.

[bfluid]: https://github.com/neoforged/NeoForge/blob/1.21.x/src/main/java/net/neoforged/neoforge/fluids/BaseFlowingFluid.java
[clava]: https://github.com/no-name-provided/Functional_Fluids/blob/1.21.1-LTS/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/CoolLavaFluid.java
[reg]: https://github.com/no-name-provided/Functional_Fluids/blob/1.21.1-LTS/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/registries/FluidRegistries.java
[rotf]: https://github.com/no-name-provided/Functional_Fluids/blob/1.21.1-LTS/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/RiverOfTimeFluid.java
[floodf]: https://github.com/no-name-provided/Functional_Fluids/blob/1.21.1-LTS/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/FloodFluid.java