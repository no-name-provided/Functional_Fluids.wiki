Welcome to the <b>Fun</b><sub>ctional</sub> <b>Fluids</b> wiki!

In this Wiki, we'll briefly walk you through the process of using the 1.19 - 1.21.11 (Neo)Forge fluid API<sup>1</sup>. The focus will remain on developing for NeoForge 1.21.1. Wiki pages are arranged in development order. It's recommended you add fluids in two passes. First, create method stubs and register classes. Once your registries are populated, go back through the wiki (top to bottom) and finish each class as it's mentioned.

If you came here directly, you might have missed the [<b>Fun</b><sub>ctional</sub> <b>Fluids</b>][ff] codebase. <b>Fun</b><sub>ctional</sub> <b>Fluids</b> is an example mod, and it's expected that developers will consult it frequently while following the wiki. It often contains more information, in the form of comments and docstrings.

***

There's an excellent 1.19.1 [video tutorial][tut] by KaupenJoe. I recommend it if you require additional assistance. Do note that some of the semantics will be outdated by 1.20.1/1.21.1 standards.

Those who only need to create simple fluids, and wish to forgo the Fluid API entirely, may instead create a ThingPack and add [Json Things][jsonthings] as a dependency.

***

<sup>1</sup>Do you want to make (or port) a mod for 26.1+ versions of Minecraft? The (Neo)Forge Fluid API was discontinued during the Minecraft 26.1 port of NeoForge. While a few stubs, and most of the graphical hooks, remain, most of the methods are either explicitly unimplemented or silently fail. To solve this problem, a [Community Fluid API][cfapir] has been created. Simply adding it as a dependency will restore (and expand on) the offcial API's functionality. Players can download from [CurseForge][cfapicf] (recommended) or [Modrinth][cfapim] (unlisted, because "the content, appeal, or purpose" is unclear).

The primary author would like you to know that contributions are welcome.

[ff]: https://github.com/no-name-provided/Functional_Fluids/tree/master
[tut]: https://www.youtube.com/watch?v=cpklResYojQ&t=1s
[jsonthings]: https://www.curseforge.com/minecraft/mc-mods/json-things
[cfapicf]: https://www.curseforge.com/minecraft/mc-mods/community-fluid-api
[cfapim]: https://modrinth.com/project/gMiWib1d
[cfapir]: https://github.com/no-name-provided/Community-Fluid-API