# FAQ

### Does QuantaWorks add ores?

No. QuantaWorks has no world generation. It works with the ores and metals your pack already has, recognised through the
`c:` tags. The [Deep Core Extractor](Build-Deep-Core) brings up the ores of your dimension in the end.

### Which mods do I need?

[Pipster](https://github.com/CptGummiball/Pipster) (for gases) and, on Fabric, the Fabric API. [QuantaVolt](https://github.com/CptGummiball/QuantaVolt)
is recommended as the power source but not required; any mod's energy works.

### Why is my Combustion Generator off?

QuantaVolt is installed. The Combustion Generator is a stand-in for packs without power generation; with QuantaVolt it
switches off and its recipe disappears.

### A metal of another mod is not processed.

Check that the mod puts its items into the `c:` tags (`c:ingots/<metal>`, `c:dusts/<metal>` …). `/quantaworks materials
show <metal>` lists what QuantaWorks found, and `/quantaworks materials report` writes everything, including ambiguous
items that were left out. A data pack material file can add what is missing (see [For Mod Developers](For-Mod-Developers)).

### My Foundry does not make bronze.

The Foundry only alloys when your pack has an ingot of the result. Without a bronze ingot the copper and tin stay apart,
and the screen says so.

### The plant does not form.

Read the controller screen: it names the first wrong or missing block and its position. The plant's build page lists
every message. The [Build Projector](Multiblocks#build-projector) shows the plan in the world.

### Can the farms grief my neighbours?

The Farming Station and Tree Harvester act as the player who placed them: they respect spawn protection and the claims of
Open Parties and Claims and FTB Chunks. A server can switch them off (`farmsEnabled`).

### Is there a single jar for all versions?

No, on purpose. Some files cover a few neighbouring versions, but only where the very same file was
tested on each of them. See [Supported Versions](Supported-Versions).

### Can I use QuantaWorks in my modpack?

Yes, as long as the jar files stay exactly as published. See [License and Permissions](License-and-Permissions).

### Where do I download QuantaWorks?

On [CurseForge](https://www.curseforge.com/minecraft/mc-mods/quantaworks/); Modrinth follows later. Files from other sources are not official.

### I found a bug.

Please open an issue on the [issue tracker](https://github.com/CptGummiball/QuantaWorks/issues) with your Minecraft
version, loader, the QuantaWorks file name and `logs/latest.log`.
