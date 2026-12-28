# Aetherium: Lost Depths — Phase 1.1 repair

Target: Minecraft Java Edition 1.21.1, NeoForge 21.1.172, Java 21.

## Repairs in this iteration

- Removed the unrelated recipe that converted vanilla raw gold directly into Sunstone. Sunstone is obtained from its own ore loot table; its block compression/decompression recipes remain.
- Split each mob's guaranteed primary drop and optional bonus drop into separate loot pools. Optional drops no longer compete with the guaranteed drop.
- Added the vanilla Fortune ore bonus formula to normal ore drops while preserving Silk Touch behavior.
- Added the `mods { aetherium { sourceSet sourceSets.main } }` association to the NeoForge ModDev Gradle configuration.

## Existing Phase 1 content retained

- All existing registered block/item/entity IDs and assets are retained.
- Five configured/placed ore features and the NeoForge biome modifier remain.
- Recipes, block loot tables, mining tags, Russian/English localization and assets remain, except the invalid design choice of raw-gold-to-Sunstone smelting.

## Known work still outstanding

This is not yet a finished RPG mod. Most weapons/tools/armor are still generic durable items; mobs still share a generic melee AI and temporary humanoid renderer; mob spawn placement, structures, dungeons, boss phases, bespoke animations, soundscape, advancement progression and final balance are not implemented. Vial items are not placeable fluids.

## Verification status

- ZIP integrity: verified.
- JSON syntax: checked by the repair script.
- Internal `aetherium:` item/block references: checked against Java registrations and resource IDs.
- Full Gradle compile, NeoForge data loading and in-game tests: NOT verified in this environment because no Gradle executable/wrapper distribution was available. Do not treat this archive as a verified playable JAR.
