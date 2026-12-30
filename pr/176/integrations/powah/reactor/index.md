# Reactor

The Reactor is a block from Powah to generate power from uraninite.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Powah](<https://www.curseforge.com/minecraft/mc-mods/powah-rearchitected>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| uraninite\_reactor | Every reactor multiblock structure (all tiers) | No | N/A |

---

## Functions

### getStoredEnergy

```text
getStoredEnergy() -> number
```

Returns the quantity of stored energy inside the Reactor.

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

Returns the current temperature of the Reactor as a percentage (`0`–`100`).

---

### getUraniniteSlot

```text
getUraniniteSlot() -> table | nil
```

Returns an [Item Stack](<https://docs.advanced-peripherals.de/176/guides/lua_objects/index.md#item-stack>) table for the item inside the uraninite slot of the Reactor, or `nil` if empty.

---

### getRedstoneSlot

```text
getRedstoneSlot() -> table | nil
```

Returns an [Item Stack](<https://docs.advanced-peripherals.de/176/guides/lua_objects/index.md#item-stack>) table for the item inside the redstone slot of the Reactor, or `nil` if empty.

---

### getCarbonSlot

```text
getCarbonSlot() -> table | nil
```

Returns an [Item Stack](<https://docs.advanced-peripherals.de/176/guides/lua_objects/index.md#item-stack>) table for the item inside the carbon slot of the Reactor, or `nil` if empty.

---

## Changelog/Trivia

**1.19.2-0.7.26.r**  
Added integration for Powah
