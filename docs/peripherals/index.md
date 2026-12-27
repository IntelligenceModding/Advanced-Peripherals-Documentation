# Peripherals

Quick overview of all Advanced Peripherals blocks and their peripheral IDs in **0.8**.
Every peripheral also inherits the common configuration methods listed in [Base Peripheral](base_peripheral.md).

| Peripheral | Peripheral ID(s) | Events | Pocket / Turtle | Required Mod |
| --- | --- | :---: | :---: | --- |
| [Block Reader](block_reader.md) | `block_reader` | :white_check_mark: | — | — |
| [Chat Box](chat_box.md) | `chat_box` | :white_check_mark: | Pocket & Turtle | — |
| [Colony Integrator](colony_integrator.md) | `colony_integrator` | — | Pocket | MineColonies |
| [Distance Detector](distance_detector.md) | `distance_detector` | — | Pocket | — |
| [Energy / Fluid / Gas Detector](base_detector.md) | `energy_detector`, `fluid_detector`, `gas_detector` | — | — | Mekanism *(Gas only)* |
| [Environment Detector](environment_detector.md) | `environment_detector` | — | Pocket & Turtle | — |
| [Geo Scanner](geo_scanner.md) | `geo_scanner` | — | Pocket & Turtle | — |
| [Inventory Manager](inventory_manager.md) | `inventory_manager` | — | Pocket | — |
| [ME / RS Bridge](base_storage_bridge.md) | `me_bridge`, `rs_bridge`, `storage_bridge` *(+ `multi_drive` on ME)* | :white_check_mark: | — | Applied Energistics 2 / Refined Storage 2 |
| [NBT Storage](nbt_storage.md) | `nbt_storage` | — | — | — |
| [Player Detector](player_detector.md) | `player_detector` | :white_check_mark: | Pocket & Turtle | — |
| [Redstone Integrator](redstone_integrator.md) | `redstone_integrator` | :white_check_mark: | — | — |
| [Smart Rail](smart_rail.md) | `smart_rail` | :white_check_mark: | — | — |

!!! tip
    If a peripheral is disabled in the server config, wrapping it still succeeds and exposes `peripheral.peripheralDisabled`. See [Disabled Peripherals](../guides/disabled_peripherals.md).
