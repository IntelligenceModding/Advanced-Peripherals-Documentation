# Magmator

The Magmator is a block from Powah to generate power from a fluid heat source (lava)

> [!WARNING]
>
> **Requirement**
>
> Requires the [Powah](<https://www.curseforge.com/minecraft/mc-mods/powah-rearchitected>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| magmator | Every magmator block (all tiers) | No | N/A |

---

## Functions

### getStoredEnergy

```text
getStoredEnergy() -> number
```

Returns the quantity of stored energy inside the Magmator.

---

### getMaxEnergy

```text
getMaxEnergy() -> number
```

Returns the maximum quantity of storable energy inside the Magmator.

---

### isBurning

```text
isBurning() -> boolean
```

Returns true if the Magmator is currently burning (generating energy from the fluid heat source).

---

### getFuelTank

```text
getFuelTank() -> table | nil
```

Returns a [Fluid Stack](<https://docs.advanced-peripherals.de/0.8/guides/lua_objects/index.md#fluid-stack>) table for the fluid inside the Magmator tank, or `nil` if empty.

---

## Changelog/Trivia

**1.19.2-0.7.26.r**  
Added integration for Powah
