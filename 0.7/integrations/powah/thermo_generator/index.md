# Thermo Generator

> [!CAUTION]
>
> **Only available in version 1.19.2**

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

Returns the quantity of stored energy inside the Thermo Generator.

---

### getMaxEnergy

```text
getMaxEnergy() -> number
```

Returns the maximum quantity of storable energy inside the Thermo Generator.

---

### getCoolantInTank

```text
getCoolantInTank() -> number
```

Returns the stored quantity of coolant inside the Thermo Generator tank.

---

## Changelog/Trivia

**1.19.2-0.7.26.r**  
Added integration for Powah
