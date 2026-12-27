# Peripherals

Quick overview of all Advanced Peripherals blocks and their peripheral IDs in **0.8**. Every peripheral also inherits the common configuration methods listed in [Base Peripheral](<https://docs.advanced-peripherals.de/0.8/peripherals/base_peripheral/index.md>).

| Peripheral | Peripheral ID(s) | Events | Pocket / Turtle | Required Mod |
| --- | --- | :---: | :---: | --- |
| [Block Reader](<https://docs.advanced-peripherals.de/0.8/peripherals/block_reader/index.md>) | `block_reader` | ✅ | — | — |
| [Chat Box](<https://docs.advanced-peripherals.de/0.8/peripherals/chat_box/index.md>) | `chat_box` | ✅ | Pocket & Turtle | — |
| [Colony Integrator](<https://docs.advanced-peripherals.de/0.8/peripherals/colony_integrator/index.md>) | `colony_integrator` | — | Pocket | MineColonies |
| [Distance Detector](<https://docs.advanced-peripherals.de/0.8/peripherals/distance_detector/index.md>) | `distance_detector` | — | Pocket | — |
| [Energy / Fluid / Gas Detector](<https://docs.advanced-peripherals.de/0.8/peripherals/base_detector/index.md>) | `energy_detector`, `fluid_detector`, `gas_detector` | — | — | Mekanism *(Gas only)* |
| [Environment Detector](<https://docs.advanced-peripherals.de/0.8/peripherals/environment_detector/index.md>) | `environment_detector` | — | Pocket & Turtle | — |
| [Geo Scanner](<https://docs.advanced-peripherals.de/0.8/peripherals/geo_scanner/index.md>) | `geo_scanner` | — | Pocket & Turtle | — |
| [Inventory Manager](<https://docs.advanced-peripherals.de/0.8/peripherals/inventory_manager/index.md>) | `inventory_manager` | — | Pocket | — |
| [ME / RS Bridge](<https://docs.advanced-peripherals.de/0.8/peripherals/base_storage_bridge/index.md>) | `me_bridge`, `rs_bridge`, `storage_bridge` *(+ `multi_drive` on ME)* | ✅ | — | Applied Energistics 2 / Refined Storage 2 |
| [NBT Storage](<https://docs.advanced-peripherals.de/0.8/peripherals/nbt_storage/index.md>) | `nbt_storage` | — | — | — |
| [Player Detector](<https://docs.advanced-peripherals.de/0.8/peripherals/player_detector/index.md>) | `player_detector` | ✅ | Pocket & Turtle | — |
| [Redstone Integrator](<https://docs.advanced-peripherals.de/0.8/peripherals/redstone_integrator/index.md>) | `redstone_integrator` | ✅ | — | — |
| [Smart Rail](<https://docs.advanced-peripherals.de/0.8/peripherals/smart_rail/index.md>) | `smart_rail` | ✅ | — | — |

> [!TIP]
>
> If a peripheral is disabled in the server config, wrapping it still succeeds and exposes `peripheral.peripheralDisabled`. See [Disabled Peripherals](<https://docs.advanced-peripherals.de/0.8/guides/disabled_peripherals/index.md>).
