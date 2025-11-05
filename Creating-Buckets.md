BucketItems are optional, and you're under no obligation to inherit from the vanilla class. If you do, creating a bucket is as simple as providing a fluid. For an example, see [COOL_LAVA_BUCKET][ireg] in the item registry. Like all items, this needs to be registered, given a texture, given a localization, etc.

Note that in my examples I use a subclass of BucketItem that supports cauldrons via fluid capability. This is optional.

[ireg]: https://github.com/no-name-provided/Functional_Fluids/blob/master/src/main/java/com/github/no_name_provided/fun_fluids/common/fluids/registries/ItemRegistry.java