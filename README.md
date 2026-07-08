# AllTheOres

AllTheOres is the ore/worldgen companion for RichStuff on Minecraft 1.21.1 NeoForge.

It intentionally contains **only ores and ore generation**. Dusts, nuggets, tiny dusts, tiny nuggets, plates, gears, coins, molds, and processing recipes stay in RichStuff.

This version removes the old dense and poor variants. Every RichStuff metal, gem, and crystal now gets ore variants for real host stones instead:

- stone
- deepslate
- granite
- diorite
- andesite
- tuff
- calcite
- dripstone
- Create limestone
- Create scoria
- Create scorchia
- Create crimsite
- Create asurine
- Create veridium
- Create ochrum
- sand
- gravel
- netherrack/nether
- blackstone
- basalt
- smooth basalt
- end stone

Worldgen uses one configured feature per material/host pair so the ore that generates in a host stone uses the matching visual variant. Create host blocks are added through optional tag entries, so the data remains loadable without Create, but those variants only generate when Create is installed and its terrain blocks exist.

The config class keeps worldgen toggles and rate defaults. Since Minecraft/NeoForge worldgen is data-driven, pack makers should override or regenerate the included JSON feature/biome modifier layer when changing existing worldgen rates.


AllTheOres contains only ore blocks, ore tags, and ore world generation. Nugget/dust/tiny-dust processing and metal slimes live in the RichStuff mod because those systems use RichStuff processing items.
