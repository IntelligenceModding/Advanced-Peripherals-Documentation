---
comments: true
tags:
  - integration
  - powah
---

# Magmator

The Magmator is a block from Powah to generate power from a fluid heat source (lava)

!!! warning "Requirement"
    Requires the [Powah](https://www.curseforge.com/minecraft/mc-mods/powah-rearchitected) mod to be installed

<p class="picture-spacing" style="--ps:1.9rem;"></p>

---

<center markdown>

| Peripheral Name   | Interfaces with                     | Has events | Introduced in |
| ----------------- | ----------------------------------- | ---------- | ------------- |
| magmator          | Every magmator block (all tiers)    | No         | N/A           |

</center>

---

## Functions

### getStoredEnergy
```
getStoredEnergy() -> number
```
Returns the quantity of stored energy inside the Magmator.

---

### getMaxEnergy
```
getMaxEnergy() -> number
```
Returns the maximum quantity of storable energy inside the Magmator.

---

### isBurning
```
isBurning() -> boolean
```
Returns true if the Magmator is currently burning (generating energy from the fluid heat source).

---

### getFuelTank
```
getFuelTank() -> table | nil
```
Returns a [Fluid Stack](../../guides/lua_objects.md#fluid-stack) table for the fluid inside the Magmator tank, or `nil` if empty.

---

## Changelog/Trivia

**1.19.2-0.7.26.r**  
Added integration for Powah
