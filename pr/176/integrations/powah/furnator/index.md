# Furnator

The Furnator is a block from Powah to generate power given a fuel source.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Powah](<https://www.curseforge.com/minecraft/mc-mods/powah-rearchitected>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| furnator | Every furnator block (all tiers) | No | N/A |

---

## Functions

### getStoredEnergy

```text
getStoredEnergy() -> number
```

Returns the quantity of stored energy inside the Furnator.

---

### getMaxEnergy

```text
getMaxEnergy() -> number
```

Returns the maximum quantity of storable energy inside the Furnator.

---

### isBurning

```text
isBurning() -> boolean
```

Returns true if the Furnator is currently burning (generating energy from a fuel source).

---

### getCarbon

```text
getCarbon() -> number
```

Returns the percentage of stored carbon (fuel) inside the Furnator.

---

### getFuelSlot

```text
getFuelSlot() -> table | nil
```

Returns an [Item Stack](<https://docs.advanced-peripherals.de/176/guides/lua_objects/index.md#item-stack>) table for the item in the Furnator's fuel slot, or `nil` if empty.

---

## Changelog/Trivia

**1.19.2-0.7.26.r**  
Added integration for Powah
