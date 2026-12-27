# Changelog 0.7r

## Table of Contents

1. [Update Video](<#video>)
2. [New Features](<#features>)

   1. [Integrated Dynamics Integration](<#integrated-dynamics-integration>)
   2. [Storage Drawer Integration](<#storage-drawer-integration>)
   3. [Colony Integrator](<#colony-integrator>)
   4. [Geo Scanner](<#geo-scanner>)
   5. [Block Reader](<#block-reader>)
   6. [NBT Storage](<#nbt-storage>)
   7. [New Turtles Upgrades](<#new-turtles-upgrades>)
   8. [New Ingame Documentation](<#new-ingame-documentation>)
3. [Small features and improvements](<#small-features-and-improvements>)

   1. [Breaking changes](<#breaking-changes>)
   2. [New functions, events and translations!](<#new-functions-events-and-translations>)
   3. [Improved mod integration](<#improved-mod-integration>)
   4. [Support for relative and cardinal directions](<#support-for-relative-and-cardinal-directions>)
4. [Bug fixes](<#bug-fixes>)

---

## First of all

First of all, big thanks to SirEdvin and FatalMerlin! These awesome hoomans helped a lot with this update!

---

### Video

If you don't want to read, you can watch this wonderful short video!

---

## Features

### New Integrations

- #### Integrated Dynamics Integration

  We added a peripheral to the "Variable Store" Block from [Integrated Dynamics](<https://www.curseforge.com/minecraft/mc-mods/integrated-dynamics>) to read variables from integrated dynamics.

  ##### [View here](<https://docs.advanced-peripherals.de/0.7/integrations/integrated_dynamics/variable_store/index.md>)
- #### Storage Drawer Integration

  You can now access [Storage Drawers](<https://www.curseforge.com/minecraft/mc-mods/storage-drawers>). Store items, push and pull items or do whatever you want to do with items. This new feature is a mod integration.

  ##### [View here](<https://docs.advanced-peripherals.de/0.7/integrations/storage_drawers/drawer/index.md>)

### New Peripherals

- #### Colony Integrator

  We added the **Colony Integrator** that interacts with [MineColonies](<https://www.curseforge.com/minecraft/mc-mods/minecolonies>). You can use this peripheral to get information about your colony. It can be used as a [pocket upgrade](<https://docs.advanced-peripherals.de/0.7/items/pocket_computer/index.md>) or as a block.

  ##### [View here](<https://docs.advanced-peripherals.de/0.7/peripherals/colony_integrator/index.md>)
- #### Geo Scanner

  The **Geo Scanner** provides information about blocks around it and information about the current chunk. You could use it to search the current chunk and nearby blocks for ores.

  ##### [View here](<https://docs.advanced-peripherals.de/0.7/peripherals/geo_scanner/index.md>)
- #### Block Reader

  With the **Block Reader** you can read the data of neighboring blocks and tile entites.

  ##### [View here](<https://docs.advanced-peripherals.de/0.7/peripherals/block_reader/index.md>)
- #### NBT Storage

  With the **NBT Storage** peripheral you are able to store tables or other values into a block as NBT data. You can read and write values to the block with the peripheral functions.

  ##### [View here](<https://docs.advanced-peripherals.de/0.7/peripherals/nbt_storage/index.md>)

### New Turtles Upgrades

New powerful turtle upgrades!  
With these small upgrades you finally can use any tools just from turtle inventories, perform right click on blocks, collect items in a small range, transport animals and much more! But be aware, the new abilities require fuel and most of them have a cooldown. Big thanks to SirEdvin who made these upgrades.

### New Ingame Documentation

Advanced Peripherals now uses [Patchouli](<https://www.curseforge.com/minecraft/mc-mods/patchouli>) to generate ingame documentation. You can now get quick information about the mod in-game, without the need for internet access!

---

## Small features and improvements

This update also provides a lot of small features and improvements.

---

#### Breaking changes

- We changed some function names of the ME Bridge and RS Bridge peripherals.
- Removed the Peripheral Proxy

---

#### New functions, events and translations

- Added the slot parameter to the functions of the [Inventory Manager](<https://docs.advanced-peripherals.de/0.7/peripherals/inventory_manager/index.md>).
- Added `uuid` and `isHidden` return values to the chat event.
- Added a lot of new functions to the [Player Detector](<https://docs.advanced-peripherals.de/0.7/peripherals/player_detector/index.md>).
- Added the `sendFormattedMessage` function to the chat box.
- Added russian translations by DrHesperus.

---

#### Improved mod integration

You can now connect supported blocks directly with a modem. We completely removed the Peripheral Proxy.

---

#### Support for relative and cardinal directions

You can now use relative directions (`right`, `left`, `front`, `back`, `top` `bottom`) and cardinal directions (`north`, `south`, `east`, `west`, `up`, `down`) at the same time.  
**Example:**

```lua
-- Both of these will work
redstoneIntegrator.setOutput("north", true)
redstoneIntegrator.setOutput("right", true)
```

---

## Bug fixes

*\* Not all fixed bugs are listed here*

- Fixed server crashes with the RS Bridge
- Fixed chunky turtle performance issues
- Fixed that the redstone integrators lets pass redstone signal through it
- Fixed that the redstone integrator does not update blocks around it
- Improved chat event performance
