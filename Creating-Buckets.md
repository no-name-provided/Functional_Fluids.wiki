`BucketItem`s are optional, and you're under no obligation to inherit from the vanilla class. If you do, creating a bucket is as simple as providing a fluid. For an example, see [COOL_LAVA_BUCKET][ireg] in the item registry. Like all items, this needs to be registered, given a texture, given a localization, etc.

Note that in many of my examples I use a subclass of BucketItem that supports cauldrons via fluid capability. This is optional.

***


**WARNING**: If you inherit from `BaseFlowingFluid`, then your bucket _must_ have a fluid capability registered. This is done automatically for `BucketItem` instances, but not `BucketItem` _subclasses_. Simple subclasses can likely reuse the default NeoForge bucket capability. See [Common.Events][ce] for an example.

***

[ireg]: https://github.com/no-name-provided/Functional_Fluids/blob/1.21.1-LTS/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/registries/ItemRegistry.java
[ce]: https://github.com/no-name-provided/Functional_Fluids/blob/1.21.1-LTS/src/main/java/com/github/no_name_provided/fun_fluids/common/Events.java#L67