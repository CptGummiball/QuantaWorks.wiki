# Getting Started

QuantaWorks is the processing industry of a modpack: it grinds, smelts, presses, mixes and assembles the materials of
**every** mod you have, and grows into plants that make the parts of the endgame. It adds no ores to the world – it works
with what your pack already has, recognised through the common `c:` tags.

You need [Pipster](https://github.com/CptGummiball/Pipster) (for gases). [QuantaVolt](https://github.com/CptGummiball/QuantaVolt) is
recommended as the power source, but any mod's energy works (1 E = 1 FE).

## The path

### Tier I – the first machines

1. **Power.** Without QuantaVolt, build a [Combustion Generator](Machines#combustion-generator) and burn coal (50 E/t).
   With QuantaVolt, use its generators. Cables of any mod connect.
2. **[Industrial Pulverizer](Machines#industrial-pulverizer):** one ore gives two dust. Grind coal into Coal Dust too.
3. **[Induction Furnace](Machines#induction-furnace):** smelts dust and everything else at half the furnace time, and
   makes **Steel** from iron and two Coal Dust – the material of nearly everything that follows. It also makes the
   Conductive Alloy (copper and redstone) and the other alloys of your pack.
4. **[Metal Former](Machines#metal-former):** craft the dies (iron and a simple item) and press plates, rods, gears and
   wires.
5. **[Assembler](Machines#assembler):** crafts Machine Frames, Copper Coils and Servo Motors, and automates any crafting
   recipe with a Pattern Card.
6. On the side: the [Plant Processor](Machines#plant-processor) (plant oil, bio slurry, fertilizer), the
   [Farming Station](Machines#farming-station) and the [Tree Harvester](Machines#tree-harvester).

### Tier II – gases and chemistry

7. **[Air Separator](Machines#air-separator):** nitrogen, oxygen and argon out of thin air. Connect
   [Pipster](https://github.com/CptGummiball/Pipster) gas pipes.
8. **[Chemical Reactor](Machines#chemical-reactor):** hydrogen from water, ethanol and ethylene from bio slurry, Polymer
   Sheets, Silicon, ammonia, nitric acid and Liquid Nitrogen.
9. **[Crystallizer](Machines#crystallizer):** Silicon Boules under argon; the Metal Former cuts them into wafers. With
   wafers, polymer, copper wire and Conductive Alloy the Assembler makes **Basic Circuits**.
10. **[Industrial Centrifuge](Machines#industrial-centrifuge):** dust plus a by-product from raw metals.

### Tier III – the first plants

With Industrial Casing (steel) and Basic Circuits you build the first plants. Each has a build page with a picture of
every layer; the [Build Projector](Multiblocks#build-projector) shows the plan in the world.

11. **[Advanced Materials Foundry](Build-Foundry):** melts and alloys metals, casts them in molds, and makes the
    **Precision Alloy** under argon.
12. **[Chemical Processing Plant](Build-Chemical-Plant):** many reactions at once, and ore leaching (3 dust per ore).
13. **[Industrial Assembly Complex](Build-Assembly-Complex):** a production line. Its step recipes make Advanced Circuits,
    Precision Frames and Laser Optics; its Laser Welder makes the Superconductor Wire.
14. **[Agricultural Facility](Build-Agricultural-Facility):** crops and trees indoors, up to eight times as fast.

### Tier IV – the endgame

15. **[Particle Processing Facility](Build-Particle-Facility):** Exotic Matter, Charged Quantum Crystals, Stabilized
    Matter, Echo Shards, Nether Stars.
16. **[Quantum Fabrication Facility](Build-Quantum-Facility):** Quantum Processors, Field Emitters and Stabilizers, and
    the [Upgrades](Upgrades).
17. **[Matter Reconstructor](Build-Matter-Reconstructor):** gold, iron, diamonds and netherite scrap from other matter.
18. **[Deep Core Extractor](Build-Deep-Core):** brings up the ores of your dimension – the end of the line for ore.

## Good to know

* **JEI** shows every QuantaWorks recipe with its machine, energy, time and requirements. Without JEI, see
  [Recipes](Recipes) and [Machine Recipes](Machine-Recipes).
* **Other mods' metals** work everywhere: tin from one mod, nickel from another – if it is in the `c:` tags, the
  Pulverizer grinds it, the Metal Former presses it and the Foundry melts it. See
  [Materials and Recipes](Materials-and-Recipes).
* **Jade** shows a machine's energy, progress and status when you look at it.
* **Energy for plants** goes only through Energy Hatches; the big plants need several of the higher tiers. See
  [Multiblocks](Multiblocks#ports-and-energy-hatches).
