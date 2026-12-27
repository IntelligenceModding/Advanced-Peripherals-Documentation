# Reactor

> [!CAUTION]
>
> **Only available in version 1.19.2**

The Reactor is a block from Powah to generate power from uraninite.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Powah](<https://www.curseforge.com/minecraft/mc-mods/powah-rearchitected>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| uraniniteReactor | Every reactor multiblock structure (all tiers) | No | N/A |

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

Returns the quantity of stored energy inside the cell.

---

### getMaxEnergy

```text
getMaxEnergy() -> number
```

Returns the maximum quantity of storable energy inside the Reactor.

---

### isRunning

```text
isRunning() -> boolean
```

Returns true if the Reactor is currently running.

---

### getFuel

```text
getFuel() -> number
```

Returns the stored quantity fuel in percentage.

---

### getCarbon

```text
getCarbon() -> number
```

Returns the stored quantity of carbon in percentage.

---

### getRedstone

```text
getRedstone() -> number
```

Returns the stored quantity of redstone in percentage.

---

### getTemperature

```text
getTemperature() -> number
```

Returns the current temperature of the Reactor.

---

### getInventoryUraninite

```text
getInventoryUraninite() -> table
```

Returns a table containing the ItemStack infos of the item inside the uraninite slot of the Reactor.

---

### getInventoryRedstone

```text
getInventoryRedstone() -> table
```

Returns a table containing the ItemStack infos of the item inside the redstone slot of the Reactor.

---

### getInventoryCarbon

```text
getInventoryCarbon() -> table
```

Returns a table containing the ItemStack infos of the item inside the carbon slot of the Reactor.

---

## Changelog/Trivia

**1.19.2-0.7.26.r**  
Added integration for Powah
