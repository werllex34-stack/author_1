# Validation report — Phase 1.1

Target: Minecraft 1.21.1 / NeoForge 21.1.172 / Java 21.

## Passed static checks

- ZIP integrity of input archive: passed.
- JSON syntax: 171 JSON files parsed successfully.
- Aetherium data references: no unresolved item/block/entity/feature IDs detected by the static checker.
- Model and blockstate texture references: no unresolved item/block texture files detected.
- English localization: all registered item and block IDs have translation keys.
- Russian localization: all registered item and block IDs have translation keys.
- Data pack format: 48, appropriate for Minecraft 1.21.1.
- Recipes: 18 after removing the raw-gold-to-Sunstone recipe.
- Block loot tables: 10. Entity loot tables: 4. Ore configured/placed features: 5 each.

## Not passed / not run

- Gradle compile: not run; Gradle is not installed and network DNS is unavailable in this execution environment, so Gradle cannot be downloaded.
- NeoForge data loading: not run.
- Client/server launch: not run.
- In-world ore generation and mob loot: not runtime-tested.

Static checks do not prove that the mod builds or loads in Minecraft. A clean JAR must still be produced and tested with NeoForge 21.1.172.
