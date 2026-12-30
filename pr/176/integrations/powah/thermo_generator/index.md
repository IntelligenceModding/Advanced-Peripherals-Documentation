# Thermo Generator

The Thermo Generator is block from Powah to generate power from an appropriate heat source block beneath it (magma block, lava)

> [!WARNING]
>
> **Requirement**
>
> Requires the [Powah](<https://www.curseforge.com/minecraft/mc-mods/powah-rearchitected>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| thermo | Every thermo generator block (all tiers) | No | N/A |

---

## Functions

### getStoredEnergy

```text
getStoredEnergy() -> number
```

Returns the quantity of stored energy inside the Thermo Generator.

---

### getMaxEnergy

```text
getMaxEnergy() -> number
```

Returns the maximum quantity of storable energy inside the Thermo Generator.

---

### getCoolantTank

```text
getCoolantTank() -> table | nil
```

Returns a [Fluid Stack](<https://docs.advanced-peripherals.de/176/guides/lua_objects/index.md#fluid-stack>) table for the coolant inside the Thermo Generator tank, or `nil` if empty.

---

## Changelog/Trivia

**1.19.2-0.7.26.r**  
Added integration for Powah
