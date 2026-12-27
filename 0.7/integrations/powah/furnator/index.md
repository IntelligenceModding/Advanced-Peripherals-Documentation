# Furnator

> [!CAUTION]
>
> **Only available in version 1.19.2**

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

### getName

```text
getName() -> string
```

Returns the name of the peripheral

---

### getEnergy

```text
getEnergy() -> number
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

### getInventory

```text
getInventory() -> table
```

Returns a table containing the ItemStack infos of the item inside the Furnator.

---

## Changelog/Trivia

**1.19.2-0.7.26.r**  
Added integration for Powah
