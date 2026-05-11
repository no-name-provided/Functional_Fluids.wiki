Contrary to popular belief, liquids have a block representation. These are instances of LiquidBlock and can be created by passing your deferred fluid source and `BlockBehaviour.Properties.of()` to its constructor. It's recommended that you use the builder pattern to set certain properties common to liquids. Several examples of liquid block registration can be found in [BlockRegistry][reg].

It's recommended you enter these in a separate deferred registry. They create problems during loot table generation, where it is often convenient to return your entire deferred block registry from `#getKnownBlocks`.



[reg]: https://github.com/no-name-provided/Functional_Fluids/blob/1.21.1-LTS/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/registries/BlockRegistry.java