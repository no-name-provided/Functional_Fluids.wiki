Implementing fluidlogging is the process of allowing players to use your fluid to [waterlog][waterlog] blocks. It's beyond the scope of this wiki. Instead, a [mod][fl] has been provided. If it's present in a modpack, players will be able to use any fluid you add to "water"log blocks. No configuration is necessary - it should just work with any reasonably complete fluid implementation (your fluid must have a bucket, a liquidblock, a sourceblock, appropriate textures, etc.) so long as your fluid isn't blacklisted or tagged with `does_not_log`. 

A different, more mature, [mod][fl_old] is available for older versions of Minecraft+Forge. However, this mod appears to have reached EOL and users have reported that its 1.21.1 dev builds crash when used with modded fluids. This tutorial is limited to development with the (Neo)Forge fluid API, so fluidlogging mods without 1.19+ releases won't be discussed here.

[waterlog]: https://minecraft.wiki/w/Waterlogging
[fl]: https://www.curseforge.com/minecraft/mc-mods/nnp-fluidlogging
[fl_old]: https://www.curseforge.com/minecraft/mc-mods/fluidlogged