---
comments: true
tags:
  - integration
  - powah
---

# Reactor

The Reactor is a block from Powah to generate power from uraninite.

!!! warning "Requirement"
    Requires the [Powah](https://www.curseforge.com/minecraft/mc-mods/powah-rearchitected) mod to be installed

<p class="picture-spacing" style="--ps:1.9rem;"></p>

---

<center markdown>

| Peripheral Name   | Interfaces with                                | Has events | Introduced in |
| ----------------- | ---------------------------------------------- | ---------- | ------------- |
| uraninite_reactor | Every reactor multiblock structure (all tiers) | No         | N/A           |

</center>

---

## Functions

### getStoredEnergy
```
getStoredEnergy() -> number
```
Returns the quantity of stored energy inside the Reactor.

---

### getMaxEnergy
```
getMaxEnergy() -> number
```
Returns the maximum quantity of storable energy inside the Reactor.

---

### isRunning
```
isRunning() -> boolean
```
Returns true if the Reactor is currently running.

---

### getFuel
```
getFuel() -> number
```
Returns the stored quantity fuel in percentage.

---

### getCarbon
```
getCarbon() -> number
```
Returns the stored quantity of carbon in percentage.

---

### getRedstone
```
getRedstone() -> number
```
Returns the stored quantity of redstone in percentage.

---

### getTemperature
```
getTemperature() -> number
```
Returns the current temperature of the Reactor as a percentage (`0`–`100`).

---

### getUraniniteSlot
```
getUraniniteSlot() -> table | nil
```
Returns an [Item Stack](../../guides/lua_objects.md#item-stack) table for the item inside the uraninite slot of the Reactor, or `nil` if empty.

---

### getRedstoneSlot
```
getRedstoneSlot() -> table | nil
```
Returns an [Item Stack](../../guides/lua_objects.md#item-stack) table for the item inside the redstone slot of the Reactor, or `nil` if empty.

---

### getCarbonSlot
```
getCarbonSlot() -> table | nil
```
Returns an [Item Stack](../../guides/lua_objects.md#item-stack) table for the item inside the carbon slot of the Reactor, or `nil` if empty.

---



## Changelog/Trivia

**1.19.2-0.7.26.r**  
Added integration for Powah
