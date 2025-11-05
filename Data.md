Examples of properly formatted jsons can be found in the subfolders of [generated/resources][gr]. An example texture and corresponding animation definition can be found at [ThickAir.png][ta] and [ThickAir.png.mcmeta][tam], respectively. You are encouraged to use the [wiki][wiki] and/or [Misode][ms] for further exploration of manual data entry. The rest of this page will be dedicated to automatic data generation ("datagen").

Information about automatic datagen is scattered around the [NeoForge docs][ndd]. It's recommended you take the time to go through at least on of these pages. Alternatively, KaupenJoe touches on datagen in several of his 1.21.1 video tutorials. Going forward, I will assume you have a basic understanding of (Neo)Forge datagen, have intercepted GatherDataEvent and have created and registered the relevant providers (as demonstrated in [Generators][gen].


[gr]: https://github.com/no-name-provided/Functional_Fluids/tree/master/src/generated/resources
[ta]: https://github.com/no-name-provided/Functional_Fluids/blob/master/src/main/resources/assets/fun_fluids/textures/block/thick_air.png
[tam]: https://github.com/no-name-provided/Functional_Fluids/blob/master/src/main/resources/assets/fun_fluids/textures/block/thick_air.png.mcmeta
[wiki]: https://minecraft.wiki/w/Mcmeta
[ms]: https://misode.github.io/generators/
[ndd]: https://docs.neoforged.net/docs/1.21.1/resources/client/models/datagen
[gen]: https://github.com/no-name-provided/Functional_Fluids/blob/master/src/main/java/com/github/no_name_provided/fun_fluids/datagen/Generators.java