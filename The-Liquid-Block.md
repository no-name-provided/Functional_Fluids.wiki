Contrary to popular belief, liquids have a block representation. These are instances of LiquidBlock and can be created by passing your deferred fluid source and `BlockBehaviour.Properties.of()` to its constructor. It's recommended that you use the builder pattern to set certain properties common to liquids. Several examples of liquid block registration can be found in [BlockRegistry][reg].



[reg]: https://github.com/no-name-provided/Functional_Fluids/blob/master/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/registries/BlockRegistry.java