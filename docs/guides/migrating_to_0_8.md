---
comments: true
tags:
  - 0.8-new
  - guide
---

# Migrating from 0.7 to 0.8

Advanced Peripherals **0.8** aligns peripheral naming, storage APIs, and item filtering with CC:Tweaked conventions and Minecraft 1.21+ Data Components. Use this guide to update existing `0.7` scripts cleanly.

---

## 1. Peripheral Names (`camelCase` → `snake_case`)

All peripheral types now use `snake_case` to match CC:Tweaked's standard convention.

=== "0.7"

    ```lua
    local chat = peripheral.find("chatBox")
    local detector = peripheral.find("playerDetector")
    local env = peripheral.find("environmentDetector")
    local inv = peripheral.find("inventoryManager")
    local me = peripheral.find("meBridge")
    local rs = peripheral.find("rsBridge")
    local redstone = peripheral.find("redstoneIntegrator")
    ```

=== "0.8"

    ```lua
    local chat = peripheral.find("chat_box")
    local detector = peripheral.find("player_detector")
    local env = peripheral.find("environment_detector")
    local inv = peripheral.find("inventory_manager")
    local me = peripheral.find("me_bridge") -- or "storage_bridge"
    local rs = peripheral.find("rs_bridge") -- or "storage_bridge"
    local redstone = peripheral.find("redstone_integrator")
    ```

| 0.7 Peripheral Type | 0.8 Peripheral Type |
| --- | --- |
| `chatBox` | `chat_box` |
| `playerDetector` | `player_detector` |
| `environmentDetector` | `environment_detector` |
| `geoScanner` | `geo_scanner` |
| `blockReader` | `block_reader` |
| `nbtStorage` | `nbt_storage` |
| `inventoryManager` | `inventory_manager` |
| `redstoneIntegrator` | `redstone_integrator` |
| `colonyIntegrator` | `colony_integrator` |
| `energyDetector` | `energy_detector` |
| `meBridge` | `me_bridge`, `storage_bridge`, `multi_drive` |
| `rsBridge` | `rs_bridge`, `storage_bridge` |
| `weakAutomata` / `husbandryAutomata` / `endAutomata` | `weak_automata` / `husbandry_automata` / `end_automata` *(+ `automata`)* |

---

## 2. Unified Storage Bridge (`me_bridge` & `rs_bridge`)

In `0.8`, the ME Bridge and RS Bridge share a unified API and both expose the `storage_bridge` peripheral type, so the same Lua script can target either AE2 or Refined Storage 2.

- See [ME/RS Bridge](../peripherals/base_storage_bridge.md) for the full shared API and new [Crafting Job](../peripherals/base_storage_bridge.md#crafting-job) object.
- Old links to `me_bridge` or `rs_bridge` automatically redirect to the unified page.

=== "0.7"

    ```lua
    local bridge = peripheral.find("meBridge") or peripheral.find("rsBridge")
    local items = bridge.listItems()
    ```

=== "0.8"

    ```lua
    local bridge = peripheral.find("storage_bridge") -- works for both AE2 and RS2
    local items = bridge.getItems()
    ```

---

## 3. Filters: Data Components, `amount`, and 1-Indexed Slots

Minecraft 1.21 replaced item NBT with **Data Components**, and `0.8` standardized filter keys and slot numbering:

- **Item filters** use `count` and `components` (with optional `matcher`: `"patch"`, `"exact"`, or `"subset"`).
- **Fluid & chemical filters** use `amount` (in millibuckets) instead of `count`.
- **Inventory slots** are now **1-indexed** (`1`–`36` main inventory, `37`–`40` armor, `41` offhand) instead of `0`–`35` / `36` / `100`–`103`.

=== "0.7"

    ```lua
    -- Fluid filter used `count`, offhand was slot 36
    bridge.exportFluid({ name = "minecraft:water", count = 4000 }, "up")
    inv.removeItemFromPlayer("up", { fromSlot = 36 })
    ```

=== "0.8"

    ```lua
    -- Fluid filter uses `amount`, offhand is slot 41 (1-indexed)
    bridge.exportFluid({ name = "minecraft:water", amount = 4000 }, "up")
    inv.removeItemFromPlayer("up", { fromSlot = 41 })
    ```

See [Item and Fluid Filters](filters.md) for full details.

---

## 4. Disabled Peripherals

Disabled peripherals are still wrappable in `0.8` instead of returning `nil`. Calling their normal functions throws a `LuaException`, and a marker function `peripheralDisabled` is exposed so scripts can detect them cleanly.

=== "0.7"

    ```lua
    local box = peripheral.find("chatBox")
    if not box then
        error("Chat Box missing or disabled", 0)
    end
    ```

=== "0.8"

    ```lua
    local box = peripheral.find("chat_box")
    if not box or box.peripheralDisabled then
        error("Chat Box missing or disabled", 0)
    end
    ```

See [Disabled Peripherals](disabled_peripherals.md).

---

## 5. AR Controller & Goggles → Smart Glasses & Modules

The old AR Controller / AR Goggles have been replaced by [Smart Glasses](../items/smart_glasses.md) and the [Overlay Module](../modules/overlay.md), which use retained objects (`createText`, `createRectangle`, `createCircle`, etc.) whose attributes update in-place without flickering.
