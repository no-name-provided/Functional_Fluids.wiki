Welcome to the <b>Fun</b><sub>ctional</sub> <b>Fluids</b> wiki!

In this Wiki, we'll briefly walk you through the process of using the 1.19 - 1.21.11 (Neo)Forge fluid API. The focus will remain on developing for NeoForge 1.21.1. Wiki pages are arranged in development order. It's recommended you add fluids in two passes. First, create method stubs and register classes. Once your registries are populated, go back through the wiki (top to bottom) and finish each class as it's mentioned.


If you came here directly, you might have missed the [<b>Fun</b><sub>ctional</sub> <b>Fluids</b>][ff] codebase. <b>Fun</b><sub>ctional</sub> <b>Fluids</b> is an example mod, and it's expected that developers will consult it frequently while following the wiki. It often contains more information, in the form of comments and docstrings.

***

There's an excellent 1.19.1 [video tutorial][tut] by KaupenJoe. I recommend it if you require additional assistance. Do note that some of the semantics will be outdated by 1.20.1/1.21.1 standards.

Those who only need to create simple fluids, and wish to forgo the Fluid API entirely, may instead create a ThingPack and add [Json Things][jsonthings] as a dependency.

[ff]: https://github.com/no-name-provided/Functional_Fluids/tree/master
[tut]: https://www.youtube.com/watch?v=cpklResYojQ&t=1s
[jsonthings]: https://www.curseforge.com/minecraft/mc-mods/json-things